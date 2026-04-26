Program ini adalah simulasi antrian (queue) yang ditampilkan pakai tampilan visual.

-  bisa lihat bagaimana antrian bekerja di beberapa situasi nyata.

Bagian Utama

Di aplikasi ada:

Tombol pilih mode (printer, hot, rs, bfs, bandara)
Tombol:
Enqueue → tambah data
Dequeue → ambil data
Start → mulai jalan
Stop → berhenti
Reset → ulang dari awal
5 Simulasi (Penjelasan Paling Mudah)
1. Printer

Antrian biasa

Yang masuk dulu → keluar dulu
Contoh: antri print

Istilahnya: FIFO

2.  Hot Potato

Permainan oper-operan

Pemain berdiri melingkar
Giliran berpindah-pindah
Kadang ada yang keluar

Sampai tersisa 1 orang

3. Rumah Sakit (RS)

Antrian berdasarkan prioritas

Pasien darurat duluan
Walaupun datang belakangan

Jadi tidak urut waktu, tapi urutan pentingnya

4. BFS

Menjelajah titik (node)

Mulai dari A
Kunjungi tetangga dulu
Baru lanjut ke berikutnya

Dipakai buat cari jalur

5. Bandara

Antrian + pelayanan

Orang masuk antrian
Ada 2 loket
Loket melayani satu-satu

Kalau selesai → lanjut orang berikutnya

Cara Kerja Program
Program jalan terus (loop)
Setiap beberapa detik:
Gambar diperbarui
Antrian bisa berubah (acak)

Kesimpulan

Program ini ngajarin:
Cara kerja antrian
Bedanya:
antrian biasa
prioritas
banyak petugas
sistem jaringan
