# Status klaim dan templat laporan

| Status | Artinya | Contoh |
|---|---|---|
| COCOK | Sumber menyatakan hal yang sama di halaman yang disebut | Naskah: "akurasi 85%"; sumber hlm. 4: "accuracy of 85%" |
| SEBAGIAN | Sumber cuma mendukung sebagian, naskah melebihkan/menyederhanakan, angka atau konteks beda, atau domainnya lain tapi tidak disebut | Naskah: "selalu gagal"; sumber: "failed in 3 of 10 runs" |
| HALAMAN SALAH | Isinya ada, tapi di halaman/bagian lain | Disebut hlm. 279, ternyata tabelnya di hlm. 280 |
| TIDAK COCOK | Sumber bertentangan dengan naskah | Naskah: "tidak merekam output"; sumber: "all commands and outputs are logged" |
| TIDAK DITEMUKAN | Sudah dicari dengan ≥3 kata kunci, tidak ada | |
| TANPA PDF | Tidak ada berkas untuk diperiksa | Halaman web, buku cetak |

## Format `rencana.json` untuk stabilo

```json
[
  {"pdf": "D:/TA/REFERENSI/12_McHugh2012.pdf", "halaman": 5,
   "potongan": "teks persis dari hasil ekstraksi, 8-30 kata",
   "status": "cocok", "catatan": "[12] klaim naskah: ...; alasan status"}
]
```

`status`: `cocok`, `sebagian`, `halaman_salah`, `tidak_cocok`. Klaim TIDAK DITEMUKAN dan TANPA PDF tidak distabilo. `halaman` = halaman PDF (mulai 1), boleh dikosongkan.

## Templat `LAPORAN_CEK_KUTIPAN.md`

```
# Laporan cek kutipan <naskah/bagian> (<tanggal>)

## Ringkasan
| Status | Jumlah |
|---|---|
| COCOK | 16 |
| SEBAGIAN | 1 |
| ... | |

## Rincian
| No | Kalimat naskah (potongan) | Rujukan | Hlm. disebut | Hlm. ditemukan | Status | Bukti dari sumber | Saran |
|---|---|---|---|---|---|---|---|

## PDF berstabilo
- <nama>_CEK.pdf (hlm. ...)

## Belum dicek
- <bagian, alasan>
```
