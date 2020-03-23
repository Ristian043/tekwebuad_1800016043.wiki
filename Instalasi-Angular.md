# langkah-langkah pengerjaan:
## 1. kita install Angular ke dalam os kita dengan cara ketik:"npm install -g @angular/cli"pada command prompt[cmd]
## 2. setelah terinstall Angularnya kita buat project baru pada local drive komputer kita dengan cara:
### ketik cd\ lalu d: (karena saya simpan di drive d) 
### kemudian saat berada di d baru ketik "ng new tekweb1800016043" tekweb1800016043 merupakan nama dari project
### setelah itu tekan enter kemudian muncul pertanyaan menggunakan routing atau nafigasi
### kita pilih yes dan ada pilihan berbagai macam format, kita akan menggunakan css tunggu instalasi selesai
## 3. setelah terbentuk new project dengan nama tekweb1800016043 kita masuk ke foldernya dengan cara ketik "cd tekweb1800016043
## 4. kemudian kita jalankan aplikasinya dengan ketik"ng serve" kemudian ketik yes tunggu sampai proses compile selesai
## 5. setelah itu cari link localhostnya di windows saya ada di bagian bawah dengan alamat http://localhost:4200/
## 6. kita buka folder app di aplikasi sublime text portable yang telah didownload atau bisa juga dengan aplikasi sejenis lainnya
## 7. nah untuk tugas nomor 2 kita buat file baru di dalam folder app dengan nama "halaman-utama.html" kemudian ketikkan isinya seperti perintah di classroom kemudian save
## 8. untuk melihat hasilnya dapat diterapkan kita ubah isi file app.componen.ts pada bagian tamplate dari"app.component.html" ke"halaman-utama.html"lalu save.
## 9. dan selanjutnya kita unggah project yang telah kita buat ke repositori github dengan cara:
### klik kanan folder project tekweb1800016043 pilih gitbash here
### lalu ketik "git init" untuk menginisialisasi
### setelah itu kita lihat statusnya dengan ketik"git status", ternyata ada 3 file yang belum termasuk(angular.json,src/app/app.component.ts,dan src/app/halaman-utama.html)
### kita tambahkan semua dengan ketik "git add ." kemudian lihat kembali dengan git status
### kemudian "git commit -m 'project pertama' "untuk menambah pesan/massage
### lalu ketik "git remote add origin https://github.com/Ristian043/tekwebuad_1800016043.git"
### terakhir ketik "git push -u origin master"