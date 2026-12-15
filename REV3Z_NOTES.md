# REV3Z / NUSA GS — Board V1 APRS: new AX.25 modem, igate third-party, automatic message ACK

## English

**REV3Z / NUSA GS** is the latest **feature/test** build for **Baofeng UV-5RM / UV-5RH Pro hardware Board V1** (internal code `5RH-501-NRF`, hardware v1.0.4) using the V2.0.9 firmware family. It is a binary patch over stock `BF_5RH_501_v2_0_9.dat` and the community NUSA GNSS/digipeater-control line (REV3I), and it keeps the normal radio functions (FM/AM RX/TX, memories, menus).

> **Status: TEST / experimental.** Field-confirmed on the author's Board V1 radio: APRS messages (direct **and via iGate**) are displayed correctly, and the **automatic ACK is transmitted**. Everything else, including all modem performance figures, comes from firmware emulation (Unicorn) and Direwolf as reference; it has not been measured on air.

### Download

- `NUSA_UV5RH_BOARDV1_REV3Z_GNSS_GU_AUTO_ACK_GS_TEST.dat` (409,680 bytes, version string `NUSA GS`)

The file is **larger than stock** (payload 0x64000 instead of 0x62000): the new modem/ACK code is placed after the end of the stock image and the length field in the header was changed. The bootloader is unchanged and accepted this size on the author's Board V1 radio (REV3Y and REV3Z flashed normally). Other hardware has not been tested.

### What is new in this release (GS)

**Automatic APRS message ACK.**

- A message addressed to your own `CALLSIGN-SSID` that carries a message number (`text{123`) is answered with `:SENDER   :ack123`.
- The ACK is sent 1.6–3 s after the message was received.
- Messages relayed by an iGate (third-party `}` format) are acknowledged to the **original sender**, over RF.
- Reply-ack format `text{12}34` is answered with `ack12`.
- It uses the same OEM TX queue as the radio's own SMS sender (same TX permission checks) and your configured APRS path. It waits while the radio is receiving or transmitting (beacon, digipeat) and retries about once per second, up to 8 times.
- No ACK for: messages to other stations, messages without `{id`, ids longer than 5 characters, `ack`/`rej` messages, bulletins, position/status packets, or packets from your own callsign.
- The same message heard again while an ACK is pending produces one ACK; a retransmission after the ACK was sent is acknowledged again.
- Up to 2 ACKs can wait at the same time; a third message arriving while both are busy is not acknowledged (the sender normally repeats it).
- ACK is **always on** (no menu switch yet). Make sure automatic transmission is permitted for your licence and frequency.

### Included from earlier builds (REV3R → REV3Y)

- Encoder aligned with Direwolf; **Encode Type**: Uncompressed / Compressed / Mic-E.
- Fixed Beacon, GPS Beacon, SmartBeaconing, multi-constellation GNSS.
- Message RX display (`Message: / From:CALL-SSID / text`), distance and bearing, APRS station list in the GPS member screen.
- **New AX.25 modem (GQ):** per-tone AGC, soft bits, hysteresis, PLL, bit-level HDLC, soft bit-correction (Chase) and **FX.25 receive**. Emulator results: ≈100 % decode at SNR ≥ 6 dB (stock needs ≈10.7 dB for 90 %); minimum preamble reduced from ≥7 to ≥4 flags.
- **iGate third-party unwrap (GR):** messages, positions and Mic-E relayed by an iGate are processed as packets from the original sender; wrong SSID display for packets without digipeaters was fixed.

### Verification summary (emulator, not on-air)

- ACK parser: 60,112 cases including fuzz, identical to a reference model.
- 25 end-to-end scenarios (direct and via iGate, duplicates, two pending ACKs, retry/drop, busy TX machine, lost timer, full timer table). The transmitted ACK bit stream decodes in Direwolf as `YF9UAG-7>APNU25,WIDE1-1::YB1XYZ-9 :ack13`.
- TX builder output for beacon, position and message packets is bit-identical to REV3Y.
- RX display/history behaviour identical to REV3Y; stack use unchanged.

### Known limitations

- FX.25 is receive-only (no FX.25 transmit).
- GNSS lock / cold-start behaviour was **not** changed.
- Mic-E packets are displayed but not stored in the station history (stock behaviour).
- ACK cannot be switched off; only 2 ACKs can be pending.
- If you send an SMS from the menu within the 1.6–3 s window in which an ACK is queued, the message buffer may be mixed up (rare).

### After flashing

1. Keep a known-good recovery firmware available and use the updater procedure you already use for NUSA `.dat` files. Do not power off during flashing.
2. Select **Encode Type** once more and save; re-check callsign, SSID, path and the Fixed Beacon coordinates (format `DD,MMmmm`).
3. If receive or the APRS list behaves strangely after switching between builds, perform a **Factory Reset / Reset ALL** first (as recommended elsewhere in this repository).
4. Test: ask another station or an APRS app to send a numbered message to your callsign; the radio shows it and ≈2 s later transmits the ACK.

### Board compatibility

Intended for **Board V1** only. **Board V2:** keep using REV2K. Do not flash to other hardware revisions unless compatibility is confirmed independently.

### Checksums

Firmware SHA-256:

`390ffad16308458f0801e02ed526c7e5cc2cce8e8a892abe09a7c75816756983`

MD5: `f42a98427666ada0d081a0911b2bc856`

Flashing is at your own risk. You are responsible for amateur-radio licensing and local frequency/power rules.

---

## Bahasa Indonesia

**REV3Z / NUSA GS** adalah build **fitur/uji** terbaru untuk **Baofeng UV-5RM / UV-5RH Pro hardware Board V1** (kode internal `5RH-501-NRF`, hardware v1.0.4) dengan keluarga firmware V2.0.9. Ini patch biner di atas stock `BF_5RH_501_v2_0_9.dat` dan jalur NUSA GNSS/kontrol-digipeater (REV3I). Fungsi radio normal (FM/AM RX/TX, memori, menu) tetap ada.

> **Status: TEST / eksperimental.** Sudah dikonfirmasi di radio Board V1 milik pembuat: pesan APRS (langsung **dan via iGate**) tampil benar, dan **ACK otomatis terkirim**. Hal lain, termasuk semua angka performa modem, berasal dari emulasi firmware (Unicorn) dengan Direwolf sebagai referensi; belum diukur di udara.

### Unduh

- `NUSA_UV5RH_BOARDV1_REV3Z_GNSS_GU_AUTO_ACK_GS_TEST.dat` (409.680 byte, string versi `NUSA GS`)

File ini **lebih besar dari stock** (payload 0x64000, bukan 0x62000): kode modem/ACK ditaruh setelah akhir image stock dan field panjang di header diubah. Bootloader tidak diubah dan menerima ukuran ini di radio Board V1 pembuat (REV3Y dan REV3Z berhasil di-flash). Hardware lain belum diuji.

### Yang baru di rilis ini (GS)

**ACK pesan APRS otomatis.**

- Pesan untuk `CALLSIGN-SSID` Anda yang bernomor (`teks{123`) dibalas `:PENGIRIM   :ack123`.
- ACK dikirim 1,6–3 detik setelah pesan diterima.
- Pesan yang diteruskan iGate (format third-party `}`) di-ACK ke **pengirim aslinya** lewat RF.
- Format reply-ack `teks{12}34` dibalas `ack12`.
- Memakai antrean TX OEM yang sama dengan pengirim SMS bawaan radio (syarat izin TX yang sama) dan path APRS Anda. ACK menunggu saat radio sedang menerima atau memancar (beacon, digipeat), dan dicoba ulang sekitar tiap 1 detik sampai 8 kali.
- Tanpa ACK untuk: pesan ke stasiun lain, pesan tanpa `{id`, id lebih dari 5 karakter, pesan `ack`/`rej`, buletin, paket posisi/status, atau paket dari callsign sendiri.
- Pesan yang sama terdengar lagi saat ACK masih menunggu hanya menghasilkan satu ACK; pengiriman ulang setelah ACK terkirim dibalas lagi.
- Maksimal 2 ACK menunggu bersamaan; pesan ketiga saat keduanya penuh tidak dibalas (pengirim biasanya mengulang).
- ACK **selalu aktif** (belum ada saklar menu). Pastikan pemancaran otomatis diizinkan oleh lisensi dan frekuensi Anda.

### Dari build sebelumnya (REV3R → REV3Y)

- Encoder disamakan dengan Direwolf; **Encode Type**: Uncompressed / Compressed / Mic-E.
- Fixed Beacon, GPS Beacon, SmartBeaconing, GNSS multi-konstelasi.
- Tampilan pesan masuk (`Message: / From:CALL-SSID / teks`), jarak dan arah, daftar stasiun APRS di layar anggota GPS.
- **Modem AX.25 baru (GQ):** AGC per-nada, soft-bit, histeresis, PLL, HDLC level-bit, koreksi bit lunak (Chase), dan **FX.25 RX**. Hasil emulator: ≈100% decode pada SNR ≥ 6 dB (stock butuh ≈10,7 dB untuk 90%); preamble minimum turun dari ≥7 ke ≥4 flag.
- **Pembongkaran third-party iGate (GR):** pesan, posisi, dan Mic-E yang diteruskan iGate diproses sebagai paket dari pengirim aslinya; tampilan SSID salah untuk paket tanpa digipeater diperbaiki.

### Ringkasan verifikasi (emulator, bukan di udara)

- Parser ACK: 60.112 kasus termasuk fuzz, identik dengan model referensi.
- 25 skenario end-to-end (langsung dan via iGate, duplikat, dua ACK tertunda, retry/drop, mesin TX sibuk, timer hilang, tabel timer penuh). Bit stream ACK yang dipancarkan di-decode Direwolf sebagai `YF9UAG-7>APNU25,WIDE1-1::YB1XYZ-9 :ack13`.
- Keluaran TX builder untuk beacon, posisi, dan pesan identik bit-per-bit dengan REV3Y.
- Tampilan/riwayat RX identik dengan REV3Y; pemakaian stack tidak berubah.

### Keterbatasan yang diketahui

- FX.25 hanya RX (belum ada FX.25 TX).
- Perilaku GNSS lock / cold start **tidak** diubah.
- Paket Mic-E ditampilkan tetapi tidak disimpan di riwayat stasiun (perilaku stock).
- ACK tidak bisa dimatikan; hanya 2 ACK yang bisa menunggu.
- Jika Anda mengirim SMS dari menu pada jendela 1,6–3 detik saat ACK sedang diantrekan, isi buffer pesan bisa tertukar (jarang).

### Setelah flash

1. Siapkan firmware recovery yang sudah terbukti baik dan gunakan prosedur updater yang biasa Anda pakai untuk file `.dat` NUSA. Jangan matikan radio saat flash.
2. Pilih **Encode Type** sekali lagi lalu simpan; cek ulang callsign, SSID, path, dan koordinat Fixed Beacon (format `DD,MMmmm`).
3. Jika RX atau APRS List aneh setelah berpindah antar build, lakukan **Factory Reset / Reset ALL** dahulu (seperti disarankan di repo ini).
4. Tes: minta stasiun lain atau aplikasi APRS mengirim pesan bernomor ke callsign Anda; radio menampilkannya dan ±2 detik kemudian memancarkan ACK.

### Kompatibilitas board

Ditujukan hanya untuk **Board V1**. **Board V2:** tetap gunakan REV2K. Jangan flash ke revisi hardware lain sebelum kompatibilitasnya dikonfirmasi secara independen.

### Checksum

Firmware SHA-256:

`390ffad16308458f0801e02ed526c7e5cc2cce8e8a892abe09a7c75816756983`

MD5: `f42a98427666ada0d081a0911b2bc856`

Flashing dengan risiko sendiri. Anda bertanggung jawab atas izin amatir radio dan aturan frekuensi/daya setempat.
