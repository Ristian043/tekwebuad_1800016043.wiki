### [Mengingat kembali, minggu kemarin kita telah melakukan instalasi pada Angular untuk minggu ini kita akan membuat navigasi pada Angular yang telah kita install]
# Membuat halaman baru di Angular beserta navigasinya
![Capture](https://user-images.githubusercontent.com/62328072/77912471-d4ede500-72bc-11ea-98a6-e4cb02c5ac9c.JPG)
## Pertama kita jalankan Angularnya dengan cara buka CMD ketik cd/ => d: => cd tekweb1800016043 => ng serve. dan tunggu beberapa saat dan link "http://localhost:4200/" akan muncul(note: jangan tutup cmd, karena link tidak bisa digunakan bila cmd server mati, sebagai gantinya buka tab cmd yang baru)
![Capture](https://user-images.githubusercontent.com/62328072/77913016-c6ec9400-72bd-11ea-8534-381c6b18031f.JPG)
## dan ini belum saya ubah dari pertemuan selanjutnya sekarang kita buat file html baru bernana "halaman-baru" dan ketik seperti gambar dibawah ini:
![Capture](https://user-images.githubusercontent.com/62328072/77915942-85aab300-72c2-11ea-999f-fbf0d562e6af.JPG)
## kalau sudah selesai kita buka git bash
![Untitled](https://user-images.githubusercontent.com/62328072/77916474-521c5880-72c3-11ea-8bfb-54dcebccb43c.png)
## kemudian ketik "ng generate component pages/home --module=app --entryComponent=true" pada CLI COMMANDnya.
![Capture](https://user-images.githubusercontent.com/62328072/77917955-6b260900-72c5-11ea-9b75-8d6a1ac20f14.JPG)
![Capture](https://user-images.githubusercontent.com/62328072/77918304-e12a7000-72c5-11ea-884e-8cdd16000371.JPG)
## setelah "Home" dibuat kita route dengan mengetik seperti gambar dibawah ini(catatan: import home juga digunakan pada routing)
![Capture](https://user-images.githubusercontent.com/62328072/77919108-f6ec6500-72c6-11ea-8c2f-024b12f0f247.JPG)
![Capture](https://user-images.githubusercontent.com/62328072/77921221-b215fd80-72c9-11ea-9c09-c2a4e9543a28.JPG)
## selesai
## setelah selesai kita membuat halaman HOME, kita arahkan ke halaman baru dengan menambahkan routerLink="/home"
![Capture](https://user-images.githubusercontent.com/62328072/77923647-edfe9200-72cc-11ea-9cc1-fc18aabe4f2e.JPG)
## jadi saat link HOME di klik maka akan menuju halaman baru tersebut
## selanjutnya membuat navigasi kembali ke halaman semula, hampir sama seperti membuat home tetapi kita arahkan ke halaman semula
## pertama ketik "ng generate component pages/kembali --module=app --entryComponent=true" pada gitbash tadi
![Capture](https://user-images.githubusercontent.com/62328072/77928170-471cf480-72d2-11ea-9ad3-85a5b7b03daf.JPG)
## setelah halaman terbentuk kita tambahkan import dan deklarasi halaman kembali pada module
![Capture](https://user-images.githubusercontent.com/62328072/77928723-f6f26200-72d2-11ea-9dad-00e0302d3b5a.JPG)
## kemudian terakhir kita import juga di routing dan buat path kembali
![Capture](https://user-images.githubusercontent.com/62328072/77929195-94e62c80-72d3-11ea-87f6-8d7bcd5d8a41.JPG)
## jangan lupa router link kembali kita tambahkan pada halaman-baru.html
![Capture](https://user-images.githubusercontent.com/62328072/77930727-72551300-72d5-11ea-92b9-e1b49c90cd6b.JPG)
## dan hasilnya
![Capture](https://user-images.githubusercontent.com/62328072/77929987-7d5b7380-72d4-11ea-8061-6bbc1e2a2ef6.JPG)