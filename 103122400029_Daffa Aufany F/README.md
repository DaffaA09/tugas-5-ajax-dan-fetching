# Direktori Pengguna

Tugas 5 React Data Fetching & Search — Daffa Aufany Febrianto (103122400029).

Aplikasi React ini mengambil daftar pengguna dari [JSONPlaceholder](https://jsonplaceholder.typicode.com/users) dan menampilkan ID, nama, username, email, telepon, serta situs web dalam [Table shadcn/ui](https://ui.shadcn.com/docs/components/table). Pada layar kecil, setiap baris disusun vertikal agar kontak mudah dibaca.

## Menjalankan aplikasi

Gunakan Node.js 22.12+ atau Node.js 24 dengan npm. Koneksi internet diperlukan untuk instalasi dan pengambilan data.

Dari direktori utama repositori, jalankan perintah berikut.

```sh
cd "103122400029_Daffa Aufany F"
npm ci
npm run dev
```

Buka alamat lokal yang ditampilkan Vite di terminal, biasanya [http://localhost:5173](http://localhost:5173). Jika terminal sudah berada di folder tugas Daffa, lewati perintah `cd`.

Untuk membuat dan memeriksa versi produksi, jalankan `npm run build`, lalu `npm run preview`.

## Cara kerja

- Saat aplikasi dibuka, `useEffect` menjalankan `axios.get`. Hasilnya disimpan dengan `useState`. Status permintaan menentukan kapan indikator pemuatan, pesan gagal, atau tabel ditampilkan.
- Ketik sebagian nama, username, atau email, misalnya `leanne`. Pencarian mengabaikan kapitalisasi dan spasi di awal atau akhir. Jika hasil kosong, pilih **Hapus pencarian** untuk kembali ke seluruh daftar.
- Pencarian dan pengurutan memakai data yang sudah tersimpan di browser. Untuk mengambil data terbaru, pilih **Muat ulang**. Jika permintaan gagal, pilih **Coba lagi**.

## Atribusi

Avatar dekoratif dibuat secara lokal dengan DiceBear menggunakan [Avatar Illustration System](https://www.figma.com/community/file/829741575478342595) karya Micah Lanier ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Warna dan gaya disesuaikan berdasarkan username.
