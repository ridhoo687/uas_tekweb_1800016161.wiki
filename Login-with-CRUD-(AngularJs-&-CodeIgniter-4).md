ARRIDHO RAMADHAN F/1800016161/ TEKWEBLANJUT B


1.buat projek angular terlebih dahulu pada local disk C 
![image](https://user-images.githubusercontent.com/62318150/88693944-1a66d580-d12a-11ea-9b98-d0ddb8045419.png)
2. install material design pada projek angular
![image](https://user-images.githubusercontent.com/62318150/88693959-1dfa5c80-d12a-11ea-964b-556e88935370.png)
3. buat component baru hapus, home, login, tambah 
![image](https://user-images.githubusercontent.com/62318150/88693971-218de380-d12a-11ea-8efe-4a777dad6aa8.png)
4. buat file material.ts pada folder app lalu masukan code berikut
![image](https://user-images.githubusercontent.com/62318150/88693993-2783c480-d12a-11ea-8a8e-5e36a1cec11e.png)
5. setelah itu pada app.module.ts masukan code seperti berikut
![image](https://user-images.githubusercontent.com/62318150/88694010-2eaad280-d12a-11ea-9593-557bd851af67.png)
6. atur routingnya seperti berikut
![image](https://user-images.githubusercontent.com/62318150/88694035-34081d00-d12a-11ea-8a14-d2cce1464b95.png)
7. pada app.component.html ubah jadi seperti ini
![image](https://user-images.githubusercontent.com/62318150/88694058-3a969480-d12a-11ea-9f0f-7a6c67572afb.png)
8. codingan untuk login.component.html
![image](https://user-images.githubusercontent.com/62318150/88694114-47b38380-d12a-11ea-8aaa-8cfd37bf9292.png)
9. tambahkan fungsi masuk pada login.component.ts
![image](https://user-images.githubusercontent.com/62318150/88694125-4da96480-d12a-11ea-83f4-ea08ef3e7d22.png)
10. codingan untuk login.component.css
![image](https://user-images.githubusercontent.com/62318150/88694141-526e1880-d12a-11ea-990f-c51b9b8d4d74.png)
11. tampilan halaman login
![image](https://user-images.githubusercontent.com/62318150/88694153-56019f80-d12a-11ea-815f-93cab4bf7b4a.png)
12. codingan untuk home.component.html
![image](https://user-images.githubusercontent.com/62318150/88694180-60239e00-d12a-11ea-8bdd-99846f047835.png)
13. codingan untuk home.component.css
![image](https://user-images.githubusercontent.com/62318150/88694200-6580e880-d12a-11ea-8134-ea9d54251abb.png)
14. codingn untuk home.component.ts
![image](https://user-images.githubusercontent.com/62318150/88694211-69ad0600-d12a-11ea-9121-9234b5c6d893.png)
15. dan beginilah tampilan home
![image](https://user-images.githubusercontent.com/62318150/88694219-6d408d00-d12a-11ea-93bc-f5476db62210.png)
16. berikutnya kita ubah codingan tambah.component.html menjadi seperti berikut
![image](https://user-images.githubusercontent.com/62318150/88694228-70d41400-d12a-11ea-867a-d95fa9c28214.png)
17. tambah.component.css
![image](https://user-images.githubusercontent.com/62318150/88694234-75003180-d12a-11ea-80c4-f2210fc8bafc.png)
18. tambah.component.ts
![image](https://user-images.githubusercontent.com/62318150/88694245-7893b880-d12a-11ea-98cd-a4ae0e929e8a.png)
19. tampilan dialog tambah
![image](https://user-images.githubusercontent.com/62318150/88694254-7cbfd600-d12a-11ea-8c38-70aaf65c3ed9.png)
20. berikutnya kita ubah hapus.component.html menjadi seperti ini
![image](https://user-images.githubusercontent.com/62318150/88694275-834e4d80-d12a-11ea-8349-c87cc4f33c6f.png)
21. hapus.component.css
![image](https://user-images.githubusercontent.com/62318150/88694415-b395ec00-d12a-11ea-9284-fd5b538deca4.png)
22. hapus.component.ts
![image](https://user-images.githubusercontent.com/62318150/88694449-bd1f5400-d12a-11ea-9db0-32e74d48737b.png)
23. tampilan dialog hapus komik
![image](https://user-images.githubusercontent.com/62318150/88694457-c1e40800-d12a-11ea-9e10-432cdcb11585.png)
24. setelah itu kita mulai membuat rest-api dengan framework codeIgniter, pertama kita buat database project_uas 
![image](https://user-images.githubusercontent.com/62318150/88694464-c6102580-d12a-11ea-8bd1-41bb415a6cf6.png)
25. selanjutnya config/database.php configurasikan menjadi seperti ini agar dapat membaca database project_uas
![image](https://user-images.githubusercontent.com/62318150/88694472-c9a3ac80-d12a-11ea-9369-cb01c2e142c2.png)
26. setelah itu kita integrasikan project angular yang sudah kita buat dengan rest-api yang sudah kita konfigurasi. pada project daftar buku jika sudah tambah fungsi" berikut
![image](https://user-images.githubusercontent.com/62318150/88694480-cdcfca00-d12a-11ea-865e-80b5f8a7a2b3.png)
27. sebelumnya pastikan dulu mysql dan apache pada xampp sudah nyala lalu coba kita jalankan project_uas
![image](https://user-images.githubusercontent.com/62318150/88694490-d1fbe780-d12a-11ea-85ce-b216e9091334.png)
