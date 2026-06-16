# Perencanaan Alamat IP

## Deskripsi

Dokumen ini berisi informasi mengenai perencanaan alamat IP (IP Address Plan) yang digunakan pada project Enterprise Network Infrastructure menggunakan Cisco Packet Tracer.

Perencanaan IP dibuat agar setiap divisi memiliki jaringan yang terpisah menggunakan VLAN, sehingga jaringan lebih terstruktur, mudah dikelola, dan lebih aman.

---

# Alokasi VLAN

| VLAN |   Nama VLAN    |     Divisi     |   Gateway    |
|------|----------------|----------------|--------------|
|  10  | VLAN10-IT      | IT             | 192.168.10.1 |
|  20  | VLAN20-FINANCE | Finance        | 192.168.20.1 |
|  30  | VLAN30-HR      | Human Resource | 192.168.30.1 |
|  40  | VLAN40-SALES   | Sales          | 192.168.40.1 |
|  50  | VLAN50-MKT     | Marketing      | 192.168.50.1 |
|  99  | VLAN99-SERVER  | Server         | 192.168.99.1 |

---

# Router IP Address

## Router HQ

|      Interface     | IP Address |        Keterangan        |
|--------------------|------------|--------------------------|
| GigabitEthernet0/0 | 10.0.0.9   | Terhubung ke Router WAN  |
| GigabitEthernet0/1 | 10.0.0.1   | Terhubung ke Head Office |

---

## Router WAN

|     Interface      | IP Address |         Keterangan         |
|--------------------|------------|----------------------------|
| GigabitEthernet0/0 | 10.0.0.10  | Terhubung ke Router HQ     |
| GigabitEthernet0/1 | 10.0.0.14  | Terhubung ke Router Branch |

---

## Router Branch

|     Interface      | IP Address |         Keterangan         |
|--------------------|------------|----------------------------|
| GigabitEthernet0/0 | 10.0.0.13  | Terhubung ke Router WAN    |
| GigabitEthernet0/1 | 10.0.0.5   | Terhubung ke Branch Office |

---

# Multilayer Switch (SVI)

## Head Office

| Interface VLAN |  IP Address  |                Fungsi                 |
|----------------|--------------|---------------------------------------|
| VLAN10         | 192.168.10.1 | Default Gateway Divisi IT             |
| VLAN20         | 192.168.20.1 | Default Gateway Divisi Finance        |
| VLAN30         | 192.168.30.1 | Default Gateway Divisi Human Resource |
| VLAN99         | 192.168.99.1 | Default Gateway Server                |

---

## Branch Office

| Interface VLAN |  IP Address  |              Fungsi              |
|----------------|--------------|----------------------------------|
| VLAN40         | 192.168.40.1 | Default Gateway Divisi Sales     |
| VLAN50         | 192.168.50.1 | Default Gateway Divisi Marketing |

---

# Server

| Device |  IP Address  |  Subnet Mask  | Default Gateway | Layanan  |
|--------|--------------|---------------|-----------------|----------|
| Server | 192.168.99.2 | 255.255.255.0 | 192.168.99.1    | DNS, FTP |

---

# Skema Pengalamatan Jaringan

|     Network     |         Penggunaan         |
|-----------------|----------------------------|
| 10.0.0.0        | Koneksi antar Router (WAN) |
| 192.168.10.0/24 | VLAN 10 - IT               |
| 192.168.20.0/24 | VLAN 20 - Finance          |
| 192.168.30.0/24 | VLAN 30 - Human Resource   |
| 192.168.40.0/24 | VLAN 40 - Sales            |
| 192.168.50.0/24 | VLAN 50 - Marketing        |
| 192.168.99.0/24 | VLAN 99 - Server           |

---

# Catatan

- Setiap VLAN menggunakan subnet /24 (255.255.255.0).
- Gateway setiap VLAN menggunakan alamat IP pertama (.1).
- Server menggunakan alamat IP statis agar layanan DNS dan FTP dapat diakses secara konsisten.
- Client memperoleh alamat IP secara otomatis melalui layanan DHCP sesuai VLAN masing-masing.

---

# Kesimpulan

Perencanaan alamat IP pada project ini dirancang menggunakan segmentasi jaringan berbasis VLAN dengan subnet yang terpisah untuk setiap divisi. Pendekatan ini mempermudah pengelolaan jaringan, meningkatkan keamanan, serta mendukung komunikasi antar jaringan melalui Inter-VLAN Routing dan OSPF.