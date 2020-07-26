
***
Kali ini kita akan membuat sebuah aplikasi, dimana didalamnya terdapat form login dan CRUD. Untuk bagian front end kita akan menggunakan Angular dan untuk Back end kita menggunakan CI, dimana CI kita gunakan sebagai rest api. langkah - langkahnya sebagai berikut :

27. Selanjutnya tambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
![26](https://user-images.githubusercontent.com/62318423/78666334-68e52f80-7901-11ea-94cd-4f8210f642eb.png)

28. Langkah selanjutnya adalah kita akan membuat API menggunakan Codeigniter. Pertama, pastikan Apache aktif, selanjutnya menginstal Codeigniter dan gunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Sebelum itu kita download file dari repositori github https://github.com/faridsurya/restapi_codeigniter3, lalu pindahkan ke dalam folder htdocs pada XAMPP dan ubah Namanya menjadi rest-api. Jika semua bahan sudah siap kita lanjutkan pengerjaanya, Pertama mengatur koneksi HTTP Angular, kita perlu untuk memasang modul HTTP pada app.module.ts.
![27](https://user-images.githubusercontent.com/62318423/78666343-6c78b680-7901-11ea-8461-10133e1cd2a9.png)

29. Kemudian membuat api.service.ts dengan perintah “ng g service api” pada cmd/terminal, perintah tersebut akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts.
![28](https://user-images.githubusercontent.com/62318423/78666352-6f73a700-7901-11ea-91e9-fd4706454174.png)

30. Selanjutnya memasukkan kode “import { HttpClient } from '@angular/common/http';” pada api.sercvice.ts.
![29](https://user-images.githubusercontent.com/62318423/78666359-726e9780-7901-11ea-8227-a4b2851bbd69.png)

31. Setelah itu buatlah fungsi “export class ApiService” pada api.service.ts.
![30](https://user-images.githubusercontent.com/62318423/78666365-75698800-7901-11ea-91ba-635c52b39bb6.png)

***
