# Odoo 19 Accounting

Dokumen ini merapikan catatan belajar tentang konsep Accounting di Odoo 19. Fokusnya adalah memahami istilah, alur transaksi, laporan keuangan, dan cara membaca data akuntansi dari sudut pandang operasional bisnis.

## 1. Faktur Di Odoo Adalah Invoice

Di Odoo, faktur berarti invoice. Faktur adalah dokumen tagihan kepada pelanggan.

Alur sederhana:

```text
Quotation -> Sales Order -> Delivery / Service selesai -> Customer Invoice -> Payment -> Reconciliation
```

Pemahaman penting:

| Dokumen | Fungsi |
| --- | --- |
| Sales Order | Bukti pesanan. |
| Invoice / Faktur | Bukti tagihan. |
| Payment | Bukti pembayaran. |

## 2. Customer Invoice Dan Vendor Bill Berbeda

Odoo membedakan tagihan yang dikirim ke customer dan tagihan yang diterima dari vendor.

| Istilah | Arti |
| --- | --- |
| Customer Invoice | Tagihan yang dikirim perusahaan ke pelanggan. |
| Vendor Bill | Tagihan dari supplier/vendor ke perusahaan. |
| Credit Note | Pengurang atau koreksi invoice customer. |
| Refund | Pengembalian atau koreksi nilai transaksi. |

Jika perusahaan menagih pelanggan, gunakan **Customer Invoice**. Jika perusahaan menerima tagihan dari vendor, gunakan **Vendor Bill**.

## 3. Odoo Memakai Double-entry Bookkeeping

Odoo memakai sistem double-entry accounting. Setiap transaksi harus memiliki dua sisi:

- Debit
- Credit

Total debit harus selalu sama dengan total credit.

Contoh saat membuat invoice customer:

| Debit | Credit |
| --- | --- |
| Piutang Usaha | Pendapatan |

Contoh saat customer membayar:

| Debit | Credit |
| --- | --- |
| Bank | Piutang Usaha |

Setiap transaksi di Odoo tidak berdiri sendiri. Selalu ada akun lawan agar laporan tetap balance.

## 4. Posted Tidak Sama Dengan Sudah Dibayar

Di Odoo, status **Posted** berarti dokumen sudah divalidasi dan sudah masuk jurnal akuntansi. Posted bukan berarti sudah dibayar.

| Status / Aksi | Arti |
| --- | --- |
| Draft | Belum masuk pembukuan. |
| Posted | Sudah valid dan masuk jurnal. |
| Sent | Sudah dikirim ke customer. |
| Not Paid | Belum dibayar. |
| In Payment | Ada pembayaran, tetapi masih menunggu pencocokan. |
| Paid | Sudah lunas dan sudah cocok/reconciled. |

Kesimpulan:

- Posted = sah secara akuntansi.
- Sent = sudah dikirim atau ditagihkan ke customer.
- Paid = sudah dibayar dan direkonsiliasi.

## 5. Balance Sheet Adalah Posisi Keuangan Pada Satu Tanggal

Balance Sheet atau Neraca adalah laporan posisi keuangan perusahaan pada tanggal tertentu.

Contoh:

```text
Balance Sheet per 31 Maret 2026
```

Artinya laporan tersebut menunjukkan posisi perusahaan pada tanggal 31 Maret 2026.

Balance Sheet berisi:

- Aset
- Utang / kewajiban
- Ekuitas / modal

Rumus dasar:

```text
Aset = Utang + Ekuitas
```

## 6. Profit And Loss Adalah Laporan Performa Selama Periode

Profit and Loss atau Laba Rugi menunjukkan performa bisnis selama periode tertentu.

Contoh:

```text
Profit and Loss 1 Januari - 31 Maret 2026
```

Artinya laporan ini menunjukkan pendapatan, beban, dan laba selama Q1.

| Laporan | Menjawab |
| --- | --- |
| Balance Sheet | Perusahaan punya aset, utang, dan modal berapa pada tanggal tertentu? |
| Profit and Loss | Perusahaan untung atau rugi berapa selama periode tertentu? |

Analogi:

- Balance Sheet = foto kondisi perusahaan.
- Profit and Loss = video perjalanan bisnis selama periode tertentu.

## 7. Balance Sheet Tetap Bisa Dipakai Untuk Q1

Balance Sheet bisa dipakai untuk Kuartal 1, tetapi cara bacanya adalah posisi perusahaan pada akhir Q1.

Contoh:

```text
Balance Sheet per 31 Maret 2026
```

Itu bukan laporan aktivitas selama Q1, tetapi posisi keuangan perusahaan di akhir Q1. Untuk melihat performa selama Q1, gunakan Profit and Loss.

## 8. Balance Sheet Dipakai CEO Untuk Melihat Kesehatan Perusahaan

Balance Sheet membantu CEO melihat apakah perusahaan sehat atau rapuh.

Hal yang dicek CEO dari Balance Sheet:

- Cash perusahaan cukup atau tidak.
- Piutang terlalu besar atau tidak.
- Utang aman atau berbahaya.
- Inventory produktif atau menumpuk.
- Aset perusahaan benar-benar berguna atau tidak.
- Ekuitas naik atau turun.

Kesimpulan:

- Profit and Loss menunjukkan perusahaan untung atau rugi.
- Balance Sheet menunjukkan perusahaan kuat atau rapuh.

## 9. Laba Tidak Sama Dengan Cash

Perusahaan bisa terlihat laba, tetapi cash sedikit.

Contoh:

| Komponen | Nilai |
| --- | ---: |
| Laba Q1 | Rp500.000.000 |
| Cash di bank | Rp30.000.000 |
| Piutang pelanggan | Rp800.000.000 |

Artinya perusahaan untung secara laporan, tetapi uangnya belum tentu sudah masuk ke bank.

Sebagian laba bisa masih berbentuk:

- Piutang
- Inventory
- Aset lain

Kesimpulan:

- Laba tidak sama dengan cash.
- Piutang tidak sama dengan uang yang sudah aman.

## 10. Piutang Adalah Tagihan Customer Yang Belum Dibayar

Piutang muncul ketika perusahaan sudah membuat invoice, tetapi customer belum membayar.

Contoh:

```text
Invoice ke customer: Rp100.000.000
Customer belum bayar
```

Maka di laporan muncul:

```text
Piutang Usaha Rp100.000.000
```

Piutang adalah aset karena secara teori itu adalah hak perusahaan untuk menerima uang. Namun, piutang tetap memiliki risiko karena bisa sulit ditagih.

## 11. Aged Receivable Dipakai Untuk Melihat Umur Piutang

Aged Receivable adalah laporan umur piutang customer.

Fungsinya:

- Melihat customer mana yang belum bayar.
- Melihat berapa lama invoice terlambat dibayar.
- Melihat piutang yang masih aman atau mulai berisiko.

Contoh kategori:

- Belum jatuh tempo.
- 1-30 hari terlambat.
- 31-60 hari terlambat.
- 61-90 hari terlambat.
- Lebih dari 90 hari terlambat.

Piutang Rp1 miliar yang baru 7 hari berbeda dengan piutang Rp1 miliar yang sudah 180 hari. Semakin tua piutang, semakin besar risiko tidak tertagih.

## 12. Partner Ledger Adalah Buku Riwayat Transaksi Partner

Partner Ledger adalah laporan detail transaksi per partner.

Partner bisa berupa:

- Customer
- Vendor

Partner Ledger menjawab:

- Customer ini punya invoice apa saja?
- Sudah bayar berapa?
- Masih sisa berapa?
- Ada credit note atau koreksi apa?

Contoh isi Partner Ledger:

- Invoice
- Payment
- Credit Note
- Journal Entry
- Saldo akhir

Partner Ledger seperti buku rekening khusus untuk satu customer atau vendor.

## 13. Customer Statement Adalah Ringkasan Saldo Customer

Customer Statement adalah laporan yang bisa diberikan ke customer untuk menunjukkan posisi tagihannya.

Isinya biasanya:

- Invoice customer
- Credit note
- Payment
- Saldo akhir

Fungsinya:

- Memberi tahu customer tagihan mana yang masih terbuka.
- Memberi ringkasan transaksi.
- Menjadi dokumen pendukung penagihan.

Di Odoo 19, Customer Statement bisa dibuka dari beberapa tempat:

- Aged Receivable -> tombol Statement.
- Customer -> tombol Due -> ubah report ke Customer Statement.
- Partner Ledger / Report selector -> Customer Statement.

## 14. Follow-up Report Berbeda Dari Customer Statement

Follow-up Report dipakai untuk menagih customer yang punya invoice due atau overdue.

| Laporan | Fungsi |
| --- | --- |
| Customer Statement | Ringkasan posisi akun customer. |
| Follow-up Report | Alat bantu penagihan invoice due/overdue. |
| Partner Ledger | Detail mutasi transaksi partner. |
| Aged Receivable | Analisis umur piutang. |

Pemahaman penting:

- Customer Statement = informasi saldo.
- Follow-up Report = alat untuk follow-up pembayaran.

## 15. Angka Minus Merah Di Aged Receivable/Partner Ledger Bukan Otomatis Rugi

Di screenshot Odoo, angka merah minus seperti `$ -11,750` atau `$ -20,000` bukan otomatis berarti rugi.

Dalam konteks receivable, angka minus bisa berarti:

- Credit Note
- Payment
- Refund
- Koreksi invoice
- Pengurang piutang

Contoh:

| Transaksi | Nilai |
| --- | ---: |
| Invoice customer | $31,750 |
| Credit Note 1 | -$11,750 |
| Credit Note 2 | -$20,000 |
| Saldo akhir | $0 |

Artinya tagihan customer sudah tertutup oleh credit note.

## 16. RINV Adalah Customer Credit Note

Di Odoo, dokumen seperti `RINV/2026/00001` adalah Customer Credit Note.

Credit Note berfungsi untuk mengurangi tagihan customer.

Contoh:

| Transaksi | Nilai |
| --- | ---: |
| Invoice awal | $31,750 |
| Credit Note | $11,750 |
| Sisa tagihan | $20,000 |

Jika total credit note sama dengan invoice, maka saldo customer bisa menjadi nol.

## 17. Outstanding Debits Artinya Ada Invoice/Debit Terbuka Yang Bisa Dicocokkan

Ketika muncul pesan:

```text
You have outstanding debits listed below for this customer.
```

Artinya Odoo menemukan ada debit terbuka milik customer tersebut, biasanya invoice yang masih bisa dicocokkan dengan credit note/payment.

Jika sedang membuka Credit Note lalu muncul invoice di outstanding debits, Odoo menawarkan untuk mencocokkan credit note tersebut dengan invoice customer.

## 18. Inventory Produktif Adalah Stok Yang Cepat Bergerak

Inventory besar belum tentu sehat. Inventory produktif adalah stok yang cepat berubah menjadi:

- Penjualan
- Piutang
- Cash
- Laba

Contoh stok produktif:

- Barang cepat laku.
- Bahan baku yang segera dipakai produksi.
- Barang jadi yang demand-nya tinggi.
- Spare part penting untuk operasional.

Stok tidak produktif:

- Barang lama tidak bergerak.
- Barang rusak.
- Barang expired.
- Barang ketinggalan model.
- Barang susah dijual.

Kesimpulan:

- Inventory besar tidak selalu bagus.
- Inventory yang bagus adalah inventory yang bergerak.

## 19. Cara Cek Inventory Cepat Berubah Jadi Uang

Beberapa indikator yang bisa dipakai:

- Inventory Turnover
- Days Inventory
- Slow Moving Stock
- Dead Stock
- Riwayat penjualan per produk
- Stok yang tidak bergerak lebih dari 90 hari

Pertanyaan CEO untuk inventory:

- Barang mana yang paling cepat laku?
- Barang mana yang lama diam?
- Berapa stok yang harus didiskon?
- Berapa stok yang mungkin sudah tidak bernilai?

## 20. Ekuitas Adalah Kekayaan Bersih Pemilik Di Perusahaan

Ekuitas adalah hak pemilik atas perusahaan setelah semua utang dikurangi.

Rumus:

```text
Ekuitas = Aset - Utang
```

Contoh:

| Komponen | Nilai |
| --- | ---: |
| Aset perusahaan | Rp1.000.000.000 |
| Utang perusahaan | Rp400.000.000 |
| Ekuitas | Rp600.000.000 |

Artinya kekayaan bersih perusahaan adalah Rp600 juta.

## 21. Contoh Akun Ekuitas

Ekuitas bisa terdiri dari:

- Modal disetor
- Laba ditahan
- Laba tahun berjalan
- Tambahan modal pemilik
- Prive / pengambilan pemilik
- Dividen
- Akumulasi rugi

Jika perusahaan laba, ekuitas naik. Jika perusahaan rugi atau pemilik mengambil uang, ekuitas turun.

## 22. Modal Pemilik Bukan Otomatis Utang Perusahaan

Jika pemilik memasukkan uang ke perusahaan, pencatatannya harus jelas.

Ada dua kemungkinan:

| Perlakuan | Jurnal | Dampak |
| --- | --- | --- |
| Sebagai modal | Debit: Bank, Credit: Modal Pemilik | Masuk ke ekuitas. |
| Sebagai pinjaman pemilik | Debit: Bank, Credit: Utang kepada Pemilik | Masuk ke liabilities/utang. |

Jika dicatat sebagai modal, perusahaan tidak memperlakukannya seperti utang biasa. Jika dicatat sebagai pinjaman pemilik, perusahaan punya kewajiban mengembalikannya.

Kesimpulan: uang dari pemilik bisa menjadi modal atau utang, tergantung dicatat sebagai apa sejak awal.

## 23. Laba Ditahan Adalah Laba Yang Tidak Dibagikan

Laba ditahan berarti laba yang tetap disimpan di perusahaan.

Contoh:

| Komponen | Nilai |
| --- | ---: |
| Laba bersih tahun ini | Rp600.000.000 |
| Dibagikan ke pemilik | Rp100.000.000 |
| Ditahan di perusahaan | Rp500.000.000 |

Maka Rp500 juta menjadi laba ditahan.

Laba ditahan dipakai untuk:

- Modal kerja
- Ekspansi
- Bayar kewajiban
- Cadangan cash
- Investasi bisnis

## 24. Gaji Dan Dividen Berbeda

Gaji adalah bayaran karena seseorang bekerja di perusahaan. Dividen adalah pembagian laba karena seseorang memiliki saham/kepemilikan.

| Hal | Gaji | Dividen |
| --- | --- | --- |
| Dasar | Bekerja | Memiliki perusahaan/saham |
| Masuk P&L | Ya, sebagai beban | Tidak sebagai beban operasional |
| Diterima oleh | Karyawan/direktur | Pemilik/pemegang saham |
| Waktu | Bisa bulanan | Biasanya setelah laba diketahui |

Owner yang bekerja bisa menerima gaji. Owner sebagai pemilik juga bisa menerima dividen jika perusahaan membagikan laba.

## 25. Karyawan Tidak Otomatis Mendapat Dividen

Karyawan seperti OB, staf, manager, atau karyawan biasa tidak otomatis mendapat dividen.

Mereka mendapat:

- Gaji
- Tunjangan
- THR
- Bonus
- Komisi
- Insentif
- Profit sharing jika ada kebijakan perusahaan

Karyawan hanya mendapat dividen jika mereka juga pemegang saham atau pemilik.

## 26. Laba Bisa Diambil Pemilik Melalui Beberapa Cara

Cara pemilik mengambil uang dari perusahaan:

- Gaji
- Dividen
- Prive / owner drawing
- Pengembalian pinjaman pemilik
- Reimbursement

Pencatatannya harus jelas.

Pemahaman penting:

- Ambil uang sebagai gaji berbeda dari ambil uang sebagai dividen.
- Ambil uang sebagai dividen berbeda dari pengembalian pinjaman owner.

## 27. Tidak Ada Persentase Tetap Untuk Pembagian Laba

Tidak ada aturan umum bahwa laba harus dibagi sekian persen.

Keputusan pembagian laba tergantung:

- Cash tersedia
- Utang jatuh tempo
- Pajak
- Kebutuhan modal kerja
- Rencana ekspansi
- Piutang bisa ditagih atau tidak
- Kondisi bisnis ke depan

Contoh:

| Komponen | Nilai |
| --- | ---: |
| Laba | Rp600.000.000 |
| Dividen | Rp100.000.000 |

Secara persentase:

```text
100 juta / 600 juta = 16,7%
```

Itu belum tentu besar. Aman atau tidaknya tergantung cash perusahaan. Jika cash tipis, pembagian Rp100 juta bisa berbahaya. Jika cash kuat, utang aman, dan operasional cukup, pembagian itu bisa saja wajar.

## 28. Laba Menambah Ekuitas, Tapi Aset Juga Bisa Ikut Bertambah

Jika perusahaan laba, ekuitas bertambah. Namun, laba biasanya muncul dari transaksi yang juga memengaruhi aset.

Contoh:

```text
Invoice customer Rp1.000.000.000
Biaya Rp500.000.000
Laba Rp500.000.000
```

Jika invoice belum dibayar:

- Piutang naik Rp1.000.000.000.
- Laba naik Rp500.000.000.
- Ekuitas naik Rp500.000.000.

Piutang adalah aset. Laba adalah penambah ekuitas.

Kesimpulan:

- Piutang masuk aset, bukan ekuitas.
- Laba menambah ekuitas.
- Aset dan ekuitas bisa sama-sama berubah karena transaksi yang sama.

## 29. Piutang Yang Sulit Ditagih Jangan Langsung Diikhlaskan

Jika customer sulit bayar, langkahnya bukan langsung menghapus piutang.

Urutan yang lebih rapi:

1. Cek dokumen kontrak/PO/SPK.
2. Cek BAST atau bukti serah terima.
3. Kirim invoice dan customer statement.
4. Follow-up resmi.
5. Negosiasi termin/cicilan.
6. Stop layanan berikutnya jika memungkinkan.
7. Somasi/legal notice jika nominal besar.
8. Pertimbangkan write-off jika benar-benar tidak tertagih.

Jika piutang benar-benar tidak tertagih, bisa masuk kategori:

- Bad debt
- Piutang ragu-ragu
- Write-off

## 30. Dividen Saham IPO Tidak Pasti

Jika membeli saham perusahaan IPO, dividen tidak otomatis pasti setiap tahun.

Dividen tergantung:

- Perusahaan laba atau tidak.
- Cash tersedia atau tidak.
- Kebijakan dividen.
- Kebutuhan ekspansi.
- Keputusan RUPS.
- Kondisi utang perusahaan.

Saham memberi hak atas potensi dividen, bukan jaminan dividen.

Kesimpulan:

- Dividen saham tidak fixed.
- Tidak pasti setiap tahun.
- Bisa ada, bisa tidak.
