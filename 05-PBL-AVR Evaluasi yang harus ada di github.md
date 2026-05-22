# FORM EVALUASI PROJECT PBL — Embedded System AVR ATmega2560

---

**Tanggal :**

| Field | Isi |
|---|---|
| **Nama Project** | |
| **Deskripsi Singkat** | |

**Anggota Tim dan NRP:**

| Foto | Nama | NRP | Job Description |
|---|---|---|---|
| *(foto)* | | | |
| *(foto)* | | | |
| *(foto)* | | | |
| *(foto)* | | | |

> Contoh **Job Description**: Project Manager (PM), Hardware Specialist, Firmware Developer, Integration & QA Specialist

---

## 1. Skematik dan PCB

| No | Deskripsi | Item Assessment | Self Assessment | Approved |
|---|---|---|---|---|
| 1 | Desain Skematik ATmega2560 — link GitHub | File skematik tersedia (KiCad/Fritzing/Eagle) | ☐ | ☐ |
| | | README dan link GitHub terlampir | ☐ | ☐ |
| 2 | Desain Shield / Custom PCB — GitHub | File PCB / Gerber tersedia | ☐ | ☐ |
| | | README dan link GitHub terlampir | ☐ | ☐ |
| 3 | Desain Sistem Secara Keseluruhan — GitHub | Blok Diagram + penjelasan cara kerja | ☐ | ☐ |
| | | Pin Mapping tabel tersedia | ☐ | ☐ |
| 4 | Tunjukkan PCB Jadi | PCB sudah dicetak dan dirakit | ☐ | ☐ |
| 5 | Foto PCB — GitHub | Foto tersedia di GitHub README | ☐ | ☐ |

*Beri tanda cek bila sudah (Self Assessment)*

---

## 2. Desain 3D (Opsional — Nilai Tambah)

| No | Deskripsi | Item Assessment | Self Assessment | Approved |
|---|---|---|---|---|
| 1 | Desain 3D Casing/Enclosure | File 3D tersedia (STL/STEP) | ☐ | ☐ |
| | | README dan link GitHub terlampir | ☐ | ☐ |
| | | Upload ke https://www.thingiverse.com/ | ☐ | ☐ |
| 2 | Cetak 3D | Casing sudah dicetak | ☐ | ☐ |
| | | Foto hasil cetak di GitHub | ☐ | ☐ |
| 3 | Video Proses Pembuatan 3D | Link video tersedia di GitHub | ☐ | ☐ |
| 4 | Tunjukkan 3D Jadi | Casing 3D selesai dan terpasang | ☐ | ☐ |

*Beri tanda cek bila sudah (Self Assessment)*

---

## 3. Firmware / Program

| No | Deskripsi | Item Assessment | Self Assessment | Approved |
|---|---|---|---|---|
| 1 | Simulasi Program | Link Wokwi atau Proteus tersedia | ☐ | ☐ |
| | | README dan link GitHub terlampir | ☐ | ☐ |
| 2 | Demo Video Simulasi | Video simulasi tersedia di GitHub | ☐ | ☐ |
| 3 | Source Code | Kode lengkap di GitHub dengan komentar | ☐ | ☐ |
| | | Struktur folder: `/src`, `/include`, `/docs` | ☐ | ☐ |
| 4 | Realisasi Program di Hardware | Demo langsung di hardware nyata | ☐ | ☐ |

*Beri tanda cek bila sudah (Self Assessment)*

---

## 3b. Simulasi Wokwi

| No | Deskripsi | Item Assessment | Self Assessment | Approved |
|---|---|---|---|---|
| 1 | Link Simulasi Wokwi | Link aktif tersedia di README | ☐ | ☐ |
| | | File `diagram.json` di-commit ke folder `simulation/` | ☐ | ☐ |
| 2 | Komponen Proxy | LED (digital/PWM) sebagai proxy aktuator | ☐ | ☐ |
| | | Potentiometer sebagai proxy sensor analog | ☐ | ☐ |
| | | Button sebagai proxy input digital/trigger | ☐ | ☐ |
| | | Serial Monitor menampilkan data/status sistem | ☐ | ☐ |
| 3 | Semua Fitur Utama Berjalan di Simulasi | Fitur inti demonstrable di Wokwi | ☐ | ☐ |
| 4 | Video Demo Simulasi | Video/GIF demo simulasi tersedia di GitHub | ☐ | ☐ |

*Beri tanda cek bila sudah (Self Assessment)*

---

## 4. Dokumentasi GitHub

| No | Deskripsi | Item Assessment | Self Assessment | Approved |
|---|---|---|---|---|
| 1 | Foto tim beserta nama dan job description | Foto tim tersedia di README GitHub | ☐ | ☐ |
| | | Penjelasan peran tiap anggota | ☐ | ☐ |
| 2 | Flyer / Poster Proyek | Flyer bertemplate Workshop Mikrokontroller | ☐ | ☐ |
| | | Mencantumkan logo Prodi Elektronika | ☐ | ☐ |
| | | Mencantumkan logo PENS | ☐ | ☐ |
| 3 | Video Cara Kerja Alat | Video demonstrasi di GitHub / YouTube | ☐ | ☐ |
| 4 | Project Management | Bukti penggunaan project management tool (GitHub Projects / Trello) | ☐ | ☐ |
| 5 | Slide Presentasi | Slide presentasi diunggah ke GitHub | ☐ | ☐ |
| 6 | Flowchart Firmware | Flowchart logika program tersedia | ☐ | ☐ |
| 7 | Buku Panduan / User Manual | Panduan penggunaan alat tersedia | ☐ | ☐ |

*Beri tanda cek bila sudah (Self Assessment)*

---

## 5. Mekanik yang Bergerak (Jika Ada)

| No | Deskripsi | Item Assessment | Self Assessment | Approved |
|---|---|---|---|---|
| 1 | Foto dan Penjelasan Mekanik | Foto dan penjelasan mekanik di GitHub README | ☐ | ☐ |
| 2 | Video Mekanik Bergerak | Video mekanisme tersedia | ☐ | ☐ |

*Beri tanda cek bila sudah (Self Assessment)*

---

## 6. Fitur Teknis Alat

| No | Fitur | Deskripsi | Self Assessment |
|---|---|---|---|
| 1 | Komunikasi UART Berfungsi | UART untuk debug, logging, atau AT-command ke modem (ESP-01/HC-05) berjalan tanpa framing error | ☐ |
| 2 | Pembacaan ADC Stabil | Sensor analog terbaca akurat setelah filtering/averaging, hasil konsisten | ☐ |
| 3 | Timer / PWM Tanpa `delay()` | Multitasking berbasis `millis()` atau Timer hardware, tidak ada blocking `delay()` di loop utama | ☐ |
| 4 | Interrupt-Driven Input | Button/sensor kritis menggunakan External Interrupt, bukan polling di `loop()` | ☐ |
| 5 | Watchdog Timer Aktif | WDT diimplementasikan sebagai safety net (auto-reset jika program hang) | ☐ |
| 6 | Validasi Data Sensor | Ada pengecekan range data sensor (nilai di luar batas ditandai sebagai error) | ☐ |
| 7 | Logging Data (EEPROM/UART) | Data tersimpan di EEPROM atau dikirim via UART untuk analisis eksternal | ☐ |
| 8 | Integrasi AT-Command (Jika Ada) | ESP-01/modem lain dikontrol via AT-command dengan timeout dan error handling | ☐ |
| 9 | Koneksi SPI Berfungsi (Jika Ada) | Perangkat SPI (RFID/LoRa/SD Card) berkomunikasi tanpa error | ☐ |
| 10 | Kalibrasi / Akurasi Terverifikasi | Data alat dibandingkan dengan alat ukur referensi dan selisihnya didokumentasikan | ☐ |
| 11 | PWM Output | Minimal 1 output analog via PWM (LED dimmer / motor speed) | ☐ |

*Beri tanda cek bila sudah (Self Assessment)*

---

## 7. Specific Job Description per Anggota

| No | Peran | Yang Dilakukan | Self Assessment | Approved |
|---|---|---|---|---|
| 1 | **Hardware Specialist** | 1. | ☐ | ☐ |
| | | 2. | ☐ | ☐ |
| | | 3. | ☐ | ☐ |
| | | 4. | ☐ | ☐ |
| | | 5. | ☐ | ☐ |
| 2 | **Firmware Developer** | 1. | ☐ | ☐ |
| | | 2. | ☐ | ☐ |
| | | 3. | ☐ | ☐ |
| | | 4. | ☐ | ☐ |
| | | 5. | ☐ | ☐ |
| 3 | **Integration & QA** | 1. | ☐ | ☐ |
| | | 2. | ☐ | ☐ |
| | | 3. | ☐ | ☐ |
| | | 4. | ☐ | ☐ |
| | | 5. | ☐ | ☐ |
| 4 | **Project Manager** | 1. | ☐ | ☐ |
| | | 2. | ☐ | ☐ |
| | | 3. | ☐ | ☐ |
| | | 4. | ☐ | ☐ |
| | | 5. | ☐ | ☐ |

*Beri tanda cek bila sudah (Self Assessment)*

---

## 8. Kontribusi GitHub (Penilaian Per Anggota)

| No | Deskripsi | Item Assessment | Self Assessment | Approved |
|---|---|---|---|---|
| 1 | Repository Terstruktur | Folder: `firmware/`, `simulation/`, `hardware/`, `docs/` | ☐ | ☐ |
| 2 | README Lengkap | Deskripsi proyek, foto alat, link Wokwi, pin mapping, cara penggunaan | ☐ | ☐ |
| 3 | Kontribusi Semua Anggota | Semua anggota punya commit (contribution graph tidak kosong) | ☐ | ☐ |
| 4 | Kualitas Commit Message | Format `[peran]: deskripsi` — bukan "update" atau "fix" | ☐ | ☐ |
| 5 | Commit Rutin | Ada commit di setiap minggu dari masing-masing anggota | ☐ | ☐ |
| 6 | GitHub Projects / Issues | Task tracking digunakan dan terlihat progress-nya | ☐ | ☐ |
| 7 | Foto Tim | Foto tim + nama + job description di README | ☐ | ☐ |
| 8 | Flyer / Poster | Flyer proyek tersedia (cantumkan logo Workshop Mikrokontroller, Prodi Elektronika, PENS) | ☐ | ☐ |

*Beri tanda cek bila sudah (Self Assessment)*

---

## 9. Dokumentasi Survey Lapangan (Minggu 1)

| No | Deskripsi | Item Assessment | Self Assessment | Approved |
|---|---|---|---|---|
| 1 | Foto Survey Lapangan | Minimal 3 foto dokumentasi masalah di lapangan | ☐ | ☐ |
| | | Di-upload ke `docs/survey/` | ☐ | ☐ |
| 2 | Hasil Wawancara | Catatan/rangkuman wawancara dengan pihak yang terdampak | ☐ | ☐ |
| | | Minimal 2 narasumber | ☐ | ☐ |
| 3 | Slide Presentasi Proposal | Slide Minggu 1 diunggah ke `docs/` | ☐ | ☐ |

*Beri tanda cek bila sudah (Self Assessment)*

---

## Rekomendasi untuk Peningkatan

| No | Kategori | Deskripsi |
|---|---|---|
| 1 | Saran perbaikan metode PBL di masa depan (minimal 5) | 1. |
| | | 2. |
| | | 3. |
| | | 4. |
| | | 5. |
| 2 | Rekomendasi untuk peningkatan kolaborasi dan kinerja tim (minimal 5) | 1. |
| | | 2. |
| | | 3. |
| | | 4. |
| | | 5. |
| 3 | Rekomendasi untuk pengembangan proyek selanjutnya (minimal 5) | 1. |
| | | 2. |
| | | 3. |
| | | 4. |
| | | 5. |

---

**Komentar Tambahan:**

---

**Evaluator:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ **Tanggal:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
