# Buku Usaha

Alat sederhana untuk pemilik UMKM mengelola usaha: catat kas, lihat laba, hitung harga jual, pantau stok, dan catat utang/piutang.

## Cara menjalankan

1. Unduh `index.html`.
2. Buka file itu di browser (klik dua kali). Tidak perlu server atau internet.
3. Data tersimpan otomatis di browser perangkat tersebut (localStorage). Data tidak berpindah ke perangkat atau browser lain, dan akan hilang bila data situs/browser dihapus.

## Rencana

**File:** satu file `index.html` (HTML, CSS, dan JS di dalamnya), tanpa pustaka luar.

**Struktur data** (localStorage, kunci `bukuUsaha.v1`):

```js
{
  kas:   [{ id, t, tgl: "YYYY-MM-DD", jenis: "masuk"|"keluar", jumlah, ket, pribadi: bool }],
  harga: [{ id, nama, bahan, lain, jml, margin }],
  stok:  [{ id, nama, jml, satuan, min }],
  utang: [{ id, jenis: "piutang"|"utang", nama, jml, tempo: "YYYY-MM-DD"|"", lunas: bool }]
}
```

**Fitur (urut):**

| # | Fitur | Yang bisa dilakukan pengguna |
|---|---|---|
| 1 | Ringkasan | Melihat pemasukan, pengeluaran usaha, laba usaha bulan ini, uang yang diambil untuk pribadi, saldo kas, stok menipis, total utang dan piutang belum lunas. |
| 2 | Catat Kas | Menambah uang masuk/keluar (tanggal, jumlah, keterangan), menandai pengeluaran pribadi, menghapus transaksi. |
| 3 | Hitung Harga Jual | Mengisi biaya bahan, biaya lain, jumlah produk jadi, dan keuntungan (%); melihat modal per produk (HPP), harga jual, dan untung per produk; menyimpan dan menghapus perhitungan. |
| 4 | Stok Barang | Menambah barang (jumlah, satuan, batas minimum), menambah/mengurangi stok, melihat tanda "Stok menipis", menghapus barang. |
| 5 | Utang & Piutang | Mencatat piutang/utang (nama, jumlah, jatuh tempo), menandai lunas atau batal lunas, melihat tanda lewat jatuh tempo, menghapus catatan. |

**Rumus:** HPP = (biaya bahan + biaya lain) ÷ jumlah produk jadi. Harga jual = HPP × (1 + keuntungan ÷ 100). Laba usaha bulan ini = uang masuk − uang keluar yang bukan pribadi.

**Tidak masuk lingkup:** login/akun, server/database online, sinkron antar perangkat, pembayaran online, cetak/ekspor laporan, multi-bahasa, landing page/promosi.
