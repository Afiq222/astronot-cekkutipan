# astronot-cekkutipan 🚀🔍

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

---

## 🚀 Seri astronot

| Skill | Buat apa |
|---|---|
| [astronot-nulis](https://github.com/Afiq222/astronot-nulis) | Nulis dan revisi naskah per versi, ditelaah dua "penelaah" |
| [astronot-cekkutipan](https://github.com/Afiq222/astronot-cekkutipan) | Cek kutipan terhadap PDF sumber, stabilo buktinya |
| [astronot-nyaripaper](https://github.com/Afiq222/astronot-nyaripaper) | Nyari dan nyatet pencarian literatur secara sistematis |
| [astronot-latiansidang](https://github.com/Afiq222/astronot-latiansidang) | Latian sidang bareng Claude sebagai dosen penguji |
| [astronot-beresinfolder](https://github.com/Afiq222/astronot-beresinfolder) | Beresin folder TA tanpa ngehapus apa pun |

## Lisensi

MIT. Bebas dipakai, diubah, dan dibagikan; lihat berkas `LICENSE`.
