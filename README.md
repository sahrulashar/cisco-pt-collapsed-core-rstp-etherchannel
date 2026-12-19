# Collapsed Core Campus: Rapid PVST+, EtherChannel L2/L3, VLSM Summarization & DHCP Relay

Simulasi redesign LAN site office tambang menggunakan Cisco Packet Tracer. Studi kasus ini membangun arsitektur **two-tier collapsed core** dengan dua core switch, EtherChannel LACP Layer 2 dan Layer 3, Rapid PVST+ dengan root bridge yang dibagi per VLAN, STP Toolkit, VTP v2 berpassword, inter-VLAN routing di multilayer switch (SVI), static routing yang di-summarize, serta DHCP terpusat lewat DHCP relay.

Seluruh konfigurasi dibatasi pada materi CCNA 200-301 yang sudah dipelajari (Jeremy's IT Lab Day 1–23, ditambah DHCP). Tidak ada dynamic routing, FHRP, NAT, ACL, maupun IPv6.

## Studi Kasus: PT Tambang Sulawesi Mineral (fiktif)

Tiket **CHG-2026-1216 – Redesign LAN Site Office**, site office tambang nikel di Bahodopi.

Jaringan lama hanya satu switch flat di VLAN 1 dengan satu uplink. Ada tiga masalah yang memicu tiket ini:

1. **Control room (dispatch armada hauling) putus ±40 detik** setiap ada link flap, karena masih STP klasik tanpa jalur cadangan.
2. **Insiden VTP:** switch bekas proyek lain dicolok ke port meja. VTP revision-nya lebih tinggi, sehingga seluruh VLAN di jaringan terhapus.
3. **Uplink penuh** saat jam sinkronisasi data survei Engineering ke file server.

Kebutuhan dari manajer IT site:

- Putusnya satu link tidak boleh mengganggu dispatch lebih dari beberapa detik.
- Setiap departemen dipisah VLAN: Administrasi, Engineering, Operations (control room), Workshop.
- Ruang server punya switch L3 sendiri (server block) yang terhubung secara routed, bukan bagian dari domain Layer 2 kampus.
- Server NMS harus bisa menjangkau IP management semua switch.
- Tidak ada trunk yang terbentuk otomatis, dan port meja tidak boleh menjadi pintu masuk switch liar.

## Topologi

![Topologi Jaringan](topology/topology.png)

```mermaid
flowchart TB
    subgraph SRV["Ruang Server"]
        SRVSW["SRV-SW (3560)<br/>Gateway VLAN 100"]
        SERVERS["SRV-NMS · SRV-FILE · SRV-DHCP"]
    end
    C1["CORE-1 (3560)<br/>Gateway VLAN 10 · 20 · 90<br/>Root VLAN 10 · 20 · 90 · 99"]
    C2["CORE-2 (3560)<br/>Gateway VLAN 30 · 40<br/>Root VLAN 30 · 40"]
    ADM["ACC-ADM (2960)<br/>Gedung Administrasi<br/>VLAN 10 · 20"]
    OPS["ACC-OPS (2960)<br/>Control Room<br/>VLAN 20 · 30 · 90"]
    WS["ACC-WS (2960)<br/>Workshop<br/>VLAN 30 · 40"]

    SERVERS --- SRVSW
    SRVSW == "Po1 ↔ Po5 · L3" ==> C1
    SRVSW == "Po2 ↔ Po5 · L3" ==> C2
    C1 <-- "Po1 · L2 trunk + VLAN 900" --> C2
    C1 --- ADM & OPS & WS
    C2 --- ADM & OPS & WS
```

| Perangkat | Model | Peran | Lokasi |
|---|---|---|---|
| CORE-1 | 3560-24PS | Collapsed core A, gateway VLAN 10/20/90, root VLAN 10/20/90/99 | Ruang server, rack A |
| CORE-2 | 3560-24PS | Collapsed core B, gateway VLAN 30/40, root VLAN 30/40 | Ruang server, rack B |
| SRV-SW | 3560-24PS | Server block L3, gateway VLAN 100 | Ruang server |
| ACC-ADM | 2960-24TT | Access switch | Gedung Administrasi |
| ACC-OPS | 2960-24TT | Access switch | Control Room |
| ACC-WS | 2960-24TT | Access switch | Workshop |
| SRV-NMS, SRV-FILE, SRV-DHCP | Server-PT | Server monitoring, file server, DHCP server | Ruang server |
| PC0–PC11, PC-NOC | PC-PT | Host user (DHCP) dan management station (statis) | Ketiga gedung |

## Keputusan Desain

| Keputusan | Alasan | Trade-off |
|---|---|---|
| Two-tier collapsed core | Site kecil (3 gedung) dan semua uplink berakhir di ruang server yang sama. Layer distribution terpisah hanya menambah biaya dan hop. | Kalau site tumbuh jadi belasan gedung, core kehabisan port downlink dan perlu pindah ke three-tier. |
| Dua core switch | Menghilangkan single point of failure di level link dan uplink. | Tanpa FHRP, gateway tiap VLAN hanya hidup di satu core. |
| SVI di multilayer switch, bukan router-on-a-stick | Routing di hardware switch, tanpa bottleneck satu trunk ke router. | Multilayer switch lebih mahal. |
| Gateway VLAN = STP root VLAN tersebut | Frame dari access switch langsung naik ke switch pemilik gateway, tanpa memutar lewat core lain. | Root dan gateway harus selalu dipindah bersamaan. |
| Root dibagi per VLAN | Per-VLAN load sharing: uplink ke CORE-2 tidak menganggur. | Gedung yang VLAN-nya milik satu core saja tetap punya satu uplink yang blocking total. |
| Inter-core = EtherChannel L2 trunk (Po1) | VLAN menyebar ke beberapa gedung, jadi kedua core butuh jalur L2 langsung. Routing antar-core lewat transit VLAN 900 di atas Po1. | Po1 putus total = routing antar-core putus (lihat Known Limitations). |
| Server block routed (EtherChannel L3) | Broadcast dan STP kampus tidak masuk ke ruang server. | Butuh static route dan perencanaan summarization. |
| LACP sebagai standar EtherChannel | IEEE 802.3ad, vendor-neutral, dan ada negosiasi sehingga salah konfigurasi tidak langsung menjadi loop. | Sedikit lebih lambat dibanding `mode on`. |
| VTP v2 server/client + password | Satu tempat untuk menambah VLAN. Password + DTP off + BPDU Guard menjadi pertahanan berlapis terhadap insiden switch liar. | VTP tetap berisiko; banyak perusahaan memilih mode transparent. |

## Kabel & Port-channel

Nomor Port-channel hanya berlaku lokal di setiap switch. Packet Tracer membatasi nomor `channel-group` 1–6, sehingga dipakai aturan berikut:

| Switch | Po1 | Po2 | Po3 | Po4 | Po5 |
|---|---|---|---|---|---|
| CORE-1 / CORE-2 | Ke core lawan | Ke ACC-ADM | Ke ACC-OPS | Ke ACC-WS | Ke SRV-SW |
| ACC-* dan SRV-SW | Ke CORE-1 | Ke CORE-2 | - | - | - |

| Sisi A | Sisi B | Port-channel (A ↔ B) | Tipe |
|---|---|---|---|
| CORE-1 Gi0/1–2 | CORE-2 Gi0/1–2 | Po1 ↔ Po1 | L2 trunk |
| CORE-1 Fa0/1–2 | ACC-ADM Fa0/21–22 | Po2 ↔ Po1 | L2 trunk |
| CORE-1 Fa0/3–4 | ACC-OPS Fa0/21–22 | Po3 ↔ Po1 | L2 trunk |
| CORE-1 Fa0/5–6 | ACC-WS Fa0/21–22 | Po4 ↔ Po1 | L2 trunk |
| CORE-2 Fa0/1–2 | ACC-ADM Fa0/23–24 | Po2 ↔ Po2 | L2 trunk |
| CORE-2 Fa0/3–4 | ACC-OPS Fa0/23–24 | Po3 ↔ Po2 | L2 trunk |
| CORE-2 Fa0/5–6 | ACC-WS Fa0/23–24 | Po4 ↔ Po2 | L2 trunk |
| CORE-1 Fa0/23–24 | SRV-SW Fa0/1–2 | Po5 ↔ Po1 | L3 routed |
| CORE-2 Fa0/23–24 | SRV-SW Fa0/3–4 | Po5 ↔ Po2 | L3 routed |

Setiap EtherChannel terdiri dari 2 kabel, sehingga total ada 9 Port-channel dan 18 kabel antar-switch.

| Access switch | Port | VLAN | Host |
|---|---|---|---|
| ACC-ADM | Fa0/1–2 | 10 ADMIN | PC0, PC1 |
| ACC-ADM | Fa0/3–4 | 20 ENGINEERING | PC2, PC3 |
| ACC-OPS | Fa0/1–2 | 30 OPERATIONS | PC4, PC5 |
| ACC-OPS | Fa0/3–4 | 20 ENGINEERING | PC6, PC7 |
| ACC-OPS | Fa0/10 | 90 MGMT | PC-NOC |
| ACC-WS | Fa0/1–2 | 40 WORKSHOP | PC8, PC9 |
| ACC-WS | Fa0/3–4 | 30 OPERATIONS | PC10, PC11 |
| SRV-SW | Fa0/10–12 | 100 SERVERS | SRV-NMS, SRV-FILE, SRV-DHCP |

## VLAN & IP Addressing Plan

Base network user + management: `10.60.0.0/22`. Subnet dialokasikan **per pemilik gateway**, bukan sekadar dari host terbanyak, supaya setiap core bisa diringkas menjadi satu summary yang tidak tumpang tindih.

**Milik CORE-1** (summary `10.60.0.0/24`)

| VLAN | Nama | Kebutuhan | Subnet | Gateway |
|---|---|---|---|---|
| 10 | ADMIN | 100 host | 10.60.0.0/25 | 10.60.0.1 |
| 20 | ENGINEERING | 50 host | 10.60.0.128/26 | 10.60.0.129 |
| 90 | MGMT | 12 perangkat | 10.60.0.192/28 | 10.60.0.193 |

**Milik CORE-2** (summary `10.60.1.0/25`)

| VLAN | Nama | Kebutuhan | Subnet | Gateway |
|---|---|---|---|---|
| 40 | WORKSHOP | 55 host | 10.60.1.0/26 | 10.60.1.1 |
| 30 | OPERATIONS | 25 host | 10.60.1.64/27 | 10.60.1.65 |

**Server block**

| VLAN | Nama | Subnet | Gateway (SRV-SW) | Host |
|---|---|---|---|---|
| 100 | SERVERS | 10.60.8.0/27 | 10.60.8.1 | SRV-NMS .2, SRV-FILE .3, SRV-DHCP .4 |

**Link point-to-point** (`10.60.255.0/24`, dipecah /30)

| Link | Subnet | IP |
|---|---|---|
| Transit CORE-1 ↔ CORE-2 (SVI 900 di atas Po1) | 10.60.255.0/30 | CORE-1 .1, CORE-2 .2 |
| CORE-1 Po5 ↔ SRV-SW Po1 | 10.60.255.4/30 | CORE-1 .5, SRV-SW .6 |
| CORE-2 Po5 ↔ SRV-SW Po2 | 10.60.255.8/30 | CORE-2 .9, SRV-SW .10 |

**IP management** (VLAN 90, default gateway 10.60.0.193)

| Perangkat | IP |
|---|---|
| CORE-1 (SVI 90, gateway) | 10.60.0.193 |
| ACC-ADM | 10.60.0.194 |
| ACC-OPS | 10.60.0.195 |
| ACC-WS | 10.60.0.196 |
| PC-NOC | 10.60.0.197 |

VLAN lain: **99 NATIVE** (native VLAN semua trunk, tanpa host dan tanpa SVI), **900 TRANSIT-CORE**, **999 BLACKHOLE** (tempat port yang tidak dipakai). VLAN 1 tidak dipakai untuk apa pun.

## EtherChannel

- Semua EtherChannel memakai **LACP mode active** di kedua sisi.
- Po1–Po4 di core dan Po1–Po2 di access switch adalah EtherChannel **Layer 2**. Setting trunk dipasang di interface Port-channel, dan member mengikutinya.
- Po5 di core dan Po1–Po2 di SRV-SW adalah EtherChannel **Layer 3**: `no switchport` di member, IP di interface Port-channel.
- Load-balancing di CORE-1, CORE-2, dan SRV-SW diubah ke `port-channel load-balance src-dst-ip`.

```
CORE-1(config)# interface range fa0/23 - 24
CORE-1(config-if-range)# no switchport
CORE-1(config-if-range)# channel-group 5 mode active
CORE-1(config)# interface port-channel 5
CORE-1(config-if)# ip address 10.60.255.5 255.255.255.252
```

## VLAN, VTP, DTP & Trunk

- **VTP version 2**, domain `TSM-SITE`, dengan VTP password. CORE-1 sebagai **server**; CORE-2 dan ketiga access switch sebagai **client**; SRV-SW **transparent** karena VLAN 100 hanya lokal.
- Semua trunk: `switchport mode trunk` statis, `switchport nonegotiate` (DTP mati), native VLAN 99, dan **allowed VLAN eksplisit** (pruning manual):

| Trunk | Allowed VLAN |
|---|---|
| Po1 (CORE-1 ↔ CORE-2) | 10, 20, 30, 40, 90, 99, 900 |
| Uplink ACC-ADM | 10, 20, 90, 99 |
| Uplink ACC-OPS | 20, 30, 90, 99 |
| Uplink ACC-WS | 30, 40, 90, 99 |

- Semua port host: `switchport mode access`. Port yang tidak dipakai dimatikan (`shutdown`), dipindah ke VLAN 999, dan diberi description `## UNUSED ##`.

## Rapid PVST+ & STP Toolkit

Semua switch memakai `spanning-tree mode rapid-pvst`. Root ditentukan dengan **nilai priority eksplisit**, bukan macro `root primary`:

| VLAN | Root primary | Root secondary |
|---|---|---|
| 10, 20, 90, 99 | CORE-1 (24576) | CORE-2 (28672) |
| 30, 40 | CORE-2 (24576) | CORE-1 (28672) |

| Fitur | Penempatan |
|---|---|
| PortFast + BPDU Guard (global) | ACC-ADM, ACC-OPS, ACC-WS, SRV-SW: `spanning-tree portfast default` dan `spanning-tree portfast bpduguard default` |
| Root Guard | Po2–Po4 di CORE-1 dan CORE-2 (downlink ke access switch) |
| BPDU Filter | Sengaja tidak dipakai |

Hasilnya, setiap access switch memakai uplink yang berbeda untuk VLAN yang berbeda. Contohnya di ACC-OPS: VLAN 20 lewat Po1 (ke CORE-1), VLAN 30 lewat Po2 (ke CORE-2).

## Inter-VLAN Routing & Static Routing

`ip routing` aktif di ketiga multilayer switch. Setiap L3 switch hanya punya **maksimal 2 static route**, tanpa default route:

```
CORE-1(config)# ip route 10.60.1.0 255.255.255.128 10.60.255.2    ! summary CORE-2 lewat transit VLAN 900
CORE-1(config)# ip route 10.60.8.0 255.255.255.224 10.60.255.6    ! subnet server lewat Po5

CORE-2(config)# ip route 10.60.0.0 255.255.255.0 10.60.255.1      ! summary CORE-1 lewat transit VLAN 900
CORE-2(config)# ip route 10.60.8.0 255.255.255.224 10.60.255.10   ! subnet server lewat Po5

SRV-SW(config)# ip route 10.60.0.0 255.255.255.0 10.60.255.5      ! summary CORE-1 lewat Po1
SRV-SW(config)# ip route 10.60.1.0 255.255.255.128 10.60.255.9    ! summary CORE-2 lewat Po2
```

Karena subnet MGMT (10.60.0.192/28) berada di dalam summary CORE-1, SRV-NMS bisa menjangkau semua IP management switch tanpa route tambahan.

## DHCP Terpusat (DHCP Relay)

Semua PC user mendapat IP dari **SRV-DHCP (10.60.8.4)**. SVI VLAN user meneruskan DHCP Discover ke server dengan `ip helper-address`:

```
CORE-1(config)# interface vlan 10
CORE-1(config-if)# ip helper-address 10.60.8.4
```

| Pool | Default gateway | Rentang | Max user |
|---|---|---|---|
| POOL-ADMIN | 10.60.0.1 | 10.60.0.11 – 10.60.0.126 | 116 |
| POOL-ENGINEERING | 10.60.0.129 | 10.60.0.139 – 10.60.0.190 | 52 |
| POOL-WORKSHOP | 10.60.1.1 | 10.60.1.11 – 10.60.1.62 | 52 |
| POOL-OPERATIONS | 10.60.1.65 | 10.60.1.75 – 10.60.1.94 | 20 |

Sepuluh IP pertama di setiap subnet dicadangkan untuk gateway dan perangkat statis (printer dan sejenisnya).

## Hardening Perangkat

- `hostname`, `enable secret`, `no ip domain-lookup`, dan banner MOTD peringatan akses di semua switch.
- Password console (`line con 0` + `login`) dan `service password-encryption`.
- VTP password di semua anggota domain `TSM-SITE`.
- Port yang tidak dipakai di-shutdown dan diparkir di VLAN 999.

> Password di file `config/` adalah password lab Packet Tracer, bukan password produksi.

## Pengujian

| ID | Uji | Hasil | Bukti |
|---|---|---|---|
| AT-01 | PC8 (VLAN 40) ping host VLAN 10, 20, 30, dan SRV-FILE | Berhasil. Ping pertama ke VLAN 20 timeout karena ARP | [01](screenshot/01-ping-antar-vlan.png) |
| AT-02 | PC-NOC ping IP management ACC-ADM, ACC-OPS, ACC-WS, CORE-1 | Berhasil, 0% loss | [02](screenshot/02-pc-noc-ping-management.png) |
| AT-03 | `show spanning-tree summary` di kedua core | Mode rapid-pvst. CORE-1 root untuk ADMIN, ENGINEERING, MGMT, NATIVE; CORE-2 root untuk OPERATIONS, WORKSHOP | [03](screenshot/03-core1-stp-root.png), [04](screenshot/04-core2-stp-root.png) |
| AT-04 | `show etherchannel summary` di kedua core | Po1–Po4 `SU`, Po5 `RU`, semua member `(P)`, protokol LACP | [05](screenshot/05-core1-etherchannel.png), [06](screenshot/06-core2-etherchannel.png) |
| AT-05 | PC4 (VLAN 30) ping 30x ke SRV-FILE, lalu Fa0/3 (member Po3) dan Fa0/23 (member Po5) di CORE-2 di-shutdown | 30/30 balasan, 0% loss. Po3 dan Po5 tetap up dengan satu member | [07](screenshot/07-member-failover.png), [07b](screenshot/07b-core2-member-down.png) |
| AT-06 | PC8 (VLAN 40) ping 40x ke SRV-FILE, lalu seluruh Po4 di CORE-2 (uplink ke ACC-WS) di-shutdown | 40/40 balasan, 0% loss. Trafik VLAN 40 pindah ke uplink ACC-WS → CORE-1 → Po1 | [08](screenshot/08-uplink-failover-rstp.png), [08b](screenshot/08b-core2-po4-shutdown.png) |
| AT-07 | `show spanning-tree vlan 20` dan `vlan 30` di ACC-OPS | VLAN 20: Po1 Root FWD, Po2 Altn BLK. VLAN 30: Po2 Root FWD, Po1 Altn BLK | [09](screenshot/09-acc-ops-load-sharing.png) |
| AT-08 | Switch liar SW-VENDOR (VTP server, domain `TSM-SITE`, tanpa password, revision 55) dicolok ke port meja ACC-WS Fa0/5 | BPDU Guard langsung membuat Fa0/5 err-disabled. VLAN database ACC-WS tetap 13 VLAN, revision tetap 49 | [10](screenshot/10-switch-liar-bpduguard.png), [10a](screenshot/10a-sw-vendor-vtp.png), [10b](screenshot/10b-switch-liar-link-merah.png) |
| AT-09 | Priority ACC-WS untuk VLAN 40 diset 0 | CORE-2 tetap root VLAN 40 dan memblokir Po4 (`ROOTGUARDBLOCK`). Setelah priority dikembalikan, ACC-WS kembali memakai Po2 sebagai root port | [11](screenshot/11-root-guard-acc-ws.png), [11b](screenshot/11b-root-guard-core2.png), [11c](screenshot/11c-root-guard-pulih.png) |
| AT-10 | Po1 di-shutdown total | VLAN 40 → VLAN 10 gagal (host unreachable), VLAN 40 → server tetap berhasil. CORE-2 mencatat `ROOTGUARDBLOCK` dan menjadi root VLAN 10 di partisinya sendiri | [12](screenshot/12-po1-putus-total.png), [12b](screenshot/12b-core2-root-guard-po1-down.png) |
| AT-13 | `ipconfig /renew` di PC8 | Dapat 10.60.1.11/26, gateway 10.60.1.1 (IP ke-11, 10 IP pertama tercadang) | [13](screenshot/13-dhcp-relay.png) |
| - | Routing table CORE-1 dan CORE-2 | Connected + 2 static route (summary core lawan dan subnet server) | [14](screenshot/14-routing-table-core1.png), [15](screenshot/15-routing-table-core2.png) |

Semua port yang di-shutdown selama pengujian dikembalikan ke `no shutdown`, priority ACC-WS dikembalikan, Fa0/5 ACC-WS dimatikan lagi, dan SW-VENDOR dihapus dari topologi setelah AT-08. Screenshot sisi CORE-2 (07b, 08b, 12b) diambil dengan mengulang langkah shutdown yang sama.

### Spanning Tree & EtherChannel

| CORE-1 | CORE-2 |
|---|---|
| ![STP CORE-1](screenshot/03-core1-stp-root.png) | ![STP CORE-2](screenshot/04-core2-stp-root.png) |
| ![EtherChannel CORE-1](screenshot/05-core1-etherchannel.png) | ![EtherChannel CORE-2](screenshot/06-core2-etherchannel.png) |

### Per-VLAN Load Sharing (ACC-OPS)

VLAN 20 (milik CORE-1) keluar lewat Po1, VLAN 30 (milik CORE-2) keluar lewat Po2. Kedua uplink terpakai.

![Load sharing ACC-OPS](screenshot/09-acc-ops-load-sharing.png)

### Switch Liar (Replay Insiden VTP)

SW-VENDOR dibuat sebagai VTP server dengan domain yang sama, tanpa password, dan revision 55 (lebih tinggi dari revision produksi 49). Begitu dicolok ke port meja, BPDU Guard mematikan port sebelum trunk atau update VTP sempat terjadi.

| SW-VENDOR: revision 55 | ACC-WS: err-disabled, revision tetap 49 |
|---|---|
| ![SW-VENDOR](screenshot/10a-sw-vendor-vtp.png) | ![BPDU Guard](screenshot/10-switch-liar-bpduguard.png) |

![Link merah ke switch liar](screenshot/10b-switch-liar-link-merah.png)

### Root Guard

| ACC-WS mengklaim root (priority 0) | CORE-2 memblokir Po4 | Pulih setelah priority dikembalikan |
|---|---|---|
| ![ACC-WS](screenshot/11-root-guard-acc-ws.png) | ![CORE-2](screenshot/11b-root-guard-core2.png) | ![Pulih](screenshot/11c-root-guard-pulih.png) |

### Failover

Member EtherChannel putus: ping tetap berjalan tanpa loss, Po3 dan Po5 tetap up dengan member yang tersisa (D = down).

| Ping PC4 → SRV-FILE | CORE-2 setelah member di-shutdown |
|---|---|
| ![Member failover](screenshot/07-member-failover.png) | ![Member down](screenshot/07b-core2-member-down.png) |

Uplink CORE-2 ↔ ACC-WS putus total: Rapid PVST+ memindahkan VLAN 40 ke uplink CORE-1 tanpa ping yang hilang.

| Ping PC8 → SRV-FILE | CORE-2 Po4 shutdown |
|---|---|
| ![Uplink failover](screenshot/08-uplink-failover-rstp.png) | ![Po4 shutdown](screenshot/08b-core2-po4-shutdown.png) |

### Known Limitation: Po1 Putus Total

Routing antar-core terputus karena transit VLAN 900 hanya lewat Po1. Root Guard di downlink CORE-2 memblokir BPDU root VLAN 10 yang kini datang lewat access switch.

| Ping PC8 saat Po1 mati | CORE-2: ROOTGUARDBLOCK |
|---|---|
| ![Po1 putus](screenshot/12-po1-putus-total.png) | ![Root guard](screenshot/12b-core2-root-guard-po1-down.png) |

### DHCP Relay & Routing Table

![DHCP relay](screenshot/13-dhcp-relay.png)

| CORE-1 | CORE-2 |
|---|---|
| ![Routing CORE-1](screenshot/14-routing-table-core1.png) | ![Routing CORE-2](screenshot/15-routing-table-core2.png) |

## Known Limitations

Keterbatasan ini muncul karena materi FHRP dan dynamic routing belum dipelajari. Semuanya disengaja dan didokumentasikan.

- **Gateway tanpa redundansi.** Kalau CORE-1 mati, VLAN 10, 20, dan 90 kehilangan gateway. Solusi produksinya: HSRP dengan SVI di kedua core.
- **Po1 putus total memutus routing antar-core.** Transit VLAN 900 hanya lewat Po1. Selain itu, Root Guard di downlink membuat port core masuk root-inconsistent untuk VLAN milik core lawan, karena BPDU root kini datang lewat access switch (terbukti di AT-10).
- **Link core ↔ SRV-SW tanpa jalur cadangan routing.** Kalau seluruh Po5 di CORE-1 putus, subnet milik CORE-1 kehilangan akses ke server. Static route tidak bisa berpindah jalur sendiri; solusinya floating static route atau dynamic routing.
- **Satu uplink ACC-ADM blocking total.** Semua VLAN ACC-ADM milik CORE-1, sehingga uplink ke CORE-2 hanya menjadi cadangan.

## Pelajaran dari Troubleshooting

- **VLSM untuk summarization harus dikelompokkan per pemilik gateway.** Alokasi pertama yang hanya berurutan dari host terbanyak membuat subnet CORE-1 dan CORE-2 bercampur, sehingga tidak ada summary yang bersih.
- **Bentuk EtherChannel dulu, baru setting trunk di interface Port-channel.** Member dengan konfigurasi berbeda akan ter-suspend.
- **Nomor `channel-group` di Packet Tracer dibatasi 1–6.** Nomor Port-channel berlaku lokal, jadi satu link boleh bernomor berbeda di kedua ujungnya.
- **Packet Tracer kadang ikut menampilkan member EtherChannel di `show spanning-tree`.** Status bundle sebenarnya dicek dengan `show etherchannel summary`.
- **PortFast global tidak tampil sebagai "Edge" di ringkasan STP Packet Tracer.** Verifikasinya lewat `show spanning-tree interface fa0/1 detail` ("portfast mode by default").
- **Mask di static route harus sama dengan mask subnet tujuan.** Route ke subnet server sempat ditulis /28 padahal subnetnya /27.
- **Mask SVI management harus konsisten di semua switch.** Satu switch dengan mask /27 di subnet /28 sempat membuat IP management tidak seragam.
- **Setelah Po1 dipulihkan, routing antar-core butuh beberapa detik.** Ping pertama ke VLAN core lawan sempat timeout sebelum STP dan SVI 900 kembali normal.
- **Rentang DHCP diatur lewat Start IP dan Maximum Users** di Server-PT untuk mencadangkan 10 IP pertama.

## Struktur Folder

```
├── config/          # running-config tiap switch
├── screenshot/      # bukti pengujian (ping, STP, EtherChannel, failover, DHCP)
├── topology/        # gambar topologi
├── topology.pkt     # file Cisco Packet Tracer
├── LICENSE
└── README.md
```

## Tools

- Cisco Packet Tracer 9.0
- Materi: Jeremy's IT Lab – Free CCNA 200-301 (Day 1–23)
