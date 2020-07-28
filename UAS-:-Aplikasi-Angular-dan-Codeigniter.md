
***
Kali ini kita akan membuat sebuah aplikasi, dimana didalamnya terdapat form login dan CRUD. Untuk bagian Frontend kita akan menggunakan Angular dan untuk Backend kita menggunakan CI, dimana CI kita gunakan sebagai rest api. Disini kita akan lebih fokus ke bagian struktur aplikasi, login, dan rest api untuk bagian penjelasannya, langkah - langkahnya sebagai berikut :
1. Pertama disini kita membuat form login untuk aplikasi buku alamat, tetapi disini kita tidak membuat dari awal melaikan memakai sebuah template. Yang diperlukan sebagai berikut :
* Unduh kode sumber proyek dari https://github.com/cornflourblue/angular-9-registration-login-example
* Install semua paket npm yang diperlukan dengan menjalankan npm install atau npm i dari baris perintah di folder root proyek (di mana package.json berada).
* Mulai aplikasi dengan menjalankan npm start dari baris perintah di folder root proyek, ini akan mengkompilasi aplikasi Angular dan secara otomatis meluncurkannya di browser pada URL http://localhost:4200.
* Anda juga dapat memulai aplikasi dengan perintah CLI Angular ng serve --open. Untuk melakukan ini pertama instal CLI Angular secara global pada sistem Anda dengan perintah npm install -g @angular/cli.

2. Kita mulai dari poin 2, download atau clone source kode dari github tersebut, selanjutnya letakkan di windows c bagian users.
![1](https://user-images.githubusercontent.com/62318423/88614797-b8bb5280-d0ba-11ea-8de6-c0f0b0620658.png)

3. masuk ke poin 3, buka cmd dan masuk ke dalam folder yang sudah kita download tadi. Kemudian install paket npm yang diperlukan, karena jika tidak maka projek tidak dapat dijalankan.
![2](https://user-images.githubusercontent.com/62318423/88614808-bc4ed980-d0ba-11ea-9cf0-b1d5ea41075c.png)

* Jika semua Langkah sudah dilakukan coba jalankan projek dengan perintah npm start/ng serve.
![2b](https://user-images.githubusercontent.com/62318423/88614824-c670d800-d0ba-11ea-872b-b1ea7aec3976.png)

4. Dan hasilnya sebagai berikut.
![3](https://user-images.githubusercontent.com/62318423/88614678-7560e400-d0ba-11ea-9d61-57ec042b36fd.png)

5. Selanjutnya kita buka projek tersebut dengan menggunakan kode editor, disini saya menggunakan Visual Studio Code.
![4](https://user-images.githubusercontent.com/62318423/88614683-785bd480-d0ba-11ea-945e-9aa5d5d1ab43.png)

6. Pertama kita lihat pada bagian app terdapat beberapa folder dan file. Kita masuk ke app.module.ts terlebih dahulu, perlu diketahui bahwa template ini menggunakan beckend palsu untuk bagian login dan registrasi. Di sinilah penyedia backend palsu ditambahkan ke aplikasi, untuk beralih ke backend nyata cukup hapus yang fakeBackendProvider.
![5](https://user-images.githubusercontent.com/62318423/88614686-7b56c500-d0ba-11ea-867e-9d1a0e4bc454.png)

7. Kemudian masuk ke file app.component.ts yang merupakan komponen root dari aplikasi, itu mendefinisikan tag root aplikasi seperti <app></app>halnya properti pemilih @Component()dekorator. Selain digunakan untuk menampilkan halaman utama, app.component.ts digunakan untuk logout dimana link tersebut menuju ke bagian login.
![6](https://user-images.githubusercontent.com/62318423/88614715-890c4a80-d0ba-11ea-8825-7ce12156965b.png)

8. Kemudian masuk ke app.component.ts, disini adalah tempat tampilan utama dan navigasi, untuk navigasi hanya ditampilkan untuk pengguna yang diautentikasi, komponen alert global, dan router-outlet, komponen untuk menampilkan konten setiap tampilan berdasarkan rute. Bagian kodenya sebagai berikut.
![7a](https://user-images.githubusercontent.com/62318423/88614721-8c073b00-d0ba-11ea-8900-16b4c2a4e9e6.png)

* Dan jika di run di browser, tampilannya sebagai berikut :
![7b](https://user-images.githubusercontent.com/62318423/88614726-8f022b80-d0ba-11ea-82bd-c48efeae0a70.png)
*) Beberapa bagian sudah dimodifikasi sebelumnya.

9. Selanjutnya masuk ke bagian app-routing.module.ts, ini merupakan tempat navigasi aplikasi. Misal kita ingin mengakses laman users, pertama proses akan masuk ke app-routing, setelah itu masuk ke user module, dan pada bagian user module akan me load data dan tampilan pada laman user.
![8](https://user-images.githubusercontent.com/62318423/88614974-223b6100-d0bb-11ea-8fd2-83795933a195.png)

10. Kemudian kita masuk ke folder account, bagian login. Disini kita menggunakan validasi untuk username dan password. Disini lah tempat penggunaan beckend palsu sebelumnya. Dimana untuk system validasi terdapat dibagian folder _services.
![9](https://user-images.githubusercontent.com/62318423/88614770-a93c0980-d0ba-11ea-9968-66c739853831.png)

11. Berikut tampilan jika username dan password benar, maka akan lengsung diarahkan ke bagian halaman utama. 
![10](https://user-images.githubusercontent.com/62318423/88614778-accf9080-d0ba-11ea-8260-62f4110ea947.png)

* Sedangkan jika username atau password salah maka akan muncul alert dan tidak bisa masuk ke dalam halaman utama. Untuk bagian alert terdapat difolder _services.
![10b](https://user-images.githubusercontent.com/62318423/88614793-b6f18f00-d0ba-11ea-983a-22100f6a1170.png)

12. Dan ini kode untuk dibagian tampilannya.
![11](https://user-images.githubusercontent.com/62318423/88615612-7eeb4b80-d0bc-11ea-962d-5c5092578b9c.png)

13. Kemudian kita masuk ke bagian register, sama seperti halnya login disini terdapat validasi untuk data yang disini seperti password, username dll. Untuk bagian password memiliki batas minimal Panjang karakter yaitu 6. Serta alert Ketika kita telah berhasil melakukan register.
![12](https://user-images.githubusercontent.com/62318423/88615520-4e0b1680-d0bc-11ea-93b6-b39fc40291b7.png)

14. Untuk bagian tampilannya sebagai berikut.
![13](https://user-images.githubusercontent.com/62318423/88615547-611de680-d0bc-11ea-8952-cc4fadd97468.png)

15. Dan ini adalah tampilan Ketika dijalankan di browser.
![14](https://user-images.githubusercontent.com/62318423/88615558-667b3100-d0bc-11ea-86ee-5fbe8bea0da8.png)

* Ketika registrasi berhasil.
![14b](https://user-images.githubusercontent.com/62318423/88615563-6844f480-d0bc-11ea-85c4-4be850f8086a.png)

16.  Kemudian untuk bagain account.module.ts sebagai berikut.
![15](https://user-images.githubusercontent.com/62318423/88615365-fcfb2280-d0bb-11ea-99e3-654ab560f7c9.png)

17. Dan untuk bagian account-routing.module.ts sebagai berikut.
![16](https://user-images.githubusercontent.com/62318423/88615382-05535d80-d0bc-11ea-98f3-71a9dd845301.png)

18. Selanjutnya kita masuk ke bagian halaman utama, dimana terdapat bagian header yang merupakan navigation bar. Pada header terdapat home, CRUD(Aplikasi Angular), dan logout. Untuk tampilan dibawah merupakan tampilan dari dua file berbeda yaitu app.component.html sebagai navigation bar dan home.component.html sebagai isi. Pada bagian bawah terdapat sebuah link masuk ke Aplikasi Angular, sebenarnya fungsinya sama seperti menu CRUD pada bagian navbar yaitu masuk ke dalam Aplikasi Angular.
![17](https://user-images.githubusercontent.com/62318423/88615439-21ef9580-d0bc-11ea-9116-c76c64e4527d.png)

19.  Untuk kode bagain app.component.html dapat dilihat pada poin 8, untuk kode pada bagian home.component.html sebagai berikut. Perlu diketahui Ketika kita berhasil masuk maka ada ucapan selamat datang dan nama yang tampil sesuai dengan dengan username pada saat kita login.
![18](https://user-images.githubusercontent.com/62318423/88615568-6aa74e80-d0bc-11ea-915e-55a64ffa6e72.png)

20. Untuk bagian validasinya dapat kita lihat di home.component.ts, user disini sebagai permisalan dari class User dan firstName kita ambil dari class User. Untuk class User terdapat dalam folder _models.
![19](https://user-images.githubusercontent.com/62318423/88615590-72ff8980-d0bc-11ea-841a-ac23b059e266.png)

21. Kemudian kita akan membuat bagian Aplikasi Angular, untuk tampilannya akan seperti berikut. Untuk tampilannya kita ambil dari projek buku-alamat sebelumnya dan mengubah beberapa bagian. Pada Aplikasi Angular tersebut terdapat judul, button tambah alamat, list user, menu item(detail, edit, dan hapus).
![20](https://user-images.githubusercontent.com/62318423/88615602-785cd400-d0bc-11ea-8d4e-0570bb7ff485.png)

22. Pertama yang kita lakukan adalah membuat folder coba(Aplikasi Angular) dan menambahkan sebuah folder/resouces yang digunakan untuk Aplikasi Angular tersebut diantaranya detail-alamat, tambah-alamat, dan dialog-konfirmasi. 
![21](https://user-images.githubusercontent.com/62318423/88625420-e8765480-d0d2-11ea-851f-cb964be8272c.png)

23. Selanjutnya masuk ke bagian coba.module.ts dan kita masukkan resources yang dibutuhkan terutama bagian tampilan.
![22](https://user-images.githubusercontent.com/62318423/88625432-ead8ae80-d0d2-11ea-9d76-14ed6195e4e6.png)

24. Masuk ke bagian coba.component.ts, disini merupakan tempat untuk menjalakankan tampilan terlihat pada templateUrl. Dimana Ketika system mengarah ke coba/Aplikasi Angular, maka coba.component.html akan dieksekusi. Kemudian pada bagian bawah terdapat kode getData, dimana kdoe tersebut digunakan untuk menampilkan/mengambil data dari database(penjelasan di poin selanjutnya). Serta terdapat beberapa fungsi lainnya yaitu buatAlamat, detailAlamat, konfirmasiHapus, dan editAlamat. Fungsi – fungsi tersebut digunakan sebagai validator ke bagian system lainnya, misal pada fungsi buatAlamat kita akan diarahkan ke class TambahAlamatComponent. 
![23](https://user-images.githubusercontent.com/62318423/88625439-edd39f00-d0d2-11ea-88ca-13d9b74b08c0.png)

* Kemudian system akan menampilkan sebuah dialog yang terdapat pada file tambah-alamat.component.html. Setelah itu terdapat sebuah fungsi simpan(data), fungsi tersebut digunakan Ketika kita telah mengisi form dialog tersebut data akan dikirimkan ke dalam database. Dan pada fungsi tersebut juga terdapat alert, dimana alert tersebut akan muncul Ketika kita telah berhasil menambahkan data baru.
![23b](https://user-images.githubusercontent.com/62318423/88625449-f0ce8f80-d0d2-11ea-9090-ea5466a29e04.png)

25. Berikut tampilan Ketika kita berhasil menambahkan data baru. Tidak hanya saat menambahkan data baru, untuk edit dan hapus juga diberikan alert.
![24](https://user-images.githubusercontent.com/62318423/88625461-f4faad00-d0d2-11ea-9014-d89fc34180fd.png)

26. Berikut adalah gambaran dari Aplikasi Angular tersebut :
* Tambah Alamat.
![25a](https://user-images.githubusercontent.com/62318423/88625605-4b67eb80-d0d3-11ea-9006-9844b4318924.png)

* Detail.
![25b](https://user-images.githubusercontent.com/62318423/88625315-b82eb600-d0d2-11ea-9d74-6aa5d2273cdc.png)

* Edit.
![25c](https://user-images.githubusercontent.com/62318423/88625318-b9f87980-d0d2-11ea-996e-228f8a9b2a08.png)

* Hapus. 
![25d](https://user-images.githubusercontent.com/62318423/88626560-08a71300-d0d5-11ea-89f1-b136ef1fe66f.png)

27.  Kemudiaan ada bagian logout, Ketika di klik maka kita akan diarahkan Kembali ke bagian login.
![26a](https://user-images.githubusercontent.com/62318423/88625324-bd8c0080-d0d2-11ea-8171-f8206ac509a5.png)
![26b](https://user-images.githubusercontent.com/62318423/88625328-bebd2d80-d0d2-11ea-80e6-d6c19f7cf2ff.png)

28. Melanjutkan dari poin 24, kita akan membuat API menggunakan Codeigniter 3. Pertama, pastikan Apache aktif, selanjutnya menginstal Codeigniter dan gunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Sebelum itu kita download file dari repositori github https://github.com/faridsurya/restapi_codeigniter3, lalu pindahkan ke dalam folder htdocs pada XAMPP dan ubah Namanya menjadi rest-api. Jika semua bahan sudah siap kita lanjutkan pengerjaanya, Pertama mengatur koneksi HTTP Angular, kita perlu untuk memasang modul HTTP pada app.module.ts.
![27](https://user-images.githubusercontent.com/62318423/88625334-c086f100-d0d2-11ea-8780-0073cbaea043.png)

29. Kemudian membuat api.service.ts dengan perintah “ng g service api” pada cmd/terminal, perintah tersebut akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. (gambar diambil dari projek yang berbeda).
![28](https://user-images.githubusercontent.com/62318423/88625374-d3012a80-d0d2-11ea-88d5-f45047e6b2f1.png)

* File yang dihasilkan sebagai berikut.

![28b](https://user-images.githubusercontent.com/62318423/88625379-d7c5de80-d0d2-11ea-8ddc-0ba6437e5eac.png)

30. Setelah itu buatlah fungsi “export class ApiService” pada api.service.ts.
![29](https://user-images.githubusercontent.com/62318423/88625395-de545600-d0d2-11ea-82c4-ec0e4a4cf1c6.png)

31. Selanjutnya menambahkan kode pada app.component.ts yang nantinya akan digunakan untuk memanggil data pada server melalui komponen app.component.ts. Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts yaitu this.getData(), this.api, baca().
![30](https://user-images.githubusercontent.com/62318423/88625406-e3190a00-d0d2-11ea-9b74-2c8a3742d660.png)

32. Kemudian kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada “application/config/database.php” dan isikan “dbbukualamat” pada atribut “database”.
![31](https://user-images.githubusercontent.com/62318423/88626665-30967680-d0d5-11ea-8380-aa1afa7caf6e.png)

33. Setelah itu buka file “application/controllers/Api.php” yang ada pada aplikasi API Codeigniter. Disini saya menemukan masalah dimana Ketika mencoba menjalankan aplikasi, tidak berhasil padahal semua step sudah diikuti dengan benar. Ternyata setelah di cek lagi ada satu penulisan yang salah pada file Api.php yaitu “publick” yang seharusnya adalah “public”.
![32](https://user-images.githubusercontent.com/62318423/88626640-25434b00-d0d5-11ea-82a8-1cc8db1e963d.png)

34. Kemudian kita run programnya dan hasilnya sebagai berikut, dimana data yang tampil sama dengan data yang terdapat dalam database dbbukualamat.
![33](https://user-images.githubusercontent.com/62318423/88626645-28d6d200-d0d5-11ea-99e1-0028b173714c.png)

* Dan ini adalah isi dari dbbukualamat.
![33b](https://user-images.githubusercontent.com/62318423/88626652-2aa09580-d0d5-11ea-9d02-708f9b5a348f.png)

***
