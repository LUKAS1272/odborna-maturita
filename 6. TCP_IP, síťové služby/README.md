# 6. TCP/IP, síťové služby

TCP/IP je sada protokolů, na kterých stojí celý dnešní internet. Otázka pokrývá **srovnání ISO/OSI a TCP/IP, příklady protokolů a PDU na vrstvách, význam adresace na jednotlivých vrstvách a IPv4/IPv6 adresaci včetně struktury hlavičky**.

## Komparace ISO/OSI × TCP/IP

**TCP/IP** (Transmission Control Protocol / Internet Protocol) je sada protokolů, které prakticky používá celý dnešní internet. **OSI** je starší teoretický referenční model. TCP/IP vychází z reálné praxe a prosadil se díky **jednoduchosti, škálovatelnosti** a tomu, že už existoval (ARPANET → internet).

![Mapování TCP/IP ↔ OSI a nejvýznamnější protokoly na vrstvách](./images/tcpip-osi-protokoly.png)

*Mapování TCP/IP ↔ OSI a nejvýznamnější protokoly na vrstvách.*

| OSI (7 vrstev) | TCP/IP (4 vrstvy) | PDU | Typická adresa |
|---|---|---|---|
| 7. Aplikační / 6. Prezentační / 5. Relační | 4. Aplikační | data / zpráva | URL, doména, port |
| 4. Transportní | 3. Transportní | segment (TCP) / datagram (UDP) | port |
| 3. Síťová | 2. Internetová | paket | IP adresa |
| 2. Linková / 1. Fyzická | 1. Síťové rozhraní | rámec / bity | MAC adresa |

**Hlavní rozdíly:**

- OSI má **7 vrstev**, je striktní a teoretický; TCP/IP má **4 vrstvy** (slučuje 3 nejvyšší + 2 nejnižší).
- OSI vznikl **shora dolů** (návrh modelu, pak protokoly); TCP/IP **zdola** (nejdřív protokoly, pak model).
- TCP/IP se prosadil díky jednoduchosti a tomu, že fungoval; OSI zůstal hlavně **vzdělávacím / referenčním rámcem**.

**PDU (Protocol Data Unit)** = standardizovaný název datové jednotky na dané vrstvě. Při odesílání se data **enkapsulují** (vyšší vrstva předá nižší, ta přidá svou hlavičku → vznikne nová PDU); při příjmu se zase **rozbalují**.

## Adresace na vrstvách TCP/IP

Každá vrstva má vlastní typ adresy. Adresy z různých vrstev se **vnoří do sebe** (Ethernet rámec [MAC] → IP paket [IP] → TCP segment [port] → aplikační data).

- **Aplikační vrstva** – **doména / URL** (`www.example.com`); DNS překládá doménu na IP. Identifikuje konkrétní službu v internetu.
- **Transportní vrstva** – **číslo portu** (16 bit, 0–65 535) – identifikuje konkrétní aplikaci/proces na uzlu. Kombinace `IP + port` se nazývá **socket**.
- **Internetová vrstva** – **IP adresa** (IPv4 32 bit, nebo IPv6 128 bit). Logická adresa uzlu. **Zůstává stejná** po celé cestě paketu (pokud nejde o NAT).
- **Vrstva síťového rozhraní** – **MAC adresa** (48 bit) – fyzická adresa síťové karty. **Na každém skoku** (routeru) se zdrojová a cílová MAC přepíše.

**Překlad mezi adresami:**

- **DNS** – doména → IP,
- **ARP** – IP → MAC v lokální síti,
- **NAT** – privátní IP → veřejná IP.

## Protokoly na vrstvách TCP/IP

### Aplikační vrstva (PDU: data / zpráva)

- **HTTP / HTTPS (80 / 443)** – přenos webových stránek; HTTPS tuneluje HTTP přes **TLS** pro šifrování a integritu dat.
- **DNS (53)** – překlad doménových jmen na IP. Hierarchická distribuovaná databáze: root → TLD `.cz` → doména `example` → subdoména `www`.
- **DHCP (67 server / 68 klient)** – automatické přidělení IP, masky, brány a DNS klientům. **4 kroky DORA**: Discover → Offer → Request → Acknowledge.

  ![Průběh DHCP – 4 kroky DORA mezi klientem a serverem](./images/dhcp-dora.png)

  *Průběh DHCP – 4 kroky DORA mezi klientem a serverem.*

- **FTP / SFTP (21, 20 / 22)** – přenos souborů. **FTP** přenáší v plain textu (včetně hesel – nevhodné). **SFTP** tuneluje přes SSH.
- **SSH (22)** – zabezpečená vzdálená administrace. Šifrování, výměna klíčů, autentizace heslem nebo klíčem.
- **Telnet (23)** – starší, nešifrovaný vzdálený terminál. Nahrazený SSH; dnes jen pro testování spojení.
- **SMTP / POP3 / IMAP (25 / 110 / 143)** – odesílání e-mailů (SMTP) a příjem (POP3 stahuje lokálně a smaže ze serveru; IMAP nechává na serveru, vhodné pro více zařízení).
- **NTP (123)** – synchronizace času.
- **SNMP (161/162)** – správa síťových zařízení (monitoring přes ICMP, MIB).

### Transportní vrstva (PDU: segment / datagram)

- **TCP (Transmission Control Protocol)** – **spolehlivý, spojovaný**. **3-way handshake** (SYN → SYN-ACK → ACK), potvrzování (ACK), retransmise ztracených, řízení toku (sliding window) a přetížení (congestion control). Hlavička 20–60 B. Použití: web, e-mail, SSH, FTP.
- **UDP (User Datagram Protocol)** – **nespolehlivý, bezstavový**. Bez handshaku, bez potvrzování. Nízká režie a latence. Hlavička jen 8 B. Použití: DNS, VoIP, streamování, online hry, DHCP.

  ![TCP navazuje spojení handshakem, UDP posílá datagramy bez potvrzování](./images/tcp-vs-udp.png)

  *TCP navazuje spojení handshakem, UDP posílá datagramy bez potvrzování.*

**Rozsahy portů (16 bit, 0–65 535):**

- **Well-known (0–1023)** – standardní protokoly: HTTP 80, HTTPS 443, SSH 22, DNS 53, SMTP 25.
- **Registered (1024–49151)** – přiřazené IANA konkrétním službám: MySQL 3306, RDP 3389, Minecraft 25565.
- **Dynamic / private / ephemeral (49152–65535)** – krátkodobě přidělované klientům pro odchozí spojení.

### Internetová vrstva (PDU: paket)

- **IPv4 / IPv6** – logické adresování a směrování paketů mezi sítěmi. Základní stavební kámen internetu.
- **ICMP** – kontrolní a chybové zprávy: `ping` (echo request/reply), `traceroute`, „host/network unreachable", „TTL expired".
- **ARP** – překlad IP → MAC v lokální síti („Kdo má IP `192.168.1.1`?" broadcast → vlastník odpoví unicastem).
- **IGMP** – řízení multicastových skupin (IPTV, streaming).

### Vrstva síťového rozhraní (PDU: rámec / bity)

- **Ethernet (IEEE 802.3)** – rámce s MAC adresami. UTP CAT 5e/6/6a/7, optika.
- **Wi-Fi (IEEE 802.11)** – bezdrátový Ethernet. Varianty a/b/g/n/ac (Wi-Fi 5) / ax (Wi-Fi 6) / be (Wi-Fi 7).
- **PPP (Point-to-Point Protocol)** – point-to-point spojení (vytáčené připojení, mobilní data, WAN linky).

## IPv4 adresace

IPv4 adresa je **32bitové číslo** zapisované ve formě **4 oktetů oddělených tečkami** v desítkové soustavě (např. `192.168.1.10`). Celkem **2³² ≈ 4,3 miliardy adres** – dnes vyčerpáno (IANA rozdala poslední bloky v 2011).

### Struktura adresy a maska podsítě

IP adresa se dělí na dvě části:

- **Síťová část (prefix)** – identifikuje síť/podsíť,
- **Hostitelská část (host)** – identifikuje konkrétní zařízení v rámci sítě.

**Maska podsítě (subnet mask)** určuje hranici mezi nimi. Skládá se z řady **jedniček** (síťová část) následované **nulami** (host). Zapisuje se:

- **dekadicky:** `255.255.255.0`,
- **CIDR notací:** `/24` (= 24 jedniček v masce).

**Příklad:** `192.168.1.10/24`

- síť = `192.168.1.0`,
- host = `10`,
- maska = `255.255.255.0`,
- k dispozici `2⁸ − 2 = 254` hostů (mínus síť a broadcast).

**V každé podsíti jsou rezervované 2 adresy:**

- **první adresa** = **adresa sítě** (např. `.0`),
- **poslední adresa** = **broadcast** (např. `.255`).

### Třídy adres (historické, dnes nahrazeno CIDR)

| Třída | Rozsah | Default maska | Použití |
|---|---|---|---|
| **A** | 1.0.0.0 – 126.255.255.255 | /8 (255.0.0.0) | velmi velké sítě |
| **B** | 128.0.0.0 – 191.255.255.255 | /16 (255.255.0.0) | střední sítě |
| **C** | 192.0.0.0 – 223.255.255.255 | /24 (255.255.255.0) | malé sítě (LAN) |
| **D** | 224.0.0.0 – 239.255.255.255 | – | multicast |
| **E** | 240.0.0.0 – 255.255.255.255 | – | experimentální |

**CIDR (Classless Inter-Domain Routing)** zrušil pevné třídy a umožnil libovolnou délku prefixu (`/30`, `/22`, …) – flexibilnější využití adresního prostoru.

### Privátní rozsahy (RFC 1918)

Nesměrovatelné v internetu – nutný NAT na hranici LAN ↔ internet.

- `10.0.0.0/8` (10.x.x.x) – velké podnikové sítě,
- `172.16.0.0/12` (172.16–31.x.x) – středně velké,
- `192.168.0.0/16` (192.168.x.x) – domácnost, malé firmy,
- `127.0.0.0/8` – **loopback (localhost)**,
- `169.254.0.0/16` – **APIPA / link-local** (automaticky, když selže DHCP).

### Hlavička IPv4 (20–60 B)

Variabilní délka. Každý router musí hlavičku zpracovat → IPv4 hlavička je z hlediska výkonu daň.

- **Version (4 bit)** – hodnota 4 pro IPv4.
- **IHL (Internet Header Length)** – délka hlavičky v 32bitových slovech (min. 5 = 20 B).
- **ToS / DSCP** – priorita (QoS).
- **Total Length** – délka paketu včetně dat (max. 65 535 B).
- **Identification, Flags, Fragment Offset** – fragmentace velkých paketů, pokud cesta má menší MTU.
- **TTL (Time To Live)** – limit skoků; každý router dekrementuje o 1; při 0 se paket zahodí (ochrana proti smyčkám).
- **Protocol** – typ navazujícího protokolu (1 = ICMP, 6 = TCP, 17 = UDP).
- **Header Checksum** – kontrolní součet hlavičky (počítá se na každém routeru znovu, protože se mění TTL).
- **Source / Destination IP Address** – 32 bit zdrojová a cílová adresa.
- **Options + Padding** – volitelné rozšíření (vzácně, např. record route).

## IPv6 adresace

IPv6 je nástupce IPv4, řeší vyčerpání adres. Adresa má **128 bitů (≈ 3,4 × 10³⁸ adres)**. Zapisuje se hexadecimálně v **8 skupinách po 4 znacích oddělených dvojtečkou**.

### Struktura adresy

- **Příklad:** `2001:0db8:85a3:0000:0000:8a2e:0370:7334`
- **Zkracování:**
  - Vedoucí nuly ve skupině lze vynechat: `0db8` → `db8`.
  - **Jedna** souvislá sekvence skupin samých nul se nahradí `::`. Příklad: `2001:db8:85a3::8a2e:370:7334`.
- **Dělení adresy:** prvních **64 bitů = síťový prefix**, dalších **64 bitů = Interface ID**. Prefix se zapisuje jako `/64`.

### Typy IPv6 adres

- **Global Unicast (`2000::/3`)** – veřejně směrovatelná, obdoba veřejné IPv4.
- **Link-local (`fe80::/10`)** – platná jen v jednom segmentu (nepřejde přes router); každé IPv6 rozhraní ji má **automaticky** po startu. Slouží pro NDP, výměnu routovacích zpráv.
- **Unique Local (`fc00::/7`, používané `fd00::/8`)** – obdoba privátních IPv4 adres pro vnitřní sítě.
- **Multicast (`ff00::/8`)** – skupinové doručování. **IPv6 nemá broadcast**, nahrazuje ho multicast (např. `ff02::1` = všechny uzly na linku).
- **Loopback** – `::1` (obdoba `127.0.0.1`).
- **Anycast** – stejná adresa přiřazena více uzlům, paket dorazí k nejbližšímu (DNS root servery).

### Hlavička IPv6 (pevných 40 B)

Zjednodušení oproti IPv4 – **pevná délka**, žádná fragmentace v hlavičce, žádný kontrolní součet (řeší nižší a vyšší vrstvy → router ho nemusí přepočítávat).

- **Version (4 bit)** – hodnota 6.
- **Traffic Class** – priorita (obdoba ToS).
- **Flow Label** – identifikace toku pro QoS.
- **Payload Length** – délka dat za hlavičkou.
- **Next Header** – typ následujícího záhlaví (TCP = 6, UDP = 17, rozšiřující hlavičky pro fragmentaci atd.).
- **Hop Limit** – obdoba TTL.
- **Source / Destination Address** – 128bitové adresy.

### Hlavní výhody IPv6 oproti IPv4

- **Obrovský adresní prostor** (≈ 3,4 × 10³⁸) – není třeba NAT, end-to-end konektivita.
- **Jednodušší a pevně dlouhá hlavička** – rychlejší zpracování v routerech.
- **Vestavěný IPsec** – šifrování a autentizace na síťové vrstvě (volitelně).
- **SLAAC** – automatická konfigurace adres bez DHCP serveru.
- **Nahrazení broadcastu multicastem** – méně režie v síti.
- **Lepší podpora mobility** (Mobile IPv6) a **autoconfigurace**.

### Tranzitní mechanismy (IPv4 ↔ IPv6)

Protože přechod není okamžitý, existují přechodové techniky:

- **Dual stack** – zařízení podporuje obě verze současně,
- **Tunneling (6in4, 6to4, Teredo)** – zabaluje IPv6 pakety do IPv4,
- **NAT64 / DNS64** – překlad mezi sítěmi.
