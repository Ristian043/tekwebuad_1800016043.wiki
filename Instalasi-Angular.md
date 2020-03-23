# langkah-langkah pengerjaan:
## 1. kita install Angular ke dalam os kita dengan cara ketik:"npm install -g @angular/cli"pada command prompt[cmd]
![Capture](https://user-images.githubusercontent.com/62328072/77346969-ad04fb80-6d69-11ea-856e-d880cf2a1248.JPG)
## 2. setelah terinstall Angularnya kita buat project baru pada local drive komputer kita dengan cara:
### ketik cd\ lalu d: (karena saya simpan di drive d) 
### kemudian saat berada di d baru ketik "ng new tekweb1800016043" tekweb1800016043 merupakan nama dari project
### setelah itu tekan enter kemudian muncul pertanyaan menggunakan routing atau nafigasi
### kita pilih yes dan ada pilihan berbagai macam format, kita akan menggunakan css tunggu instalasi selesai
![Capture1](https://user-images.githubusercontent.com/62328072/77347181-0836ee00-6d6a-11ea-87ab-0a251067e709.JPG)
## 3. setelah terbentuk new project dengan nama tekweb1800016043 kita masuk ke foldernya dengan cara ketik "cd tekweb1800016043
![Capture2](https://user-images.githubusercontent.com/62328072/77347376-551ac480-6d6a-11ea-8b29-7cbfdbdd220d.JPG)
## 4. kemudian kita jalankan aplikasinya dengan ketik"ng serve" kemudian ketik yes tunggu sampai proses compile selesai
## 5. setelah itu cari link localhostnya di windows saya ada di bagian bawah dengan alamat http://localhost:4200/
![Capture3](https://user-images.githubusercontent.com/62328072/77347584-a4f98b80-6d6a-11ea-9d62-331a3d34a3e4.JPG)
## 6. kita buka folder app di aplikasi sublime text portable yang telah didownload atau bisa juga dengan aplikasi sejenis lainnya
## 7. nah untuk tugas nomor 2 kita buat file baru di dalam folder app dengan nama "halaman-utama.html" kemudian ketikkan isinya seperti perintah di classroom kemudian save
![Capture](https://user-images.githubusercontent.com/62328072/77347783-f43fbc00-6d6a-11ea-8dc2-5ce1c3191d8c.JPG)
## 8. untuk melihat hasilnya dapat diterapkan kita ubah isi file app.componen.ts pada bagian tamplate dari"app.component.html" ke"halaman-utama.html"lalu save.
![Capture](https://user-images.githubusercontent.com/62328072/77347916-29e4a500-6d6b-11ea-8b4a-51d23da6f426.JPG)
## 9. dan selanjutnya kita unggah project yang telah kita buat ke repositori github dengan cara:
### klik kanan folder project tekweb1800016043 pilih gitbash here
![Untitled](https://user-images.githubusercontent.com/62328072/77348316-d161d780-6d6b-11ea-8d50-d33277667ce0.jpg)
### lalu ketik "git init" untuk menginisialisasi
![Capture](https://user-images.githubusercontent.com/62328072/77348516-2998d980-6d6c-11ea-86d5-e2b9ed0720b5.JPG)
### setelah itu kita lihat statusnya dengan ketik"git status", ternyata ada 3 file yang belum termasuk(angular.json,src/app/app.component.ts,dan src/app/halaman-utama.html)
### kita tambahkan semua dengan ketik "git add ." kemudian lihat kembali dengan git status
![Capture](https://user-images.githubusercontent.com/62328072/77348668-6fee3880-6d6c-11ea-9464-f1ce3065a05c.JPG)
### kemudian "git commit -m 'project pertama' "untuk menambah pesan/massage
![Capture](https://user-images.githubusercontent.com/62328072/77348845-bcd20f00-6d6c-11ea-846a-b567b01a439d.JPG)
### lalu ketik "git remote add origin https://github.com/Ristian043/tekwebuad_1800016043.git"
![Capture](https://user-images.githubusercontent.com/62328072/77348989-edb24400-6d6c-11ea-93b8-f17610b876c6.JPG)
### terakhir ketik "git push -u origin master"