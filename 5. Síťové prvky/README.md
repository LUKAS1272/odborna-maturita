# 5. Síťové prvky

Síťové prvky jsou zařízení, ze kterých se počítačová síť skládá. Každý prvek pracuje na **konkrétní vrstvě** modelu OSI/TCP/IP a podle ní se rozhoduje (bity / MAC / IP / port / obsah). Otázka pokrývá **klasifikaci prvků do vrstev, srovnání switche a routeru, kolizní a broadcast doménu, význam Gateway a NAT, a vlastnosti firewallu**.

## Rozdělení síťových prvků

- **Aktivní prvky** – aktivně manipulují s daty: rozhodují podle adres, filtrují, směrují, opakují signál. Mají vlastní napájení a logiku. Patří sem **hub, switch, router, firewall, AP, NIC, modem**.
- **Pasivní prvky** – data pouze vedou bez aktivního zpracování. **Kabely** (metalické, optické), **konektory** (RJ-45, BNC, SC/LC), **patch panely**, **zásuvky**, **rozvaděče (racky)**.

## Klasifikace prvků do vrstev OSI / TCP/IP

Čím vyšší vrstva, ve které prvek pracuje, tím **„inteligentnější" rozhodování** umí – ale také tím vyšší zpoždění a cena.

| Prvek | OSI vrstva | TCP/IP vrstva | Rozhoduje podle |
|---|---|---|---|
| Kabely, konektory | 1. fyzická | síťové rozhraní | bit (napětí, světlo) |
| Opakovač (repeater) | 1. fyzická | síťové rozhraní | jen zesiluje signál |
| Hub | 1. fyzická | síťové rozhraní | nerozhoduje – kopíruje na všechny porty |
| Bridge | 2. linková | síťové rozhraní | MAC adresa |
| Switch (L2) | 2. linková | síťové rozhraní | MAC adresa |
| Router, L3 switch | 3. síťová | internetová | IP adresa |
| Firewall | 3.–7. (podle typu) | internetová–aplikační | IP, porty, stav, obsah |
| Gateway / proxy | 3.–7. | internetová–aplikační | překlad protokolů, obsah |
| Access Point (AP) | 1.–2. | síťové rozhraní | rádiové pásmo + MAC |
| NIC (síťová karta) | 1.–2. | síťové rozhraní | MAC adresa |

## Pasivní prvky – fyzická vrstva

![Rozdělení přenosových médií](./images/prenosova-media-rozdeleni.png)

*Rozdělení přenosových médií.*

- **Koaxiální kabel** – vnitřní vodič + dielektrikum + stínění (opletení) + plášť. Historicky pro BUS Ethernet (10BASE-2/5). Dnes hlavně **kabelová TV, kamerové systémy** (CCTV). Konektor **BNC**, F-konektor.
- **Kroucená dvojlinka (twisted pair)** – nejrozšířenější. **4 kroucené páry** (kroucení potlačuje rušení). Varianty stínění:
  - **UTP** (Unshielded) – bez stínění, levné, do běžných LAN,
  - **FTP** (Foiled) – fólie kolem všech párů,
  - **STP** (Shielded) – stínění každého páru zvlášť,
  - **S/FTP** – kombinace obou,
  
  Konektor **RJ-45 (8P8C)**. Kategorie:
  - **CAT 5e** – 1 Gb/s do 100 m,
  - **CAT 6** – 1 Gb/s do 100 m, 10 Gb/s do 55 m,
  - **CAT 6a** – 10 Gb/s do 100 m,
  - **CAT 7 / 8** – 25–40 Gb/s, datacentra.
- **Optický kabel** – přenos **světelných impulsů** ve skleněném vlákně.
  - **Single-mode (SM, jednovidový)** – tenké jádro (9 µm), laser, dosah desítky až 100 km, desítky Gb/s. Páteřní sítě, datacentra.
  - **Multi-mode (MM, mnohovidový)** – tlustší jádro (50/62,5 µm), LED zdroj, dosah do ~1 km.
  - Konektory **ST**, **SC**, **LC** (nejmenší, dnes nejběžnější).
  - Imunní vůči EMI (elektromagnetickému rušení), bezpečné odposlechu.

![Nejčastější druhy konektorů pro připojení k síti](./images/sitove-konektory.png)

*Nejčastější druhy konektorů pro připojení k síti.*

## Aktivní prvky podle vrstev

### 1. vrstva – Hub, Opakovač (dnes historické)

- **Opakovač (repeater)** – zesiluje a obnovuje (regeneruje) signál, prodlužuje dosah segmentu. Typicky 2 porty. Používal se hlavně u sběrnicové (BUS) topologie.
- **Hub** – multiport repeater (4–24 portů) pro hvězdicovou topologii. Přijatý signál **elektricky kopíruje na všechny ostatní porty** – bez jakéhokoli rozhodování.

**Nevýhody:** všechna připojená zařízení sdílí **jednu kolizní doménu**, vznikají kolize, pracuje **half-duplex** (v jednom okamžiku jen vysílání, nebo jen příjem), sdílená šířka pásma. **Dnes nahrazeno switchem.**

### 2. vrstva – Bridge, Switch

- **Bridge (most)** – typicky **2 porty**, propojuje 2 segmenty sítě. Rozhoduje podle **MAC adresy**, sníží kolizní doménu. Dnes nahrazen switchem.
- **Switch (přepínač)** – v podstatě **multiport bridge** (desítky portů). Základ dnešních LAN. Každý port je vlastní kolizní doména, **plný duplex** (současné vysílání i příjem). Pracuje v hardwaru → velmi rychle (line-rate).

**Princip činnosti – CAM tabulka (Content-Addressable Memory):**

1. Z příchozího rámce switch přečte **zdrojovou MAC** → zapíše si do tabulky `MAC ↔ port`.
2. Při odesílání hledá **cílovou MAC** v tabulce. Pokud najde, pošle rámec **jen na daný port**.
3. **Neznámou cílovou MAC** rozešle na všechny porty kromě příchozího (**flooding**) – stejně jako broadcast.
4. Záznamy v CAM mají **timeout** (typicky 300 s), pak se vyprázdní (ARP cache aging).

**Typy switchů:**

- **Unmanaged** – plug-and-play, bez konfigurace. Levné, do domácnosti / malé firmy.
- **Managed** – konfigurovatelné: **VLAN**, QoS, **STP** (Spanning Tree Protocol), trunking, port security.
- **L3 switch** – kombinace switche a routeru: směrování mezi VLAN v hardwaru, stovky Gb/s.

**Módy přepínání rámců:**

- **Store-and-Forward** – přijme **celý rámec**, zkontroluje **FCS** (kontrolní součet), pak přepošle. Spolehlivé (zahodí poškozené), vyšší zpoždění. Standard dnes.
- **Cut-Through** – přepošle rámec **okamžitě po přečtení cílové MAC** (prvních ~6 B). Nejrychlejší, ale předává i poškozené rámce.
- **Fragment-Free** – kompromis: načte prvních 64 B (kde se projeví většina kolizních fragmentů), pak začne přeposílat.

### 3. vrstva – Router

- Propojuje **různé sítě** (LAN ↔ LAN, LAN ↔ WAN). Rozhoduje podle **cílové IP adresy** a **routovací (směrovací) tabulky**.
- Routovací tabulka se plní:
  - **staticky** (admin: `ip route ...`),
  - **dynamicky** směrovacími protokoly: **RIP** (jednoduchý, do malých sítí), **OSPF** (uvnitř firmy, link-state), **BGP** (mezi ISP, internetová páteř).
- **Broadcasty standardně nepřeposílá** → **odděluje broadcast domény**. Provádí ARP na každém svém rozhraní samostatně.
- **V paketu mění zdrojovou a cílovou MAC** (zdroj = jeho výstupní rozhraní, cíl = další skok). **IP adresy zůstávají** stejné. **Snižuje TTL o 1** – ochrana proti smyčkám.
- **Doplňkové funkce:** NAT, firewall, DHCP server, VPN, QoS.

**Typy routerů:**

- **Edge router** – propojuje LAN organizace s internetem,
- **Core router** – páteř velkých sítí, ISP,
- **SOHO / home router** – domácí kombo: router + switch + AP + firewall + DHCP v jednom.

### Specializované prvky

- **NIC (Network Interface Card / síťová karta)** – integrovaná v PC nebo jako PCIe / USB / M.2 adaptér. Každá má **unikátní MAC adresu**. Pracuje na L1–L2.
- **Access Point (AP)** – most mezi kabelovou (Ethernet) a bezdrátovou sítí (Wi-Fi). Standardy 802.11 a/b/g/n/ac (Wi-Fi 5) / ax (Wi-Fi 6) / be (Wi-Fi 7). Konfiguruje se **SSID**, zabezpečení (WPA2/WPA3), kanál, výkon, viditelnost.
- **Modem** – **modulátor/demodulátor** mezi digitálním signálem PC a analogovou linkou (kabelový internet, DSL, mobilní LTE/5G).

## Switch vs. Router

Laik by řekl, že oba „propojují počítače", ale rozdělení práce je přesné: **switch řeší komunikaci uvnitř lokální sítě, router komunikaci mezi sítěmi**.

| Vlastnost | Switch (L2) | Router (L3) |
|---|---|---|
| OSI vrstva | 2. linková | 3. síťová |
| Rozhoduje podle | MAC adresa | IP adresa |
| Tabulka | CAM (MAC ↔ port) | routovací (síť ↔ rozhraní) |
| Datová jednotka | rámec (frame) | paket |
| Typické nasazení | uvnitř LAN | LAN ↔ WAN, LAN ↔ LAN |
| Broadcast | přeposílá uvnitř segmentu | blokuje (odděluje domény) |
| Kolizní doména | 1 na každý port | – |
| Rychlost | rychlý (HW přepínání) | pomalejší (zpracování IP) |
| Typické porty | 8–48× RJ-45 / SFP | 1–8× WAN + LAN |

## Kolizní a broadcast doména

### Kolizní doména

- **Skupina zařízení, jejichž rámce spolu mohou kolidovat** při současném vysílání. Vzniká, když více stanic sdílí jedno fyzické médium.
- V Ethernetu half-duplex se kolize řeší protokolem **CSMA/CD** (Carrier Sense Multiple Access with Collision Detection): stanice poslouchá → vysílá → při kolizi pošle JAM signál → náhodný backoff a retry.
- **Která zařízení dělí kolizní doménu** (každý port = vlastní doména): **switch**, bridge, router.
- **Která nedělí**: **hub, opakovač** – všechna připojená zařízení jsou v jedné kolizní doméně.

### Broadcast doména

- **Skupina zařízení, ke kterým se dostane broadcast rámec** (cílová MAC `FF:FF:FF:FF:FF:FF`). Typické broadcasty: ARP dotaz, DHCP DISCOVER.
- **Která dělí broadcast doménu**: **router** (nepřeposílá broadcasty), **L3 switch**, **VLAN** na managed switchi (každá VLAN = samostatná broadcast doména).
- **Která nedělí**: **hub, bridge, switch (L2)** – broadcast pošlou na všechny porty.
- Velká broadcast doména = horší výkon (riziko **broadcast storm**) a horší bezpečnost → proto se LAN dělí na **VLANy** nebo **podsítě**.

## Gateway a NAT

### Gateway (brána)

- **Zařízení na hranici sítě**, které propojuje LAN s jinou sítí – typicky internet (WAN) nebo jinou LAN.
- **Výchozí brána (default gateway)** = IP, kam PC pošle pakety, jejichž cílová IP **neleží v jeho podsíti**. PC ji zjistí podle masky podsítě. Bez výchozí brány PC nedosáhne mimo svou LAN.
- Prakticky to bývá domácí router (`192.168.1.1`); u firem dedikovaný hraniční router + firewall.
- Některé brány umí i **překlad mezi protokoly / formáty** (proxy gateway, aplikační gateway, VoIP gateway, e-mail relay).

### NAT (Network Address Translation)

NAT je **překlad privátních IP adres** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) **na veřejnou IP** – provádí ho router na hranici sítě.

**Důvody:**

- **Nedostatek IPv4 adres** – doma máme desítky zařízení, ale od ISP jen jednu veřejnou IP.
- **Bezpečnostní bonus** – NAT skryje vnitřní topologii a tvoří přirozenou bariéru proti nevyžádaným spojením zvenčí.

**Typy NAT:**

- **Statický NAT (1:1)** – fixní párování interní ↔ veřejná IP. Pro servery, které mají být trvale dostupné z internetu (web, mail server).
- **Dynamický NAT** – router bere veřejné IP z **poolu** a přiděluje je dynamicky podle potřeby. Stále potřebuje 1 veřejnou IP na 1 aktivního klienta.
- **PAT (Port Address Translation) / NAT overload** – nejčastější. **Jedna veřejná IP sdílená stovkami zařízení**, rozlišení podle **čísla portu** (router si vede tabulku `(privátní IP, port) ↔ (veřejná IP, port)`). Tohle dělá domácí router.

**V IPv6 je NAT spíše výjimkou** – adres je dost a end-to-end konektivita se považuje za výhodu.

## Firewall

Firewall je prvek, který **filtruje síťový provoz podle definovaných pravidel**. Typicky stojí na hranici sítě mezi LAN a internetem nebo mezi různými zónami s odlišnou úrovní důvěry (DMZ, vnitřní síť, hosté).

### Funkce

- **Chrání síť** před neautorizovaným přístupem a útoky (port scanning, exploity, malware C&C).
- Filtruje provoz podle **zdrojové/cílové IP, portu, protokolu, stavu spojení** a (u L7) **obsahu**.
- Pravidla se vyhodnocují **v pořadí**; typicky **default deny** na konci: co není explicitně povoleno, je zakázáno.
- **Loguje provoz** – zdroj pro audit a detekci incidentů.

### Typy firewallů

- **Paketový filtr (stateless)** – L3/L4. Rozhoduje **izolovaně** o každém paketu podle IP a portu. Rychlý, ale jednoduchý. Nezná souvislosti.
- **Stavový (stateful)** – L3/L4. Sleduje **stav spojení** (NEW, ESTABLISHED, RELATED, INVALID) – odpovědi na odeslané požadavky automaticky prochází bez nutnosti psát zvlášť pravidlo. **Standard dneška.**
- **Aplikační (proxy, L7)** – rozumí aplikačním protokolům (HTTP, FTP, SMTP). Umí filtrovat **URL**, skenovat **přílohy**, blokovat konkrétní příkazy (např. zakázat HTTP DELETE).
- **NGFW (Next-Generation Firewall)** – kombinace všech vrstev + **IDS/IPS** (Intrusion Detection/Prevention), antivirus, **DPI** (Deep Packet Inspection), **TLS inspekce**, identifikace aplikace nehledě na port.

### Provedení

- **Hardwarový** – dedikované zařízení na hranici sítě. Cisco ASA, Fortinet FortiGate, Palo Alto, Check Point.
- **Softwarový** – běží na serveru nebo koncovém PC.
  - Windows: **Windows Defender Firewall**,
  - Linux: **iptables / nftables**, **firewalld** (RHEL/Fedora), **ufw** (Ubuntu) jako frontend,
  - **pfSense / OPNsense** – kompletní firewall distribuce na FreeBSD základu, často virtualizovaná.
