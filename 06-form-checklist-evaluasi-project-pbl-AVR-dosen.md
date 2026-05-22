# Form Checklist Evaluasi Project PBL Microcontroller (AVR ATmega2560)

## Informasi Project
* Tanggal : \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
* Nama Tim: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
*   Anggota Tim:
    1. \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ (Project Leader)
    2. \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ (Hardware Spec)
    3. \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ (Firmware Dev)
    4. \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ (Integration)

## A. Dokumentasi Project (GitHub)

### Repository Management
* [ ] Repository terstruktur (Src, Docs, Hardware, Assets)
* [ ] README.md mencantumkan Spesifikasi Alat & Pinout Mapping
* [ ] Commit message mencerminkan progres fitur hardware/firmware
* [ ] Issues digunakan untuk tracking bug/kendala hardware

### Kelengkapan Dokumentasi Teknis
* [ ] Skematik Hardware (PDF/Image)
* [ ] Desain PCB (Gerber files/Layout)
* [ ] Foto Prototipe (Breadboard & Finished Product)
* [ ] Diagram Blok Sistem (Alur kerja alat)
* [ ] Penjelasan Pinout (Pin ATmega2560 yang digunakan)
* [ ] Flowchart Firmware (Logika program)
* [ ] Source Code lengkap dengan komentar
* [ ] Progress report mingguan

## B. Desain dan Perencanaan Hardware

### Analisis Peripheral
* [ ] Justifikasi penggunaan ATmega2560 (Kenapa butuh banyak I/O/Peripheral?)
* [ ] Perencanaan penggunaan Timer (PWM, Counter, atau Scheduling)
* [ ] Perencanaan penggunaan ADC (Resolusi dan Referensi Tegangan)
* [ ] Perencanaan Komunikasi (USART, I2C, atau SPI)

### Diagram dan Arsitektur
* [ ] Wiring Diagram yang jelas
* [ ] Desain 3D Kemasan (Opsional/Nilai Tambah)
* [ ] Rencana Power Supply (Regulasi tegangan & Proteksi)

## C. Implementasi Hardware (Physical)

### Kualitas Perakitan
* [ ] Pemilihan komponen sesuai spesifikasi
* [ ] Kualitas penyolderan (Jika menggunakan PCB)
* [ ] Kerapihan pengabelan (Wiring management)
* [ ] Penanganan Noise (Kapasitor decoupling, ground plane)

### Power Management
* [ ] Implementasi indikator power
* [ ] Pengukuran konsumsi arus (Standby vs Active)
* [ ] Implementasi fitur hemat energi (Sleep modes jika relevan)

## D. Implementasi Software (Firmware)

### Struktur Kode dan Efisiensi
* [ ] Kode modular (Penggunaan fungsi/header file)
* [ ] Minim penggunaan `delay()`, beralih ke `millis()` atau Timers
* [ ] Penggunaan Interrupts untuk input kritikal (Sensor/Button)
* [ ] Implementasi Error Handling (Watchdog Timer, validasi sensor)
* [ ] Manipulasi Register (Nilai tambah untuk Bare Metal approach)

### Fitur dan Performa
* [ ] Pembacaan sensor presisi (Averaging/Filtering)
* [ ] Kontrol aktuator responsif (PWM/PID jika relevan)
* [ ] Komunikasi data stabil (Serial Baudrate, Protocol Checksum)

## E. Testing dan Validasi

### Quality Assurance (QA)
* [ ] Unit Testing (Tiap sensor/modul dites terpisah)
* [ ] Integration Testing (Semua modul bekerja bersama)
* [ ] Stress Testing (Uji ketahanan alat dalam durasi lama)
* [ ] Uji Akurasi/Kalibrasi (Data alat vs Alat ukur standar)

## F. Presentasi dan Demo
* [ ] Demonstrasi fungsi utama alat tanpa kendala
* [ ] Penjelasan Code Walkthrough (Menjelaskan logika program)
* [ ] Kemampuan menjawab pertanyaan teknis (Deep dive ke hardware/software)

## Penilaian Akhir (Skala 1-5)

1. Dokumentasi dan Manajemen Project: \_\_/5
2. Desain dan Perencanaan Hardware: \_\_/5
3. Implementasi Hardware (Fisik): \_\_/5
4. Implementasi Firmware (Software): \_\_/5
5. Testing dan Validasi: \_\_/5
6. Presentasi dan Demo: \_\_/5

**Total Nilai: \_\_/30**

### Catatan Evaluator
```
Kekuatan Project:
1. 

Area Pengembangan:
1. 

Rekomendasi:
1. 
```
Evaluator: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ Tanggal: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
