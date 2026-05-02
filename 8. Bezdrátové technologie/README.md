# 8. Bezdrátové technologie

Bezdrátové technologie přenášejí data **elektromagnetickými vlnami**. Místo fyzického vodiče sdílí všichni účastníci stejný „éter" → potřebují zvláštní pravidla pro přístup k médiu, ochranu proti rušení i šifrování. Otázka pokrývá **typologii sítí podle dosahu (WPAN/WLAN/WMAN/WWAN), parametry standardu 802.11 a strukturu jeho rámce, rozdíly mezi Home Routerem, autonomními a controller-based AP, význam přenosových kanálů a princip CSMA/CD vs. CSMA/CA**.

## Princip bezdrátového přenosu

Datový signál **moduluje** nosnou frekvenci (rádiová vlna). U digitálního přenosu se používají modulace:

- **ASK (Amplitude Shift Keying)** – modulace amplitudy,
- **FSK (Frequency Shift Keying)** – modulace frekvence,
- **PSK (Phase Shift Keying)** – modulace fáze,
- **QAM (Quadrature Amplitude Modulation)** – kombinace amplitudy a fáze; čím více úrovní (16-QAM, 256-QAM, 1024-QAM), tím vyšší propustnost, ale vyšší citlivost na rušení.

**Klíčové vlastnosti bezdrátového prostředí:**

- **Sdílené médium** – vzduch sdílí všechna zařízení v dosahu → nutná pravidla pro přístup (**CSMA/CA**) a ochrana proti rušení.
- **Topologie:**
  - **infrastrukturní** – klienti komunikují přes **Access Point (AP)**, který je propojuje s kabelovou LAN; nejběžnější,
  - **ad-hoc / P2P** – zařízení komunikují přímo bez AP (Wi-Fi Direct, Bluetooth pairing, AirDrop).

## Typologie bezdrátových sítí podle dosahu

Bezdrátové sítě se dělí do **čtyř skupin** podle plošného rozsahu – od několika metrů po celosvětové pokrytí.

| Skupina | Dosah | Typické technologie | Využití |
|---|---|---|---|
| **WPAN (Personal)** | do ~10 m | Bluetooth, BLE, Zigbee, NFC, Wi-Fi Direct | sluchátka, hodinky, IoT, platby, přenos mezi telefony |
| **WLAN (Local)** | do ~100 m | Wi-Fi (IEEE 802.11 a/b/g/n/ac/ax/be) | domácí a firemní LAN, hotspoty |
| **WMAN (Metropolitan)** | km – desítky km | WiMAX (802.16), městská Wi-Fi pojítka, LoRaWAN | pokrytí měst, P2P/P2MP linky ISP, IoT |
| **WWAN (Wide)** | stovky km / globálně | mobilní 3G/4G/5G, satelit (Starlink), NB-IoT | mobilní internet, odlehlé oblasti |

**Obecné pravidlo:** čím větší dosah, tím **nižší přenosová rychlost a větší latence**. **Nižší frekvence** = větší dosah a lepší průchod překážkami; **vyšší frekvence** = vyšší rychlost, ale menší dosah (mmWave v 5G – velmi rychlé, ale jen stovky metrů a špatně přes zdi).

## Wi-Fi – standardy IEEE 802.11

Standardy 802.11 vydává **IEEE**; **Wi-Fi Alliance** zajišťuje certifikaci kompatibility a uvádí marketingová označení (Wi-Fi 4, 5, 6, 7).

**Pásma:**

- **2,4 GHz** – bezlicenční ISM pásmo; větší dosah, hodně rušené (Bluetooth, mikrovlnky),
- **5 GHz** – bezlicenční UNII; vyšší rychlost, méně rušené, ale menší dosah,
- **6 GHz** – nové pásmo (od Wi-Fi 6E); téměř bez rušení.

| Verze (Wi-Fi) | Standard | Rok | Pásmo (GHz) | Max. rychlost | Šířka kanálu |
|---|---|---|---|---|---|
| **Wi-Fi 1** | 802.11b | 1999 | 2,4 | 11 Mb/s | 22 MHz |
| **Wi-Fi 2** | 802.11a | 1999 | 5 | 54 Mb/s | 20 MHz |
| **Wi-Fi 3** | 802.11g | 2003 | 2,4 | 54 Mb/s | 20 MHz |
| **Wi-Fi 4** | 802.11n | 2008 | 2,4 / 5 | 72–600 Mb/s | 20 / 40 MHz |
| **Wi-Fi 5** | 802.11ac | 2014 | 5 | 433 Mb/s – 6,9 Gb/s | 20/40/80/160 MHz |
| **Wi-Fi 6 / 6E** | 802.11ax | 2019/2020 | 2,4 / 5 / 6 | až 9,6 Gb/s | až 160 MHz |
| **Wi-Fi 7** | 802.11be | 2024 | 2,4 / 5 / 6 | až 46 Gb/s | až 320 MHz |

**Klíčové technologie novějších standardů:**

- **MIMO (Multiple Input Multiple Output)** – více antén paralelně přenáší více proudů dat (spatial streams),
- **MU-MIMO (Multi-User MIMO)** – AP obsluhuje více klientů současně,
- **OFDMA (Orthogonal Frequency-Division Multiple Access)** – rozdělení kanálu mezi více klientů (Wi-Fi 6+); dramaticky zvyšuje efektivitu v hustém provozu,
- **Beamforming** – AP směruje signál cíleně ke konkrétnímu klientovi,
- **256-QAM / 1024-QAM** modulace – víc dat na symbol.

**Zabezpečení:**

- **WEP** – prolomené, nepoužívat,
- **WPA** – slabé,
- **WPA2** (AES-CCMP) – dnešní standard,
- **WPA3** (SAE – Simultaneous Authentication of Equals) – odolné proti offline útokům na heslo.

## Přenosové kanály a jejich význam

Každé pásmo je rozděleno na **kanály**. Pokud dva blízké AP vysílají na stejném nebo částečně překrývajícím se kanálu, **vzájemně si interferují** → klesá rychlost a stabilita. Správná volba kanálů je proto klíčová.

### Pásmo 2,4 GHz

![2,4 GHz má 13 kanálů po 5 MHz, ale kanál je široký 20 MHz → překrývají se](./images/wifi-2_4ghz-kanaly.png)

*2,4 GHz má 13 kanálů po 5 MHz, ale kanál je široký 20 MHz → překrývají se.*

- V Evropě **13 kanálů**, středy od sebe jen 5 MHz, ale kanál je široký 20 MHz → **sousední kanály se překrývají**.
- **Nepřekrývající se trojice: kanály 1, 6, 11** – jediná trojice, kterou lze použít vedle sebe bez vzájemné interference.
- Pásmo je zahlcené – používá ho i Bluetooth, mikrovlnné trouby, dětské monitory, USB 3.0 vyzařuje rušení v 2,4 GHz.

### Pásmo 5 GHz

- Větší počet **nepřekrývajících se kanálů** (~25), dostupné šířky **20 / 40 / 80 / 160 MHz**.
- Menší dosah než 2,4 GHz (horší průchod zdmi), ale **méně rušené** → vyšší skutečné rychlosti.
- **DFS kanály (52–144)** – sdílené s vojenskými a meteorologickými radary; AP musí umět **přeladit (Dynamic Frequency Selection)** při detekci radaru, aby ho nerušil.

### Pásmo 6 GHz (Wi-Fi 6E / 7)

- Zcela nové, **59 kanálů 20 MHz** (až 7 kanálů 160 MHz).
- Téměř bez rušení (zatím málo zařízení).
- Dostupné jen pro **moderní zařízení** (Wi-Fi 6E a novější).

### Volba kanálu v praxi

- Skenovat okolí (**WiFi Analyzer**) a vybrat **nejméně obsazený** kanál.
- V 2,4 GHz volit **striktně 1, 6 nebo 11**.
- Pro maximální rychlost širší kanál (40/80 MHz), pro spolehlivost v hustém prostředí užší (20 MHz).
- Při velkém pokrytí: sousední AP vždy na **jiném** kanálu.

## Rámec protokolu 802.11

Rámec 802.11 je **složitější než Ethernet**, protože musí adresovat až **4 strany komunikace** (odesílatel, příjemce, AP, případně další AP při přemostění/WDS). Skládá se z **MAC hlavičky, datové části (payload) a kontrolního součtu FCS**.

### Struktura MAC rámce

| Pole | Velikost | Význam |
|---|---|---|
| **Frame Control** | 2 B | typ a podtyp rámce (management / control / data), ToDS, FromDS, šifrování, retry |
| **Duration / ID** | 2 B | doba obsazenosti média (pro NAV – Network Allocation Vector) nebo ID asociace |
| **Address 1** | 6 B | cílová MAC (Receiver) – kdo má rámec přijmout |
| **Address 2** | 6 B | zdrojová MAC (Transmitter) – kdo rámec vysílá |
| **Address 3** | 6 B | další MAC podle ToDS/FromDS (původní zdroj nebo BSSID AP) |
| **Sequence Control** | 2 B | pořadové číslo rámce a číslo fragmentu (pro řazení a detekci duplikátů) |
| **Address 4** | 6 B (volit.) | čtvrtá MAC – jen v režimu WDS (propojení dvou AP) |
| **Frame Body (payload)** | 0–2312 B | data vyšší vrstvy (IP paket) nebo management/control info |
| **FCS** | 4 B | Frame Check Sequence – CRC-32 kontrolní součet celého rámce |

### Typy rámců

- **Management rámce** – navázání a správa spojení:
  - **Beacon** – AP pravidelně (cca 100 ms) vysílá SSID a parametry,
  - **Probe Request / Response** – klient hledá AP / AP odpovídá,
  - **Authentication / Association** – přihlášení klienta k AP,
  - **Deauthentication / Disassociation** – odhlášení.
- **Control rámce** – řízení přístupu k médiu:
  - **RTS (Request To Send)** – klient žádá o vysílání,
  - **CTS (Clear To Send)** – AP odpovídá souhlasem,
  - **ACK (Acknowledge)** – potvrzení přijetí rámce.
- **Data rámce** – samotný přenos užitečných dat (IP paketů od vyšších vrstev).

## Home Router × AP × autonomní AP × Controller-based AP

V síti se setkáváme s různými variantami bezdrátových přístupových bodů. Liší se hlavně **integrací funkcí, způsobem správy a vhodností pro velké nasazení**.

### Home Router

- **All-in-one** zařízení pro domácnosti a malé firmy – v jednom boxu **router + switch + AP + firewall** (+ často DHCP, NAT, DNS cache).
- Jednoduchá konfigurace přes **webové rozhraní**; obvykle 1–3 rádia (2,4 / 5 / 6 GHz).
- **Nevhodný pro velké sítě** – omezený výkon, omezený počet souběžných klientů, slabší zabezpečení.

### Wireless Access Point (AP)

- **Dedikované zařízení pouze s funkcí bezdrátového přístupového bodu** – most mezi Wi-Fi a kabelovou LAN.
- Připojuje se do switche přes Ethernet (často **PoE napájení**, aby nepotřeboval zásuvku); **nemá vlastní NAT ani routing**.
- Lepší výkon, víc antén, profesionální chipsety; vyšší počet současných klientů.

### Autonomní (standalone) AP

- **Každý AP se konfiguruje samostatně** přes web nebo CLI; vlastní databáze klientů a SSID.
- **Výhody:** jednoduchost, nízká cena, žádná závislost na centrálním zařízení.
- **Nevýhody:** u větších sítí (desítky AP) náročná správa – každý zvlášť; obtížný **roaming** klientů mezi AP, složité sladění kanálů a výkonu.
- **Vhodné pro:** domácnosti, malé kanceláře, pobočky s 1–3 AP.

### Controller-based AP (lightweight)

- AP jsou „lehké" – fungují jen jako **vysílač/přijímač**; veškerou logiku (SSID, zabezpečení, pravidla) zajišťuje **centrální WLAN Controller (WLC)**.
- AP se po připojení automaticky nahlásí controlleru (protokolem **CAPWAP**) a stáhne si konfiguraci.
- **Výhody:** centrální správa stovek AP, automatická volba kanálů a výkonu (**RRM – Radio Resource Management**), rychlý roaming klientů (802.11r/k/v), centrální autentizace (802.1X / RADIUS), monitoring a reportování.
- **Nevýhody:** vyšší cena, závislost na controlleru (výpadek = výpadek celé Wi-Fi, řeší se redundancí WLC). **Cloud-managed alternativa** (Cisco Meraki, Ubiquiti UniFi) přesouvá controller do cloudu.
- **Vhodné pro:** velké kanceláře, univerzity, hotely, nemocnice, letiště.

## CSMA/CD × CSMA/CA

Obě jsou metody řízení přístupu ke **sdílenému médiu** z rodiny **CSMA (Carrier Sense Multiple Access)** – stanice nejdřív poslouchá médium, pak vysílá. Liší se způsobem práce s kolizemi.

### CSMA/CD (Collision Detection) – Ethernet

Používá se v **klasickém sdíleném Ethernetu** (s hubem, half-duplex). Na moderním **full-duplex switchovaném Ethernetu se už neuplatňuje** (každý port je vlastní kolizní doména, kolize nemohou vzniknout).

**Princip:** *poslouchej → vysílej → detekuj kolizi za běhu*.

1. Stanice **poslouchá** – je-li médium volné, vysílá.
2. Při vysílání zároveň **naslouchá a porovnává vysílaný a přijímaný signál** – rozdíl znamená kolizi.
3. Při kolizi ihned **přestane vysílat a odešle JAM signál** (32 bitů), aby kolizi všichni detekovali.
4. Čeká **náhodný čas (binary exponential backoff)** a zkusí znovu.

Funguje, protože v drátě stanice **současně vysílá i poslouchá** (může detekovat napěťové rozdíly).

### CSMA/CA (Collision Avoidance) – Wi-Fi

Používá se v **bezdrátových sítích (Wi-Fi, 802.11)**.

**Proč ne CD:** rádiové zařízení **nemůže zároveň vysílat a spolehlivě poslouchat** vlastní vysílání (vysílaný signál je řádově silnější než přijímaný od ostatních) → kolizi v éteru nelze spolehlivě detekovat. **Musíme se jí proto předem vyhnout**.

Další problém: **„skrytý uzel"** – dvě stanice se navzájem neslyší, ale obě slyší AP → kolize u AP, kterou nikdo z vysílačů nedetekuje.

**Princip:** *poslouchej → backoff → volitelně RTS/CTS → vysílej → čekej na ACK*.

1. Stanice **poslouchá** – je-li médium volné po dobu **DIFS** (krátký interval), pokračuje.
2. Spustí **náhodný backoff timer** – během něj dál poslouchá; při obsazení média se timer pozastaví.
3. **Volitelně** pošle **RTS (Request To Send)** a čeká na **CTS (Clear To Send)** od AP. Okolní stanice z RTS/CTS zjistí, jak dlouho bude médium obsazené (**NAV – Network Allocation Vector**) a samy nevysílají.
4. Odvysílá rámec; příjemce po **SIFS** potvrdí **ACK**. **Chybějící ACK** znamená kolizi nebo chybu → následuje retry.
5. Mezi rámci povinné **ochranné intervaly (IFS)**: SIFS (nejkratší, priorita pro ACK), DIFS (běžný přístup k médiu).

### Srovnání CSMA/CD × CSMA/CA

| Vlastnost | CSMA/CD | CSMA/CA |
|---|---|---|
| Médium | metalický kabel (Ethernet) | rádiové pásmo (Wi-Fi) |
| Přístup ke kolizi | detekuje za běhu a přeruší | snaží se jí předejít |
| Potvrzení příjmu | ne (spoléhá na detekci kolize) | ano – ACK od příjemce |
| Režijní zátěž | nižší | vyšší (RTS/CTS, ACK, IFS, backoff) |
| Efektivita | vysoká (rychlá detekce) | nižší (prevence je dražší než detekce) |
| Dnes v praxi | historické (full-duplex Ethernet ho nepotřebuje) | aktivně používané ve Wi-Fi |
