# astronot-cekkutipan 🚀🔍

> 📦 Bagian dari kumpulan [**astronot**](https://github.com/Afiq222/astronot): 5 skill Claude Code buat pejuang skripsi, TA, dan tesis.

Skill [Claude Code](https://docs.claude.com/en/docs/claude-code) buat **ngecek apakah kalimat bersitasi di naskahmu beneran didukung PDF sumbernya**, di halaman yang kamu sebut, terus nyetabilo kalimat sumbernya di salinan PDF biar kamu bisa lihat buktinya sendiri.

## Buat apa?

- Dosen bilang "baca paper-nya manual, AI sering salah", dan kamu mau buktiin kutipanmu aman.
- Kamu dulu nulis pakai bantuan AI dan takut ada angka atau klaim yang dikarang.
- Mau siap-siap sebelum sidang: penguji suka nanya "rujukan [12] beneran ngomong begitu? Halaman berapa?"
- Naskah udah direvisi dan mau mastiin revisinya nggak ngerusak kutipan lama.

## Cara kerjanya

1. **Daftar klaim.** Claude ngumpulin tiap kalimat bersitasi, nomor/kunci rujukannya, dan halaman yang disebut. Sitasi ganda dipecah satu-satu.
2. **Petakan ke PDF.** Tiap rujukan dicocokkan ke berkas PDF di folder rujukanmu. Yang nggak ada PDF-nya (web, buku cetak) ditandai *TANPA PDF*, nggak ditebak.
3. **Baca sumbernya** pakai pymupdf, mulai dari halaman yang disebut. Kalau nggak ketemu, dicari di seluruh PDF pakai minimal tiga kata kunci berbeda sebelum boleh bilang "nggak ada".
4. **Kasih status** dengan bukti kutipan dari sumbernya:

   | Status | Artinya |
   |---|---|
   | 🟢 COCOK | Sumber ngomong hal yang sama |
   | 🟡 SEBAGIAN | Cuma sebagian, atau naskah melebihkan |
   | 🟠 HALAMAN SALAH | Isinya ada, halamannya beda |
   | 🔴 TIDAK COCOK | Sumber bertentangan |
   | ⚪ TIDAK DITEMUKAN / TANPA PDF | Nggak ketemu, atau nggak ada berkasnya |

5. **Stabilo.** `stabilo_kutipan.py` nyetabilo kalimat sumber di **salinan** PDF (`*_CEK.pdf`) dengan warna sesuai status, plus catatan yang muncul kalau kursor diarahkan ke stabilo. PDF aslimu nggak disentuh.
6. **Laporan** `LAPORAN_CEK_KUTIPAN.md`: ringkasan per status, tabel per klaim (kalimat naskah, halaman disebut vs ditemukan, bukti, saran kalimat pengganti), dan daftar yang belum dicek.
7. **Versi revisi?** Claude cuma ngecek ulang kalimat yang berubah dan bawa status lama untuk yang sama persis, jadi nggak ngulang dari nol.

## Contoh ngobrol

- "Cek kutipan Bab 2 naskahku, PDF rujukannya di folder `REFERENSI/`."
- "Klaim di halaman 12 ini beneran ada di paper-nya?"
- "Cek daftar pustakaku, ada yang palsu atau DOI-nya salah nggak?"

## Isi repo

| Berkas | Isi |
|---|---|
| `SKILL.md` | Alur dan aturan pengecekan |
| `references/status_dan_laporan.md` | Arti tiap status dengan contoh, format `rencana.json`, templat laporan |
| `agents/pemeriksa-kutipan.md` | Subagen opsional biar pengecekan jalan terpisah/paralel |
| `scripts/stabilo_kutipan.py` | Stabilo kalimat sumber di salinan PDF |

## Pasang

```
git clone https://github.com/Afiq222/astronot-cekkutipan "$HOME/.claude/skills/astronot-cekkutipan"
pip install pymupdf
```

Uji skrip: `python scripts/stabilo_kutipan.py --uji`. Siapkan folder PDF rujukan dengan nama berkas diawali nomor [n] atau kunci sitasi biar gampang dipetakan.

## Batasan

- PDF hasil pindaian (gambar) atau yang teksnya rusak nggak bisa dibaca otomatis; dilaporkan untuk dicek manual.
- Nomor halaman cetak sering beda dengan nomor halaman PDF; laporan nyebut keduanya kalau perlu.
- Kalimat pengganti dari Claude itu saran. Tulis ulang pakai gayamu.

## 🌍 Pakai di luar Claude Code

Format skill ini (`SKILL.md` + `references/` + `scripts/`) adalah format **Agent Skills**, jadi nggak cuma jalan di Claude Code.

### claude.ai dan aplikasi Claude Desktop

1. Unduh repo ini: tombol **Code → Download ZIP**, atau zip folder hasil `git clone`. Pastikan di dalam zip ada satu folder yang berisi `SKILL.md`.
2. Buka **Settings → Capabilities → Skills** (nama menunya bisa sedikit beda tergantung versi aplikasi), aktifkan eksekusi kode kalau diminta, lalu **unggah zip-nya**.
3. Di percakapan baru, unggah berkas yang dibutuhkan, lalu ngobrol kayak biasa.

✅ Jalan. Unggah naskah **dan** PDF rujukan yang mau dicek (jumlah berkas per percakapan terbatas, jadi cek per bab). `stabilo_kutipan.py` jalan di sandbox Claude dan salinan PDF berstabilonya bisa diunduh.

### ChatGPT, Gemini, dan asisten AI lain

Mereka nggak membaca `SKILL.md` secara otomatis, tapi isinya tetap bisa dipakai:

1. Bikin asisten khusus (Custom GPT di ChatGPT, Gem di Gemini, atau fitur serupa).
2. Tempel isi `SKILL.md` (tanpa bagian `---` di paling atas) ke kolom instruksi.
3. Unggah berkas di folder `references/` sebagai berkas pengetahuan.

⚠️ Pengecekan kutipan jalan kalau kamu unggah naskah dan PDF-nya, tapi stabilo PDF otomatis belum tentu bisa. Unggah juga `scripts/stabilo_kutipan.py` kalau asistennya punya fitur menjalankan Python (misalnya analisis data di ChatGPT), lalu minta dia menjalankannya.

### Alat coding lain

Beberapa alat coding berbasis AI selain Claude Code sudah mulai mendukung format `SKILL.md` yang sama. Cek dokumentasi alatmu soal letak folder skill-nya, lalu salin folder ini ke sana.

---

## 🚀 Seri astronot

Semua skill ada di satu tempat: [**github.com/Afiq222/astronot**](https://github.com/Afiq222/astronot).

| Skill | Buat apa |
|---|---|
| [astronot-nulis](https://github.com/Afiq222/astronot-nulis) | Nulis dan revisi naskah per versi, ditelaah dua "penelaah" |
| [astronot-telaah](https://github.com/Afiq222/astronot-telaah) | Telaah naskah kayak dosen penguji dan telaah masukan dosen |
| [astronot-cekkutipan](https://github.com/Afiq222/astronot-cekkutipan) | Cek kutipan terhadap PDF sumber, stabilo buktinya |
| [astronot-nyaripaper](https://github.com/Afiq222/astronot-nyaripaper) | Nyari dan nyatet pencarian literatur secara sistematis |
| [astronot-bacapaper](https://github.com/Afiq222/astronot-bacapaper) | Catatan baca satu paper dengan nomor halaman |
| [astronot-bandingin](https://github.com/Afiq222/astronot-bandingin) | Tabel pembanding paper dan paragraf kebaruan yang aman |
| [astronot-padatkan](https://github.com/Afiq222/astronot-padatkan) | Mangkas naskah yang kelebihan halaman tanpa ngubah isi |
| [astronot-humanizer-id](https://github.com/Afiq222/astronot-humanizer-id) | Tulis ulang paragraf yang kerasa AI jadi natural |
| [astronot-protokol](https://github.com/Afiq222/astronot-protokol) | Protokol eksperimen: pembekuan aturan dan penandaan butir |
| [astronot-konteks](https://github.com/Afiq222/astronot-konteks) | Berkas konteks proyek biar sesi baru langsung nyambung |
| [astronot-rilis](https://github.com/Afiq222/astronot-rilis) | Terbitin skill/proyek ke GitHub dengan aman dan gampang ditemukan |
| [astronot-latiansidang](https://github.com/Afiq222/astronot-latiansidang) | Latian sidang bareng Claude sebagai dosen penguji |
| [astronot-beresinfolder](https://github.com/Afiq222/astronot-beresinfolder) | Beresin folder TA tanpa ngehapus apa pun |

## Lisensi

MIT. Bebas dipakai, diubah, dan dibagikan; lihat berkas `LICENSE`.
