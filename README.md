# Rusdi Dolar — Remotion
Draft visual, bukan video final yang sudah diverifikasi. VO 126.746 detik, 3803 frame, 1080×1920, 30fps. Musik asli 25% dengan fade-out; VO 100%. Tidak ada SFX yang ditambahkan karena cue narasi belum terverifikasi. Subtitle belum diisi; isi `src/timeline.ts` dengan transkrip dan timing sebenarnya. Scene saat ini adalah rancangan sementara berdasarkan judul audio, bukan pemetaan isi VO yang terverifikasi.

## GitHub
1. Buat repository baru (private disarankan). Ekstrak ZIP.
2. Upload isi folder, bukan ZIP. Pastikan `package.json`, `src`, `public` berada di root.
3. Penting: folder tersembunyi `.github/workflows/render.yml` harus ikut. Jika upload browser melewatkannya, gunakan Add file > Create new file dan ketik `.github/workflows/render.yml`, lalu salin isi file workflow dari ZIP.
4. Buka Actions > Render Rusdi Dolar > Run workflow > Run workflow. Push ke main/master juga memicu render.
5. Setelah sukses, buka run dan unduh artifact `Rusdi-Dolar-MP4` di bawah halaman. Ekstrak MP4 dari artifact ZIP.

## Lokal
Node.js 22; `npm install`, `npm start` untuk preview, `npm run render` untuk MP4 di out/.

## Edit
`src/timeline.ts` mengatur shot per detik, mood, kostum, subtitle. `src/index.tsx` memuat karakter SVG berlapis, ekspresi, kedipan, gerakan kaki/tangan, kamera, properti dan latar. Tambahkan SFX dengan Audio + Sequence setelah memastikan cue yang tepat. Belum ada uji render Remotion di lingkungan pembuat; cek Actions log jika ada kegagalan.
