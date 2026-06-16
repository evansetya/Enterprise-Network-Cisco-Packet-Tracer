# Project Documentation

## 1. Pendahuluan

Dokumen ini berisi penjelasan lengkap mengenai project **Enterprise Network Infrastructure Simulation using Cisco Packet Tracer**.

Project ini dibuat sebagai bagian dari proses belajar di bidang jaringan komputer sekaligus menjadi portofolio pribadi. Seluruh konfigurasi dilakukan menggunakan Cisco Packet Tracer dengan tujuan untuk memahami bagaimana sebuah jaringan perusahaan dirancang, dikonfigurasi, dan diuji sebelum diterapkan pada lingkungan nyata.

Topologi yang digunakan terdiri dari dua lokasi, yaitu **Head Office (HQ)** dan **Branch Office**, yang saling terhubung melalui jaringan WAN. Masing-masing lokasi memiliki perangkat jaringan, client, serta layanan yang saling berkomunikasi melalui konfigurasi routing yang telah dibuat.

---

# 2. Tujuan Project

Project ini dibuat dengan beberapa tujuan, yaitu:

- Melatih kemampuan dalam merancang topologi jaringan.
- Memahami konfigurasi perangkat Cisco.
- Mengimplementasikan VLAN pada jaringan enterprise.
- Menghubungkan beberapa jaringan menggunakan OSPF.
- Mengimplementasikan layanan jaringan seperti DHCP, DNS, dan FTP.
- Mengamankan perangkat menggunakan SSH dan Port Security.
- Melakukan pengujian konektivitas antar perangkat.
- Menyusun dokumentasi project sebagai bagian dari portofolio.

---

# 3. Gambaran Topologi

Topologi pada project ini dibagi menjadi dua lokasi utama, yaitu Head Office (HQ) dan Branch Office.

Head Office berfungsi sebagai pusat jaringan yang menyediakan beberapa layanan utama seperti DHCP, DNS, dan FTP Server. Selain itu, pada lokasi ini juga terdapat Multilayer Switch yang digunakan untuk melakukan Inter-VLAN Routing sehingga setiap VLAN dapat saling berkomunikasi.

Branch Office memiliki jaringan yang lebih sederhana, namun tetap menerapkan konsep yang sama agar seluruh perangkat dapat berkomunikasi dengan Head Office melalui jaringan WAN.

Seluruh router dihubungkan menggunakan protokol routing dinamis OSPF sehingga proses pertukaran informasi routing dapat dilakukan secara otomatis.

---

# 4. Perangkat yang Digunakan

Project ini menggunakan beberapa perangkat yang tersedia pada Cisco Packet Tracer.

## Router

Router digunakan untuk menghubungkan jaringan yang berbeda serta meneruskan paket data antar lokasi melalui jaringan WAN.

## Multilayer Switch

Multilayer Switch digunakan untuk melakukan Inter-VLAN Routing sehingga komunikasi antar VLAN dapat berjalan dengan baik.

## Access Switch

Access Switch digunakan untuk menghubungkan komputer client ke dalam jaringan sesuai dengan VLAN masing-masing.

## Server

Server digunakan untuk menyediakan layanan jaringan seperti:

- DHCP Server
- DNS Server
- FTP Server

## Wireless Access Point

Access Point digunakan agar perangkat wireless dapat terhubung ke jaringan perusahaan.

## Client

Client digunakan sebagai perangkat pengguna untuk melakukan pengujian layanan jaringan, seperti memperoleh IP Address, mengakses FTP Server, melakukan ping, dan menguji koneksi DNS.

---

# 5. Teknologi yang Diimplementasikan

Pada project ini diterapkan beberapa teknologi jaringan, yaitu:

- VLAN
- Trunk
- Inter-VLAN Routing
- OSPF
- WAN
- DHCP
- DNS
- FTP
- SSH
- Port Security
- Wireless Network

Seluruh teknologi tersebut saling mendukung agar jaringan dapat berjalan sesuai kebutuhan perusahaan.

---

# 6. Alur Komunikasi Jaringan

Secara umum, proses komunikasi pada jaringan berjalan sebagai berikut:

1. Client terhubung ke Access Switch.
2. Access Switch meneruskan data ke Multilayer Switch.
3. Multilayer Switch melakukan proses Inter-VLAN Routing apabila tujuan berada pada VLAN yang berbeda.
4. Jika tujuan berada pada lokasi lain, paket akan diteruskan ke Router.
5. Router menggunakan OSPF untuk menentukan jalur terbaik menuju jaringan tujuan.
6. Paket dikirim melalui jaringan WAN menuju lokasi tujuan.
7. Perangkat tujuan menerima paket dan memberikan balasan kepada client.

Dengan alur tersebut, seluruh perangkat pada jaringan dapat saling berkomunikasi meskipun berada pada lokasi yang berbeda.

---

# 7. Implementasi VLAN

VLAN (Virtual Local Area Network) diterapkan untuk membagi jaringan berdasarkan divisi sehingga setiap kelompok perangkat berada pada broadcast domain yang berbeda.

Pada project ini, konfigurasi VLAN dilakukan pada **Multilayer Switch** di Head Office dan Branch Office. Setiap VLAN digunakan sesuai dengan kebutuhan jaringan dan dihubungkan melalui trunk agar dapat melewati antar perangkat switch.

Penerapan VLAN berhasil dilakukan dan setiap client dapat terhubung ke VLAN yang sesuai.

### Hasil Konfigurasi

- ![Konfigurasi VLAN pada MLS Head Office](../screenshots/vlan-hq-mls.png)
- ![Konfigurasi VLAN pada MLS Branch Office](../screenshots/vlan-branch-mls.png)

---

# 8. Implementasi Inter-VLAN Routing

Untuk mendukung komunikasi antar VLAN, setiap VLAN dikonfigurasi menggunakan **Switch Virtual Interface (SVI)** pada Multilayer Switch.

Setiap interface VLAN diberikan alamat IP yang berfungsi sebagai **default gateway** bagi perangkat pada VLAN tersebut.

Konfigurasi ini memungkinkan perangkat yang berada pada VLAN yang berbeda dapat saling berkomunikasi melalui proses Inter-VLAN Routing.

### Hasil Konfigurasi

-![IP Interface MLS Head Office](../screenshots/ip-interface-mls-hq.png)
-![IP Interface MLS Branch Office](../screenshots/ip-interface-mls-branch.png)

---

# 9. Implementasi Routing OSPF

Komunikasi antara Head Office dan Branch Office dilakukan menggunakan protokol routing dinamis **OSPF (Open Shortest Path First)**.

Setelah konfigurasi selesai, seluruh router berhasil membentuk hubungan **neighbor** sehingga informasi routing dapat dipertukarkan secara otomatis.

Keberhasilan konfigurasi juga dibuktikan dengan tabel routing pada masing-masing router yang telah berisi informasi jaringan dari lokasi lain.

### Hasil Konfigurasi

#### IP Interface Router

- ![Router HQ](../screenshots/ip-interface-router-hq.png)
- ![Router WAN](../screenshots/ip-interface-router-wan.png)
- ![Router Branch](../screenshots/ip-interface-router-branch.png)

#### Routing Table

- ![Routing HQ](../screenshots/routing-table-router-hq.png)
- ![Routing WAN](../screenshots/routing-table-router-wan.png)
- ![Routing Branch](../screenshots/routing-table-router-branch.png)

### OSPF Neighbor

- ![OSPF HQ](../screenshots/ospf-neighbor-hq.png)
- ![OSPF WAN](../screenshots/ospf-neighbor-wan.png)
- ![OSPF Branch](../screenshots/ospf-neighbor-branch.png)

---

# 10. Implementasi DHCP

DHCP digunakan untuk memberikan alamat IP kepada client secara otomatis.

Client tidak perlu lagi melakukan konfigurasi IP Address secara manual karena seluruh informasi jaringan seperti:

- IP Address
- Subnet Mask
- Default Gateway
- DNS Server

diberikan secara otomatis oleh DHCP Server.

Seluruh client pada project ini berhasil memperoleh IP Address sesuai dengan jaringan masing-masing.

### Hasil Konfigurasi

- ![DHCP Client IT](../screenshots/dhcp-it-client.png)
- ![DHCP Client HR](../screenshots/dhcp-hr-client.png)
- ![DHCP Client Finance](../screenshots/dhcp-finance-client.png)
- ![DHCP Client Sales](../screenshots/dhcp-sales-client.png)
- ![DHCP Client Marketing](../screenshots/dhcp-marketing-client.png)

---

# 11. Implementasi DNS

DNS (Domain Name System) digunakan agar client dapat mengakses server menggunakan nama domain tanpa harus mengingat alamat IP.

Pada project ini dibuat beberapa record DNS yang mengarah ke server yang tersedia.

Setelah konfigurasi selesai, client berhasil melakukan pengujian menggunakan nama domain dan server dapat diakses dengan baik.

Implementasi DNS menunjukkan bahwa proses translasi nama domain ke alamat IP berjalan sesuai dengan yang diharapkan.

### Hasil Konfigurasi

- ![DNS Resolution](../screenshots/dns-resolution.png)

---

# 12. Implementasi FTP

FTP Server digunakan sebagai media penyimpanan dan transfer file di dalam jaringan.

Pengguna dapat melakukan login menggunakan akun yang telah dibuat pada server kemudian mengakses file yang tersedia.

Pada saat pengujian, proses login dan akses file berhasil dilakukan tanpa kendala.

Hal ini menunjukkan bahwa layanan FTP telah berjalan dengan baik.

### Hasil Konfigurasi

- ![FTP Login](../screenshots/ftp-login.png)

---

# 13. Implementasi SSH

SSH digunakan sebagai metode remote management yang lebih aman dibandingkan Telnet karena seluruh proses komunikasi dienkripsi.

Pada project ini, SSH dikonfigurasi pada perangkat jaringan sehingga administrator dapat melakukan login menggunakan username dan password melalui Command Prompt.

Hasil pengujian menunjukkan bahwa proses login berhasil dilakukan dan perangkat dapat diakses dari jaringan.

### Hasil Konfigurasi

- ![SSH Login](../screenshots/ssh-mls-login.png)

---

# 14. Implementasi Port Security

Port Security diterapkan pada Access Switch untuk meningkatkan keamanan jaringan.

Fitur ini digunakan agar hanya perangkat tertentu yang diizinkan menggunakan port switch.

Apabila terdapat perangkat yang tidak sesuai dengan aturan yang telah ditentukan, maka port akan menjalankan tindakan sesuai konfigurasi yang dibuat.

Dengan adanya Port Security, risiko perangkat asing masuk ke jaringan dapat dikurangi.

### Hasil Konfigurasi

- ![Port Security](../screenshots/port-security.png)

---

# 15. Implementasi Wireless

Selain jaringan kabel, project ini juga menyediakan koneksi wireless menggunakan Access Point.

Laptop berhasil terhubung ke jaringan melalui Access Point setelah memasukkan konfigurasi yang sesuai.

Setelah terhubung, perangkat wireless dapat memperoleh alamat IP dan melakukan komunikasi dengan perangkat lain di dalam jaringan.

Hal ini menunjukkan bahwa implementasi wireless telah berjalan dengan baik.

### Hasil KOnfigurasi

- ![Wireless Client Connected](../screenshots/wireless-client-connected.png)

---

# 16. Pengujian Konektivitas

Setelah seluruh konfigurasi selesai dilakukan, beberapa pengujian dilakukan untuk memastikan semua layanan berjalan dengan baik.

|      Pengujian      |   Hasil  |
|---------------------|----------|
| VLAN                | Berhasil |
| Inter-VLAN Routing  | Berhasil |
| OSPF Neighbor       | Berhasil |
| DHCP                | Berhasil |
| DNS                 | Berhasil |
| FTP                 | Berhasil |
| SSH                 | Berhasil |
| Port Security       | Berhasil |
| Wireless            | Berhasil |
| Ping Antar Jaringan | Berhasil |

Berdasarkan hasil pengujian di atas, seluruh fitur utama yang diterapkan pada project ini berhasil berjalan sesuai dengan tujuan perancangan.

### Hasil Konfigurasi

- ![Ping IT ke HR](../screenshots/ping-it-to-hr.png)
- ![Ping IT ke Server](../screenshots/ping-it-to-server.png)
- ![Ping IT ke Branch Office](../screenshots/ping-it-to-branch.png)

---

# 17. Kendala yang Ditemui

Selama proses pembuatan project, terdapat beberapa kendala yang sempat ditemui, seperti kesalahan konfigurasi routing, pengaturan VLAN, serta proses troubleshooting ketika beberapa perangkat belum dapat saling berkomunikasi.

Setiap kendala diselesaikan dengan melakukan pengecekan konfigurasi secara bertahap, mulai dari IP Address, VLAN, routing, hingga layanan jaringan yang digunakan.

Proses troubleshooting tersebut menjadi pengalaman yang sangat membantu dalam memahami cara kerja jaringan secara lebih mendalam.

---

# 18. Kesimpulan

Project **Enterprise Network Infrastructure Simulation using Cisco Packet Tracer** berhasil diselesaikan dengan menerapkan berbagai konsep dasar jaringan komputer yang umum digunakan pada lingkungan perusahaan.

Melalui project ini, saya mempelajari proses perancangan topologi, konfigurasi perangkat Cisco, implementasi layanan jaringan, serta pengujian konektivitas antar perangkat.

Selain meningkatkan pemahaman mengenai networking, project ini juga menjadi pengalaman dalam menyusun dokumentasi teknis sebagai bagian dari portofolio pribadi.

Ke depannya, project ini masih dapat dikembangkan dengan menambahkan fitur seperti Access Control List (ACL), NAT, IPv6, monitoring jaringan, serta implementasi menggunakan simulator lain seperti GNS3.