## Muhammad azhar rizki / 1800016137 / Tekweb Lanjut B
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
5. setelah itu pada `app.module.ts` masukan code seperti berikut
![Screenshot (141)](https://user-images.githubusercontent.com/58629176/88544073-0dbb8200-d043-11ea-94a5-0dbf86037583.png)
6. atur routingnya seperti berikut
![Screenshot (143)](https://user-images.githubusercontent.com/58629176/88544077-0e541880-d043-11ea-9c92-1cfa0203b008.png)
7. pada `app.component.html` ubah jadi seperti ini
![Screenshot (144)](https://user-images.githubusercontent.com/58629176/88544080-0f854580-d043-11ea-97a6-c23e5ec6f10f.png)
8. codingan untuk `login.component.html` 
![Screenshot (145)](https://user-images.githubusercontent.com/58629176/88544082-101ddc00-d043-11ea-875e-396b848650d4.png)
9. tambahkan fungsi masuk pada `login.component.ts` seperti gambar berikut, ketika usernamenya _azhar_ dan passwordnya _1_ maka akn direct ke halaman home tetapi jika username dan password salah maka akan tetap berada pada halaman login
![Screenshot (146)](https://user-images.githubusercontent.com/58629176/88544086-114f0900-d043-11ea-897d-13c716958b64.png)
10. codingan untuk `login.component.css`
![Screenshot (147)](https://user-images.githubusercontent.com/58629176/88544038-05634700-d043-11ea-8074-d6e6270441f4.png)
11. tampilan halaman login
![login](https://user-images.githubusercontent.com/58629176/88545381-1ad97080-d045-11ea-8c0b-882c9cc71772.png)
12. codingan untuk `home.component.html`
![Screenshot (148)](https://user-images.githubusercontent.com/58629176/88544043-072d0a80-d043-11ea-877e-d0abfaf089e2.png)
13. codingan untuk `home.component.css`
![Screenshot (149)](https://user-images.githubusercontent.com/58629176/88544048-085e3780-d043-11ea-9167-cff7fce3dba4.png)
14. codingn untuk `home.component.ts`
![Screenshot (150)](https://user-images.githubusercontent.com/58629176/88544049-08f6ce00-d043-11ea-91a9-039af9255be4.png)
![Screenshot (151)](https://user-images.githubusercontent.com/58629176/88544051-098f6480-d043-11ea-8643-5944a441a280.png)
15. dan beginilah tampilan home
![home](https://user-images.githubusercontent.com/58629176/88545378-1a40da00-d045-11ea-87cc-dd15f53fb12e.png)
16. berikutnya kita ubah codingan tambah.component.html menjadi seperti berikut
![Screenshot (152)](https://user-images.githubusercontent.com/58629176/88544055-0a27fb00-d043-11ea-9d17-ccf4f7f13a42.png)
17. `tambah.component.css`
![Screenshot (153)](https://user-images.githubusercontent.com/58629176/88544059-0ac09180-d043-11ea-9b00-6f15675b6a05.png)
18. `tambah.component.ts`
![Screenshot (154)](https://user-images.githubusercontent.com/58629176/88544062-0b592800-d043-11ea-8246-47d9b77c7796.png)
19. tampilan dialog tambah
![dialog tambah](https://user-images.githubusercontent.com/58629176/88545371-18771680-d045-11ea-813c-8590f7064625.png)
20. berikutnya kita ubah `hapus.component.html` menjadi seperti ini 
![Screenshot (155)](https://user-images.githubusercontent.com/58629176/88544064-0bf1be80-d043-11ea-8e12-60aa53496193.png)
21. `hapus.component.css`
![Screenshot (156)](https://user-images.githubusercontent.com/58629176/88544067-0c8a5500-d043-11ea-8d31-b7b8bb20a41a.png)
22. `hapus.component.ts`
![Screenshot (157)](https://user-images.githubusercontent.com/58629176/88544070-0d22eb80-d043-11ea-9af2-bd5df1fd62d9.png)
23. tampilan dialog hapus komik
![dialog hapus](https://user-images.githubusercontent.com/58629176/88545382-1b720700-d045-11ea-86d3-280da8d3adbb.png)
24. setelah itu kita mulai membuat rest-api dengan framework codeIgniter, pertama kita buat database _project_uas_ dengan nama tabel komik dan sesuaikan kolomnya seperti dibawah ini
![image](https://user-images.githubusercontent.com/58629176/88547308-bb309480-d047-11ea-8ae2-3c04667ed7da.png)
25. selanjutnya config/database.php configurasikan menjadi seperti ini agar dapat membaca database project_uas
![Screenshot (163)](https://user-images.githubusercontent.com/58629176/88548378-38103e00-d049-11ea-8840-67bd26d27911.png)
26. kita buat controller baru bernama komik.php dan masukan codingan fungsi CRUD seperti berikut
![image](https://user-images.githubusercontent.com/58629176/88549610-b7ead800-d04a-11ea-97b5-172705c2fcc0.png)
27. jika sudah pada config/config.php ubah link base_url menjadi seperti ini
![Screenshot (166)](https://user-images.githubusercontent.com/58629176/88548374-36df1100-d049-11ea-94d6-fe0150effd68.png)
28. setelah itu kita integrasikan project angular yang sudah kita buat dengan rest-api yang sudah kita konfigurasi. pada project daftar komik kita buat services api dengan perintah
```html
 ng g service api
```
jika sudah tambah fungsi" berikut
![image](https://user-images.githubusercontent.com/58629176/88550638-16648600-d04c-11ea-8365-cd2f1b8930ef.png)
29. sebelumnya pastikan dulu mysql dan apache pada xampp sudah nyala lalu coba kita jalankan project_uas kita dengan perintah
```html
ng serve
```
![image](https://user-images.githubusercontent.com/58629176/88551399-04cfae00-d04d-11ea-95a8-a5902130feb3.png)
30. dan inilah testing web aplikasi kita
![image](https://user-images.githubusercontent.com/58629176/88551691-5841fc00-d04d-11ea-80df-de5e55569213.png)

***
Fungsi CRUD
* Create
![image](https://user-images.githubusercontent.com/58629176/88551899-99d2a700-d04d-11ea-96f4-7f0ee3d405ef.png)
* Read
![image](https://user-images.githubusercontent.com/58629176/88551691-5841fc00-d04d-11ea-80df-de5e55569213.png)
* Update
![image](https://user-images.githubusercontent.com/58629176/88552012-be2e8380-d04d-11ea-83a4-cd35a7e98aab.png)
* Delete
![image](https://user-images.githubusercontent.com/58629176/88552064-d1415380-d04d-11ea-8d85-6d636ec005dc.png)
