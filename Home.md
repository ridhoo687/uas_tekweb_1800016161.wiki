1.buat projek angular terlebih dahulu pada local disk C dengan peritnah ng new project-uas
![image](https://user-images.githubusercontent.com/62318150/88692122-e8ed0a80-d127-11ea-9c32-dacd68e0b8e8.png)

2. install material design pada projek angular kita dengan perintah ng add @angular/material![image](https://user-images.githubusercontent.com/62318150/88692128-ebe7fb00-d127-11ea-9e29-b0dee93d5abc.png)

3. buat component baru hapus, home, login, tambah dengan perintah
ng g c login // untuk halaman login
ng g c home // untuk halaman home
ng g c tambah // untuk dialog tambah data
ng g c hapus // untuk dialog hapus![image](https://user-images.githubusercontent.com/62318150/88692151-f2767280-d127-11ea-9083-519e8ed93af1.png)

4. buat file material.ts pada folder app lalu masukan code berikut![image](https://user-images.githubusercontent.com/62318150/88692173-f86c5380-d127-11ea-8780-800a44e0b8a7.png)

5. setelah itu pada app.module.ts masukan code seperti berikut![image](https://user-images.githubusercontent.com/62318150/88692204-002bf800-d128-11ea-808e-3fe5fc6fde01.png)
6. atur routingnya seperti berikut![image](https://user-images.githubusercontent.com/62318150/88692220-0621d900-d128-11ea-8656-86d2f798ac03.png)
7.  pada app.component.html ubah jadi seperti ini![image](https://user-images.githubusercontent.com/62318150/88692238-0c17ba00-d128-11ea-84c9-1d5b84104224.png)
8. codingan untuk login.component.html![image](https://user-images.githubusercontent.com/62318150/88692269-11750480-d128-11ea-93d9-0f8673999f4d.png)
9. tambahkan fungsi masuk pada login.component.ts![image](https://user-images.githubusercontent.com/62318150/88692286-176ae580-d128-11ea-8784-e7c1f2f258ce.png)
10. codingan untuk login.component.css![image](https://user-images.githubusercontent.com/62318150/88692297-1d60c680-d128-11ea-92a6-7207d82dee87.png)
11. tampilan halaman login![image](https://user-images.githubusercontent.com/62318150/88692311-22be1100-d128-11ea-8a69-225934a78782.png)
12. codingan untuk home.component.html![image](https://user-images.githubusercontent.com/62318150/88692371-30739680-d128-11ea-8f22-c334821de935.png)
13. codingan untuk home.component.css![image](https://user-images.githubusercontent.com/62318150/88692350-2c477900-d128-11ea-9056-5655a8807f72.png)
14. codingn untuk home.component.ts![image](https://user-images.githubusercontent.com/62318150/88692399-35d0e100-d128-11ea-9302-23145221b240.png)
15. dan beginilah tampilan home![image](https://user-images.githubusercontent.com/62318150/88692430-3cf7ef00-d128-11ea-9110-ea310ed158f0.png)
16. berikutnya kita ubah codingan tambah.component.html menjadi seperti berikut![image](https://user-images.githubusercontent.com/62318150/88692412-38cbd180-d128-11ea-8bf8-214e3a3f3576.png)
17. tambah.component.css![image](https://user-images.githubusercontent.com/62318150/88692489-500abf00-d128-11ea-9669-3630e7208ebe.png)
18. tambah.component.ts![image](https://user-images.githubusercontent.com/62318150/88692503-54cf7300-d128-11ea-9c96-6f5a5b8e7a6d.png)
19. tampilan dialog tambah![image](https://user-images.githubusercontent.com/62318150/88692517-5a2cbd80-d128-11ea-9100-fd501d3b7d14.png)
20. berikutnya kita ubah hapus.component.html menjadi seperti ini![image](https://user-images.githubusercontent.com/62318150/88692464-47b28400-d128-11ea-8702-06a5fcd6bef0.png)
21. hapus.component.css![image](https://user-images.githubusercontent.com/62318150/88692563-66187f80-d128-11ea-8685-284d3e891896.png)
22. hapus.component.ts![image](https://user-images.githubusercontent.com/62318150/88692534-5dc04480-d128-11ea-900a-36f34df774ba.png)
23. tampilan dialog hapus![image](https://user-images.githubusercontent.com/62318150/88692585-70d31480-d128-11ea-872a-796f37b5bfc6.png)
24. setelah itu kita mulai membuat rest-api dengan framework codeIgniter, pertama kita buat database project_uas dengan nama tabel komik dan sesuaikan kolomnya seperti dibawah ini![image](https://user-images.githubusercontent.com/62318150/88692646-834d4e00-d128-11ea-9469-5be05b9303e6.png)


