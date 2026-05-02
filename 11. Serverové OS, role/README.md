# 11. Serverové OS, role

Serverový operační systém poskytuje služby mnoha klientům současně. Otázka pokrývá **důvody využití serverových řešení, funkcionality nejdůležitějších rolí (AD, DHCP, DNS, File Services, Hyper-V, WSUS), důvody nasazení Domain Controlleru, fungování DHCPv4/v6 + SLAAC, principy DNS a strukturu domén, a rozdíly mezi správou serverového a desktopového OS**.

## Základní pojmy

- **Serverový OS** – OS optimalizovaný pro **poskytování služeb více klientům současně**; běh 24/7, stabilita, vzdálená správa, pokročilé bezpečnostní a síťové funkce. Typicky **Windows Server**, **Linux** (RHEL, Ubuntu Server, Debian, SUSE).
- **Role serveru** – souhrn funkcí, které server poskytuje (DNS, DHCP, Active Directory, File server, web server). Na **jednom fyzickém serveru může běžet více rolí**.
- **Server Manager** – centrální nástroj v Windows Serveru pro instalaci a správu rolí a funkcí; automaticky dotahuje potřebné balíčky a závislosti.
- **Active Directory (AD)** – adresářová služba Microsoftu pro **centrální správu uživatelů, skupin, počítačů a zásad** v doméně.
- **Doména** – logicky spravovaná skupina zařízení a uživatelů se společnou bezpečnostní politikou; spravuje ji **Domain Controller**.
- **Group Policy (GPO)** – nástroj pro **centrální nastavení oprávnění, zabezpečení, instalací SW a konfigurace** pro uživatele/PC v doméně.
- **CAL (Client Access License)** – licence opravňující klienta k přístupu k Windows Server službám.

## Důvody využití serverových řešení

Serverové řešení umožňuje **centralizovat správu** a poskytovat služby mnoha uživatelům najednou. V praxi se nasazuje všude, kde se objeví více než několik desítek zařízení.

- **Centralizovaná správa** – uživatelé, počítače, přístupy a zásady z jednoho místa; **jedno přihlášení (SSO)** funguje všude v doméně.
- **Zvýšená bezpečnost** – centrálně nastavená bezpečnostní politika, šifrování (BitLocker, EFS), auditování, MFA, firewall pravidla. Při odchodu zaměstnance jeden klik = ztráta všech přístupů.
- **Efektivní správa zdrojů** – sdílení HW kapacit, **virtualizace**, distribuce zatížení, lepší výkon než ze samostatných stanic.
- **Škálovatelnost** – přidávání uživatelů a zařízení bez přebudování infrastruktury; růst s firmou.
- **Zálohování a obnovení** – centrální zálohy dat; rychlá obnova po havárii; politiky retence; **disaster recovery** plán.
- **Virtualizace** – jeden fyzický server hostí desítky virtuálních (Hyper-V, VMware, KVM) → úspora HW a energie, snadné migrace, snapshoty.
- **Automatizace a monitoring** – automatické aktualizace, skripty (PowerShell, Ansible), sledování metrik a logů (SIEM); méně rutiny a chyb.

## Funkcionality jednotlivých rolí

Windows Server nabízí přes 20 rolí. Přehled nejdůležitějších:

| Role | Hlavní funkce |
|---|---|
| **AD DS** (Active Directory Domain Services) | centrální správa uživatelů, skupin a počítačů; autentizace, autorizace, replikace mezi DC |
| **AD CS** (Active Directory Certificate Services) | vydávání a správa digitálních certifikátů (CA); šifrování a autentizace v síti |
| **DHCP Server** | dynamické přidělování IP, masky, gateway, DNS; rezervace adres pro konkrétní MAC |
| **DNS Server** | překlad doménových jmen na IP; správa zón; integrace s AD (AD-integrated DNS) |
| **File and Storage Services** | sdílení souborů (SMB/NFS), kvóty, deduplikace, Storage Spaces, **DFS** (distribuovaný FS) |
| **Hyper-V** | virtualizace – vytváření a správa VM; snapshoty; live migration mezi hosty |
| **WSUS** (Windows Server Update Services) | centrální distribuce aktualizací – schvalování správcem, úspora šířky pásma |
| **IIS** (Internet Information Services) | webový server pro hosting aplikací (HTTP/HTTPS, ASP.NET) |
| **Print Services** | centrální správa síťových tiskáren a tiskových front |
| **Remote Desktop Services (RDS)** | vzdálený přístup uživatelů k aplikacím a plochám (terminál / RDP) |
| **NPS / RADIUS** | centrální autentizace (802.1X pro switche, Wi-Fi, VPN) |
| **Failover Clustering** | redundance a vysoká dostupnost služeb |

## Domain Controller – důvody nasazení

**Domain Controller (DC)** je server, na kterém běží role **AD DS**. Spravuje doménu – ověřuje přihlášení, drží databázi objektů, aplikuje politiky. **V doméně by měly být vždy minimálně dva DC** pro redundanci.

- **Centralizovaná správa** – uživatelé a PC v jednom adresáři; jednou změnou lze ovlivnit tisíce zařízení.
- **Autentizace a autorizace** – jediné přihlášení (SSO) platí pro všechny zdroje v doméně; využívá protokol **Kerberos** (lístky / tickets).
- **Group Policy** – centrální uplatnění zásad – zákaz instalace SW, mapování síťových disků, firewall, šetřič obrazovky, BitLocker.
- **Replikace a redundance** – více DC synchronizuje databázi (**multi-master replikace**); výpadek jednoho neshodí doménu.
- **Auditování** – všechny akce v doméně se logují; detekce pokusů o průnik a změny oprávnění.
- **Integrace služeb** – AD se propojí s **Exchange**, **SharePointem**, cloud službami (**Azure AD / Entra ID**), VPN, RADIUS.

## DHCPv4, DHCPv6 a SLAAC

DHCP automaticky konfiguruje síťové parametry klientů (IP, maska, gateway, DNS). Šetří práci a eliminuje kolize oproti ruční konfiguraci.

### DHCPv4 – 4-krokový handshake DORA

DHCP používá UDP, **server port 67 / klient port 68**.

![DHCPv4 – čtyři kroky výměny mezi klientem (port 68) a serverem (port 67)](./images/dhcpv4-dora.png)

*DHCPv4 – čtyři kroky výměny mezi klientem a serverem.*

1. **DISCOVER** – klient (bez IP) pošle **broadcast** na `255.255.255.255` – hledá dostupné DHCP servery.
2. **OFFER** – server odpoví nabídkou: konkrétní IP adresa, maska, gateway, DNS, **doba pronájmu (lease time)**.
3. **REQUEST** – klient broadcastem potvrdí, **kterou nabídku přijímá** (může jich být víc od různých serverů).
4. **ACK (Acknowledge)** – server přidělení potvrdí a zapíše do své tabulky; klient si adresu nakonfiguruje na rozhraní.

**DHCP Relay (`ip helper-address`)** – broadcasty neprojdou přes router → na každé podsíti je nutné nastavit přeposílání DHCP dotazů na centrální server.

**Lease time:** klient si po polovině pronájmu (T1) sám pošle REQUEST na obnovení; pokud server neodpoví do T2 (87,5 % lease), klient broadcastem hledá nový server.

### DHCPv6

Obdoba DHCPv4 pro IPv6. **Porty: server 547 / klient 546 (UDP)**. Místo broadcastu používá **multicast `ff02::1:2`** (všechny DHCPv6 servery a relays).

**Fáze:** SOLICIT → ADVERTISE → REQUEST → REPLY (logika jako DORA).

- **Stateful DHCPv6** – server dodává **celou adresu i ostatní parametry** a vede si tabulku klientů. Použije se, když flag M v RA = 1.
- **Stateless DHCPv6** – adresu si klient vytvoří sám přes SLAAC; DHCPv6 jen doplní DNS, NTP atd. (flag O = 1).

### SLAAC (Stateless Address Autoconfiguration)

IPv6 umí nakonfigurovat klienta **i bez DHCP serveru**. Klient si adresu vyrobí sám na základě prefixu od routeru. **„Stateless"** = server si nevede tabulku přidělených adres.

1. Klient se připojí → vygeneruje **Link-local adresu** (`fe80::…`) a ověří, že není duplicitní (**DAD – Duplicate Address Detection**).
2. Pošle **Router Solicitation (RS)** na multicast `ff02::2` – „jsou tu nějaké routery?"
3. Router odpoví **Router Advertisement (RA)** s `/64` prefixem, gateway a flagy **M / O**.
4. Klient složí **Global Unicast adresu**: prefix z RA + **Interface ID** (z MAC přes EUI-64 nebo náhodný).
5. SLAAC nedodává DNS → doplní se přes **stateless DHCPv6** nebo **RDNSS** rozšíření v RA.

**Které flagy v RA rozhodují:**

- **M = 1** → stateful DHCPv6 (server dává adresu i parametry),
- **O = 1** → stateless DHCPv6 jen pro doplnění (DNS, NTP),
- **M = 0, O = 0** → čistý SLAAC.

## DNS – překlad domén na IP

**DNS (Domain Name System)** převádí lidsky čitelná jména (`www.example.com`) na IP adresy. Bez DNS by si uživatelé museli pamatovat číselné adresy. Používá **port 53** – UDP pro dotazy, TCP pro větší odpovědi (>512 B) a zone transfery.

### Průběh DNS dotazu (rekurzivní resolver)

1. Uživatel zadá `www.example.cz` → OS požádá **lokální DNS resolver** (typicky router nebo DNS server ISP, případně veřejný 8.8.8.8 nebo 1.1.1.1).
2. Resolver se ptá **postupně od kořene**:
   - **root server** odpoví, kdo zná `.cz`,
   - **TLD server** (`.cz`) odpoví, kdo zná `example.cz`,
   - **autoritativní server pro `example.cz`** vrátí IP adresu pro `www.example.cz`.
3. Resolver pošle IP klientovi.
4. Resolver si odpověď **uloží do cache** na dobu **TTL** (Time To Live, např. 3600 s) – další dotazy na stejnou doménu jsou okamžité.

### Struktura domén a hierarchie

![Hierarchie DNS od kořene přes TLD a SLD k jednotlivým hostům](./images/dns-hierarchie.png)

*Hierarchie DNS od kořene přes TLD a SLD k jednotlivým hostům.*

- **Root „."** – kořen hierarchie, **13 logických root serverů** (a, b, c, … m.root-servers.net) celosvětově – fyzicky stovky díky anycastu. Tečka bývá skrytá.
- **TLD (Top-Level Domain)** – nejvyšší úroveň:
  - **gTLD** (generické) – `.com`, `.org`, `.net`, `.edu`,
  - **ccTLD** (country code) – `.cz`, `.sk`, `.de`, `.uk`,
  - nové TLD – `.app`, `.dev`, `.cloud`.
- **SLD (Second-Level Domain)** – název **registrovaný uživatelem** u registrátora: `seznam.cz`, `example.com`.
- **Subdomény a hostnames** – další úrovně pod SLD – `www`, `mail`, `blog`, `ftp`. **Čte se zprava doleva**: `www.seznam.cz` = „host `www`, pod doménou `seznam`, v TLD `cz`".

### Typy DNS záznamů

| Typ | Význam |
|---|---|
| **A** | IPv4 adresa pro dané jméno |
| **AAAA** | IPv6 adresa pro dané jméno |
| **CNAME** | alias – odkaz na jiné jméno (např. `www` → `seznam.cz`) |
| **MX** | Mail Exchanger – server pro příjem e-mailů dané domény |
| **NS** | autoritativní name server pro doménu |
| **PTR** | reverzní záznam – IP → jméno |
| **TXT** | volný text; používaný pro SPF, DKIM, DMARC, ověření vlastnictví domény |
| **SOA** | Start of Authority – metadata zóny (admin, sériové číslo, TTL) |
| **SRV** | služba a její umístění (port + host) – např. `_kerberos._tcp` |

## Správa serverového vs. desktopového OS

| Aspekt | Server OS | Desktop OS |
|---|---|---|
| **Účel** | poskytování služeb více klientům | práce jednoho konkrétního uživatele |
| **Uptime** | navrženo na 24/7 provoz | běžně se vypíná/restartuje |
| **UI** | často bez GUI (Server Core, Linux CLI); správa přes skripty | GUI jako primární rozhraní |
| **Správa** | vzdálená (RDP, SSH, **PowerShell**, **Ansible**); centralizovaná přes AD | lokálně u konkrétního PC, GUI |
| **Uživatelé** | desítky–tisíce současně (RDS, sdílené služby) | typicky jeden aktivní uživatel |
| **Role / aplikace** | role (AD, DNS, DHCP, IIS); dlouhotrvající služby | uživatelské aplikace (Office, prohlížeč) |
| **Aktualizace** | plánované **okno údržby**, testování, WSUS | automatické Windows Update |
| **Licence / cena** | dražší; licencování podle **CAL** (klientů) | levnější, per-device |
| **HW nároky** | **ECC RAM, RAID, redundantní zdroje, UPS** | běžné spotřebitelské komponenty |
| **Optimalizace** | propustnost, paralelní zpracování, low-latency I/O | odezva GUI, multimédia |
| **Příklady** | Windows Server 2022/2025, RHEL, Ubuntu Server, Debian | Windows 11, macOS, Ubuntu Desktop |

**Rozdíl ve filozofii správy:**

- **Desktop** se konfiguruje ručně, jednorázově (instalátorem, GUI). Záplaty se aplikují automaticky.
- **Server** se řídí **deklarativně skripty a politikami** (**Infrastructure as Code** – Ansible, Terraform, PowerShell DSC). Konfigurace je verzovaná v Gitu.

**Server musí počítat s tím, že výpadek se dotkne mnoha uživatelů** → vše se dělá **redundantně** (cluster, RAID, dva napájecí zdroje, UPS) a změny se **testují v prostředí staging** předem. U desktopu výpadek zasáhne jen jednoho uživatele, takže redundance je menší priorita.
