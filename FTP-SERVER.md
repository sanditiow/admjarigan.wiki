-> Instalasi FTP Server

apt-get install proftpd

apt-get install pure-ftpd

apt-get install vsftpd

-> Masuk FTP Server

Download software FTP client seperti Winscp atau Filezilla

FTP Secara Default Login Menggunakan Linux Account

-> Membuat FTP Account

Secara default semua user pada linux mempunya FTP account, untuk menambahkan user bisa menggunakan perintah seperti dibawah

adduser username

Lalu akan diminta memasukkan password dan identitas lainnya, setelah itu directory user tersebut ada di cd /home/username

-> Cara Remote Menggunakan FTP

Dengan menggunakan aplikasi Puty Client dapat me remote server berbasis CLI, hanya dengan memasukan IP Server dan Port FTP nya diaplikasi Puty dan Server pun dapat diremote oleh Client.

Contoh Masukan IP Server 192.168.5.5 Port 22 diaplikasi Puty -> untuk FTP port yang dipake 22

 Pages 8
Find a Page…
Home
DNS Server
FTP Server
Network Administration Tools
Proxy Server
SFTP Server
SSH Server
Telnet Server
Clone this wiki locally
https://github.com/GaniGunawan/Administrasi_Jaringan.wiki.git
© 2019 GitHub, Inc.