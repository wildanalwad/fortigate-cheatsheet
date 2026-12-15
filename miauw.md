Konfigurasi FortiGate dari nol hingga siap produksi terbagi menjadi 7 tahapan berurutan: pengaturan sistem dasar, segmentasi jaringan (*interface* & VLAN), layanan DHCP, *routing*, objek keamanan, *firewall policy* & NAT, serta fitur lanjutan seperti IPsec VPN dan High Availability (HA).

---

### 1. Konfigurasi Sistem Dasar & Keamanan Akses (System Hardening)

Tahap awal bertujuan memberikan identitas perangkat, menyinkronkan waktu (krusial untuk *log* dan sertifikat VPN), mengatur DNS, serta mengamankan akses manajemen.

```fortios
config system global
    set hostname "FG-CORE-01"
    set timezone "Asia/Jakarta"
    set admin-sport 8443
end

config system dns
    set primary 1.1.1.1
    set secondary 8.8.8.8
end

config system ntp
    set ntpsync enable
    set type custom
    config ntpserver
        edit 1
            set server "id.pool.ntp.org"
        next
    end
end

config system admin
    edit "netadmin"
        set accprofile "super_admin"
        set vdom "root"
        set trusthost1 192.168.10.0 255.255.255.0
        set password PasswordKuat2026!
    next
end

```

* **`admin-sport 8443`**: Memindahkan port web GUI HTTPS dari standar `443` ke `8443` agar tidak bentrok jika nantinya Anda membuat *port forwarding* (VIP) HTTPS ke server internal.
* **`trusthost1`**: Membatasi akses login admin hanya dari *subnet* manajemen internal demi mencegah serangan *brute-force* dari luar.
* **Verifikasi:** Jalankan `get system status` untuk memastikan *hostname* dan waktu sistem sudah sesuai, lalu jalankan `execute ping id.pool.ntp.org` untuk menguji resolusi DNS.

---

### 2. Konfigurasi Interface, VLAN, & Zona (Network Segmentation)

Tahap ini mengatur koneksi ke ISP (WAN), segmen lokal berbasis VLAN (LAN), dan segmen server publik (DMZ).

```fortios
config system interface
    edit "port1"
        set vdom "root"
        set mode static
        set ip 203.0.113.2 255.255.255.252
        set allowaccess ping
        set role wan
        set alias "ISP-UTAMA"
    next
    edit "port2"
        set vdom "root"
        set role lan
        set alias "TRUNK-CORE-SWITCH"
    next
    edit "VLAN10_Staff"
        set vdom "root"
        set ip 192.168.10.1 255.255.255.0
        set allowaccess ping https ssh
        set role lan
        set interface "port2"
        set vlanid 10
    next
    edit "port3"
        set vdom "root"
        set ip 172.16.10.1 255.255.255.0
        set allowaccess ping
        set role dmz
        set alias "DMZ-SERVER"
    next
end

```

* **`allowaccess` pada WAN (`port1`)**: Hanya mengizinkan `ping` (atau kosongkan sama sekali). Jangan pernah mengaktifkan `http`, `https`, atau `ssh` di *interface* WAN kecuali sangat terpaksa.
* **`VLAN10_Staff`**: Membuat *sub-interface* 802.1Q di atas *interface* fisik `port2` yang terhubung ke *trunk port* Core Switch.
* **Verifikasi:** Jalankan `get system interface physical` untuk mengecek status fisik (*link up/down*) dan `diagnose ip address list` untuk memastikan seluruh IP terpasang dengan benar.

---

### 3. Konfigurasi DHCP Server

Mengaktifkan distribusi alamat IP otomatis untuk klien pada segmen LAN/VLAN.

```fortios
config system dhcp server
    edit 1
        set dns-service default
        set default-gateway 192.168.10.1
        set netmask 255.255.255.0
        set interface "VLAN10_Staff"
        config ip-range
            edit 1
                set start-ip 192.168.10.50
                set end-ip 192.168.10.200
            next
        end
    next
end

```

* **`dns-service default`**: Meneruskan pengaturan DNS milik FortiGate (yang dikonfigurasi pada Tahap 1) langsung ke klien DHCP.
* **`ip-range`**: Menyisakan IP `.2` hingga `.49` untuk alokasi IP statis perangkat jaringan (Switch, Access Point, Printer).
* **Verifikasi:** Setelah klien terhubung, jalankan `execute dhcp lease-list` untuk melihat daftar IP dan MAC Address klien yang berhasil mendapatkan sewa IP.

---

### 4. Konfigurasi Routing (Static & Dynamic OSPF)

Menentukan jalur lalu lintas keluar menuju internet (*default route*) dan pertukaran rute internal menggunakan OSPF jika ada *router/L3 switch* di bawah FortiGate.

```fortios
config router static
    edit 1
        set dst 0.0.0.0 0.0.0.0
        set gateway 203.0.113.1
        set device "port1"
        set comment "Default Route ke ISP Utama"
    next
end

config router ospf
    set router-id 1.1.1.1
    config area
        edit 0.0.0.0
        next
    end
    config network
        edit 1
            set prefix 192.168.10.0 255.255.255.0
            set area 0.0.0.0
        next
    end
end

```

* **`router static`**: Mengarahkan semua trafik tujuan internet (`0.0.0.0/0`) ke IP *gateway* milik ISP.
* **`router ospf`**: Opsional jika topologi internal menggunakan *dynamic routing* OSPF antar Core Switch dan FortiGate.
* **Verifikasi:** Jalankan `get router info routing-table all` untuk memastikan rute `S* 0.0.0.0/0` sudah aktif di dalam tabel *routing*.

---

### 5. Konfigurasi Firewall Objects (Address & Virtual IP)

Mendefinisikan objek alamat jaringan dan pemetaan *Port Forwarding* (DNAT) sebelum membuat aturan *firewall*.

```fortios
config firewall address
    edit "NET_VLAN10_Staff"
        set subnet 192.168.10.0 255.255.255.0
    next
    edit "HOST_WebServer_DMZ"
        set subnet 172.16.10.10 255.255.255.255
    next
end

config firewall vip
    edit "VIP_Public_WebServer"
        set extip 203.0.113.2
        set mappedip "172.16.10.10"
        set extintf "port1"
        set portforward enable
        set protocol tcp
        set extport 443
        set mappedport 443
    next
end

```

* **`firewall address`**: Memudahkan pengelolaan *policy* karena Anda memanggil nama objek, bukan mengetik IP berulang kali.
* **`firewall vip`**: Menerjemahkan akses dari IP Publik (`203.0.113.2:443`) menuju server internal di DMZ (`172.16.10.10:443`).
* **Verifikasi:** Jalankan `show firewall address` dan `show firewall vip` untuk memastikan objek tersimpan tanpa konflik IP.

---

### 6. Konfigurasi Firewall Policy & NAT

Secara *default*, FortiGate memblokir semua lalu lintas (*Implicit Deny*). Anda harus membuat *policy* eksplisit untuk mengizinkan trafik.

```fortios
config firewall policy
    edit 1
        set name "LAN_to_Internet"
        set srcintf "VLAN10_Staff"
        set dstintf "port1"
        set action accept
        set srcaddr "NET_VLAN10_Staff"
        set dstaddr "all"
        set schedule "always"
        set service "ALL"
        set utm-status enable
        set ssl-ssh-profile "certificate-inspection"
        set av-profile "default"
        set ips-sensor "default"
        set logtraffic all
        set nat enable
    next
    edit 2
        set name "Internet_to_DMZ_Web"
        set srcintf "port1"
        set dstintf "port3"
        set action accept
        set srcaddr "all"
        set dstaddr "VIP_Public_WebServer"
        set schedule "always"
        set service "HTTPS"
        set utm-status enable
        set ips-sensor "default"
        set logtraffic all
        set nat disable
    next
end

```

* **Policy 1 (`nat enable`)**: Melakukan *Source NAT (Overload)* agar seluruh klien di `VLAN10_Staff` bisa mengakses internet menggunakan IP publik `port1`, sekaligus memindai trafik dengan Antivirus dan IPS.
* **Policy 2 (`nat disable`)**: Untuk trafik masuk (*inbound*) ke VIP DMZ, `nat` dimatikan agar server DMZ tetap melihat IP asli pengakses dari internet (penting untuk *logging* web server).
* **Verifikasi:** Lakukan tes akses internet dari klien, lalu jalankan `diagnose sys session list` di CLI untuk melihat sesi aktif yang melewati *policy* ID 1.

---

### 7. Konfigurasi Lanjutan: IPsec Site-to-Site VPN & High Availability (HA)

Tahap akhir untuk menghubungkan kantor cabang secara terenkripsi dan menjamin redundansi perangkat keras (*Active-Passive*).

**A. Route-Based IPsec Site-to-Site VPN**

```fortios
config vpn ipsec phase1-interface
    edit "VPN-CABANG"
        set interface "port1"
        set peertype any
        set net-device disable
        set proposal aes256-sha256
        set dhgrp 14
        set remote-gw 198.51.100.1
        set psksecret KunciRahasiaVPN2026!
    next
end

config vpn ipsec phase2-interface
    edit "VPN-CABANG-P2"
        set phase1name "VPN-CABANG"
        set proposal aes256-sha256
        set dhgrp 14
        set src-subnet 192.168.10.0 255.255.255.0
        set dst-subnet 192.168.20.0 255.255.255.0
    next
end

config router static
    edit 2
        set dst 192.168.20.0 255.255.255.0
        set device "VPN-CABANG"
    next
end

```

*(Catatan: Setelah membuat tunnel di atas, tambahkan Firewall Policy dua arah antara `VLAN10_Staff` dan *interface* virtual `VPN-CABANG` dengan `nat disable`).*

**B. High Availability (HA Active-Passive)**

```fortios
config system ha
    set group-id 10
    set group-name "CLUSTER-FG-CORE"
    set mode a-p
    set password KunciClusterHA2026!
    set hbdev "port4" 50 "port5" 50
    set session-pickup enable
    set override disable
    set priority 200
end

```

* **`hbdev "port4" 50 "port5" 50`**: Menggunakan dua *port* fisik khusus sebagai jalur *heartbeat* dan sinkronisasi konfigurasi antar unit FortiGate.
* **`session-pickup enable`**: Menyinkronkan tabel sesi TCP/UDP secara *real-time* sehingga jika unit utama mati, koneksi pengguna tidak terputus (*seamless failover*).
* **`override disable`**: Mencegah perangkat lama langsung mengambil alih kembali peran *Primary* saat baru menyala sebelum kondisinya benar-benar stabil.
* **Verifikasi:** Jalankan `get vpn ipsec tunnel summary` untuk mengecek status *tunnel* VPN (`up`), dan `get system ha status` untuk memastikan kedua unit FortiGate sudah *in-sync*.

Untuk menerapkan **3 VLAN** di FortiGate, Anda membuat tiga *sub-interface* 802.1Q di atas satu *interface* fisik *trunk* (`port2`), menyiapkan DHCP server terpisah untuk tiap segmen, lalu mengatur isolasi maupun akses antar-VLAN melalui *Firewall Policy*.

| VLAN ID | Nama Interface | Gateway / Subnet | DHCP Pool | Kebijakan Akses |
| --- | --- | --- | --- | --- |
| **10** | `VLAN10_Staff` | `192.168.10.1/24` | `.50` – `.200` | Internet + Akses ke VLAN 30 (Server) |
| **20** | `VLAN20_Guest` | `192.168.20.1/24` | `.50` – `.200` | Hanya Internet (Terisolasi dari VLAN lain) |
| **30** | `VLAN30_Server` | `192.168.30.1/24` | `.50` – `.100` | Internet (Update) + Diakses oleh VLAN 10 |

---

### 1. Konfigurasi 3 Sub-Interface VLAN (`port2` Trunk)

Ketiga VLAN menumpang pada *interface* fisik `port2` yang terhubung ke *trunk port* Core Switch.

```fortios
config system interface
    edit "port2"
        set vdom "root"
        set role lan
        set alias "TRUNK-CORE-SWITCH"
    next
    edit "VLAN10_Staff"
        set vdom "root"
        set ip 192.168.10.1 255.255.255.0
        set allowaccess ping https ssh
        set role lan
        set interface "port2"
        set vlanid 10
    next
    edit "VLAN20_Guest"
        set vdom "root"
        set ip 192.168.20.1 255.255.255.0
        set allowaccess ping
        set role lan
        set interface "port2"
        set vlanid 20
    next
    edit "VLAN30_Server"
        set vdom "root"
        set ip 192.168.30.1 255.255.255.0
        set allowaccess ping
        set role lan
        set interface "port2"
        set vlanid 30
    next
end

```

* **`allowaccess` pada `VLAN20_Guest` dan `VLAN30_Server**`: Hanya mengaktifkan `ping` agar pengguna tamu maupun kompromi pada server tidak bisa mengakses halaman login manajemen (`https`/`ssh`) FortiGate.

---

### 2. Konfigurasi DHCP Server untuk 3 VLAN

Setiap VLAN memiliki *instance* DHCP server sendiri agar pembagian IP dan *default gateway* sesuai dengan segmennya masing-masing.

```fortios
config system dhcp server
    edit 1
        set dns-service default
        set default-gateway 192.168.10.1
        set netmask 255.255.255.0
        set interface "VLAN10_Staff"
        config ip-range
            edit 1
                set start-ip 192.168.10.50
                set end-ip 192.168.10.200
            next
        end
    next
    edit 2
        set dns-service default
        set default-gateway 192.168.20.1
        set netmask 255.255.255.0
        set interface "VLAN20_Guest"
        config ip-range
            edit 1
                set start-ip 192.168.20.50
                set end-ip 192.168.20.200
            next
        end
    next
    edit 3
        set dns-service default
        set default-gateway 192.168.30.1
        set netmask 255.255.255.0
        set interface "VLAN30_Server"
        config ip-range
            edit 1
                set start-ip 192.168.30.50
                set end-ip 192.168.30.100
            next
        end
    next
end

```

* **Alokasi IP Statis Server**: Rentang `192.168.30.2` hingga `192.168.30.49` disisakan kosong agar Anda bisa memasang IP statis secara manual pada server internal.

---

### 3. Konfigurasi Firewall Address Objects

Mendefinisikan objek *subnet* untuk ketiga VLAN agar mudah dipanggil dalam aturan *firewall*.

```fortios
config firewall address
    edit "NET_VLAN10_Staff"
        set subnet 192.168.10.0 255.255.255.0
    next
    edit "NET_VLAN20_Guest"
        set subnet 192.168.20.0 255.255.255.0
    next
    edit "NET_VLAN30_Server"
        set subnet 192.168.30.0 255.255.255.0
    next
end

```

---

### 4. Konfigurasi Firewall Policy (Internet & Inter-VLAN Routing)

Secara *default*, seluruh trafik antar-VLAN otomatis terblokir oleh **Implicit Deny**. Anda hanya perlu membuka jalur yang memang diizinkan:

```fortios
config firewall policy
    edit 1
        set name "VLAN10_Staff_to_Internet"
        set srcintf "VLAN10_Staff"
        set dstintf "port1"
        set action accept
        set srcaddr "NET_VLAN10_Staff"
        set dstaddr "all"
        set schedule "always"
        set service "ALL"
        set utm-status enable
        set ssl-ssh-profile "certificate-inspection"
        set av-profile "default"
        set ips-sensor "default"
        set logtraffic all
        set nat enable
    next
    edit 2
        set name "VLAN20_Guest_to_Internet"
        set srcintf "VLAN20_Guest"
        set dstintf "port1"
        set action accept
        set srcaddr "NET_VLAN20_Guest"
        set dstaddr "all"
        set schedule "always"
        set service "HTTP" "HTTPS" "DNS" "PING"
        set utm-status enable
        set ssl-ssh-profile "certificate-inspection"
        set webfilter-profile "default"
        set ips-sensor "default"
        set logtraffic all
        set nat enable
    next
    edit 3
        set name "VLAN30_Server_to_Internet"
        set srcintf "VLAN30_Server"
        set dstintf "port1"
        set action accept
        set srcaddr "NET_VLAN30_Server"
        set dstaddr "all"
        set schedule "always"
        set service "HTTP" "HTTPS" "DNS" "NTP"
        set logtraffic all
        set nat enable
    next
    edit 4
        set name "InterVLAN_Staff_to_Server"
        set srcintf "VLAN10_Staff"
        set dstintf "VLAN30_Server"
        set action accept
        set srcaddr "NET_VLAN10_Staff"
        set dstaddr "NET_VLAN30_Server"
        set schedule "always"
        set service "ALL"
        set logtraffic all
        set nat disable
    next
end

```

* **Policy 1–3 (`nat enable`)**: Memberikan akses internet keluar melalui WAN (`port1`) untuk masing-masing VLAN. Pada `VLAN20_Guest`, layanan dibatasi hanya `HTTP`, `HTTPS`, `DNS`, dan `PING` serta diproteksi *Web Filter*.
* **Policy 4 (`nat disable`)**: Mengizinkan *Inter-VLAN Routing* dari `VLAN10_Staff` menuju `VLAN30_Server`. Parameter `nat disable` wajib digunakan pada trafik internal agar server tetap mencatat IP asli klien Staff (`192.168.10.x`).
* **Isolasi Tamu Otomatis**: Karena tidak ada *policy* dari `VLAN20_Guest` ke `VLAN10_Staff` maupun `VLAN30_Server`, pengguna tamu otomatis tidak dapat menjangkau jaringan internal.

---

### 5. Catatan Sisi Switch & Verifikasi CLI

* **Konfigurasi Core Switch**: Pastikan port pada switch yang terhubung ke `port2` FortiGate sudah dikonfigurasi dalam mode **802.1Q Trunk** dengan mengizinkan VLAN `10`, `20`, dan `30`.
* **Cek IP & Status Sub-Interface**: Jalankan `diagnose ip address list` untuk memastikan ketiga *gateway* VLAN sudah aktif.
* **Cek Sewa IP Klien**: Jalankan `execute dhcp lease-list` untuk memverifikasi klien dari masing-masing VLAN mendapatkan IP sesuai *pool*-nya.

Untuk membatasi akses internet pada **VLAN 10** dan **VLAN 20** agar hanya bisa membuka `facebook.com`, pendekatan paling akurat di FortiGate adalah menggunakan **Static URL Filter (Whitelist)** yang dipadukan dengan **SSL Certificate Inspection** serta pembatasan layanan pada *Firewall Policy*.

---

### 1. Buat Static URL Filter (Whitelist Facebook & Blokir Lainnya)

Selain domain utama `facebook.com`, Anda wajib mengizinkan domain CDN milik Facebook (`fbcdn.net` dan `fbsbx.com`) agar gambar, CSS, dan skrip halaman tidak rusak (*broken layout*). Aturan dibaca dari atas ke bawah, sehingga `*` (*wildcard* semua situs) diletakkan paling akhir dengan aksi `block`.

```fortios
config webfilter urlfilter
    edit 1
        set name "URL_Only_Facebook"
        config entries
            edit 1
                set url "*facebook.com"
                set type wildcard
                set action exempt
            next
            edit 2
                set url "*fbcdn.net"
                set type wildcard
                set action exempt
            next
            edit 3
                set url "*fbsbx.com"
                set type wildcard
                set action exempt
            next
            edit 4
                set url "*"
                set type wildcard
                set action block
            next
        end
    next
end

```

* **`set action exempt`**: Langsung meloloskan domain Facebook tanpa perlu melewati pengecekan kategori FortiGuard, sehingga konfigurasi tetap berjalan lancar meskipun perangkat berada di lingkungan *lab* atau tidak memiliki lisensi *Web Filtering* aktif.
* **`edit 4` (`set url "*"` -> `block`)**: Memblokir seluruh permintaan HTTP/HTTPS ke domain lain di luar daftar di atas.

---

### 2. Buat Web Filter Profile

Hubungkan tabel URL Filter ID `1` ke dalam profil *Web Filter* baru agar dapat dipasang pada *Firewall Policy*.

```fortios
config webfilter profile
    edit "WF_Only_Facebook"
        config web
            set urlfilter-table 1
        end
    next
end

```

---

### 3. Terapkan ke Firewall Policy VLAN 10 & VLAN 20

Perbarui *policy* internet milik `VLAN10_Staff` (ID 1) dan `VLAN20_Guest` (ID 2) dengan mengaktifkan profil `WF_Only_Facebook`, inspeksi sertifikat TLS (`certificate-inspection`), serta membatasi layanan hanya pada `HTTP`, `HTTPS`, dan `DNS`.

```fortios
config firewall policy
    edit 1
        set name "VLAN10_Staff_Only_Facebook"
        set srcintf "VLAN10_Staff"
        set dstintf "port1"
        set action accept
        set srcaddr "NET_VLAN10_Staff"
        set dstaddr "all"
        set schedule "always"
        set service "HTTP" "HTTPS" "DNS"
        set utm-status enable
        set ssl-ssh-profile "certificate-inspection"
        set webfilter-profile "WF_Only_Facebook"
        set logtraffic all
        set nat enable
    next
    edit 2
        set name "VLAN20_Guest_Only_Facebook"
        set srcintf "VLAN20_Guest"
        set dstintf "port1"
        set action accept
        set srcaddr "NET_VLAN20_Guest"
        set dstaddr "all"
        set schedule "always"
        set service "HTTP" "HTTPS" "DNS"
        set utm-status enable
        set ssl-ssh-profile "certificate-inspection"
        set webfilter-profile "WF_Only_Facebook"
        set logtraffic all
        set nat enable
    next
end

```

*(Catatan: Policy ID 3 untuk `VLAN30_Server_to_Internet` dan Policy ID 4 untuk akses internal `InterVLAN_Staff_to_Server` tetap dibiarkan seperti konfigurasi sebelumnya).*

---

### 4. Hal Penting & Verifikasi CLI

* **Mengapa `service` diubah menjadi `"HTTP" "HTTPS" "DNS"`?**
* `DNS` wajib dibuka agar klien bisa me-*resolve* alamat IP `[www.facebook.com](https://www.facebook.com)`.
* Pada `VLAN10_Staff`, layanan sebelumnya adalah `"ALL"`. Jika dibiarkan `"ALL"`, pengguna tetap bisa mengakses aplikasi non-web (SSH, VPN, atau game) dan browser modern akan memakai protokol **QUIC (UDP/443)** yang tidak bisa dibaca oleh `certificate-inspection`. Dengan mengunci layanan ke `HTTPS` (TCP/443), browser dipaksa turun ke TLS standar sehingga pembacaan nama domain (SNI) berjalan 100% akurat.


* **Pengujian:** Dari klien VLAN 10 atau VLAN 20, buka `[https://www.facebook.com](https://www.facebook.com)` (harus terbuka normal) lalu coba buka `[https://www.google.com](https://www.google.com)` atau `[https://www.youtube.com](https://www.youtube.com)` (harus langsung muncul halaman blokir FortiGate).
* **Cek Log Web Filter di CLI:**
```fortios
execute log filter category 3
execute log display

```