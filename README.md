# Analisis Diagnostik NFSU2 - Pembaruan Terbaru

Sumber utama: [log.text](log.text)

Tanggal log: 28 November 2026

Paket diagnostik: `Extracted-233704-Review`

## Ringkasan Perangkat

- APK: NFSU2 1.0.7
- ABI utama: `arm64-v8a`
- Perangkat: Xiaomi 23021RAA2Y
- Android: 14 / API 34
- SoC: Qualcomm SM6225
- Graphics API: Vulkan
- GPU: Qualcomm Adreno
- Resolusi aplikasi: 50
- Target FPS: 60
- Backend: `auto`

## Kesimpulan

Masalah paling serius adalah mismatch paket native/JNI. `libnfsu2_android.so` berhasil dimuat, tetapi banyak library pendukung tidak ada di APK dan sebagian simbol Java tidak memiliki implementasi native.

Hasil kumulatif pada log terbaru:

| Temuan | Jumlah |
|---|---:|
| `dlopen failed` karena library tidak ditemukan | 153 |
| Nama library `.so` yang hilang | 5 |
| `No implementation found` untuk JNI | 31 |
| `SPEED2.EXE` tidak cocok ukuran/header | 13 |
| Gagal memastikan folder penyimpanan, `code -5` | 41 |
| FATAL EXCEPTION/SIGSEGV/SIGABRT | 3 |

Kegagalan network tidak menjadi penyebab utama: HTTPS news, polling player, dan WebSocket semuanya berhasil.

## Temuan Utama

### 1. Native library tidak tersedia

Library yang hilang pada pemuatan APK:

| Library | Kemunculan |
|---|---:|
| `libperf_cores.so` | 43 |
| `libgraphics_cache.so` | 34 |
| `libroam_rs.so` | 31 |
| `libnfsu2_roam.so` | 26 |
| `libgame_core.so` | 19 |

Contoh error aktual:

```text
dlopen failed: library "libperf_cores.so" not found
dlopen failed: library "libgraphics_cache.so" not found
dlopen failed: library "libroam_rs.so" not found
dlopen failed: library "libnfsu2_roam.so" not found
dlopen failed: library "libgame_core.so" not found
```

Library utama tetap berhasil:

```text
Load .../lib/arm64/libnfsu2_android.so ...: ok
Guest memory self-check passed (32-bit offsets on ARM64)
NFSU2 : DXVK persistent pipeline state cache: /data/user/0/io.mininxd.nfsu2/cache/dxvk-v2
```

Penyebab kemungkinan:

- `.so` pendukung tidak berada di APK AAB/APK.
- Build hanya menghasilkan beberapa library untuk ABI arm64.
- Gradle/sourceSet salah sehingga library tidak masuk bundle.
- Library bernama benar tetapi bergantung pada library lain yang juga hilang.

Wajib diperbaiki:

- Sisipkan semua `.so` ke `app/src/main/jniLibs/arm64-v8a/`.
- Periksa `sourceSets.jniLibs.srcDirs` dan `packagingOptions.jniLibs`.
- Pastikan library tersedia di AAB dan hasil split APK.
- Jalankan `unzip -l app.apk 'lib/*'`.
- Jangan mengaktifkan fitur native jika `dlopen` gagal.

### 2. JNI symbol tidak ditemukan

Ada 31 kejadian `No implementation found`.

| Method JNI | Kemunculan |
|---|---:|
| `nativeSpeedometerPosition(int)` | 9 |
| `nativeSetGameDataDir(String)` | 6 |
| `nativeFormatMac(byte[])` | 6 |
| `nativeSyncSettings()` | 5 |
| `nativeRegion(int)` | 3 |
| `nativeRoamStick(float,float)` | 2 |

Contoh fatal:

```text
java.lang.UnsatisfiedLinkError:
No implementation found for void
io.mininxd.nfsu2.net.RoamNativeBridge.nativeRoamStick(float,float)
```

Contoh yang berulang:

```text
No implementation found for void
com.nfsu2.androidevolved.GameActivity.nativeSpeedometerPosition(int)

No implementation found for void
com.nfsu2.androidevolved.GameActivity.nativeRegion(int)

No implementation found for java.lang.String
io.mininxd.nfsu2.AdhocRoamClient.nativeFormatMac(byte[])

No implementation found for int
io.mininxd.nfsu2.GameOptions.nativeSyncSettings()
```

Wajib diperbaiki:

- Cocokkan nama kelas Java dan paket native.
- Cocokkan nama method serta seluruh signature.
- Jalankan `nm -D` atau `llvm-nm -D` pada `.so`.
- Pilih nama symbol JNI tradisional atau implementasikan `RegisterNatives`.
- Load library sekali saat startup; catat kegagalan `UnsatisfiedLinkError`.
- Semua pemanggilan native opsional harus memiliki fallback Java.
- Jangan terus memanggil native method setelah library gagal dimuat.
- Harmonisasikan package lama `com.nfsu2.androidevolved` dan package baru `io.mininxd.nfsu2`.

### 3. `SPEED2.EXE` tidak valid

Pesan muncul 13 kali:

```text
SPEED2.EXE does not match expected image size/header
```

Arti:

- Ukuran executable tidak cocok baseline.
- PE header tidak cocok atau korup.
- Guest mungkin dijalankan dengan data game yang salah.

Wajib diperbaiki:

- Hitung hash SHA-256 `SPEED2.EXE`.
- Bandingkan hash, ukuran, PE magic `MZ`, dan struktur executable terhadap build resmi.
- Validasi sebelum guest boot.
- Tampilkan pesan instal ulang game data jika file salah.
- Jangan mulai emulator jika executable gagal validasi.

### 4. Crash proses

FATAL EXCEPTION yang tercatat:

```text
FATAL EXCEPTION: main
Process: io.mininxd.nfsu2:game
UnsatisfiedLinkError - nativeRoamStick
```

Crash tracker:

```text
gpu_probe reason=1 status=0
game reason=2 status=9
game reason=2 status=9
game reason=2 status=9
game reason=3 status=0
```

Interpretasi:

- `:game reason=2 status=9` berulang dan perlu dianggap crash native/proses fatal.
- `:gpu_probe reason=1 status=0` berarti proses GPU probe tidak selesai normal.
- `reason=3 status=0` belum cukup bukti untuk menentukan penyebab tanpa tombstone/backtrace.
- Tombstone atau `SIGSEGV/SIGABRT` native belum lengkap pada capture ini.

Wajib diperbaiki:

- Tambahkan breadcrumb untuk startup native, `dlopen`, `RegisterNatives`, dan validasi executable.
- Simpan native backtrace/tombstone pada build diagnostik.
- Cegah JNI call dilakukan saat library tersedia status `false`.
- Gunakan logging terstruktur untuk library dan method gagal.

### 5. Penyimpanan eksternal gagal

Terdapat 41 kejadian `Failed to ensure` dan `ServiceSpecificException code -5`.

Contoh:

```text
Failed to ensure /storage/92A816A5A81687BD/Android/obb/io.mininxd.nfsu2
Failed to ensure /storage/92A816A5A81687BD/Android/data/io.mininxd.nfsu2/files
android.os.ServiceSpecificException: (code -5)
```

Wajib diperbaiki:

- Simpan data wajib di `/data/user/0/io.mininxd.nfsu2/files`.
- Anggap external storage dan OBB sebagai optional.
- Jangan mengandalkan UUID volume hardcoded.
- Tangani `getExternalFilesDir`, `getObbDir`, dan `MediaStore` yang mengembalikan `null`.
- Tambahkan fallback scoped storage.
- Cek mount dan permission sebelum menulis.

### 6. Peringatan lingkungan dan platform

Peringatan yang tercatat:

```text
avc: denied { execstack }
Access denied finding property "ro.vendor.df.effect.conflict"
Access denied finding property "vendor.migl.debug"
SELinux denied reading vendor_displayfeature_prop
Accessing hidden preferredMinDisplayRefreshRate:F - denied
MiuiMultiWindowUtils: initFreeFormResolutionArgs failed, device is topaz
Unknown dataspace 0
MirrorManager: this model don't Support
DynamicFPS DF open fail: No such file or directory
Unable to match the desired swap behavior
DequeueBuffer timeout
OpenGLRenderer: Unable to match the desired swap behavior
Failed to mkdir /data/miuilog/stability/memleak/heapdump
```

Wajib diperbaiki:

- Hapus executable stack; native code tidak boleh meminta `execstack`.
- Ganti hidden field refresh-rate dengan public API/capability check.
- Tambahkan fallback jika Xiaomi vendor property ditolak.
- Tambahkan mapping `topaz` untuk MIUI freeform resolution.
- Anggap `Unknown dataspace 0` sebagai fallback renderer.
- Tidak menggunakan DynamicFPS file bila file tidak ada.
- Gunakan OpenGL fallback jika Vulkan/swapchain tidak cocok.
- Tidak menganggap SELinux/vendor warning sebagai penyebab utama selama native library juga hilang.

## Bukti Jaringan yang Berhasil

Komponen berikut berhasil dan tidak perlu dianggap penyebab crash:

```text
Successfully fetched custom news from https://api.mininxd.tech/nfsu2_news
Polling /players succeeded
WebSocket upgrade accepted (101 Switching Protocols) on nfsu2.xyz:443
WebSocket connected successfully
VirtualSwitchClient /lan?queue
Total peers count: 6226
```

## Urutan Fix

### P0: Perbaiki paket native

1. Pastikan kelima library pendukung ada di `arm64-v8a`.
2. Pastikan semua JNI symbol terdaftar.
3. Hilangkan crash `UnsatisfiedLinkError`.
4. Validasi APK dengan perintah `unzip -l`.

### P0: Validasi game image

1. Hitung dan tetapkan hash resmi `SPEED2.EXE`.
2. Validasi ukuran dan PE header sebelum boot.
3. Beri pesan reinstall yang jelas.

### P1: Tambahkan preflight

1. Cek library sebelum `System.loadLibrary`.
2. Cek registration/symbol native.
3. Cek data, OBB, dan storage.
4. Uji setiap native feature secara terpisah.

### P1: Perbaiki fallback

1. Speedometer menggunakan fallback Java.
2. Region menggunakan fallback default.
3. MAC formatter menggunakan implementasi Java.
4. Settings sync menggunakan fallback Java.
5. Roam native optional tidak boleh menggagalkan UI.

### P2: Stabilitas dan compatibility

1. Hapus hidden API.
2. Tambahkan Xiaomi/MIUI fallback.
3. Tambahkan Vulkan/OpenGL fallback.
4. Tambahkan dynamic FPS fallback.
5. Simpan native tombstone/backtrace.

## Checklist Pengujian

```bash
# Tampilkan native library yang benar-benar masuk APK
unzip -l app.apk 'lib/arm64-v8a/*'

# Cek symbol pada library
nm -D libnfsu2_android.so
nm -D libnfsu2_roam.so
nm -D libgame_core.so
nm -D libgraphics_cache.so
```

- [ ] Kelima `.so` pendukung tersedia di APK.
- [ ] Tidak ada `dlopen failed: library ... not found`.
- [ ] Tidak ada `UnsatisfiedLinkError: No implementation found`.
- [ ] Right-stick/quick chat tidak menyebabkan fatal exception.
- [ ] Speedometer, region, MAC, dan settings tidak crash saat JNI gagal.
- [ ] `SPEED2.EXE` lolos validasi SHA-256/header.
- [ ] External storage gagal tidak menghentikan game.
- [ ] Fallback Vulkan/OpenGL bekerja.
- [ ] Fallback refresh-rate MIUI/Xiaomi bekerja.
- [ ] WebSocket tetap terhubung.
- [ ] Native tombstone/backtrace tersedia saat crash.
