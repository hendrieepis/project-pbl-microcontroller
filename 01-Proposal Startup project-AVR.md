## Proposal Proyek Microcontroller AVR ATmega2560

---

### 1. Judul Proyek

- **Nama Tim/Startup:**
- **Nama Proyek:**
- **Slogan (opsional):** *"Solusi Embedded Handal untuk Masalah Nyata di Sekitar Kita"*

---

### 2. Pendahuluan

**Deskripsi Singkat Proyek:**
Berikan gambaran singkat tentang sistem tertanam (embedded system) yang akan dikerjakan. Apa masalah nyata yang ingin diselesaikan? Siapa yang terdampak? Bagaimana solusi berbasis ATmega2560 ini memberikan manfaat konkret?

**Latar Belakang Masalah:**
Jelaskan masalah nyata dari lingkungan sekitar (pertanian, industri, kesehatan, fasilitas umum, dsb.) yang akan diatasi oleh proyek ini. Sertakan data atau konteks yang mendukung mengapa masalah ini penting untuk diselesaikan.

> *Contoh: "Petani tambak ikan di Sidoarjo mengalami kerugian rata-rata 30% per siklus akibat kualitas air yang tidak terpantau. Tidak ada alat murah yang bisa memantau suhu, pH, dan turbiditas secara bersamaan secara real-time."*

**Latar Belakang Masalah (Wajib Berbasis Bukti Empiris & Lapangan):**
*Mahasiswa wajib menjabarkan latar belakang masalah dengan menjawab 4 poin di bawah ini secara eksplisit. Hapus instruksi dalam tanda kurung saat menulis.*

1. **Siapa Pengguna Akhir / Korban Terdampak?**
   *(Sebutkan subjek dan lokasi spesifik. Contoh: Petugas loket obat dan pasien lansia di Puskesmas Sukolilo Surabaya).*
   *Jawab:*

2. **Apa Bukti Fisik/Fakta Objektif di Lapangan?**
   *(Tuliskan realitas hasil potret langsung/observasi kelompok pada Minggu 1. Cantumkan kode file foto atau video yang wajib di-upload ke folder repository `docs/survey/`).*
   *Jawab:*

3. **Hasil Wawancara Pendek dengan Calon Pengguna/Mitra:**
   *(Tuliskan kutipan keluhan langsung atau friksi utama yang dirasakan oleh minimal 1-2 orang di lokasi survey).*
   *Jawab:*

4. **Justifikasi SDGs (Sustainable Development Goals):**
   *(Sebutkan nomor SDG dan target spesifiknya. Jelaskan bagaimana produk embedded system Anda berkontribusi pada target global tersebut).*
   *Jawab:* Proyek ini mengadopsi kerangka **SDG No. [X] ([Nama SDG])** Target **[X.X]**, karena...



**Tujuan Proyek:**
Nyatakan tujuan utama secara spesifik dan terukur:

- Apa yang akan diukur/dikontrol?
- Bagaimana hasilnya akan ditampilkan atau dikirimkan?
- Siapa pengguna akhir yang akan diuntungkan?

---

### 3. Solusi Teknis (AVR Focused)

**Deskripsi Teknis Solusi:**
Jelaskan bagaimana ATmega2560 akan digunakan. Fokus pada peripheral internal yang dimanfaatkan dan alasan pemilihannya.

**Komponen Utama:**

| Komponen | Fungsi dalam Sistem |
|---|---|
| **ATmega2560** | Core Controller — pengolahan data sensor, kontrol aktuator, manajemen komunikasi |
| **Sensor (sebutkan spesifik)** | Contoh: DHT22 (suhu/kelembaban), MQ-135 (gas), HC-SR04 (jarak), HX711+Load Cell (berat) |
| **Aktuator (sebutkan spesifik)** | Contoh: Motor DC + L298N, Servo, Relay, Buzzer, LCD 16x2 |
| **Peripheral Internal AVR** | Timer (PWM/scheduling), ADC (sensor analog), Interrupt (event-driven), USART (komunikasi) |
| **Modul Komunikasi (Jika ada)** | Pilih salah satu sesuai kebutuhan (lihat tabel di bawah) |

**Pilihan Modul Komunikasi:**

| Modul | Antarmuka ke ATmega2560 | Kegunaan |
|---|---|---|
| **ESP-01 (sebagai modem)** | UART via AT-command | Kirim data ke server/Telegram via WiFi |
| **NRF24L01** | SPI | Komunikasi antar node tanpa internet |
| **HC-05 Bluetooth** | UART | Monitoring jarak dekat via smartphone |
| **LoRa SX1278** | SPI | Jangkauan jauh tanpa infrastruktur WiFi |

> **Catatan ESP-01:** Jika menggunakan ESP-01 untuk konektivitas internet, modul ini diperlakukan sebagai **modem eksternal** — ATmega2560 mengirimkan AT-command via UART, dan ESP-01 menangani koneksi WiFi. Mahasiswa tidak perlu mempelajari arsitektur atau pemrograman ESP. Pola komunikasinya identik dengan modul GSM/SIM800.

---

### 4. Arsitektur Sistem dan Manajemen Pin

**Diagram Blok Sistem:**
*(Sertakan diagram blok yang menunjukkan aliran data: Sensor → ATmega2560 → Aktuator/Display → Komunikasi)*

**Pin Mapping ATmega2560:**

| Peripheral | Pin ATmega2560 | Tipe Koneksi | Keterangan |
|---|---|---|---|
| Sensor A (nama) | A0 / PC0 | ADC Ch.0 | Rentang tegangan: 0–5V |
| Sensor B (nama) | D2 / INT0 | Digital Interrupt | Trigger pada falling edge |
| LCD 16x2 | D8–D13 | Parallel / I2C | Mode 4-bit atau via I2C adapter |
| Motor Driver | D4, D5 (PWM) | PWM OC3A/OC3B | Frekuensi PWM: 1 kHz |
| ESP-01 / HC-05 | TX1/RX1 (D18/D19) | UART1 | Baud rate: 115200 |
| SPI Device (RFID/LoRa) | D50(MISO), D51(MOSI), D52(SCK), D53(SS) | SPI | Mode SPI: 0 |

*(Lengkapi tabel sesuai hardware yang digunakan)*

---

### 5. Strategi Firmware

**Pendekatan Pemrograman:**
Jelaskan pilihan pendekatan firmware dan alasannya:
- **Arduino Framework** (lebih cepat, library lengkap) — cocok untuk prototipe awal
- **Bare Metal (AVR-GCC)** (kontrol penuh atas register, efisiensi tinggi) — nilai tambah teknis

**Strategi Peripheral Utama:**

| Peripheral | Strategi Implementasi |
|---|---|
| **Timer** | Timer1 untuk scheduling non-blocking (setiap 100ms), Timer3 untuk PWM aktuator |
| **ADC** | Interrupt-driven atau polling, averaging 10 sampel untuk stabilisasi |
| **Interrupt** | INT0/INT1 untuk input kritis (button, sensor threshold), ISR sesingkat mungkin |
| **USART** | Interrupt-driven dengan circular buffer untuk komunikasi non-blocking |

**Inovasi Firmware (jika ada):**
Contoh: algoritma PID untuk kontrol suhu, filter Kalman untuk data ADC, state machine untuk manajemen mode operasi.

---

### 6. Timeline Pengembangan (3 Minggu)

| Minggu | Aktivitas | Target Deliverable |
|---|---|---|
| **Minggu 1** | Survey lapangan (foto + wawancara), proposal, setup GitHub, presentasi ke kelas | Proposal disetujui, repository aktif, foto survey, BOM lengkap |
| **Minggu 2** | Simulasi Wokwi (proxy I/O), pengembangan firmware, mulai soldering Shield | Simulasi berfungsi, link Wokwi di README, foto progress soldering |
| **Minggu 3** | Soldering selesai, integrasi firmware → hardware, kalibrasi, final demo | Alat fisik berfungsi, README final, video demo, semua anggota aktif di GitHub |

> **Catatan Shield**: Arduino Mega Shield sudah dicetak di JLC PCB. Hardware Specialist bertugas menyolder komponen dengan rapi — tidak perlu desain PCB dari awal. Kerapian soldering menjadi bagian penilaian.

---

### 7. Estimasi Anggaran

| Item | Jumlah | Harga Satuan | Total |
|---|---|---|---|
| ATmega2560 Board (Arduino Mega 2560) | 1 | Rp 180.000 | Rp 180.000 |
| Sensor (sebutkan nama) | — | — | Rp — |
| Modul Komunikasi (ESP-01/HC-05/NRF24L01) | 1 | Rp — | Rp — |
| Komponen pasif (resistor, kapasitor, LED) | 1 set | Rp 30.000 | Rp 30.000 |
| PCB Custom / Protoboard | 1 | Rp — | Rp — |
| Casing / Cetak 3D | 1 | Rp — | Rp — |
| **Total Biaya** | | | **Rp —** |

---

### 8. Tim Proyek (6 Orang)

| Nama | NRP | Peran | Tanggung Jawab Utama |
|---|---|---|---|
| (Nama 1) | — | Project Manager | Koordinasi, GitHub Projects, timeline, presentasi |
| (Nama 2) | — | Hardware Specialist | Soldering Shield, wiring, foto dokumentasi hardware |
| (Nama 3) | — | Hardware Specialist | Soldering Shield, quality check, foto PCB |
| (Nama 4) | — | Firmware Developer | Simulasi Wokwi, driver peripheral AVR |
| (Nama 5) | — | Firmware Developer | Logic kontrol, UART logging, integrasi firmware |
| (Nama 6) | — | Integration & QA | Testing end-to-end, kalibrasi, dokumentasi GitHub |

> **Kontribusi GitHub**: Setiap anggota wajib commit secara rutin dengan format `[peran]: deskripsi`. Penilaian kolaborasi dilihat dari *contribution graph* dan kualitas commit message masing-masing anggota.

---

### 9. Risiko dan Mitigasi

| Jenis Risiko | Deskripsi | Rencana Mitigasi |
|---|---|---|
| **Risiko Hardware** | Chip overvoltage, noise sinyal analog, keterbatasan SRAM (8 KB) | Decoupling capacitor, RC filter, perencanaan alokasi memori di awal |
| **Risiko Firmware** | Bug pada ISR (Interrupt Service Routine), race condition variabel global | Gunakan `volatile`, `ATOMIC_BLOCK`, unit test tiap modul secara terpisah |
| **Risiko Waktu** | Keterlambatan pengiriman komponen atau debugging hardware yang lama | Order komponen di Minggu 1, punya cadangan komponen kritis |
| **Risiko Komunikasi (AT-cmd)** | Response parsing ESP-01 yang tidak konsisten, timeout | Implementasi state machine parser AT-response, timeout handling |

---

### 10. Kesimpulan

**Mengapa Proyek Ini Layak Diterima?**

Tekankan pada:
- Relevansi masalah dengan kehidupan nyata dan pengguna yang jelas.
- Keandalan solusi embedded berbasis AVR ATmega2560 (deterministik, tidak bergantung cloud).
- Potensi pengembangan lanjutan dan produksi massal jika dikembangkan lebih jauh.
- Kompetensi teknis yang akan diperoleh tim dari proyek ini.

---

### 11. Lampiran

- [ ] Skematik atau diagram arsitektur sistem (KiCad / Fritzing / gambar tangan)
- [ ] Datasheet sensor dan komponen utama yang digunakan
- [ ] Tabel spesifikasi teknis lengkap (tegangan kerja, arus, protokol komunikasi)
- [ ] Link simulasi Wokwi atau Proteus (jika sudah ada)
- [ ] Referensi atau aplikasi sejenis yang menginspirasi proyek

## Referensi

- https://github.com/hendrieepis/Git-Mudah-Panduan-Praktis
