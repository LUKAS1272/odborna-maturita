# 4. Počítačové sítě, topologie

Počítačová síť propojuje zařízení tak, aby spolu mohla **komunikovat a sdílet prostředky**. Aby vůbec dala dohromady řeč, potřebují všichni dodržovat společná pravidla – **protokoly** seskupené do **vrstvových modelů**. Otázka pokrývá **modely ISO/OSI a TCP/IP, adresování na jejich vrstvách, příklady protokolů a fyzické i logické topologie**.

## Základní pojmy

- **Počítačová síť** – propojení zařízení (PC, switche, routery, kabely, AP) pro komunikaci a sdílení prostředků (soubory, tiskárny, internet) podle definovaných pravidel.
- **Uzel (node)** – aktivní (PC, server, switch, router) nebo pasivní zařízení v síti. Každý aktivní uzel má alespoň jednu adresu (MAC, IP).
- **Protokol** – přesně definovaná sada pravidel pro komunikaci: formát zpráv, pořadí, adresování, reakce na chyby. Typicky RFC dokumenty (např. RFC 793 = TCP).
- **MAC adresa** – 48bitový fyzický identifikátor síťového rozhraní (např. `00:1A:2B:3C:4D:5E`); globálně unikátní; pracuje na linkové vrstvě.
- **IP adresa** – logická adresa uzlu v síti; **IPv4** (32 bit, např. `192.168.1.10`) nebo **IPv6** (128 bit, např. `2001:db8::1`); pracuje na síťové vrstvě.
- **Port** – 16bitové číslo (0–65 535) identifikující službu/aplikaci na uzlu (např. 80 = HTTP, 443 = HTTPS); pracuje na transportní vrstvě.
- **Klient / Server** – klient aktivně posílá žádosti, server pasivně naslouchá a obsluhuje je.
- **P2P (peer-to-peer)** – rovnocenní účastníci komunikují přímo (BitTorrent, blockchain); s počtem stanic roste přenosová kapacita celé sítě.
- **LAN / MAN / WAN** – Local (do budovy/areálu) / Metropolitan (město) / Wide (kontinent, internet) Area Network.

## Topologie sítí

**Topologie** popisuje způsob propojení zařízení v síti. Rozlišují se:

- **Fyzická topologie** – skutečné fyzické zapojení kabelů a uzlů,
- **Logická topologie** – způsob, jakým data sítí *protékají* – nemusí být totožná s fyzickou.

### Fyzická topologie

![Základní typy fyzických topologií sítě](./images/topologie-typy.png)

*Základní typy fyzických topologií sítě.*

- **Point-to-Point** – přímé spojení **dvou** zařízení, dedikovaná linka. Nejjednodušší, ale nepoužitelná pro skupinu.
- **Sběrnicová (BUS)** – všechny stanice sdílejí **jeden hlavní kabel (páteř)**. Levné, ale **přerušení kabelu shodí celou síť** a v daný okamžik smí vysílat jen jedna stanice. Historicky 10BASE-2/-5 Ethernet.
- **Kruhová (RING)** – uzly propojené **do kruhu**, signál putuje jedním směrem skrz všechny. Výpadek jednoho uzlu může přerušit celý kruh – řeší se **dvojitým kruhem (FDDI)** nebo Token Ringem.
- **Hvězdicová (STAR)** – každý uzel připojen **vlastním kabelem k centrálnímu prvku** (switch, hub). Selhání kabelu odpojí jen jednu stanici. **Dnes nejrozšířenější** topologie LAN.
- **Stromová (TREE)** – hierarchické spojení několika hvězd do větší struktury (typická firemní LAN: páteřní switch → patrové switche → koncová zařízení).
- **Plná (MESH)** – **každý uzel propojen s každým** (`n·(n−1)/2` spojů). Maximální redundance a spolehlivost, ale velmi nákladné. Páteřní sítě, kritická infrastruktura.
- **Hybridní / smíšená** – kombinace více topologií do jednoho funkčního celku (typicky STAR + TREE + kousky MESH v páteři).

### Logická topologie

Logická topologie udává **způsob, jakým data sítí protékají**, a může se lišit od fyzické.

- **Ethernet / CSMA/CD** – nejrozšířenější. Stanice poslouchá médium, **při volnu vysílá**, **při kolizi** (současné vysílání) → náhodný backoff a retry.
- **Token Ring** – řídicí prvek pouští po kruhu **token (značku)**. Vysílat smí jen stanice, která token drží – pak ho předá dál. Deterministické zpoždění, dnes historické.
- **Klasický Ethernet na hubu má fyzicky hvězdu, ale logicky sběrnici** (všechny stanice sdílejí jednu kolizní doménu).

## Síťové modely

Síťové modely dělí komunikaci do **vrstev**, kde každá řeší jeden dílčí problém a komunikuje s vyšší/nižší vrstvou přes definované rozhraní. Výhody: modularita, snazší vývoj, výměna jednotlivých vrstev (např. WiFi za Ethernet) bez ovlivnění zbytku.

Existují dva hlavní modely:

- **ISO/OSI** – 7vrstvý **referenční** (teoretický) model, slouží jako standard pro popis komunikace,
- **TCP/IP** – 4vrstvý **praktický** model, který reálně používá internet; vrstvy z OSI slučuje.

### ISO/OSI – 7 vrstev

![Sedm vrstev modelu OSI a jejich hlavní funkce](./images/osi-7-vrstev.png)

*Sedm vrstev modelu OSI a jejich hlavní funkce.*

Pomůcka pro zapamatování (zdola nahoru): **F**yzická – **L**inková – **S**íťová – **T**ransportní – **R**elační – **P**rezentační – **A**plikační (anglicky: *Please Do Not Throw Sausage Pizza Away*).

| # | Vrstva | Funkce | Příklady |
|---|---|---|---|
| 7 | **Aplikační** | rozhraní mezi uživatelem/aplikací a sítí | HTTP, SMTP, FTP, DNS, SSH |
| 6 | **Prezentační** | formát dat – kódování, komprese, šifrování | TLS/SSL, JPEG, ASCII↔EBCDIC |
| 5 | **Relační** | navazování, řízení a ukončování relací | NFS, RPC, NetBIOS |
| 4 | **Transportní** | spolehlivost end-to-end, segmentace, řízení toku | TCP, UDP |
| 3 | **Síťová** | směrování paketů mezi sítěmi, logické adresy | IP, ICMP, ARP, router |
| 2 | **Linková (Data Link)** | přenos rámců v lokálním segmentu, fyzické adresy | Ethernet, Wi-Fi, switch, MAC |
| 1 | **Fyzická** | přenos bitů – napěťové úrovně, frekvence, konektory | UTP, optika, RJ-45, vysílač |

### TCP/IP model a mapování na OSI

![Mapování sedmi vrstev OSI na čtyři vrstvy TCP/IP](./images/osi-vs-tcpip.png)

*Mapování sedmi vrstev OSI na čtyři vrstvy TCP/IP.*

| # | Vrstva TCP/IP | Odpovídá OSI | Hlavní role |
|---|---|---|---|
| 4 | **Aplikační** | 7 + 6 + 5 (Aplikační, Prezentační, Relační) | aplikační protokoly (HTTP, DNS, SMTP, …) |
| 3 | **Transportní** | 4 (Transportní) | TCP (spolehlivý, spojovaný) / UDP (nespolehlivý, rychlý) |
| 2 | **Internetová (Internet)** | 3 (Síťová) | IP směrování paketů mezi sítěmi |
| 1 | **Síťové rozhraní (Network Access)** | 2 + 1 (Linková, Fyzická) | Ethernet, Wi-Fi, PPP, kabely, konektory |

**Hlavní rozdíly OSI × TCP/IP:**

- OSI má **7 vrstev**, je striktní a teoretický; TCP/IP má **4 vrstvy** (slučuje 3 nejvyšší + 2 nejnižší).
- OSI vznikl **shora dolů** (nejdřív model, pak protokoly); TCP/IP **zdola** (protokoly se prosadily, model je popsal zpětně).
- TCP/IP se prosadil díky **jednoduchosti a tomu, že už fungoval** (ARPANET, internet).

## Adresování na vrstvách TCP/IP

Každá vrstva má vlastní typ adresy a vlastní jednotku dat. Při odesílání se data **enkapsulují** – vyšší vrstva předává nižší, ta přidá svou hlavičku.

| Vrstva | Adresa | Příklad | Datová jednotka (PDU) |
|---|---|---|---|
| Aplikační | URL / doména | `www.example.com` | data / zpráva |
| Transportní | port (16 bit, 0–65 535) | 80 (HTTP), 443 (HTTPS), 22 (SSH) | segment (TCP) / datagram (UDP) |
| Internetová | IP adresa | `192.168.1.10` / `2001:db8::1` | paket |
| Síťové rozhraní | MAC adresa | `00:1A:2B:3C:4D:5E` | rámec (frame) / bity |

**Důležité poznámky:**

- V jedné datové jednotce jsou adresy z několika vrstev **vnořené do sebe**: Ethernet rámec (MAC) → IP paket (IP) → TCP segment (port) → aplikační data.
- **MAC adresy se mění** při průchodu každým routerem (přebalí se rámec); **IP adresy zůstávají** stejné po celou cestu paketu (pokud nejde NAT).
- **ARP** překládá IP → MAC v lokální síti, **DNS** překládá doménu → IP, **NAT** překládá privátní IP → veřejná IP.
- **Socket** = kombinace IP + port (např. `192.168.1.10:443`) – jednoznačně identifikuje koncový bod komunikace.

## Protokoly na vrstvách TCP/IP

![Přehled protokolů na jednotlivých vrstvách OSI a TCP/IP](./images/protokoly-podle-vrstev.png)

*Přehled protokolů na jednotlivých vrstvách OSI a TCP/IP.*

### Aplikační vrstva

- **HTTP / HTTPS (80 / 443)** – přenos webových stránek; HTTPS šifruje obsah přes TLS.
- **DNS (53)** – překlad domén na IP. Bez DNS bychom museli psát číselné adresy.
- **SMTP / POP3 / IMAP (25 / 110 / 143)** – odesílání (SMTP) a příjem (POP3 stahuje, IMAP nechává na serveru) e-mailů.
- **FTP / SFTP (21 / 22)** – přenos souborů; SFTP tuneluje přes SSH.
- **SSH (22)** – zabezpečený vzdálený přístup k terminálu.
- **DHCP (67/68)** – automatické přidělení IP, masky, brány, DNS.
- **Telnet (23)** – nešifrovaný vzdálený terminál; nahrazený SSH.
- **NTP (123)** – synchronizace času.

### Transportní vrstva

- **TCP (Transmission Control Protocol)** – **spolehlivý, spojovaný**. **3-way handshake** SYN → SYN-ACK → ACK. Potvrzování (ACK), řízení toku, retransmise ztracených segmentů, kontrola pořadí. Použití: web (HTTP), e-mail, SSH, FTP.
- **UDP (User Datagram Protocol)** – **nespolehlivý, nespojovaný**. Bez handshaku, bez potvrzování. Nízká režie a latence. Použití: DNS, VoIP, streamování (UDP-based QUIC), online hry, DHCP.

### Internetová vrstva

- **IPv4 / IPv6** – adresování a směrování paketů. IPv4 (4,3 mld adres) je vyčerpáno, IPv6 (3,4 × 10³⁸ adres) ho postupně nahrazuje.
- **ICMP** – kontrolní a chybové zprávy: `ping`, `traceroute`, „destination unreachable", „TTL expired".
- **ARP** – překlad IP → MAC v lokální síti („Kdo má IP `192.168.1.1`?" broadcastem; vlastník odpoví unicastem).
- **IGMP** – řízení multicastových skupin (IPTV, streaming).

### Vrstva síťového rozhraní

- **Ethernet (IEEE 802.3)** – rámce s MAC adresami; kroucená dvojlinka (UTP CAT 5e/6/6a/7), optika.
- **Wi-Fi (IEEE 802.11)** – bezdrátový Ethernet; varianty a/b/g/n/ac (Wi-Fi 5) / ax (Wi-Fi 6) / be (Wi-Fi 7).
- **PPP (Point-to-Point Protocol)** – point-to-point spojení (vytáčené připojení, mobilní data, WAN linky).

## Praktický příklad – načtení webové stránky

Otevřu `https://example.com` v prohlížeči. Co se děje na jednotlivých vrstvách:

1. **Aplikační:** prohlížeč sestaví **HTTP GET** požadavek; nejdříve **DNS** přeloží `example.com` → `93.184.216.34`.
2. **Transportní:** TCP naváže spojení **3-way handshake** na port 443. HTTP data se rozdělí na **segmenty**, každý dostane zdrojový (ephemeral, např. 49152) a cílový port (443).
3. **Internetová:** ke každému segmentu se přidá IP hlavička (zdroj `192.168.1.10`, cíl `93.184.216.34`) → vzniká **paket**. Router podle routovací tabulky rozhoduje, kam ho pošle dál.
4. **Síťové rozhraní:** **ARP** zjistí MAC adresu výchozí brány (gateway). Paket se zabalí do **Ethernet rámce** (MAC zdroje a cíle), převede na bitový proud a pošle kabelem nebo přes Wi-Fi.
5. **Na každém skoku (routeru)** se mění zdrojová a cílová **MAC adresa** (přebalí se rámec do nového Ethernet rámce), ale **IP adresy zůstávají**. TTL se sníží o 1 – pokud klesne na 0, paket se zahodí (ochrana proti smyčkám).
6. **Cílový server (web hosting `example.com`)** rozbalí vrstvy v opačném pořadí – Ethernet → IP → TCP → HTTP – a předá HTTP serveru. Ten sestaví HTTP odpověď a stejnou cestou ji pošle zpět.
7. Prohlížeč přijatá data **renderuje** (vykreslí HTML, stáhne CSS/JS/obrázky podobnou cestou).
