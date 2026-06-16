# Desain Jaringan

## Deskripsi

Project ini merupakan simulasi jaringan perusahaan menggunakan Cisco Packet Tracer yang menghubungkan **Head Office (HQ)** dan **Branch Office** melalui jaringan WAN.

Topologi dirancang untuk menerapkan segmentasi jaringan menggunakan VLAN, komunikasi antar VLAN menggunakan Multilayer Switch, serta routing dinamis menggunakan OSPF agar komunikasi antar lokasi dapat berjalan secara otomatis.

---

# Struktur Jaringan

Jaringan dibagi menjadi dua lokasi utama.

## 1. Head Office (HQ)

Head Office menjadi pusat jaringan perusahaan.

Perangkat utama yang digunakan:

- 1 Router Cisco 2911
- 1 Multilayer Switch Cisco 3560
- 3 Access Switch Cisco 2960
- 1 Server Utama
- Access Point
- Client pada setiap divisi

Divisi yang terdapat pada Head Office:

- IT
- Finance
- Human Resource (HR)

---

## 2. Branch Office

Branch Office terhubung ke Head Office melalui jaringan WAN.

Perangkat yang digunakan:

- 1 Router Cisco 2911
- 1 Multilayer Switch Cisco 3560
- 2 Access Switch Cisco 2960
- Access Point
- Client pada setiap divisi

Divisi pada Branch Office:

- Sales
- Marketing

---

# Komunikasi Antar Lokasi

Head Office dan Branch Office dihubungkan menggunakan Router WAN.

Routing antar jaringan menggunakan protokol OSPF sehingga setiap router dapat bertukar informasi routing secara otomatis.

Dengan konfigurasi tersebut, seluruh jaringan dapat saling berkomunikasi tanpa perlu melakukan konfigurasi static route pada setiap router.

---

# Segmentasi VLAN

Setiap divisi ditempatkan pada VLAN yang berbeda untuk meningkatkan keamanan dan mempermudah pengelolaan jaringan.

Segmentasi ini juga mengurangi broadcast domain sehingga performa jaringan menjadi lebih baik.

Komunikasi antar VLAN dilakukan menggunakan Switch Virtual Interface (SVI) pada Multilayer Switch.

---

# Layanan Jaringan

Project ini mengimplementasikan beberapa layanan jaringan, yaitu:

- DHCP
- DNS
- FTP
- SSH
- Wireless Network

Seluruh layanan berhasil diimplementasikan dan dapat digunakan sesuai kebutuhan masing-masing divisi.

---

# Keamanan Jaringan

Untuk meningkatkan keamanan jaringan, diterapkan beberapa mekanisme keamanan, yaitu:

- Port Security pada Access Switch
- Remote Management menggunakan SSH
- Segmentasi jaringan menggunakan VLAN

Penerapan keamanan ini bertujuan untuk membatasi akses yang tidak sah terhadap jaringan perusahaan.

---

# Topologi Jaringan

Berikut merupakan topologi jaringan yang digunakan pada project ini.

![Topologi Jaringan](../screenshots/topology-overview.png)

---

# Kesimpulan

Desain jaringan pada project ini dibuat agar menyerupai implementasi jaringan perusahaan sederhana.

Dengan adanya segmentasi VLAN, routing dinamis menggunakan OSPF, serta berbagai layanan jaringan seperti DHCP, DNS, FTP, SSH, dan Wireless, jaringan dapat berjalan dengan baik serta mudah untuk dikembangkan di kemudian hari.