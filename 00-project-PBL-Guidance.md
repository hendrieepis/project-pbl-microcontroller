# Panduan Proyek Berbasis PBL Microcontroller (AVR ATmega2560)

Untuk merancang proyek Microcontroller berbasis **Project-Based Learning (PBL)** dengan fokus pada chip **AVR ATmega2560**, berikut adalah guideline yang dirancang untuk membangun kompetensi embedded systems melalui proyek nyata yang berdampak langsung.

> ### ⚠️ Catatan Penting: Visualisasi Tidak Harus Pakai Internet
>
> Proyek **tidak diwajibkan menggunakan internet** untuk menampilkan data. Visualisasi dan monitoring dapat dilakukan sepenuhnya **di komputer desktop/laptop** menggunakan tools seperti:
> - **Python + Tkinter** — GUI sederhana bawaan Python, cocok untuk dashboard ringan tanpa dependensi tambahan.
> - **Python + PyQt / PySide** — GUI lebih kaya fitur, mendukung widget dan layout yang lebih kompleks.
> - **Python + wxPython (wxWidget)** — alternatif GUI Python berbasis native OS, tampilan menyesuaikan platform.
> - **Python + matplotlib / pyserial** — baca data dari port serial AVR dan tampilkan grafik real-time.
> - **Processing IDE** — visualisasi data serial berbasis canvas, sintaks mirip Arduino.
> - **Node-RED** — visual flow-based programming, cocok untuk dashboard interaktif via browser lokal (tanpa internet).
> - **Serial Plotter Arduino IDE** — visualisasi sederhana tanpa instalasi tambahan.
>
> **Mahasiswa bebas menggunakan software atau framework visualisasi apapun** selama dapat membaca data dari port serial AVR (UART) dan menampilkannya secara informatif. Tidak ada batasan pilihan tools — yang dinilai adalah kejelasan data yang ditampilkan dan relevansinya dengan proyek.
>
> Pendekatan ini **lebih sederhana, tidak butuh konfigurasi jaringan**, dan tetap memenuhi semua tujuan pembelajaran. Pilih internet/cloud hanya jika ada alasan kuat dari kebutuhan proyek (contoh: monitoring jarak jauh dari lokasi berbeda).

> ### Catatan Penting: Posisi ESP dalam Mata Kuliah Ini
>
> Jika proyek membutuhkan konektivitas internet, modul **ESP8266/ESP-01 boleh digunakan hanya sebagai modem eksternal** melalui komunikasi **AT-Command via UART**. Mahasiswa **tidak dituntut** mempelajari arsitektur atau SDK ESP — chip tersebut diperlakukan persis seperti modul GSM/SIM800 yang menerima perintah serial. Contoh: `AT+CWJAP`, `AT+CIPSTART`, `AT+CIPSEND`.
>
> **Fokus utama tetap pada pemrograman dan penguasaan peripheral AVR ATmega2560.**

---

## 1. Struktur Tim — 6 Orang per Kelompok

| No | Peran | Jumlah | Tanggung Jawab Utama |
|---|---|---|---|
| 1 | **Project Manager** | 1 | Koordinasi tim, manajemen GitHub Project/Issues, timeline, presentasi, dokumentasi teknis |
| 2 | **Hardware Designer** | 1 | Perancangan skematik dan PCB (KiCad/EasyEDA), BOM komponen |
| 3 | **Hardware Technician** | 1 | Soldering, assembly, wiring, foto dokumentasi hardware per tahapan |
| 4 | **Firmware Developer** | 2 | Simulasi Wokwi, pemrograman AVR C/C++, driver peripheral (Timer, ADC, Interrupt, UART) |
| 5 | **Software & Integration** | 1 | Visualisasi data (Python GUI/Node-RED), integrasi sistem end-to-end, pengujian & kalibrasi |

> **Semua anggota wajib berkontribusi ke GitHub.** Penilaian kolaborasi dilihat dari jumlah dan kualitas commit masing-masing anggota — bukan hanya siapa yang upload file akhir.

> **Catatan Pembagian Peran Hardware:** Hardware Designer dan Hardware Technician adalah dua peran berbeda — satu fokus di desain digital (skematik/PCB di komputer), satu fokus eksekusi fisik (soldering/assembly). Pemisahan ini mencegah bottleneck karena keduanya bisa berjalan paralel. Jika alat/kapasitas terbatas, kedua peran ini dapat dipegang satu orang yang merangkap, dan slot satunya dialihkan ke Firmware atau Software.

**Pembentukan kelompok**: Lakukan survei awal untuk mengetahui keahlian mahasiswa (hardware, firmware, atau software), lalu bentuk kelompok yang komplementer. Semua anggota langsung bergabung ke repository GitHub tim di hari pertama.

---

## 2. Kategori Proyek yang Dianjurkan (Real-World Problems)

Pilih masalah nyata dari lingkungan sekitar yang dapat diselesaikan dengan embedded system. Proyek harus **sederhana namun bermanfaat** dan **terukur hasilnya**.

| Kategori | Contoh Proyek | Masalah yang Diselesaikan |
|---|---|---|
| **Lingkungan & Pertanian** | Monitoring kualitas air tambak (suhu, pH, turbidity) | Petani ikan butuh data kondisi air secara berkala |
| **Kesehatan & Keselamatan** | Sistem deteksi kebakaran dini (asap + CO + suhu) | Proteksi dini terhadap kebakaran di kos/gedung |
| **Industri & Otomasi** | Timbangan digital dengan logging data via UART | Proses produksi butuh akurasi dan rekam data berat |
| **Transportasi & Fasilitas** | Sistem parkir sederhana dengan counter slot dan display | Informasi ketersediaan parkir secara real-time |
| **Monitoring Kualitas Udara** | Alat ukur PM2.5 dan CO dalam ruangan dengan alarm | Kualitas udara kelas/laboratorium perlu dipantau |
| **Sistem Administrasi** | Presensi berbasis RFID dengan logging EEPROM dan UART | Pencatatan kehadiran otomatis dan akurat di lab |
| **Kontrol & Regulasi** | Pengontrol suhu inkubator telur dengan PID | Inkubator manual tidak konsisten suhunya |

**Kriteria pemilihan proyek yang baik:**
- Ada masalah nyata yang dapat dijelaskan dengan data (siapa yang dirugikan? seberapa besar dampaknya?)
- Dapat direalisasikan dengan peripheral AVR (ADC, Timer, USART, SPI, I2C)
- Berdampak langsung pada pengguna akhir yang spesifik dan bisa diidentifikasi

### 🚨 Aturan Emas Pemilihan Judul & Validasi Masalah (Problem-Driven, Not Tech-Driven)

Kelompok **dilarang keras** mengajukan judul yang berbasis nama komponen, sensor, atau fungsi generik tiruan tutorial internet (Contoh salah: *“Sistem Monitoring Suhu berbasis ATmega2560”* atau *“Alat Ukur Deteksi Jatuh untuk Manula”*). 

Judul dan ide proyek wajib lahir dari friksi nyata di masyarakat dengan memenuhi rumusan **Who (Subjek)**, **Where (Lokasi/Mitra)**, dan **Framing SDGs**.

**Format Judul yang Diterima:**
`[Solusi Embedded AVR] untuk [Mengatasi Masalah Spesifik X] pada [Subjek/Mitra Nyata] dalam Mendukung SDG No. [Y]`

* ❌ **Contoh Judul Ditolak:** *Sistem Antrean Pintar Berbasis IoT ATmega2560.* (Abstrak, tidak jelas untuk siapa, terindikasi copy-paste tutorial).
* ✔️ **Contoh Judul Diterima:** *Sistem Manajemen Beban Antrean Inklusif untuk Kelompok Lansia di Puskesmas Sukolilo (Mendukung SDG 11: Kota & Komunitas Berkelanjutan).*

---

## 3. Ketentuan Hardware

- **Arduino Mega Shield sudah dicetak di JLC PCB** — kelompok **tidak perlu mendesain PCB dari awal**.
- Tugas Hardware Specialist: **menyolder komponen** (resistor, kapasitor, header pin, connector sensor, LED indikator, dsb.) pada shield yang sudah tersedia.
- **Yang dinilai dari hardware**: kerapian soldering, ketepatan penempatan komponen, kebersihan PCB, dan kualitas sambungan (tidak ada cold joint, tidak ada solder bridge).
- Setelah soldering selesai, Shield dipasang ke Arduino Mega 2560 dan diuji fungsinya.

---

## 4. Ketentuan Simulasi Wokwi

Karena waktu terbatas, simulasi menggunakan **komponen proxy** yang merepresentasikan sensor dan aktuator nyata:

| Komponen Proxy di Wokwi | Merepresentasikan | Peripheral AVR yang Dilatih |
|---|---|---|
| **LED (digital)** | Lampu indikator, relay on/off, buzzer status | Digital Output, GPIO |
| **LED (PWM)** | Motor DC (kecepatan), heater (intensitas), lampu dimmer | Timer PWM, `analogWrite()` |
| **Potentiometer** | Sensor suhu, sensor jarak, sensor cahaya (LDR), sensor kelembaban | ADC, `analogRead()` |
| **Button / Push Switch** | Sensor batas (limit switch), trigger alarm, input pengguna | Digital Input, External Interrupt |
| **Serial Monitor** | Output data ke PC, logging, status sistem | UART, `Serial.print()` |

> **Prinsip**: logika firmware yang dibuat di simulasi **identik** dengan hardware nyata — hanya pin dan library sensor yang berbeda.

---

## 5. Guideline Teknis untuk ATmega2560

### Bare Metal vs Library
Dorong mahasiswa untuk memahami manipulasi register langsung (bitwise operation) minimal untuk satu peripheral (Timer atau ADC). Nilai tambah diberikan untuk pendekatan bare metal yang benar.

### ESP sebagai Modem AT-Command
Jika proyek memerlukan koneksi internet, integrasikan ESP-01 melalui salah satu port **USART** ATmega2560:
```
ATmega2560 (TX1/RX1) ←UART→ ESP-01
```
Mahasiswa cukup memahami format AT-command, bukan arsitektur ESP:
- `AT+CWJAP="SSID","password"` → Connect WiFi
- `AT+CIPSTART="TCP","server",port` → Buka koneksi TCP
- `AT+CIPSEND=len` → Kirim data

### Robustness
- **Hardware**: Kapasitor decoupling (100nF) di setiap VCC chip, ground plane yang baik, RC filter pada input analog.
- **Firmware**: Watchdog Timer sebagai safety net, validasi data sensor (range check), timeout pada komunikasi serial.

### Documentation-First
Setiap perubahan hardware atau firmware wajib didokumentasikan di GitHub (commit message bermakna, README selalu update, foto hardware per milestone).

---

## 6. Panduan Kontribusi GitHub

Setiap anggota tim **wajib melakukan commit secara berkala** (minimal 3 commit per minggu per orang).

### Format Commit Message yang Diharapkan

```
[peran]: deskripsi singkat apa yang dilakukan

Contoh:
[firmware]: implementasi Timer1 non-blocking untuk PWM LED
[hardware]: foto hasil soldering resistor dan header pin
[docs]: update README dengan Pin Mapping dan blok diagram
[qa]: uji integrasi ADC potensio dengan output Serial Monitor
[pm]: tambah task tracking di GitHub Projects untuk Minggu 2
```

### Yang Dinilai dari GitHub

| Aspek | Indikator Baik | Indikator Buruk |
|---|---|---|
| **Jumlah commit** | Setiap anggota punya commit di setiap minggu | Hanya 1-2 orang yang commit, sisanya tidak ada history |
| **Kualitas commit message** | Jelas menggambarkan apa yang berubah dan mengapa | "update", "fix", "final", "upload file" |
| **Distribusi kontribusi** | Semua anggota punya contribution graph yang aktif | Semua commit dari 1 akun saja |
| **Isi repository** | Kode, foto hardware, skematik, video, README update berkala | File acak tanpa struktur folder |

### Struktur Repository yang Direkomendasikan

```
📁 nama-project/
├── 📁 firmware/          ← Source code .ino / .cpp
│   └── main.ino
├── 📁 simulation/        ← File simulasi Wokwi (diagram.json)
├── 📁 hardware/          ← Foto PCB, foto soldering, foto alat jadi
├── 📁 docs/              ← Skematik, blok diagram, flowchart, slide
└── README.md             ← Dokumentasi utama (selalu diupdate!)
```

---

## 7. Timeline 3 Minggu

---

### Minggu 1: Survey Lapangan, Ideasi, dan Proposal

**Fokus**: Menemukan masalah nyata, membentuk tim, dan membuat proposal berbasis bukti lapangan.

#### Kegiatan Dalam Kelas (Awal Minggu)
- Penjelasan aturan PBL, penilaian, dan ketentuan GitHub.
- **Pembentukan kelompok** (6 orang) — survei minat dan keahlian mahasiswa.
- Penugasan peran di tiap kelompok.
- Setiap anggota langsung **membuat akun GitHub** (jika belum ada) dan **diundang sebagai collaborator** ke repository tim.

#### Kegiatan di Luar Kelas (Sepanjang Minggu 1)
- **Survey lapangan mandiri**: Kunjungi lokasi yang relevan dengan ide proyek.
  - **Foto**: dokumentasikan masalah yang ada di lapangan secara visual.
  - **Wawancara**: tanyakan kepada minimal 2 orang yang terdampak masalah tersebut.
  - **Data pendukung**: catat fakta atau angka yang menunjukkan dampak masalah.
- Brainstorming solusi: komponen apa, sensor apa, aktuator apa yang dibutuhkan?
- Tentukan **proxy Wokwi** untuk tiap sensor/aktuator (lihat tabel di atas).
- Buat blok diagram sistem awal dan Pin Mapping ATmega2560.
- Setup GitHub: buat repository, struktur folder, commit README awal, aktifkan GitHub Projects.

#### Presentasi Proposal (Akhir Minggu 1 — di Kelas)
Setiap kelompok presentasi **maksimal 10 menit** ke kelas (format pitch ke "investor"):

1. **Problem Statement** + foto/video lapangan + kutipan hasil wawancara.
2. **Solusi yang diusulkan**: deskripsi singkat cara kerja sistem.
3. **Blok Diagram**: komponen utama dan aliran data.
4. **Proxy Simulation Plan**: peta sensor/aktuator nyata → komponen Wokwi yang digunakan.
5. **BOM dan estimasi biaya**: daftar komponen yang perlu dibeli.
6. **Pembagian tugas**: siapa mengerjakan apa di Minggu 2 dan 3.

> **Output Wajib Minggu 1:**
> - [ ] Repository GitHub dibuat dan semua anggota terdaftar.
> - [ ] Foto survey lapangan di-upload ke `docs/survey/`.
> - [ ] README awal berisi deskripsi proyek, anggota, dan peran.
> - [ ] Slide presentasi di-commit ke `docs/`.
> - [ ] Proposal disetujui dosen (atau revisi scope).

---

### Minggu 2: Simulasi Wokwi dan Pengembangan Firmware

**Fokus**: Membangun dan memvalidasi logika sistem di simulasi sebelum menyentuh hardware.

#### Kegiatan Firmware Developer
- Buat simulasi di **Wokwi** menggunakan LED, Potensio, dan Button sebagai proxy.
- Implementasikan **semua fitur utama** di level firmware:
  - Non-blocking scheduling dengan `millis()` atau Timer hardware.
  - Pembacaan ADC (potensio) dengan averaging minimal 10 sampel.
  - Input digital dengan External Interrupt (button) atau debounce software.
  - Output PWM (LED dimmer sebagai proxy motor/heater).
  - UART Serial Monitor untuk debug dan logging data.
- Commit progress firmware secara berkala dengan message yang jelas.

#### Kegiatan Hardware Specialist
- **Mulai soldering** komponen pada Shield Arduino Mega (JLC PCB).
  - Dokumentasikan dengan foto **sebelum** dan **sesudah** tiap sesi soldering.
  - Foto detail: tampak atas, tampak bawah PCB.
- Upload foto ke `hardware/` dengan nama file yang deskriptif.

#### Kegiatan Project Manager & Integration
- Update GitHub Projects: tandai task yang selesai, buka task baru jika ada perubahan scope.
- Pastikan semua anggota commit secara rutin.
- Siapkan progress report mingguan (bisa di README atau file terpisah di `docs/`).

#### Progress Review (Akhir Minggu 2 — di Kelas)
Demo simulasi Wokwi berjalan + tunjukkan foto progress soldering.

> **Output Wajib Minggu 2:**
> - [ ] Simulasi Wokwi berfungsi (link di README).
> - [ ] Video singkat demo simulasi di-commit ke GitHub atau link YouTube.
> - [ ] Semua anggota memiliki minimal 3 commit bermakna di Minggu 2.
> - [ ] Foto progress soldering di `hardware/`.
> - [ ] Flowchart firmware di-commit ke `docs/`.

---

### Minggu 3: Perakitan Hardware, Integrasi, dan Final Demo

**Fokus**: Soldering selesai, firmware dari simulasi diadaptasi ke hardware nyata, dan demo final.

#### Kegiatan Hardware Specialist
- **Selesaikan soldering** seluruh komponen pada Shield.
- Pasang Shield ke Arduino Mega 2560.
- **Quality check hardware**:
  - Periksa setiap sambungan solder dengan multimeter (continuity test).
  - Pastikan tidak ada short circuit antar jalur.
- Foto hasil akhir PCB (tampak atas dan bawah) dan alat secara keseluruhan.

#### Kegiatan Firmware Developer & Integration
- **Adaptasi firmware** dari simulasi Wokwi ke hardware nyata:
  - Ganti pin proxy → pin sensor/aktuator nyata.
  - Sesuaikan ADC range dengan tegangan output sensor aktual.
  - Uji tiap modul secara terpisah (unit test manual) sebelum integrasi penuh.
- Integrasi penuh: semua modul bekerja bersama.
- Kalibrasi: bandingkan data sensor alat dengan alat ukur referensi, catat selisihnya.

#### Kegiatan Project Manager
- Pastikan seluruh dokumentasi GitHub lengkap sebelum presentasi:
  - README final (dengan foto alat jadi, video cara kerja, penjelasan penggunaan).
  - Semua file tersedia: skematik, flowchart, foto, slide, source code.

#### Final Presentation & Demo (Akhir Minggu 3 — di Kelas)
Presentasi **maksimal 15 menit per kelompok**:

1. **Demo alat langsung** — tunjukkan skenario penggunaan nyata.
2. **Code Walkthrough** — jelaskan bagian firmware yang paling teknis (Timer, ADC, Interrupt).
3. **Hardware Showcase** — tunjukkan PCB, jelaskan proses soldering.
4. **GitHub Review** — tampilkan contribution graph dan riwayat commit semua anggota.
5. **Tanya Jawab** — dosen/evaluator mengajukan pertanyaan teknis mendalam.

> **Output Wajib Minggu 3:**
> - [ ] Alat fisik berfungsi dan siap demo.
> - [ ] Foto alat jadi (hardware) di-upload ke `hardware/`.
> - [ ] Video cara kerja alat di GitHub atau YouTube (link di README).
> - [ ] README final lengkap dan rapi.
> - [ ] Setiap anggota memiliki contribution graph yang aktif (minimal 3 commit di Minggu 3).
> - [ ] Source code final di-commit ke `firmware/`.

---

## 8. Mekanisme Penilaian

| Komponen | Bobot | Indikator |
|---|---|---|
| **Proposal & Desain Arsitektur** | 20% | Kejelasan masalah, ketepatan pemilihan peripheral, kelengkapan Pin Mapping |
| **Progress Report & Lab Work** | 20% | Kedisiplinan implementasi bertahap, keaktifan di lab, kualitas dokumentasi mingguan |
| **Technical Excellence** | 30% | Efisiensi Timer/Interrupt, kualitas hardware (soldering, wiring), struktur kode modular |
| **Presentasi Akhir & Demo** | 30% | Alat berfungsi sesuai skenario, kemampuan menjawab pertanyaan teknis, penanganan kondisi tak terduga |

---

## 9. Form Evaluasi Mingguan

| Aspek Evaluasi | Minggu 1 | Minggu 2 | Minggu 3 |
|---|---|---|---|
| Relevansi Problem & Bukti Lapangan (1–5) | | | |
| Progres Teknis Firmware (1–5) | | | |
| Kualitas Hardware / Soldering (1–5) | | | |
| Kolaborasi & Kontribusi GitHub (1–5) | | | |
| Kualitas Deliverables (1–5) | | | |
| Presentasi / Demo (1–5) | | | |
| Catatan Dosen | | | |

---

## 10. Rubrik Penilaian

### A. Penilaian Individu (via GitHub)

#### 1. Kreativitas dan Inovasi Teknis (15%)

| Kriteria | 1 (Kurang) | 2 (Cukup) | 3 (Baik) | 4 (Sangat Baik) |
|---|---|---|---|---|
| **Orisinalitas Solusi** | Meniru tutorial tanpa modifikasi | Ada modifikasi kecil dari referensi | Solusi original untuk masalah nyata | Solusi inovatif dengan pendekatan yang belum umum |
| **Relevansi Masalah** | Masalah tidak nyata atau dibuat-buat | Ada masalah nyata tapi tidak ada bukti lapangan | Ada foto/wawancara yang mendukung | Bukti lapangan kuat: foto, wawancara, data quantitatif |

#### 2. Keterampilan Teknis (20%)

| Kriteria | 1 (Kurang) | 2 (Cukup) | 3 (Baik) | 4 (Sangat Baik) |
|---|---|---|---|---|
| **Kualitas Firmware** | Banyak `delay()`, tidak modular, kode sulit dibaca | Fungsi dasar jalan, ada sedikit `delay()` | Modular, minim `delay()`, ada error handling | Bersih, efisien, Watchdog aktif, terdokumentasi |
| **Penguasaan Peripheral** | Hanya `digitalRead/Write` | Menggunakan ADC atau Timer tapi tidak optimal | Timer, ADC, dan Interrupt digunakan dengan benar | Termasuk manipulasi register langsung (bare metal) |

#### 3. Kontribusi GitHub (20%)

| Kriteria | 1 (Kurang) | 2 (Cukup) | 3 (Baik) | 4 (Sangat Baik) |
|---|---|---|---|---|
| **Jumlah Commit** | < 3 commit total selama proyek | 3–5 commit tapi tidak rutin | Commit rutin tiap minggu (≥ 3/minggu) | Commit sangat aktif, mencerminkan progres harian |
| **Kualitas Commit Message** | "update", "fix", "upload file" | Ada deskripsi tapi sangat singkat | Jelas: `[peran]: apa yang dilakukan` | Sangat deskriptif, bisa jadi log progres yang terbaca |

---

### B. Penilaian Tim

#### 4. Kolaborasi Tim (15%)

| Kriteria | 1 (Kurang) | 2 (Cukup) | 3 (Baik) | 4 (Sangat Baik) |
|---|---|---|---|---|
| **Distribusi Kontribusi** | 1–2 orang mengerjakan semua, sisanya tidak ada commit | Sebagian anggota aktif | Semua anggota memiliki commit di tiap minggu | Contribution graph semua anggota merata dan aktif |
| **Pembagian Tugas** | Tidak jelas, tumpang tindih | Tugas dibagi tapi tidak dijalankan sesuai peran | Sesuai role yang ditetapkan | Setiap anggota bisa menjelaskan pekerjaan anggota lain |

#### 5. Kualitas Hardware — Soldering (15%)

| Kriteria | 1 (Kurang) | 2 (Cukup) | 3 (Baik) | 4 (Sangat Baik) |
|---|---|---|---|---|
| **Kualitas Soldering** | Banyak cold joint, solder bridge, atau komponen terbalik | Ada beberapa cold joint tapi alat masih berfungsi | Soldering bersih, sambungan baik | Soldering sangat rapi, profesional, bebas cold joint |
| **Kerapihan Komponen** | Komponen tidak rata, bengkok, atau tidak sesuai posisi | Cukup rapi tapi ada beberapa yang miring | Komponen terpasang rapi dan sesuai posisi | Tampilan PCB sangat rapi, terlihat seperti produk jadi |

#### 6. Presentasi dan Demo (15%)

| Kriteria | 1 (Kurang) | 2 (Cukup) | 3 (Baik) | 4 (Sangat Baik) |
|---|---|---|---|---|
| **Demo Alat** | Alat tidak berfungsi saat demo | Berfungsi sebagian | Semua fitur utama berfungsi | Semua fitur berfungsi termasuk edge case |
| **Penjelasan Teknis** | Tidak bisa menjelaskan cara kerja kode | Bisa jelaskan alur umum | Bisa jelaskan Timer, ADC, dan Interrupt yang digunakan | Bisa menjawab pertanyaan mendalam tentang register dan timing |

---

## 11. Tips untuk Mendorong Iklim Inovasi

1. **Observasi sebelum coding**: Tim yang terjun ke lapangan di Minggu 1 akan punya problem statement yang jauh lebih kuat dan motivasi yang lebih tinggi.
2. **Commit = progress visible**: Dorong mahasiswa untuk commit setiap kali menyelesaikan satu fungsi, bukan setelah semua selesai.
3. **Proxy simulation dulu**: Validasi logika firmware di Wokwi sebelum hardware — ini hemat waktu debugging hardware yang biasanya lama.
4. **Foto saat proses, bukan hanya hasil**: Foto saat proses soldering berlangsung jauh lebih berharga sebagai dokumentasi daripada hanya foto alat jadi.
5. **Pair programming untuk firmware**: Dua Firmware Developer bekerja bersama di satu laptop — satu coding, satu review — mempercepat deteksi bug.
6. **Sesi review antar kelompok**: Di akhir Minggu 2, minta kelompok lain untuk mencoba menggunakan simulasi Wokwi kelompok Anda — feedback langsung dari peers seringkali lebih jujur.

---

## 12. Form Refleksi Tim (Diisi Setiap Minggu di GitHub — `docs/refleksi-minggu-X.md`)

1. Apa tantangan teknis terbesar yang dihadapi tim minggu ini?
2. Bagaimana tim mengatasinya — solusi teknis apa yang ditemukan?
3. Commit mana yang paling signifikan minggu ini? Jelaskan mengapa.
4. Adakah perubahan desain dari rencana awal? Apa alasannya?
5. Apa target teknis yang harus selesai di minggu berikutnya?

---

## 13. Form Refleksi Individu (Diisi di Minggu 2 dan Minggu 3)

1. Commit mana yang paling Anda banggakan dan mengapa?
2. Peripheral AVR apa yang Anda implementasikan dan apa yang paling menantang?
3. Jika ada bug yang sulit diselesaikan, bagaimana akhirnya Anda menemukannya?
4. Apa yang Anda pelajari dari anggota tim lain yang tidak Anda ketahui sebelumnya?
5. Jika proyek ini dilanjutkan ke v2.0, fitur apa yang ingin Anda tambahkan?
