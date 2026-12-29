🚌 SiJak — Simulasi Tarif & Rute TransJakarta Ramah Keluarga

SiJak adalah aplikasi web interaktif untuk mensimulasikan tarif dan rute transportasi publik terintegrasi di Jabodetabek (TransJakarta, Mikrotrans JakLingko, Transjabodetabek, MRT, dan LRT) dengan antarmuka yang dirancang khusus agar mudah dipahami oleh orang tua (lansia) dan anak-anak.

🎯 Latar Belakang Proyek

Halaman simulasi tarif transportasi umum yang ada saat ini umumnya padat teks dan dipenuhi istilah teknis (seperti Intramoda, Multimoda, Leg, Boarding Fee, dan KUE) yang sulit dicerna oleh masyarakat awam, lansia, maupun pelajar.
SiJak hadir sebagai solusi desain ulang (UI/UX Redesign) dan kalkulator pintar berbasis peta jalan raya untuk menerjemahkan aturan tarif integrasi yang kompleks menjadi panduan visual langkah demi langkah yang sederhana.

✨ Fitur Utama

• 🧓 Desain Aksesibilitas Ramah Lansia & Anak:
	• Menggunakan bahasa sehari-hari yang hangat dan bebas jargon teknis.
	• Mode Huruf Besar: Memperbesar ukuran teks dan area tombol hingga 130% secara dinamis.
	• Baca Suara (Text-to-Speech): Membacakan rincian ongkos dan peringatan saldo dengan suara bahasa Indonesia yang jelas.
• 🗺️ Peta Jalan Raya Interaktif (Leaflet.js + OSRM Routing):
	• Menampilkan garis rute mengikuti tikungan jalan raya sesungguhnya di area Jabodetabek.
	• Pencarian lokasi pintar asal ke tujuan serta simulasi transit antar-moda (contoh: rute Mikrotrans JAK-43B menuju PGC Luar hingga sambung koridor BRT).
• ⏱️ Kalkulator Tarif Integrasi & Jendela Waktu 3 Jam:
	• Menghitung otomatis tarif integrasi (Mikrotrans Rp 2.000, Bus TJ max Rp 5.000, Transjabodetabek & Kereta max Rp 10.000).
	• Simulasi Pergi – Pulang (PP): Mendeteksi selisih waktu keberangkatan dan kepulangan untuk menentukan apakah perjalanan pulang masih masuk hitungan lanjutan (≤ 3 jam) atau terhitung perjalanan baru (> 3 jam).
• 🎫 Filter Profil Penumpang:
	• Mendukung pengecekan hak tarif gratis (Rp 0) untuk Lansia (60+ tahun), Mahasiswa/Pelajar pemegang KJP/KJMU, serta Anak-anak pemegang Kartu Layanan Gratis (KLG).
• 💳 Simulasi Rincian Potongan Saldo per Tap:
	• Menampilkan urutan kronologis pemotongan saldo saat Tap-In dan Tap-Out serta pengingat saldo minimal agar kartu tidak tertolak di gerbang (gate).

🛠️ Teknologi yang Digunakan

• Frontend: HTML5, Vanilla JavaScript (ES6+), Tailwind CSS (CDN)
• Peta & Routing: Leaflet.js, OpenStreetMap (CartoDB Voyager), OSRM Public Routing API, Nominatim Geocoding API
• Aksesibilitas & Ikon: Web Speech API (speechSynthesis), Lucide Icons
• Deployment: GitHub & Vercel

🚀 Cara Menjalankan Secara Lokal

Proyek ini dibangun dengan arsitektur zero-build (satu file mandiri) sehingga sangat ringan dan mudah dijalankan:
1. Clone repositori ini atau unduh file index.html.
2. Buka file index.html langsung menggunakan browser modern (Chrome, Edge, Safari, atau Firefox).
3. Pastikan perangkat terhubung ke internet untuk memuat peta dan jalur rute jalan raya.

⚠️ Catatan & Disclaimer

• Aplikasi ini merupakan proyek edukasi dan portofolio untuk mempermudah literasi transportasi publik di Jabodetabek.
• Perhitungan tarif mengacu pada skema tarif integrasi TransJakarta & JakLingko yang berlaku, namun tarif aktual di lapangan tetap mengikuti pembaruan resmi dari operator transportasi terkait.
