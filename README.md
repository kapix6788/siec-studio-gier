# Sieć dla studia gier: 1405 pracowników, 2 budynki (Cisco Packet Tracer)

Projekt sieci kampusowej dla studia gier, zbudowany w Cisco Packet Tracer 9.0.1.
Punktem wyjścia był projekt z przedmiotu *Sieci komputerowe*. Jego dokumentacja (inwentaryzacja, potrzeby użytkowników, adresacja, dobór urządzeń) powstała w 4-osobowym zespole. Plik Packet Tracera się nie zachował, więc odtworzyłem projekt sam: poprawiłem błędy z dokumentacji, urealniłem strukturę firmy i rozbudowałem sieć.

**W skrócie:**
- 7 VLAN-ów dla grup działów + 5 VLAN-ów infrastruktury (zarządzanie, serwery, drukarki, kamery, Wi-Fi gości),
- przełącznik L3 jako rdzeń: routing między VLAN-ami na interfejsach SVI,
- dwa łącza między budynkami w EtherChannel (LACP),
- DHCP i DNS na serwerze, DHCP relay (`ip helper-address`),
- router brzegowy z NAT/PAT do symulowanego internetu,
- Wi-Fi gości z dostępem tylko do internetu (ACL),
- SSH do urządzeń tylko z VLAN-u IT, zabezpieczone porty dostępowe (PortFast, BPDU Guard, wyłączone nieużywane porty).

## Topologia

![Topologia](screenshots/01-topologia.png)

```mermaid
flowchart TB
  NET["SRV-INTERNET<br/>203.0.113.10"] --- ISP["ISP · 2911"]
  ISP ---|"WAN 198.51.100.0/30"| R1
  subgraph A["Budynek A"]
    R1["R1 · 2911<br/>NAT, trasa domyślna"]
    CORE["CORE · 3650 (L3)<br/>bramy VLAN-ów, DHCP relay, ACL"]
    SRV1["SRV-1 · DHCP, DNS, WWW<br/>VLAN 100"]
    SWA["SW-A · 2960"]
    PA["PC-BIZNES 10 · PC-PRODUKCJA 20<br/>PC-DEV 30 · PC-ART 40 · PRN-A 110"]
  end
  subgraph B["Budynek B"]
    SWB["SW-B · 2960"]
    PB["PC-QA 50 · PC-CS 60 · PC-IT 70<br/>SRV-2 100"]
    AP["AP-B · Wi-Fi GOSCIE<br/>VLAN 200"]
    L["LAPTOP-GOSC"]
  end
  R1 ---|"10.0.255.0/30"| CORE
  CORE --- SRV1
  CORE ---|"trunk 802.1Q"| SWA
  CORE ===|"EtherChannel 2× trunk"| SWB
  SWA --- PA
  SWB --- PB
  SWB --- AP
  AP -. Wi-Fi .- L
```

## Adresacja

Zasada: **numer VLAN-u = trzeci oktet**. Maska dobrana do liczby osób z zapasem ok. 25%. Cała firma mieści się w 10.0.0.0/16.

| VLAN | Nazwa | Kto | Osób | Sieć | Brama | DHCP |
|---|---|---|---|---|---|---|
| 10 | BIZNES | zarząd, finanse, HR, prawnicy, administracja | 115 | 10.0.10.0/24 | 10.0.10.1 | .11 – .254 |
| 20 | PRODUKCJA | game designerzy, projektanci poziomów, producenci | 210 | 10.0.20.0/23 | 10.0.20.1 | 10.0.20.11 – 10.0.21.254 |
| 30 | DEV | programiści, R&D | 400 | 10.0.30.0/23 | 10.0.30.1 | 10.0.30.11 – 10.0.31.254 |
| 40 | ART | artyści 3D, graficy 2D, animatorzy, dźwięk | 295 | 10.0.40.0/23 | 10.0.40.1 | 10.0.40.11 – 10.0.41.254 |
| 50 | QA | testerzy | 180 | 10.0.50.0/24 | 10.0.50.1 | .11 – .254 |
| 60 | MARKETING_CS | marketing i PR, Customer Support | 180 | 10.0.60.0/24 | 10.0.60.1 | .11 – .254 |
| 70 | IT | helpdesk, administratorzy, cyberbezpieczeństwo | 25 | 10.0.70.0/24 | 10.0.70.1 | .11 – .254 |
| 99 | ZARZADZANIE | switche, AP-y | – | 10.0.99.0/24 | 10.0.99.1 | adresy stałe |
| 100 | SERWERY | SRV-1, SRV-2 | – | 10.0.100.0/24 | 10.0.100.1 | adresy stałe |
| 110 | DRUKARKI | 33 drukarki | – | 10.0.110.0/24 | 10.0.110.1 | adresy stałe |
| 120 | KAMERY | do 70 kamer | – | 10.0.120.0/24 | 10.0.120.1 | adresy stałe |
| 200 | GOSCIE_WIFI | prywatne urządzenia pracowników i goście | ~1760 | 10.0.200.0/21 | 10.0.200.1 | 10.0.200.11 – 10.0.207.254 |
| 999 | NATIVE_NIEUZYWANY | native VLAN na trunkach | – | – | – | – |

Łącza: CORE ↔ R1 `10.0.255.0/30`, R1 ↔ ISP `198.51.100.0/30`, „internet” `203.0.113.0/24` (zakresy dokumentacyjne z RFC 5737).

## Co poprawiłem względem oryginału

| Oryginał | Problem | Teraz |
|---|---|---|
| Działy sumują się do 1135 osób, we wstępie 1405 | niespójne dane wejściowe | działy rozpisane na 1405 osób; dodane działy typowe dla studia gier: producenci, graficy 2D, animatorzy, dźwięk, HR, finanse |
| 100 administratorów i specjalistów bezpieczeństwa | 1 osoba IT na 14 pracowników | 25 osób (18 IT + 7 bezpieczeństwo), ok. 1 na 56 |
| VLAN-y 1–12, a sieci 192.168.10.0 – 192.168.120.0 | numer VLAN-u nie pasuje do adresu | VLAN N ↔ 10.0.N.0 |
| Programiści (350 os.) w /24 | /24 mieści 254 hosty | /23 (510) |
| Wi-Fi dla ~1405 urządzeń w /24, bez numeru VLAN-u | za mała sieć, brak VLAN-u | VLAN 200, /21 (2046) |
| Zarząd w VLAN 1 | VLAN 1 to domyślny VLAN wszystkich portów | VLAN-y od 10, native VLAN = 999 |
| 12 VLAN-ów, po jednym na dział; brak VLAN-ów na serwery, drukarki, kamery, zarządzanie | brak segmentacji infrastruktury | 7 VLAN-ów dla grup działów + 5 VLAN-ów infrastruktury |
| Brak bram, DHCP, dostępu do internetu i reguł bezpieczeństwa | – | rdzeń L3, DHCP relay, NAT, ACL dla gości, SSH tylko z IT |

## Testy

| Test | Oczekiwany wynik |
|---|---|
| `show vlan brief`, `show interfaces trunk`, `show etherchannel summary` | VLAN-y i trunki zgodne z planem, Po1 (LACP) z dwoma portami |
| `ipconfig /all` na komputerach | adresy z puli swojego VLAN-u, przydzielone przez SRV-1 przez relay |
| PC-DEV (bud. A) → PC-QA (bud. B) | ping działa, tracert przez 10.0.30.1 |
| SRV-1 → SRV-2 (ten sam VLAN, różne budynki) | 1 skok, bez routingu |
| `nslookup`, przeglądarka `intranet.studio.internal` | DNS i WWW na SRV-1 działają |
| przeglądarka `www.example.com`, `show ip nat translations` | internet przez NAT/PAT na R1 |
| SRV-INTERNET → komputer w firmie | brak dostępu z internetu do sieci prywatnej |
| laptop gościa → internet / → sieci firmowe | internet działa, sieci 10.0.0.0/8 zablokowane |
| SSH z PC-IT / z PC-DEV | z IT działa, z innych VLAN-ów odrzucone |
| odłączenie jednego kabla między budynkami | ruch płynie dalej drugim łączem EtherChannelu |

## Zrzuty ekranu

### VLAN-y, trunki, EtherChannel

`show vlan brief` na CORE: 13 VLAN-ów, port SRV-1 w VLAN 100.

![show vlan brief](screenshots/02a-vlan-brief.png)

`show interfaces trunk` i `show etherchannel summary`: native VLAN 999, Po1 (SU) z dwoma portami (P).

![trunki i EtherChannel](screenshots/02b-trunk-etherchannel.png)

### Routing na CORE

`show ip interface brief`: porty fizyczne, Po1 i link do R1.

![show ip interface brief](screenshots/03a-ip-interface-brief.png)

Interfejsy SVI wszystkich VLAN-ów w stanie up/up.

![SVI](screenshots/03b-ip-interface-brief-svi.png)

`show ip route`: 13 sieci bezpośrednio podłączonych i trasa domyślna do R1.

![show ip route](screenshots/03c-ip-route.png)

### DHCP przez relay

`ipconfig /all` na PC-DEV: adres 10.0.30.11/23 z serwera 10.0.100.10 w innym VLAN-ie.

![DHCP](screenshots/04-dhcp.png)

### Routing między budynkami

PC-DEV (budynek A) → PC-QA (budynek B): TTL 127, tracert przez bramę 10.0.30.1.

![ping i tracert](screenshots/05-routing-miedzy-budynkami.png)

### DNS

![nslookup](screenshots/06a-dns-nslookup.png)

![intranet po nazwie](screenshots/06b-dns-przegladarka.png)

### Internet i NAT

Strona `www.example.com` z „internetu” otwarta na PC-DEV.

![przeglądarka](screenshots/07a-internet-przegladarka.png)

`show ip nat translations` na R1: adresy prywatne PC-DEV i laptopa gościa zamienione na 198.51.100.2.

![NAT](screenshots/07b-nat-translations.png)

### ACL dla gości

Laptop gościa: sieć firmowa 10.0.10.11 zablokowana, internet 203.0.113.10 działa.

![ACL gości](screenshots/08-acl-goscie.png)

### SSH tylko z IT

Z PC-IT logowanie na SW-A działa, z PC-DEV połączenie odrzucone przez ACL.

![SSH](screenshots/09-ssh.png)

### Awaria jednego łącza EtherChannel

Po usunięciu kabla: Gi1/0/3 (D), Po1 dalej (SU).

![jeden kabel](screenshots/10a-etherchannel-jeden-kabel.png)

Ping z PC-DEV do budynku B przechodzi dalej.

![ping bez jednego kabla](screenshots/10b-etherchannel-ping.png)

Po ponownym podłączeniu oba porty wracają do Po1.

![oba kable](screenshots/10c-etherchannel-oba-kable.png)

## Użyte technologie

VLAN i trunk IEEE 802.1Q · routing między VLAN-ami na przełączniku L3 (SVI) · EtherChannel (LACP) · Rapid PVST+, PortFast, BPDU Guard · DHCP (Server-PT) z relay · DNS i HTTP · NAT/PAT · trasy statyczne i domyślne · rozszerzone i standardowe ACL · SSH v2 · Wi-Fi WPA2-PSK · Cisco Packet Tracer 9.0.1 (Catalyst 3650, 2960, ISR 2911)

## Struktura repozytorium

```
├── README.md
├── siec-studio-gier.pkt      plik Packet Tracera 9.0.1
├── configs/                  konfiguracje urządzeń, podzielone na etapy budowy
│   ├── CORE.txt
│   ├── SW-A.txt
│   ├── SW-B.txt
│   ├── R1.txt
│   └── ISP.txt
└── screenshots/
```

Hasła w `configs/` są wyłącznie laboratoryjne.

## Uproszczenia

Każdy budynek reprezentuje jeden switch dostępowy, a w PT jest po jednym komputerze na VLAN. Brakuje redundancji rdzenia i łącza internetowego (dokument zakładał łącze zapasowe), firewalla i uwierzytelniania 802.1X.

## Autor

Kacper Ogrodowicz · [github.com/kapix6788](https://github.com/kapix6788)
