Delivery Service L2 | Metro Ethernet Simulation

Project ini mensimulasikan layanan Layer 2 Delivery menggunakan perangkat Mikrotik. Tujuan utamanya adalah menyediakan & mengizinkan konektivitas / pertukaran data secara transparan antar dua lokasi (Customer Edge) melalui scheme Infrastructure Enterprise Intercity (Antar Kota), memungkinkan pertukaran traffic Layer 2 (Ethernet frames) seolah-olah kedua lokasi terhubung dalam satu switch lokal.

## 🛠️ Tech Stack
 **Hardware** : 
 - RB941-2nD (DPS-BANYUNET-941)
 - RB941-2nD (JKT-DISTRO-01)
 - CCR1009-7G-1C (RO MPLS ANDAKASA (LAB))
 - CCR1036-8G-2S+ (ADKS-DISTRO-01)
 - RB951Ui-2HnD (SW CORE VLAN - DPS - PENATIH)
 - RB750Gr3 (CORE - AS211407 - DPS - PENATIH)
 - RB2011iL (DR02.1 - DPS - PEMOGAN - 2011iL)
 	
 **Protocol** : 
- Bridging, Tunneling & Vlan
 	
## Configuration :
**Device** : RB941-2nD (JKT-DISTRO-01)
 **Desc** : Device berikut di labeli hostname (JKT-DISTRO-01) dan berfungsi sebagai PE untuk membentuk link Trunk & Access menuju PE (Provider Edge) & CE (Customer Edge)
 
 **Note** : Dikarenakan perangkat ini menggunakan Service Broadband yang tidak include Static Public IP, sehingga menggunakan service Provider lain untuk Static Public IP yang di delivery via service SSTP yang memungkinkan saat ini router JKT-DIKT-STRO-01 memiliki Static Public IP /32
 
 Lalu untuk Interkoneksi antar Core / PE berdasarkan topologi, Perangkat [ADKS-DISTRO-01] menggunakan service SSTP yang di create oleh PE (JKT-DIKT-STRO-01) agar PE lain dapat terkoneksi langsung via tunnel SSTP yang di deliver oleh PE (JKT-DIKT-STRO-01)
 
MANAGEMENT INTERFACE & IP
```
@JKT-DISTRO-01] > ip add pr
Flags: X - disabled, I - invalid, D - dynamic 
 #   ADDRESS            NETWORK         INTERFAvCE
2   ;;; PTP - CORE - AS211407 - DPS - PENATIH
     172.26.1.5/30      172.26.1.4      xvlan1005-101 
9   ;;; PTP - DPS-BANYUNET
     172.26.0.13/30     172.26.0.12     svlan2007-101
	;;; PTP - DPS-BANYUNET-941 VIA SSTP
12 D 10.51.1.1/32       10.52.2.2       <sstp-to-dps>
	;;; PTP - ADKS-DISTRO-01 VIA SSTP                                      
13 D 10.51.1.1/32       10.54.4.4       <sstp-ro-lab> 
 ```
EOIP INTERFACE :
```
@JKT-DISTRO-01] > int eoip pr det
Flags: X - disabled, R - running 
 0  R ;;; RO. DPS-BANYU-941
      name="eoip-tunnel1" mtu=auto actual-mtu=1458 l2mtu=65535 mac-address=02:57:85:D0:A5:CF arp=enabled arp-timeout=auto 
      loop-protect=default loop-protect-status=off loop-protect-send-interval=5s loop-protect-disable-time=5m local-address=0.0.0.0 
      remote-address=10.52.2.2 tunnel-id=199 keepalive=10s,10 dscp=inherit clamp-tcp-mss=yes dont-fragment=no allow-fast-path=yes 
 2  R ;;; RO.ADKS-DISTRO-01
      name="eoip-tunnel3" mtu=1500 actual-mtu=1500 l2mtu=65535 mac-address=02:7A:8A:A7:70:19 arp=enabled arp-timeout=auto 
      loop-protect=default loop-protect-status=off loop-protect-send-interval=5s loop-protect-disable-time=5m local-address=10.51.1.1 
      remote-address=10.54.4.4 tunnel-id=2008 keepalive=10s,10 dscp=inherit clamp-tcp-mss=yes dont-fragment=no allow-fast-path=yes
```
