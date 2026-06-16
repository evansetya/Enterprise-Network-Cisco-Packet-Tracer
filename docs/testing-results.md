# Hasil Pengujian Jaringan

## Deskripsi

Setelah seluruh konfigurasi jaringan selesai dilakukan, dilakukan serangkaian pengujian untuk memastikan setiap fitur dan layanan jaringan dapat berjalan sesuai dengan tujuan perancangan.

Pengujian dilakukan pada berbagai perangkat di Head Office (HQ) maupun Branch Office menggunakan Cisco Packet Tracer.

---

# Ringkasan Hasil Pengujian

| No |          Fitur          |                                 Hasil                              |  Status  |
|----|-------------------------|--------------------------------------------------------------------|----------|
| 1  | VLAN                    | VLAN berhasil dibuat dan aktif pada Multilayer Switch              | Berhasil |
| 2  | Inter-VLAN Routing      | Komunikasi antar VLAN berhasil melalui SVI pada Multilayer Switch  | Berhasil |
| 3  | Routing OSPF            | Neighbor OSPF berhasil terbentuk dan routing berjalan dengan baik  | Berhasil |
| 4  | DHCP                    | Client berhasil memperoleh IP Address secara otomatis              | Berhasil |
| 5  | DNS                     | Client berhasil melakukan resolusi nama domain ke alamat IP        | Berhasil |
| 6  | FTP                     | Client berhasil login dan mengakses FTP Server                     | Berhasil |
| 7  | SSH                     | Remote login ke Multilayer Switch berhasil dilakukan               | Berhasil |
| 8  | Wireless                | Laptop berhasil terhubung ke jaringan melalui Access Point         | Berhasil |
| 9  | Port Security           | Port Security berhasil diterapkan pada Access Switch               | Berhasil |
| 10 | End-to-End Connectivity | Seluruh pengujian menggunakan perintah **ping** berhasil dilakukan | Berhasil |

---

# Detail Pengujian

## 1. VLAN

Pengujian dilakukan untuk memastikan setiap VLAN telah berhasil dibuat dan perangkat berada pada VLAN yang sesuai.

### Hasil Konfigurasi

- ![VLAN Head Office](../screenshots/vlan-hq-mls.png)
- ![VLAN Branch Office](../screenshots/vlan-branch-mls.png)

---

## 2. Inter-VLAN Routing

Pengujian dilakukan dengan memverifikasi konfigurasi Switch Virtual Interface (SVI) pada Multilayer Switch sehingga perangkat yang berada pada VLAN berbeda dapat saling berkomunikasi.

### Hasil Konfigurasi

- ![MLS Head Office](../screenshots/ip-interface-mls-hq.png)
- ![MLS Branch Office](../screenshots/ip-interface-mls-branch.png)

---

## 3. Routing OSPF

Pengujian dilakukan dengan memeriksa hubungan neighbor OSPF serta tabel routing pada setiap router.

### Hasil Konfigurasi

- ![OSPF HQ](../screenshots/ospf-neighbor-hq.png)
- ![OSPF WAN](../screenshots/ospf-neighbor-wan.png)
- ![OSPF Branch](../screenshots/ospf-neighbor-branch.png)

### Routing Table

- ![Routing HQ](../screenshots/routing-table-router-hq.png)
- ![Routing WAN](../screenshots/routing-table-router-wan.png)
- ![Routing Branch](../screenshots/routing-table-router-branch.png)

---

## 4. DHCP

Setiap client berhasil memperoleh alamat IP secara otomatis sesuai VLAN masing-masing.

### Hasil Konfigurasi

- ![DHCP IT](../screenshots/dhcp-it-client.png)
- ![DHCP HR](../screenshots/dhcp-hr-client.png)
- ![DHCP Finance](../screenshots/dhcp-finance-client.png)
- ![DHCP Sales](../screenshots/dhcp-sales-client.png)
- ![DHCP Marketing](../screenshots/dhcp-marketing-client.png)

---

## 5. DNS

Pengujian dilakukan dengan melakukan resolusi nama domain pada client.

### Hasil Konfigurasi

- ![DNS Resolution](../screenshots/dns-resolution.png)

---

## 6. FTP

Pengujian dilakukan dengan melakukan login ke FTP Server menggunakan akun yang telah dikonfigurasi.

### Hasil Konfigurasi

- ![FTP Login](../screenshots/ftp-login.png)

---

## 7. SSH

Pengujian dilakukan dengan melakukan remote login ke Multilayer Switch menggunakan protokol SSH.

### Hasil Konfigurasi

- ![SSH Login](../screenshots/ssh-mls-login.png)

---

## 8. Wireless

Laptop berhasil terhubung ke jaringan nirkabel melalui Access Point dan dapat mengakses jaringan sesuai konfigurasi.

### Hasil Konfigurasi

- ![Wireless Client Connected](../screenshots/wireless-client-connected.png)

---

## 9. Port Security

Pengujian dilakukan untuk memastikan Port Security telah aktif sesuai konfigurasi pada Access Switch.

### Hasil Konfigurasi

- ![Port Security](../screenshots/port-security.png)

---

## 10. End-to-End Connectivity

Pengujian konektivitas dilakukan menggunakan perintah **ping** untuk memastikan komunikasi antar perangkat berjalan dengan baik.

Pengujian dilakukan dari jaringan IT menuju jaringan HR, Server, dan Branch Office.

### Hasil Konfigurasi

- ![Ping IT ke HR](../screenshots/ping-it-to-hr.png)
- ![Ping IT ke Server](../screenshots/ping-it-to-server.png)
- ![Ping IT ke Branch Office](../screenshots/ping-it-to-branch.png)

---

# Kesimpulan

Berdasarkan seluruh pengujian yang telah dilakukan, seluruh fitur utama pada jaringan berhasil diimplementasikan dengan baik. Komunikasi antar perangkat, layanan jaringan, keamanan dasar, serta koneksi antara Head Office dan Branch Office berjalan sesuai dengan rancangan yang telah dibuat menggunakan Cisco Packet Tracer.