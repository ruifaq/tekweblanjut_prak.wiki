
***
Kali ini kita akan membuat halaman utama melanjutkan dari form login yang telah kita buat sebelumnya. Kita akan membuat CRUD (Create, Read, Update, dan Delete) pada sebuah tabel database. Disini kita akan menggunakan framework CI 4 yang baru, hal ini bertujuan agar menghindari kesalahan pada framework dan nanti jika sudah selesai akan digabung ke framework form login sebelumnya. Langkah – langkahnya sebagai berikut :
1. Pertama membuat sebuah tampilan form html di Views dan diberi nama viewUser.php. 
![1](https://user-images.githubusercontent.com/62318423/87371766-373ecd00-c5b0-11ea-9d65-6edc2a6fc7e0.png)

2. Kemudian kita coba jalankan, maka hasilnya seperti gambar berikut.
![2](https://user-images.githubusercontent.com/62318423/87371772-39089080-c5b0-11ea-8ea1-b9cd7957a052.png)

3. Selanjutnya masuk ke controllers User, tambahkan method baru yaitu add_new dan save. Mungkin pada awalnya kodingan akan eror, hal ini karena kita belum membuat model(UserModel) dalam App/Models.
![3](https://user-images.githubusercontent.com/62318423/87371782-3b6aea80-c5b0-11ea-802f-cd4a31f35fbd.png)

4. Setelah itu masuk ke dalam Models dan buat fungsi saveUser. Fungsi tersebut digunakan untuk menyimpan data ke dalam database, Ketika kita masuk ke bagian add user/tambah data.
![4](https://user-images.githubusercontent.com/62318423/87371786-3dcd4480-c5b0-11ea-85f6-2f4f22412aa0.png)

5. Tahap selanjutnya adalah Update Data, kita akan tambahkan link untuk memanggil form edit ke masing-masing baris data yang ditampilkan pada user_view di app/Views. Bisa dilihat pada line 30 – 40. Alurnya adalah Ketika kita klik edit, maka request akan masuk ke dalam controllers user --> method edit dan dalam method edit akan menampilkan data sesuai dengan user_id yang kita pilih. 
![5](https://user-images.githubusercontent.com/62318423/87371727-2aba7480-c5b0-11ea-8412-27c89feea39f.png)

6. Dan ini adalah data yang terdapat di database dan kita tampilkan ke dalam web.
![6](https://user-images.githubusercontent.com/62318423/87371740-2e4dfb80-c5b0-11ea-81d8-28ea72cade44.png)

7. Kembali ke controllers user, tambahkan method baru yaitu edit dan update. Edit digunakan untuk data user yang hendk kita edit, sedangkan update digunakan untuk mengupdate/mengubah data dari form ke database.
![7](https://user-images.githubusercontent.com/62318423/87371741-3017bf00-c5b0-11ea-9af1-d96243d774f8.png)

8. Selanjutnya kita akan buat tampilan edit user, masuk ke dalam views dan buat file baru dengan nama editUser.php. 
![8](https://user-images.githubusercontent.com/62318423/87371747-327a1900-c5b0-11ea-898e-8bb9045e4184.png)

9. Dan ini adalah tampilan dari form edit user, secara otomatis menampilkan data user yang kita pilih dan untuk bagian id kita disable/tidak dapat diedit.
![9](https://user-images.githubusercontent.com/62318423/87371752-33ab4600-c5b0-11ea-901f-b12f1e9d769a.png)

10. Kembali ke userModel dan kita tambahkan fungsi updateUser yang nantinya digunakan untuk mengupdate data data user ke database.
![10](https://user-images.githubusercontent.com/62318423/87371761-35750980-c5b0-11ea-88b2-0bbd2ae99ef0.png)

11. Tahap terakhir adalah delete/hapus data, pada viewUser pada kolom aksi tambahkan satu button dan kita beri nama Delete
![11](https://user-images.githubusercontent.com/62318423/87372024-cfd54d00-c5b0-11ea-8343-e16771855ed5.png)

12. Dan tampilannya seperti gambar dibawah.
![12](https://user-images.githubusercontent.com/62318423/87372028-d19f1080-c5b0-11ea-9550-da3fd84d8631.png)

13. Selanjutnya masuk ke controllers user dan buat method delete.
![13](https://user-images.githubusercontent.com/62318423/87372032-d368d400-c5b0-11ea-823d-b6c27a4bb84e.png)

14. Kemudian di userModel, kita tambahkan fungsi deleteUser yang nantinya akan menghapus user sesuai dengan user_id-nya.
![14](https://user-images.githubusercontent.com/62318423/87372035-d49a0100-c5b0-11ea-8a73-c410e8514816.png)

15. Tahap terakhir Ketika semua program sudah berjalan dengan baik, kita akan memperbaiki/percantik tampilanya dengan menggunakan bootstrap 4 (getbootstrap.com) dan font awesome icon(resources diambil secara online). Tampilannya seperti gambar dibawah, terlihat kita sudah menambahkan header yang didalamnya ada judul dan akun, untuk bagian akun akan berisi email yang kita gunakan untuk login dan logout. Button tambah data, dan tabel user yang didalamnya juga terdapat button edit dan delete.
![15](https://user-images.githubusercontent.com/62318423/87371986-c1873100-c5b0-11ea-8a38-dd923558d107.png)

16. Dan ini adalah untuk dibagian kodenya, tpi sebelum itu karena program sudah berjalan dengan baik, maka kita gabungkan dengan form login sebelumnya. Disini kita buat CRUD menjadi berbentuk Modal/Pop up form dan menggunakan javascript.
![16](https://user-images.githubusercontent.com/62318423/87371994-c4822180-c5b0-11ea-834d-4b41c1841fd3.png)

17. Tampilan tambah data setelah diubah ke bentuk modal.
![17](https://user-images.githubusercontent.com/62318423/87371999-c77d1200-c5b0-11ea-9a93-e45a5174610f.png)

18. Tampilan edit setelah diubah ke bentuk modal.
![18](https://user-images.githubusercontent.com/62318423/87372004-c8ae3f00-c5b0-11ea-9358-b4eca2efa40b.png)

19. Tampilan delete setelah diubah ke bentuk modal.
![19](https://user-images.githubusercontent.com/62318423/87372009-ca780280-c5b0-11ea-9c3d-7532336346b2.png)

20. Pertama kita akan mencoba login dan masuk ke dalam program CRUD tersebut. Dapat dilihat bahwa Ketika kita berhasil login maka akan muncul pemberitahuan login berhasil dan akun yang kita gunakan untuk login. Caranya adalah kita menggunakan Flash Data, jadi Ketika kita menggunakan email yang berbeda secara otomatis nama email tersebut akan berubah.
![20](https://user-images.githubusercontent.com/62318423/87372019-ccda5c80-c5b0-11ea-9cbc-f4b6d8a9f135.png)

21. Pada controllers user, masuk di method login kita tambahkan session dan flash data. Disini kita menggunakan fungsi POST. Ketika kita memasukkan email pada form login, email akan diambil dan disimpan sebagai message(flash data). Nantinya message tersebut akan kita tampilkan di viewUser.
![21](https://user-images.githubusercontent.com/62318423/87372325-77527f80-c5b1-11ea-91a2-a3ddf8bfe6e8.png)

22. Pada viewUser message tadi kita ambil dengan cara berikut dan disini kita menggunakan alert, hasilnya bisa dilihat di Langkah 17.
![22](https://user-images.githubusercontent.com/62318423/87372328-791c4300-c5b1-11ea-9591-6cf1126cb32b.png)

23. kemudian alert kita juga buat untuk tambah data, edit dan delete.
![23](https://user-images.githubusercontent.com/62318423/87372332-7ae60680-c5b1-11ea-99ec-a31d4a6b4e10.png)

24. Kemudian di controller home (untuk crud), method saveUser, updateUser, dan deleteUser kita tanmbahkan flash data sebagai berikut.
![24](https://user-images.githubusercontent.com/62318423/87372335-7cafca00-c5b1-11ea-9ba7-a2e5876e231e.png)

25. Dan hasilnya seperti gambar dibawah, untuk edit dan delete hasilnya sama.
![25](https://user-images.githubusercontent.com/62318423/87372336-7d486080-c5b1-11ea-8721-d24c9f9edb57.png)

26. Untuk delete, akan muncul sebuah model apakah kita bersedia menghapus data user atau tidak. 
![26](https://user-images.githubusercontent.com/62318423/87372313-715c9e80-c5b1-11ea-92a5-36c81adb6fe6.png)

27. Untuk dibagian model delete sebagai berikut.
![27](https://user-images.githubusercontent.com/62318423/87372319-74578f00-c5b1-11ea-86e9-24c9629c81dc.png)

28. Sedangkan ini adalah javascript yang kita gunakan untuk aktifasi modal bootstrap tersebut.
![28](https://user-images.githubusercontent.com/62318423/87372322-76215280-c5b1-11ea-891b-fee905681c64.png)

***
