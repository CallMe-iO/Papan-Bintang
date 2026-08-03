# Papan Kedisiplinan (Star Discipline Board)

Web app papan bintang kedisiplinan — installable, jalan offline, dan datanya tersimpan
otomatis di perangkat masing-masing (tanpa login, tanpa server).

## Isi folder
- `index.html` — aplikasi utama
- `manifest.json` — supaya bisa di-install jadi app
- `sw.js` — service worker (biar bisa dipakai offline)
- `icons/` — ikon aplikasi

## Cara menjalankan / instalasi

PWA **harus dibuka lewat HTTPS** (atau `localhost`) supaya tombol "Instal Aplikasi"
muncul. Membuka file `index.html` langsung dari folder (double click) TIDAK akan bisa
di-install, tapi tetap bisa dipakai biasa di browser.

### Cara termudah — hosting gratis (5 menit, tanpa perlu coding lagi)

**Opsi A: Netlify Drop**
1. Buka https://app.netlify.com/drop
2. Drag & drop seluruh folder `papan-bintang` ke halaman itu
3. Netlify akan kasih link seperti `https://nama-acak.netlify.app`
4. Buka link itu di HP/laptop mana saja → akan muncul tombol "Instal Aplikasi"
   (atau di Chrome/Edge: menu ⋮ → "Install app" / "Add to Home screen")

**Opsi B: GitHub Pages**
1. Buat repo baru di GitHub, upload semua isi folder ini
2. Settings → Pages → Source: branch `main`, folder `/root` → Save
3. Buka link `https://username.github.io/nama-repo/`

### Menginstal di device

- **Android (Chrome)**: buka link → tap tombol "Instal Aplikasi" di app, atau menu ⋮ → "Add to Home screen"
- **Desktop (Chrome/Edge)**: buka link → ikon install muncul di address bar, atau tombol "Instal Aplikasi"
- **iPhone/iPad (Safari)**: buka link → tombol Share (kotak dengan panah ke atas) → "Add to Home Screen" (Safari belum support `beforeinstallprompt`, jadi harus cara manual ini)

Setelah diinstal, app ini akan punya ikon sendiri di home screen/desktop dan bisa
dibuka tanpa browser, mirip aplikasi biasa.

## Cara pakai

- **Kelola kelas**: dropdown di bagian atas untuk pindah antar kelas. Tombol "+ Kelas Baru"
  untuk menambah kelas (isi nama/nomor kelas + nama guru), "✎ Edit Kelas" untuk mengubah
  nama kelas/guru yang sedang aktif, dan "🗑 Hapus Kelas" untuk menghapus kelas beserta
  semua siswa di dalamnya (minimal harus ada 1 kelas tersisa)
- **Tambah nama**: ketik di kotak atas, klik "+ Tambah" → siswa baru masuk ke kelas yang
  sedang aktif, mulai dengan ★ 5
- **Kurangi bintang**: klik "− Kurangi" (atau klik langsung salah satu bintang) →
  akan diminta menulis alasan pelanggaran, tersimpan di kartu siswa
- **Pulihkan bintang**: klik "+ Pulihkan" kapan saja (manual, sesuai keputusan guru)
- **Minggu baru**: tombol "↻ Minggu Baru" di atas mengembalikan semua siswa ke ★ 5
  sekaligus (untuk mulai periode penilaian baru)
- **Hapus siswa**: tombol kecil "Hapus nama" di bawah tiap kartu

## Catatan penting soal data

Data (nama + jumlah bintang) disimpan di **localStorage browser tersebut**, bukan di
server. Artinya:
- Aman, cepat, tidak perlu internet setelah pertama kali dibuka
- Tapi kalau dibuka dari HP guru dan laptop kelas, **datanya akan berbeda/tidak sinkron**
  (masing-masing device punya papannya sendiri)
- Kalau nanti perlu semua device melihat data yang sama secara real-time, itu perlu
  ditambahkan penyimpanan terpusat (mis. database sederhana) — kabari saya kalau
  suatu saat ingin upgrade ke versi itu.
