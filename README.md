# Undangan Digital Minimalist — Warm Editorial Template

Template web undangan pernikahan digital bergaya **Quiet Luxury / Warm Editorial Minimalist** menggunakan HTML, CSS, dan Vanilla JavaScript murni (tanpa framework atau dependensi eksternal sehingga ringan, cepat, dan bisa langsung dibuka secara lokal).

---

## Struktur Folder

```text
undangan-digital-minimalist/
├── index.html               # Halaman utama undangan
├── generator.html           # Halaman pembuat link & pesan WhatsApp per tamu
├── README.md                # Panduan penggunaan & kustomisasi
├── css/
│   └── style.css            # Sistem desain editorial & animasi
├── js/
│   ├── config.js            # Pusat data undangan (edit bagian ini saja!)
│   └── main.js              # Logika interaktif (countdown, galeri, RSVP, audio)
└── assets/
    ├── audio/
    │   └── README.txt       # Panduan menambahkan file musik MP3 sendiri
    └── images/
        ├── hero-couple.svg  # Foto utama sampul hero
        ├── bride.svg        # Foto mempelai wanita
        ├── groom.svg        # Foto mempelai pria
        └── gallery-1..6.svg # 6 foto galeri prewedding
```

---

## 1. Cara Pratinjau (Preview)

Cukup klik dua kali file `index.html` untuk membukanya langsung di browser (Chrome, Edge, Safari, atau Firefox).  
Semua ilustrasi SVG dan melodi ambient bawaan berjalan **100% offline**.

---

## 2. Cara Kustomisasi Cepat

Anda tidak perlu mengedit `index.html`. Cukup buka `js/config.js` menggunakan Notepad / VS Code, lalu ubah:

- **Nama mempelai, orang tua, & Instagram** di bagian `couple`
- **Tanggal hitung mundur & kota** di `eventDateISO`, `displayDate`, dan `city`
- **Ayat / kutipan** di bagian `quote`
- **Lokasi Akad & Resepsi + link Google Maps** di bagian `events`
- **Cerita perjalanan cinta** di bagian `story`
- **Daftar rekening & alamat kirim kado** di bagian `gifts`

---

## 3. Mengganti Foto & Musik Latar

### Foto
Letakkan foto asli Anda (format `.jpg`, `.jpeg`, `.png`, atau `.webp`) di folder `assets/images/`, lalu ubah path-nya di `js/config.js` (misal: `"assets/images/hero.jpg"`).

### Musik Latar
Secara bawaan, undangan memainkan nada ambient lembut melalui Web Audio API.  
Jika ingin memakai lagu `.mp3` sendiri:
1. Simpan file lagu ke `assets/audio/music.mp3`
2. Buka `js/config.js`, ubah `audio.src` menjadi:
   ```js
   audio: {
     src: "assets/audio/music.mp3",
     label: "Latar Musik",
   }
   ```

---

## 4. Membuat Link Nama Tamu (`?to=...`)

Template ini mendukung personalisasi nama tamu langsung melalui parameter URL:

- Contoh: `index.html?to=Bapak+Budi+Santoso`
- Untuk memudahkan pengiriman ke banyak tamu sekaligus, buka **`generator.html`** di browser. Masukkan daftar nama tamu, lalu salin link atau klik **Kirim WhatsApp**.

---

## 5. Cara Deploy Gratis ke Internet

Agar undangan bisa diakses lewat tautan online, Anda dapat mengunggah seluruh isi folder `undangan-digital-minimalist` ke salah satu layanan gratis berikut:

- **Netlify Drop** (`https://app.netlify.com/drop`) — cukup seret & lepas folder ini.
- **Vercel** atau **Cloudflare Pages** — unggah folder atau hubungkan dengan repositori GitHub.
- **GitHub Pages** — push folder ke repositori publik lalu aktifkan Pages pada branch `main`.
