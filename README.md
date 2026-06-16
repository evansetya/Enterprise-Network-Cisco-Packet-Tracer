# Enterprise Network Infrastructure Simulation using Cisco Packet Tracer

Repository ini berisi simulasi jaringan enterprise yang dibuat menggunakan **Cisco Packet Tracer** sebagai bagian dari portofolio pembelajaran di bidang jaringan komputer.

Topologi terdiri dari **Head Office (HQ)** dan **Branch Office** yang terhubung melalui jaringan **WAN**. Pada project ini diterapkan berbagai konfigurasi dasar yang umum digunakan pada lingkungan perusahaan, mulai dari segmentasi jaringan, routing, layanan jaringan, hingga keamanan jaringan.

---

## Overview

Project ini dibuat untuk melatih kemampuan dalam:

- Merancang topologi jaringan enterprise.
- Mengonfigurasi perangkat jaringan Cisco.
- Mengimplementasikan layanan jaringan.
- Melakukan pengujian konektivitas.
- Menyusun dokumentasi sebagai portofolio.

---

## Network Topology

Topologi utama project dapat dilihat pada gambar berikut.

![Network Topology](screenshots/topology-overview.png)

---

## Features

|        Fitur       |  Status  |                            Keterangan                             |
|--------------------|----------|-------------------------------------------------------------------|
| VLAN               | Berhasil | Memisahkan setiap divisi ke dalam jaringan yang berbeda.          |
| Inter-VLAN Routing | Berhasil | Memungkinkan komunikasi antar VLAN menggunakan Multilayer Switch. | 
| OSPF               | Berhasil | Routing dinamis antar router berjalan dengan baik.                |
| WAN                | Berhasil | Menghubungkan Head Office dan Branch Office.                      |
| DHCP               | Berhasil | Client memperoleh IP Address secara otomatis.                     |
| DNS                | Berhasil | Client dapat mengakses server menggunakan nama domain.            |
| FTP                | Berhasil | Transfer file melalui FTP Server berjalan dengan baik.            |
| SSH                | Berhasil | Remote login ke perangkat jaringan menggunakan SSH.               |
| Port Security      | Berhasil | Membatasi perangkat yang dapat terhubung ke switch.               |
| Wireless           | Berhasil | Laptop berhasil terhubung ke jaringan melalui Access Point.       |

---

## Technologies Used

- Cisco Packet Tracer
- VLAN
- Trunk
- Inter-VLAN Routing
- OSPF
- DHCP
- DNS
- FTP
- SSH
- Port Security
- Wireless Access Point

---

## Project Structure

```text
enterprise-network-cisco-packet-tracer/
│
├── Enterprise_Network_Cisco.pkt
├── README.md
├── docs/
│   ├── project-documentation.md
│   ├── network-design.md
│   ├── ip-address-plan.md
│   └── testing-results.md
└── screenshots/
```

---

## Testing

Seluruh konfigurasi telah diuji menggunakan fitur pengujian pada Cisco Packet Tracer.

|       Pengujian       |   Hasil  |
|-----------------------|----------|
| Komunikasi antar VLAN | Berhasil |
| Routing OSPF          | Berhasil |
| DHCP Client           | Berhasil |
| DNS Resolution        | Berhasil |
| FTP Login             | Berhasil |
| SSH Remote Login      | Berhasil |
| Wireless Connection   | Berhasil |
| Ping HQ ke Branch     | Berhasil |

Screenshot hasil pengujian tersedia pada folder **screenshots**.

---

## Documentation

Dokumentasi lengkap project tersedia pada folder **docs**, yang berisi:

- Project Documentation
- Network Design
- IP Address Plan
- Testing Results

---

## Future Improvements

Project ini masih dapat dikembangkan dengan menambahkan beberapa fitur, seperti:

- Access Control List (ACL)
- NAT
- IPv6
- Syslog Server
- NTP Server
- Network Monitoring
- Implementasi menggunakan GNS3

---

## Author

**Muhammad Evan Setya Nugraha**

- SMK Negeri 2 Surakarta
- Teknik Jaringan Komputer dan Telekomunikasi (TJKT)
- Praktik Kerja Lapangan (PKL) di PT Kereta Api Indonesia (Persero)

Project ini dibuat sebagai bagian dari proses belajar dan pengembangan portofolio di bidang networking.