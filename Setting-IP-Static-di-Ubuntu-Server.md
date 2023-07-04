Untuk mengatur IP statis di Ubuntu Server, Anda perlu mengedit file konfigurasi jaringan. Berikut adalah langkah-langkah untuk melakukan pengaturan IP statis di Ubuntu Server:

1. Buka terminal di Ubuntu Server atau hubungkan melalui SSH.

2. Periksa nama antarmuka jaringan yang aktif dengan perintah berikut `ip a` atau `ifconfig`, anda akan melihat daftar antarmuka jaringan yang terhubung. Biasanya bernama "eth0" atau "enp0sX" (X adalah angka).

3. Buka file konfigurasi antarmuka jaringan dengan menggunakan editor teks seperti Nano atau Vim. Misalnya, untuk mengedit antarmuka "eth0", jalankan perintah berikut: `sudo nano /etc/netplan/00-installer-config.yaml`

isi Default dari 00-installer-config.yaml:

![image](https://github.com/ihsanhaaa/ubuntu-server/assets/64933556/8c2c347e-45a7-4d94-99cc-5a74050bcc8f)

Ubah menjadi:

![image](https://github.com/ihsanhaaa/ubuntu-server/assets/64933556/7ef93b7b-9afa-46a2-9b0a-b2249c8d7f78)

4. Terapkan konfigurasi jaringan dengan menjalankan perintah berikut: `sudo netplan apply`

5. Untuk memverifikasi bahwa pengaturan IP statis telah berhasil, jalankan perintah `ip a`


***


Sumber:

http://onnocenter.or.id/wiki/index.php/Teknik_Mengkonfigurasi_IP_address

https://chat.openai.com/


