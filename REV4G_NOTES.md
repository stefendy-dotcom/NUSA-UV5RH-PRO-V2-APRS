# REV4G / NUSA TM — Board V1 APRS: APRS radar screen, boot-picture colour fix, receive timestamp, two themes

## English

**REV4G / NUSA TM** is the latest **feature/test** build for **Baofeng UV-5RM / UV-5RH Pro hardware Board V1** (internal code `5RH-501-NRF`, hardware v1.0.4) using the V2.0.9 firmware family. It is a binary patch over stock `BF_5RH_501_v2_0_9.dat` and the community NUSA GNSS/digipeater-control line, built on top of REV4D / NUSA TJ and REV3Z / NUSA GS. It keeps the normal radio functions (FM/AM RX/TX, memories, menus) and all earlier features: receive time in the APRS List, two screen themes, the demodulator for de-emphasised audio and the automatic APRS message ACK.

> **Status: TEST / experimental.** Field-confirmed on the author's radio so far: REV3Z features (messages direct and via iGate, automatic ACK) and, for this build, that the **radar screen opens** (two-step long Back, see below). Everything else in this release comes from static analysis, firmware emulation (Unicorn) and host simulation and has **not been confirmed on a radio yet**. The screenshots are **emulator renders with sample stations, not photos of a radio**.

### Download

- `NUSA_UV5RH_BOARDV1_REV4G_GNSS_GU_BEACONFIX_TM_TEST.dat` (409,680 bytes, version string `NUSA TM`)

Same size and header layout as REV3Z / REV4D (payload 0x64000), which the bootloader accepted on the author's Board V1 radio. Keep REV3Z / NUSA GS (or stock) available as a fallback.

### What is new compared with REV4D (TJ)

**1. APRS radar screen (TL, carried into TM).** A radar-style plot of the stations heard, with yourself in the centre, North up, two range rings and the selected station highlighted.

How to open it:

1. On the main screen, **long-press Back (the red key)** → the GPS position / compass **Member screen** (existing behaviour).
2. On that screen, **long-press Back again** → the **radar**.

Keys on the radar:

- **UP / DOWN** — zoom: 2, 5, 10, 20, 50, 100, 200, 500 km (the range is chosen automatically on entry so the heard stations fit).
- **OK** — select the next station. The bottom bar shows its callsign, distance (km) and bearing (°); the title shows `Radar <range> <selected>/<count>`.
- **Back** — return to the main screen. **Long Back** — return to the Member screen.

Notes on the radar:

- **Own position:** with **Fixed Beacon** the radar uses the fixed coordinates from the menu, so **no GPS lock is needed**. With **GPS Beacon** it needs a GPS fix; without one it shows `No position`.
- Only stations whose packet **contains a position** are drawn (at most 39, taken from the APRS station list). If there are none it shows `No stations`. Mic-E packets are not stored in the history (stock behaviour), so they do not appear.
- Whether the radar redraws by itself while it stays open (new station heard) was not tested.
- Both themes are supported (Navy and Day).

![Radar screen in Navy and Day themes (emulator render)](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4g/rev4g_radar_both_themes.png)

![Radar, Navy theme](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4g/rev4g_radar_navy.png)

![Radar, Day theme](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4g/rev4g_radar_day.png)

*Emulator renders with example callsigns, not photos. Only the fact that the radar screen opens through the two-step long Back has been seen on a real radio; what it draws there has not been reported yet.*

**2. Boot-picture colour fix (TK).** In REV4D the boot picture was shown in black and white instead of colour. This is fixed in the emulator (the boot path is now pass-through again); **not yet confirmed on a radio**.

**3. Fixed Beacon fix (TM).** An intermediate private test build (REV4F / NUSA TL, **never published**) broke the **Fixed Beacon**: PTT stayed on and no AFSK was sent. Cause: to make room for the radar I overwrote a 240-byte stock routine (`0x08005b4c`) that formats the fixed latitude/longitude; it is called through an address built from `movw`/`movt`, which my reference scan did not read, so I wrongly treated it as unused. REV4G restores that routine byte-for-byte and places the radar code in blocks that are really unused (leftover old demodulator, two unused 64-bit division library routines, free tail of the modem extension). The scan now understands `movw`/`movt` pairs and IT blocks. REV4D, REV4E and REV3Z were not affected; this release is the first to contain the radar **and** a working beacon in the emulator.

### Also included (from REV4D / TJ and earlier)

- **Receive time in the APRS List** (`HH:MM:SS` next to each callsign, from the GPS with the radio's Time Zone; stored only when GNSS is On and the GPS has a fix; otherwise empty).
- **Two screen themes**: Menu → **Theme**: *Navy (General)* and *Day (Hi-Con)*. **Wireless Program** and **NOAA Weather** were removed.
- **Dual-watch background fix** and a **demodulator** for de-emphasised audio (TNC Test CD Track 2: 115 → 836 decoded in simulation; not measured on air).
- Everything from REV3Z: new AX.25 modem (bit-correction, FX.25 RX), iGate third-party unwrap, **automatic APRS message ACK**, Encode Type (Uncompressed / Compressed / Mic-E), Fixed/GPS Beacon, SmartBeaconing, multi-constellation GNSS, distance/bearing and APRS station list.

### Verification summary (emulator / simulation, not on a radio)

- **Beacon packets:** five cases (Fixed uncompressed, Fixed compressed, GPS, Mic-E, other type) give frames byte-identical to REV4E.
- **Real AFSK modulator run up to the DAC output** (sample-clock ticks simulated): all four beacon types decode correctly in Direwolf (e.g. `YF9UAG-7>APAT81,WIDE1-1:!0252.16S/14036.80E>/A=000000NUSA test`) and the DAC sample stream is bit-identical to REV4E. In REV4F the same test for Fixed Beacon produced zero samples.
- **Execution coverage on REV4E** (beacon, receive + ACK in 25 scenarios, APRS List time, menu navigation): not one instruction ran in the blocks that REV4G reuses; the formatter that was overwritten in REV4F did run (control that the measurement works).
- **Regression:** automatic ACK 25/25 scenarios; demodulator identical to REV4E on 120 frames; radar 14/14 behaviour tests and the full key flow; theme screen fuzz, 400 sequences without error; LCD test 148 frames with 39 pixels differing by one colour level (same as before); boot pass-through OK; APRS List time tests OK. Radar images are pixel-identical to the REV4F render in both themes.

### Known limitations

- **Not tested on a radio** apart from what is stated above. The emulator does not run the real timers, DAC and PTT; the modulator was tested with simulated sample ticks.
- The exact key sequence of your manual beacon was not reproduced key by key; what was tested is the packet builder and modulator that all beacons use. Coverage evidence only covers the scenarios that were run.
- The radar's drawing on real hardware, whether it should auto-refresh, and the boot-picture fix are unconfirmed.
- The radar is reached with two long presses of Back (the first shows the GPS Member screen). Whether the first press should go straight to the radar is open.
- FX.25 is receive-only; GNSS lock / cold-start behaviour is unchanged; ACK is always on and at most 2 ACKs can wait; Mic-E packets are displayed but not stored in the history (stock behaviour).
- The Theme menu item still uses the old weather icon (icons live in external memory).
- If the Weather Alert setting was ON before, the first boot may select the Day theme (the theme bit reuses that setting); change it in the Theme menu.

### After flashing

1. Keep REV3Z / NUSA GS or stock available as recovery and use your usual updater procedure for NUSA `.dat` files. Do not power off during flashing.
2. If receive or the APRS list behaves strangely after switching between builds, perform a **Factory Reset / Reset ALL** first.
3. Test, in this order: **manual beacon with Fixed Beacon** (uncompressed, then compressed — PTT must release and the packet should appear on iGate / aprs.fi), then **GPS Beacon** and **Mic-E**.
4. Test the **radar**: hear a few stations that send positions, then long Back (main screen) and long Back again (Member screen).
5. Please report what you see (photos welcome), especially the radar screen, the boot picture and the beacons.

### Board compatibility

Intended for **Board V1** only. **Board V2:** keep using REV2K. Do not flash to other hardware revisions unless compatibility is confirmed independently.

### Checksums

Firmware SHA-256:

`34192d0eef9ca8ab94d57e93dd4c28fc89382786a4f6a8d2638268b7c5cd80d0`

MD5: `6c61c11819102b5d95f2d81f6a3d0769`

Flashing is at your own risk. You are responsible for amateur-radio licensing and local frequency/power rules.

A history from the base file to this build (Indonesian) is in `CHANGELOG_GU_to_TM_id.md`.

---

## Bahasa Indonesia

**REV4G / NUSA TM** adalah build **fitur/uji** terbaru untuk **Baofeng UV-5RM / UV-5RH Pro hardware Board V1** (kode internal `5RH-501-NRF`, hardware v1.0.4) dengan keluarga firmware V2.0.9. Ini patch biner di atas stock `BF_5RH_501_v2_0_9.dat` dan jalur NUSA GNSS/kontrol-digipeater, dibangun di atas REV4D / NUSA TJ dan REV3Z / NUSA GS. Fungsi radio normal (FM/AM RX/TX, memori, menu) dan semua fitur sebelumnya tetap ada: jam penerimaan di APRS List, dua tema layar, demodulator untuk audio de-emphasis, dan ACK pesan APRS otomatis.

> **Status: TEST / eksperimental.** Yang sudah dikonfirmasi di radio pembuat sejauh ini: fitur REV3Z (pesan langsung dan via iGate, ACK otomatis) dan, untuk build ini, **layar radar bisa dibuka** (tekan lama Back dua kali, lihat di bawah). Sisanya berasal dari analisis statis, emulasi firmware (Unicorn), dan simulasi host dan **belum dikonfirmasi di radio**. Gambar layar adalah **render emulator dengan stasiun contoh, bukan foto radio**.

### Unduh

- `NUSA_UV5RH_BOARDV1_REV4G_GNSS_GU_BEACONFIX_TM_TEST.dat` (409.680 byte, string versi `NUSA TM`)

Ukuran dan susunan header sama dengan REV3Z / REV4D (payload 0x64000), yang diterima bootloader di radio Board V1 pembuat. Siapkan REV3Z / NUSA GS (atau stock) sebagai cadangan.

### Yang baru dibanding REV4D (TJ)

**1. Layar radar APRS (TL, terbawa ke TM).** Plot gaya radar untuk stasiun yang terdengar: posisi Anda di tengah, Utara di atas, dua cincin jarak, dan stasiun terpilih diberi sorot.

Cara membukanya:

1. Di layar utama, **tekan lama Back (tombol merah)** → **layar Member** berisi posisi GPS dan kompas (perilaku yang sudah ada).
2. Di layar itu, **tekan lama Back sekali lagi** → **radar**.

Tombol di radar:

- **UP / DOWN** — zoom: 2, 5, 10, 20, 50, 100, 200, 500 km (jangkauan dipilih otomatis saat masuk agar stasiun yang terdengar muat).
- **OK** — pilih stasiun berikutnya. Bar bawah menampilkan callsign, jarak (km), dan arah (°); judul menampilkan `Radar <jangkauan> <terpilih>/<jumlah>`.
- **Back** — kembali ke layar utama. **Back lama** — kembali ke layar Member.

Catatan radar:

- **Posisi sendiri:** pada **Fixed Beacon** radar memakai koordinat tetap dari menu, jadi **tidak perlu GPS lock**. Pada **GPS Beacon** radar butuh GPS fix; tanpa fix tampil `No position`.
- Hanya stasiun yang paketnya **memuat posisi** yang digambar (maksimal 39, dari daftar stasiun APRS). Jika tidak ada, tampil `No stations`. Paket Mic-E tidak disimpan di riwayat (perilaku stock), jadi tidak muncul.
- Apakah radar menggambar ulang sendiri selama tetap terbuka (ada stasiun baru terdengar) belum diuji.
- Kedua tema (Navy dan Day) didukung.

Gambar di atas adalah render emulator dengan callsign contoh, bukan foto. Yang sudah terlihat di radio asli hanya bahwa layar radar terbuka lewat dua kali tekan lama Back; isi gambarnya di radio belum dilaporkan.

**2. Perbaikan warna gambar boot (TK).** Di REV4D gambar boot tampil hitam-putih, bukan berwarna. Sudah diperbaiki di emulator (jalur boot kembali pass-through); **belum dikonfirmasi di radio**.

**3. Perbaikan Fixed Beacon (TM).** Build uji pribadi perantara (REV4F / NUSA TL, **tidak pernah dirilis**) merusak **Fixed Beacon**: PTT menyala terus dan tidak ada AFSK terkirim. Penyebab: demi tempat untuk radar saya menimpa rutin stock 240 byte (`0x08005b4c`) yang memformat lintang/bujur tetap; rutin itu dipanggil lewat alamat yang disusun dari `movw`/`movt`, yang tidak dibaca pemindai referensi saya, sehingga saya keliru menganggapnya tidak terpakai. REV4G mengembalikan rutin itu persis byte demi byte dan menaruh kode radar di blok yang benar-benar tidak terpakai (sisa demodulator lama, dua rutin pustaka pembagian 64-bit yang tidak dipakai, ekor kosong ekstensi modem). Pemindai kini memahami pasangan `movw`/`movt` dan blok IT. REV4D, REV4E, dan REV3Z tidak terpengaruh; rilis ini yang pertama berisi radar **dan** beacon yang bekerja di emulator.

### Termasuk juga (dari REV4D / TJ dan sebelumnya)

- **Jam penerimaan di APRS List** (`HH:MM:SS` di samping callsign, dari GPS dengan Time Zone radio; disimpan hanya saat GNSS On dan GPS fix; selain itu kosong).
- **Dua tema layar**: Menu → **Theme**: *Navy (General)* dan *Day (Hi-Con)*. **Wireless Program** dan **NOAA Weather** dihapus.
- **Perbaikan latar dual watch** dan **demodulator** untuk audio de-emphasis (TNC Test CD Track 2: 115 → 836 ter-decode di simulasi; belum diukur di udara).
- Semua dari REV3Z: modem AX.25 baru (koreksi bit, FX.25 RX), pembongkaran third-party iGate, **ACK pesan APRS otomatis**, Encode Type (Uncompressed / Compressed / Mic-E), Fixed/GPS Beacon, SmartBeaconing, GNSS multi-konstelasi, jarak/arah, dan daftar stasiun APRS.

### Ringkasan verifikasi (emulator / simulasi, bukan di radio)

- **Paket beacon:** lima kasus (Fixed uncompressed, Fixed compressed, GPS, Mic-E, tipe lain) menghasilkan frame identik byte demi byte dengan REV4E.
- **Modulator AFSK asli dijalankan sampai keluaran DAC** (tick sampel disimulasikan): keempat jenis beacon di-decode benar oleh Direwolf (contoh: `YF9UAG-7>APAT81,WIDE1-1:!0252.16S/14036.80E>/A=000000NUSA test`) dan aliran sampel DAC identik bit demi bit dengan REV4E. Di REV4F uji yang sama untuk Fixed Beacon menghasilkan nol sampel.
- **Cakupan eksekusi pada REV4E** (beacon, terima + ACK 25 skenario, jam APRS List, navigasi menu): tidak satu pun instruksi di blok yang dipakai ulang REV4G dieksekusi; formatter yang tertimpa di REV4F dieksekusi (kontrol bahwa pengukurannya bekerja).
- **Regresi:** ACK otomatis 25/25 skenario; decoder identik dengan REV4E pada 120 frame; radar 14/14 uji perilaku dan alur tombol lengkap; fuzz layar tema 400 urutan tanpa galat; uji LCD 148 frame dengan 39 piksel beda satu tingkat warna (sama seperti sebelumnya); boot pass-through OK; uji jam APRS List OK. Gambar radar identik piksel demi piksel dengan render REV4F di kedua tema.

### Keterbatasan yang diketahui

- **Belum diuji di radio**, kecuali yang disebut di atas. Emulator tidak menjalankan timer, DAC, dan PTT sungguhan; modulator diuji dengan tick sampel simulasi.
- Urutan tombol beacon manual Anda tidak direproduksi tombol demi tombol; yang diuji adalah pembentuk paket dan modulator yang dipakai semua beacon. Bukti cakupan hanya berlaku untuk skenario yang dijalankan.
- Tampilan radar di hardware asli, apakah perlu refresh otomatis, dan perbaikan gambar boot belum terkonfirmasi.
- Radar dicapai dengan dua kali tekan lama Back (yang pertama menampilkan layar Member GPS). Apakah tekan pertama sebaiknya langsung ke radar masih terbuka.
- FX.25 hanya RX; perilaku GNSS lock / cold start tidak diubah; ACK selalu aktif dan maksimal 2 ACK menunggu; paket Mic-E ditampilkan tetapi tidak disimpan di riwayat (perilaku stock).
- Item menu Theme masih memakai ikon cuaca lama (ikon ada di memori eksternal).
- Jika pengaturan Weather Alert sebelumnya ON, boot pertama bisa langsung memilih tema Day (bit tema memakai pengaturan itu); ganti lewat menu Theme.

### Setelah flash

1. Siapkan REV3Z / NUSA GS atau stock sebagai recovery dan pakai prosedur updater yang biasa untuk file `.dat` NUSA. Jangan matikan radio saat flash.
2. Jika RX atau APRS List aneh setelah berpindah antar build, lakukan **Factory Reset / Reset ALL** dahulu.
3. Uji berurutan: **beacon manual dengan Fixed Beacon** (uncompressed, lalu compressed — PTT harus lepas dan paket muncul di iGate / aprs.fi), lalu **GPS Beacon** dan **Mic-E**.
4. Uji **radar**: dengarkan beberapa stasiun yang mengirim posisi, lalu tekan lama Back (layar utama) dan tekan lama Back lagi (layar Member).
5. Mohon laporkan hasilnya (foto sangat membantu), terutama layar radar, gambar boot, dan beacon.

### Kompatibilitas board

Ditujukan hanya untuk **Board V1**. **Board V2:** tetap gunakan REV2K. Jangan flash ke revisi hardware lain sebelum kompatibilitasnya dikonfirmasi secara independen.

### Checksum

Firmware SHA-256:

`34192d0eef9ca8ab94d57e93dd4c28fc89382786a4f6a8d2638268b7c5cd80d0`

MD5: `6c61c11819102b5d95f2d81f6a3d0769`

Flashing dengan risiko sendiri. Anda bertanggung jawab atas izin amatir radio dan aturan frekuensi/daya setempat.

Histori dari file dasar sampai build ini ada di `CHANGELOG_GU_to_TM_id.md`.
