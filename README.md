# Matt Pocock — Super Board

Peta belajar interaktif berbahasa Indonesia, khusus 27 skill pada katalog utama Matt Pocock **v1.3.2** (snapshot penelitian 9 Desember 2026). Tidak menjalankan agent atau skill; ini alat navigasi pembelajaran.

## Buka board
- [Skill map](skill-map/index.html) — file HTML self-contained, tanpa build atau CDN.
- [GitHub Pages (setelah diaktifkan)](https://sultanviqor.github.io/super-board/skill-map/#view=ask-matt&node=to-spec)

Unduh `skill-map/index.html` lalu buka langsung di browser, atau jalankan `python -m http.server 8000` dari root repo dan buka `http://localhost:8000/skill-map/`.

### Publikasikan GitHub Pages
1. Buka [Settings → Pages](https://github.com/sultanviqor/super-board/settings/pages).
2. Pilih **Deploy from a branch**.
3. Pilih branch **main**, folder **/ (root)**, lalu Save.
4. Setelah deployment sukses, buka URL GitHub Pages di atas.

## Navigasi
- 27 node, 36 hubungan, 14 views (termasuk Ask Matt, semua skill, 6 kategori, 6 alur situasional lainnya).
- Klik node untuk What it is, When to use, How it works, When NOT to use, input, expected output, contoh prompt, expected sequence, relasi dan link SKILL.md.
- Cari skill berdasarkan nama atau situasi; drag kanvas, zoom, fit, fokus node, filter relasi; tema terang/gelap.
- URL hash mendukung deep link, misalnya `#view=ask-matt&node=to-spec`.

## Batasan dan sumber
- [Source of truth: Matt Pocock skills v1.3.2](https://github.com/mattpocock/skills/tree/v1.3.2), [AI Hero](https://www.aihero.dev/skills).
- 27 skill engineering/productivity dari katalog utama; folder misc dan in-progress di luar lingkup.
- Contoh kupon/checkout dan sequence adalah ilustrasi pedagogis; bukan transkrip verbatim, log nyata, atau janji output deterministik. Sebagian transkrip video penelitian tidak tersedia.
- Hubungan alur/opsi adalah panduan penggunaan bersyarat; garis panggilan menandai dependency skill. Tidak semua langkah wajib. Tidak ada aturan jumlah tiket khusus EricTechPro.
- Desain terinspirasi [EricTechPro super-board](https://github.com/erictechpro/super-board) (MIT); implementasi web dibuat mandiri, tidak memasukkan skill/lane eksternal dari repo tersebut.
- Snapshot dibekukan untuk menghindari skill hell. Update hanya jika ada kebutuhan nyata.

## Pemeriksaan
Data telah diperiksa untuk 27 ID unik, field lengkap, minimal 4 langkah contoh per skill, dan validitas endpoint edge/view. Sintaks JavaScript telah diparse. Uji visual browser dan deployment Pages belum diverifikasi.
