# Berikut ini penjelasan singkat untuk tiap masalah pada 10 masalah yang diberikan
### Problem 1 - Membuat object 2D berbentuk lingkaran/bola di tengah layar
Untuk masalah ke-1, kita tinggal memasukkan sebuah gameobject 2d ke dalam scene di unity melalui hierarchy window. Klik kanan pada hierarchy > 2D Object > Sprite. Selanjutnya, dalam inspector mode kita ganti spritenya menjadi Knob (Asset bawaan dalam unity berbentuk lingkaran/titik berwarna putih) lalu kita sesuaikan dengan warna yang diinginkan misalnya warna hitam mengikuti contoh tampilan di modul course.

### Problem 2 - Membuat object bola bergerak dengan kecepatan konstan
Masalah ke-2 adalah membuat gameobject sebelumnya yang sudah dibuat agar memiliki kemampuan untuk bergerak secara konstan ke suatu arah tertentu. Disini, solusi yang dapat diberikan adalah salah satunya dengan menambahkan rigidbody ke object tersebut dan membuat script baru bernama PlayerController.cs lalu isi script tersebut dengan class method Awake() dan FixedUpdate(). Untuk lengkapnya bisa dilihat pada script di branch dev2. Alasan memilih penggunaan rigidbody ketimbang transform karena pada problem berikutnya rigidbody komponen akan digunakan untuk dapat mengontrol gerakan object dari input player.

### Problem 3 - Menambahkan kotak diluar bola dan membuatnya dapat memantulkan bola
Untuk masalah ini, kita tambahkan rigidbody dan box collider di gameobject border area dan pada bola kita tambahkan physics material 2d ke dalam komponen circle collider. Dan pada script PlayerController.cs kita ubah dari menggunakan attribute rigidbody2d move position ke rigidbody2d AddForce serta mengubah type rigidbody dari kinematic ke dynamic di gameobject bola/player kita. *catatan: Ada sedikit kesalahan teknis saat migrasi ke branch 4 sehingga solution 4 ikut ke upload di branch dev3

### Problem 4 - Menambahkan input pada object bola
Kita modifikasi script PlayerController.cs dan tambahkan BallMovement.cs sebagai script untuk scene sebelumnya yang tidak memakai input.

### Problem 5 - Variasi movement player/object bola
Kita tambahakn variasi dengan membuat script baru PlayerControllerClick.cs sebagai script untuk menggerakkan player dengan menggunakan cursor.

### Problem 6 - Spawning GameObject
Buat sebuah prefabs terlebih dahulu, dalam game yang saya buat terdapat 5 macam square yang memilik warna hijau, kuning, merah, biru, dan ungu. Setelah prefabs dibuat, kita tambahkan gameobject collectibles sebagai parent untuk menampung clone prefabs yang kita buat. Setelah itu, tambahkan script SpawnItems.cs sebagai component gameobject collectibles.

### Kesimpulan
Penjelasan yang diberikan adalah menurut pandangan peserta sebagai newbie yang masih perlu banyak belajar! Maka jika ada kesalahan atau ketidaktepatan di dalam penjelasan mohon berkenan untuk dikoreksi.