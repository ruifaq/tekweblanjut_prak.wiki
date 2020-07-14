
***
Kali ini kita akan membuat halaman utama melanjutkan dari form login yang telah kita buat sebelumnya. Kita akan membuat CRUD (Create, Read, Update, dan Delete) pada sebuah tabel database. Disini kita akan menggunakan framework CI 4 yang baru, hal ini bertujuan agar menghindari kesalahan pada framework dan nanti jika sudah selesai akan digabung ke framework form login sebelumnya. Langkah – langkahnya sebagai berikut :
1. Pertama membuat sebuah tampilan form html di Views dan diberi nama viewUser.php. 

2. Kemudian kita coba jalankan, maka hasilnya seperti gambar berikut.

3. Selanjutnya masuk ke controllers User, tambahkan method baru yaitu add_new dan save. Mungkin pada awalnya kodingan akan eror, hal ini karena kita belum membuat model(UserModel) dalam App/Models.

4. Setelah itu masuk ke dalam Models dan buat fungsi saveUser. Fungsi tersebut digunakan untuk menyimpan data ke dalam database, Ketika kita masuk ke bagian add user/tambah data.

5. Tahap selanjutnya adalah Update Data, kita akan tambahkan link untuk memanggil form edit ke masing-masing baris data yang ditampilkan pada user_view di app/Views. Bisa dilihat pada line 30 – 40. Alurnya adalah Ketika kita klik edit, maka request akan masuk ke dalam controllers user --> method edit dan dalam method edit akan menampilkan data sesuai dengan user_id yang kita pilih. 

6. Dan ini adalah data yang terdapat di database dan kita tampilkan ke dalam web.

7. Kembali ke controllers user, tambahkan method baru yaitu edit dan update. Edit digunakan untuk data user yang hendk kita edit, sedangkan update digunakan untuk mengupdate/mengubah data dari form ke database.

8. Selanjutnya kita akan buat tampilan edit user, masuk ke dalam views dan buat file baru dengan nama editUser.php. 

9. Dan ini adalah tampilan dari form edit user, secara otomatis menampilkan data user yang kita pilih dan untuk bagian id kita disable/tidak dapat diedit.

10. Kembali ke userModel dan kita tambahkan fungsi updateUser yang nantinya digunakan untuk mengupdate data data user ke database.

11. Tahap terakhir adalah delete/hapus data, pada viewUser pada kolom aksi tambahkan satu button dan kita beri nama Delete

12. Dan tampilannya seperti gambar dibawah.

13. Selanjutnya masuk ke controllers user dan buat method delete.

14. Kemudian di userModel, kita tambahkan fungsi deleteUser yang nantinya akan menghapus user sesuai dengan user_id-nya.

15. Tahap terakhir Ketika semua program sudah berjalan dengan baik, kita akan memperbaiki/percantik tampilanya dengan menggunakan bootstrap 4 (getbootstrap.com) dan font awesome icon(resources diambil secara online). Tampilannya seperti gambar dibawah, terlihat kita sudah menambahkan header yang didalamnya ada judul dan akun, untuk bagian akun akan berisi email yang kita gunakan untuk login dan logout. Button tambah data, dan tabel user yang didalamnya juga terdapat button edit dan delete.

16. Dan ini adalah untuk dibagian kodenya, tpi sebelum itu karena program sudah berjalan dengan baik, maka kita gabungkan dengan form login sebelumnya. Disini kita buat CRUD menjadi berbentuk Modal/Pop up form dan menggunakan javascript.

17. Tampilan tambah data setelah diubah ke bentuk modal.

18. Tampilan edit setelah diubah ke bentuk modal.

19. Tampilan delete setelah diubah ke bentuk modal.

20. Pertama kita akan mencoba login dan masuk ke dalam program CRUD tersebut. Dapat dilihat bahwa Ketika kita berhasil login maka akan muncul pemberitahuan login berhasil dan akun yang kita gunakan untuk login. Caranya adalah kita menggunakan Flash Data, jadi Ketika kita menggunakan email yang berbeda secara otomatis nama email tersebut akan berubah.

21. Pada controllers user, masuk di method login kita tambahkan session dan flash data. Disini kita menggunakan fungsi POST. Ketika kita memasukkan email pada form login, email akan diambil dan disimpan sebagai message(flash data). Nantinya message tersebut akan kita tampilkan di viewUser.

22. Pada viewUser message tadi kita ambil dengan cara berikut dan disini kita menggunakan alert, hasilnya bisa dilihat di Langkah 17.

23. kemudian alert kita juga buat untuk tambah data, edit dan delete.

24. Kemudian di controller home (untuk crud), method saveUser, updateUser, dan deleteUser kita tanmbahkan flash data sebagai berikut.

25. Dan hasilnya seperti gambar dibawah, untuk edit dan delete hasilnya sama.

26. Untuk delete, akan muncul sebuah model apakah kita bersedia menghapus data user atau tidak. 

27. Untuk dibagian model delete sebagai berikut.

28. Sedangkan ini adalah javascript yang kita gunakan untuk aktifasi modal bootstrap tersebut.