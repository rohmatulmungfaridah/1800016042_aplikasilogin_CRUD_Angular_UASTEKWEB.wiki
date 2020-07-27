Welcome to the 1800016042_aplikasilogin_CRUD_Angular_UASTEKWEB wiki!
langkah langkah :

1.  Membuat nama projet dengan perintah (ng new nama project)

2.  Instal material design( ng add @angular/material) buat folder di app/material-design dengan nama matrial.ts seperti berikut
<img width="960" alt="1 1" src="https://user-images.githubusercontent.com/62323333/88571787-5df90b00-d068-11ea-893b-c033fdd69bc8.png">

3.  Membuat form login yaitu ada empat componet seperti bertikut.
<img width="960" alt="2" src="https://user-images.githubusercontent.com/62323333/88571788-5f2a3800-d068-11ea-9376-4b51b7989fb9.png">

4.  Membuat buku alamat (ng g c buku-alamat) dan membuat module buku alamat (ng g module buku-alamat)
<img width="960" alt="3" src="https://user-images.githubusercontent.com/62323333/88571794-605b6500-d068-11ea-8365-140e0d6de34c.png">

5.  Membuat tambah alamat di dalam folder buku alamat ( ng generate component buku-alamat/tambah-alamat) 
<img width="207" alt="4" src="https://user-images.githubusercontent.com/62323333/88571797-618c9200-d068-11ea-83fe-68caa5d16678.png">

6.  Membuat detail alamat di dalam folder buku alamat ( ng g c buku-alamat/detail-alamat) 
<img width="242" alt="5" src="https://user-images.githubusercontent.com/62323333/88571799-62252880-d068-11ea-8f4a-40f35514da8d.png">

7.  Membuat dialog konfirmasi di dalam folder buku alamat ( ng g c buku-alamat/dialog-konfirmasi) 
<img width="232" alt="6" src="https://user-images.githubusercontent.com/62323333/88571803-62bdbf00-d068-11ea-99b2-bcc2419f2892.png">

8.  Melakukan navigasi atau routing dari aplikasi angular yang berfungsi untuk menciptakan url baru yang nanti akan mengarahkan ke komponen tertentu. 
    pengaturan routing semuanya dilakukan di app-routing.module.ts
<img width="960" alt="7" src="https://user-images.githubusercontent.com/62323333/88571761-58032a00-d068-11ea-8b5b-9eeb0aa38b80.png">

9.  Membuat tampilan login pada login.component.html kemudian arahkan halaman login ke dashboard dengan perintah dibawah
<img width="960" alt="8" src="https://user-images.githubusercontent.com/62323333/88571766-59cced80-d068-11ea-9ecd-349eeceddd86.png">

10. Tampilan login pada output
![9](https://user-images.githubusercontent.com/62323333/88571770-5afe1a80-d068-11ea-9d22-629b4a148b56.jpeg)

11. Tampilan ketika sudah mengisi username dan password
![10](https://user-images.githubusercontent.com/62323333/88571777-5cc7de00-d068-11ea-9fe4-431cb2b82a28.jpeg)
