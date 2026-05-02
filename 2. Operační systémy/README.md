# 2. Operační systémy

Operační systém (OS) je základní software počítače – stojí mezi hardwarem a aplikacemi. Bez OS by aplikace musely samy ovládat každou komponentu HW. Otázka pokrývá **základní funkce OS, definici a stavy procesu, vývoj a druhy OS, a srovnání mikrojádra s monolitickým jádrem**.

## Terminologie

- **Operační systém (OS)** – software, který ovládá HW, spouští programy, rozvrhuje úkoly i prostředky a poskytuje uživateli rozhraní (CLI, GUI). Příklady: Windows, macOS, Linux distribuce, Android, iOS.
- **Proces** – běžící instance programu s vlastním paměťovým prostorem (kód, data, stack, heap).
- **Vlákno (thread)** – samostatný tok řízení uvnitř procesu; vlákna jednoho procesu sdílí paměť.
- **Kernel (jádro)** – nejnižší vrstva OS; rozhraní mezi HW a procesy; běží v privilegovaném režimu s plným přístupem k HW.
- **Daemon (Linux) / služba (Windows)** – program nepřetržitě běžící na pozadí, obvykle bez interakce s uživatelem; názvy v Linuxu končí `d` (sshd, httpd, cupsd).
- **Cron / Plánovač úloh** – nástroj pro plánování úloh v pravidelných intervalech (Linux: `cron`, `systemd timers`; Windows: Task Scheduler).
- **Systémové volání (syscall)** – způsob, jakým proces v userspace požádá jádro o privilegovanou operaci (otevření souboru, alokace paměti, síťová komunikace, fork).
- **API (Application Programming Interface)** – stabilní rozhraní, přes které programy komunikují s OS, aniž by musely znát detaily HW (např. POSIX, Win32 API).
- **Shell** – interpret příkazů (Bash, Zsh, PowerShell); rozhraní mezi uživatelem a jádrem.

## Základní funkce operačního systému

OS je zodpovědný za sedm hlavních oblastí. Všechny moderní OS (Windows, Linux, macOS) je plní – liší se implementací.

- **Ovládání PC** – uživatel přes shell nebo GUI spouští programy, dává jim vstup a získává výstup.
- **Abstrakce hardware** – jednotné API skryje rozdíly mezi konkrétním HW. Program tiskne přes `print()` a nemusí znát model tiskárny.
- **Správa procesů** – vytváření, pozastavování, ukončování procesů. **Plánovač (scheduler)** rozhoduje, který proces poběží na CPU. Realizuje multitasking.
- **Správa paměti** – přiděluje procesům paměťové bloky, izoluje je (každý proces má svůj **virtuální adresní prostor**), zajišťuje **swap / pagefile** (přesun méně potřebných stránek na disk při nedostatku RAM).
- **Správa souborů** – poskytuje souborový systém (hierarchii složek, oprávnění, metadata, žurnálování). Typy: NTFS (Windows), ext4/Btrfs/XFS (Linux), APFS (Apple), FAT32/exFAT (přenosné disky).
- **Správa I/O a periferií** – komunikace s tiskárnami, disky, sítí, klávesnicí přes ovladače. OS plánuje I/O fronty, řeší přerušení (IRQ) a přímý přístup do paměti (DMA).
- **Správa sítě** – TCP/IP stack, sokety, firewall, DNS rezolver.
- **Bezpečnost a oprávnění** – autentizace uživatelů, ACL/UNIX rwx oprávnění, oddělení privilegií (root/Administrator vs. běžný uživatel), auditování, šifrování (BitLocker, LUKS).

## Proces

### Definice procesu

**Proces je běžící instance programu.** Program je pasivní (soubor `.exe`, ELF binárka na disku); proces je aktivní – načtený v paměti, s vlastním kontextem.

Vlastnosti procesu v Linuxu:

- pracuje podle kódu programu a sdílených knihoven,
- má vlastní paměťový prostor (kód, data, stack, heap),
- využívá služby jádra (přes syscally) a komunikuje s ostatními procesy (IPC – pipe, signál, sokety, sdílená paměť),
- má unikátní **PID (Process ID)** a odkaz na svého rodiče (**PPID – Parent Process ID**); při startu systému je rodičem všeho `init` / `systemd` (PID 1).

### Pět stavů procesu

Každý proces v OS prochází životním cyklem mezi pěti základními stavy. Plánovač přesouvá proces mezi nimi.

- **New** – proces se právě vytváří (alokuje se PCB, načítá se kód programu z disku).
- **Ready** – proces je připraven, čeká pouze na přidělení CPU. Je ve frontě plánovače.
- **Running** – proces aktuálně běží na CPU. Na jednom jádru může běžet právě jeden proces v daném okamžiku.
- **Waiting (Blocked)** – proces čeká na vnější událost: dokončení I/O, signál, příchod dat ze sítě. CPU mezitím pracuje na něčem jiném.
- **Terminated** – proces skončil (řádně, výjimkou nebo zabit). PCB se uvolní; do té doby je v Linuxu označen jako *zombie*, dokud rodič nepřečte exit status.

**Schéma přechodů:**

```
            přidělení CPU
   New ──→ Ready ──────────→ Running ──→ Terminated
            ↑                  │
            │  konec čekání    │ čekání na I/O / event
            └── Waiting ←──────┘
```

### Process Control Block (PCB)

PCB je datová struktura, kterou si jádro drží **pro každý proces**. Slouží k tomu, aby plánovač mohl proces uspat, později obnovit a pokračovat z přesně stejného stavu (**context switch**).

Klíčové položky PCB:

- **PID** – identifikátor procesu, přes který OS proces spravuje.
- **Stav procesu** – New / Ready / Running / Waiting / Terminated.
- **Hodnoty registrů procesoru** – obsah programového čítače (PC), zásobníkového ukazatele (SP) a obecných registrů; umožňuje obnovit běh přesně tam, kde se přerušil.
- **Programový čítač (PC)** – adresa následující instrukce.
- **Zásobník (stack pointer)** – odkaz na zásobník procesu (lokální proměnné, návratové adresy funkcí).
- **Priorita** – rozhoduje o pořadí přidělení CPU; statická i dynamická.
- **Plánovací informace** – kolik času proces už strávil na CPU, statistika I/O, kvantum.
- **Paměťová mapování** – informace o stránkách / segmentech, které proces vlastní (page tables).
- **Tabulka otevřených souborů** – file descriptory, sokety, roury.
- **I/O informace** – fronty čekajících operací, asociovaná zařízení.
- **Bezpečnostní kontext** – UID/GID v Linuxu, SID/token ve Windows, capabilities.

## Historie a vývoj operačních systémů

OS prošly několika generacemi, každá řešila jiný typ omezení (rychlost CPU, drahá paměť, vícero uživatelů, …).

- **40.–50. léta** – počítače bez OS, programovaly se přímo v binárním kódu přes děrné štítky a přepínače. Programátor byl zároveň operátor.
- **50.–60. léta** – jazyky **Fortran (1957)** a **COBOL (1959)** zjednodušily programování. Vznikají **dávkové (batch) OS** (IBM OS/360) – úlohy se spouštějí v dávkách bez interakce.
- **60.–70. léta** – **multitasking** a sdílení času (time-sharing) – několik uživatelů na jednom mainframu. **UNIX (1969, Bell Labs – Ken Thompson, Dennis Ritchie)** – přenositelný, napsaný v C.
- **70.–80. léta** – mikroprocesory, vznikají osobní počítače. **CP/M**, **MS-DOS (1981)** pro IBM PC.
- **80.–90. léta** – **GUI** (Xerox PARC → Apple Lisa/Macintosh 1984 → Microsoft Windows 1985). **Windows 95/NT**, **Linux (1991, Linus Torvalds)** – open-source UNIX-like.
- **2000+** – internet, mobilní zařízení (**iOS 2007**, **Android 2008**), virtualizace (VMware, KVM), **kontejnery (Docker 2013)**, cloud (AWS), důraz na bezpečnost, energetickou efektivitu a real-time aktualizace.

## Druhy operačních systémů

OS lze klasifikovat podle účelu, doby reakce, počtu úloh nebo způsobu interakce s uživatelem.

- **Dávkové (batch)** – úlohy se zpracovávají hromadně bez interakce; historicky IBM OS/360. Dnes se princip vrací v *batch jobs* na clusterech.
- **Interaktivní** – uživatel komunikuje v reálném čase přes terminál nebo GUI (Windows desktop, běžné Linuxy).
- **Síťové / serverové** – navržené pro souběh mnoha klientů a poskytování služeb. Windows Server, Linux distribuce pro servery (RHEL, Debian, Ubuntu Server).
- **Multitaskingové** – současné zpracování více úloh.
  - **Preemptivní** – OS může proces kdykoli přerušit a předat CPU jinému (moderní OS).
  - **Kooperativní** – proces musí sám CPU uvolnit (starší Windows 3.x, Mac OS classic) – riziko, že uvíznutý proces zablokuje celý systém.
- **Real-time (RTOS)** – garantuje **maximální dobu odezvy**. Používají se v leteckém průmyslu (avionika), automobilech (ABS, ECU), průmyslové automatizaci. Příklady: VxWorks, QNX, FreeRTOS.
- **Mobilní** – iOS (Apple), Android (Google, jádro je Linux).
- **Embedded / vestavěné** – jednoúčelové, na omezeném HW – routery (OpenWrt), IoT, chytré televize, ATM. Často okleštěný Linux.

## Jádro (kernel)

Jádro je **základní vrstva OS**, která spravuje hardware a poskytuje služby ostatním programům. Běží v **privilegovaném režimu (kernel mode)**, který má plný přístup k HW. Běžné aplikace běží v **uživatelském režimu (user mode)** s omezeným přístupem a o privilegované operace musí žádat přes **systémová volání**.

Existují dva základní designy jádra – mikrojádro a monolitické – plus jejich kombinace.

### Mikrojádro (microkernel)

- velmi malé, jednoduché jádro – obsahuje **pouze nezbytný minimum**: správu paměti, plánování procesů a meziprocesovou komunikaci (**IPC**),
- ostatní funkce (ovladače, souborové systémy, síťový stack) běží **jako samostatné servery v uživatelském prostoru**,
- mezi servery komunikace probíhá přes **zprávy IPC** přes mikrojádro.

**Výhody:**

- **bezpečnost a stabilita** – pád ovladače / serveru neshodí celý systém,
- **modularita** – výměna komponent za běhu,
- **lepší údržba a testovatelnost** – malý kód v privilegovaném režimu se snadněji ověřuje.

**Nevýhody:**

- **pomalejší** – každá operace vyžaduje IPC zprávy mezi jádrem a servery (více kontextových přepnutí).

**Příklady:** MINIX (Andrew Tanenbaum, vzdělávací systém), QNX (real-time OS, automobilový průmysl), L4 (vědecký výzkum). **macOS / iOS (XNU)** – hybridní, ale s mikrojádrovou základnou **Mach**.

![Schéma architektury mikrojádra – většina funkcí běží v uživatelském prostoru](./images/mikrojadro-architektura.png)

*Schéma architektury mikrojádra – většina funkcí běží v uživatelském prostoru.*

### Monolitické jádro

- klasické **velké jádro**, ve kterém jsou implementovány všechny funkce OS (ovladače, souborové systémy, síťový stack, plánovač) – vše v jednom adresním prostoru a privilegovaném režimu,
- existují dva typy procesů: **běžné** (userspace, omezený přístup) a **systémové / kernel threads** (uvnitř jádra, neomezený přístup),
- běžné procesy se na jádro obracejí přes **systémová volání**.

**Výhody:**

- **vysoký výkon** – vše v jednom adresním prostoru → rychlá komunikace, žádné IPC zprávy,
- **stabilita zralých implementací** – Linux/BSD jsou v provozu desítky let.

**Nevýhody:**

- **chyba v ovladači může shodit celý systém** (BSOD ve Windows, kernel panic v Linuxu),
- **složitější údržba a debugging** – velký, propletený kód.

**Příklady:** **Linux**, **BSD** (FreeBSD, OpenBSD), historické UNIXy (Solaris, AIX, HP-UX). **Windows NT** je hybridní, ale architektonicky bližší monolitickému.

![Schéma monolitického jádra – ovladače a služby uvnitř jádra](./images/monoliticke-jadro-architektura.png)

*Schéma monolitického jádra – ovladače a služby uvnitř jádra.*

### Hybridní jádro

Kompromis mezi oběma přístupy: **základ jako mikrojádro**, ale **výkonově kritické komponenty** (ovladače GPU, souborové systémy, síťový stack) běží uvnitř jádra. Spojuje výhody – modularita a slušná rychlost.

**Příklady:** Windows NT (a navazující Windows 2000/XP/.../11), macOS / iOS (XNU – Mach + BSD vrstva).

### Srovnání mikrojádro × monolitické × hybridní

| Aspekt | Mikrojádro | Monolitické | Hybridní |
|---|---|---|---|
| Velikost jádra | malé | velké | středně velké |
| Výkon | nižší (IPC overhead) | nejvyšší | vysoký |
| Bezpečnost / stabilita | nejlepší | nejhorší | dobrá |
| Modularita | nejlepší | horší | dobrá |
| Příklady | MINIX, QNX, L4 | Linux, BSD | Windows NT, XNU |

## Plánování procesů (scheduling) – doplněk

Plánovač (scheduler) rozhoduje, **který proces v Ready stavu dostane CPU**. Algoritmy:

- **FCFS (First-Come-First-Served)** – fronta, jednoduché, ale dlouhý proces drží CPU.
- **Round Robin (RR)** – každý proces dostane pevné **kvantum** (time slice, řády milisekund), pak se střídá. Základ interaktivních OS.
- **Priority scheduling** – proces s vyšší prioritou jde první. Riziko **starvation (zahladovění)** nízkoprioritních procesů – řeší se *aging* (postupné zvyšování priority).
- **Multilevel feedback queue** – více front s různou prioritou; proces se mezi nimi dynamicky přesouvá podle chování (CPU-bound vs. I/O-bound). Používá **Linux CFS (Completely Fair Scheduler)** a **Windows scheduler**.
