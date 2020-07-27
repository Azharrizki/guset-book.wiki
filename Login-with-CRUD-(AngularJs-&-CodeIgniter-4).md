Pada kesempatan kali ini saya akan membuat sebuah web aplikasi menggunakan AngularJs (front-end) dan CodeIgniter (back-end) dengan tema **Daftar Komik** yang didalamnya terdapat halaman login sebagai tampilan awal dan halaman home sebagai tampilan utama, jadi ketika user melakukan pengisian username & password pada halaman login jika sesuai maka akan masuk kedalam halaman home, tetapi jika salah user akan tetap berada dihalaman login.

saya akan membagi proses pembuatan web aplikasi tersebut menjadi 3 bagian :

* Membuat front end (angular)
* Membuat back end (codeigniter)
* Integrasi front end dan back end
## Membuat Front end dengan angular
1. buat projek angular terlebih dahulu pada local disk C dengan peritnah `ng new project-uas` dan hasilnya kurang lebih seperti ini
![Screenshot (137)](https://user-images.githubusercontent.com/58629176/88521374-05515000-d01f-11ea-893a-be296e24362d.png)
2. install material design pada projek angular kita dengan perintah `ng add @angular/material`
![Screenshot (138)](https://user-images.githubusercontent.com/58629176/88523265-dc7e8a00-d021-11ea-9d93-ad2cc4ea4bda.png)
3. buat component baru hapus, home, login, tambah dengan perintah
```html
ng g c login
ng g c home
ng g c tambah
ng g c hapus```