Readme.MD

Delivery Service L2 | Metro Ethernet Simulation

Project ini mensimulasikan layanan Layer 2 Delivery menggunakan perangkat Mikrotik. Tujuan utamanya adalah menyediakan & mengizinkan konektivitas / pertukaran data secara transparan antar dua lokasi (Customer Edge) melalui scheme Infrastructure Enterprise Intercity (Antar Kota), memungkinkan pertukaran traffic Layer 2 (Ethernet frames) seolah-olah kedua lokasi terhubung dalam satu switch lokal.

## 🛠️ Tech Stack
 **Hardware** : 
 - RB941-2nD (DPS-BANYUNET-941)
 - RB941-2nD (JKT-DISTRO-01)
 - CCR1009-7G-1C (RO MPLS ANDAKASA (LAB))
- 
- RB951Ui-2HnD (SW CORE VLAN - DPS - PENATIH)
- RB750Gr3 (CORE - AS211407 - DPS - PENATIH)
- RB2011iL (DR02.1 - DPS - PEMOGAN - 2011iL)
 	
 **Protocol** : 
- Bridge Protocol (RSTP/MSTP)
- Vlan Tagging : 
- Tunnel : EoIP, SSTP
 	
## Configuration :
**Device** : RB941-2nD (JKT-DISTRO-01)
 **Desc** : Device berikut di labeli hostname (JKT-DISTRO-01) dan berfungsi sebagai PE untuk membentuk link Trunk & Access menuju PE (Provider Edge) & CE (Customer Edge)
 
 **Note** : Dikarenakan perangkat ini menggunakan Service Broadband yang tidak include Static Public IP, sehingga menggunakan service Provider lain untuk Static Public IP yang di delivery via service SSTP yang memungkinkan saat ini router JKT-DIKT-STRO-01 memiliki Static Public IP /32
 
 Lalu untuk Interkoneksi antar Core / PE berdasarkan topologi, Perangkat [ADKS-DISTRO-01] menggunakan service SSTP yang di create oleh PE (JKT-DIKT-STRO-01) agar PE lain dapat terkoneksi langsung via tunnel SSTP yang di deliver oleh PE (JKT-DIKT-STRO-01)
 
## Management IP :

1. Public IP : 41.216.x.x/32
Desc : Pada node PE ini, Public IP /32 berfungsi sebagai gateaway / dst. address agar service SSTP dapat di dial oleh PE lain untuk delivery service L2 nanti 
	
2. Service SSTP :

- Local Address : 10.51.1.1/32
```
[TO DPS-BANYUNET-941]
 3   name="to-dps" service=sstp caller-id="" password="dps1231" profile=default local-address=10.51.1.1 
     remote-address=10.52.2.2 routes="" ipv6-routes="" limit-bytes-in=0 limit-bytes-out=0 
     last-logged-out=nov/24/2026 16:00:44 last-caller-id="10.50.1.2" last-disconnect-reason=peer-request 

[TO ADKS-DISTRO-01]
 4   name="to-adks" service=sstp caller-id="" password="adks123" profile=default local-address=10.51.1.1 
     remote-address=10.53.3.3 routes="" ipv6-routes="" limit-bytes-in=0 limit-bytes-out=0 
     last-logged-out=nov/27/2026 00:49:48 last-caller-id="41.216.191.64" last-disconnect-reason=port-error 
```
- Remote Address : 10.52.2.2/32 [DPS-BANYUNET-941], 10.53.3.3/32 [ADKS-DISTRO-01]

3. EoIP Tunnel :

- Remote Address : 10.52.2.2/32 [DPS-BANYUNET-941] >< [tunnelID:199]
- Remote Address : 10.53.3.3/32 [ADKS-DISTRO-01] >< [tunnelID:2007]

```
@JKT-DISTRO-01] > int eoip pr detail 
Flags: X - disabled, R - running 
 0  R ;;; RO. DPS-BANYU-941
      name="eoip-tunnel1" mtu=auto actual-mtu=1458 l2mtu=65535 mac-address=02:57:85:D0:A5:CF arp=enabled 
      arp-timeout=auto loop-protect=default loop-protect-status=off loop-protect-send-interval=5s 
      loop-protect-disable-time=5m local-address=0.0.0.0 remote-address=10.52.2.2 tunnel-id=199 keepalive=10s,10 
      dscp=inherit clamp-tcp-mss=yes dont-fragment=no allow-fast-path=yes 
      
 1  R ;;; RO. NOC ADKS
      name="eoip-tunnel2" mtu=auto actual-mtu=1458 l2mtu=65535 mac-address=02:7A:8A:A7:70:19 arp=enabled 
      arp-timeout=auto loop-protect=default loop-protect-status=off loop-protect-send-interval=5s 
      loop-protect-disable-time=5m local-address=0.0.0.0 remote-address=10.53.3.3 tunnel-id=2007 keepalive=10s,10 
      dscp=inherit clamp-tcp-mss=yes dont-fragment=no allow-fast-path=yes
```
		
		
		
4. Interface :
- **EoIP**
```
@JKT-DISTRO-01] > int eoip pr detail 
Flags: X - disabled, R - running 
 0  R ;;; RO. DPS-BANYU-941
      name="eoip-tunnel1" mtu=auto actual-mtu=1458 l2mtu=65535 mac-address=02:57:85:D0:A5:CF arp=enabled 
      arp-timeout=auto loop-protect=default loop-protect-status=off loop-protect-send-interval=5s 
      loop-protect-disable-time=5m local-address=0.0.0.0 remote-address=10.52.2.2 tunnel-id=199 keepalive=10s,10 
      dscp=inherit clamp-tcp-mss=yes dont-fragment=no allow-fast-path=yes 
      
 1  R ;;; RO. NOC ADKS
      name="eoip-tunnel2" mtu=auto actual-mtu=1458 l2mtu=65535 mac-address=02:7A:8A:A7:70:19 arp=enabled 
      arp-timeout=auto loop-protect=default loop-protect-status=off loop-protect-send-interval=5s 
      loop-protect-disable-time=5m local-address=0.0.0.0 remote-address=10.53.3.3 tunnel-id=2007 keepalive=10s,10 
      dscp=inherit clamp-tcp-mss=yes dont-fragment=no allow-fast-path=yes
```
- Bridge : L2 | 101920262016 PT. BanyuNet @BRIDGE-LL-01

Create Bridge 
```
  1 R ;;; L2 | 101920262016 PT. BanyuNet @RO. NOC ADKS
     name="L2 | 101920262016 PT. BanyuNet @BRIDGE-LL-01" mtu=auto actual-mtu=1500 l2mtu=1590 arp=enabled 
     arp-timeout=auto mac-address=02:7A:8A:A7:70:19 protocol-mode=rstp fast-forward=yes igmp-snooping=no auto-mac=yes 
     ageing-time=5m priority=0x8000 max-message-age=20s forward-delay=15s transmit-hold-count=6 vlan-filtering=no 
     dhcp-snooping=no
```
Add port to Bridge [NAME_BRIDGE]

```
 2     interface=eoip-tunnel1 bridge=bridge-eoip priority=0x80 path-cost=10 internal-path-cost=10 edge=auto 
       point-to-point=auto learn=auto horizon=none auto-isolate=no restricted-role=no restricted-tcn=no pvid=1 
       frame-types=admit-all ingress-filtering=no unknown-unicast-flood=yes unknown-multicast-flood=yes 
       broadcast-flood=yes tag-stacking=no bpdu-guard=no trusted=no multicast-router=temporary-query fast-leave=no 

 3     interface=ether4 bridge=bridge-eoip priority=0x80 path-cost=10 internal-path-cost=10 edge=auto 
       point-to-point=auto learn=auto horizon=none hw=yes auto-isolate=no restricted-role=no restricted-tcn=no pvid=1 
       frame-types=admit-all ingress-filtering=no unknown-unicast-flood=yes unknown-multicast-flood=yes 
       broadcast-flood=yes tag-stacking=no bpdu-guard=no trusted=no multicast-router=temporary-query fast-leave=no
```

- xvlan1005-101 (QinQ) to [RO MPLS ANDAKASA (LAB)]
- svlan2010-101 (QinQ) to [DPS-BANYUNET-941] 
