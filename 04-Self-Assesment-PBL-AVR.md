# Self-Assessment: Evaluasi Startup Proyek Embedded System (AVR ATmega2560)

Matriks ini digunakan oleh kelompok untuk mengevaluasi kelayakan dan kualitas proyek embedded system berbasis AVR ATmega2560 yang dikembangkan. Gunakan sebagai bahan diskusi internal sebelum presentasi ke dosen/investor.

---

## Matriks Self-Assessment

| Aspek Penilaian | Bobot (%) | Skala 1–5 | Deskripsi Penilaian |
|---|---|---|---|
| **1. Inovasi Solusi** | 20% | 1: Meniru proyek yang sudah ada tanpa modifikasi. 5: Solusi baru yang belum ada di pasaran lokal, kreatif. | Apakah proyek ini membawa pendekatan baru dalam menyelesaikan masalah nyata? Apakah penggunaan AVR ATmega2560 memberikan keunggulan spesifik (banyak I/O, kontrol real-time, low-cost) dibanding solusi lain? |
| **2. Kelayakan Teknis** | 25% | 1: Alat tidak berfungsi atau banyak bug kritis. 5: Semua fungsi berjalan stabil, efisien, dan terdokumentasi. | Kualitas implementasi firmware dan hardware. Apakah sistem berjalan sesuai spesifikasi? Apakah penggunaan Timer, ADC, Interrupt, dan USART sesuai kaidah embedded systems? |
| **3. Modularitas dan Ekstenabilitas Firmware** | 20% | 1: Semua kode dalam satu fungsi, sulit dipahami. 5: Kode modular, ada header file per modul, mudah ditambah fitur. | Apakah struktur firmware terorganisir dengan baik (fungsi terpisah per modul, header file)? Apakah mudah untuk menambahkan fitur baru atau mengganti sensor tanpa merombak seluruh kode? |
| **4. Keandalan dan Robustness Sistem** | 15% | 1: Sering hang, crash, atau data tidak valid. 5: Error handling lengkap, watchdog aktif, stabil dalam penggunaan panjang. | Apakah sistem menangani kondisi tak terduga dengan baik? Adakah validasi data sensor, timeout pada komunikasi serial, dan Watchdog Timer sebagai safety net? |
| **5. Keberlanjutan dan Potensi Produk** | 10% | 1: Hanya sebagai prototipe lab, tidak ada nilai praktis. 5: Produk bisa dikembangkan lebih lanjut, ada pengguna nyata yang tertarik. | Apakah proyek ini memiliki potensi untuk dikembangkan menjadi produk riil? Apakah ada pengguna nyata (petani, pelaku industri, masyarakat) yang bisa memanfaatkannya? |
| **6. Efisiensi Biaya dan Sumber Daya** | 10% | 1: BOM mahal, konsumsi daya tinggi, resource AVR boros. 5: BOM efisien, hemat daya, penggunaan SRAM dan Flash terencana. | Apakah Bill of Materials (BOM) realistis dan cost-effective? Apakah konsumsi memori (SRAM/Flash) direncanakan dengan baik? Apakah ada optimasi daya jika menggunakan baterai? |

**Total: 100%**

---

## Panduan Skala Penilaian

| Nilai | Interpretasi |
|---|---|
| **1** | Tidak memadai — perlu pengerjaan ulang yang signifikan |
| **2** | Di bawah standar — ada kemajuan tetapi masih banyak kekurangan mendasar |
| **3** | Memenuhi syarat minimal — bekerja tetapi belum optimal |
| **4** | Baik — beberapa aspek melampaui ekspektasi |
| **5** | Sangat baik — melebihi ekspektasi, siap dipresentasikan ke industri |

---

## Penjelasan Detail Setiap Aspek

### 1. Inovasi Solusi (20%)
Apakah tim menghadirkan pendekatan baru, bukan sekadar mengikuti tutorial yang sudah ada? Contoh inovasi:
- Mengombinasikan dua sensor untuk mendeteksi parameter yang sebelumnya hanya bisa dideteksi dengan alat mahal.
- Menggunakan algoritma kontrol (PID) daripada kontrol on/off sederhana.
- Antarmuka pengguna yang intuitif melalui LCD + navigasi button.

### 2. Kelayakan Teknis (25%)
Apakah sistem berjalan sesuai spesifikasi yang dijanjikan di proposal? Fokus pada:
- **Akurasi**: Data sensor seberapa dekat dengan nilai referensi?
- **Stabilitas**: Apakah sistem bisa berjalan >1 jam tanpa reset atau hang?
- **Efisiensi**: Apakah Timer digunakan untuk multitasking daripada `delay()` berlapis?
- **Komunikasi**: Apakah UART/SPI/I2C bekerja andal dengan framing error minimal?

### 3. Modularitas dan Ekstenabilitas Firmware (20%)
Struktur firmware yang baik adalah investasi jangka panjang. Evaluasi:
- Apakah setiap sensor/aktuator punya file/fungsi driver tersendiri?
- Apakah konstanta konfigurasi (pin number, baud rate, threshold) terpusat di satu file header?
- Apakah kode bisa dipahami oleh anggota lain tanpa penjelasan lisan?

### 4. Keandalan dan Robustness Sistem (15%)
Sistem yang handal bisa beroperasi tanpa pengawasan manusia. Evaluasi:
- **Watchdog Timer**: Aktifkah? Berapa timeout-nya?
- **Validasi Sensor**: Apakah ada pengecekan jika sensor memberikan nilai di luar rentang normal?
- **Timeout UART**: Apakah program tidak stuck menunggu response yang tidak datang?
- **AT-Command Error Handling**: Apakah ada retry jika koneksi ESP-01 gagal?

### 5. Keberlanjutan dan Potensi Produk (10%)
Pertimbangan keberlanjutan dari sudut pandang "startup":
- Bisakah alat ini diproduksi secara massal dengan harga yang terjangkau?
- Adakah komunitas atau pelanggan nyata yang bisa dihubungi untuk validasi?
- Apakah ada rencana pengembangan v2.0 jika proyek ini dilanjutkan?

### 6. Efisiensi Biaya dan Sumber Daya (10%)
Efisiensi adalah kunci dalam embedded systems:
- **BOM Cost**: Apakah total biaya komponen masuk akal dibanding nilai yang diberikan?
- **SRAM Usage**: Apakah ada risiko memory overflow? Sudah dihitung penggunaan maksimalnya?
- **Power**: Apakah ada mode hemat daya jika alat ditenagai baterai?

---

## Pertimbangan Tambahan untuk Evaluasi "Investor"

- **Kedalaman Teknis Tim**: Apakah tim bisa menjelaskan kenapa memilih frekuensi Timer tertentu, resolusi ADC, atau baud rate UART yang digunakan?
- **Dokumentasi**: Apakah GitHub repository rapi, README lengkap, dan skematik tersedia?
- **Demo Langsung**: Apakah alat bekerja saat didemonstrasikan di hadapan evaluator?
- **Penanganan Pertanyaan Mendalam**: Apakah tim bisa menjawab "apa yang terjadi jika sensor tidak terhubung?" atau "bagaimana jika koneksi ESP terputus di tengah pengiriman?"

---

## Komentar Self-Assessment Tim

**Kekuatan proyek kami:**

1.
2.
3.

**Area yang perlu ditingkatkan:**

1.
2.
3.

**Rencana perbaikan sebelum presentasi final:**

1.
2.
3.

---

*Matriks ini dapat digunakan sebagai panduan evaluasi internal tim dan sebagai bahan diskusi dengan dosen pembimbing di setiap sesi progress review.*
