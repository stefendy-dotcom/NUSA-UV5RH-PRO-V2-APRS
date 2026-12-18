# NUSA UV-5RH PRO V2 APRS Firmware

Custom APRS firmware project for **Baofeng UV-5RM / UV-5RH Board V1 and tested Board V2 variants** using the **V2.0.9 firmware family**. Select the firmware by hardware board revision below.

## Hardware board compatibility — read before flashing

| Hardware board | Firmware to use | Current status |
|---|---|---|
| **UV-5RM / UV-5RH Board V1** | **REV3B CLEAN / NUSA 3B** | Current clean APRS Message release; preserves the successful REV3A receive logic and includes the matching clean codeplug |
| **UV-5RM / UV-5RH Board V1** | **REV4H / NUSA TN** *(TEST)* | Latest feature/test release (new screen layout seen on a radio; rest not yet radio-tested): heard-station screen on **one page, two columns** (Longitude/Latitude left; compass, distance and bearing right), plus everything from REV4G, REV4D and REV3Z |
| **UV-5RM / UV-5RH Board V1** | **REV4G / NUSA TM** *(TEST)* | Previous feature/test release (radar screen opens on a radio; rest not yet radio-tested): **APRS radar screen**, boot-picture colour fix, Fixed Beacon fix, plus everything from REV4D and REV3Z |
| **UV-5RM / UV-5RH Board V1** | **REV4D / NUSA TJ** *(TEST)* | Older feature/test release (not yet tested on a radio): **receive time in the APRS List**, two screen themes (Navy / Day), demodulator for de-emphasised audio; includes everything from REV3Z; boot picture is black and white (fixed in REV4G) |
| **UV-5RM / UV-5RH Board V1** | **REV3Z / NUSA GS** *(TEST)* | Oldest feature/test release (ACK field-confirmed): new AX.25 modem (bit-correction, FX.25 RX), iGate third-party unwrap, **automatic APRS message ACK** |
| **UV-5RM / UV-5RH Board V2** | **REV2K** | Current known-working choice for Board V2 based on field testing |

> **Important:** “Board V1 / Board V2” means the **hardware board revision**. This is different from the **V2.0.9 firmware family** name.
>
> A Board V2 field report found REV2K working normally with APRS List, good RX, backlight behavior, and GNSS lock, while later REV2P/REV2R/REV2S showed regressions on that tested Board V2 unit. Therefore **Board V2 users should use REV2K for now**. REV2V / NUSA 2V is the latest field-tested feature release for **Board V1**, while REV2R / NUSA 2R remains the Board V1 development/recovery baseline.
>
> Hardware variants may differ. Keep the original stock firmware available for recovery.

### Bahasa Indonesia

| Revisi hardware | Firmware yang digunakan | Status saat ini |
|---|---|---|
| **UV-5RM / UV-5RH Board V1** | **REV3B CLEAN / NUSA 3B** | Rilis APRS Message clean saat ini; mempertahankan logic RX REV3A yang berhasil diuji dan disertai codeplug clean yang sesuai |
| **UV-5RM / UV-5RH Board V1** | **REV4H / NUSA TN** *(TEST)* | Rilis fitur/uji terbaru (tata letak layar baru sudah terlihat di radio; sisanya belum diuji di radio): layar stasiun yang terdengar **satu halaman, dua kolom** (kiri Longitude/Latitude; kanan kompas, jarak, dan bearing), plus semua fitur REV4G, REV4D, dan REV3Z |
| **UV-5RM / UV-5RH Board V1** | **REV4G / NUSA TM** *(TEST)* | Rilis fitur/uji sebelumnya (layar radar sudah terbuka di radio; sisanya belum diuji di radio): **layar radar APRS**, perbaikan warna gambar boot, perbaikan Fixed Beacon, plus semua fitur REV4D dan REV3Z |
| **UV-5RM / UV-5RH Board V1** | **REV4D / NUSA TJ** *(TEST)* | Rilis fitur/uji lama (belum diuji di radio): **jam penerimaan di APRS List**, dua tema layar (Navy / Day), demodulator untuk audio de-emphasis; mencakup semua fitur REV3Z; gambar boot hitam-putih (diperbaiki di REV4G) |
| **UV-5RM / UV-5RH Board V1** | **REV3Z / NUSA GS** *(TEST)* | Rilis fitur/uji tertua (ACK terbukti di radio): modem AX.25 baru (koreksi bit, FX.25 RX), pembongkaran third-party iGate, **ACK pesan APRS otomatis** |
| **UV-5RM / UV-5RH Board V2** | **REV2K** | Pilihan yang saat ini diketahui bekerja pada Board V2 berdasarkan pengujian lapangan |

> **Penting:** “Board V1 / Board V2” adalah **revisi hardware/PCB**, bukan nama keluarga firmware **V2.0.9**.
>
> Pada laporan pengujian Board V2, REV2K bekerja normal untuk APRS List, RX, backlight, dan GNSS, sedangkan REV2P/REV2R/REV2S mengalami regresi pada unit Board V2 yang diuji. Karena itu **pengguna Board V2 disarankan menggunakan REV2K untuk saat ini**. REV2V / NUSA 2V adalah feature release terbaru yang sudah diuji untuk **Board V1**, sedangkan REV2R / NUSA 2R tetap menjadi baseline pengembangan/recovery Board V1.
>
> Karena terdapat beberapa varian hardware, selalu simpan firmware original sebagai recovery.

Current firmware files:

- `NUSA_UV5RH_BOARDV1_REV3B_CLEAN_APRS_MESSAGE.dat` — current **Board V1 REV3B CLEAN / NUSA 3B** APRS Message firmware
- `NUSA_REV3B_BOARDV1_CLEAN_SAFE.xlc` — matching **clean Board V1 codeplug** recommended for REV3B
- `NUSA_UV5RH_BOARDV1_REV4H_GNSS_GU_ONEPAGE_TN_TEST.dat` — latest **Board V1 feature/test release** / NUSA TN (heard-station screen on one page, two columns)
- `NUSA_UV5RH_BOARDV1_REV4G_GNSS_GU_BEACONFIX_TM_TEST.dat` — previous **Board V1 feature/test release** / NUSA TM (APRS radar screen, Fixed Beacon fix)
- `NUSA_UV5RH_BOARDV1_REV4D_GNSS_GU_TIMESTAMP_TJ_TEST.dat` — older **Board V1 feature/test release** / NUSA TJ (receive time in APRS List, two themes)
- `NUSA_UV5RH_BOARDV1_REV3Z_GNSS_GU_AUTO_ACK_GS_TEST.dat` — oldest **Board V1 feature/test release** / NUSA GS (automatic message ACK, field-confirmed)
- `NUSA_UV5RH_PRO_V2_REV2K_APRS_PACKET_DETAIL.dat` — current known-working choice for **Board V2** and stable APRS packet-detail baseline
- `NUSA_UV5RH_PRO_V2_REV2R_APRS_CTRL_FIX_BOARDV1.dat` — **Board V1 baseline/recovery** / NUSA 2R
- `NUSA_UV5RH_BOARDV1_REV2V_MANUAL_BEACON_OEM_QUEUE.dat` — latest field-tested **Board V1 feature release** / NUSA 2V

## Current Board V1 release: REV3B CLEAN / NUSA 3B

REV3B CLEAN consolidates the Board V1 APRS Message work into one reproducible release and ships with the **matching clean codeplug**.

Download/use these together:

- `NUSA_UV5RH_BOARDV1_REV3B_CLEAN_APRS_MESSAGE.dat`
- `NUSA_REV3B_BOARDV1_CLEAN_SAFE.xlc`

The functional REV3A logic retained by REV3B displayed APRS Message bodies of **18, 19, 20 and 24 characters** during Board V1 testing on a clear RF channel. REV3B changes only the displayed version label from the successful REV3A binary. The APRS Message TX path remains the OEM type-6 / Message builder path; that relevant path was also field-tested over RF with a Board V1 REV2S sender. Long-SK2 manual beacon retains the field-tested REV2V OEM queue method.

**Important:** first test REV3B with the supplied clean codeplug. Old/malformed APRS codeplug data was shown during development to produce misleading empty-list and stability symptoms.

See `REV3B_NOTES.md` and `REV3B_CODEPLUG.md` for bilingual details and checksums.

## Latest Board V1 feature/test release: REV4H / NUSA TN

REV4H / NUSA TN is a **TEST** build on top of REV4G / NUSA TM (all earlier features stay: APRS radar screen, Fixed Beacon fix, receive time in the APRS List, two themes, automatic APRS message ACK). It changes one screen:

- **Heard-station screen on ONE page, two columns** — before: two pages (OK switched between Longitude/Latitude and Distance/Bearing). Now: **left column** Longitude and Latitude (unchanged), **right column** the compass on top with the **distance** and the **bearing** below it. OK on a heard station does nothing; UP/DOWN, Back and long Back (radar) are unchanged; the own-position page is unchanged.

![Station screen on the radio (photo)](docs/rev4h/rev4h_photo_radio.jpg)

![Before and now, Navy and Day themes (emulator render)](docs/rev4h/rev4h_before_after_emulator.png)

**Status:** the photo above is from the author's radio (Navy theme) and shows the new layout; the rest of this build is **not yet confirmed on a radio**, and the Day-theme picture is an emulator render. See `REV4H_NOTES.md` for bilingual details, limitations and checksums, and `CHANGELOG_GU_to_TN_id.md` for the build history (Indonesian).

**Indonesia:** REV4H / NUSA TN adalah build **TEST** di atas REV4G / NUSA TM (semua fitur sebelumnya tetap). Perubahannya satu layar: **layar stasiun yang terdengar jadi satu halaman, dua kolom** — kiri Longitude dan Latitude (tidak berubah), kanan kompas di atas dengan **jarak** dan **bearing** di bawahnya. OK pada stasiun tidak melakukan apa-apa; UP/DOWN, Back, dan Back lama (radar) tidak berubah; halaman posisi sendiri tidak berubah. Foto di atas dari radio pembuat (tema Navy); selebihnya **belum dikonfirmasi di radio**, dan gambar tema Day adalah render emulator. Detail dan checksum ada di `REV4H_NOTES.md`.

## Previous Board V1 feature/test release: REV4G / NUSA TM

REV4G / NUSA TM is a **TEST** build on top of REV4D / NUSA TJ and REV3Z / NUSA GS (all earlier features stay, including the automatic APRS message ACK). It adds:

- **APRS radar screen** — main screen: long Back → GPS position / compass screen, long Back again → radar of the heard stations (UP/DOWN zoom 2–500 km, OK next station, Back exit). With **Fixed Beacon** the fixed coordinates are used (no GPS lock needed); with **GPS Beacon** a GPS fix is required.
- **Boot-picture colour fix** — REV4D showed the boot picture in black and white (fixed in the emulator).
- **Fixed Beacon fix** — an unreleased intermediate test build (REV4F) broke the Fixed Beacon (PTT stuck, no AFSK) because the radar code overwrote a routine that formats the fixed coordinates; REV4G restores it byte-for-byte (checked in the emulator up to the DAC output with Direwolf).

![Radar screen, Navy and Day themes (emulator render)](docs/rev4g/rev4g_radar_both_themes.png)

**Status:** the radar screen has been seen to open on the author's radio; the rest of this build is **not yet confirmed on a radio**. The screenshots are emulator renders with sample stations, not photos. See `REV4G_NOTES.md` for bilingual details, limitations and checksums, and `CHANGELOG_GU_to_TM_id.md` for the build history (Indonesian).

**Indonesia:** REV4G / NUSA TM adalah build **TEST** di atas REV4D / NUSA TJ dan REV3Z / NUSA GS dengan **layar radar APRS** (tekan lama Back di layar utama → layar posisi GPS/kompas, tekan lama lagi → radar), perbaikan warna gambar boot, dan perbaikan **Fixed Beacon** (build uji perantara REV4F yang tidak dirilis membuat PTT macet). Layar radar sudah terlihat terbuka di radio pembuat; sisanya **belum dikonfirmasi di radio**, dan gambar adalah render emulator. Detail dan checksum ada di `REV4G_NOTES.md`.

## Older Board V1 feature/test release: REV4D / NUSA TJ

REV4D / NUSA TJ is a **TEST** build on top of REV3Z / NUSA GS (all REV3Z features stay, including the automatic APRS message ACK). It adds:

- **Receive time in the APRS List** — each row shows `HH:MM:SS` of the moment the packet was received, taken from the GPS (with the radio's Time Zone menu) and stored only when GNSS is On and the GPS has a fix; otherwise the time stays empty.
- **Two screen themes** — Menu → Theme: *Navy (General)* and *Day (Hi-Con)*; Wireless Program and NOAA Weather were removed.
- **Dual-watch background fix** and a **demodulator** tuned for de-emphasised audio (TNC Test CD Track 2: 115 → 836 decoded in simulation).

![APRS List with receive time](docs/rev4d/rev4d_aprs_list_row1.png)

**Status: not yet tested on a radio.** The screenshots are emulator renders, not photos. See `REV4D_NOTES.md` for bilingual details, limitations and checksums, and `CHANGELOG_GU_to_TJ_id.md` for the build history (Indonesian).

**Indonesia:** REV4D / NUSA TJ adalah build **TEST** di atas REV3Z / NUSA GS dengan jam penerimaan paket di APRS List (dari GPS, hanya saat GPS fix), dua tema layar, perbaikan latar dual watch, dan demodulator untuk audio de-emphasis. **Belum diuji di radio**; gambar adalah render emulator. Detail dan checksum ada di `REV4D_NOTES.md`.

## Oldest Board V1 feature/test release: REV3Z / NUSA GS

REV3Z / NUSA GS is a **TEST** build on the NUSA GNSS/digipeater-control line (not derived from REV3B). It adds:

- **Automatic APRS message ACK** — a numbered message (`text{123`) addressed to your callsign is answered with `ack123` about 2 seconds later, also for messages relayed by an iGate (the ACK goes to the original sender over RF).
- **New AX.25 receive modem** with bit-level HDLC, soft bit-correction and FX.25 receive (emulator results; not measured on air).
- **iGate third-party unwrap** — messages/positions relayed by an iGate are shown as packets from the original sender.
- Encode Type (Uncompressed / Compressed / Mic-E), Fixed/GPS Beacon, SmartBeaconing, multi-constellation GNSS, distance/bearing and APRS station list.

**Field-confirmed on the author's Board V1 radio:** messages direct and via iGate are displayed correctly and the automatic ACK is transmitted. The file is larger than stock (409,680 bytes) and was accepted by the bootloader. ACK is always on (no menu switch yet); FX.25 is receive-only; GNSS lock behaviour is unchanged.

See `REV3Z_NOTES.md` for bilingual details, limitations and checksums.

**Indonesia:** REV3Z / NUSA GS adalah build **TEST** untuk Board V1 dengan ACK pesan APRS otomatis (juga untuk pesan via iGate), modem AX.25 baru dan pembongkaran third-party iGate. Sudah dikonfirmasi di radio Board V1 pembuat: pesan langsung/via iGate tampil benar dan ACK otomatis terkirim. Detail dan checksum ada di `REV3Z_NOTES.md`.

## Previous Board V1 feature release: REV2V / NUSA 2V

REV2V is built directly from the **REV2R / NUSA 2R Board V1 baseline** and adds a corrected manual APRS beacon.

**Field-confirmed:** with APRS Ctrl ON, **Long SK2 / PF2 transmits one APRS beacon over RF**. Unlike the earlier REV2S experiment, REV2V does not call the Bell-202/APRS builder directly from the key handler. It requests the beacon through the OEM APRS queue/radio state machine so the normal RF TX preparation is performed.

- **Board V1 baseline/recovery:** REV2R / NUSA 2R
- **Board V1 latest field-tested feature release:** REV2V / NUSA 2V
- **Board V2:** continue using REV2K

See `REV2V_NOTES.md` for bilingual details.

> **BOARD COMPATIBILITY — IMPORTANT:** REV2R / NUSA 2R is intended for **Baofeng UV-5RM / UV-5RH board V1** units that are already known to accept the **V2.0.9 firmware family**. The `V2` wording in the project/file history refers to the **V2.0.9 firmware family**, not to a board-V2 hardware revision. **Do not flash REV2R to a different board/hardware revision unless compatibility has been independently confirmed.**

---

## English

### Overview

REV2K is a stability-focused APRS receive build for the Baofeng UV-5RH PRO V2. It was developed from the V2.0.9 firmware family and keeps the normal radio functions while improving the APRS receive/list/detail path.

### Main features

- APRS Bell 202 / AX.25 receive support.
- APRS List reception retained.
- Received station callsign can be shown in the APRS interface.
- APRS packet details can be opened from the APRS List using MENU/Confirm.
- Position packet handling retained.
- Mic-E packet handling retained.
- Normal FM radio operation retained.
- Existing V2-series backlight correction retained.
- Designed as the stable base for further NUSA APRS development.

### Field-test status

REV2K has been tested on compatible UV-5RH PRO V2 hardware and is the stable reference build used for continued development. During testing, APRS packets could be received, stations appeared in APRS List, and packet/station detail could be opened without the hang/reboot behavior seen in several earlier experimental builds.

### Known limitations

- APRS message/SMS receive is **not considered solved in REV2K**. Message receive work is being developed separately.
- APRS Object detail support is not complete in REV2K.
- REV2K is **not a digipeater** and **not an iGate**.
- Do not assume compatibility with UV-5RH/5RM hardware revisions that use a different firmware architecture.

### Compatibility

Target:

- **Baofeng UV-5RM / UV-5RH board V1**.
- Unit must already be compatible with the **V2.0.9 firmware family**.
- Firmware package size: 401,488 bytes.

**Not intended for unverified board V2/V3 or other hardware revisions.**

This project must not be treated as interchangeable with UV-K5 or other BK4819-based projects. The UV-5RH PRO exists in multiple hardware/firmware variants.

### Flashing / recovery

Keep a known-good original V2.0.9 firmware file available before flashing any experimental firmware.

Recommended checks after flashing:

1. Verify normal boot.
2. Verify FM RX and TX.
3. Verify keypad and menu operation.
4. Verify APRS RX.
5. Open APRS List and packet detail.

If the receiver behaves abnormally after testing another experimental build, perform a **Factory Reset / Reset ALL** before concluding that the radio hardware is damaged. During development, a receiver state/configuration problem was successfully recovered by factory reset.

### Warning

Custom firmware is experimental and flashing is performed at the user's own risk. Always keep a known-good recovery firmware and use the correct updater procedure for the exact hardware revision.

---

## Bahasa Indonesia

### Gambaran Umum

REV2K adalah firmware APRS yang berfokus pada kestabilan penerimaan untuk **Baofeng UV-5RH PRO V2**. Firmware ini dikembangkan dari keluarga firmware V2.0.9 dan mempertahankan fungsi radio normal sambil memperbaiki jalur penerimaan, APRS List, dan tampilan detail packet APRS.

### Fitur utama

- Mendukung penerimaan APRS Bell 202 / AX.25.
- APRS List tetap berfungsi.
- Callsign stasiun yang diterima dapat tampil pada antarmuka APRS.
- Detail packet/stasiun dapat dibuka dari APRS List menggunakan MENU/Confirm.
- Penerimaan packet posisi tetap dipertahankan.
- Penerimaan Mic-E tetap dipertahankan.
- Fungsi radio FM normal tetap dipertahankan.
- Perbaikan backlight dari seri V2 tetap dipertahankan.
- Digunakan sebagai basis stabil untuk pengembangan firmware NUSA APRS berikutnya.

### Status pengujian lapangan

REV2K telah diuji pada hardware UV-5RH PRO V2 yang kompatibel dan menjadi firmware referensi stabil untuk pengembangan lanjutan. Dalam pengujian, packet APRS dapat diterima, stasiun dapat muncul di APRS List, dan detail packet/stasiun dapat dibuka tanpa gejala hang/reboot seperti yang terjadi pada beberapa build eksperimen sebelumnya.

### Keterbatasan yang diketahui

- Penerimaan **APRS Message/SMS belum dianggap selesai pada REV2K**. Perbaikannya dikembangkan terpisah.
- Detail APRS Object belum lengkap pada REV2K.
- REV2K **bukan digipeater** dan **bukan iGate**.
- Jangan menganggap firmware ini kompatibel dengan semua revisi UV-5RH/5RM karena terdapat beberapa varian hardware dan arsitektur firmware yang berbeda.

### Kompatibilitas

Target:

- **Baofeng UV-5RM / UV-5RH board V1**.
- Unit harus sudah terbukti kompatibel dengan **keluarga firmware V2.0.9**.
- Ukuran paket firmware: 401.488 byte.

**Tidak ditujukan untuk board V2/V3 atau revisi hardware lain yang belum terverifikasi.**

Proyek ini tidak boleh dianggap sama dengan proyek UV-K5 atau perangkat BK4819 lain tanpa verifikasi. UV-5RH PRO memiliki beberapa varian hardware/firmware.

### Flashing / recovery

Sebelum mencoba firmware modifikasi, selalu simpan firmware original V2.0.9 yang sudah terbukti dapat digunakan untuk recovery.

Pemeriksaan yang disarankan setelah flashing:

1. Pastikan radio boot normal.
2. Tes RX dan TX FM biasa.
3. Tes keypad dan menu.
4. Tes penerimaan APRS.
5. Buka APRS List dan detail packet.

Jika RX menjadi abnormal setelah mencoba firmware eksperimen lain, lakukan **Factory Reset / Reset ALL** terlebih dahulu sebelum menyimpulkan bahwa hardware radio rusak. Pada proses pengembangan, kondisi receiver yang bermasalah berhasil dipulihkan dengan factory reset.

### Peringatan

Firmware custom bersifat eksperimental dan proses flashing dilakukan dengan risiko pengguna sendiri. Selalu simpan firmware recovery yang sudah terbukti baik dan gunakan prosedur updater yang sesuai dengan revisi hardware radio.

---

## Files

- `NUSA_UV5RH_BOARDV1_REV3B_CLEAN_APRS_MESSAGE.dat` — Board V1 REV3B CLEAN firmware / display `NUSA 3B`
- `NUSA_REV3B_BOARDV1_CLEAN_SAFE.xlc` — matching clean codeplug for REV3B
- `REV3B_NOTES.md` — REV3B bilingual release notes
- `REV3B_CODEPLUG.md` — clean-codeplug explanation and baseline settings
- `NUSA_UV5RH_BOARDV1_REV4H_GNSS_GU_ONEPAGE_TN_TEST.dat` — Board V1 REV4H feature/test firmware / display `NUSA TN`
- `REV4H_NOTES.md` — REV4H / NUSA TN bilingual release notes (with the photo and renders in `docs/rev4h/`)
- `CHANGELOG_GU_to_TN_id.md` — build history from the base file to TN (Indonesian)
- `NUSA_UV5RH_BOARDV1_REV4G_GNSS_GU_BEACONFIX_TM_TEST.dat` — Board V1 REV4G feature/test firmware / display `NUSA TM`
- `REV4G_NOTES.md` — REV4G / NUSA TM bilingual release notes (with screenshots in `docs/rev4g/`)
- `CHANGELOG_GU_to_TM_id.md` — build history from the base file to TM (Indonesian)
- `NUSA_UV5RH_BOARDV1_REV4D_GNSS_GU_TIMESTAMP_TJ_TEST.dat` — Board V1 REV4D feature/test firmware / display `NUSA TJ`
- `REV4D_NOTES.md` — REV4D / NUSA TJ bilingual release notes (with screenshots in `docs/rev4d/`)
- `CHANGELOG_GU_to_TJ_id.md` — build history from the base file to TJ (Indonesian)
- `NUSA_UV5RH_BOARDV1_REV3Z_GNSS_GU_AUTO_ACK_GS_TEST.dat` — Board V1 REV3Z feature/test firmware / display `NUSA GS`
- `REV3Z_NOTES.md` — REV3Z / NUSA GS bilingual release notes
- `NUSA_UV5RH_PRO_V2_REV2K_APRS_PACKET_DETAIL.dat` — firmware REV2K stable baseline
- `NUSA_UV5RH_PRO_V2_REV2R_APRS_CTRL_FIX_BOARDV1.dat` — Board V1 baseline / display `NUSA 2R`
- `NUSA_UV5RH_BOARDV1_REV2V_MANUAL_BEACON_OEM_QUEUE.dat` — Board V1 manual-beacon feature release / display `NUSA 2V`
- `REV2R_NOTES.md` — REV2R baseline notes
- `REV2V_NOTES.md` — REV2V field-tested manual-beacon notes

## Project status

**Board V1 current clean release: REV3B CLEAN / NUSA 3B.** Use the supplied `NUSA_REV3B_BOARDV1_CLEAN_SAFE.xlc` codeplug for first testing. **Board V1 latest feature/test release: REV4H / NUSA TN** (heard-station screen on one page, two columns; the new layout seen on a radio, rest not yet radio-tested). **Previous: REV4G / NUSA TM** (APRS radar screen, Fixed Beacon fix; radar screen seen opening on a radio). **Older: REV4D / NUSA TJ** (receive time in APRS List, two themes). **Oldest: REV3Z / NUSA GS** (automatic APRS message ACK, field-confirmed). **Board V2 remains on REV2K.**

REV2K is kept as the **stable APRS packet-detail baseline**. New experimental features should be developed in separate revisions so that this build remains available as a recovery/reference point.

REV2K dipertahankan sebagai **baseline stabil APRS packet-detail**. Fitur eksperimen baru sebaiknya dikembangkan pada revisi terpisah agar build ini tetap tersedia sebagai titik referensi/recovery.
