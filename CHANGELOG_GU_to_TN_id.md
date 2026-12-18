# Histori pembaruan NUSA UV-5RH Pro Board V1: dari GU sampai TN

Berlaku untuk **Board V1** (kode internal `5RH-501-NRF`, hardware v1.0.4), keluarga firmware V2.0.9. Semua build ini berstatus **TEST**. GS, GT, TH, TI, TJ, TK, TL, TM, dan TN berukuran 409.680 B (payload 0x64000, ukuran yang sama dengan GS yang sudah terbukti diterima bootloader di radio Anda; GT, TI, dan TK belum dilaporkan pernah di-flash; TL, TM, dan TN sudah di-flash; TL bermasalah, pada TM baru layar radar yang dilaporkan terbuka, dan pada TN layar stasiun satu halaman terlihat benar di foto). GU berukuran 401.488 B.

| Versi di layar | Nama rilis | Dasar | Status pengujian |
|---|---|---|---|
| NUSA GS | REV3Z | NUSA GNSS/digipeater-control (REV3I) + modem GQ/GR | ACK otomatis **terbukti di radio** |
| NUSA GT | REV4A | GS | emulator dan simulasi, belum di udara |
| NUSA TN | REV4H | TM | layar stasiun (Member) satu halaman dua kolom; **di radio: tampilannya terlihat benar (foto)**; selebihnya di emulator |
| NUSA TM | REV4G | TL | perbaikan beacon Fixed; di emulator. Di radio: layar radar terbuka (tekan lama Back dua kali); hasil beacon belum dilaporkan |
| NUSA TL | REV4F | TK | **jangan dipakai**: di radio beacon Fixed macet (PTT menyala, tanpa AFSK); diperbaiki di TM |
| NUSA TK | REV4E | TJ | emulator, belum di radio |
| NUSA TJ | REV4D | TI | di radio: gambar booting hitam putih (diperbaiki di TK) |
| NUSA TI | REV4C | TH | emulator, belum di radio |
| NUSA TH | REV4B | GT | di radio: latar terbalik di dual watch (diperbaiki di TI) |
| NUSA GU | REV3I (file Anda) | stock v2.0.9 + tambalan NUSA | titik awal; berjalan di radio Anda |

Urutan dari terbaru ke terlama. Kalau satu versi bermasalah, flash kembali versi sebelumnya.

---

## NUSA TN (REV4H): layar stasiun satu halaman, dua kolom

`NUSA_UV5RH_BOARDV1_REV4H_GNSS_GU_ONEPAGE_TN_TEST.dat`
SHA-256: `6e14b123a67fe669ee59293a34c7fe228d752abd0bce4b5cc16e534d8215008e`
MD5: `8321a618d54a3d971ea28aacb3eff887`

**Permintaan**: layar stasiun yang di-heard (judul = callsign) sebelumnya dua halaman (OK untuk berganti): halaman 1 Longitude/Latitude + kompas, halaman 2 Distance/Bearing + kompas. Diminta satu halaman, dua kolom: kiri Longitude dan Latitude, kanan kompas lalu di bawahnya jarak dan bearing.

**Perubahan**: kolom kiri memakai kode halaman 1 bawaan tanpa diubah (teks identik). Kompas digeser ke atas kolom kanan, jarak dan bearing digambar di bawahnya, dipusatkan di kolom (66 piksel), hanya nilai tanpa tulisan "Distance" dan "Bearing"; tanpa posisi tampil `---`. Halaman 2 tidak bisa dicapai lagi dan byte-nya dipakai ulang untuk rutin baru. OK pada stasiun diabaikan (tidak ada halaman kedua) dan label "Confirm" disembunyikan di sana. Halaman posisi sendiri, UP/DOWN antar stasiun, dan Back lama ke radar tidak berubah.

**Uji (emulator)**: 59 kasus dibandingkan dengan layar bawaan (teks Lon/Lat, piksel kolom kiri, bitmap kompas, string jarak dan bearing identik; tidak ada piksel lain berubah); halaman posisi sendiri identik dengan TM pada 24 kombinasi; regresi ACK 25/25, decoder identik 120 frame, beacon dan keluaran DAC identik dengan TM, radar, tema, boot, dan jam APRS List lulus. **Di radio**: foto layar (tema Navy, stasiun YF9UAG-9, 9982m, 121°SE) menunjukkan tata letak yang benar.

**Batasan**: selain foto itu belum diuji di radio; tema Day baru berupa render emulator. Detail di `REV4H_NOTES.md`.

---

## NUSA TM (REV4G): perbaikan beacon Fixed yang macet di TL

`NUSA_UV5RH_BOARDV1_REV4G_GNSS_GU_BEACONFIX_TM_TEST.dat`
SHA-256: `34192d0eef9ca8ab94d57e93dd4c28fc89382786a4f6a8d2638268b7c5cd80d0`
MD5: `6c61c11819102b5d95f2d81f6a3d0769`

**Masalah (dilaporkan di REV4F)**: beacon manual membuat PTT menyala terus tanpa paket AFSK. Penyebab: kode radar menimpa rutin stock di 0x08005b4c yang memformat koordinat Fixed Beacon; rutin itu dipanggil lewat alamat yang disusun dari `movw`/`movt`, yang tidak terbaca oleh pemindai referensi saya. Pembentuk paket Fixed Beacon masuk ke kode radar dan berputar tanpa akhir. GPS Beacon dan Mic-E tidak terkena (di emulator).

**Perbaikan**: rutin dikembalikan byte demi byte seperti di TK; kode radar dipindah ke blok yang tidak dipakai (sisa demodulator lama, sisa rutin yang sudah dialihkan, dua rutin pustaka pembagian 64-bit yang tidak pernah dipanggil, dan ekor kosong ekstensi modem). Tampilan radar identik dengan TL.

**Uji (emulator)**: pemindaian referensi yang diperbaiki; bingkai beacon identik dengan TK; pemancar AFSK asli sampai DAC, di-decode Direwolf, identik bit demi bit dengan TK (TL: nol sampel untuk Fixed Beacon); cakupan eksekusi pada TK; regresi ACK 25/25, decoder identik 120 frame, radar 14/14, tema, boot, dan jam APRS List.

**Batasan**: belum di radio; urutan tombol beacon manual tidak direproduksi, hanya pembentuk paket dan modulator. Detail di `REV4G_NOTES.md`.

---

## NUSA TL (REV4F): layar radar APRS (BERMASALAH: jangan dipakai, pakai TM)

`NUSA_UV5RH_BOARDV1_REV4F_GNSS_GU_RADAR_TL_TEST.dat`
SHA-256: `685a1770e47056fc7dedb0b8742604c0968ae2a2afc326ae46566aa194f2d3a7`
MD5: `10d245f3caa219a51cb4be81febcfcce`

**Baru**: layar radar stasiun heard (posisi Anda di tengah, cincin jarak, N/E/S/W, titik stasiun, bar bawah dengan callsign, jarak, dan arah stasiun terpilih). Dibuka dengan tekan lama Back di layar Member (layar posisi sendiri dan kompas yang dibuka tekan lama Back dari layar utama). UP/DOWN zoom (2 sampai 500 km), OK stasiun berikutnya, Back keluar, tekan lama Back kembali ke layar Member. Dua tema.

**Ruang kode**: tanpa menghapus fitur. Dipakai sisa demodulator stock yang tidak terpanggil sejak GQ, sisa rutin yang sudah dialihkan, ruang kosong di ekstensi modem dan blok tema, **dan sebuah rutin stock di 0x08005b4c yang ternyata masih dipakai oleh beacon Fixed (kesalahan; diperbaiki di TM)**.

**Uji (emulator)**: alur tombol lengkap, layar Member identik dengan TK untuk 10 kode tombol, kasus tepi radar, demodulator identik pada 120 frame, ACK 25/25, regresi tema, boot, dan jam APRS List lulus.

**Batasan**: belum diketahui apakah radar menyegarkan sendiri saat paket baru masuk; titik stasiun tanpa nama selain yang terpilih. **Di radio: beacon Fixed membuat PTT menyala terus tanpa AFSK.** Detail di `REV4F_NOTES.md` dan `REV4G_NOTES.md`.

---

## NUSA TK (REV4E): perbaikan warna gambar booting

`NUSA_UV5RH_BOARDV1_REV4E_GNSS_GU_BOOTPIC_TK_TEST.dat`
SHA-256: `4ee221aa1125f0c38f6bad309b070dd9524afff31ad9a3d2f05e7471335404c0`
MD5: `ca3d74ff5cafbc767dfc8f33190587ad`

**Masalah (dilaporkan di REV4D)**: gambar booting tampil hitam putih. Penyebab: gambar booting dikirim ke LCD lewat rutin flush yang sama dengan layar menu, dan mesin tema memetakan semua warna di luar palet UI menurut terang-gelapnya saja. Build tema sebelumnya (TH, TI) memakai mesin yang sama.

**Perbaikan**: flush dari rutinitas power-on dikirim apa adanya (tanpa pemetaan tema). Layar lain tidak berubah. Pesan teks power-on juga tampil dengan warna bawaan stock.

**Uji (emulator)**: rutin flush power-on dengan tiga gambar warna di dua tema: 20480 dari 20480 piksel identik; TJ lama pada uji yang sama berubah hampir seluruhnya. Regresi tema (39 piksel, sama dengan TJ), menu, pembacaan pengaturan, ACK 25/25 dan uji jam APRS List lulus.

**Batasan**: belum di radio; gambar booting eksternal tidak ada di emulator. Detail di `REV4E_NOTES.md`.

---

## NUSA TJ (REV4D): jam penerimaan paket di APRS List

`NUSA_UV5RH_BOARDV1_REV4D_GNSS_GU_TIMESTAMP_TJ_TEST.dat`
SHA-256: `7b7fa6a0fd6a74023e9677a79fadfc6c2e4de896a67ba22c4510d0fc706d5101`
MD5: `1ca83879326817151ca59d69064b2b23`

**Ditambahkan**
- Layar APRS List menampilkan jam `HH:MM:SS` kapan tiap paket diterima, di kanan callsign, mengikuti warna tema.
- Jam berasal dari GPS (setelah Time Zone), hanya disimpan kalau GNSS On dan GPS sudah fix; tanpa fix kolom jam kosong.
- Jam ikut bergeser dan terhapus bersama daftar (8 entri; hapus satu entri dan Delete All).

**Uji (emulator)**: jalur penerimaan penuh dengan 11 paket (lewat 8 entri), hapus berbagai indeks dan Delete All, tengah malam di zona +9, tanpa fix dan GNSS off; tampilan di dua tema dengan baris terpilih berbeda; regresi menu, pembacaan pengaturan, tema (39 piksel, sama dengan TI), dan ACK 25/25. Inti tema identik dengan TI.

**Batasan**: belum di radio; waktu GPS dimasukkan langsung ke RAM saat uji (bukan NMEA asli); tanggal belum ditampilkan; layar detail stasiun tidak diubah. Detail lengkap di `REV4D_NOTES.md`.

---

## NUSA TI (REV4C): perbaikan latar terbalik di dual watch

`NUSA_UV5RH_BOARDV1_REV4C_GNSS_GU_TILT_RX_TI_TEST.dat`
SHA-256: `1c88e64115672933fdc9534e4ab69c32160a5b9e86a29da8ae81f4dd76b72e27`
MD5: `3b3e3bf9daec0b07feb634590d02c3f6`

**Diperbaiki**
- Di TH, latar terbalik pada tampilan dual watch, dual wait, dan signal wait (Navy tampil terang, Day tampil gelap). Dengan dual watch off sudah normal.
- Penyebab: deteksi layar gelap memakai dua piksel tetap, dan kotak label "A" di layar dua baris menimpa salah satunya. Sekarang memakai suara terbanyak dari 540 piksel latar, sehingga label kecil tidak bisa membalik hasilnya.

**Uji (emulator)**: 148 layar stok x 2 tema identik dengan TH (klasifikasi tidak berubah, selisih pemisah +376 / -98); rekonstruksi layar dua baris benar di kedua tema; menu, pembacaan pengaturan, ACK 25/25, dan stack flush (220 B) sama dengan TH. Hanya dua rentang kode berubah; modem tidak disentuh.

**Batasan**: belum diuji di radio. Warna elemen lain di layar dual watch (badge, bar VOL/SQL, kotak Zone) belum bisa saya pastikan tanpa foto sesudah perbaikan.

---

## NUSA TH (REV4B): tema layar dan pembersihan menu

`NUSA_UV5RH_BOARDV1_REV4B_GNSS_GU_TILT_RX_TH_TEST.dat`
SHA-256: `f437507820d759135f71ae77d9e0da908e48c86474511dfbcd8aa4ad14b9e724`
MD5: `73ff26eeebecdba082e00384b3ba92b5`

**Baru**
- Dua tema layar, dipilih lewat **Menu utama, Theme**: **Navy (General)** untuk umum (bawaan) dan **Day (Hi-Con)** untuk siang hari (latar putih, judul kuning, kontras tinggi). Pilihan tersimpan di EEPROM dan bertahan setelah radio dimatikan.
- Hanya warna yang berubah; posisi dan fungsi semua layar tetap. Penukaran warna dilakukan saat data dikirim ke LCD, framebuffer tidak diubah.
- Font tebal baru untuk semua layar (Liberation Mono Bold untuk teks, DejaVu Condensed Bold untuk angka besar). Huruf `$ * ~ _` digambar tangan.
- Kontras baris terpilih tema Navy dinaikkan: teks putih di atas biru 4,95:1 (layar asli 3,1:1).

**Dihapus**
- Menu **Wireless Program** (beserta submenunya) dan pintasan tombol yang menyalakan/mematikannya.
- Menu **NOAA Weather** (Weather On/Off, Weather Alert). Fitur cuacanya mati: pembacaan 4 pengaturan terkait selalu 0.
- Item menu "NOAA Weather" diganti menjadi "Theme". Ikonnya masih ikon awan lama (ikon ada di memori eksternal).

**Tidak berubah**: seluruh modem, ACK otomatis, dan fitur GT.

**Masalah yang ditemukan di radio**: latar terbalik pada tampilan dual watch, dual wait, dan signal wait. Diperbaiki di TI.

**Uji (emulator)**
- 148 layar x 2 tema lewat jalur flush LCD asli cocok dengan referensi independen (39 dari sekitar 6 juta piksel beda 1 tingkat warna).
- Menu, penyimpanan EEPROM, dan 400 urutan tombol acak: 0 error. Pembacaan pengaturan identik dengan GT kecuali 4 pengaturan yang dihapus.
- ACK 25/25, stack jalur stop/post 380 B. Perubahan dibanding GT hanya di 11 rentang alamat (menu, tema, font, 4 hook); kode modem tidak berubah.

**Catatan**
- Tema disimpan di satu bit bekas pengaturan Weather Alert. Kalau dulu Weather Alert ON, tema awal bisa langsung "Day"; ganti lewat menu.
- Belum diuji di radio: waktu penggambaran layar dan tampilan warna di panel asli.

---

## NUSA GT (REV4A): demodulator untuk audio de-emphasis

`NUSA_UV5RH_BOARDV1_REV4A_GNSS_GU_TILT_RX_GT_TEST.dat`
SHA-256: `7cc38e947b4d14ab2a68008d0b80b816d4fb3fe66c01301fa1b453fa7f107b61`
MD5: `b15c3b16a77c9c205ea44507871b550e`

**Diperbaiki** (hanya demodulator RX; TX tidak disentuh)
- **Pelepasan AGC dipercepat.** Peak tracker mark/space dulu melepas dengan konstanta waktu sekitar 0,43 detik, sehingga paket lemah setelah paket kuat tertutup. `KDEC` 12 menjadi 9 (sekitar 53 ms).
- **Filter band-pass di depan korelator.** Butterworth orde 2, high-pass 800 Hz dan low-pass 3000 Hz, fixed-point (Q24) pada 9569 Hz. Pada audio ber-de-emphasis, derau frekuensi rendah merusak keputusan bit 1200 Hz; filter ini membuangnya.

**Hasil TNC Test CD (WA8LMF), jumlah paket decoded**

| | Track 1 (flat) | Track 2 (de-emphasis) |
|---|---|---|
| Direwolf `-F 0` | 1005 | 982 |
| NUSA GS | 866 | 115 |
| **NUSA GT** | **875** | **836** |

**Biaya**: sekitar 286 instruksi per sampel (sebelumnya 197), perkiraan beban CPU 6–10% (asumsi, bukan ukuran di radio). Stack demod +20 B, ekstensi 7868 dari 8192 B, RAM tambahan 36 B.

**Uji**
- Suite sintetis 36 kondisi x 100 frame: GS 3071, **GT 3094**, Direwolf 2863 dari 3600. Tiga kondisi ekstrem lebih rendah dari GS: derau tinggi bergaya Track 2 (17 menjadi 8), nada tidak seimbang 8 dB (19 menjadi 9), klik impuls (50 menjadi 45). Direwolf juga sangat rendah di ketiganya.
- ACK 25/25, builder TX identik dengan GS, tampilan RX dan histori identik, host dibanding emulator 360 percobaan 0 selisih, stack 380 B.

**Batasan**
- **Belum diuji di udara.** Karakter audio radio Anda (datar atau de-emphasis) tidak diketahui.
- Masih sekitar 13–15% di bawah Direwolf pada kedua track; sebagian berasal dari CD itu sendiri ("dead air" dipotong, ada frame dengan preamble kurang dari 3 flag); sisanya belum dianalisis.

---

## NUSA GS (REV3Z): ACK pesan APRS otomatis

`NUSA_UV5RH_BOARDV1_REV3Z_GNSS_GU_AUTO_ACK_GS_TEST.dat`
SHA-256: `390ffad16308458f0801e02ed526c7e5cc2cce8e8a892abe09a7c75816756983`
MD5: `f42a98427666ada0d081a0911b2bc856`
Sudah diunggah ke GitHub (`stefendy-dotcom/NUSA-UV5RH-PRO-V2-APRS`, rilis REV3Z).

**Baru: ACK otomatis**
- Pesan bernomor ke `CALLSIGN-SSID` Anda (`teks{123`) dibalas `ack123` sekitar 1,6–3 detik kemudian.
- Pesan yang diteruskan iGate di-ACK ke **pengirim aslinya** lewat RF. Format reply-ack `teks{12}34` dibalas `ack12`.
- Memakai antrean TX OEM yang sama dengan pengirim SMS bawaan dan path APRS Anda. Menunggu saat radio menerima atau memancar, coba ulang tiap sekitar 1 detik sampai 8 kali.
- Tanpa ACK untuk pesan ke stasiun lain, tanpa `{id`, id lebih dari 5 karakter, `ack`/`rej`, buletin, posisi/status, dan paket dari callsign sendiri. Pesan yang sama saat ACK masih menunggu hanya dibalas sekali.

**Sudah ada dari build sebelumnya (REV3R sampai REV3Y)**
- Encoder disamakan dengan Direwolf, Encode Type Uncompressed/Compressed/Mic-E, Fixed Beacon, GPS Beacon, SmartBeaconing, GNSS multi-konstelasi.
- Tampilan pesan masuk, jarak dan arah, daftar stasiun APRS di layar anggota GPS.
- **Modem AX.25 baru (GQ):** AGC per-nada, soft-bit, PLL, HDLC level-bit, koreksi bit lunak (Chase), FX.25 RX. Hasil emulator: sekitar 100% decode pada SNR 6 dB ke atas (stock butuh sekitar 10,7 dB untuk 90%).
- **Pembongkaran third-party iGate (GR):** pesan, posisi, dan Mic-E dari iGate diproses sebagai paket pengirim asli; tampilan SSID salah diperbaiki.

**Terbukti di radio pembuat**: pesan APRS langsung dan via iGate tampil benar, dan ACK otomatis terkirim.

**Uji (emulator)**: parser ACK 60.112 kasus identik dengan model referensi; 25 skenario end-to-end (ACK ter-decode Direwolf sebagai `YF9UAG-7>APNU25,WIDE1-1::YB1XYZ-9 :ack13`); builder TX identik bit-per-bit dengan REV3Y.

---

## NUSA GU: titik awal (file Anda)

`NUSA_UV5RH_BOARDV1_REV3I_GNSS_GU_DIGI_CONTROL_TEST.dat`
SHA-256: `2553d10e4238b41f5222124e72e9508dfb5889aa875c5e0f4db86c326acd55bc`
MD5: `7b0fb5be0c77f07e3c9f1a9fbac4d381`
Ukuran file 401.488 B (payload 0x62000).

GU bukan buatan saya. Ini build NUSA yang Anda kirim sebagai firmware yang sedang Anda pakai dan "sudah bekerja lumayan bagus". Strukturnya: tambalan biner di atas firmware stock `BF_5RH_501_v2_0_9`, dengan kode tambahan di area kosong di ujung image. Dibanding build NUSA sebelumnya yang Anda kirim (REV3I DIGI_DEFERRED_OEM_QUEUE, string `NUSA 3I`), GU berbeda di 12 wilayah dengan total sekitar 284 byte.

Masalah di GU yang Anda minta saya perbaiki:
- Paket tetap **uncompressed** walau kotak Mic-E dicentang.
- Encoder dan decoder APRS belum sama dengan Direwolf.

Catatan tentang huruf versi: GU adalah nama basis Anda. Huruf versi build saya (GC sampai GT, lalu TH) **tidak** melanjutkan dari GU. Nama `GNSS_GU` muncul di nama file semua build karena semuanya diturunkan dari GU.

---

## Jalur GU sampai GS (17 build, REV3J sampai REV3Z)

Setiap build di bawah adalah tambalan di atas build sebelumnya, dimulai dari GU. Kolom "byte beda" adalah jumlah byte payload yang berbeda dari build sebelumnya (diukur langsung dari file). Keterangan fitur untuk build tanpa catatan rilis saya ambil dari nama file; catatan rinci per build sebelum REV3Z tidak tersimpan sebagai berkas, jadi kolom itu sengaja pendek.

| Versi | Rilis | Fokus (dari nama file) | Byte beda | SHA-256 (16 awal) |
|---|---|---|---|---|
| GC | REV3J | COMPRESSED_TXFIX: perbaikan TX paket compressed | 1136 | a88e1f2f6a9fcbaf |
| GD | REV3K | COMPRESSED_TXRX_FIX: perbaikan TX dan RX compressed | 1831 | a9cfc463c6665aea |
| GE | REV3L | COMPRESSED_MICE_CHECKBOX: kotak centang Mic-E mengatur compressed | 860 | 3d82b01b68f39e77 |
| GF | REV3M | ENCODE_3MODE: Encode Type tiga mode | 1677 | 6dd0436493a212fe |
| GG | REV3N | ENCODE_3MODE_FIX: perbaikan tiga mode | 50 | f76fc79be3dfd3b0 |
| GH | REV3O | MULTI_CONSTELLATION: GNSS multi-konstelasi | 100 | 139284258e618042 |
| GI | REV3P | ENCODE_3MODE_POWERFIX: perbaikan "power" pada tiga mode | 106 | 696de584130a29a8 |
| GJ | REV3Q | SMARTBEACON: SmartBeaconing | 430 | b0aa8cff02bce0fe |
| GK | REV3R | MSGRX_FIX: perbaikan tampilan pesan masuk | 296 | 4daf467e56cf5362 |
| GL | REV3S | SMARTBEACON_USERVALUES: SmartBeaconing memakai nilai dari Anda | 14 | 3d2628c8b7548eba |
| GM | REV3T | DIST_BEARING: jarak dan arah stasiun | 882 | 492389a83760d91d |
| GN | REV3U | APRS_STATION_LIST: daftar stasiun APRS di layar anggota GPS | 2131 | ce338722bf5c3823 |
| GO | REV3V | DECODER_FIXES: perbaikan decoder | 91 | c4ff0e714cf81700 |
| GP | REV3W | DEMOD_DCFIX: perbaikan offset DC di demodulator | 17 | 517e6ae316401cd8 |
| GQ | REV3X | MODEM_GQ: modem AX.25 baru (payload naik ke 0x64000) | 5589 | c0f325ebafd20053 |
| GR | REV3Y | IGATE_THIRDPARTY: pembongkaran pesan iGate | 3537 | bab777c2a54aa2a2 |
| GS | REV3Z | AUTO_ACK: ACK pesan otomatis | 7400 | 390ffad16308458f |

Juga ada dua build uji sampingan yang bukan bagian jalur: `REV3K DIAG_ALWAYS_COMPRESSED` (versi `NUSA GX`, diagnostik, selalu compressed) dan `TEST_GQ_pack` (uji pengemasan modem GQ).

Ringkasan hasil dari GU ke GS (rinciannya ada di bagian GS di atas):
- Encoder disamakan dengan Direwolf; Encode Type Uncompressed, Compressed, Mic-E.
- Fixed Beacon, GPS Beacon, SmartBeaconing, GNSS multi-konstelasi.
- Tampilan pesan masuk, jarak dan arah, daftar stasiun APRS.
- Modem AX.25 baru (GQ), pembongkaran iGate (GR), ACK otomatis (GS).

Dari 17 build itu, satu-satunya yang statusnya saya catat sebagai terbukti di radio Anda adalah ACK otomatis di GS. Hasil uji lapangan build lain tidak saya catat per versi, jadi tidak saya klaim di sini.

---

## Batasan yang masih berlaku di GS, GT, TH, TI, TJ, TK, TL, dan TM

- FX.25 hanya RX (belum ada FX.25 TX).
- Perilaku GNSS lock / cold start **tidak** diubah.
- ACK selalu aktif (belum ada saklar menu), maksimal 2 ACK menunggu bersamaan.
- Paket Mic-E ditampilkan tetapi tidak disimpan di riwayat stasiun (perilaku stock).
- Kalau Anda mengirim SMS dari menu dalam jendela 1,6–3 detik saat ACK sedang diantrekan, isi buffer pesan bisa tertukar (jarang).

## Status GitHub

GS (REV3Z), TJ (REV4D), dan TM (REV4G) ada di repo dan rilis. GT, TH, dan TI tidak dirilis terpisah; semua perubahannya sudah termasuk di TJ. TK (REV4E) dan TL (REV4F) tidak dirilis terpisah: perbaikan TK (gambar boot) dan radar TL sudah termasuk di TM. TL (REV4F) bermasalah (Fixed Beacon macet) dan tidak boleh dipakai.
