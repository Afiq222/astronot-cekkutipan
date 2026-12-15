---
name: astronot-cekkutipan
description: Ngecek apakah kalimat bersitasi di naskah (skripsi, TA, tesis, artikel) beneran didukung PDF sumbernya di halaman yang disebut, terus nyetabilo kalimat sumber di salinan PDF dan bikin laporan per klaim. Pakai kalau pengguna bilang "cek kutipanku", "sitasiku bener nggak", "cek daftar pustaka", "ini beneran ada di paper-nya?", "takut salah kutip", atau mau siap-siap sebelum dosen bilang "baca paper-nya manual, AI sering salah".
---

# astronot-cekkutipan 🚀🔍

AI (dan manusia) sering salah kutip: angkanya beda, halamannya meleset, atau paper-nya sebenarnya nggak ngomong begitu. Skill ini ngecek satu per satu terhadap PDF aslinya, lalu nyetabilo kalimat sumbernya biar kamu bisa lihat buktinya sendiri.

## Yang dibutuhkan

- Naskah (PDF, docx, Markdown, atau LaTeX) atau bagian yang mau dicek.
- Folder PDF rujukan, dan cara memetakan sitasi ke berkas (nama berkas diawali nomor [n] atau kunci sitasi, atau sebuah tabel peta). Kalau belum ada, bantu bikin peta dulu.
- `pip install pymupdf`.

## Alurnya

1. **Daftar klaim.** Ambil setiap kalimat bersitasi beserta nomor/kunci rujukan dan halaman yang disebut. Sitasi ganda ([2], [5]) dipecah jadi klaim terpisah.
2. **Petakan ke PDF.** Rujukan tanpa PDF (web, buku cetak, undang-undang) diberi status TANPA PDF. Jangan menebak isinya.
3. **Baca sumbernya** dengan pymupdf, mulai dari halaman yang disebut: `python -c "import fitz; d=fitz.open(r'<pdf>'); print(d[<hal-1>].get_text())"`. Ingat: nomor halaman cetak sering beda dengan nomor halaman PDF.
4. **Kalau nggak ketemu**, cari di seluruh PDF pakai minimal tiga kata kunci berbeda (istilah Inggris, sinonim, angka). Baru setelah itu boleh bilang "tidak ditemukan".
5. **Kasih status** (lihat `references/status_dan_laporan.md`): COCOK, SEBAGIAN, HALAMAN SALAH, TIDAK COCOK, TIDAK DITEMUKAN, TANPA PDF. Tiap status disertai kutipan pendek dari sumber dalam bahasa aslinya.
6. **Tandai masalah lain**: kutipan sekunder (paper yang cuma mengutip orang lain), *preprint* tanpa label, klaim "pertama/belum ada" yang nggak bisa dibuktikan satu sumber.
7. **Stabilo.** Susun `rencana.json` lalu jalankan `python scripts/stabilo_kutipan.py rencana.json <folder-hasil>`. PDF asli nggak diubah; yang distabilo salinannya (`*_CEK.pdf`). Hijau = cocok, kuning = sebagian, oranye = halaman salah, merah = tidak cocok. Cek `hasil_stabilo.json`; kalau potongan nggak ketemu, pakai potongan yang lebih pendek.
8. **Laporan** `LAPORAN_CEK_KUTIPAN.md` di folder hasil, pakai templat di `references/status_dan_laporan.md`.
9. **Ceritain ke pengguna** pakai bahasa santai: berapa yang cocok, mana yang perlu dibetulin dan gimana kalimat penggantinya, mana yang belum bisa dicek.

## Kalau naskahnya versi revisi

Bandingkan teks versi lama dan baru. Cek ulang cuma klaim yang teksnya berubah, dan bawa status lama untuk klaim yang sama persis. Sebutkan itu di laporan.

## Opsional: cek daftar pustaka

Kalau ada alat verifikasi rujukan (OpenAlex/Crossref/arXiv), cek apakah tiap entri nyata, metadatanya cocok (judul, penulis, tahun, venue, DOI), dan apakah *preprint* sudah punya versi terbit. Jangan ngarang DOI.

## Aturan main

- **Jangan ngubah naskah atau PDF asli.** Perbaikan ditulis sebagai saran.
- **Kutipan sumber disalin dari teks PDF**, bukan dari ingatan. Angka dicocokkan persis.
- **Jujur soal batas:** sebutkan bagian yang belum dicek dan PDF yang teksnya rusak (cek manual).
- Kalimat pengganti dari Claude itu bahan; ingetin pengguna buat nulis ulang pakai gayanya sendiri.
- Kalau klaimnya banyak, kerjakan per bab dan bilang bab mana yang belum.

## Isi skill

- `references/status_dan_laporan.md`: arti tiap status, contoh, dan templat laporan.
- `agents/pemeriksa-kutipan.md`: definisi subagen (opsional) biar pengecekan jalan terpisah dan paralel.
- `scripts/stabilo_kutipan.py`: stabilo kalimat sumber di salinan PDF (`--uji` untuk uji diri).
