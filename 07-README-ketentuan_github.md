# Banner

Untuk kebutuhan GitHub, terutama jika gambar tersebut akan dipasang pada file **README.md** (sebagai banner di bagian atas atau penjelas proyek), ukuran dan *aspect ratio* yang tepat sangat penting agar gambar tidak terpotong, pecah, atau membuat *loading* halaman menjadi lambat.

Berikut adalah panduan ukuran yang paling tepat dan optimal untuk flyer produk di GitHub:

### 1. Rekomendasi Ukuran Utama (Landscape Banner)

Jika tujuannya adalah sebagai banner utama di bagian atas README:

- **Resolusi Ideal:** **1280 × 640 piksel** atau **1920 × 960 piksel**
- **Aspect Ratio:** **2:1** (Ini adalah rasio paling aman dan standar yang digunakan GitHub untuk *repository social preview*).
- **Alternatif Rasio (Widescreen):** **16:9** (seperti ukuran **1920 × 1080 piksel** atau gambar 11376980236193600027.jpeg). Rasio ini juga sangat bagus dan aman untuk tampilan desktop maupun mobile.

### 2. Batasan Teknis GitHub yang Harus Diperhatikan

Agar flyer produk Anda tampil maksimal tanpa kendala teknis, perhatikan batas aturan dari GitHub berikut:

- **Ukuran File (File Size):** Maksimal **10 MB** untuk gambar yang di-upload langsung ke *issue/markdown*. Namun, demi kenyamanan pengunjung agar *loading* README cepat, sangat disarankan menjaga ukuran file **di bawah 1 MB**.
- **Format File:** Gunakan **PNG** untuk kualitas teks yang tajam (terutama jika flyer memiliki banyak diagram/tulisan kecil) atau **JPEG** yang sudah dikompresi dengan baik untuk ukuran file yang lebih ringan.
- **Sifat Responsif:** GitHub secara otomatis akan menyesuaikan lebar gambar (*auto-scale*) agar pas dengan lebar dokumen README (max-width: 100%). Jadi, menggunakan orientasi **Landscape (Horizontal)** jauh lebih estetik dibandingkan Portrait (Vertikal) yang akan memakan terlalu banyak ruang ke bawah saat dibuka di desktop.

### Tips Tambahan untuk Desain GitHub

> 💡 **Tips Kontras (Dark/Light Mode):** Banyak pengguna GitHub menggunakan *Dark Mode*. Pastikan flyer Anda memiliki latar belakang (*background*) yang solid (bukan transparan total jika teksnya berwarna hitam), agar tulisan pada flyer tetap terbaca jelas baik di tema gelap maupun terang.

Jika Anda ingin membuat prompt AI baru dengan aspek rasio yang pas untuk banner GitHub (2:1), Anda bisa menambahkan parameter --ar 2:1 di akhir prompt Anda (jika menggunakan Midjourney).
