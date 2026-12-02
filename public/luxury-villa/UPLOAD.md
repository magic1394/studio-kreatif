# Luxury Villa — paket web siap unggah

## Isi paket
- `index.html`: viewer panorama geser.
- `frames/frame_0001.webp` sampai `frame_0168.webp`: 168 frame WebP.

## Cara unggah
Unggah `index.html` dan folder `frames` ke folder publik di website Anda dengan struktur yang sama. Contoh, jika ditempatkan di folder `tour`, alamatnya menjadi `https://domain-anda/tour/`.

Jangan mengubah nama file atau memindahkan gambar keluar dari folder `frames`. Tidak perlu mengunggah file Blender, PNG sumber, atau menjalankan server Python; paket ini hanya file statis.

## Ukuran dan pemuatan
Semua frame WebP berjumlah sekitar 4,2 MB, dibanding PNG sumber sekitar 85 MB (pengurangan sekitar 95%). Viewer memuat frame awal dan beberapa frame di sekitar posisi pengguna, lalu memuat frame berikutnya saat digeser. Pengunjung tidak mengunduh semua frame sekaligus saat halaman pertama dibuka.

Paket ini memakai WebP. Hosting harus menyajikan berkas `.webp` sebagai `image/webp` (konfigurasi umum server web modern).
