# Spesifikasi Kebutuhan Sistem (SRS)
## Aplikasi Pajak Bumi dan Bangunan Perdesaan dan Perkotaan (PBB-P2)
## Kabupaten Mamberamo Raya

---

## Dokumen Revisi

| Versi | Tanggal | Perubahan | Penulis |
|-------|---------|-----------|---------|
| 1.0 | 22 Oktober 2024 | Dokumen SRS Awal - Lengkap | Sistem Pengembang |
| 0.1 | 22 Oktober 2024 | Draft Awal | Sistem Pengembang |

---

## Daftar Isi

1. [Visi Sistem dan Kerangka Konseptual](#1-visi-sistem-dan-kerangka-konseptual)
   1.1 [Pendahuluan dan Latar Belakang Proyek](#11-pendahuluan-dan-latar-belakang-proyek)
   1.2 [Visi dan Sasaran Sistem](#12-visi-dan-sasaran-sistem)
   1.3 [Ekosistem Pengguna (User Roles & Personas)](#13-ekosistem-pengguna-user-roles--personas)
2. [Landasan Regulasi dan Logika Bisnis Inti](#2-landasan-regulasi-dan-logika-bisnis-inti)
   2.1 [Kerangka Hukum yang Diimplementasikan](#21-kerangka-hukum-yang-diimplementasikan)
   2.2 [Mekanisme Perhitungan PBB-P2](#22-mekanisme-perhitungan-pbb-p2)
   2.3 [Proses Bisnis Pelayanan PBB-P2](#23-proses-bisnis-pelayanan-pbb-p2)
3. [Arsitektur Sistem dan Tumpukan Teknologi](#3-arsitektur-sistem-dan-tumpukan-teknologi)
   3.1 [Arsitektur Sistem yang Diusulkan](#31-arsitektur-sistem-yang-diusulkan)
   3.2 [Tumpukan Teknologi JavaScript yang Direkomendasikan](#32-tumpukan-teknologi-javascript-yang-direkomendasikan)
   3.3 [Pertimbangan Keamanan dan Infrastruktur](#33-pertimbangan-keamanan-dan-infrastruktur)
4. [Modul Inti dan Persyaratan Fungsional](#4-modul-inti-dan-persyaratan-fungsional)
   4.1 [Modul Portal Publik Wajib Pajak (WP Portal)](#41-modul-portal-publik-wajib-pajak-wp-portal)
   4.2 [Modul Portal Administratif (Admin Portal)](#42-modul-portal-administratif-admin-portal)
   4.3 [Modul Pelaporan dan Analitik](#43-modul-pelaporan-dan-analitik)
5. [Integrasi Sistem Eksternal](#5-integrasi-sistem-eksternal)
   5.1 [Integrasi Data Kependudukan (Dukcapil Kemendagri)](#51-integrasi-data-kependudukan-dukcapil-kemendagri)
   5.2 [Integrasi Gerbang Pembayaran (Payment Gateway)](#52-integrasi-gerbang-pembayaran-payment-gateway)
   5.3 [Integrasi Sistem Informasi Geografis (SIG)](#53-integrasi-sistem-informasi-geografis-sig)
6. [Persyaratan Non-Fungsional](#6-persyaratan-non-fungsional)
   6.1 [Kinerja (Performance)](#61-kinerja-performance)
   6.2 [Skalabilitas (Scalability)](#62-skalabilitas-scalability)
   6.3 [Ketersediaan (Availability)](#63-ketersediaan-availability)
   6.4 [Usabilitas (Usability) dan Aksesibilitas](#64-usabilitas-usability-dan-aksesibilitas)
   6.5 [Keamanan (Security)](#65-keamanan-security)
   6.6 [Pemeliharaan (Maintainability)](#66-pemeliharaan-maintainability)
7. [Peta Jalan Implementasi](#7-peta-jalan-implementasi)
   7.1 [Fase 0: Persiapan dan Fondasi (Bulan 1-2)](#71-fase-0-persiapan-dan-fondasi-bulan-1-2)
   7.2 [Fase 1: Minimum Viable Product (MVP) (Bulan 3-6)](#72-fase-1-minimum-viable-product-mvp-bulan-3-6)
   7.3 [Fase 2: Peningkatan Layanan Mandiri (Bulan 7-9)](#73-fase-2-peningkatan-layanan-mandiri-bulan-7-9)
   7.4 [Fase 3: Integrasi GIS dan Analitik Lanjutan (Bulan 10-12)](#74-fase-3-integrasi-gis-dan-analitik-lanjutan-bulan-10-12)
   7.5 [Langkah Selanjutnya](#75-langkah-selanjutnya)
8. [Perencanaan Proyek dan Alur Kerja (Workflow) Pengembangan](#8-perencanaan-proyek-dan-alur-kerja-workflow-pengembangan)
   8.1 [Metodologi Pengembangan yang Direkomendasikan: Agile Scrum](#81-metodologi-pengembangan-yang-direkomendasikan-agile-scrum)
   8.2 [Alur Kerja (Workflow) Pengembangan Aplikasi](#82-alur-kerja-workflow-pengembangan-aplikasi)
   8.3 [Diagram Visual Alur Kerja](#83-diagram-visual-alur-kerja)
9. [Kesimpulan dan Rekomendasi](#9-kesimpulan-dan-rekomendasi)

---

## 1. Visi Sistem dan Kerangka Konseptual

### 1.1 Pendahuluan dan Latar Belakang Proyek

Dokumen ini menyajikan Spesifikasi Kebutuhan Sistem (System Requirements Specification - SRS) untuk pengembangan dan implementasi platform digital terpadu bagi pengelolaan Pajak Bumi dan Bangunan Perdesaan dan Perkotaan (PBB-P2) di wilayah administrasi Kabupaten Mamberamo Raya. Tujuan utama dari proyek ini adalah untuk merancang dan membangun sebuah sistem informasi yang modern, efisien, dan komprehensif yang akan mentransformasi seluruh siklus bisnis PBB-P2, mulai dari pendataan objek dan subjek pajak, penilaian, penetapan, penagihan, pembayaran, hingga pelaporan dan analisis.

Inisiatif ini bukanlah sebuah gagasan yang sepenuhnya baru, melainkan merupakan realisasi dari visi strategis yang telah dicanangkan sebelumnya oleh Pemerintah Kabupaten Mamberamo Raya. Dokumen Rencana Strategis (Renstra) Badan Pengelola Pajak dan Retribusi Daerah (BP2RD) Kabupaten Mamberamo Raya untuk periode 2016-2021 secara eksplisit telah mengidentifikasi dan menganggarkan program-program krusial seperti "Pembuatan Sistem Aplikasi Pajak Daerah dan Retribusi Daerah", "Pembuatan Sistem Informasi Geografis Pajak Bumi dan Bangunan", serta "Pemutakhiran data base wajib pajak daerah".

Lebih lanjut, Kerangka Acuan Kerja (KAK) yang disusun pada tahun 2018 untuk kegiatan survei dan pemetaan PBB-P2 di wilayah Kasonaweja dan Burmeso menegaskan adanya alokasi anggaran yang signifikan dari Anggaran Pendapatan dan Belanja Daerah (APBD) untuk tujuan ini.

Fakta-fakta historis ini mengindikasikan adanya kesadaran institusional yang mendalam dan dukungan kebijakan yang kuat terhadap urgensi modernisasi administrasi PBB-P2. Proyek yang diuraikan dalam dokumen ini, oleh karena itu, melanjutkan dan menyempurnakan mandat tersebut dengan memanfaatkan kemajuan teknologi terkini. Pembangunan sistem ini juga sejalan dengan amanat pemerintah pusat untuk digitalisasi layanan publik dan optimalisasi Pendapatan Asli Daerah (PAD), sebagaimana diatur dalam Undang-Undang Nomor 1 Tahun 2022 tentang Hubungan Keuangan antara Pemerintah Pusat dan Pemerintahan Daerah (UU HKPD).

Sistem ini diharapkan dapat mengatasi tantangan-tantangan administratif yang ada, meningkatkan transparansi, serta memberikan kemudahan akses bagi seluruh pemangku kepentingan, terutama Wajib Pajak.

### 1.2 Visi dan Sasaran Sistem

#### Visi Sistem
**"Mewujudkan sistem pengelolaan PBB-P2 yang terintegrasi, transparan, dan akuntabel di Kabupaten Mamberamo Raya, yang memberikan kemudahan bagi Wajib Pajak dan meningkatkan efisiensi aparatur pemerintah dalam rangka optimalisasi Pendapatan Asli Daerah."**

#### Sasaran Sistem

Untuk mencapai visi tersebut, sistem ini dirancang dengan beberapa sasaran strategis yang terukur, baik secara kualitatif maupun kuantitatif:

**Sasaran Kualitatif:**
- **Meningkatkan Kualitas Pelayanan**: Menyediakan platform layanan mandiri (self-service) yang memungkinkan Wajib Pajak mengakses informasi, melakukan pembayaran, dan mengajukan permohonan layanan PBB-P2 kapan saja dan dari mana saja.
- **Meningkatkan Akuntabilitas dan Transparansi**: Menciptakan jejak audit digital untuk setiap transaksi dan proses, mulai dari pendaftaran hingga pembayaran, sehingga mengurangi potensi penyimpangan dan meningkatkan kepercayaan publik.
- **Mendukung Pengambilan Keputusan Berbasis Data**: Menyediakan data PBB-P2 yang akurat, terkini, dan terpusat bagi pimpinan daerah untuk analisis kebijakan, perencanaan pembangunan, dan peramalan pendapatan.
- **Menyederhanakan Proses Bisnis Internal**: Mengotomatisasi tugas-tugas manual dan berulang di lingkungan BP2RD, seperti perhitungan massal, penerbitan SPPT, dan rekonsiliasi pembayaran, sehingga sumber daya manusia dapat difokuskan pada tugas-tugas yang lebih strategis seperti intensifikasi dan ekstensifikasi pajak.

**Sasaran Kuantitatif:**
- Meningkatkan rasio kepatuhan Wajib Pajak (tingkat pembayaran) sebesar **30%** dalam dua tahun pertama setelah implementasi penuh.
- Mempercepat siklus proses dari pendataan objek pajak baru hingga penerbitan Surat Pemberitahuan Pajak Terutang (SPPT) dari hitungan bulan menjadi **maksimal 14 hari kerja**.
- Menyediakan minimal **99%** dari total SPPT yang diterbitkan dalam format digital (e-SPPT) yang dapat diakses dan diunduh oleh Wajib Pajak secara mandiri.
- Mencapai target **50%** dari total transaksi pembayaran PBB-P2 dilakukan melalui kanal-kanal pembayaran digital yang terintegrasi dengan sistem dalam tiga tahun pertama.
- Mengurangi waktu yang dibutuhkan untuk proses rekonsiliasi penerimaan harian dari berbagai kanal pembayaran hingga **80%**.

### 1.3 Ekosistem Pengguna (User Roles & Personas)

Sistem ini akan melayani berbagai kelompok pengguna dengan kebutuhan dan hak akses yang berbeda. Identifikasi peran pengguna ini sangat penting untuk merancang antarmuka dan fungsionalitas yang tepat guna.

#### 1.3.1 Wajib Pajak (WP)
Merupakan pengguna eksternal utama sistem. Mereka adalah orang pribadi atau badan hukum yang menurut peraturan perundang-undangan perpajakan daerah diwajibkan untuk membayar PBB-P2 karena secara nyata mempunyai hak, memperoleh manfaat, memiliki, atau menguasai objek pajak.

**Kebutuhan:** Akses yang mudah dan aman untuk melihat detail objek pajak miliknya, mengecek jumlah tagihan PBB-P2, mengunduh e-SPPT, melakukan pembayaran secara online, melihat riwayat pembayaran, serta mengajukan berbagai layanan administrasi (seperti pendaftaran objek baru atau balik nama) tanpa harus datang ke kantor BP2RD.

#### 1.3.2 Petugas Pemungut Desa/Kelurahan
Merupakan aparatur pemerintah di tingkat desa atau kelurahan yang secara tradisional berperan sebagai perpanjangan tangan BP2RD dalam mendistribusikan SPPT fisik dan mengoordinasikan pemungutan pajak di wilayahnya.

**Kebutuhan:** Dalam sistem digital, perannya akan bertransformasi. Mereka membutuhkan akses ke portal khusus untuk dapat melihat daftar Wajib Pajak di wilayahnya, memantau status pembayaran, dan membantu Wajib Pajak yang mengalami kesulitan dalam menggunakan platform digital. Mereka juga memerlukan alat untuk mencatat dan merekonsiliasi pembayaran yang mungkin masih diterima secara kolektif untuk kemudian disetorkan.

#### 1.3.3 Administrator Pajak (Staf BP2RD)
Merupakan pengguna internal utama yang bertanggung jawab atas operasional harian sistem.

**Kebutuhan:** Antarmuka back-office yang kuat untuk mengelola seluruh data induk Wajib Pajak dan Objek Pajak (WP/OP). Mereka harus dapat melakukan verifikasi atas permohonan layanan yang diajukan oleh WP, memproses penetapan pajak secara massal, menerbitkan SPPT dan surat ketetapan lainnya, melakukan rekonsiliasi penerimaan dari semua kanal pembayaran, dan mengelola tunggakan pajak.

#### 1.3.4 Pejabat Penilai (Fungsional Penilai Pajak)
Merupakan pengguna internal dengan peran spesialis. Sesuai dengan Peraturan Menteri Keuangan (PMK) Nomor 85 Tahun 2024, proses penilaian untuk menentukan Nilai Jual Objek Pajak (NJOP) harus dilaksanakan oleh Pejabat Penilai yang memiliki kualifikasi tertentu.

**Kebutuhan:** Modul khusus dalam sistem yang mendukung metodologi penilaian PBB-P2. Ini mencakup alat untuk mengelola data pembanding, melakukan analisis zona nilai tanah (ZNT), mencatat hasil survei lapangan, dan merekomendasikan nilai NJOP baru berdasarkan proses penilaian yang terstruktur.

#### 1.3.5 Pimpinan Daerah/Kepala BP2RD
Merupakan pengguna level eksekutif yang membutuhkan gambaran umum dan strategis dari kinerja pemungutan PBB-P2.

**Kebutuhan:** Akses ke dasbor eksekutif (executive dashboard) yang menyajikan informasi kunci dalam bentuk visual yang mudah dipahami, seperti grafik realisasi penerimaan terhadap target, peta sebaran kepatuhan dan tunggakan per wilayah, serta analisis tren dari tahun ke tahun. Informasi ini krusial untuk pengambilan keputusan, perumusan kebijakan, dan pelaporan kepada kepala daerah.

## 2. Landasan Regulasi dan Logika Bisnis Inti

### 2.1 Kerangka Hukum yang Diimplementasikan

Aplikasi PBB-P2 ini harus dibangun di atas fondasi kepatuhan yang ketat terhadap peraturan perundang-undangan yang berlaku. Sistem tidak hanya harus mencerminkan regulasi saat ini, tetapi juga harus cukup fleksibel untuk beradaptasi dengan perubahan di masa depan. Kerangka hukum utama yang menjadi acuan adalah sebagai berikut:

#### 2.1.1 Undang-Undang Nomor 1 Tahun 2022 tentang Hubungan Keuangan antara Pemerintah Pusat dan Pemerintahan Daerah (UU HKPD)
Regulasi ini merupakan pilar utama yang mereformasi sistem pajak dan retribusi daerah di Indonesia, sekaligus mencabut UU Nomor 28 Tahun 2009. Sistem harus secara imperatif mengadopsi ketentuan-ketentuan baru yang diatur dalam UU HKPD, terutama:

- **Tarif Maksimal**: Tarif PBB-P2 ditetapkan paling tinggi sebesar **0,5%**. Sistem harus memastikan bahwa konfigurasi tarif tidak dapat melebihi batas ini.
- **Nilai Jual Objek Pajak Tidak Kena Pajak (NJOPTKP)**: Ditetapkan paling rendah sebesar **Rp 10.000.000** untuk setiap Wajib Pajak. UU ini memberikan diskresi kepada Kepala Daerah untuk menetapkan besaran yang lebih tinggi melalui Peraturan Daerah (Perda).

#### 2.1.2 Peraturan Pemerintah Nomor 35 Tahun 2023 tentang Ketentuan Umum Pajak Daerah dan Retribusi Daerah
Peraturan ini merupakan turunan dari UU HKPD yang memberikan panduan lebih teknis mengenai penyelenggaraan pajak daerah. Sistem harus mengacu pada ketentuan-ketentuan dalam PP ini, misalnya terkait saat terutang pajak (keadaan objek pajak pada 1 Januari) dan wilayah pemungutan.

#### 2.1.3 Peraturan Menteri Keuangan Nomor 85 Tahun 2024 tentang Penilaian Pajak Bumi dan Bangunan Perdesaan dan Perkotaan
PMK ini menetapkan standar dan metodologi teknis untuk proses penilaian NJOP. Sistem harus memiliki modul atau fungsionalitas yang mendukung proses ini, mulai dari pengumpulan data, analisis, hingga penetapan NJOP oleh Pejabat Penilai yang berwenang.

#### 2.1.4 Peraturan Daerah (Perda) Kabupaten Mamberamo Raya
Saat ini, acuan yang tersedia adalah Perda No. 8 Tahun 2011 tentang Pajak Daerah. Namun, Perda ini disusun berdasarkan UU No. 28 Tahun 2009 yang sudah tidak berlaku. Oleh karena itu, sistem harus dirancang untuk dapat dengan mudah dikonfigurasi ulang sesuai dengan Perda baru Kabupaten Mamberamo Raya yang akan diterbitkan untuk mengimplementasikan UU HKPD.

**Pentingnya sistem yang adaptif tidak dapat dilebih-lebihkan.** Regulasi nasional menetapkan kerangka kerja, namun memberikan fleksibilitas signifikan kepada pemerintah daerah dalam hal penetapan tarif dan NJOPTKP. Daerah lain seperti DKI Jakarta dan Kota Jayapura telah memanfaatkan fleksibilitas ini untuk menerapkan struktur tarif yang lebih kompleks, seperti tarif berjenjang berdasarkan nilai NJOP atau tarif khusus untuk jenis pemanfaatan tertentu (misalnya, hunian, komersial, atau lahan produksi pangan). Kabupaten Mamberamo Raya, dengan karakteristik otonomi khusus Papua, mungkin di masa depan akan menetapkan struktur tarif yang unik untuk mendukung kebijakan lokal.

Oleh karena itu, melakukan hard-coding (menanamkan nilai tarif atau NJOPTKP secara permanen di dalam kode program) adalah sebuah pendekatan yang keliru dan berisiko tinggi. Sistem harus dirancang dengan sebuah "Mesin Aturan Bisnis" (Business Rule Engine) yang terabstraksi dari logika aplikasi inti. Modul ini harus memungkinkan Administrator Sistem (dengan level otorisasi yang sesuai di BP2RD) untuk mengelola dan memperbarui parameter-parameter krusial ini—seperti persentase tarif, lapisan nilai NJOP, dan besaran NJOPTKP—melalui antarmuka grafis tanpa memerlukan intervensi dari pengembang perangkat lunak.

**Tabel 2.1: Matriks Kepatuhan Regulasi**

| ID Fitur | Nama Fitur | Regulasi Acuan (Pasal/Ayat) | Deskripsi Implementasi dalam Sistem |
|----------|------------|-----------------------------|------------------------------------|
| F-CALC-01 | Kalkulator PBB-P2 | UU HKPD Pasal 41 | Sistem mengimplementasikan formula PBB Terutang = Tarif × (NJOP - NJOPTKP). |
| F-CONF-01 | Konfigurasi Tarif | UU HKPD Pasal 41 (1) | Administrator dapat mengatur tarif PBB-P2 melalui antarmuka admin, dengan validasi sistem untuk tidak melebihi batas maksimal 0,5%. Mendukung tarif berjenjang. |
| F-CONF-02 | Konfigurasi NJOPTKP | UU HKPD Pasal 40 (3) | Administrator dapat menetapkan besaran NJOPTKP sesuai Perda, dengan validasi sistem untuk tidak kurang dari batas minimal Rp 10.000.000. |
| F-LOGIC-01 | Logika Penerapan NJOPTKP | UU HKPD Pasal 40 (4) | Sistem secara otomatis menerapkan NJOPTKP hanya satu kali per Wajib Pajak untuk objek dengan nilai tertinggi di dalam wilayah Kabupaten Mamberamo Raya. |
| F-ADM-06 | Modul Penilaian NJOP | PMK No. 85/2024 | Sistem menyediakan fitur bagi Pejabat Penilai untuk melakukan proses penilaian sesuai pedoman teknis yang diatur dalam PMK tersebut. |
| F-GEN-01 | Penetapan Saat Terutang | PP No. 35/2023 | Perhitungan pajak untuk satu tahun pajak didasarkan pada data dan kondisi objek pajak per tanggal 1 Januari tahun tersebut. |

### 2.2 Mekanisme Perhitungan PBB-P2

Inti dari fungsionalitas sistem adalah kemampuannya untuk menghitung besaran PBB-P2 yang terutang secara akurat dan konsisten. Perhitungan ini harus sepenuhnya otomatis berdasarkan data yang tersimpan dalam sistem.

#### 2.2.1 Formula Inti Perhitungan

Formula dasar yang harus diimplementasikan dalam sistem adalah sebagai berikut:

$$PBB_{Terutang} = Tarif \times (NJOP - NJOPTKP)$$

#### 2.2.2 Definisi dan Pengelolaan Komponen

**NJOP (Nilai Jual Objek Pajak):**
Merupakan dasar pengenaan PBB-P2 dan didefinisikan sebagai harga rata-rata yang diperoleh dari transaksi jual beli yang terjadi secara wajar. NJOP adalah penjumlahan dari NJOP Bumi dan NJOP Bangunan. Sistem harus mampu mengelola data NJOP untuk setiap objek pajak, yang ditetapkan oleh Kepala Daerah dan idealnya ditinjau setiap tahun.

**NJOP Bumi:**
Dihitung dengan mengalikan total luas tanah (dalam $m^2$) dengan nilai pasar tanah per $m^2$ yang berlaku di zona tersebut.

$$NJOP_{Bumi} = Luas\ Tanah\ (m^2) \times Harga\ Tanah\ per\ m^2$$

**NJOP Bangunan:**
Dihitung dengan mengalikan total luas bangunan (dalam $m^2$) dengan nilai pasar bangunan per $m^2$. Perhitungan ini juga harus dapat mengakomodasi komponen lain yang melekat pada objek, seperti taman mewah atau pagar, yang memiliki nilai jual sendiri.

$$NJOP_{Bangunan} = Luas\ Bangunan\ (m^2) \times Harga\ Bangunan\ per\ m^2$$

**NJOPTKP (Nilai Jual Objek Pajak Tidak Kena Pajak):**
Merupakan batas nilai NJOP yang tidak dikenakan pajak. Ini adalah pengurang dari total NJOP sebelum dikalikan dengan tarif.

**Logika Kunci:** NJOPTKP diberikan hanya satu kali kepada setiap Wajib Pajak untuk satu tahun pajak di dalam satu wilayah kabupaten/kota. Jika seorang Wajib Pajak memiliki lebih dari satu objek pajak, maka NJOPTKP hanya akan diterapkan pada objek pajak yang memiliki nilai NJOP terbesar. Sistem harus memiliki logika cerdas untuk mengidentifikasi semua objek milik satu WP dan menerapkan aturan ini secara otomatis. Untuk objek pajak kedua, ketiga, dan seterusnya milik WP yang sama, nilai NJOPTKP yang digunakan dalam perhitungan adalah Rp 0.

**Tarif Pajak:**
Persentase yang digunakan untuk menghitung pajak terutang. Sebagaimana dijelaskan sebelumnya, nilai ini harus dapat dikonfigurasi sepenuhnya oleh administrator sistem sesuai dengan Perda yang berlaku.

### 2.3 Proses Bisnis Pelayanan PBB-P2

Untuk memberikan pelayanan yang modern dan efisien, sistem akan mendigitalisasi seluruh proses bisnis utama PBB-P2. Model pelayanan yang diadopsi akan berfokus pada kemudahan akses dan transparansi bagi Wajib Pajak, meniru praktik terbaik yang telah diimplementasikan di daerah lain seperti Kabupaten Magelang.

#### 2.3.1 Alur Kerja Digital Terintegrasi

**Pendaftaran Objek Pajak Baru:**
1. Wajib Pajak mengisi formulir pendaftaran (Surat Pemberitahuan Objek Pajak - SPOP) secara online melalui portal publik.
2. WP mengunggah dokumen pendukung yang disyaratkan dalam format digital (misalnya, pindaian KTP, sertifikat tanah, IMB).
3. Sistem secara otomatis memberikan nomor registrasi dan status permohonan "Menunggu Verifikasi".
4. Petugas di back-office menerima notifikasi, melakukan verifikasi dokumen. Jika diperlukan, sistem dapat menjadwalkan survei lapangan untuk petugas penilai.
5. Setelah verifikasi dan penilaian, data objek pajak baru disetujui dan masuk ke dalam basis data, siap untuk penetapan pajak pada tahun berikutnya.

**Mutasi (Perubahan Subjek dan/atau Objek Pajak):**
Proses ini mencakup balik nama kepemilikan (mutasi subjek) serta pemecahan atau penggabungan bidang tanah/bangunan (mutasi objek).
1. WP mengajukan permohonan melalui portal dengan mengisi formulir yang sesuai dan mengunggah bukti peralihan hak (misalnya, Akta Jual Beli, hibah, atau waris).
2. Alur verifikasi dan persetujuan di back-office berjalan serupa dengan pendaftaran objek baru.

**Pembetulan SPPT:**
Jika WP menemukan kesalahan pada SPPT (misalnya, salah nama, alamat, luas, atau perhitungan), mereka dapat mengajukan permohonan pembetulan secara online.
Permohonan ini akan masuk ke dalam antrian kerja petugas verifikator untuk ditinjau dan ditindaklanjuti.

**Pengurangan dan Keberatan:**
Sistem menyediakan fasilitas bagi WP untuk mengajukan permohonan pengurangan PBB-P2 (misalnya, karena kondisi ekonomi atau objek terkena bencana) atau keberatan atas nilai NJOP yang ditetapkan.
1. Permohonan diajukan secara online dengan melampirkan dokumen pendukung yang relevan.
2. Sistem harus mendukung alur persetujuan berjenjang (multi-level approval) di internal BP2RD sesuai dengan peraturan yang berlaku.

**Penerbitan dan Distribusi SPPT:**
1. Pada awal tahun pajak, sistem harus memiliki fungsi untuk melakukan perhitungan dan penetapan PBB-P2 secara massal untuk seluruh objek pajak terdaftar.
2. Hasil penetapan ini adalah SPPT. Sistem harus mampu menghasilkan SPPT dalam format elektronik (e-SPPT) berformat PDF.
3. Distribusi e-SPPT dilakukan secara otomatis melalui portal Wajib Pajak dan dikirimkan sebagai notifikasi ke email terdaftar. Ini secara drastis mengurangi biaya dan waktu yang dibutuhkan untuk pencetakan dan distribusi SPPT fisik.

## 3. Arsitektur Sistem dan Tumpukan Teknologi

### 3.1 Arsitektur Sistem yang Diusulkan

Untuk memastikan sistem yang dibangun bersifat tangguh, skalabel, dan mudah dipelihara, diusulkan sebuah arsitektur modern yang berbasis layanan (service-oriented architecture). Arsitektur ini memisahkan secara tegas antara antarmuka pengguna (frontend), logika bisnis (backend), dan penyimpanan data (database), yang memungkinkan pengembangan dan pemeliharaan independen pada setiap komponen.

#### 3.1.1 Komponen Arsitektur

**Frontend:**
Akan ada dua aplikasi antarmuka utama:
- **Portal Publik Wajib Pajak:** Sebuah Aplikasi Web Progresif (PWA) yang dapat diakses melalui peramban web di berbagai perangkat (desktop, tablet, ponsel). PWA dipilih karena memberikan pengalaman pengguna yang mendekati aplikasi native tanpa perlu instalasi dari app store.
- **Portal Administratif:** Aplikasi web internal yang aman untuk digunakan oleh staf BP2RD, Pejabat Penilai, dan Pimpinan Daerah.

**Backend:**
Berfungsi sebagai otak dari sistem. Ini akan diekspos sebagai serangkaian Application Programming Interfaces (API) yang aman. Sebuah API Gateway akan bertindak sebagai pintu masuk tunggal, mengelola semua permintaan dari aplikasi frontend dan meneruskannya ke layanan mikro (microservices) atau modul yang sesuai di belakangnya.

**Database:**
Menggunakan sistem basis data relasional sebagai sumber kebenaran tunggal (single source of truth) untuk semua data PBB-P2. Pilihan spesifik akan dibahas lebih lanjut, namun harus mendukung kebutuhan data transaksional dan spasial.

#### 3.1.2 Diagram Arsitektur Konseptual

```
                    +---------------------+
                    |   Portal Publik WP  |
                    |      (Next.js)      |
                    +----------+----------+
                               |
                               v
                    +---------------------+
                    |   API Gateway       |
                    |   (Authentication)  |
                    +----------+----------+
                               |
           +-------------------+-------------------+
           |                   |                   |
           v                   v                   v
+------------------+  +------------------+  +------------------+
|  WP Portal API   |  | Admin Portal API |  | Payment API      |
| (Tax Calculation)|  | (CRUD, Workflow)|  | (Integration)    |
+--------+---------+  +--------+---------+  +--------+---------+
         |                   |                   |
         +---------+---------+-------------------+
                   |
                   v
+-----------------------------------------------+
|          Database Layer (PostgreSQL)         |
|  +-----------------+     +----------------+ |
|  | Transactional   |     | Spatial (GIS) | |
|  | Data            |     | Data (PostGIS)| |
|  +-----------------+     +----------------+ |
+-----------------------------------------------+
                   ^
                   |
        +----------+-----------+
        |                      |
        v                      v
+----------------+    +---------------------+
| Dukcapil API   |    | Payment Gateway     |
| (NIK Verification) | (Midtrans/Xendit)   |
+----------------+    +---------------------+
```

Diagram ini menunjukkan bahwa semua komunikasi antara frontend dan backend terjadi melalui API yang aman. Backend kemudian berinteraksi dengan basis data lokal serta layanan eksternal seperti Dukcapil dan Payment Gateway untuk menjalankan fungsinya.

### 3.2 Tumpukan Teknologi JavaScript yang Direkomendasikan

Sesuai dengan permintaan, sistem akan dibangun menggunakan tumpukan teknologi berbasis JavaScript modern. Pemilihan teknologi ini didasarkan pada produktivitas pengembang, kinerja aplikasi, dan dukungan ekosistem yang luas.

#### 3.2.1 Frontend Framework: Next.js

**Deskripsi:** Next.js adalah sebuah framework yang dibangun di atas pustaka React.js.

**Justifikasi Pemilihan:** Next.js dipilih sebagai framework frontend utama karena keunggulan-keunggulan yang sangat relevan untuk aplikasi layanan publik:

- **Kinerja dan SEO Unggul:** Fitur Server-Side Rendering (SSR) dan Static Site Generation (SSG) yang tertanam secara bawaan memungkinkan halaman web portal publik dirender di sisi server sebelum dikirim ke pengguna. Hasilnya adalah waktu pemuatan halaman yang jauh lebih cepat dan konten yang dapat diindeks dengan sempurna oleh mesin pencari seperti Google. Hal ini penting agar informasi PBB-P2 Mamberamo Raya mudah ditemukan oleh masyarakat.

- **Pengalaman Pengguna yang Lebih Baik:** Fitur seperti automatic code splitting memastikan bahwa pengguna hanya mengunduh kode JavaScript yang diperlukan untuk halaman yang sedang mereka lihat, yang secara signifikan meningkatkan kinerja aplikasi.

- **Struktur Proyek yang Jelas:** Sistem perutean berbasis berkas (file-based routing) menyederhanakan pengembangan dan pengelolaan navigasi aplikasi, terutama untuk portal dengan banyak halaman informasi dan layanan.

#### 3.2.2 Backend Framework: NestJS

**Deskripsi:** NestJS adalah framework Node.js yang progresif untuk membangun aplikasi sisi server yang efisien, andal, dan skalabel. Meskipun di bawahnya dapat menggunakan Express.js, NestJS menyediakan lapisan abstraksi yang sangat terstruktur.

**Justifikasi Pemilihan:** Untuk aplikasi skala enterprise seperti sistem pajak pemerintah, struktur dan keteraturan adalah kunci untuk keberlanjutan jangka panjang. NestJS sangat cocok untuk kebutuhan ini karena:

- **Arsitektur Modular:** NestJS menerapkan arsitektur modular yang terinspirasi dari Angular, yang mendorong pengorganisasian kode ke dalam modul-modul yang kohesif dan dapat digunakan kembali. Ini membuat basis kode lebih mudah dipahami, dipelihara, dan dikembangkan oleh tim.

- **Dukungan Penuh untuk TypeScript:** Dibangun dengan TypeScript sebagai bahasa utama, NestJS memungkinkan pengembangan dengan sistem tipe yang kuat. Ini secara drastis mengurangi potensi bug saat runtime, meningkatkan kualitas kode, dan mempermudah kolaborasi dalam tim pengembang yang besar.

- **Fitur Enterprise-Ready:** NestJS hadir dengan fitur-fitur bawaan yang sangat dibutuhkan untuk aplikasi kompleks, seperti Dependency Injection (DI), dukungan untuk microservices, WebSockets, dan integrasi GraphQL, yang menyederhanakan pengujian dan pengelolaan komponen sistem.

#### 3.2.3 Database: PostgreSQL dengan Ekstensi PostGIS

**Deskripsi:** PostgreSQL adalah sistem manajemen basis data relasional (Relational Database Management System - RDBMS) open-source yang terkenal dengan keandalan, kekayaan fitur, dan kinerjanya. PostGIS adalah ekstensi untuk PostgreSQL yang menambahkan dukungan untuk objek geografis dan memungkinkan kueri lokasi.

**Justifikasi Pemilihan:** Pilihan ini secara langsung menjawab kebutuhan strategis Pemerintah Kabupaten Mamberamo Raya yang telah tercantum dalam Renstra dan KAK, yaitu "Pembuatan Sistem Informasi Geografis Pajak Bumi dan Bangunan". Dengan menggunakan PostgreSQL dan PostGIS, sistem ini tidak hanya mampu menyimpan data tekstual dan transaksional PBB-P2 (seperti data WP, OP, dan pembayaran), tetapi juga data spasial (bentuk poligon setiap bidang tanah dan bangunan). Ini membuka jalan untuk integrasi penuh antara data pajak dan peta digital, sebuah fondasi penting untuk analisis spasial dan visualisasi data yang canggih.

**Tabel 3.1: Justifikasi Pemilihan Tumpukan Teknologi**

| Kriteria Evaluasi | Next.js (Frontend) | NestJS (Backend) | Justifikasi untuk Mamberamo Raya |
|-------------------|-------------------|------------------|----------------------------------|
| Kinerja & SEO | Unggul. SSR/SSG bawaan memastikan pemuatan cepat dan keterbacaan oleh mesin pencari. | Performa tinggi, sebanding dengan Express, dengan opsi menggunakan Fastify untuk kecepatan lebih. | Portal publik yang cepat dan mudah ditemukan akan meningkatkan adopsi dan kepuasan Wajib Pajak. |
| Skalabilitas & Pemeliharaan | Komponen React yang dapat digunakan kembali memudahkan pengembangan. | Arsitektur modular dan opinionated sangat ideal untuk aplikasi enterprise yang kompleks dan berkelanjutan. | Sistem pajak adalah sistem jangka panjang. Struktur yang rapi dari NestJS akan mengurangi biaya pemeliharaan di masa depan. |
| Ekosistem & Komunitas | Dibangun di atas React, ekosistem terbesar di JavaScript. Dukungan komunitas yang kuat. | Komunitas yang berkembang pesat dan dokumentasi yang sangat baik. Terintegrasi dengan baik dengan ekosistem Node.js. | Ketersediaan sumber daya, pustaka, dan talenta pengembang yang melimpah, mengurangi risiko proyek. |
| Keamanan & Tipe Data | Menggunakan React yang memiliki praktik keamanan yang matang. | Dukungan TypeScript first-class secara signifikan mengurangi bug dan meningkatkan keamanan tipe data. | Keamanan data Wajib Pajak dan integritas data keuangan adalah prioritas utama. TypeScript pada backend sangat krusial. |

### 3.3 Pertimbangan Keamanan dan Infrastruktur

#### 3.3.1 Keamanan Aplikasi

Keamanan adalah aspek non-negosiabel untuk sistem yang mengelola data sensitif Wajib Pajak dan transaksi keuangan. Lapisan keamanan berikut harus diimplementasikan:

- **Komunikasi Terenkripsi:** Semua lalu lintas data antara peramban pengguna, server frontend, dan server backend harus dienkripsi menggunakan protokol HTTPS dengan sertifikat SSL/TLS yang valid.

- **Otentikasi dan Otorisasi:** Sistem otentikasi pengguna harus menggunakan mekanisme modern seperti JSON Web Tokens (JWT). Setelah otentikasi, sistem harus menerapkan kontrol akses berbasis peran (Role-Based Access Control - RBAC) untuk memastikan pengguna hanya dapat mengakses data dan fitur yang sesuai dengan perannya.

- **Perlindungan Terhadap Ancaman Umum:** Aplikasi harus dilindungi dari kerentanan web umum seperti yang tercantum dalam OWASP Top 10, termasuk SQL Injection, Cross-Site Scripting (XSS), dan Cross-Site Request Forgery (CSRF).

- **Keamanan Data:** Data sensitif seperti kata sandi pengguna harus di-hash dan di-salt sebelum disimpan di database. Data pribadi lainnya harus dienkripsi saat disimpan (at-rest).

#### 3.3.2 Infrastruktur Deployment

Untuk memastikan ketersediaan, skalabilitas, dan kemudahan pengelolaan, infrastruktur berikut direkomendasikan:

- **Penyedia Layanan Cloud:** Sangat disarankan untuk men-deploy aplikasi ini di lingkungan cloud computing. Ini bisa berupa cloud nasional yang dikelola oleh Kominfo (Pusat Data Nasional) atau penyedia layanan cloud komersial (seperti TelkomCloud, AWS, Google Cloud) yang memiliki pusat data di Indonesia. Penggunaan cloud memberikan fleksibilitas untuk menyesuaikan kapasitas server sesuai kebutuhan (elasticity) dan menyediakan ketersediaan tinggi (high availability).

- **Containerization dan Orkestrasi:** Aplikasi frontend dan backend harus dikemas dalam container (menggunakan Docker) dan di-deploy menggunakan platform orkestrasi container (seperti Kubernetes). Pendekatan ini memastikan lingkungan deployment yang konsisten dari pengembangan hingga produksi, menyederhanakan proses pembaruan, dan memungkinkan penskalaan otomatis.

## 4. Modul Inti dan Persyaratan Fungsional

Bagian ini merinci fungsionalitas yang harus dimiliki oleh sistem, dibagi menjadi tiga modul utama: Portal Publik Wajib Pajak, Portal Administratif, dan Modul Pelaporan.

### 4.1 Modul Portal Publik Wajib Pajak (WP Portal)

Portal ini adalah wajah sistem bagi masyarakat. Desainnya harus berpusat pada pengguna, intuitif, dan mudah diakses.

#### F-WP-01: Registrasi dan Manajemen Akun
- Pengguna baru dapat mendaftar untuk membuat akun Wajib Pajak.
- Proses registrasi wajib menggunakan Nomor Induk Kependudukan (NIK) untuk Wajib Pajak orang pribadi, yang akan diverifikasi secara real-time ke sistem Dukcapil.
- Pengguna juga harus menyediakan alamat email dan nomor ponsel yang valid untuk verifikasi dan notifikasi.
- Tersedia fitur "Lupa Kata Sandi" yang aman melalui email atau SMS OTP.
- Setelah login, pengguna dapat mengelola profil mereka, termasuk mengubah kata sandi dan informasi kontak.

#### F-WP-02: Dasbor Wajib Pajak
- Setelah login, pengguna akan disambut dengan halaman dasbor personal.
- Dasbor ini menampilkan ringkasan dari semua objek pajak (tanah dan bangunan) yang terdaftar atas nama WP tersebut.
- Menampilkan informasi kunci secara ringkas: total tagihan PBB-P2 yang belum dibayar untuk tahun berjalan, status permohonan layanan yang sedang berjalan, dan notifikasi atau pengumuman penting dari BP2RD.

#### F-WP-03: Pengecekan Tagihan dan Unduh e-SPPT
- Pengguna dapat dengan mudah melihat detail tagihan PBB-P2 untuk setiap objek pajaknya.
- Tersedia fungsi pencarian tagihan berdasarkan Nomor Objek Pajak (NOP), yang berguna bagi pengguna yang belum mendaftarkan akun.
- Sistem harus menyediakan kemampuan untuk mengunduh Surat Pemberitahuan Pajak Terutang (SPPT) dalam format elektronik (e-SPPT) berformat PDF.
- Fitur ini harus mencakup SPPT untuk tahun pajak berjalan serta akses ke arsip SPPT dari tahun-tahun sebelumnya.

#### F-WP-04: Pembayaran Online
Ini adalah fitur inti yang memberikan kemudahan bagi WP.
- Sistem harus terintegrasi dengan payment gateway untuk menyediakan berbagai kanal pembayaran, termasuk:
  - Virtual Account (VA) dari berbagai bank.
  - QRIS (dapat dipindai oleh semua aplikasi e-wallet dan mobile banking).
  - Gerai ritel (misalnya, Alfamart, Indomaret).
  - Dompet digital (e-wallet) populer seperti GoPay, OVO, DANA, dan LinkAja.
- Proses pembayaran harus lancar dan aman, dengan konfirmasi instan setelah transaksi berhasil.

#### F-WP-05: Riwayat Pembayaran
- Setiap WP dapat mengakses riwayat lengkap dari semua pembayaran PBB-P2 yang pernah dilakukannya melalui sistem.
- Riwayat ini harus mencakup detail seperti tanggal pembayaran, NOP, tahun pajak, jumlah yang dibayar, dan kanal pembayaran yang digunakan.
- Sistem harus dapat menghasilkan bukti pembayaran digital yang sah untuk setiap transaksi yang berhasil.

#### F-WP-06: Pelayanan Mandiri (Self-Service)
Modul ini adalah jantung dari transformasi layanan, memungkinkan WP untuk mengurus administrasi PBB-P2 secara online.
- Harus tersedia formulir-formulir online yang terstruktur untuk berbagai jenis permohonan, antara lain:
  - Pendaftaran Objek Pajak Baru.
  - Mutasi/Balik Nama Subjek Pajak.
  - Pemecahan atau Penggabungan Objek Pajak.
  - Pembetulan Data SPPT.
  - Permohonan Pengurangan atau Penghapusan PBB-P2.
  - Permohonan Keberatan atas Ketetapan.
- Setiap formulir harus dilengkapi dengan fitur untuk mengunggah dokumen pendukung yang diperlukan dalam format digital (PDF, JPG, PNG).

#### F-WP-07: Pelacakan Status Permohonan
- Setelah mengajukan permohonan layanan, WP harus dapat melacak status progresnya secara real-time di dalam portal.
- Status yang jelas harus ditampilkan, misalnya: "Permohonan Diterima", "Menunggu Verifikasi Berkas", "Verifikasi Lapangan", "Disetujui", atau "Ditolak" (dengan alasan penolakan).

#### F-WP-08: Pusat Bantuan dan FAQ
- Sebuah halaman statis yang berisi daftar pertanyaan yang sering diajukan (Frequently Asked Questions) mengenai PBB-P2 dan penggunaan aplikasi.
- Menampilkan informasi kontak yang jelas untuk layanan pelanggan BP2RD (nomor telepon, email, alamat kantor).

### 4.2 Modul Portal Administratif (Admin Portal)

Portal ini adalah ruang kerja digital bagi staf BP2RD. Fungsionalitasnya harus kuat, aman, dan dirancang untuk mengoptimalkan alur kerja internal.

#### F-ADM-01: Manajemen Data Induk (Master Data)
- **Manajemen Wajib Pajak (WP):** Fungsionalitas penuh CRUD (Create, Read, Update, Delete) untuk data WP. Termasuk kemampuan untuk menggabungkan data WP ganda.
- **Manajemen Objek Pajak (OP):** Fungsionalitas CRUD untuk data OP, mencakup data detail tanah (luas, lokasi, kelas tanah), data bangunan (luas, jumlah lantai, jenis penggunaan), dan komponen lainnya.
- **Manajemen Data Referensi:** Antarmuka untuk mengelola tabel-tabel referensi yang menjadi dasar perhitungan dan klasifikasi, seperti tabel Zona Nilai Tanah (ZNT), tarif pajak, besaran NJOPTKP, dan kode wilayah administrasi.

#### F-ADM-02: Manajemen SPPT dan Ketetapan
- Fitur untuk menjalankan proses penetapan PBB-P2 secara massal untuk seluruh OP terdaftar pada awal tahun pajak.
- Kemampuan untuk menerbitkan SPPT secara individual atau menerbitkan Surat Ketetapan Pajak Daerah (SKPD) jika ditemukan data baru atau ketidaksesuaian.
- Fungsi untuk mencetak SPPT (jika masih diperlukan) dan melakukan pembatalan SPPT jika terjadi kesalahan fatal.

#### F-ADM-03: Manajemen Pelayanan
- Sebuah dasbor terpusat yang menampilkan semua permohonan layanan yang masuk dari Portal WP.
- Fitur untuk menugaskan permohonan kepada petugas verifikator yang berwenang.
- Alur kerja (workflow) yang jelas untuk setiap jenis layanan, mulai dari verifikasi berkas, validasi, hingga persetujuan atau penolakan. Setiap langkah harus tercatat dalam log sistem.

#### F-ADM-04: Manajemen Pembayaran dan Rekonsiliasi
- Antarmuka untuk memantau semua transaksi pembayaran yang masuk dari payment gateway secara real-time.
- Fitur rekonsiliasi otomatis harian yang membandingkan data transaksi dari payment gateway dengan data tagihan di sistem PBB-P2.
- Modul manajemen piutang/tunggakan, termasuk kemampuan untuk menerbitkan Surat Tagihan Pajak (STP) dan surat peringatan lainnya secara otomatis.

#### F-ADM-05: Manajemen Pengguna Internal
- Fitur untuk administrator sistem membuat, mengubah, dan menonaktifkan akun pengguna internal (staf BP2RD).
- Pengelolaan peran dan hak akses (permissions) yang granular, memastikan setiap pengguna hanya dapat mengakses fitur yang relevan dengan tugas dan jabatannya.

#### F-ADM-06: Modul Penilaian
Area khusus dalam sistem yang didedikasikan untuk Pejabat Penilai.
- Fitur ini harus mendukung metodologi penilaian yang diatur dalam PMK 85/2024, termasuk:
  - Manajemen data pasar (data transaksi properti pembanding).
  - Analisis dan pemetaan Zona Nilai Tanah (ZNT).
  - Pencatatan data hasil survei dan inspeksi lapangan.
  - Alat bantu kalkulasi untuk menentukan NJOP Bumi dan Bangunan.

### 4.3 Modul Pelaporan dan Analitik

Modul ini mengubah data transaksional menjadi informasi strategis untuk pengambilan keputusan.

#### F-REP-01: Dasbor Eksekutif
Sebuah halaman tunggal yang menampilkan visualisasi data kinerja utama (Key Performance Indicators - KPIs) untuk pimpinan.
- Komponen visual dapat mencakup:
  - Grafik batang/garis yang menunjukkan realisasi penerimaan PBB-P2 (harian, bulanan, tahunan) dibandingkan dengan target yang ditetapkan.
  - Diagram lingkaran (pie chart) yang menunjukkan komposisi pembayaran berdasarkan kanal (VA, QRIS, ritel, dll.).
  - Peta geografis yang menampilkan tingkat kepatuhan atau tunggakan per kecamatan/desa dengan gradasi warna.

#### F-REP-02: Laporan Standar
Sistem harus mampu menghasilkan laporan-laporan operasional standar yang dapat diekspor ke format Excel atau PDF.
- Contoh laporan wajib:
  - Laporan Penerimaan PBB-P2 (dapat difilter per periode, per wilayah, per kanal bayar).
  - Laporan Tunggakan PBB-P2 (sering disebut Daftar Himpunan Ketetapan Pajak dan Realisasi - DHKP).
  - Laporan Kinerja Pelayanan (jumlah permohonan masuk, diproses, selesai, dan waktu rata-rata penyelesaian per jenis layanan).

#### F-REP-03: Analitik Spasial (Integrasi GIS)
Memanfaatkan data geospasial yang tersimpan di database PostGIS, modul ini menyediakan analisis berbasis lokasi.
- Fungsionalitas yang diharapkan:
  - Pembuatan peta tematik yang memvisualisasikan potensi PBB-P2 versus realisasi penerimaan per wilayah.
  - Analisis untuk mengidentifikasi area-area yang memiliki banyak bangunan namun sedikit objek pajak terdaftar (indikasi potensi ekstensifikasi).
  - Visualisasi tren kenaikan atau penurunan NJOP di berbagai zona dari waktu ke waktu.

## 5. Integrasi Sistem Eksternal

Untuk berfungsi secara optimal, sistem PBB-P2 harus terhubung dengan beberapa sistem eksternal kunci. Integrasi ini harus dirancang dengan cermat untuk memastikan keamanan, keandalan, dan efisiensi.

### 5.1 Integrasi Data Kependudukan (Dukcapil Kemendagri)

#### Tujuan
Tujuan utama integrasi ini adalah untuk melakukan verifikasi dan validasi data identitas Wajib Pajak orang pribadi. Dengan menggunakan Nomor Induk Kependudukan (NIK) sebagai kunci tunggal, sistem dapat memastikan bahwa data nama, alamat, dan tanggal lahir yang dimasukkan oleh WP adalah valid dan sesuai dengan data kependudukan nasional. Ini sangat penting untuk menjaga integritas basis data pajak dan mencegah pendaftaran data palsu.

#### Mekanisme dan Proses

**Perjanjian Kerja Sama (PKS):**
Langkah pertama dan paling fundamental adalah proses birokrasi. BP2RD Kabupaten Mamberamo Raya, sebagai lembaga pengguna data, harus menjalin PKS resmi dengan Direktorat Jenderal Kependudukan dan Pencatatan Sipil (Ditjen Dukcapil) Kementerian Dalam Negeri. Proses ini diatur oleh Permendagri No. 61 Tahun 2015 dan mungkin melibatkan koordinasi dengan Disdukcapil tingkat provinsi atau kabupaten.

**Metode Akses Teknis:**
Metode akses yang paling sesuai untuk aplikasi real-time seperti ini adalah melalui Web Service (API). Akses ini biasanya disediakan melalui Jaringan Komunikasi Data (Jarkomdat) tertutup (seperti VPN) untuk menjamin keamanan data yang sangat sensitif ini.

**Spesifikasi Teknis API:**
- Sistem PBB-P2 akan bertindak sebagai client yang memanggil endpoint API verifikasi NIK yang disediakan oleh Dukcapil.
- **Input:** NIK (Nomor Induk Kependudukan).
- **Output yang Diharapkan:** Sesuai dengan ruang lingkup data yang disetujui dalam PKS, respons API biasanya berisi elemen data seperti: Nama Lengkap, Tempat Lahir, Tanggal Lahir, Jenis Kelamin, dan Alamat.
- **Implementasi:** Panggilan API ini akan dieksekusi pada momen-momen krusial, seperti saat Wajib Pajak baru mendaftarkan akun di portal publik dan saat petugas melakukan validasi data WP di portal administratif.

**Antisipasi Kendala:**
- Proses pengajuan PKS dengan Dukcapil seringkali memakan waktu dan melibatkan banyak pemangku kepentingan, yang berpotensi menjadi penghambat jadwal proyek.
- Ketergantungan pada layanan eksternal menciptakan potensi titik kegagalan.
- **Mitigasi:** Proses PKS harus dimulai secara paralel sejak awal proyek, tidak menunggu tahap pengembangan selesai. Dari sisi teknis, arsitektur sistem harus dirancang untuk "gagal dengan anggun" (fail gracefully). Jika API Dukcapil tidak dapat diakses, sistem harus tetap dapat melanjutkan proses pendaftaran dengan memberikan status "Belum Terverifikasi" pada akun WP, yang kemudian dapat diverifikasi secara manual atau otomatis ketika layanan pulih.

### 5.2 Integrasi Gerbang Pembayaran (Payment Gateway)

#### Tujuan
Memfasilitasi proses pembayaran PBB-P2 yang mudah, aman, dan beragam bagi Wajib Pajak, serta mengotomatiskan proses rekonsiliasi bagi BP2RD.

#### Rekomendasi Penyedia Layanan
Terdapat beberapa penyedia payment gateway terkemuka di Indonesia yang cocok untuk layanan pemerintah. Pilihan utama antara lain:

- **Midtrans:** Dimiliki oleh GoTo, memiliki ekosistem yang sangat luas, dokumentasi API yang baik, dan reputasi yang kuat.
- **Xendit:** Dikenal dengan teknologi yang modern, kemudahan integrasi, dan dukungan pelanggan yang responsif.
- **DOKU:** Salah satu pemain paling berpengalaman di Indonesia dan secara khusus telah memiliki lisensi dari Kementerian Keuangan sebagai collecting agent untuk Penerimaan Negara Bukan Pajak (PNBP), yang menunjukkan pemahamannya terhadap sektor publik.

BP2RD Mamberamo Raya harus melakukan seleksi berdasarkan struktur biaya, kelengkapan kanal pembayaran, dan kualitas dukungan teknis.

#### Kanal Pembayaran Wajib
Integrasi harus mendukung kanal pembayaran yang paling umum digunakan oleh masyarakat untuk memastikan inklusivitas:

- **Virtual Account (VA):** Mendukung transfer dari semua bank besar di Indonesia.
- **QRIS:** Standar pembayaran QR nasional yang memungkinkan pembayaran dari hampir semua aplikasi perbankan digital dan dompet elektronik.
- **Gerai Ritel:** Pembayaran tunai melalui jaringan minimarket seperti Alfamart dan Indomaret, sangat penting untuk menjangkau Wajib Pajak yang tidak memiliki rekening bank (unbanked).
- **Dompet Elektronik (E-Wallet):** Pembayaran langsung dari saldo OVO, GoPay, DANA, ShopeePay, dll.

#### Spesifikasi Teknis API
Alur integrasi teknis umumnya melibatkan dua proses utama:

- **Pembuatan Transaksi:** Ketika WP memilih untuk membayar, sistem PBB-P2 akan mengirim permintaan ke API payment gateway berisi detail tagihan (NOP, nama WP, jumlah). Gateway akan merespons dengan detail pembayaran (misalnya, nomor VA atau kode QRIS).
- **Notifikasi Pembayaran (Callback/Webhook):** Setelah WP berhasil melakukan pembayaran, payment gateway akan secara otomatis mengirimkan notifikasi ke sebuah endpoint API di server PBB-P2. Notifikasi ini berisi konfirmasi bahwa pembayaran telah berhasil, yang kemudian memicu sistem PBB-P2 untuk secara otomatis memperbarui status tagihan menjadi "Lunas".

### 5.3 Integrasi Sistem Informasi Geografis (SIG)

#### Tujuan
Mengintegrasikan data tabular PBB-P2 dengan data spasial (peta digital) untuk menciptakan sistem yang benar-benar komprehensif, sesuai dengan visi strategis BP2RD Mamberamo Raya.

#### Mekanisme

**Penyimpanan Data:**
Basis data PostgreSQL dengan ekstensi PostGIS akan menjadi fondasi. Setiap record objek pajak (bidang tanah) akan memiliki atribut geometris yang menyimpan koordinat poligon batas-batasnya.

**Antarmuka Peta:**
Di dalam Portal Administratif, akan dikembangkan sebuah antarmuka peta interaktif. Antarmuka ini akan menggunakan pustaka pemetaan web open-source seperti Leaflet.js atau OpenLayers untuk menampilkan lapisan-lapisan peta (misalnya, citra satelit, peta jalan, dan batas administrasi) serta data poligon objek pajak.

**Fungsionalitas Terintegrasi:**
Integrasi ini memungkinkan fungsionalitas dua arah:
- **Dari Peta ke Data:** Petugas dapat mengklik sebuah poligon bidang tanah di peta untuk langsung melihat detail data PBB-P2 yang terkait (NOP, nama WP, luas, NJOP, status pembayaran).
- **Dari Data ke Peta:** Petugas dapat mencari data berdasarkan NOP atau nama WP, dan sistem akan secara otomatis menyaring dan memusatkan tampilan peta pada lokasi objek pajak tersebut.

## 6. Persyaratan Non-Fungsional

Persyaratan non-fungsional mendefinisikan atribut kualitas dan batasan operasional sistem. Ini sama pentingnya dengan fitur fungsional dalam menentukan keberhasilan proyek.

### 6.1 Kinerja (Performance)
- Waktu muat halaman untuk Portal Publik Wajib Pajak tidak boleh melebihi **3 detik** pada koneksi internet rata-rata.
- Waktu respons API untuk operasi umum (seperti mengambil data tagihan) harus di bawah **500 milidetik** dalam kondisi beban normal.
- Sistem harus mampu menangani setidaknya **100 permintaan konkuren per detik** tanpa degradasi kinerja yang signifikan.

### 6.2 Skalabilitas (Scalability)
- Arsitektur sistem harus dirancang untuk dapat diskalakan secara horizontal. Artinya, jika beban meningkat, kapasitas sistem dapat ditambah dengan menambahkan lebih banyak server atau container, bukan dengan meningkatkan spesifikasi satu server tunggal.
- Sistem harus mampu menangani pertumbuhan data dan jumlah pengguna sebesar **100%** dalam periode 5 tahun ke depan tanpa memerlukan perancangan ulang arsitektur inti.

### 6.3 Ketersediaan (Availability)
- Sistem harus memiliki target ketersediaan (uptime) sebesar **99.5%** per tahun. Ini setara dengan total waktu henti (downtime) tidak lebih dari 44 jam dalam setahun.
- Semua jadwal pemeliharaan yang berpotensi menyebabkan downtime harus direncanakan, diumumkan kepada pengguna setidaknya 24 jam sebelumnya, dan dilaksanakan di luar jam kerja (misalnya, tengah malam atau akhir pekan).

### 6.4 Usabilitas (Usability) dan Aksesibilitas
- Antarmuka pengguna, terutama pada Portal Publik, harus dirancang agar intuitif dan mudah digunakan bahkan oleh pengguna dengan tingkat literasi digital yang beragam.
- Desain antarmuka harus responsif, artinya tampilan harus beradaptasi dengan baik di berbagai ukuran layar, mulai dari monitor desktop besar hingga layar ponsel kecil.
- Sistem harus mematuhi standar aksesibilitas web dasar, seperti Web Content Accessibility Guidelines (WCAG) 2.1 Level AA, untuk memastikan dapat digunakan oleh penyandang disabilitas (misalnya, kompatibel dengan screen reader dan memiliki kontras warna yang cukup).

### 6.5 Keamanan (Security)
- Sebelum diluncurkan ke publik, sistem wajib melalui pengujian keamanan komprehensif, termasuk uji penetrasi (penetration testing) oleh pihak ketiga yang independen untuk mengidentifikasi dan memperbaiki kerentanan.
- Semua data, baik saat transit melalui jaringan (SSL/TLS) maupun saat disimpan di database (at-rest encryption), harus dienkripsi.
- Sistem harus memiliki mekanisme pencatatan log (logging) yang detail untuk semua aktivitas penting, terutama pada Portal Administratif, untuk keperluan audit dan investigasi keamanan.

### 6.6 Pemeliharaan (Maintainability)
- Kode program harus ditulis dengan bersih, terstruktur, dan mengikuti standar pengkodean yang konsisten untuk tumpukan teknologi yang dipilih.
- Setiap fungsi dan modul penting dalam kode harus didokumentasikan dengan baik untuk memudahkan pengembang di masa depan dalam memahami dan memodifikasi sistem.
- Harus ada cakupan pengujian otomatis (automated testing), dengan target cakupan tes unit (unit test coverage) minimal **80%** untuk semua logika bisnis yang kritis di sisi backend.

## 7. Peta Jalan Implementasi

Implementasi proyek sebesar ini harus dilakukan secara bertahap (fase) untuk mengelola risiko, mendapatkan umpan balik lebih awal, dan memberikan nilai secara inkremental.

### 7.1 Fase 0: Persiapan dan Fondasi (Bulan 1-2)

Fase ini berfokus pada kegiatan non-pengembangan yang krusial untuk keberhasilan proyek.

**Finalisasi Kerangka Regulasi:**
- Pemerintah Kabupaten Mamberamo Raya harus memprioritaskan penyusunan dan pengesahan Perda PBB-P2 yang baru, yang selaras dengan UU HKPD. Perda ini akan menjadi dasar hukum untuk konfigurasi aturan bisnis dalam sistem.

**Inisiasi Proses Birokrasi Eksternal:**
- Membentuk tim khusus untuk memulai dan mengawal proses pengajuan Perjanjian Kerja Sama (PKS) dengan Ditjen Dukcapil Kemendagri.
- Melakukan proses seleksi vendor payment gateway, negosiasi kontrak, dan finalisasi perjanjian.

**Penyiapan Infrastruktur:**
- Bekerja sama dengan tim IT atau vendor infrastruktur untuk menyiapkan lingkungan cloud dasar, termasuk jaringan, keamanan, dan akun akses.

### 7.2 Fase 1: Minimum Viable Product (MVP) (Bulan 3-6)

Fase ini bertujuan untuk meluncurkan fungsionalitas inti yang paling vital secepat mungkin.

**Pengembangan Inti Admin Portal:**
- Fokus pada fitur-fitur dasar yang dibutuhkan BP2RD untuk beroperasi: Manajemen data WP/OP, modul perhitungan PBB-P2 dasar, dan fungsi untuk menerbitkan SPPT.

**Pengembangan Inti WP Portal:**
- Membangun fitur-fitur yang paling dibutuhkan oleh Wajib Pajak: Registrasi dan login akun, pengecekan tagihan, pengunduhan e-SPPT, dan fungsi pembayaran online melalui kanal prioritas (Virtual Account dan QRIS).

**Implementasi Integrasi Kunci:**
- Melakukan pengembangan teknis untuk integrasi dengan API Dukcapil dan API payment gateway.

**Migrasi Data Awal:**
- Merencanakan dan mengeksekusi migrasi data Wajib Pajak dan Objek Pajak yang ada dari sistem lama (jika ada) atau dari format spreadsheet ke dalam database baru.

### 7.3 Fase 2: Peningkatan Layanan Mandiri (Bulan 7-9)

Setelah MVP diluncurkan dan stabil, fase ini menambahkan fitur-fitur layanan mandiri.

**Pengembangan Modul Pelayanan:**
- Membangun semua formulir dan alur kerja untuk layanan mandiri di WP Portal (pendaftaran objek baru, mutasi, pembetulan, dll.).

**Pengembangan Alur Kerja Admin:**
- Mengimplementasikan modul manajemen pelayanan di Admin Portal untuk memproses permohonan yang masuk dari WP.

**Perluasan Kanal Pembayaran:**
- Mengintegrasikan kanal pembayaran tambahan seperti gerai ritel dan berbagai jenis e-wallet.

### 7.4 Fase 3: Integrasi GIS dan Analitik Lanjutan (Bulan 10-12)

Fase ini melengkapi sistem dengan kemampuan analitik dan spasial yang canggih.

**Implementasi Antarmuka Peta (GIS):**
- Mengembangkan dan mengintegrasikan antarmuka peta interaktif di dalam Admin Portal. Ini mungkin memerlukan kegiatan pendataan spasial (pemetaan) jika data tersebut belum tersedia.

**Pengembangan Pelaporan:**
- Membangun modul pelaporan lengkap, termasuk dasbor eksekutif dan laporan-laporan standar.

**Pelatihan dan Sosialisasi:**
- Melakukan pelatihan intensif bagi seluruh pengguna internal (staf BP2RD, petugas desa) dan meluncurkan kampanye sosialisasi yang luas kepada masyarakat untuk mendorong adopsi portal publik.

**Peluncuran Penuh:**
- Sistem diluncurkan secara resmi dengan semua fitur yang telah dikembangkan.

### 7.5 Langkah Selanjutnya

**Pembentukan Tim Proyek:**
Segera membentuk tim proyek gabungan yang terdiri dari perwakilan BP2RD (sebagai pemilik produk), perwakilan teknis dari Diskominfo atau unit terkait, dan perwakilan dari bagian hukum/organisasi.

**Proses Pengadaan:**
Menggunakan dokumen SRS ini sebagai lampiran teknis utama dalam penyusunan Dokumen Pengadaan Barang/Jasa atau Request for Proposal (RFP) untuk mencari dan menyeleksi vendor pengembang perangkat lunak yang kompeten.

**Perencanaan Anggaran Berkelanjutan:**
Memastikan alokasi anggaran dalam APBD tidak hanya mencakup biaya pengembangan awal (capital expenditure), tetapi juga biaya operasional dan pemeliharaan (operational expenditure) untuk beberapa tahun ke depan, termasuk biaya langganan infrastruktur cloud, lisensi (jika ada), dukungan teknis, dan pelatihan berkelanjutan.

## 8. Perencanaan Proyek dan Alur Kerja (Workflow) Pengembangan

### 8.1 Metodologi Pengembangan yang Direkomendasikan: Agile Scrum

Untuk memastikan fleksibilitas, adaptabilitas terhadap perubahan, dan pengiriman nilai secara bertahap, proyek ini sangat direkomendasikan untuk mengadopsi metodologi pengembangan Agile, khususnya kerangka kerja Scrum. Pendekatan ini memecah proyek besar menjadi siklus pengembangan pendek yang disebut "Sprint".

#### Peran Kunci dalam Tim Scrum

- **Product Owner (Pemilik Produk):** Perwakilan dari BP2RD Mamberamo Raya yang bertanggung jawab untuk mendefinisikan fitur, memprioritaskan pekerjaan, dan memastikan produk yang dikembangkan sesuai dengan kebutuhan bisnis dan pengguna.
- **Scrum Master:** Fasilitator yang memastikan tim mengikuti proses Scrum, menghilangkan hambatan, dan menjaga produktivitas tim.
- **Development Team (Tim Pengembang):** Tim lintas fungsi yang terdiri dari desainer UI/UX, pengembang frontend, pengembang backend, dan penguji kualitas (QA) yang bertanggung jawab untuk membangun produk.

#### Siklus Kerja Scrum

- **Sprint Planning:** Di awal setiap Sprint (biasanya 2-4 minggu), tim merencanakan pekerjaan yang akan diselesaikan dalam Sprint tersebut.
- **Daily Stand-up:** Pertemuan harian singkat (15 menit) untuk sinkronisasi kemajuan dan mengidentifikasi hambatan.
- **Sprint Review:** Di akhir Sprint, tim mendemonstrasikan hasil kerja yang telah selesai kepada para pemangku kepentingan (stakeholders) untuk mendapatkan umpan balik.
- **Sprint Retrospective:** Tim melakukan evaluasi internal terhadap proses kerja selama Sprint untuk perbaikan di Sprint berikutnya.

### 8.2 Alur Kerja (Workflow) Pengembangan Aplikasi

Alur kerja pengembangan akan mengikuti serangkaian tahapan yang terstruktur, dari konsepsi hingga pemeliharaan, yang diadaptasi dalam siklus Sprint.

#### Tahap 1: Perencanaan dan Desain (Sprint 0)

**Analisis Kebutuhan Mendalam:**
Tim proyek akan bekerja sama dengan BP2RD untuk meninjau dan menyempurnakan setiap detail dalam dokumen SRS ini.

**Desain Pengalaman Pengguna (UX) dan Antarmuka Pengguna (UI):**
- Membuat wireframe dan mockup interaktif untuk Portal Publik WP dan Portal Administratif.
- Desain ini akan divalidasi dengan calon pengguna untuk memastikan kemudahan penggunaan.

**Desain Arsitektur Teknis:**
Finalisasi detail arsitektur sistem, skema database, dan desain API berdasarkan tumpukan teknologi yang telah dipilih.

#### Tahap 2: Pengembangan (Development Sprints)

**Pengaturan Lingkungan Kerja:**
Menyiapkan lingkungan pengembangan (development), pengujian (staging), dan produksi (production) di infrastruktur cloud.

**Pengembangan Backend (API):**
Tim backend akan membangun layanan API menggunakan NestJS, mengimplementasikan logika bisnis, perhitungan pajak, dan koneksi ke database PostgreSQL/PostGIS.

**Pengembangan Frontend (UI):**
Tim frontend akan membangun antarmuka pengguna yang responsif menggunakan Next.js, berdasarkan desain UI/UX yang telah disetujui.

**Integrasi Sistem:**
Menghubungkan aplikasi frontend dengan backend melalui API. Melakukan integrasi teknis dengan layanan eksternal seperti Dukcapil dan Payment Gateway.

#### Tahap 3: Pengujian Kualitas (Quality Assurance)

**Pengujian Unit (Unit Testing):**
Pengembang menulis tes otomatis untuk setiap komponen kecil (fungsi/modul) untuk memastikan mereka bekerja sesuai harapan.

**Pengujian Integrasi (Integration Testing):**
Menguji bagaimana berbagai bagian sistem (misalnya, frontend, backend, database) bekerja sama.

**Pengujian Fungsional:**
Tim QA secara manual dan otomatis menguji setiap fitur untuk memastikan sesuai dengan persyaratan dalam SRS.

**Pengujian Penerimaan Pengguna (User Acceptance Testing - UAT):**
Staf BP2RD dan perwakilan Wajib Pajak akan diberikan akses ke lingkungan staging untuk mencoba aplikasi dan memberikan persetujuan akhir sebelum peluncuran. Alur kerja pelayanan online akan diuji secara menyeluruh pada tahap ini.

#### Tahap 4: Deployment (Peluncuran)

**Deployment ke Produksi:**
Setelah lulus UAT dan semua persiapan selesai, aplikasi akan di-deploy ke server produksi dan dapat diakses oleh publik.

**Migrasi Data Final:**
Melakukan migrasi data PBB-P2 yang ada ke sistem baru.

**Sosialisasi dan Pelatihan:**
Melaksanakan program sosialisasi kepada masyarakat dan pelatihan kepada seluruh pengguna internal.

#### Tahap 5: Pemeliharaan dan Iterasi Berkelanjutan

**Monitoring dan Dukungan:**
Tim akan terus memantau kinerja, keamanan, dan ketersediaan sistem. Menyediakan saluran dukungan untuk menangani masalah pengguna.

**Perbaikan Bug:**
Segera menanggapi dan memperbaiki bug atau masalah yang ditemukan setelah peluncuran.

**Iterasi dan Pengembangan Lanjutan:**
Berdasarkan umpan balik pengguna dan kebutuhan bisnis yang berkembang, fitur-fitur baru akan direncanakan dan dikembangkan dalam Sprint-sprint berikutnya, memastikan aplikasi terus relevan dan bermanfaat.

### 8.3 Diagram Visual Alur Kerja

```
+-----------------+     +-----------------+     +-----------------+
|   Perencanaan   | --> |    Desain UI/UX | --> | Arsitektur      |
|    & Analisis   |     |   & Mockup      |     |   Teknis        |
+-----------------+     +-----------------+     +-----------------+
         |                       |                       |
         v                       v                       v
+-----------------+     +-----------------+     +-----------------+
| Pengembangan    | <-- | Integrasi       | --> | Pengujian QA    |
| Backend &       |     | Sistem          |     | (Unit, Integrasi|
| Frontend        |     |                 |     | & Fungsional)   |
+-----------------+     +-----------------+     +-----------------+
         |                       |                       |
         v                       v                       v
+-----------------+     +-----------------+     +-----------------+
| Deployment      | --> | Migrasi Data    | --> | Pelatihan &     |
| Produksi        |     |                 |     | Sosialisasi     |
+-----------------+     +-----------------+     +-----------------+
         |                       |                       |
         v                       v                       v
+---------------------------------------------------------------+
|                    Pemeliharaan & Iterasi                    |
| (Monitoring, Dukungan, Perbaikan Bug, Pengembangan Lanjutan) |
+---------------------------------------------------------------+
         ^                       ^                       ^
         |                       |                       |
         +-----------------------+-----------------------+
                        (Umpan Balik & Perbaikan Berkelanjutan)
```

Diagram ini mengilustrasikan sifat siklus dan iteratif dari proses pengembangan, di mana umpan balik dari setiap tahap dapat mempengaruhi tahap sebelumnya untuk perbaikan berkelanjutan.

## 9. Kesimpulan dan Rekomendasi

Pengembangan aplikasi PBB-P2 yang diuraikan dalam dokumen ini merupakan sebuah langkah transformasi strategis bagi Pemerintah Kabupaten Mamberamo Raya. Ini bukan sekadar proyek teknologi informasi, melainkan sebuah inisiatif reformasi tata kelola keuangan daerah yang berpotensi meningkatkan PAD secara signifikan, memperbaiki kualitas layanan publik, dan memperkuat fondasi pengambilan keputusan berbasis data.

### Rekomendasi Utama

**Prioritaskan Kepatuhan dan Fleksibilitas Regulasi:**
Pembangunan sistem harus berlandaskan kepatuhan penuh terhadap UU HKPD dan peraturan turunannya. Namun, yang lebih penting adalah merancang sistem dengan arsitektur yang fleksibel, terutama melalui "Mesin Aturan Bisnis", untuk dapat beradaptasi dengan perubahan Peraturan Daerah di masa depan tanpa memerlukan perombakan teknis yang mahal.

**Manfaatkan Visi GIS Sejak Awal:**
Keinginan untuk memiliki Sistem Informasi Geografis (SIG) PBB yang telah tercantum dalam dokumen perencanaan strategis sebelumnya harus diwujudkan sejak awal. Pemilihan database PostgreSQL dengan PostGIS adalah keputusan fundamental yang akan memastikan sistem ini siap untuk analisis spasial dan tidak memerlukan migrasi data yang rumit di kemudian hari.

**Kelola Integrasi Eksternal Secara Proaktif:**
Ketergantungan pada sistem eksternal seperti Dukcapil dan Payment Gateway adalah sebuah keniscayaan dalam ekosistem digital modern. Namun, ini juga merupakan sumber risiko. Tim proyek harus mengelola risiko ini dengan memulai proses PKS secara paralel dengan pengembangan teknis dan merancang sistem yang tangguh terhadap potensi gangguan layanan eksternal.

**Adopsi Pendekatan Implementasi Bertahap:**
Peta jalan implementasi yang disajikan memberikan kerangka kerja untuk meluncurkan sistem secara bertahap. Pendekatan MVP (Minimum Viable Product) sangat direkomendasikan untuk segera memberikan nilai kepada pengguna, mengumpulkan umpan balik, dan mengurangi risiko kegagalan proyek skala besar.

Dengan mengikuti spesifikasi dan rekomendasi yang diuraikan dalam dokumen ini, Kabupaten Mamberamo Raya memiliki peluang besar untuk membangun sebuah sistem PBB-P2 yang tidak hanya memenuhi kebutuhan saat ini tetapi juga menjadi aset digital yang berharga untuk pembangunan daerah di masa yang akan datang.

---

**Dokumen ini disusun berdasarkan:**
- Undang-Undang Nomor 1 Tahun 2022 tentang Hubungan Keuangan antara Pemerintah Pusat dan Pemerintahan Daerah
- Peraturan Pemerintah Nomor 35 Tahun 2023 tentang Ketentuan Umum Pajak Daerah dan Retribusi Daerah
- Peraturan Menteri Keuangan Nomor 85 Tahun 2024 tentang Penilaian Pajak Bumi dan Bangunan Perdesaan dan Perkotaan
- Dokumen Rencana Strategis (Renstra) BP2RD Kabupaten Mamberamo Raya 2016-2021
- Kerangka Acuan Kerja (KAK) Survei dan Pemetaan PBB-P2 2018
- Kebutuhan spesifik dan konteks lokal Kabupaten Mamberamo Raya

**Disiapkan oleh:** Tim Pengembang Sistem PBB-P2 Mamberamo Raya
**Tanggal:** 22 Oktober 2024
**Versi:** 1.0