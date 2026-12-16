# REV4D / NUSA TJ — Board V1 APRS: receive timestamp in APRS List, two screen themes, demodulator for de-emphasised audio

## English

**REV4D / NUSA TJ** is the latest **feature/test** build for **Baofeng UV-5RM / UV-5RH Pro hardware Board V1** (internal code `5RH-501-NRF`, hardware v1.0.4) using the V2.0.9 firmware family. It is a binary patch over stock `BF_5RH_501_v2_0_9.dat` and the community NUSA GNSS/digipeater-control line, built on top of REV3Z / NUSA GS. It keeps the normal radio functions (FM/AM RX/TX, memories, menus) and all REV3Z features, including the automatic APRS message ACK.

> **Status: TEST / experimental, not yet tested on a radio.** The only parts field-confirmed on the author's radio belong to REV3Z (messages direct and via iGate, automatic ACK). Everything in this release comes from static analysis, firmware emulation (Unicorn) and host simulation. The screenshots below are **emulator renders, not photos of a radio**.

### Download

- `NUSA_UV5RH_BOARDV1_REV4D_GNSS_GU_TIMESTAMP_TJ_TEST.dat` (409,680 bytes, version string `NUSA TJ`)

Same size and header layout as REV3Z (payload 0x64000), which the bootloader accepted on the author's Board V1 radio. Keep REV3Z / NUSA GS (or stock) available as a fallback.

### What is new in this release (TJ)

**Receive time in the APRS List.** Each row of the **APRS List** screen now shows the time the packet was received, `HH:MM:SS`, to the right of the callsign. Colours follow the selected theme.

- The time comes from the GPS, converted with the radio's **Time Zone** menu (Papua = +9); it is computed the same way as the clock on the GPS Info screen.
- It is stored only when **GNSS is On and the GPS has a fix**. Without a fix the time column of that packet stays empty (no made-up numbers).
- The list still holds the 8 most recent packets (one entry per packet; the same station heard twice appears twice, as in stock). The times shift with the list and are removed when you delete one entry or Delete All.
- The time is the latest GPS sentence, so it can lag by up to about 1 s. Times are kept in RAM like the list itself and are lost at power-off. The date is not shown; the station detail screen is unchanged.

![APRS List with receive time, row 1 selected (left Navy, right Day)](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4d/rev4d_aprs_list_row1.png)

![APRS List with receive time, row 2 selected](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4d/rev4d_aprs_list_row2.png)

*Emulator render with sample data. The third row shows a packet received without GPS fix (empty time). A callsign with a two-digit SSID (e.g. `YB1ABC-15`) leaves only about 2 px before the time.*

### Also included (these were never released separately: GT → TH → TI)

**Two screen themes (TH).** Menu → **Theme** (the slot of the removed NOAA Weather): **Navy (General)** for everyday use and **Day (Hi-Con)** with white background and yellow title bars for bright sunlight. Only colours (and a new bold font) change; layouts, positions and functions are the same. The choice is saved in EEPROM. **Wireless Program** and **NOAA Weather** (no Bluetooth / US-only) were removed; their four settings now always read 0.

![Main menu with the Theme item](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4d/rev4d_main_menu_theme.png)

![Theme screen](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4d/rev4d_theme_screen.png)

![VFO main screen](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4d/rev4d_vfo_main.png)

![Numbered menu (Radio Setting)](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4d/rev4d_radio_setting.png)

**Dual-watch background fix (TI).** On the author's radio the previous theme build showed an inverted background (Navy light, Day dark) on the dual watch / dual wait / signal wait main screen, while single-line screens were fine. Cause: the dark-screen detection used two fixed pixels and the "A" tag box covered one of them. It now takes a majority vote over 540 background pixels. Reproduced and verified **in the emulator only**; no photo of the fixed screen exists yet. Colours of other elements on that screen (W/H badges, VOL/SQL bar, Zone box) may still need tuning.

**Demodulator for de-emphasised audio (GT).** Faster AGC release and a 800 Hz–3 kHz band-pass in front of the correlator. TNC Test CD (WA8LMF), packets decoded in host/emulator simulation: Track 2 (de-emphasised) **115 → 836**, Track 1 (flat) 866 → 875 (Direwolf `-F 1` for comparison: 999 on Track 2, 1018 on Track 1). **Not measured on air**; the audio character of your radio is unknown. TX is untouched.

Overview of all screens in both themes:

![All screens, both themes](https://raw.githubusercontent.com/stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS/main/docs/rev4d/rev4d_all_screens_overview.png)

### Verification summary (emulator / simulation, not on a radio)

- Full receive path (AFSK frames fed to the firmware): 11 consecutive packets (more than the 8 slots), correct local time on every entry including midnight wrap (23:59:58 UTC → 08:59:58 at +9), empty time without fix and with GNSS off; delete of entries 3, 0, 7, 5, Delete All, delete on an empty list and a packet after Delete All: the time table always matched the callsigns in the list.
- APRS List screen rendered in both themes with different rows selected.
- Regression against the previous build: menu navigation, settings getter (0 differences), theme (39 of about 6 million pixels differ by one colour level, same as before), automatic ACK 25/25 scenarios. The theme engine is byte-identical to the previous build.
- Extra stack in the packet path: 48 B. RAM used by the time table: 45 B at `0x20011390`, next to the existing ACK and filter blocks (above the stock stack).

### Known limitations

- Not tested on a radio. The GPS time was injected into RAM in the tests (no real NMEA through the UART); the "has a fix" test is the same one the radio's own clock uses (GNSS On + the fix flag set by the NMEA parser), but I did not trace which NMEA sentence sets that flag.
- Dual-watch screen: reconstructed in the emulator, not seen on a real screen.
- The Theme menu item still uses the old weather icon (icons live in external memory).
- FX.25 is receive-only; GNSS lock / cold-start behaviour is unchanged; ACK is always on and at most 2 ACKs can wait; Mic-E packets are displayed but not stored in the history (stock behaviour).
- If the Weather Alert setting was ON before, the first boot may select the Day theme (the theme bit reuses that setting); change it in the Theme menu.

### After flashing

1. Keep REV3Z / NUSA GS or stock available as recovery and use your usual updater procedure for NUSA `.dat` files. Do not power off during flashing.
2. If receive or the APRS list behaves strangely after switching between builds, perform a **Factory Reset / Reset ALL** first.
3. Set **Time Zone** (Papua = +9) and enable **GNSS On**. Receive an APRS packet with a GPS fix, then open the APRS List.
4. Please report what you see (photos welcome), in particular the dual-watch screens in both themes and the APRS List with and without GPS fix.

### Board compatibility

Intended for **Board V1** only. **Board V2:** keep using REV2K. Do not flash to other hardware revisions unless compatibility is confirmed independently.

### Checksums

Firmware SHA-256:

`7b7fa6a0fd6a74023e9677a79fadfc6c2e4de896a67ba22c4510d0fc706d5101`

MD5: `1ca83879326817151ca59d69064b2b23`

Flashing is at your own risk. You are responsible for amateur-radio licensing and local frequency/power rules.

A history from the base file to this build (Indonesian) is in `CHANGELOG_GU_to_TJ_id.md`.

---

## Bahasa Indonesia

**REV4D / NUSA TJ** adalah build **fitur/uji** terbaru untuk **Baofeng UV-5RM / UV-5RH Pro hardware Board V1** (kode internal `5RH-501-NRF`, hardware v1.0.4) dengan keluarga firmware V2.0.9. Ini patch biner di atas stock `BF_5RH_501_v2_0_9.dat` dan jalur NUSA GNSS/kontrol-digipeater, dibangun di atas REV3Z / NUSA GS. Fungsi radio normal (FM/AM RX/TX, memori, menu) dan semua fitur REV3Z, termasuk ACK pesan APRS otomatis, tetap ada.

> **Status: TEST / eksperimental, belum diuji di radio.** Satu-satunya bagian yang sudah dikonfirmasi di radio pembuat adalah milik REV3Z (pesan langsung dan via iGate, ACK otomatis). Semua isi rilis ini berasal dari analisis statis, emulasi firmware (Unicorn), dan simulasi host. Gambar layar di atas adalah **render emulator, bukan foto radio**.

### Unduh

- `NUSA_UV5RH_BOARDV1_REV4D_GNSS_GU_TIMESTAMP_TJ_TEST.dat` (409.680 byte, string versi `NUSA TJ`)

Ukuran dan susunan header sama dengan REV3Z (payload 0x64000), yang diterima bootloader di radio Board V1 pembuat. Siapkan REV3Z / NUSA GS (atau stock) sebagai cadangan.

### Yang baru di rilis ini (TJ)

**Jam penerimaan di APRS List.** Tiap baris layar **APRS List** kini menampilkan jam paket diterima, `HH:MM:SS`, di kanan callsign. Warna mengikuti tema yang dipilih.

- Jam diambil dari GPS dan disesuaikan dengan menu **Time Zone** radio (Papua = +9); cara hitungnya sama dengan jam di layar GPS Info.
- Jam hanya disimpan kalau **GNSS On dan GPS sudah fix**. Tanpa fix, kolom jam paket itu kosong (tidak ada angka palsu).
- Daftar tetap berisi 8 paket terakhir (satu entri per paket; stasiun yang sama terdengar dua kali muncul dua kali, seperti stock). Jam ikut bergeser bersama daftar dan terhapus saat Anda menghapus satu entri atau Delete All.
- Jam berasal dari kalimat GPS terakhir, jadi bisa tertinggal sampai sekitar 1 detik. Jam disimpan di RAM seperti daftarnya, hilang saat radio dimatikan. Tanggal tidak ditampilkan; layar detail stasiun tidak diubah.

Gambar di atas (kiri Navy, kanan Day) adalah render emulator dengan data contoh. Baris ketiga memperlihatkan paket yang diterima tanpa GPS fix (jam kosong). Callsign dengan SSID dua digit (mis. `YB1ABC-15`) hanya menyisakan jarak sekitar 2 piksel ke jam.

### Termasuk juga (belum pernah dirilis terpisah: GT → TH → TI)

**Dua tema layar (TH).** Menu → **Theme** (di tempat NOAA Weather yang dihapus): **Navy (General)** untuk pemakaian umum dan **Day (Hi-Con)** dengan latar putih dan judul kuning untuk di bawah matahari. Yang berubah hanya warna (dan font tebal baru); bentuk, posisi, dan fungsi layar sama. Pilihan tersimpan di EEPROM. **Wireless Program** dan **NOAA Weather** (tanpa Bluetooth / khusus AS) dihapus; keempat pengaturannya kini selalu bernilai 0.

**Perbaikan latar terbalik di dual watch (TI).** Di radio pembuat, build tema sebelumnya menampilkan latar terbalik (Navy terang, Day gelap) pada layar utama dual watch / dual wait / signal wait, sedangkan layar satu baris normal. Penyebab: deteksi layar gelap memakai dua piksel tetap dan kotak label "A" menutupi salah satunya. Sekarang memakai suara terbanyak dari 540 piksel latar. Direproduksi dan diverifikasi **hanya di emulator**; belum ada foto layar yang sudah diperbaiki. Warna elemen lain di layar itu (badge W/H, bar VOL/SQL, kotak Zone) mungkin masih perlu disetel.

**Demodulator untuk audio de-emphasis (GT).** Pelepasan AGC lebih cepat dan band-pass 800 Hz–3 kHz di depan korelator. TNC Test CD (WA8LMF), paket ter-decode pada simulasi host/emulator: Track 2 (de-emphasis) **115 → 836**, Track 1 (datar) 866 → 875 (pembanding Direwolf `-F 1`: 999 di Track 2, 1018 di Track 1). **Belum diukur di udara**; karakter audio radio Anda belum diketahui. TX tidak disentuh.

Gambaran semua layar di kedua tema ada pada gambar "All screens, both themes" di atas.

### Ringkasan verifikasi (emulator / simulasi, bukan di radio)

- Jalur terima penuh (frame AFSK diumpankan ke firmware): 11 paket berturut-turut (lebih dari 8 slot), jam lokal benar di tiap entri termasuk lompat tengah malam (23:59:58 UTC → 08:59:58 pada +9), jam kosong tanpa fix dan saat GNSS off; hapus entri 3, 0, 7, 5, Delete All, hapus saat daftar kosong, dan paket sesudah Delete All: tabel jam selalu cocok dengan callsign di daftar.
- Layar APRS List dirender di kedua tema dengan baris terpilih berbeda.
- Regresi terhadap build sebelumnya: navigasi menu, pembacaan pengaturan (0 selisih), tema (39 dari sekitar 6 juta piksel beda satu tingkat warna, sama seperti sebelumnya), ACK otomatis 25/25 skenario. Mesin tema identik byte-per-byte dengan build sebelumnya.
- Tambahan stack di jalur paket masuk: 48 B. RAM tabel jam: 45 B di `0x20011390`, bersebelahan dengan blok ACK dan filter yang sudah ada (di atas stack stock).

### Keterbatasan yang diketahui

- Belum diuji di radio. Waktu GPS dimasukkan langsung ke RAM saat uji (bukan NMEA asli lewat UART); uji "sudah fix" memakai syarat yang sama dengan jam bawaan radio (GNSS On + penanda fix dari parser NMEA), tetapi saya belum menelusuri kalimat NMEA mana yang menyetel penanda itu.
- Layar dual watch: direkonstruksi di emulator, belum terlihat di layar asli.
- Item menu Theme masih memakai ikon cuaca lama (ikon ada di memori eksternal).
- FX.25 hanya RX; perilaku GNSS lock / cold start tidak diubah; ACK selalu aktif dan maksimal 2 ACK menunggu; paket Mic-E ditampilkan tetapi tidak disimpan di riwayat (perilaku stock).
- Jika pengaturan Weather Alert sebelumnya ON, boot pertama bisa langsung memilih tema Day (bit tema memakai pengaturan itu); ganti lewat menu Theme.

### Setelah flash

1. Siapkan REV3Z / NUSA GS atau stock sebagai recovery dan pakai prosedur updater yang biasa untuk file `.dat` NUSA. Jangan matikan radio saat flash.
2. Jika RX atau APRS List aneh setelah berpindah antar build, lakukan **Factory Reset / Reset ALL** dahulu.
3. Atur **Time Zone** (Papua = +9) dan nyalakan **GNSS On**. Terima paket APRS saat GPS sudah fix, lalu buka APRS List.
4. Mohon laporkan hasilnya (foto sangat membantu), terutama layar dual watch di kedua tema dan APRS List dengan dan tanpa GPS fix.

### Kompatibilitas board

Ditujukan hanya untuk **Board V1**. **Board V2:** tetap gunakan REV2K. Jangan flash ke revisi hardware lain sebelum kompatibilitasnya dikonfirmasi secara independen.

### Checksum

Firmware SHA-256:

`7b7fa6a0fd6a74023e9677a79fadfc6c2e4de896a67ba22c4510d0fc706d5101`

MD5: `1ca83879326817151ca59d69064b2b23`

Flashing dengan risiko sendiri. Anda bertanggung jawab atas izin amatir radio dan aturan frekuensi/daya setempat.

Histori dari file dasar sampai build ini ada di `CHANGELOG_GU_to_TJ_id.md`.
