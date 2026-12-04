# Agency Simulator

Game simulasi mengelola agensi kreatif/iklan yang berjalan langsung di browser, di HP maupun laptop. Bangun gedung kantormu, rekrut tim, menangkan tender, buka cabang di kota dan negara lain, lalu jadilah agensi terbesar dan paling terkenal dari Indonesia sampai dunia.

Run a creative agency in your browser, on mobile or desktop. Build your office tower, hire a team, win tenders, open branches in cities around the world, and grow into the biggest agency from Indonesia to the world. Available in Indonesian and English.

## Main di sini / Play

https://USERNAME-KAMU.github.io/agency-simulator/

## Cara main / How it works

- Waktu berjalan sendiri: satu hari game sekitar 3,5 detik. Kecepatan bisa diatur (Jeda, 1x, 2x, 3x), dan game otomatis berhenti saat ada popup atau menu terbuka.
- Brief klien masuk ke kotak masuk dan hangus kalau tidak diambil. Pilih tim, lalu proyek berjalan beberapa hari. Beberapa proyek bisa jalan bersamaan selama stafnya berbeda.
- Hasil proyek bergantung pada kecocokan skill tim (Kreativitas, Strategi, Klien), kelelahan, fasilitas kantor, dan sedikit keberuntungan.
- Tiap 30 hari ada tutup buku: gaji, sewa gedung, listrik, dan pajak dipotong sekaligus.

## Fitur / Features

**Gedung dan ruang kerja**
- Gedung kantor bertingkat sampai 8 lantai, tiap lantai 3 ruangan. Karakter staf terlihat bekerja, lelah, cuti, atau siap di ruangannya.
- Fasilitas kantor yang terlihat langsung di ruangan: komputer (dari monitor tabung sampai dual monitor), AC dan kursi ergonomis (dengan karpet dan tanaman), serta ruang meeting kaca di lobi.

**Tim**
- Rekrut per divisi (Kreatif, Strategi, Klien) lewat tab, sebagai freelancer atau karyawan tetap. Kamu bisa melewati kandidat atau memasang iklan lowongan untuk divisi tertentu.
- Evaluasi tim menunjukkan skill yang tertinggal dan kandidat yang cocok menutupinya.
- Beri cuti saat staf kelelahan, atau berhentikan staf yang tidak lagi cocok.

**Pendapatan**
- Tender dan pitching melawan agensi saingan, dengan tim 3 orang dan hadiah besar.
- Klien tetap yang memberi pemasukan berkala.
- Usaha sampingan: kafe, percetakan, studio foto, dan co-working space.
- Setoran pasif ditampilkan sebagai koin di ruangan, ketuk untuk mengambilnya.

**Ekspansi**
- Buka dan upgrade cabang di Bandung, Surabaya, Bali, Medan, Singapura, Tokyo, London, dan New York.
- Agensi awalmu menjadi induk, dan tiap cabang menambah pendapatan, reputasi, dan kapasitas karyawan.

**Kejadian acak**
- Popup kejadian dengan pilihan berisiko, misalnya klien telat bayar, staf dilirik pesaing, atau proyek nekat dari influencer.

**Level dan tantangan**
- Level agensi naik dari Startup, Lokal, Regional, Nasional, Internasional, sampai Global, dengan peringkat Indonesia dan dunia.
- Naik level butuh syarat: jumlah lantai, usaha sampingan, dan cabang.
- Tingkat tantangan naik otomatis tiap 8 proyek (Santai, Normal, Sulit, Direktur), jadi makin lama makin sulit.

**Lainnya**
- Nama agensi bisa kamu isi sendiri saat memulai game baru.
- Dua bahasa: Indonesia dan English, bisa diganti kapan saja.
- Simpan otomatis, 3 slot save game, dan kode save untuk memindahkan progres antar browser atau perangkat.
- Cloud save dengan akun Google (opsional, perlu diaktifkan dulu, lihat bagian di bawah).

## Cara menang dan kalah / Win and lose

- **Menang:** capai reputasi 300 dan miliki minimal 4 cabang. Agensimu menjadi agensi terbesar dunia.
- **Kalah:** kas minus di tiga tutup buku berturut-turut, lalu bank menutup agensimu.

## Mengaktifkan Cloud Save / Enabling Cloud Save

Cloud save memakai Firebase (Authentication dan Firestore). Tombolnya sudah ada di game, tapi baru berfungsi setelah kamu mengisi konfigurasi Firebase milikmu sendiri di `index.html`. Tanpa itu, game tetap berjalan normal dengan save di browser dan kode save.

1. Buat proyek di https://console.firebase.google.com lalu tambahkan **Web app**. Salin objek konfigurasinya.
2. Di `index.html`, isi `FB_CFG` di bagian atas script dengan `apiKey`, `authDomain`, `projectId`, dan `appId` dari konfigurasi itu.
3. Di **Authentication → Sign-in method**, aktifkan **Google**.
4. Di **Authentication → Settings → Authorized domains**, tambahkan domain tempat game dihosting, misalnya `USERNAME-KAMU.github.io`.
5. Buat database di **Firestore Database**, lalu pasang aturan berikut agar tiap pemain hanya bisa mengakses datanya sendiri:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /saves/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

Catatan: cloud save tidak berjalan di halaman pratinjau yang memblokir koneksi ke layanan luar. Sign-in sebaiknya dilakukan dari Safari atau Chrome, bukan dari ikon layar utama.

## Pasang di layar utama HP / Add to home screen

1. Buka link game di Safari (iPhone) atau Chrome (Android).
2. iPhone: ketuk Bagikan, lalu Tambah ke Layar Utama. Android: menu titik tiga, lalu Tambahkan ke layar utama.

Game yang dibuka dari ikon layar utama punya penyimpanan terpisah dari browser. Mainkan dan simpan di satu tempat saja, atau pindahkan progres lewat kode save.

## Jalankan di komputer / Run locally

Unduh `index.html` lalu buka di browser. Tidak perlu instalasi atau koneksi internet.

## Teknologi / Tech

Satu file HTML tanpa dependensi, dengan JavaScript biasa dan SVG. Progres tersimpan di `localStorage` browser, jadi hanya ada di perangkat dan alamat web yang kamu pakai untuk bermain.

## Catatan / Notes

Game ini masih dalam pengembangan, jadi keseimbangan angka bisa berubah. Konsep dan alur main terinspirasi dari game tycoon kos-kosan di browser, tanpa menyalin tampilan, teks, atau gambarnya.
