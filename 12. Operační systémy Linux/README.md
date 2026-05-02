# 12. Operační systémy Linux

Linux je open-source UNIX-like OS, který dnes pohání **většinu internetu, mobilní zařízení (Android), embedded systémy i superpočítače**. Otázka pokrývá **funkce a význam OS, důvody implementace režimu jádra/uživatelského režimu s mapováním na RINGy procesoru, srovnání Linuxu s ostatními OS, příklady distribucí, význam Live distribucí (Live CD/USB) a LTS verzí**.

## Funkce a význam operačního systému

Operační systém je **základní vrstva softwaru**, která sedí mezi hardwarem a aplikacemi. Aplikace díky OS nemusí znát konkrétní HW – pracují s **jednotným API** a sdílejí zdroje s ostatními programy.

**Hlavní funkce OS:**

- **Správa procesů** – vytváření, plánování (scheduler), pozastavování a ukončování procesů; přepínání kontextu mezi nimi (context switch).
- **Správa paměti** – přidělování RAM procesům, **izolace adresních prostorů** (virtuální paměť), swap.
- **Správa souborů** – poskytuje souborový systém: hierarchie složek, oprávnění, metadata, žurnálování.
- **Správa I/O a hardwaru** – komunikace s periferiemi přes ovladače; **abstrakce konkrétního HW**.
- **Síťová komunikace** – TCP/IP stack, routování, socket API pro aplikace, firewall (netfilter/iptables).
- **Bezpečnost a oprávnění** – autentizace uživatelů, izolace procesů, ACL, šifrování (LUKS, eCryptfs), rozšíření jako SELinux / AppArmor.
- **Uživatelské rozhraní** – CLI (shell – Bash, Zsh) nebo GUI (X11, Wayland + desktopové prostředí GNOME, KDE, Xfce).

## Režim jádra × uživatelský režim, mapování na RINGy

CPU Intel/AMD (x86, x86-64) podporují **čtyři úrovně privilegií – RING 0 až RING 3**. **Nižší číslo = vyšší oprávnění.** Tento mechanismus zajišťuje izolaci a bezpečnost systému.

![RING 0 (jádro) až RING 3 (aplikace) – čtyři úrovně privilegií procesoru](./images/cpu-protection-rings.png)

*RING 0 (jádro) až RING 3 (aplikace) – čtyři úrovně privilegií procesoru.*

### Význam rozdělení na režimy

- **Režim jádra (kernel mode, RING 0)** – **neomezený přístup** k HW, všem instrukcím CPU a paměti; běží zde jádro OS a ovladače zařízení.
- **Uživatelský režim (user mode, RING 3)** – **omezený přístup** – procesy nesmí přímo pracovat s HW ani s cizí pamětí; běžné aplikace (prohlížeč, Office, hry).
- **RING 1 a 2** – teoreticky určeny pro ovladače a systémové služby. **V praxi Linux ani Windows nevyužívají** (zjednodušení modelu).
- **RING −1 (hypervisor)** – v moderních procesorech s **VT-x / AMD-V** existuje úroveň pod RING 0 pro hypervisor (Hyper-V, KVM), který hostí celá jádra hostů.

### Důvody implementace dvou režimů

- **Bezpečnost** – chybná nebo zlomyslná aplikace **nemůže shodit celý systém** ani přečíst paměť jiného procesu; přístup k HW jen přes kontrolovaná **systémová volání**.
- **Stabilita** – pád aplikace v uživatelském režimu systém přežije; pád jádra znamená **kernel panic** (Linux) / **BSOD** (Windows).
- **Izolace procesů** – každý proces má **vlastní virtuální adresní prostor** → procesy se navzájem neovlivňují (memory protection).
- **Syscall = přechod mezi režimy** – když aplikace potřebuje otevřít soubor nebo síťové spojení, zavolá systémové volání (`open()`, `read()`, `write()`, `socket()`) → CPU přepne do RING 0, jádro operaci provede a řízení se vrátí do RING 3.
- **Přepínání režimů není zdarma** – každé přepnutí stojí řádově **stovky CPU cyklů** – proto se v jádře řeší jen to, co musí (zbytek v userspace).

## Linux × ostatní operační systémy

Linux je **open-source OS** vytvořený v roce **1991 Linusem Torvaldsem**; dnes pohání většinu internetu (servery, cloud) a všechna Android zařízení. Technicky je to **UNIX-like systém** – vychází z filozofie UNIXu („**vše je soubor**", malé jednoúčelové nástroje spojované rourami).

### Srovnání Linux × Windows × macOS

| Aspekt | Linux | Windows | macOS |
|---|---|---|---|
| **Licence** | open-source (GPL), zdarma | proprietární, placená | proprietární, vázaná na HW Apple |
| **Kernel** | monolitický modulární | hybridní (NT) | hybridní (XNU – Mach + BSD) |
| **Zdrojový kód** | veřejný, libovolná úprava | uzavřený | částečně (Darwin) |
| **Hardware** | běží na téměř všem (PC, ARM, embed, RISC-V) | primárně PC (x86, ARM) | pouze Apple HW |
| **HW nároky** | nízké – funguje i na starém HW | střední až vysoké | vysoké |
| **Primární UI** | CLI + volitelné DE (GNOME, KDE) | GUI (Windows shell) | GUI (Aqua) |
| **Typické použití** | servery, cloud, vývoj, embedded | desktop uživatelů, firmy | kreativní práce, vývoj Apple |
| **Bezpečnost** | vysoká (open-source audit, oprávnění) | častý cíl malware | vysoká (uzavřený ekosystém) |
| **Podpora SW** | svobodný SW; slabší pro hry a Adobe | nejširší podpora aplikací a her | profesionální SW (Final Cut, Logic Pro) |
| **Distribuce** | stovky distribucí | jeden proud, edice (Home, Pro, Enterprise) | jediná verze |

### Hlavní výhody Linuxu

- **Otevřenost a svoboda** – zdrojový kód je veřejný → komunita audituje, opravuje a vylepšuje. Licence **GPL** zaručuje svobodu použití, úprav i šíření.
- **Stabilita a výkon** – servery běží roky bez restartu; efektivní správa paměti a procesů; **minimum bloatwaru**.
- **Bezpečnost** – striktní oprávnění (UNIX rwx + ACL), malá „útočná plocha" (headless servery), **rychlé bezpečnostní patche**.
- **Flexibilita** – vše lze přizpůsobit – od výběru init systému (systemd, OpenRC, runit) po desktopové prostředí; distribuce existuje pro každý účel.
- **Nízké HW nároky** – lze provozovat i na starém HW (Lubuntu, Alpine); v serverových distribucích bez GUI.
- **Bezplatnost** – většina distribucí zdarma → úspora licenčních poplatků u firemních nasazení.

### Nevýhody / limity Linuxu

- Slabší podpora některého **komerčního SW** (Adobe Creative Cloud, MS Office nativně).
- **Hry** – stále není úplná parita s Windows, ačkoli **Steam Proton** (Wine) výrazně zlepšil situaci.
- Ovladače některého HW (tiskárny, Wi-Fi čipy, NVIDIA proprietární) vyžadují ruční konfiguraci.
- **Roztříštěnost** – desítky distribucí a desktopových prostředí může mást začátečníky.
- Slabší support pro masmarketové uživatele (helpdesk, školení).

## Oblasti nasazení Linuxu v praxi

- **Servery a cloud** – většina webových serverů, **AWS, Azure, GCP** (>90 % VM běží na Linuxu); nízké licenční náklady, stabilita.
- **Mobilní telefony** – **Android je Linux** – celosvětově >3 miliardy aktivních zařízení.
- **Vestavěné systémy** – routery (OpenWrt), chytré televize, průmyslové ovladače, automobily, IoT, **Raspberry Pi**.
- **Superpočítače** – **100 % nejvýkonnějších superpočítačů (TOP500)** dnes běží na Linuxu.
- **Vývoj a DevOps** – programátorské nástroje, **Docker, Kubernetes, CI/CD** pipelines, kompilace.
- **Desktop** – menší podíl (~3 % trhu) – dominuje u vývojářů, technických uživatelů, vědy.

## Distribuce Linuxu

**Distribuce (distro)** = jádro Linuxu + balíčky, uživatelské rozhraní, instalátor a filozofie údržby. Existují stovky distribucí, lze je rozdělit podle **„rodin"** (Debian-based, Red Hat-based, Arch-based, nezávislé).

| Distribuce | Rodina / balíček | Zaměření a vhodnost použití |
|---|---|---|
| **Ubuntu** | Debian / `.deb` (apt) | nejpopulárnější desktop; začátečníci, vývoj; LTS verze pro servery |
| **Debian** | vlastní základ / `.deb` | servery, stabilní produkční prostředí; konzervativní aktualizace |
| **Linux Mint** | Ubuntu / `.deb` | přechod z Windows – tradiční vzhled (Cinnamon); domácí desktop |
| **Fedora** | Red Hat / `.rpm` (dnf) | nejnovější technologie, testování pro RHEL; vývojáři |
| **RHEL** | Red Hat / `.rpm` | firemní/enterprise servery; placená podpora; dlouhá životnost |
| **CentOS Stream / Rocky / AlmaLinux** | Red Hat / `.rpm` | bezplatné klony RHEL pro servery |
| **openSUSE** | SUSE / `.rpm` (zypper) | stabilní desktop + server; nástroj YaST pro grafickou správu |
| **Arch Linux** | vlastní / pacman | rolling release, vysoká konfigurovatelnost; pokročilí uživatelé |
| **Manjaro** | Arch / pacman | uživatelsky přívětivý Arch pro desktop |
| **Kali Linux** | Debian / `.deb` | specializovaný pro penetrační testování a kybernetickou bezpečnost |
| **Alpine** | vlastní / `apk` | minimalistický – Docker kontejnery, embedded, routery |
| **Android** | Linux kernel + Google | smartphony, tablety, TV, chytré hodinky |
| **Raspberry Pi OS** | Debian / `.deb` | optimalizace pro Raspberry Pi |

## Live distribuce (Live CD / Live USB)

**Live distribuce** je bootovatelný obraz, který se spustí přímo z CD/DVD nebo USB – systém běží **v RAM**, aniž by se cokoli instalovalo na disk. Po vypnutí **nezanechá stopy**.

### Využití Live distribucí

- **Vyzkoušení distribuce** před reálnou instalací („zjistím, jestli mi vyhovuje prostředí").
- **Záchranné CD / USB** – oprava nenaběhlého Windows, přístup k datům na disku, **resetování hesla**, úprava oddílů (**GParted**).
- **Forenzní analýza a bezpečnost** – **Kali Linux Live** pro pentesting; **Tails** pro anonymní prohlížení (vše běží v RAM, nezanechá stopy).
- **Demonstrace, prezentace, školení** – stejný systém na libovolném PC bez instalace.
- **Instalátor** – většina distribucí nabízí Live režim, ze kterého lze spustit instalaci na disk.

**Nástroje pro vytvoření USB Live:** **Rufus** (Windows), **balenaEtcher** (multiplatform), **Ventoy** (více ISO na jednom USB), `dd` na Linuxu (`sudo dd if=image.iso of=/dev/sdX bs=4M status=progress`).

## LTS (Long Term Support) verze

**LTS** = distribuce s **prodlouženou podporou**. Dostává **jen bezpečnostní a kritické opravy**, ne nové funkce – systém je stabilní a neměnný po roky, což je ideální pro **produkční nasazení**.

| Distribuce | LTS / podpora |
|---|---|
| **Ubuntu LTS** | vydávaná každé 2 roky (např. 22.04, 24.04); 5 let standardní + až 12 let ESM (Expanded Security Maintenance) |
| **RHEL** | plnohodnotná podpora **10 let** (placená) |
| **Debian stable** | ~3 roky podpory + 2 roky LTS od komunity |
| **CentOS Stream / Rocky / AlmaLinux** | 10 let (Rocky/Alma jako klony RHEL) |

### Proč volit LTS

- **Stabilita** – méně změn = méně chyb, předvídatelné chování,
- **Dlouhá životnost** bez velkých upgrade,
- **Předvídatelnost** pro firmy a produkční systémy (delší okno údržby),
- **Snadnější audit a compliance** – stabilní verze knihoven,
- **Komerční podpora** k dispozici (RHEL, Ubuntu Pro).

### Kdy volit non-LTS / rolling release

- **Vývojářské stanice**, kde potřebujeme nejnovější SW (Python, knihovny, kompilátory).
- **Testování** nových funkcí.
- **Domácí desktop**, pokud uživatel chce aktuální verze a je ochoten řešit občasné problémy.

## Rolling release × bodové vydání

- **Rolling release** – **průběžná aktualizace**; systém se nikdy „nevydává" celý, balíčky se postupně updatují (Arch, openSUSE Tumbleweed, Gentoo). Vždy nejnovější verze, ale **vyšší riziko rozbití**.
- **Point (bodové) release** – vydání s **pevnou verzí** (Ubuntu 24.04, Debian 12). Stabilní, aktualizace jen v rámci hlavní verze; **upgrade na další verzi je řízený proces** (`do-release-upgrade`, `dist-upgrade`).
