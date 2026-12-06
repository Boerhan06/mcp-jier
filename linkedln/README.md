# Kurasi Portofolio LinkedIn — Burhan Abdur Rahman (`Boerhan06`)

Dokumen ini merangkum hasil audit dari **34 repository GitHub (`Boerhan06`)** serta folder proyek lokal di laptop (`D:\Projek\2025`, `D:\Projek\2026`, `Desktop`, `vectorcraft`, `figcraft`, `solidcraft`) untuk memilih karya terbaik yang paling kuat dipajang di **LinkedIn**.

---

## 1. Rekomendasi Positioning Profil LinkedIn

### Headline (Siap Copy-Paste — Bahasa Indonesia)
- **Opsi 1 (Seimbang Engineering + Full-Stack — Direkomendasikan):**
  > `Mahasiswa Mekatronika & Kecerdasan Buatan UPI | Full-Stack Developer (Next.js, TypeScript, Rust, Flutter) | IoT, TinyML & Computer Vision`
- **Opsi 2 (Lebih ringkas & tegas):**
  > `Full-Stack Developer & AI/IoT Engineer | Membangun Web App, Aplikasi Rust/Flutter & Sistem ESP32 TinyML | MKB UPI`

### Draft Bagian "About" (Bahasa Indonesia)
> Mahasiswa Mekatronika dan Kecerdasan Buatan di Universitas Pendidikan Indonesia (UPI) yang fokus membangun sistem end-to-end—mulai dari firmware ESP32 dan pipeline TinyML hingga platform web Next.js produksi dan aplikasi desktop native berbasis Rust + Flutter.
>
> Beberapa karya utama:
> - **AI & Embedded IoT:** Merancang Smart SOS Gesture Wristband berbasis TinyML (ESP32-S3 + Firebase RTDB), Industrial Spindle Monitor dengan proteksi safety interlock, serta robot line follower pemadam api berbasis ESP32-S3 lengkap dengan simulator web & desain CAD 3D.
> - **Software & Full-Stack:** Mengembangkan platform pelatihan AI enterprise (Saktah AI-LMC), sistem POS cerdas dengan prediksi stok AI (PrediKas), portal e-commerce klien (PT. IAP), serta aplikasi desktop Windows pembersih & pengatur file (Rapih Euy dengan Rust + Flutter).
> - **Pencapaian:** Meraih penghargaan **Best Project** untuk *Sampahin.co*, aplikasi inovasi pengelolaan sampah digital.
>
> Terbuka untuk kolaborasi maupun peluang di bidang Full-Stack Development, Applied AI/Computer Vision, dan IoT/Robotika.

---

## 2. Tier 1 — Flagship Projects (Wajib Masuk LinkedIn "Projects" & "Featured")

Proyek-proyek ini punya nilai jual paling tinggi karena menyelesaikan masalah nyata, lintas disiplin, dan arsitekturnya matang.

| # | Nama Proyek | Sumber (GitHub / Lokal) | Tech Stack | Kenapa Bagus untuk LinkedIn & Ringkasan Siap Pakai |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Saktah AI-LMC Enterprise** | `github.com/Boerhan06/saktah-ai-lmc` • `D:\Projek\2026\saktah-ai-lmc` | TypeScript, Monorepo, AI Video/LMS, Zero Data Egress | **Nilai jual enterprise sangat tinggi.** Platform terintegrasi untuk mengonversi dokumen internal (SOP, regulasi, product knowledge) menjadi video pelatihan interaktif, terhubung ke LMS Core dengan kepatuhan *Zero Data Egress*. |
| **2** | **Smart SOS Gesture Wristband (AI & TinyML)** | `github.com/Boerhan06/iot-akhir-uas-ai` • `D:\Projek\2026\iot-last` | ESP32-S3, C++, TinyML, Python, Firebase RTDB | **Bukti kuat kapabilitas AI × IoT.** Pipeline TinyML end-to-end mulai dari pelatihan & evaluasi model, export C++ header untuk ESP32-S3, hingga streaming alert darurat ke Firebase Realtime Database. |
| **3** | **Rapih Euy — Smart Disk Cleaner & File Organizer** | `github.com/Boerhan06/rapih-euy` • `D:\Projek\2026\rapih-euy` | Rust, Flutter, Dart (Windows Native) | **Unik & menonjol secara teknis.** Aplikasi desktop Windows yang menggabungkan kecepatan engine native Rust dengan UI Flutter yang estetis, lengkap dengan *Smart Disk Cleaner* & *Quarantine Vault*. |
| **4** | **Mobil Elmo — ESP32-S3 Line Follower + Pemadam Api** | `github.com/Boerhan06/line-follower` • `D:\Projek\2026\line-follower` • `D:\Projek\2026\solidcraft\LineFollower_SpeedV1.sc` | ESP32-S3, C++, Vanilla JS Dashboard, Simulator, 3D CAD | **Full-stack robotics.** Menggabungkan desain mekanik CAD 3D, firmware kontrol robot line follower & pemadam api, plus web dashboard + simulator. |
| **5** | **Industrial Spindle Monitor #06** | `github.com/Boerhan06/iot-uts` • `D:\Projek\2026\uts-iot` | IoT, Firebase, Web Dashboard, Safety Interlock | **Sangat relevan untuk industri manufaktur/otomasi.** Sistem monitoring kondisi mesin spindle dengan proteksi operasi dan mekanisme *safety interlock* otomatis. |
| **6** | **PrediKas — AI Smart POS & Stock Prediction** | `github.com/Boerhan06/PrediKas` • `D:\Projek\2025\PrediKas` • Diagram di `D:\Projek\` | Full-Stack Web, AI Forecasting, System Design (ERD/Usecase/PRD) | **Menunjukkan kemampuan product & system design.** POS ritel real-time dengan prediksi AI untuk mendeteksi risiko *stockout* maupun *overstock*. File `ERD PrediKas`, `Usecase PrediKas`, `Class Diagram`, dan `Draft PrediKas.docx` bisa dijadikan lampiran studi kasus! |
| **7** | **Sampahin.co** 🏆 *Best Project* | `github.com/Boerhan06/Sampahin.co` • `Desktop\SampahIn-LandingPage` | Java, Web Landing Page | **Punya pengakuan/penghargaan resmi (Best Project).** Aplikasi inovasi digital pengelolaan sampah untuk mempermudah alur daur ulang yang terstruktur dan berdampak. |
| **8** | **PT. IAP — Portal Web & E-Commerce** | `github.com/Boerhan06/PT-IAP` • `D:\Projek\2026\PT-IAP` | Next.js, TypeScript, Tailwind CSS | **Proyek klien dunia nyata.** Portal web resmi dan e-commerce untuk PT Ihsan Abdul Patah (Lembang), bukti pengalaman mengerjakan deliverable produksi untuk bisnis. |

---

## 3. Tier 2 — Proyek Pendukung (Menunjukkan Kedalaman AI, Computer Vision & Web App)

Sangat bagus dimasukkan sebagai entri tambahan di section **Projects** atau bahan postingan teknis LinkedIn (*build-in-public*).

### A. Applied AI, Computer Vision & Signal Processing
- **Analisis Sinyal PPG untuk Estimasi Denyut Jantung** (`github.com/Boerhan06/tugas-akhir-sinsis` • `D:\Projek\2026\tugas-akhir-sinsis`)
  - *Stack:* Python, Digital Signal Processing (DSP).
  - *Highlight:* Pengolahan sinyal biomedis *Photoplethysmography (PPG)* untuk estimasi detak jantung secara akurat.
- **Stereo Vision & 3D Depth Estimation (1 Kamera Bergerak)** (`github.com/Boerhan06/tugas-comvis-uts` & `D:\Projek\2026\comvi-stereo`)
  - *Stack:* Python, OpenCV, Jupyter Notebook.
  - *Highlight:* Estimasi jarak (*depth estimation*) berbasis *translational motion* menggunakan satu kamera HP.
- **Real-time IoT Vibration ML Pipeline** (`github.com/Boerhan06/ml-last-class-huhuhuh` • `D:\Projek\2026\ml-last-class-huhuhuh`)
  - *Stack:* Python, Machine Learning, Firebase RTDB, Streamlit.
  - *Highlight:* Streaming data sensor getaran secara real-time, klasifikasi otomatis (`normal` vs `getaran_tinggi`), dan visualisasi dashboard Streamlit. *(Saran: rename repo dulu sebelum di-link ke LinkedIn!)*
- **ESP32 Web OTA Firmware Update** (`github.com/Boerhan06/IoT-tugas-OTA`)
  - *Stack:* C++, ESP32, Web OTA.
  - *Highlight:* Pembaruan firmware mikrokontroler secara nirkabel (*Over-The-Air*) tanpa kabel/flashing fisik.

### B. Full-Stack Web Applications
- **Cajur — Pencari Jurnal Akademik** (`github.com/Boerhan06/cajur` • `D:\Projek\2026\cajue-cari-jurnal`) — Web app Next.js/TypeScript untuk pencarian jurnal ilmiah.
- **Sedut Lelang** (`github.com/Boerhan06/sedut` • `D:\Projek\2026\Sedut`) — Aplikasi web platform lelang berbasis Next.js/TypeScript.
- **Aisyiyah Kewirausahaan** (`github.com/Boerhan06/aisiyah` • `D:\Projek\2026\Aisiyah`) — Platform web kewirausahaan berbasis Next.js/TypeScript.
- **Segar.in — Self-Order Web App Kedai Jus** (`D:\Projek\2025\Segar.In` + dokumen `Draft Segar.in .pdf` di `D:\Projek\`) — Aplikasi pemesanan mandiri *mobile-first* dengan UI sinematik/minimalis. *(Belum ada di daftar repo publik — sangat layak dipush ke GitHub + dilampirkan PDF rancangannya!)*
- **NikoCode / StarSec — Kursus & Referensi Keamanan Siber** (`github.com/Boerhan06/belajar-hacking-euy-wkwk`) — Platform edukasi cybersecurity lokal. *(Saran: rename repo jadi `nikocode-cybersec` sebelum dipajang di LinkedIn.)*
- **Portal Website Sekolah** (`github.com/Boerhan06/WEBSITE-SEKOLAH`) — Pusat informasi digital sekolah untuk siswa, orang tua, dan staf.
- **Google Maps Scraper** (`github.com/Boerhan06/scraper-google-maps`) — Otomasi pengumpulan data bisnis/lokasi untuk riset pasar UMKM.

---

## 4. Tier 3 — Proyek Kolektif & Aset Visual (Cocok untuk Section "Featured" / Carousel)

Daripada memasukkan 8+ website cafe satu per satu (yang membuat profil terlihat penuh), gabungkan menjadi **entri portofolio kolektif**:

### 1. Purwakarta Coffee Shop & F&B Web Design Series (8+ Websites)
- **Repos:** `the-sunday-coffe` (Next.js + Framer Motion), `senja_coffe` (React + Vite), `koufee` (Live di `boerhan06.github.io/koufee`), `More_caffe`, `Bawana_Coffe`, `Circle-coffe`, serta lokal `joffi ramen modern`, `joffi-ramen-landing`, `calf-coffe`, dan `gsr-website`.
- **Cara Pajang:** Buat 1 entri project *"F&B & Local Brand Web Showcase (8+ Responsive Websites)"* dengan 1 gambar kolase mockup atau link live demo `koufee` & `the-sunday-coffe`.

### 2. Aset Desain, Presentasi & CAD Lokal (Siap Jadi Media / Carousel PDF)
- **Desain Grafis & Social Media:** `vectorcraft/logos_creative_ig_feed_1080x1350.vectorcraft` (Poster *Happy Birthday Logos Creative*).
- **Slide Presentasi / Pitch Deck:** `figcraft/challenge_rules_beasiswa_lestari_astra.pdf` (Slide 6 halaman bergaya IR Deck modern).
- **3D Mechanical CAD:** `D:\Projek\2026\solidcraft\LineFollower_SpeedV1.sc` (Chassis robot Line Follower — bagus di-screenshot untuk melengkapi entri *Mobil Elmo*).
- **Dokumentasi Arsitektur Sistem:** `D:\Projek\ERD PrediKas .drawio.png`, `D:\Projek\Usecase PrediKas.png`, `D:\Projek\Class Diagram.drawio.png`, dan `D:\Projek\Draft Segar.in .pdf`.

---

## 5. Proyek yang Sebaiknya TIDAK Dipajang (atau Dirapikan Dulu)

### Jangan Pajang ke LinkedIn (Keep sebagai Latihan / Sandbox)
- `iseng-jier`, `gaskeun-wkwk`, `cuci-piring` (latihan OpenCV dasar), `Web-Sol-sepatu` (percobaan), `hmm` (duplikat `More_caffe`), `Belajar`, `tugas-ghibran`, `mkb-ml-p3`, `ML`.

### Checklist Rapih-Rapih Sebelum Link GitHub Dipasang di LinkedIn
1. **Rename 2 repo bernilai tinggi yang namanya masih santai:**
   - `ml-last-class-huhuhuh` → `iot-vibration-ml-stream`
   - `belajar-hacking-euy-wkwk` → `nikocode-cybersec-platform`
2. **Isi kolom `Description` & `Topics` di GitHub** pada repo flagship yang deskripsinya masih kosong: `saktah-ai-lmc`, `iot-akhir-uas-ai`, `line-follower`, `iot-uts`, `PrediKas`, `PT-IAP`, `cajur`, `sedut`, `aisiyah`.
3. **Push `Segar.In` & `portofolio-hann`** ke GitHub (dan deploy `portofolio-hann` ke Vercel agar punya link web portofolio utama untuk ditaruh di bio LinkedIn!).
4. **Siapkan 1 screenshot / GIF demo** untuk masing-masing 5–6 proyek Tier 1 agar saat ditambahkan ke LinkedIn **Featured** tampilannya langsung menarik.

---

## 6. Rekomendasi Skills LinkedIn (Top 15)

- **Software & Web:** `TypeScript`, `Next.js`, `React.js`, `Tailwind CSS`, `Node.js`, `Rust`, `Flutter`
- **AI & Data:** `Machine Learning`, `TinyML`, `Computer Vision`, `Python`, `Signal Processing`, `Streamlit`
- **IoT & Hardware:** `ESP32`, `Internet of Things (IoT)`, `Embedded C++`, `Firebase`, `3D CAD`
