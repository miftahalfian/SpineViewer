# Spine Viewer

Viewer HTML5 ringan untuk memeriksa ekspor Spine.

## Menjalankan

Buka `index.html` di browser modern. Runtime Spine WebGL dimuat dari internet saat aset dipilih, lalu menggambar langsung ke canvas viewer tanpa UI Spine Player. Viewer mendukung runtime Spine 3.8 dan 4.0 sampai 4.3. Untuk JSON, versi runtime dipilih otomatis dari metadata ekspor. Untuk SKEL, pilih versi ekspornya dari dropdown di header.

Runtime 3.8 dimuat dari build WebGL di repositori Spine Runtimes. Runtime 4.x dan Spine Core dimuat dari UNPKG dengan versi yang cocok. Jika runtime gagal diunduh, periksa koneksi atau ekspor dengan versi Spine yang runtime-nya tersedia.

## Memuat aset

Pilih skeleton `.json` atau `.skel`, atlas `.atlas` atau `.atlas.txt`, dan semua gambar tekstur yang dirujuk atlas. Berkas diproses di browser dan tidak diunggah ke server.

Viewer menampilkan skin, durasi animasi, kontrol Play/Pause, pilihan loop playback, dan premultiplied alpha.
