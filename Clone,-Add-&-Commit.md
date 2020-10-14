## Prerequisite / Persyaratan
1. **Akun GitHub** (jika belum punya silahkan daftar). Akun ini dipakai untuk:
- Autentikasi dalam pemakaian sistem VCS Git, 
- *forking repository* user GitHub lain,
- dan aktivitas dalam GitHub lainnya.
2. **PC** (Laptop / Desktop Computer / Macbook), dipakai untuk melakukan *Gitting* (aktivitas dalam Git & GitHub).
3. **Git-SCM**, dibutuhkan aplikasi semacam [Git-SCM](https://git-scm.com/) yang sudah terinstall di PC kalian untuk aktivitas Gitting.
4. **Koneksi internet**. Untuk terhubung ke GitHub harus dalam kondisi *online*.
5. **File-file** yang nantinya akan disimpan di GitHub. Format untuk file yang akan dikumpul silahkan lihat [disini](https://github.com/farhanr/labpp20/wiki/Format-folder-&-file).
6. **Niat** hahahah,  *good thing starts with a good will*.

## Persiapan
Anggap kelima syarat diatas sudah terpenuhi.
### A. Forking
Forking bertujuan untuk menduplikasi repo dari akun saya ke repo kalian. Caranya:
1. Buka [repository labpp20](https://github.com/farhanr/labpp20/) saya.
2. Disebelah kanan atas terdapat 3 tombol, klik tombol **Fork**.<br/>![](https://github.com/aan1508/tutor-files/blob/master/Screenshot%20from%202019-09-16%2000-11-28.png)
3. Tunggu beberapa saat, kalian akan dialihkan ke halaman repository. Jika pada kiri atas ada tampilan **username-kalian/labpp20** seperti berikut, berarti kalian sudah berhasil `fork` repository labpp20 dari github saya.<br/>
![](https://github.com/aan1508/tutor-files/blob/master/aa.png)<br/>
4. Lanjut ke step B untuk Cloning repository!

### B. Cloning 
Cloning/Kloning sebuah repository bertujuan untuk membuat repo labpp20 lokal didalam PC dari repo labpp20 yang ada di akun GitHub kalian.
1. Buka file-explorer, arahkan ke suatu folder dimana repository labpp20 dari github kalian akan disimpan. <br/>Disini saya membuat folder bernama `Git` pada drive D:, setelah itu buka folder `Git`.<br/>
![](https://github.com/aan1508/tutor-files/blob/master/ac.png)<br/>
2. Setelah folder `Git` dibuka, tekan `CTRL+L` , ketikkan `cmd` lalu tekan `Enter`. Akan terbuka sebuah terminal/cmd.<br/>
![](https://github.com/aan1508/tutor-files/blob/master/ad.png)<br/>
3. Setting konfigurasi Git agar terkoneksi akun kalian, ketikkan kedua *command line* berikut:<br/>
- `git config --global user.name "username-github-kalian"`.
- `git config --global user.email "email@github.kalian"`.
4. Untuk memulai cloning, buka repository labpp20 yang sudah di-fork tadi (github.com/username-kalian/labpp20). Pada bagian kanan atas, klik *Code > Clone*, lalu `copy` link yang ada didalamnya. i.e. `https://github..../labpp20.git`<br/>
![](https://github.com/aan1508/tutor-files/blob/master/ab.png)
5. Kembali ke terminal cmd yang dibuka tadi, lakukan cloning dengan mengetikkan *command line* berikut:<br/>
`git clone link-yg-tadi-dicopy`.<br/>
![](https://github.com/aan1508/tutor-files/blob/master/ae.png)
6. Jika sudah selesai seperti gambar dibawah, cek direktori kalian. Jika sudah ada folder `labpp20`, berarti kalian sudah berhasil mengcloning repository labpp20 kalian dari GitHub ke folder Git!<br/>
![](https://github.com/aan1508/tutor-files/blob/master/af.png)<br/>
![](https://github.com/aan1508/tutor-files/blob/master/ag.png)<br/>
7. Buka folder `labpp20` tadi, akan muncul sebuah folder NIM `H071171527`, sekarang *rename** folder tersebut menjadi NIM kalian.<br/>
(Folder NIM `H071171527` yang tadi berisikan folder `praktikum-1` yang didalamnya terdapat file `latihan-1.java`), silahkan delete file tersebut.
8. Selanjutnya adalah mengumpulkan tugas!

## Mengumpulkan Tugas
### C. Add & Commit 
Add & Commit disini maksudnya adalah menambahkan file-file tugas ke *staging area*, dan meng-commit-nya secara lokal
1. Buka terminal/cmd seperti cara pada langkah B-2. Buka folder **labpp20** lalu tekan `CTRL+L` , ketikkan `cmd` lalu tekan `Enter`.
3. Tambahkan file tugas-tugas yang kalian kerjakan ke *staging area*, ketikkan `git add *` lalu tekan `Enter`.
4. Selanjutnya commit file yang tadi di-add, ketikkan `git commit -m "pesan-kalian"` lalu tekan `Enter`. Isikan pesan didalam tanda kutip sebagai pesan saat commit file.<br/>
contoh: `git commit -m "tugas praktikum 1"`
5. Selanjutnya adlah proses Push, Pushing berguna agar file yang kalian kerjakan secara lokal tersedia di situs github.com secara online.

### D. Push!
Perintah push digunakan agar repo labpp20 lokal (di PC) sinkron dengan repo di labpp20 GitHub kalian.
1. Pada terminal git, ketikkan *command line* berikut: `git push origin master`.
2. Saat proses push, kadang kalian akan diminta untuk mengisi username & password. Jika terjadi, silahkan login terlebih dahulu.
Setelah selesai, file yang tadi dikumpul akan ada di repo labpp20 GitHub kalian.
3. File tugas sudah di-up ke repo GitHub labpp20 kalian. Tetapi agar isi repo ini tergabung ke repo labpp20 saya, maka kalian harus melakukan pull request!

### E. Pull Request
Pull request dilakukan agar isi repo labpp20 kalian setara dengan isi repo labpp20 saya, atau sebaliknya. Pada kasus ini: kalian sudah mengumpulkan file ke repo labpp20, tetapi repo labpp20 milik saya belum menerima file yang dikumpul tadi. <br/>
1. Buka repo labpp20 akun kalian, di bagian kiri atas pada tab pull request, klik **New pull request** <br/>
2. Sisipkan judul *pull request* serta pesan *pull request*.<br/>
4. Setelah semua selesai, kalian tinggal menunggu pull request kalian diterima oleh saya untuk digabungkan bersama folder NIM lainnya.<br/>
![](https://github.com/aan1508/tutor-files/blob/master/AJ.png)



> Jika kurang jelas, saya **memaksa** untuk ditanyakan ke saya