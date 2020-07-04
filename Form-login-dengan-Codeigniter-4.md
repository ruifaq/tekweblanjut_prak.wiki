
***
Kali ini kita akan membuat form login beserta validasinya dengan menggunakan Codeigniter 4 + Bootstrap 4. Untuk instalisasi CI 4 kita memilih melalui composer, setelah mendownload software composer kita install seperti biasa dan pilih versi PHP yang ada di laptop/computer kita. Setelah selesai berikut Langkah – langkahnya :
1. Pertama mencek apakah composer berhasil terinstall di pc kita dengan cara masuk ke cmd dengan mode admin. Kemudian masuk ke dalam folder xampp --> php --> masukkan perintah composer – v.
![1](https://user-images.githubusercontent.com/62318423/86503151-5336b780-bdd5-11ea-875e-e3fdfd2ffbe1.png)

2. Selanjutnya kita cek versi PHP di pc kita, karena syarat untuk menggunakan CI 4 adalah PHP versi 7. Kita masukkan perintah php -v.
![2](https://user-images.githubusercontent.com/62318423/86503152-55007b00-bdd5-11ea-93e4-e4edfe63da20.png)

3. Karena semua syarat sudah terpenuhi, sekarang kita lanjutkan dengan instalisasi framework CI 4.  Pertama kita Kembali ke xampp dan masuk ke folder htdocs, lalu masukkan perintah composer create-project codeigniter4/appstarter ci-project --no-dev. Perintah tersebut digunakan untuk menginstal Codeigniter 4 melalui composer, jika hasilnya seperti gambar dibawah maka instalisasi berhasil.
![3](https://user-images.githubusercontent.com/62318423/86503153-56ca3e80-bdd5-11ea-8e92-709de828fef9.png)

4. Masuk ke folder ci-project, ci-project adalah nama untuk folder projek yang kita buat dilangkah sebelumnya, tetapi nanti kita akan ubah menjadi form-login. Setelah masuk ke dalam folder projek, kita melakukan update pada folder projek/framework CI 4 tersebut dengan perintah composer update --no-dev.
![4](https://user-images.githubusercontent.com/62318423/86503155-59c52f00-bdd5-11ea-8e62-42460660340e.png)

5. Instalisasi framework CI 4 berhasil dan sekarang masukkan perintah php spark serve. Perintah tersebut berfungsi untuk memastikan bahwa framework berhasil diinstal dengan benar.
![5](https://user-images.githubusercontent.com/62318423/86503158-5b8ef280-bdd5-11ea-8798-c1664328a324.png)

6. kemudian kita buka localhost pada browser, dengan alamat http://localhost:8080. Jika hasilnya seperti gambar dibawah, maka framework berhasil terinstall.
![6](https://user-images.githubusercontent.com/62318423/86503138-45813200-bdd5-11ea-8387-8b6ada165a55.png)

7. Selanjutnya kita buka folder projek tersebut dengan kode editor, disini saya menggunakan Visual Studio Code.
![7](https://user-images.githubusercontent.com/62318423/86503141-487c2280-bdd5-11ea-888d-b0fdd92484ca.png)

8. Karena kita akan menggunakan template bootstrap, maka kita download terlebih dahulu resourcenya.
![8](https://user-images.githubusercontent.com/62318423/86503144-4a45e600-bdd5-11ea-925f-36c928d69100.png)

9. Setelah didownload, ektrak filenya dan copy seluruh folder tersebut.
![9a](https://user-images.githubusercontent.com/62318423/86503145-4d40d680-bdd5-11ea-95b0-8193b2476c09.png)

10. Selanjutnya masuk ke dalam folder projek --> public --> buat folder baru dengan nama template dan paste folder sebelumnya disana.
![9b](https://user-images.githubusercontent.com/62318423/86503149-4e720380-bdd5-11ea-917b-e11422b4575f.png)

11. Masuk ke dalam phpMyAdmin dan buat database baru dengan nama “user”. Database tersebut akan kita pakai untuk validasi user saat login nantinya.
![10](https://user-images.githubusercontent.com/62318423/86503150-4fa33080-bdd5-11ea-873f-597e7a27f18f.png)

12. Kemudian membuat tabel baru dengan nama login dan strukturnya terdapat id(PK), namadpn, namablkng, email, dan password.
![11](https://user-images.githubusercontent.com/62318423/86503229-2636d480-bdd6-11ea-83f0-99d5242c72d7.png)

13. Kembali ke VSC kita akan melakukan konfigurasi, masuk ke folder app --> App.php --> pada baseURL kita ganti dengan http://localhost/form-login/public/, url tersebut adalah alamat url localhost kita yang ada/terlihat di Langkah no. 6 dan untuk indexPage kita hapus saja.
![12](https://user-images.githubusercontent.com/62318423/86503231-28992e80-bdd6-11ea-92b1-8a0c819a1606.png)

14. Selanjutnya kita akan konfigurasi database yang kita telah buat sebelumnya. Pilih public default, untuk username kita ganti dengan ‘root’ dan database kita isi dengan database sebelumnya yaitu ‘user’.
![13](https://user-images.githubusercontent.com/62318423/86503232-2a62f200-bdd6-11ea-9266-0a7a4558b7fd.png)

15. Setelah itu masuk ke file Routes.php, pada bagian setDefaultController dan routes->get kita ganti menjadi User, karena User akan menjadi laman pertama yang keluar saat program tersebut di eksekusi.
![14](https://user-images.githubusercontent.com/62318423/86503234-2c2cb580-bdd6-11ea-8e8c-c00c637d4f13.png)

16. Kemudian pilih file env dan rename menjadi .env. Lalu pada line 17 kita ganti menjadi CI_ENVIRONMENT = development.
![15](https://user-images.githubusercontent.com/62318423/86503215-19b27c00-bdd6-11ea-90d4-2e025155fe22.png)

17. Masih di .env, pada line 52 – 56 kita ganti menjadi seperti gambar dibawah.
![16](https://user-images.githubusercontent.com/62318423/86503218-1c14d600-bdd6-11ea-8983-818c4a1c7bb3.png)

18. Selanjutnya masuk ke folder view, tambahkan folder baru dengan nama template dan dalam folder tersebut kita buat file baru antara lain content.php, footer.php, header.php, dan wrapper.php. semua file da,a folder template tersebut akan kita gunakan sebagai resources UI/tampilan login kita nanti.
![17](https://user-images.githubusercontent.com/62318423/86503223-1f0fc680-bdd6-11ea-993d-c3c423e70b6f.png)

19. Kemudian dalam folder template kita olah file baru dengan nama login.php dan register.php, kedua file tersebut akan menjadi UI/tampilan bagi user nantinya.
![18](https://user-images.githubusercontent.com/62318423/86503224-2040f380-bdd6-11ea-9731-dfdbeae8561e.png)

20. Setelah itu kita akan membuat tampilan login terlebih dahulu, untuk kodenya bisa kita ambil dari template bootstrap sebelumnya. Caranya masuk ke folder public --> pages --> pilih file auth-login.html, copy semua kodenya.
![19](https://user-images.githubusercontent.com/62318423/86503226-21722080-bdd6-11ea-92f3-d8515ec6b45e.png)

21. Kembali ke file login.php dan paste kodenya. Lalu kode tersebut akan kita bagi menjadi 3 bagian yaitu header, login(isi), dan footer. 
![20](https://user-images.githubusercontent.com/62318423/86503228-23d47a80-bdd6-11ea-9cc9-1b55995cf55c.png)

22. Pertama adalah header. Kita cut kode header pada login.php dan pastekan di file header.php yang ada di folder template.
![21](https://user-images.githubusercontent.com/62318423/86503318-284d6300-bdd7-11ea-9edf-351748591e94.png)

23. Kedua adalah footer. Kita cut kode footer pada login.php dan pastekan di file footer.php yang ada di folder template.
![22](https://user-images.githubusercontent.com/62318423/86503319-2aafbd00-bdd7-11ea-93aa-d0a59da4bd45.png)

24. Kemudian kita masuk ke folder Controllers dan buat file baru dengan nama User.php.
![23](https://user-images.githubusercontent.com/62318423/86503321-2be0ea00-bdd7-11ea-8ddf-98d3234ee159.png)

25. Selanjutnya kita masuk ke file content.php. content.php akan digunakan sebagai memanggil tampilan dari User.php. Disini kita akan membuat variabel dengan nama $tampil(bebas) dan penamaannya harus sama seperti yang ada di Controllers/User.php.
![24](https://user-images.githubusercontent.com/62318423/86503323-2d121700-bdd7-11ea-9faf-a7312ccad4aa.png)

26. Setelah itu masuk ke file wrapper.php, kode tersebut digunakan untuk memanggil/menampilkan ketiga resources tersebut.
![25](https://user-images.githubusercontent.com/62318423/86503325-2e434400-bdd7-11ea-8d2d-acdee47391c2.png)

27. Masuk Kembali ke file User.php dan buat class baru dengan nama class User. Lalu kita buat juga function index, yang didalamnya ada title(Form Login) dan memanggil variable tampil, yang mana nantinya variabel tersebut akan menampilkan halaman login. Dan terakhir untuk mengeksekusi/menampilkan perintah tersebut kita gunakan echo view('template/wrapper', $data);, $data digunakan untuk mengirimkan data(title dan tampil) ke dalam wrapper tersebut.
![26](https://user-images.githubusercontent.com/62318423/86503308-208dbe80-bdd7-11ea-838d-19e1628a1ff7.png)

28. Kemudian kita akan mencoba menjalankan program tersebut dengan localhost. Jika tampilannya seperti ini maka dapat dikatakan sudah berhasil, tetapi kita belom me route css bootstrap yang digunakan.
![27](https://user-images.githubusercontent.com/62318423/86503310-22f01880-bdd7-11ea-83fb-a51f26266351.png)

29. Selanjutnya kita akan me route css, yang akan digunakan pada form login tersebut. Pertama masuk ke file header,php, pada bagian <title> kita ganti menjadi <? $title ?> tujuannya adalah memanggil nama title yang ada pada User.php dengan nama ‘Form Login’. lalu pada template CSS, bagian href kita ganti kodenya menjadi <?= base_url('template') ?> yang mana ditujukan ke folder public --> template --> assets --> yang mana tempat berada folder css dan teman -temannya.
![28a](https://user-images.githubusercontent.com/62318423/86503313-24214580-bdd7-11ea-8fff-e1c3b30d509e.png)
![28b](https://user-images.githubusercontent.com/62318423/86503314-25527280-bdd7-11ea-9ff6-05e31b0eea55.png)

30. Sama seperti di header, bagian footer khususnya di bagian JavaScript kita ganti kodenya menjadi <?= base_url('template') ?>.
![29](https://user-images.githubusercontent.com/62318423/86503316-25eb0900-bdd7-11ea-841f-b77338faafa2.png)

31. Kemudian untuk logonya, pertama kita masuk ke dalam folder assets dan buat folder baru dengan nama img. Lalu dalam folder tersebut tambahkan foto/logo yang ingin kita pakai dan pada pemanggilannya nanti namanya harus sesuai agar foto/logo dapat terpanggil dengan baik.
![30](https://user-images.githubusercontent.com/62318423/86503317-27b4cc80-bdd7-11ea-9e7f-34de84b2465e.png)

32. Dan kita coba Kembali untuk menjalankan program tersebut dan hasilnya sebagai berikut, terlihat sudah terdapat logo yang baru kita tambahkan dan css/js sudah terpanggil dengan baik. Pada bagian login kita hanya membuat 2 field yang harus diisi yaitu email dan password.
![31](https://user-images.githubusercontent.com/62318423/86503539-4025e680-bdd9-11ea-922c-7ebee7ab6c89.png)

33. Tahap selanjutnya kita akan membuat tampilan pada register, pertama masuk ke dalam folder public --> template --> pages --> dan pilih file auth-register.html. Untuk bagian kodenya kita copy, tetapi hanya bagian body saja, karena untuk header dan footernya sudah kita buat pada folder template sebelumnya yang digunakan oleh login juga.
![32](https://user-images.githubusercontent.com/62318423/86503541-42884080-bdd9-11ea-9877-1e40ea97b7fc.png)

34. Dan ini adalah tampilan dari laman register tersebut. Pada laman register kita membuat 5 field dan 1 checkbox yaitu Nama depan, Nama Belakang, Email, Password, Ulangi Password, dan Checkbox : persetujuan.
![33](https://user-images.githubusercontent.com/62318423/86503542-44520400-bdd9-11ea-833b-9cfb3ec653a4.png)

35. Kemudian kita Kembali ke bagian login, khususnya bagian buat akun  baru yang nantinya akan mengarahkan user ke laman register. Pertama pada href kita tujukan ke controller User dan method register dengan kode <?= base_url('user/register') ?>. 
![34](https://user-images.githubusercontent.com/62318423/86503543-461bc780-bdd9-11ea-8e8e-48250ee3d424.png)

36. Kembali ke Controllers, dalam file User.php kita akan membuat method baru dengan nama register. Untuk kodenya kita copy saja dari method index, lalu ganti title dan tampil menjadi register. 
![35](https://user-images.githubusercontent.com/62318423/86503526-32706100-bdd9-11ea-9f44-e2df1df1fe6d.png)

37. Jadi untuk alurnya adalah Ketika user belum terdaftar, maka dia harus daftar terlebih dahulu dengan cara membuat akun baru. Ketika user klik buat akun secara otomatis laman akan berpindah dari login --> register.
![36](https://user-images.githubusercontent.com/62318423/86503528-356b5180-bdd9-11ea-93fb-9d5d9c73eea1.png)

38. Disini kita telah selesai membuat tampilan untuk login dan register, tahap selanjutnya adalah kita akan membuat action untuk kedua laman tersebut. Pertama kita akan membuat untuk register terlebih dahulu, masuk ke dalam file register.php dan pada untuk form action kita ganti menjadi  <form action="<?= site_url('user/regis') ?>" method="POST">, untuk method yang digunakan adalah regis. 
![37](https://user-images.githubusercontent.com/62318423/86503531-39976f00-bdd9-11ea-92e8-241758d87594.png)

39. Sebelum membuat method regis, kita menuju ke folder Models terlebih dahulu dan buat sebuah file dengan nama Login_User.php. Fungsi dari model tersebut adalah sebagai pencetak data yang kita inputkan nantinya dari laman register --> masuk ke dalam database. Dapat dilihat dari class yang kita buat, dimana tabel yang dituju adalah tabel login, primarykey = id, serta kolom lainnya yaitu namadpn, namablkng, email, dan password. Pada bagian ini sifatnya case sensitive, dimana jika penamaannya tidak sesuai dengan input id yang ada di register maka data tidak akan terbaca/tercetak kedalam database.
![38](https://user-images.githubusercontent.com/62318423/86503535-3b613280-bdd9-11ea-8696-a577e1d96efa.png)

40. Kemudian masuk ke dalam Controllers dan buka file User.php. Lalu kita akan membuat method regis, agar nantinya form yang terdapat pada laman register dapat berfungsi. Jangan lupa untuk import model yang sudah kita buat pada bagian atas line di User.php. Pada kode tersebut ringkasnya adalah kita membuat variabel baru dari model(login_user) dan metode yang digunakan adalah POST, untuk password kita menggunakan salah satu fungsi php yaitu password_hash, fungsinya adalah membuat password yang kita inputkan dari register --> database akan berubah menjadi terenkripsi, tujuannya yaitu melindungi password yang kita buat. Untuk insert post digunakan untuk memasukkan semua data yang kita masukkan pada form register. Setelah user melakukan registrasi kita arahkan mereka Kembali ke laman login dengan menggunakan return redirect --> user(login). Dan terakhir kita akan membuat pemberitahuan jika user telah berhasil login yaitu dengan mengguankan flash data, flash data akan muncul seperti alert atau pop up tergantung kita nantinya ingin membuat seperti apa. Pertama buat variabel $session dan flash data : setFlashdata(‘message’,’Selamat registrasi berhasil‼!’);. 
![39](https://user-images.githubusercontent.com/62318423/86503536-3d2af600-bdd9-11ea-8a7a-368ae63e7b99.png)

41. Masih seputar flash data, disini kita akan memanggil/memunculkan message dari flash data Ketika berhasil registrasi. Untuk penempatan flash data kita tempatkan di atas form/field login, pertama kita buat logic if dan kita buat panggil session, lalu get message untuk mengambil pesan (Ketika berhasil registrasi). Untuk model flash data, disini kita akan menggunakan bootstrap alert.
![40](https://user-images.githubusercontent.com/62318423/86503538-3e5c2300-bdd9-11ea-8f87-f9af47b71fd8.png)

42. Tampilan dibawah adalah hasil dari program yang kita buat tadi, dimana ketika user berhasil registrasi maka akan ada pemberitahuan/alert bahwa registrasi berhasil. Untuk alert tersebut juga bisa kita close nantinya.
![41](https://user-images.githubusercontent.com/62318423/86503659-5bddbc80-bdda-11ea-81d8-8f5398246f21.png)

43. Kemudian untuk mengetahui apakah data yang kita isi pada form register masuk ke database, bisa kita cek melalui phpMyAdmin. Terlihat dua data user telah berhasil masuk ke dalam database dan untuk passwordnya sudah terenkripsi seperti yang dijelaskan pada langhkah no. 40. 
![42](https://user-images.githubusercontent.com/62318423/86503660-5d0ee980-bdda-11ea-9027-41bff675adb2.png)

44. Tahap terakhir kita akan focus pada bagian login, cara kerjanya adalah Ketika user memasukkan email dan password, system akan melakukan pengecekkan ke dalam database. Jika email/password benar atau terdapat pada data maka akan langsung masuk ke dalam laman home, tetapi jika user salah memasukkan email/password atau bahkan belom terdaftar maka akan keluar alert tidak bisa login. Disini kita akan menggunakan script yang hamper sama seperti register, dimana salah satunya adalah penggunaan flash data. Pertama kita buat method baru yaitu login dan ada, method login berfungsi sebagai pengirim pesan/message kepada user apakah dia dapat login atau tidak dan mengarahkan ke laman yang dituju. Kemudian ada method ada, method ada digunakan untuk melakukan pengecekkan ke database apakah email/password yang dimaksud ada atau tidak. Jadi email/password --> method ada --> method login untuk mengambil keputusan.
![43](https://user-images.githubusercontent.com/62318423/86503661-5f714380-bdda-11ea-9c7a-51489be3cab1.png)

45. Pada login scriptnya sama seperti register sebelumnya, hanya saya pesan yang diambil berbeda.
![44](https://user-images.githubusercontent.com/62318423/86503653-55e7db80-bdda-11ea-8fe8-358498537657.png)

46. Tahap percobaan, ini adalah Ketika kita memasukkan email dengan password yang salah ataupun sebaliknya. 
![45](https://user-images.githubusercontent.com/62318423/86503655-57b19f00-bdda-11ea-8a1e-9e665ecd691a.png)

47. Dan ini adalah hasil dari Ketika kita memasukkan email dan password secara benar, dan kita akan diarahkan menuju ke laman home. Pada laman home disini kita dibuat pop up pembertitahuan bahwa login berhasil dilakukan. Terdapat dua button yaitu lanjut dan logout, lanjut akan mengarahkan kita ke tahap selanjutnya dan logout akan mengarahkan kita Kembali ke laman login.
![46](https://user-images.githubusercontent.com/62318423/86503658-597b6280-bdda-11ea-8640-7b657a71e9dc.png)


***
