Langkah-langkah dalam membuat Sistem Login

1. Membuka alamat https://codeigniter.com/download, kemudian download file CodeIgniter 4

2. Jika sudah kemudian kita cek terlebih dahulu versi php yang ada pada laptop kita masing-masing, karena CodeIgniter 4 ini membutuhkan php minimal 7.2. Maka dari itu dilakukan pengecekkan agar mengetahui php pada laptop kita versi berapa. Kemudian tuliskan perintah seperti di bawah ini

   ![1](https://user-images.githubusercontent.com/62317649/86524710-3cad6080-bea8-11ea-9ac8-f7ccb13d5d66.PNG)

3. Kemudian cek pada web browser dengan menuliskan alamat localhost/namafolder/namafile. Seperti di bawah ini saya tuliskan perintah localhost/test/cek.php

   ![image](https://user-images.githubusercontent.com/62317649/86524778-ea207400-bea8-11ea-8d19-eba5f5056c61.png)
   
   Dengan hal tersebut kita mengetahui bahwa laptop saya memiliki php versi 7.3.9

4. Jika sudah kemudian file tersebut diekstrak dan dipindahkan ke folder C:\xampp\htdcos dan namai folder tersebut **Login**

   ![2](https://user-images.githubusercontent.com/62317649/86524877-39b36f80-beaa-11ea-893a-b3c333f3e602.PNG)
      
5. Lalu setelah diinstal dicek **Login** tersebut versi berapa pada cmd dengan menuliskan perintah C:\xampp\htdcos\Login>C:\xampp\php\php spark serve

   ![image](https://user-images.githubusercontent.com/62317649/86524959-edb4fa80-beaa-11ea-9f24-23c71ac373a0.png)

6. Dengan informasi tersebut berarti CodeIgniter versi 4.0.3 sudah terinstall, maka pada link localhost:8080 akan seperti di bawah ini

   ![image](https://user-images.githubusercontent.com/62317649/86246200-cf15e180-bbd4-11ea-83a8-785bed6f0a03.png)

   Bisa juga dicek dengan menuliskan alamat localhost/login/

   ![3](https://user-images.githubusercontent.com/62317649/86525023-b561ec00-beab-11ea-8c74-e70ce7837c26.PNG)

   Kemudian klik public, maka akan menampilkan seperti di bawah ini:

   ![image](https://user-images.githubusercontent.com/62317649/86525038-e17d6d00-beab-11ea-831b-744faf6a0b74.png)

7. Jika sudah, kita siapkan database. Beri nama database dengan **login_db** dengan isi variabel berupa email(PrimaryKey), password, firstname, lastname, date_created, dan date_update. Dengan isian seperti di bawah ini:

   ![image](https://user-images.githubusercontent.com/62317649/86525385-bd705a80-beb0-11ea-9aad-df232971f744.png)

8. Kemudian kita buka text editor, buka folder **Login** pilih *app*, kemudian pilih *config* dan buka file App.php. Setelah dibuka kemudian isi pada public.$baseURL diubah seperti di bawah ini:

   ![image](https://user-images.githubusercontent.com/62317649/86525236-cceea400-beae-11ea-93f8-f6396b4a9314.png)

9. Jika sudah, kemudian ubah juga pada bagian public $indexPage yang diubah pada 'index.php' diubah menjadi seperti di bawah ini dan jangan lupa untuk save.

   ![image](https://user-images.githubusercontent.com/62317649/86525310-a8df9280-beaf-11ea-9e76-5d8c5b937c9d.png)

10. Lalu setelah mengatur di App.php, kita atur lagi pada file Database.php . Masih dalam file *Config*. Yang kita ubah pada bagian public $default yang akan menjadi seperti di bawah ini yang sudah diisikan sesuai dengan pengaturan.

    ![image](https://user-images.githubusercontent.com/62317649/86525361-636f9500-beb0-11ea-8509-6cdd93d758cc.png)

    Pada bagian username kita isikan 'root', dan bagian database kita isikan sesuai dengan nama database yang telah dibuat, kalau saya isikan dengan 'login_db'.

11. Jika sudah, kita beralih pada file env. Pada file tersebut kita akan me-rename dengan menambahkan titik di depannya menjadi **.env**

    ![image](https://user-images.githubusercontent.com/62317649/86525439-48e9eb80-beb1-11ea-8475-b9256fc49222.png)

12. Lalu kita ubah # CI_ENVIRONMENT = production menjadi CI_ENVIRONMENT = production dengan kata lain menghapus #-nya. Maka akan menjadi seperti di bawah ini:

    ![image](https://user-images.githubusercontent.com/62317649/86525469-ba299e80-beb1-11ea-9f2b-5df30dd1df6e.png)

13. Kemudian kita mendownload templates terlebih dahulu pada link https://github.com/stisla/stisla. Jika sudah kita ekstrak file tersebut maka akan terdapat isi folder dari folder ekstrak-an tersebut.

    
   