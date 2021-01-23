# User Journey Registrasi 
1. Masuk ke Homepage
2. Klik menu materi -> List Materi -> Pilih Materi-> Sylabus dan list modul
3. Materi yang harus login bisa diklik kemudian ada pesan khusus dan form login (utama) / register
4. Field Register
5. Dibagi dua step:
6. Step Pertama Registrasi Email Form ( email, password (length 8 alphanumeric) password visibility, confirm password, google captcha)
7. Konfirmasi email (nomor 5)
8. Step Kedua Complete Profil Form (Nama, usia, interest (multiple choice), pendidikan terakhir(pilihan) (optional), Kota Domisili(tulisan)) → Opsional (bisa diisi nanti)
9. Halaman info untuk verifikasi (Saya sudah verifikasi) 
10. Jika belum verifikasi tapi klik Saya sudah verifikasi, maka akan balik ke halaman ini dengan error message
11. Jika sudah melakukan verifikasi, namun tidak mengklik “Saya sudah verifikasi”, maka verifikasi dinyatakan berhasil
12. Link verifikasi email (harus melakukan verifikasi baru bisa lihat materi) redirect ke latest page (BE sekaligus cek untuk auto login)
13. Setelah register, auto login

# User Journey Login
1. Login (email, dan password) bisa detect caps lock, password visibility
2. Pembatasan salah email atau dan password sebanyak 5 kali banned selama 10 menit, pakai captcha (captcha hidden)
3. Forgot Password, masukin email (yang sudah terdaftar) klik oke, halaman info untuk cek email,  kemudian klik link di email redirect ke form ganti password (new n confirm password) klik oke, redirect login form 

# User Journey Dashboard User
1. Setelah login sukses, akan masuk ke halaman dashboard user.
2. Dashboard akan menampilkan list materi yang belum diselesaikan (jika di-klik akan masuk ke halaman materi nya), menampilkan info profile (ada navigasi Edit Profile)
3. Jika ada fitur berbayar akan muncul di dashboard


# User Journey Materi Page
1. Masuk ke halaman list materi (ada filtering materi, search by judul dan content tapi prioritas judul)
2. Pilih salah satu materi
3. Materi Basic akan dibagi menjadi beberapa part (Contoh : Python Basic Part I, Part II)
4. Masuk ke halaman syllabus dan terdapat link modul(clickable dan ada beberapa link modul yg diwajibkan untuk login)
5. Halaman modul (bisa tracking modul terakhir yang dibuka), ada challenge di modul tertentu
6. Di modul terakhir: Final Challenge
8. jika sudah selesai, akan muncul Pop up congrats dan button Learn More (redirect ke list materi), dan button share to socmed.

# User Journey Blog
1. Masuk ke halaman list blog (ada filtering by category dan tag) -> tidak perlu login
2. Klik salah satu judul
3. Masuk ke halaman content blog
4. Bisa isi komentar, like, share
5. Ada recommendation related content blog

# User Journey FAQ
1. Masuk ke halaman FAQ (bisa search)
2. Ada navigasi section, bisa ada sub-section (tergantung perlu ada penjelasan atau ga)
3. List FAQ, dalam bentuk collapse, ada button Contact Us untuk Still have question
4. Button contact us redirect ke form contact us
5. Isi form contact us :
* Nama, Email, Type Pesan, Isi Pertanyaan, Google Captcha, button Send
* Jika sudah login, nama dan email akan autofill dan editable.


# User Journey About Us
1. Masuk halaman about us
* Intro
* Team
* Mission/ Vision
* Bikin talenta yang berbakat bisa memiliki skill jadi bisa dapet kerja dan jenjang karir bagus
* Menyalurkan talent yang sudah dilatih
* Banyak project software development sebagai penyaluran talent yang sudah dilatih (kerjasama lembaga)
* Create software development universe (industry)


# User Journey Privacy and Policy 
* Masuk ke halaman privacy and policy (ada last updated)

# User Journey Terms and Cond
* Masuk ke halaman terms and cond(ada last updated)

# User Journey Homepage 
* Logo, navigasi, Signin signup
* Jargon
* Road map
* List Course (Get Started)
* Footer
