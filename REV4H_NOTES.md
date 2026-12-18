# REV4H / NUSA TN — Board V1 APRS: heard-station screen on ONE page, two columns

## English

**REV4H / NUSA TN** is the latest **feature/test** build for **Baofeng UV-5RM / UV-5RH Pro hardware Board V1** (internal code `5RH-501-NRF`, hardware v1.0.4) using the V2.0.9 firmware family. It is a binary patch over stock `BF_5RH_501_v2_0_9.dat` and the community NUSA GNSS/digipeater-control line, built on top of REV4G / NUSA TM. It keeps the normal radio functions (FM/AM RX/TX, memories, menus) and everything from earlier builds: APRS radar screen, Fixed Beacon fix, boot-picture colour fix, receive time in the APRS List, two screen themes, the demodulator for de-emphasised audio and the automatic APRS message ACK.

> **Status: TEST / experimental.** Field-confirmed on the author's radio: the **new one-page, two-column station screen is drawn correctly** (photo below). Only that screen has been seen on a radio in this build. Everything else comes from static analysis, firmware emulation (Unicorn) and host simulation and has **not been confirmed on a radio** (for REV4G, only the opening of the radar screen was reported earlier; the beacon test results have not been reported yet).

### Download

- `NUSA_UV5RH_BOARDV1_REV4H_GNSS_GU_ONEPAGE_TN_TEST.dat` (409,680 bytes, version string `NUSA TN`)

Same size and header layout as REV3Z / REV4D / REV4G (payload 0x64000), which the bootloader accepted on the author's Board V1 radio. Keep REV3Z / NUSA GS (or stock) available as a fallback.

### What is new compared with REV4G (TM)

**Heard-station screen (Member screen) on one page, two columns.** In the earlier builds this screen — opened with a long press of Back (the red key) on the main screen, title = the station's callsign — had **two pages** (OK switched between them): page 1 = Longitude / Latitude + compass, page 2 = Distance / Bearing + compass. Now everything is on **one page**:

- **Left column:** Longitude and Latitude, exactly as before (the stock drawing code is untouched, so the text is identical).
- **Right column, top to bottom:** the **compass** (arrow towards the station), the **distance** (e.g. `9982m`, `17km`) and the **bearing** (e.g. `121°SE`).
- Without an own position (or without a position for the station) distance and bearing show `---`.
- The right column shows the values only, without the words "Distance" / "Bearing": the column is 66 pixels wide.

Photo from the author's radio (Navy theme, heard station `YF9UAG-9`, 9982 m, bearing 121° SE):

![Station screen on the radio (photo)](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4h/rev4h_photo_radio.jpg)

Before and now, both themes (**emulator renders** with a sample station, not photos):

![Before (two pages) and now (one page), Navy and Day themes (emulator render)](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4h/rev4h_before_after_emulator.png)

**Keys on the station screen**

- **UP / DOWN** — previous / next heard station (unchanged).
- **OK** — does nothing on a heard station (there is no second page any more); the "Confirm" label is hidden there.
- **Back** — exit. **Long Back** — the radar (unchanged).
- The **own-position page** (first entry, your own coordinates) is **unchanged**: OK / its pages work as in the stock firmware.

### Also included (from REV4G and earlier)

- **APRS radar screen** (long Back on the main screen → position screen, long Back again → radar; UP/DOWN zoom 2–500 km, OK next station, Back exit; with Fixed Beacon the fixed coordinates are used, no GPS lock needed).
- **Fixed Beacon fix**, **boot-picture colour fix**, **receive time in the APRS List**, **two screen themes** (Menu → Theme: Navy / Day), **dual-watch background fix**, demodulator for de-emphasised audio.
- Everything from REV3Z: new AX.25 modem (bit-correction, FX.25 RX), iGate third-party unwrap, **automatic APRS message ACK**, Encode Type (Uncompressed / Compressed / Mic-E), Fixed/GPS Beacon, SmartBeaconing, multi-constellation GNSS, distance/bearing and APRS station list.

Details of those features are in `REV4G_NOTES.md`.

### How it was made (short)

The stock screen already had the two-column layout of page 1 (left text, divider, compass on the right). The stock page-1 code is kept as is. The page-2 code (and the helper that drew its Distance/Bearing) can no longer be reached, and its now-unused bytes hold the small new routine that draws the compass higher up and the distance and bearing below it. The OK key is ignored on heard stations by a small key wrapper (long Back to the radar is handled by the same wrapper). Unused areas were verified with a full reference scan (branches, calls, literal words, `movw`/`movt` pairs) before they were reused.

### Verification summary (emulator / simulation; the photo above is the only radio evidence)

- **Station screen vs the stock screen** (59 cases: 39 stations with own position, 12 without own position, 8 with the Chinese label language): Longitude/Latitude text and left-column pixels identical to stock page 1, compass bitmap identical, distance and bearing strings identical to stock page 2, no other pixel changed.
- **Own-position page:** pixel- and call-identical to REV4G in 24 combinations (page, flags, language, with/without position).
- **Keys:** UP/DOWN station sequence unchanged; the only deliberate difference is OK on a heard station (ignored).
- **Regression:** automatic ACK 25/25 scenarios; demodulator identical (120 frames); beacon packets and real AFSK modulator output up to the DAC identical to REV4G (Fixed uncompressed/compressed, GPS, Mic-E; decoded by Direwolf); radar 14/14 behaviour tests and key flow; theme screen fuzz, 400 sequences without error; LCD test 148 frames (39 pixels differ by one colour level, same as before); boot pass-through OK; APRS List time tests OK.

### Known limitations

- Apart from the photo above, **not tested on a radio**. The emulator does not run the real timers, DAC and PTT.
- Only the Navy theme was photographed; the Day theme is an emulator render. Very long distances (up to 7 characters, e.g. `20038km`) fit the column in the emulator.
- Right column without the words "Distance" / "Bearing" (space). OK on a heard station does nothing.
- The radar is still reached with two long presses of Back (first the position screen). Whether the first press should go straight to the radar is open.
- FX.25 is receive-only; ACK is always on and at most 2 ACKs can wait; Mic-E packets are displayed but not stored in the history (stock behaviour). The Theme menu item still uses the old weather icon.
- If the Weather Alert setting was ON before, the first boot may select the Day theme (the theme bit reuses that setting); change it in the Theme menu.

### After flashing

1. Keep REV3Z / NUSA GS or stock available as recovery and use your usual updater procedure for NUSA `.dat` files. Do not power off during flashing.
2. If receive or the APRS list behaves strangely after switching between builds, perform a **Factory Reset / Reset ALL** first.
3. Open the station screen (long Back on the main screen, UP/DOWN to a heard station) and check the layout, the Day theme and a station without position.
4. If you have not yet: test the **manual beacon** (Fixed uncompressed / compressed, GPS, Mic-E) and report.

### Board compatibility

Intended for **Board V1** only. **Board V2:** keep using REV2K. Do not flash to other hardware revisions unless compatibility is confirmed independently.

### Checksums

Firmware SHA-256:

`6e14b123a67fe669ee59293a34c7fe228d752abd0bce4b5cc16e534d8215008e`

MD5: `8321a618d54a3d971ea28aacb3eff887`

Flashing is at your own risk. You are responsible for amateur-radio licensing and local frequency/power rules.

A history from the base file to this build (Indonesian) is in `CHANGELOG_GU_to_TN_id.md`.

---

## Bahasa Indonesia

**REV4H / NUSA TN** adalah build **fitur/uji** terbaru untuk **Baofeng UV-5RM / UV-5RH Pro hardware Board V1** (kode internal `5RH-501-NRF`, hardware v1.0.4) dengan keluarga firmware V2.0.9. Ini patch biner di atas stock `BF_5RH_501_v2_0_9.dat` dan jalur NUSA GNSS/kontrol-digipeater, dibangun di atas REV4G / NUSA TM. Fungsi radio normal (FM/AM RX/TX, memori, menu) dan semua fitur build sebelumnya tetap ada: layar radar APRS, perbaikan Fixed Beacon, perbaikan warna gambar boot, jam penerimaan di APRS List, dua tema layar, demodulator untuk audio de-emphasis, dan ACK pesan APRS otomatis.

> **Status: TEST / eksperimental.** Sudah dikonfirmasi di radio pembuat: **layar stasiun baru satu halaman dua kolom tampil dengan benar** (foto di bawah). Hanya layar itu yang sudah terlihat di radio pada build ini. Sisanya berasal dari analisis statis, emulasi firmware (Unicorn), dan simulasi host dan **belum dikonfirmasi di radio** (untuk REV4G baru terbukanya layar radar yang dilaporkan; hasil uji beacon belum dilaporkan).

### Unduh

- `NUSA_UV5RH_BOARDV1_REV4H_GNSS_GU_ONEPAGE_TN_TEST.dat` (409.680 byte, string versi `NUSA TN`)

Ukuran dan susunan header sama dengan REV3Z / REV4D / REV4G (payload 0x64000), yang diterima bootloader di radio Board V1 pembuat. Siapkan REV3Z / NUSA GS (atau stock) sebagai cadangan.

### Yang baru dibanding REV4G (TM)

**Layar stasiun yang di-heard (layar Member) jadi satu halaman, dua kolom.** Di build sebelumnya layar ini — dibuka dengan tekan lama Back (tombol merah) di layar utama, judul = callsign stasiun — punya **dua halaman** (OK untuk berganti): halaman 1 = Longitude / Latitude + kompas, halaman 2 = Distance / Bearing + kompas. Sekarang semuanya **satu halaman**:

- **Kolom kiri:** Longitude dan Latitude, persis seperti sebelumnya (kode gambar bawaan tidak diubah, jadi teksnya identik).
- **Kolom kanan, dari atas ke bawah:** **kompas** (panah ke arah stasiun), **jarak** (contoh `9982m`, `17km`), dan **bearing** (contoh `121°SE`).
- Tanpa posisi sendiri (atau stasiun tanpa posisi), jarak dan bearing tampil `---`.
- Kolom kanan hanya berisi nilai, tanpa tulisan "Distance" / "Bearing", karena lebar kolom hanya 66 piksel.

Foto dari radio pembuat (tema Navy, stasiun `YF9UAG-9` yang terdengar, 9982 m, bearing 121° SE):

![Layar stasiun di radio (foto)](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4h/rev4h_photo_radio.jpg)

Sebelum dan sekarang, dua tema (**render emulator** dengan stasiun contoh, bukan foto):

![Sebelum (dua halaman) dan sekarang (satu halaman), tema Navy dan Day (render emulator)](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4h/rev4h_before_after_emulator.png)

**Tombol di layar stasiun**

- **UP / DOWN** — stasiun sebelumnya / berikutnya (tidak berubah).
- **OK** — tidak melakukan apa-apa pada stasiun yang terdengar (halaman kedua sudah tidak ada); label "Confirm" disembunyikan di sana.
- **Back** — keluar. **Back lama** — radar (tidak berubah).
- **Halaman posisi sendiri** (entri pertama, koordinat Anda) **tidak berubah**: OK / halaman-halamannya bekerja seperti firmware bawaan.

### Termasuk juga (dari REV4G dan sebelumnya)

- **Layar radar APRS** (Back lama di layar utama → layar posisi, Back lama lagi → radar; UP/DOWN zoom 2–500 km, OK stasiun berikutnya, Back keluar; dengan Fixed Beacon dipakai koordinat tetap, tidak perlu GPS lock).
- **Perbaikan Fixed Beacon**, **perbaikan warna gambar boot**, **jam penerimaan di APRS List**, **dua tema layar** (Menu → Theme: Navy / Day), **perbaikan latar dual watch**, demodulator untuk audio de-emphasis.
- Semua dari REV3Z: modem AX.25 baru (koreksi bit, FX.25 RX), pembongkaran third-party iGate, **ACK pesan APRS otomatis**, Encode Type (Uncompressed / Compressed / Mic-E), Fixed/GPS Beacon, SmartBeaconing, GNSS multi-konstelasi, jarak/arah, dan daftar stasiun APRS.

Rincian fitur-fitur itu ada di `REV4G_NOTES.md`.

### Cara pembuatannya (singkat)

Layar bawaan sebenarnya sudah punya susunan dua kolom pada halaman 1 (teks di kiri, garis pemisah, kompas di kanan). Kode halaman 1 bawaan dipertahankan apa adanya. Kode halaman 2 (dan rutin pembantu yang menggambar Distance/Bearing-nya) tidak bisa dicapai lagi; byte-nya yang sudah tidak terpakai diisi rutin kecil baru yang menggambar kompas lebih ke atas serta jarak dan bearing di bawahnya. Tombol OK pada stasiun diabaikan oleh pembungkus tombol kecil (Back lama ke radar ditangani pembungkus yang sama). Area yang dipakai ulang diperiksa dengan pemindaian referensi penuh (cabang, panggilan, kata literal, pasangan `movw`/`movt`) sebelum dipakai.

### Ringkasan verifikasi (emulator / simulasi; foto di atas satu-satunya bukti di radio)

- **Layar stasiun vs layar bawaan** (59 kasus: 39 stasiun dengan posisi sendiri, 12 tanpa posisi sendiri, 8 dengan bahasa label Mandarin): teks Longitude/Latitude dan piksel kolom kiri identik dengan halaman 1 bawaan, bitmap kompas identik, string jarak dan bearing identik dengan halaman 2 bawaan, tidak ada piksel lain yang berubah.
- **Halaman posisi sendiri:** identik piksel dan panggilan gambar dengan REV4G pada 24 kombinasi (halaman, flag, bahasa, dengan/tanpa posisi).
- **Tombol:** urutan UP/DOWN antar stasiun tidak berubah; satu-satunya perbedaan yang disengaja adalah OK pada stasiun (diabaikan).
- **Regresi:** ACK otomatis 25/25 skenario; demodulator identik (120 frame); paket beacon dan keluaran modulator AFSK asli sampai DAC identik dengan REV4G (Fixed uncompressed/compressed, GPS, Mic-E; di-decode Direwolf); radar 14/14 uji perilaku dan alur tombol; fuzz layar tema 400 urutan tanpa galat; uji LCD 148 frame (39 piksel beda satu tingkat warna, sama seperti sebelumnya); boot pass-through OK; uji jam APRS List OK.

### Keterbatasan yang diketahui

- Selain foto di atas, **belum diuji di radio**. Emulator tidak menjalankan timer, DAC, dan PTT sungguhan.
- Baru tema Navy yang difoto; tema Day adalah render emulator. Jarak yang sangat jauh (sampai 7 karakter, mis. `20038km`) muat di kolom pada emulator.
- Kolom kanan tanpa tulisan "Distance" / "Bearing" (ruang sempit). OK pada stasiun yang terdengar tidak melakukan apa-apa.
- Radar masih dicapai dengan dua kali tekan lama Back (yang pertama menampilkan layar posisi). Apakah tekan pertama sebaiknya langsung ke radar masih terbuka.
- FX.25 hanya RX; ACK selalu aktif dan maksimal 2 ACK menunggu; paket Mic-E ditampilkan tetapi tidak disimpan di riwayat (perilaku stock). Item menu Theme masih memakai ikon cuaca lama.
- Jika pengaturan Weather Alert sebelumnya ON, boot pertama bisa langsung memilih tema Day (bit tema memakai pengaturan itu); ganti lewat menu Theme.

### Setelah flash

1. Siapkan REV3Z / NUSA GS atau stock sebagai recovery dan pakai prosedur updater yang biasa untuk file `.dat` NUSA. Jangan matikan radio saat flash.
2. Jika RX atau APRS List aneh setelah berpindah antar build, lakukan **Factory Reset / Reset ALL** dahulu.
3. Buka layar stasiun (Back lama di layar utama, UP/DOWN ke stasiun yang terdengar), cek tata letak, tema Day, dan stasiun tanpa posisi.
4. Jika belum: uji **beacon manual** (Fixed uncompressed / compressed, GPS, Mic-E) dan laporkan.

### Kompatibilitas board

Ditujukan hanya untuk **Board V1**. **Board V2:** tetap gunakan REV2K. Jangan flash ke revisi hardware lain sebelum kompatibilitasnya dikonfirmasi secara independen.

### Checksum

Firmware SHA-256:

`6e14b123a67fe669ee59293a34c7fe228d752abd0bce4b5cc16e534d8215008e`

MD5: `8321a618d54a3d971ea28aacb3eff887`

Flashing dengan risiko sendiri. Anda bertanggung jawab atas izin amatir radio dan aturan frekuensi/daya setempat.

Histori dari file dasar sampai build ini ada di `CHANGELOG_GU_to_TN_id.md`.
