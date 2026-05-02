# 7. Návrh jednoduché sítě

LAN (Local Area Network) je lokální síť v budově nebo areálu – typicky kombinace **Ethernetu a Wi-Fi**, vlastněná a spravovaná jednou organizací. Návrh LAN je vždy kompromis mezi **výkonem, spolehlivostí, bezpečností a cenou**. Otázka pokrývá **postup návrhu, strukturovanou kabeláž, připojení LAN do internetu, funkci switche a VLAN, podsíťování VLSM a IPv6 adresaci včetně DHCPv4/v6 a SLAAC**.

## Pravidla a postup při návrhu LAN

### Postup návrhu (top-down přístup)

1. **Analýza požadavků** – počet uživatelů, typ provozu (kancelář / škola / průmysl), požadavky na rychlost, bezpečnost, dostupnost, plán budoucího růstu.
2. **Logický návrh** – **hierarchický třívrstvý model**:
   - **přístupová vrstva (access)** – koncová zařízení a Wi-Fi, switche s desítkami portů,
   - **distribuční vrstva** – agregace VLAN, routování mezi VLAN (L3 switche),
   - **jádro (core)** – rychlá páteř, redundantní spoje (10/40/100 Gb/s).

   Sem patří i rozdělení sítě na **VLANy a podsítě** a plán IP adres.
3. **Fyzický návrh** – typ kabeláže (UTP CAT 6 / optika), umístění rozvaděčů, počet portů na switchích, Wi-Fi pokrytí a kanály, výběr konkrétních prvků.
4. **Bezpečnost a redundance** – firewall na hranici, VLAN pro izolaci, redundance (STP mezi switchi, **HSRP/VRRP** mezi routery), záložní zdroje (UPS), zálohy konfigurací.
5. **Implementace a test** – instalace kabeláže, konfigurace prvků, **měření kabeláže** (útlum, NEXT, certifikace), zátěžové testy, dokumentace.

### Pravidla a zásady

- **Škálovatelnost** – síť musí zvládat budoucí růst (rezervy v adresním plánu, volné porty na switchích, výkonová rezerva).
- **Redundance kritických prvků** – páteřní switch, hraniční router, internetové připojení (dva ISP).
- **Segmentace** – oddělení provozu po VLAN (uživatelé / servery / hosté / VoIP / IoT).
- **Vzdálenost a útlum** – UTP CAT 5e/6 do **100 m**, optika do **km**; crosstalk řešit kvalitou kabelu a stínění.
- **Dokumentace** – schéma topologie, adresní plán, jednoznačné označení kabelů a portů (popisovače, štítky).

## Strukturovaná kabeláž

Univerzální kabelážní systém – jednotný standard (**ČSN EN 50173 / TIA-568**), který funguje pro data, hlas i video. Hierarchicky se dělí na tři úrovně.

- **Páteřní sekce (backbone)** – propojuje budovy v areálu nebo patra v budově. Typicky **optika** (vyšší rychlosti, větší vzdálenosti, imunita vůči EMI).
- **Horizontální sekce** – z patrového rozvaděče (RACK) do zásuvek u uživatelů. **Metalická UTP/STP CAT 5e/6/6a**. Norma: **max. 90 m kabelu + 10 m patch** (celkem 100 m).
- **Pracovní sekce** – od zásuvky k zařízení – **patch kabel (RJ-45), max. 5 m**.

**Komponenty:**

- **rozvaděč (rack)** – 19" skříň s **patch panelem**, switche, UPS, případně server,
- **zásuvky** (data + PoE),
- **patch kabely** (krátké propojky).

**Kategorie UTP a jejich limity:**

| Kategorie | Rychlost | Dosah | Použití |
|---|---|---|---|
| CAT 5e | 1 Gb/s | 100 m | běžné LAN |
| CAT 6 | 1 Gb/s do 100 m, 10 Gb/s do 55 m | 100/55 m | firemní LAN |
| CAT 6a | 10 Gb/s | 100 m | náročnější LAN |
| CAT 7/8 | 25–40 Gb/s | 30–100 m | datacentra |

**Měřené parametry kabeláže** (certifikace): útlum (attenuation), **NEXT (Near-End Crosstalk)**, FEXT, ACR, impedance, délka, propagation delay.

## Připojení LAN do internetu

ISP (Internet Service Provider) dodává do LAN **veřejnou IP adresu** a přístup k internetu. Z LAN se ven komunikuje přes **hraniční router**, typicky s NAT a firewallem.

**Typy připojení:**

- **Optika (FTTH / FTTB – Fiber To The Home/Building)** – dnes standard. **GPON** pasivní optika 1–10 Gb/s; nejrychlejší a nejspolehlivější.
- **Metalika (DSL, VDSL)** – přes telefonní linku; **VDSL2** do ~100 Mb/s; dnes ustupuje.
- **Kabelový internet (DOCSIS)** – přes koaxiál CATV operátora; **DOCSIS 3.1** až 1 Gb/s download.
- **Mobilní (4G / 5G)** – přes LTE/NR modem; v místech bez pevné linky nebo jako záloha; 5G ~1 Gb/s.
- **Satelit** – pro odlehlé oblasti (Starlink ~100–300 Mb/s); vyšší latence (10–40 ms u LEO Starlinku, 600+ ms u GEO).
- **Bezdrátová pojítka (Wi-Fi, mikrovlna)** – zejména menší ISP; tzv. **P2P / P2MP** linky v pásmech 5, 10, 60 GHz.

**Typický řetězec na hranici:** modem od ISP → router s NAT a firewallem → switch → LAN.

## Switch a VLAN

### Funkce switche v LAN

- Pracuje na **2. vrstvě (linková)**; rozhoduje podle MAC adres pomocí **CAM tabulky** (`MAC ↔ port`).
- Každý port = vlastní **kolizní doména** (full duplex); zvyšuje propustnost LAN oproti hubu.
- Podporuje **VLAN**, trunking (802.1Q), **STP** (zamezení smyček), **PoE** (Power over Ethernet – napájení AP, IP kamer, telefonů).
- **Managed vs. unmanaged:** managed umožňuje konfiguraci VLAN, QoS, port security, STP; unmanaged pouze plug-and-play.

### Redundance na L2 – STP (Spanning Tree Protocol)

Při propojení více switchů záložními linkami hrozí **smyčka** a **broadcastová bouře** (broadcast se replikuje donekonečna). **STP smyčku automaticky rozbije**.

![STP – oranžový port mezi S3 a S1 je zablokovaný, aby se zabránilo smyčce](./images/stp-zablokovany-port.png)

*STP – oranžový port je zablokovaný, aby se zabránilo smyčce.*

**Princip:**

1. Zvolí **root bridge** (switch s nejnižší **bridge ID** = priorita + MAC).
2. V každé smyčce **zablokuje jeden port** – výsledkem je strom.
3. Při výpadku primární linky rychle zprovozní záložní (re-konvergence).

**Varianty:**

- **STP** (původní, IEEE 802.1D) – konvergence až 50 s, dnes nedostatečné,
- **RSTP** (Rapid STP, 802.1w) – konvergence v jednotkách sekund,
- **MSTP** (Multiple STP, 802.1s) – více instancí STP pro různé skupiny VLAN.

### VLAN (Virtual LAN)

VLAN umožňuje **logicky rozdělit jeden fyzický switch na více samostatných sítí**. Zařízení v různých VLAN mezi sebou **nekomunikují přímo** – jen přes **router** (tzv. **inter-VLAN routing**).

- **Standard IEEE 802.1Q** – do Ethernet rámce přidá 4B tag s **VLAN ID** (12 bitů → až 4094 VLAN).
- **Typy portů na switchi:**
  - **access** – port patří do jedné konkrétní VLAN, rámce **bez tagu** (koncová zařízení, PC, tiskárna),
  - **trunk** – přenáší **více VLAN současně**, rámce **tagované** (propojení switchů, switche ↔ router/AP).

**Přínosy VLAN:**

- **segmentace** – izolace skupin (kanceláře, servery, hosté, VoIP, IoT),
- **bezpečnost** – mezi VLAN je nutný router (lze řídit ACL),
- **menší broadcast domény** → lepší výkon,
- **flexibilita** – nezávislost na fyzickém umístění zařízení.

**Inter-VLAN routing:**

- **Router-on-a-stick** – jeden trunk port z routeru, na něm subinterface (`Gi0/0.10`, `.20`...) pro každou VLAN,
- **L3 switch** – směrování mezi VLAN přímo v hardwaru switche (rychlejší, dnes obvyklé).

## Podsíťování IPv4 metodou VLSM

**VLSM (Variable Length Subnet Mask)** umožňuje rozdělit síť na podsítě **různé velikosti** podle skutečné potřeby – šetří adresy oproti klasickému subnettingu se stejnou maskou.

### Princip a postup

- **Rozdělíme adresní blok** tak, aby každá podsíť měla **právě tolik adres, kolik potřebuje**. Začínáme od **největší podsítě**.
- **Pravidlo `2ⁿ − 2`** – podsíť s `n` bity hostitelské části má `2ⁿ − 2` použitelných adres (mínus síť a broadcast).

**Postup návrhu VLSM:**

1. Seřadíme podsítě podle potřebného počtu hostů **sestupně** (od největší).
2. Pro každou vypočítáme **minimální masku**: `n = ⌈log₂(počet_hostů + 2)⌉` bitů pro hostovou část.
3. Přidělíme adresy od začátku bloku, **postupně bez mezer**.
4. Zbytek bloku zůstává volný pro budoucí expanzi.

### Příklad – blok 192.168.10.0/24 pro 3 LAN + 2 P2P linky

| Podsíť | Potřeba | Maska | Rozsah | Broadcast |
|---|---|---|---|---|
| LAN-A (60 PC) | 60 hostů | /26 (62 h) | 192.168.10.0 – .63 | .63 |
| LAN-B (28 PC) | 28 hostů | /27 (30 h) | 192.168.10.64 – .95 | .95 |
| LAN-C (12 PC) | 12 hostů | /28 (14 h) | 192.168.10.96 – .111 | .111 |
| Link 1 (2 IP) | 2 hosté | /30 (2 h) | 192.168.10.112 – .115 | .115 |
| Link 2 (2 IP) | 2 hosté | /30 (2 h) | 192.168.10.116 – .119 | .119 |

Volné k rozšíření: `192.168.10.120/29` a dál (zbývá 36 adres).

**P2P linky** mezi routery typicky používají `/30` (síť, broadcast, 2 hosti) nebo `/31` (RFC 3021, 2 hosti bez broadcastu – moderní praxe).

## IPv6 adresace v LAN

IPv6 používá **128bitové adresy** (hexadecimální zápis v 8 skupinách po 4 znacích). V LAN se setkáme především se dvěma typy adres – **Link-local** a **Global Unicast**.

### Link-local (`fe80::/10`)

- **Platná pouze v rámci jednoho segmentu** (nepřejde přes router).
- Každé IPv6 rozhraní ji má **automaticky** po startu.
- Tvoří se z prefixu `fe80::` + **64bitový Interface ID** (odvozený z MAC pomocí **EUI-64** nebo náhodný).
- **Využití:** sousední objevování (**NDP, Neighbor Discovery** – obdoba ARP), výměna směrovacích zpráv, komunikace s gateway před přidělením globální adresy.
- Příklad: `fe80::1a2b:3cff:fe4d:5e6f`.

### Global Unicast (`2000::/3`)

- **Veřejně směrovatelná adresa** – obdoba veřejné IPv4. V IPv6 je NAT spíše výjimkou.
- **Struktura:** prvních **48 bitů = globální prefix od ISP**, dalších **16 bitů = Subnet ID** (VLAN/podsíť), posledních **64 bitů = Interface ID**.
- **Příklad:** ISP přidělí `2001:db8:1234::/48` → organizace si vytvoří `2001:db8:1234:0001::/64` pro VLAN 1, `2001:db8:1234:0002::/64` pro VLAN 2 atd.

### Další typy v LAN

- **Unique Local (`fc00::/7`)** – obdoba privátních IPv4 (`10/8`); pro vnitřní sítě.
- **Multicast (`ff00::/8`)** – např. `ff02::1` = všechny uzly na linku, `ff02::2` = všechny routery. **IPv6 nemá broadcast.**
- **Loopback `::1`** – obdoba `127.0.0.1`.

## Dynamická konfigurace: DHCPv4, DHCPv6, SLAAC

### DHCPv4 – 4 kroky DORA

DHCP (Dynamic Host Configuration Protocol) automaticky přiděluje klientům **IP adresu, masku, gateway a DNS**. Porty: **server 67 / klient 68 (UDP)**.

1. **DISCOVER** – klient (ještě nemá IP) pošle **broadcast** (cíl `255.255.255.255`, zdroj `0.0.0.0`) s žádostí „hledám DHCP server".
2. **OFFER** – server odpoví **nabídkou** konkrétní IP adresy z poolu (včetně masky, gateway, DNS, doby pronájmu / lease time).
3. **REQUEST** – klient broadcastem potvrdí, kterou nabídku přijímá (mohlo dorazit více nabídek).
4. **ACK (Acknowledge)** – server potvrdí přidělení a zapíše adresu do své tabulky; klient si nakonfiguruje rozhraní.

**DHCP Relay (`ip helper-address`):** broadcasty neprochází přes router → na každém L3 rozhraní v LAN se nastaví **přeposílání DHCP dotazů na centrální server** (typicky AD DS / DHCP server).

### SLAAC (Stateless Address Auto-Configuration)

IPv6 umí klienty nakonfigurovat **i bez DHCP serveru**. Klient si adresu vyrobí sám na základě prefixu, který dostane od routeru. **„Stateless"** = server si nevede tabulku přidělených adres.

1. Klient se připojí → vygeneruje **Link-local adresu** (`fe80::…`) a ověří její unikátnost (**DAD – Duplicate Address Detection**).
2. Klient pošle **RS (Router Solicitation)** na multicast `ff02::2` (všechny routery).
3. Router odpoví **RA (Router Advertisement)** – obsahuje `/64` prefix, gateway a flagy **M / O**.
4. Klient složí **Global Unicast** adresu: prefix z RA + Interface ID (EUI-64 z MAC nebo náhodné).
5. SLAAC nedodává DNS servery → typicky se doplní **DHCPv6 (stateless mode, jen DNS)** nebo **RDNSS** rozšíření v RA.

### DHCPv6

DHCPv6 je varianta DHCP pro IPv6. **Porty: server 547 / klient 546 (UDP)**. Klient místo broadcastu používá **multicast `ff02::1:2`** (všechny DHCPv6 servery a relays).

- **Stateful DHCPv6** – server dodává **celou adresu i ostatní parametry** a vede si tabulku klientů. Použije se, když **flag M** v RA = 1 (SLAAC se nepoužije).
- **Stateless DHCPv6** – kombinace se SLAAC: **adresu si klient vytvoří přes SLAAC**, ale DNS, NTP atd. si vyžádá od DHCPv6. Použije se při **flag O** = 1.

**Postup (zjednodušeně, obdoba DORA):** SOLICIT → ADVERTISE → REQUEST → REPLY.

**Které flagy v RA rozhodují:**

- **M (Managed) = 1** → stateful DHCPv6 (server dává adresu i ostatní),
- **O (Other) = 1** → stateless DHCPv6 jen pro doplnění (DNS, NTP),
- **M = 0, O = 0** → čistý SLAAC.
