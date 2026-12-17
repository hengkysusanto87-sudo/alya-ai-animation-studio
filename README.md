ALYA AI ANIMATION STUDIO — 3D Prototype 0.1
Isi paket
index.html — aplikasi browser 3D berbasis Three.js.
Model Alya voxel/chibi dibuat secara procedural dari geometri 3D; tidak memerlukan file model eksternal.
Kontrol kamera sentuh, tampak depan/samping/belakang, ekspresi, pose dasar, pencahayaan, latar, simpan PNG, dan simpan konfigurasi project JSON.
Cara mencoba di HP
Buka index.html melalui hosting HTTPS (misalnya Vercel). Three.js dimuat dari CDN sehingga perangkat perlu koneksi internet.
Deploy ke GitHub + Vercel
Unduh dan ekstrak ZIP.
Unggah index.html ke root repository GitHub.
Jika repository sudah punya index.html, buat salinan cadangan dahulu lalu ganti dengan file dari paket ini.
Pastikan index.html berada sejajar dengan folder api dan README.md.
Commit perubahan; Vercel akan melakukan deployment otomatis.
Repository yang pernah dipakai: alya-multispeaker-studio (project Vercel: alyaa-project).
Batas prototipe
Ini fondasi viewport 3D awal, bukan editor animasi profesional final. Model dibuat dari voxel primitives; ekspresi/pose masih dasar. Belum ada rig tulang penuh, keyframe timeline, lip-sync, export MP4, ataupun integrasi API suara. Endpoint suara yang sudah ada jangan dihapus; integrasi perlu disambungkan setelah struktur API yang aktif diperiksa.
