# Analisis Log Diagnostik NFSU2

Hasil analisis dari [log.text](log.text). Laporan ini dibuat pada 28 November 2026 berdasarkan capture diagnostik `Extracted-233704`.

## Ringkasan Perangkat

- Versi: NFSU2 1.0.7
- APK ABI: `arm64-v8a`
- Perangkat: Xiaomi 23021RAA2Y
- Android: 14, API 34
- SoC: QTI SM6225
- Graphics API: Vulkan
- GPU: System driver
- Resolusi aplikasi: 50
- FPS: 60
- Graphics backend: `auto`
- Bahasa: English UK

## Kesimpulan Utama

Masalah paling serius adalah paket APK tidak berisi atau tidak memuat native library yang seharusnya ada. Karena implementasi JNI hilang, pemanggilan native dari Java gagal dan beberapa proses game berhenti atau mengalami masalah. Kegagalan ini berulang pada beberapa percobaan, sehingga bukan gangguan sekali saja.

Ada dua kategori:

1. **Penyebab aktif/serius:** native library dan simbol JNI hilang, serta paket game tidak valid.
2. **Gangguan lingkungan:** izin Android/SELinux untuk penyimpanan dan beberapa property vendor, akses hidden API, serta resolusi MIUI.

`[INFO/Status]` dan pesan network lain menunjukkan aplikasi dapat memuat `libnfsu2_android.so`, membuka WebSocket, dan mengambil data, tetapi fitur native tertentu tetap tidak tersedia.

## Temuan dan Kode Error

### 1. Native library tidak dipaketkan atau tidak ditemukan

Jumlah kemunculan `dlopen failed ... not found` pada log: **88**.

| Library | Jumlah kemunculan | Dampak |
|---|---:|---|
| `libnfsu2_roam.so` | 26 | Roam dan native bridge tidak dapat dimuat |
| `libroam_rs.so` | 25 | implementasi roam Rust tidak tersedia |
| `libgraphics_cache.so` | 16 | booster dan GPU cache tidak tersedia |
| `libperf_cores.so` | 14 | fallback Java digunakan untuk core affinity |
| `libgame_core.so` | 7 | fitur native game core tidak tersedia |

Contoh utama:

```text
dlopen failed: library "libnfsu2_roam.so" not found
dlopen failed: library "libroam_rs.so" not found
dlopen failed: library "libgraphics_cache.so" not found
dlopen failed: library "libperf_cores.so" not found
dlopen failed: library "libgame_core.so" not found
```

Yang berhasil dimuat:

```text
Load /data/app/.../lib/arm64/libnfsu2_android.so ...: ok
Guest memory self-check passed (32-bit offsets on ARM64)
```

**Rekomendasi**

- Pastikan seluruh `.so` disertakan di `app/src/main/jniLibs/arm64-v8a/`.
- Pastikan nama library dan ABI match arm64. Jangan hanya menaruh `.so` di folder APK/ASSETS tanpa packaging Gradle.
- Periksa `sourceSets.jniLibs.srcDirs`, `packagingOptions.jniLibs`, dan packaging APK AAB/APK.
- Gunakan fallback Java tanpa JNI untuk fitur tambahan, tetapi fitur inti tidak boleh langsung menyebabkan crash saat library hilang.
- Jangan menampilkan native call sebagai sukses bila `dlopen` gagal.

### 2. Implementasi JNI tidak ditemukan

Jumlah kemunculan `No implementation found` pada log: **25**.

| Simbol Java/native | Kemunculan |
|---|---:|
| `com.nfsu2.androidevolved.GameActivity.nativeSpeedometerPosition(int)` | 8 |
| `io.mininxd.nfsu2.net.RoamNativeBridge.nativeSetGameDataDir(String)` | 6 |
| `io.mininxd.nfsu2.AdhocRoamClient.nativeFormatMac(byte[])` | 6 |
| `com.nfsu2.androidevolved.GameActivity.nativeRegion(int)` | 3 |
| `io.mininxd.nfsu2.net.RoamNativeBridge.nativeRoamStick(float, float)` | 2 |

Contoh fatal:

```text
FATAL EXCEPTION: main
Process: io.mininxd.nfsu2:game
java.lang.UnsatisfiedLinkError:
No implementation found for void
io.mininxd.nfsu2.net.RoamNativeBridge.nativeRoamStick(float,float)
```

```text
No implementation found for void
com.nfsu2.androidevolved.GameActivity.nativeSpeedometerPosition(int)

No implementation found for void
com.nfsu2.androidevolved.GameActivity.nativeRegion(int)

No implementation found for java.lang.String
io.mininxd.nfsu2.AdhocRoamClient.nativeFormatMac(byte[])
```

**Rekomendasi**

- Jalankan `nm -D` atau `llvm-nm -D` pada `.so` untuk memastikan nama JNI dan signature ada.
- Cocokkan nama kelas Java, nama method, dan signature parameter/return type dengan symbol C/C++.
- Lebih aman gunakan `RegisterNatives` agar nama tidak bergantung pada format symbol JNI tradisional.
- Setelah `System.loadLibrary(...)`, cek `UnsatisfiedLinkError` dan tandai fitur sebagai tidak tersedia.
- Hapus atau proteksi pemanggilan native yang opsional; wajib membungkus native call agar UI tidak memanggil metode yang tidak terimplementasi.
- Harmonisasikan package lama `com.nfsu2.androidevolved.GameActivity` dengan package aktif `io.mininxd.nfsu2` jika kedua package tidak sengaja dicampur.

### 3. Header atau ukuran `SPEED2.EXE` tidak cocok

Pesan ini muncul **13 kali**:

```text
SPEED2.EXE does not match expected image size/header
```

Pesan ini mengindikasikan executable game yang disalin atau diekstrak tidak cocok dengan ukuran/header yang diharapkan. Ini bisa menyebabkan emulator memuat file yang salah atau korup.

**Rekomendasi**

- Bandingkan hash SHA-256 `SPEED2.EXE` terhadap hash baseline versi 1.0.7.
- Tambahkan validasi format yang memeriksa ukuran, PE magic (`MZ`), serta offset/struktur yang relevan sebelum guest boot.
- Jika tidak cocok, hentikan boot dengan pesan yang jelas dan arahkan pengguna memasang ulang game data.
- Jangan terus menjalankan guest ketika ukuran/header tidak valid.

### 4. Crash dan status proses

Android Runtime fatal pertama:

```text
FATAL EXCEPTION: main
java.lang.UnsatisfiedLinkError
nativeRoamStick(...)
```

Proses itu berulang pada PID `32037` dan `1067`.

Crash tracker mencatat:

```text
gpu_probe reason=1 status=0
game reason=2 status=9
game reason=2 status=9
game reason=2 status=9
game reason=3 status=0
```

Interpretasi aman:

- `reason=2`, `status=9` berulang pada proses `:game` dan kemungkinan merupakan crash fatal atau penghentian proses native utama, tetapi log tidak memuat simbol backtrace SIGSEGV/SIGABRT.
- `reason=1`, `status=0` pada `:gpu_probe` berarti proses probe gagal selesai.
- `reason=3`, `status=0` perlu ditelusuri lewat tombstone atau log tambahan.
- Status dan reason Android adalah kode crash/tombstone aplikasi, bukan kode HTTP atau kode error jaringan.

**Rekomendasi**

- Simpan tombstone tambahan dan native backtrace pada build berikutnya.
- Tambahkan crash breadcrumbs untuk `dlopen`, `RegisterNatives`, validasi game image, dan setiap native call.
- Matikan fitur yang gagal secara graceful sebelum crash menghentikan proses.

### 5. Gagal memastikan direktori penyimpanan

Kesalahan berulang menggunakan Android `ServiceSpecificException` dengan `code -5`:

```text
Failed to ensure /storage/.../Android/obb/io.mininxd.nfsu2
Failed to ensure /storage/.../Android/data/io.mininxd.nfsu2/files
```

Kode `-5` adalah bagian dari Android `ServiceSpecificException` pada context ini; penyebab tertaut pada Storage Manager/penyimpanan eksternal, bukan OpenGL atau JNI.

**Rekomendasi**

- Gunakan direktori internal `/data/user/0/io.mininxd.nfsu2/files` sebagai data wajib.
- Gunakan external storage hanya untuk aset opsional.
- Jangan mengandalkan volume `92A816A5A81687BD` tetap tersedia.
- Tangani hasil kegagalan `getExternalFilesDir` dan `getObbDir` sebagai `null` atau error.
- Tambahkan fallback ke scoped storage dan sarankan grant jika fitur benar-benar membutuhkan external storage.

### 6. Peringatan Android dan MIUI

Peringatan non-fatal yang tercatat:

```text
avc: denied { execstack }
Access denied finding property "ro.vendor.df.effect.conflict"
avc: denied { read } vendor_displayfeature_prop
Accessing hidden field ... preferredMinDisplayRefreshRate:F
hidden field/runtime API: denied
initFreeFormResolutionArgs failed, device is topaz
Unknown dataspace 0
MirrorManager: this model don't Support
DynamicFPS DF open fail: No such file or directory
Unable to match the desired swap behavior
Failed to mkdir /data/miuilog/stability/memleak/heapdump/
useGrowthLimitOutExpendMethod invoke error
```

**Rekomendasi**

- Hapus atau hindari executable stack dan native code yang membutuhkan `execstack`.
- Jangan gunakan hidden API `preferredMinDisplayRefreshRate` pada Android 14/API 34 atau gunakan public API dan capability check.
- Gunakan fallback refresh-rate saat property/vendor field ditolak.
- Jangan treat SELinux/Xiaomi vendor warning sebagai penyebab utama jika native library juga hilang.
- Perbaiki mapping resolusi MIUI `topaz`, tetapi anggap sebagai warning.
- DynamicFPS yang gagal membuka file DF harus memakai mode otomatis/default bila file tidak ada.

### 7. Jaringan dan layanan yang berhasil

Beberapa komponen tidak bermasalah:

```text
Successfully fetched custom news from https://api.mininxd.tech/nfsu2_news
Polling /players succeeded
WebSocket upgrade accepted (101 Switching Protocols) on nfsu2.xyz:443
Online startup [nfsu2-web (WebSocket bridge)]
Total peers count: 6226
```

Ini membuktikan DNS, HTTPS, dan konektivitas WebSocket berfungsi. Jangan mengganti server atau jaringan hanya berdasarkan log ini.

## Urutan Perbaikan yang Direkomendasikan

1. **Prioritas P0 — Audit dan perbaiki paket native**
   - Buktikan kelima library ada di APK AAB/APK untuk ABI `arm64-v8a`.
   - Pastikan simbol native dan JNI signature benar.
   - Ubah native call opsional menjadi fallback Java.

2. **Prioritas P0 — Validasi `SPEED2.EXE`**
   - Periksa hash, ukuran, PE header, dan game data sebelum boot.
   - Berikan pesan error yang dapat ditindaklanjuti.

3. **Prioritas P1 — Tambahkan preflight native**
   - Cek setiap library sebelum `loadLibrary`.
   - Cek semua JNI registration.
   - Jalankan smoke test: open game, open menu, right-stick, speedometer, region, dan roam.

4. **Prioritas P1 — Perbaiki penyimpanan**
   - Prioritaskan internal storage.
   - Jadikan external/OBB optional.

5. **Prioritas P2 — Bersihkan compatibility warnings**
   - Hapus penggunaan hidden API yang ditolak.
   - Tambahkan fallback MIUI/Vulkan/OpenGL.
   - Hapus asumsi DynamicFPS file selalu ada.

## Pengujian Pasca-Fix

Minimal wajib lolos pada Xiaomi/Android 14, plus satu emulator arm64:

```bash
# Periksa library di dalam APK
unzip -l app.apk 'lib/*'
```

```bash
# Periksa symbol/native export
nm -D libnfsu2_android.so | grep -E 'RegisterNatives|native(SetGameDataDir|RoamStick|FormatMac)'
```

Validasi perilaku:

- [ ] APK tidak memiliki pesan `library "..." not found` untuk `libnfsu2_roam`, `libroam_rs`, `libgraphics_cache`, `libperf_cores`, atau `libgame_core`.
- [ ] Tidak ada `UnsatisfiedLinkError: No implementation found`.
- [ ] Tidak ada crash saat right-stick atau quick chat.
- [ ] Speedometer, region, dan MAC formatter bekerja atau tampil sebagai fitur tidak tersedia tanpa crash.
- [ ] Boot gagal secara bersih jika `SPEED2.EXE` korup.
- [ ] External OBB unavailable tidak menghentikan game.
- [ ] WebSocket tetap berhasil.
- [ ] Tombstone/native backtrace tersedia bila crash tetap terjadi.
