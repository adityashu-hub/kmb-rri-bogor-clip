# KMB RRI Bogor Clip

Website pemotong video (video clipper) gratis yang berjalan sepenuhnya di browser. Video tidak diunggah ke server mana pun.

## Fitur
- Format Landscape 16:9, Portrait 9:16, Kotak 1:1, Feed 4:5
- Mode bingkai: Penuhi, Muat, Muat + blur, Split (dua panel, atau satu panel penuh)
- Geser frame kiri/kanan/atas/bawah dan zoom
- Garis waktu interaktif untuk memotong awal sampai akhir
- Saran hook otomatis (maks. 20) dengan panjang pendek (15-45 dtk) atau 2,5-2,8 menit
- Auto subtitle dari suara (Web Speech API) dan editor koreksi ejaan
- 16 font subtitle, 5 gaya, kamus koreksi, cari & ganti
- Ekspor MP4/WebM dengan pilihan kualitas

## Cara pakai
Buka `index.html` di browser (disarankan Chrome atau Edge desktop). Tidak perlu instalasi atau build.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub, lalu unggah `index.html` dan `README.md`.
2. Buka **Settings > Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1-2 menit. Situs tersedia di `https://USERNAME.github.io/NAMA-REPO/`.

## Catatan
- Auto subtitle butuh internet dan browser yang mendukung Web Speech API (Chrome/Edge). Izinkan mikrofon jika diminta.
- Font subtitle dimuat dari Google Fonts, jadi butuh internet.
- Ekspor direkam real-time: klip 1 menit butuh sekitar 1 menit. Biarkan tab tetap terbuka.
- Safari mungkin belum mendukung ekspor.
- Hasil analisis hook adalah perkiraan dari volume suara dan gerakan, bukan pemahaman isi video.
