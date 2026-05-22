# Lembar Kerja Survei Empiris (Minggu 1)
### Aktivitas Kelompok: Hunting Real-Problem & Empathy Mapping

**Instruksi:** Sebelum kelompok Anda menulis kode program atau merancang skematik, turunlah ke lingkungan sekitar (panti wreda, puskesmas, pasar, fasilitas kampus, atau UMKM). Gunakan lembar kerja ini untuk memvalidasi bahwa proyek Anda benar-benar dibutuhkan oleh manusia, bukan sekadar menggugurkan kewajiban tugas kuliah.

---

### Bagian 1: Log Aktivitas Survei Lapangan
* **Tanggal & Waktu Survei:**
* **Lokasi/Mitra Spesifik:**
* **Anggota Tim yang Hadir:**

---

### Bagian 2: Empathy & Friction Mapping (Potret Masalah)

1. **Say & Do (Apa yang Mitra Katakan & Lakukan?):**
   *(Tuliskan keluhan langsung atau tindakan manual tidak efisien yang Anda saksikan sendiri di lapangan).*
   * *Kutipan Wawancara:* "..."
   * *Tindakan Manual:* (Contoh: Petugas harus bolak-balik menengok tangki air setinggi 3 meter untuk memastikan air tidak meluber).

2. **Pain Points (Poin Frustrasi Utama):**
   *(Apa kerugian terbesar yang mereka alami jika kondisi ini dibiarkan? Kehilangan waktu? Kelelahan fisik? Risiko keselamatan?)*
   * 3. **SDGs Alignment:**
   *(Sasar target SDGs yang relevan dari masalah di atas. Jangan terbalik! Masalah dulu, baru cari nomor SDG).*
   * **SDG yang Disasar:** SDG No. ____ (________________________)

---

### Bagian 3: Jembatan Masalah Manusia ke Peripheral AVR (Technology Mapping)

*Gunakan tabel di bawah ini untuk memetakan bagaimana masalah nyata di atas akan diselesaikan di level hardware menggunakan peripheral internal ATmega2560 secara bare-metal C.*

| Friksi/Masalah Manusia di Lapangan | Solusi Fisis (Sensor/Aktuator) | Fitur/Peripheral Internal ATmega2560 yang Wajib Digunakan | Alasan Teknis Pemilihan Fitur |
| :--- | :--- | :--- | :--- |
| *Contoh: Lansia berisiko jatuh di kamar mandi panti jompo tanpa ada yang tahu secara cepat.* | Sensor Akselerometer (Analog) + Buzzer Alarm lokal. | **ADC** & **External Interrupt** | ADC digunakan untuk membaca sensor analog secara kontinu. External Interrupt digunakan untuk mendeteksi push-button darurat jika lansia masih sadar dan menekan tombol. |
| | | | |
| | | | |

---

### Bagian 4: Pernyataan Komitmen Kelompok

> *"Kami menyatakan bahwa ide proyek ini didasarkan pada masalah nyata hasil observasi lapangan pada Minggu 1, bukan sekadar menyalin proyek hobi dari internet. Kami berkomitmen untuk menyelesaikan masalah [Sebutkan subjek/mitra] melalui keandalan sistem embedded tingkat rendah (register-level) pada ATmega2560."*
>
> **Tanda Tangan Elektronik Kelompok (Tuliskan Nama & NIM):**
> 1. ...
> 2. ...
