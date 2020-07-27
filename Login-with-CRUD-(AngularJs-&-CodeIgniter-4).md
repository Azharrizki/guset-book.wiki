Pada kesempatan kali ini saya akan membuat sebuah web aplikasi menggunakan AngularJs (front-end) dan CodeIgniter (back-end) dengan tema **Daftar Komik** yang didalamnya terdapat halaman login sebagai tampilan awal dan halaman home sebagai tampilan utama, jadi ketika user melakukan pengisian username & password pada halaman login jika sesuai maka akan masuk kedalam halaman home, tetapi jika salah user akan tetap berada dihalaman login.

1. buat projek angular terlebih dahulu pada local disk C dengan peritnah 
```html
ng new project-uas
``` 
dan hasilnya kurang lebih seperti ini
![Screenshot (137)](https://user-images.githubusercontent.com/58629176/88521374-05515000-d01f-11ea-893a-be296e24362d.png)
2. install material design pada projek angular kita dengan perintah 
```html
ng add @angular/material
```
![Screenshot (138)](https://user-images.githubusercontent.com/58629176/88523265-dc7e8a00-d021-11ea-9d93-ad2cc4ea4bda.png)
3. buat component baru hapus, home, login, tambah dengan perintah
```html
ng g c login // untuk halaman login
ng g c home // untuk halaman home
ng g c tambah // untuk dialog tambah data
ng g c hapus // untuk dialog hapus
```
dan hasil foldernya akan seperti ini
![Screenshot (139)](https://user-images.githubusercontent.com/58629176/88528556-f96a8b80-d028-11ea-90cf-02916d3757fe.png)
4. buat file `material.ts` pada folder `app` lalu masukan code berikut
![image](https://user-images.githubusercontent.com/58629176/88531588-43ee0700-d02d-11ea-8242-68b3fe063a28.png)
![image](https://user-images.githubusercontent.com/58629176/88531612-4f413280-d02d-11ea-9f9d-a279c4bda39d.png)
5. setelah itu pada `app.module.ts` import module material design yg sudah kita buat sebelumnya
