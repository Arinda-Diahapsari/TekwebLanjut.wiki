Untuk membuat Form Login yang pertama harus kita lakukan yaitu mendownload CodeIgniter 4 dan jangan lupa buka xampp dan nyalakn mysql dan apache, Jika sudah mendownload CodeIgniter ekstrak filenya lalu pindahkan ke xampp/htdocs dan ganti file dengan nama ci4App. Untuk melihat apakah sudah terinstall buka command prompt lalu masukkan perintah php spark serve. CodeIgniter itu sendiri merupakan framework PHP untuk membangun aplikasi berbasis web.
![image](https://user-images.githubusercontent.com/62322498/87139178-be96f280-c2c9-11ea-81a2-68598cce41f9.png)

setelaha itu akan muncul local hostnya lalu search maka muncul seperti ini.

![image](https://user-images.githubusercontent.com/62322498/87139217-c8205a80-c2c9-11ea-84f9-36e6cd72d46f.png)

Kemudian buatlah database seperti biasanya.

![image](https://user-images.githubusercontent.com/62322498/87139353-09186f00-c2ca-11ea-83bc-8808cb4b0b0e.png)

Kemudian untuk memanggil database yang sudah dibuat sebelumnya, kita buka file database.php yang terdapat pada config lalu masukkan seperti dibawah ini.


![image](https://user-images.githubusercontent.com/62322498/87139549-5dbbea00-c2ca-11ea-9c31-5c89b28a2eee.png)
![image](https://user-images.githubusercontent.com/62322498/87139618-7f1cd600-c2ca-11ea-8f10-767b26bc3570.png)

outputnya akan seperti ini.

![image](https://user-images.githubusercontent.com/62322498/87139661-8c39c500-c2ca-11ea-8ce0-06c99e487ec1.png)
![image](https://user-images.githubusercontent.com/62322498/87139728-a07dc200-c2ca-11ea-958c-77530be6adbb.png)
![image](https://user-images.githubusercontent.com/62322498/87152780-87800b80-c2e0-11ea-9637-711ebb8a2d3d.png)
![image](https://user-images.githubusercontent.com/62322498/87152806-9797eb00-c2e0-11ea-93c6-87a2e955e27b.png)
![image](https://user-images.githubusercontent.com/62322498/87152818-9c5c9f00-c2e0-11ea-8047-6539edb4d274.png)
![image](https://user-images.githubusercontent.com/62322498/87152841-a1b9e980-c2e0-11ea-98ae-80921aa28c5f.png)
![image](https://user-images.githubusercontent.com/62322498/87152853-a67e9d80-c2e0-11ea-999b-94416f3a54f3.png)

![image](https://user-images.githubusercontent.com/62322498/87152869-ada5ab80-c2e0-11ea-91dd-29fbaf445f22.png)

Jika kita masukkan database alamat email dan password yang sudah kita buat maka ketika disubmit akan masuk kehalaman berikutnya seperti dibawah ini

![image](https://user-images.githubusercontent.com/62322498/87153202-49cfb280-c2e1-11ea-9d48-9ab689a29160.png)
![image](https://user-images.githubusercontent.com/62322498/87153332-813e5f00-c2e1-11ea-929e-5b626b3d62bd.png)

Dan ketika di klik logout maka akan kembali ke halaman login

![image](https://user-images.githubusercontent.com/62322498/87153388-974c1f80-c2e1-11ea-874d-3f15806abb1b.png)




