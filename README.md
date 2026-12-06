# GoodPickDaily Content Engine v1.2

Sistem produksi carousel TikTok affiliate @goodpickdaily.id: 1 opening + 3 outfit + 1 closing.

## Aktivasi chat baru

Hubungkan GitHub dan pastikan repo ini dapat diakses. Kirim:

> GPD::WAKEUP — baca https://github.com/dimaskurniawan-dev/affiliate/blob/main/AGENTS.md MASTER_PROMPT.md, dan PRODUCTION_REFERENCES.md, lalu tampilkan GoodPickDaily Content Builder interaktif.

Kode singkat bukan password atau pemicu global. Chat baru harus dapat menemukan dan membaca repo; jika gagal, sertakan URL atau unggah file. Tampilan form bergantung pada kemampuan chat.

## Isi
- [AGENTS.md](AGENTS.md): instruksi aktivasi dan kontrak builder.
- [MASTER_PROMPT.md](MASTER_PROMPT.md): aturan visual dan prompt per slide.
- [references/README.md](references/README.md): deskripsi desain dan daftar referensi.
- [index.html](index.html): builder HTML mandiri, buka file secara lokal di browser. Tidak memerlukan server, API atau akun tambahan.
- [WORKFLOW.md](WORKFLOW.md): alur produksi dan checklist.

Gunakan foto produk asli sebagai referensi. Jangan mengarang spesifikasi/harga. Aktifkan pengungkapan AI dan affiliate yang relevan saat posting. Jangan menyimpan token, password atau informasi pribadi di repo.

Repo awalnya public; ubah menjadi private jika ingin melindungi workflow. Jangan gunakan kode aktivasi sebagai pengaman.

## Mode ide sebelum produksi

> GPD::IDEAS — baca CREATIVE_DIRECTOR.md dan MASTER_PROMPT.md di repo dimaskurniawan-dev/affiliate. Bantu gw bikin ide outfit dan isi brief.

[CREATIVE_DIRECTOR.md](CREATIVE_DIRECTOR.md) memuat aturan brainstorming tema, hook, setting visual, pengenalan pakaian berdasarkan foto, headline dan format isian. Kirim tema atau foto produk; lanjutkan ke GPD::WAKEUP setelah brief siap. Kedua mode bisa dipakai dalam satu chat. Jangan menganggap form di chat lain otomatis terisi.

## v1.2 — Wajib lampiran gambar saat produksi
[PRODUCTION_REFERENCES.md](PRODUCTION_REFERENCES.md) mengatur daftar upload/paste sebelum setiap prompt. Semua slide memakai tiga referensi desain: opening.webp, reveal.webp, closing.webp. Setiap reveal wajib memakai foto asli atasan dan bawahan yang sesuai outfit. Saat menyalin prompt ke chat generator lain, lampirkan gambar sebenarnya lagi. Jangan mengandalkan nama produk saja atau link repo. Jika foto produk belum ada, siapkan prompt tetapi jangan generate gambar reveal. Builder web menampilkan daftar lampiran; tidak mengunggah foto otomatis.
