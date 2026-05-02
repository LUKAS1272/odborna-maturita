# 10. Zabezpečení sítí LAN

Lokální síť je atraktivní cíl: pokud se útočník dostane dovnitř, často získá přístup k citlivým datům, službám i ovládání síťových prvků. Otázka pokrývá **triádu CIA, identifikaci cílů útoku, model prevence/detekce/náprava, kategorizaci útočníků, útoky na 2. vrstvě (ARP, STP, DHCP, address spoofing) a obranu na switchi, a zabezpečení Wi-Fi (WEP / WPA / WPA2 / WPA3, šifrování TKIP a AES)**.

## Triáda CIA – základní cíle bezpečnosti

CIA je základní model, podle kterého se posuzuje bezpečnost IT systémů. **Každé bezpečnostní opatření by mělo podporovat alespoň jeden z jeho tří pilířů.**

![CIA triáda: tři základní cíle informační bezpečnosti](./images/cia-triada.png)

*CIA triáda: tři základní cíle informační bezpečnosti.*

- **Confidentiality (důvěrnost)** – data jsou přístupná **pouze oprávněným osobám**. Prostředky: šifrování (TLS, AES, BitLocker), řízení přístupu (ACL, RBAC), autentizace, VPN.
- **Integrity (integrita)** – data jsou **neporušená a nezměněná** (úmyslně ani chybou). Prostředky: hashovací funkce (SHA-256, MD5), digitální podpisy, kontrolní součty (CRC, FCS), žurnálování, MAC kódy zpráv.
- **Availability (dostupnost)** – služba je dostupná **v požadovanou dobu** autorizovaným uživatelům. Prostředky: redundance, UPS, zálohy (3-2-1 backup), DDoS ochrana, load balancing, RAID.

Opatření může podporovat více pilířů najednou (např. **VPN** zajišťuje jak důvěrnost, tak integritu).

**Související rámec AAA (často implementováno přes RADIUS / TACACS+):**

- **Authentication (autentizace)** – kdo jsi (heslo, certifikát, biometrika, MFA),
- **Authorization (autorizace)** – co smíš (oprávnění, role),
- **Accounting** – co jsi udělal (logy, audit, billing).

## Potenciální cíle útoku v LAN

V lokální síti existuje celá škála atraktivních cílů. Útočník se obvykle snaží **získat přístup, odposlouchávat, modifikovat data nebo službu vyřadit z provozu (DoS)**.

- **Koncová zařízení** – PC, servery, tiskárny, IoT (kamery, čidla). Často slabé články (starý OS, výchozí hesla). Cíl: krádež dat, botnet (zombie pro DDoS), ransomware.
- **Aktivní síťové prvky** – switche, routery, AP, firewally. Ovládnutí umožní **odposlech nebo přesměrování celé LAN**. Útoky přes SSH/Telnet, výchozí hesla, firmware exploity.
- **Uživatelé a přístupové údaje** – **nejslabší článek**. Phishing, social engineering, krádež hesel; slabá hesla, jejich opakované použití, chybějící MFA.
- **Protokoly 2. vrstvy** – ARP, STP, DHCP, VTP. Nešifrované a bez autentizace → ideální pro útoky uvnitř LAN.
- **Data v klidu i v pohybu** – nešifrovaná data na discích a sdíleních; provoz na kabelech (sniffing) a v rádiovém prostředí (Wi-Fi odposlech).
- **Fyzické prvky** – zásuvky, rozvaděče, kabeláž; neoprávněné připojení zařízení, **odposlech optiky** (pomocí ohybu vlákna), krádež disků s daty.

## Bezpečnostní model – prevence, detekce, náprava

Bezpečnost není jednorázový úkon, ale **kontinuální cyklus**. Kvalitní model zahrnuje všechny tři fáze; nejsilnější obrana je vrstvená (**defense in depth**).

- **Prevence** – opatření, která útoku zabrání:
  - firewall, segmentace VLAN, šifrování,
  - politika hesel, **MFA (Multi-Factor Authentication)**, šifrované VPN,
  - vypínání nepoužívaných portů, fyzické zabezpečení rozvaděčů,
  - patch management (aktualizace).
- **Detekce** – odhalování probíhajících nebo proběhlých útoků:
  - **IDS (Intrusion Detection System)** – analyzuje provoz, hlásí anomálie,
  - **SIEM (Security Information and Event Management)** – sběr a analýza logů ze všech zařízení,
  - monitoring anomálií, syslog, NetFlow.
- **Náprava (reakce)** – zastavení probíhajícího útoku a obnova:
  - **IPS (Intrusion Prevention System)** – aktivní blokování (musí být v cestě provozu, **inline**),
  - **izolace napadeného segmentu** (oddělení VLAN, odpojení uplinku),
  - obnova ze zálohy, **forensní analýza**, patch.

**IDS vs. IPS:** IDS jen monitoruje a hlásí; **IPS aktivně zasahuje** (blokuje provoz) – musí být v cestě provozu (inline).

**Vrstvená obrana (defense in depth):** pokud selže jedna vrstva (firewall), další vrstvy (IPS + segmentace + endpoint ochrana + šifrování) stále drží. **Žádný jednotlivý prvek nesmí být kritický bod selhání.**

## Kategorie útočníků

Útočníky rozlišujeme podle motivace, znalostí a tradičně podle „barvy klobouku". V praxi jsou hranice rozmazané.

| Skupina | Motivace | Typická činnost |
|---|---|---|
| **White hat** | etická – zlepšení bezpečnosti | penetrační testování se souhlasem, bug bounty programy |
| **Black hat** | zisk, sabotáž, vandalství | nelegální průniky, krádeže dat, ransomware, prodej exploitů |
| **Grey hat** | kombinace – často hlásí chyby, ale bez souhlasu | neoprávněné průniky s úmyslem informovat |
| **Script kiddies** | zábava, prestiž | používání hotových nástrojů bez hlubšího pochopení |
| **Hacktivisté** | politické, ideologické cíle | DDoS, defacement webů (Anonymous, LulzSec) |
| **Kyberzločinci** | finanční zisk (organizovaný) | phishing, bankovní malware, ransomware as a service (RaaS) |
| **APT / státní aktéři** | špionáž, sabotáž infrastruktury | cílené vytrvalé útoky (Advanced Persistent Threat), 0-day exploity |
| **Insider** | msta, úplatek, nedbalost | zneužití legálního přístupu; **nejhůře detekovatelný** |

## Útoky na 2. vrstvě a obrana na switchi

Linková vrstva je **dlouho podceňována** – protokoly ARP, STP, DHCP nebyly navrženy s ohledem na bezpečnost. Útočník s přístupem do LAN je může zneužít. **Obrana se řeší především konfigurací managed switche.**

### ARP Spoofing / Poisoning

![ARP spoofing: útočník podvrhne ARP odpovědi a stane se Man-in-the-Middle](./images/arp-spoofing-mitm.png)

*ARP spoofing: útočník podvrhne ARP odpovědi a stane se Man-in-the-Middle.*

**Princip:** ARP **nemá ověřování** → útočník posílá podvržené ARP reply obětem, že **jeho MAC patří k IP gateway** (a gateway zase že jeho MAC patří k IP oběti). Veškerý provoz oběti pak prochází přes útočníka (**MitM – Man-in-the-Middle**, odposlech, úprava obsahu, DoS).

**Obrana na switchi:**

- **Dynamic ARP Inspection (DAI)** – kontroluje ARP rámce proti **DHCP snooping tabulce**, neplatné zahazuje,
- **statické ARP záznamy** pro kritické adresy (gateway, DNS, server),
- **port security** – omezení MAC adres na portu.

### STP (Spanning Tree) Attack

- **Root bridge takeover:** útočník pošle BPDU s nižší prioritou → **prohlásí se Root Bridge** → STP přepočítá topologii → veškerý provoz pak proudí přes něj.
- **BPDU flooding:** zaplavení sítě BPDU rámci → **vyčerpání zdrojů** a opakované přepočítávání topologie → nestabilita sítě.

**Obrana na switchi:**

- **BPDU Guard** – na portech pro koncová zařízení (access). **Příchozí BPDU port okamžitě přepne do err-disabled** stavu.
- **Root Guard** – chrání před prohlášením se za root bridge z neočekávaného směru (přepne port do *root-inconsistent* stavu).
- **PortFast jen na access portech**, oddělení VLAN.

### DHCP Attack

- **DHCP starvation:** útočník rozesílá DISCOVER s **podvrženými MAC** → vyčerpá fond adres na serveru → legitimní klienti IP nedostanou (**DoS**).
- **DHCP spoofing (rogue server):** útočník spustí **vlastní DHCP server** → klientům přidělí sebe jako gateway/DNS → **MitM** + možnost přesměrování DNS na phishing weby.

**Obrana na switchi:**

- **DHCP Snooping** – switche rozlišují **trusted porty** (kde smí být DHCP server) a **untrusted** (kde DHCP OFFER/ACK zahodí),
- **port security + rate limiting** DHCP paketů (omezení počtu DISCOVER/s na port).

### Address Spoofing (MAC / IP spoofing)

**Princip:** útočník se vydává za jiné zařízení **změnou své zdrojové MAC nebo IP adresy** → obejde MAC filtry, blacklisty, ACL. Často krok k dalším útokům (spojení s ARP spoofingem).

**Obrana na switchi:**

- **Port Security** – omezení počtu MAC na port (sticky MAC), shutdown při porušení,
- **IP Source Guard** – ověřuje párování `IP+MAC+port` podle DHCP snooping tabulky,
- **802.1X** – autentizace zařízení **před povolením provozu** na portu (přes RADIUS, certifikáty, EAP).

### Zásady zabezpečení switche (souhrn)

- **změnit výchozí hesla**, použít `enable secret` a `service password-encryption`,
- **vypnout nepoužité porty** (`shutdown`) a dát je do „parkovací" VLAN,
- **nepoužívat VLAN 1** pro produkční provoz; native VLAN na trunku změnit na nevyužívanou,
- **vzdálená správa pouze přes SSH (v2)**, ne Telnet; z **dedikované management VLAN**,
- **logování (syslog)** a monitoring (**SNMP v3**),
- **disable CDP/LLDP** na portech k internetu / nedůvěryhodným zónám,
- pravidelné aktualizace firmwaru.

## Zabezpečení Wi-Fi – metody a šifrování

Wi-Fi signál se **šíří do okolí** → každý v dosahu může odposlouchávat (i nepřihlášený). Jedinou skutečnou obranou je **silné šifrování spojené s autentizací**.

![Vývoj standardů zabezpečení Wi-Fi – od WEP po WPA3](./images/wifi-zabezpeceni-vyvoj.png)

*Vývoj standardů zabezpečení Wi-Fi – od WEP po WPA3.*

### WEP (1997) – historický

- **W**ired **E**quivalent **P**rivacy – první standard. Klíče 64 nebo 128 bit, šifrování **RC4**.
- Slabá implementace **IV (inicializační vektor 24 bit)** → prolomitelné do několika minut útokem na IV kolize.
- **Dnes nepoužívat v žádném případě.**

### WPA (2003) – přechodové řešení

- **W**i-**F**i **P**rotected **A**ccess – náhrada WEP **bez nutnosti výměny HW** (firmware update).
- Šifrování **TKIP (Temporal Key Integrity Protocol)** – stále založen na RC4, ale generuje **nový klíč pro každý paket** a přidává **Message Integrity Check (MIC)**.
- **Dnes nedoporučeno** – TKIP má známé zranitelnosti.

### WPA2 (2004) – dnešní standard

- Šifrování **AES (Advanced Encryption Standard)** – symetrická **bloková** šifra, klíče 128/192/256 bit; nahradil RC4.
- Protokol **CCMP (Counter Mode with CBC-MAC Protocol)** – kombinuje **AES pro šifrování** a **CBC-MAC pro integritu** → zajišťuje důvěrnost, integritu i autentizaci původu.
- **Dva režimy:**
  - **Personal (PSK)** – Pre-Shared Key, sdílené heslo. Pro domácnosti.
  - **Enterprise** – **802.1X + RADIUS**, individuální přihlášení (uživatelské jméno + heslo / certifikát). Pro firmy.
- Zranitelnost **KRACK (2017)** řeší aktualizace firmwaru.

### WPA3 (2018) – nejnovější

- Šifrování **AES-GCMP** (rychlejší varianta CCMP); individuální šifrovací klíč pro každý přenos.
- Místo PSK používá **SAE (Simultaneous Authentication of Equals)** – odolné proti offline slovníkovým útokům. I při slabém hesle útočník **nemůže offline lámat** zachycený handshake.
- **Forward Secrecy** – prolomení hesla nedešifruje dříve zachycená data.
- **Wi-Fi Enhanced Open (OWE)** – šifrování i pro otevřené hotspoty (bez hesla).
- **192-bit režim** pro vládní/firemní použití.

### TKIP × AES – srovnání

| Vlastnost | TKIP | AES (CCMP / GCMP) |
|---|---|---|
| Šifra | RC4 (proudová) | AES (bloková) |
| Délka klíče | 128 bit | 128/192/256 bit |
| Integrita | MIC (Michael – slabá) | CBC-MAC / GMAC (silná) |
| Výkon | softwarový (pomalejší) | HW akcelerace v čipech |
| Použití | WPA (nedoporučeno) | WPA2, WPA3 |
| Bezpečnost | známé zranitelnosti | dnes bezpečné |

## Zásady konfigurace Wi-Fi AP

- **Použít WPA3** (nebo WPA2 s AES/CCMP; **nikdy ne TKIP** a rozhodně ne WEP).
- **Silné heslo (PSK)** – min. 12–16 znaků, náhodné kombinace; pravidelná rotace.
- Ve firmě použít **WPA2/3 Enterprise (802.1X + RADIUS)** – každý uživatel má vlastní přihlášení, snadné odebrání přístupu při odchodu.
- **SSID:** změnit z výchozí hodnoty; skrytí SSID (hidden) **neposkytuje reálnou ochranu** – jen oddálí amatéra.
- **MAC filtering** poskytuje jen symbolickou ochranu – MAC adresu lze snadno podvrhnout.
- **Oddělit hosty** do vlastní VLAN / SSID bez přístupu do interní LAN; zakázat komunikaci klient↔klient (**AP isolation**).
- **Vypnout WPS** (PIN útoky); pravidelně aktualizovat firmware AP.
- **Změnit administrátorské heslo**, vypnout vzdálenou správu z WAN rozhraní.
- Použít **správný kanál** a omezit dosah signálu (TX power) na potřebnou plochu, ne přes celou ulici.
- **Logování** připojení (syslog), monitoring rogue APs.
