# 1. Hardware počítačů

Hardware (HW) je fyzická část počítače – komponenty, ze kterých je sestaven a které spolu komunikují přes sběrnice. Software (programy, OS) bez funkčního HW běžet nemůže. Pro maturitní otázku potřebujeme rozumět tomu, **co která komponenta dělá, jak spolu souvisí, čím se měří výkon procesoru a jak postupovat při návrhu i oživení sestavy**.

## Základní části počítače

Výpočetní systém se skládá z několika klíčových komponent. Každá má jasnou roli a komponenty se navzájem ovlivňují (např. CPU vyžaduje kompatibilní socket na desce, GPU vyžaduje dostatečný zdroj).

- **Procesor (CPU – Central Processing Unit)** – řídicí a výpočetní jednotka; načítá a zpracovává instrukce, provádí aritmetické a logické operace; zásadně určuje výkon celého systému. Hlavní výrobci: Intel a AMD pro PC, ARM pro mobily a Apple Silicon.
- **Základní deska (motherboard)** – propojuje všechny komponenty. Obsahuje **socket** pro CPU, sloty pro **RAM (DIMM)**, **PCIe** sloty (GPU, rozšiřující karty), **M.2** sloty pro NVMe SSD, **čipset (PCH)**, konektory (USB, SATA, audio, LAN). Form factory: ATX (běžný), mATX (menší), ITX (mini).
- **Operační paměť (RAM – Random Access Memory)** – **dočasné, volatilní** úložiště běžících programů a dat (po vypnutí se smaže). Typy DDR3 / DDR4 / DDR5 – vzájemně **nekompatibilní** mechanicky i napěťově. Desktop: DIMM, notebook: SO-DIMM. Běžně 8–32 GB. **Dual/quad-channel** režim násobí propustnost (deska musí mít párově osazené sloty).
- **Úložiště (storage)** – **nevolatilní**, data zůstávají po vypnutí.
  - **HDD (Hard Disk Drive)** – magnetické rotující plotny; levné, velké kapacity (až ~30 TB), ale pomalé (~150 MB/s, latence ms). Technologie zápisu CMR/PMR (klasické) vs. SMR (překrývané, pomalý random write).
  - **SSD (Solid-State Drive)** – flash NAND paměti, bez pohyblivých částí. Varianty 2,5″ SATA (~550 MB/s) nebo M.2 NVMe přes PCIe (3 500–14 000 MB/s) – řádově rychlejší.
- **Grafická karta (GPU – Graphics Processing Unit)** – zpracovává obrazová data; **dedikovaná** (vlastní VRAM, vlastní napájení, výkonná) nebo **integrovaná** v CPU (sdílí RAM, úspornější). Klíčová pro hry, 3D grafiku, video editing, AI/ML (NVIDIA CUDA, AMD ROCm).
- **Napájecí zdroj (PSU – Power Supply Unit)** – přeměňuje střídavé síťové napětí (AC 230 V) na stejnosměrné (DC) hladiny pro komponenty (12 V, 5 V, 3,3 V). Certifikace **80 Plus** (Bronze, Silver, Gold, Platinum, Titanium) udává účinnost přeměny. **Modulární** zdroj má odpojitelné kabely (přehlednější skříň). Výkon (W) musí pokrýt spotřebu CPU + GPU + zbytku s rezervou ~30 %.
- **Chladič CPU** – odvádí teplo z procesoru. **Vzduchový** (heatsink + ventilátor) nebo **kapalinový AIO** (All-In-One – pumpa + radiátor s ventilátory). Musí být kompatibilní se socketem a jeho TDP musí pokrýt TDP procesoru.
- **Skříň (case)** – mechanická ochrana, organizace airflow (přední ventilátory tlačí dovnitř studený vzduch, zadní/horní vyfukují ohřátý). Form factor musí odpovídat desce. Musí pojmout délku GPU a výšku chladiče.

## Sběrnice (busy)

Sběrnice je **soustava vodičů pro přenos dat mezi komponentami**. Každá sběrnice se skládá ze tří funkčně oddělených podsběrnic:

- **datová** – přenáší vlastní data („co"),
- **adresová** – určuje, odkud / kam se data čtou nebo zapisují („kam"),
- **řídicí** – řídí typ operace, časování, přerušení („jak").

**Klíčové parametry:** šířka v bitech (8, 16, 32, 64), frekvence (MHz/GHz), propustnost (MB/s, GB/s).

**Hlavní typy sběrnic v PC:**

- **systémová / FSB / DMI** – propojuje CPU s pamětí a čipsetem,
- **PCIe (PCI Express)** – sériová sběrnice pro GPU, NVMe SSD, síťové a zvukové karty; PCIe 4.0 ≈ 2 GB/s na linku, PCIe 5.0 ≈ 4 GB/s; sloty x1, x4, x8, x16,
- **SATA** – starší disky (HDD a 2,5″ SSD), SATA III ~600 MB/s,
- **USB** – externí periferie, USB 3.2 Gen 2x2 až 20 Gb/s, USB4 až 40 Gb/s.

## Architektura procesoru

Procesor je realizován podle jednoho ze dvou základních architektonických modelů, případně jejich kombinace.

### Von Neumannova architektura

Klasický model (John von Neumann, 1945). **Jedna společná paměť a jedna sběrnice** pro instrukce i data. CPU nemůže současně načítat instrukci a data – musí se střídat. Tomuto omezení se říká **Von Neumannův bottleneck (úzké hrdlo)**.

**Hlavní bloky:**

- **ALU (Arithmetic Logic Unit)** – aritmetické a logické operace,
- **řadič instrukcí (Control Unit)** – načítá z paměti, dekóduje a koordinuje vykonávání,
- **registry** – velmi rychlá interní paměť CPU (jednotky bajtů),
- **paměť** – sdílená pro program i data,
- **vstup/výstup (I/O)**.

**Toky:** datový tok (data ↔ paměť ↔ ALU), řídicí signály (CU → bloky), stavová hlášení (bloky → CU).

**Použití:** běžné PC, servery, většina obecných výpočetních systémů (z pohledu vnější architektury).

### Harvardská architektura

**Oddělená paměť i sběrnice pro instrukce a pro data**. CPU může současně načíst instrukci i operand → **paralelní zpracování, vyšší propustnost**. Cenou je vyšší složitost a duplicitní paměti.

**Použití:** mikrokontroléry (AVR, ARM Cortex-M, DSP procesory), kde je rychlost reakce kritická a nepoužívá se OS.

### Modifikovaná Harvardská architektura

Kompromis používaný moderními CPU (x86-64, ARM Cortex-A): **navenek jedna paměť (RAM)** ve smyslu Von Neumanna, ale **uvnitř CPU** je L1 cache rozdělená na **L1i (instrukce)** a **L1d (data)** s oddělenými cestami → uvnitř Harvardská. Spojuje výhody obou: jednoduchá vnější paměť + rychlé interní paralelní zpracování.

## Klíčové parametry výkonu procesoru

### Cache (L1, L2, L3)

Cache je velmi rychlá paměť **uvnitř CPU**, která drží často používaná data a instrukce, aby CPU nemusel čekat na pomalou RAM. Tvoří hierarchii:

| Úroveň | Velikost (typicky) | Latence (cyklů CPU) | Sdílení |
|---|---|---|---|
| **L1** (i + d) | 32–64 KB / jádro | ~4 | per-jádro, oddělená L1i a L1d |
| **L2** | 256 KB – 2 MB / jádro | ~12 | per-jádro |
| **L3** | 4–128 MB | ~40 | sdílená všemi jádry |
| RAM | 8–128 GB | ~200 | – |

Zásah do cache (cache hit) je řádově rychlejší než cesta do RAM (cache miss). **Hit rate** je proto klíčový pro výkon.

### Jádra (cores) a vlákna (threads)

- **Jádro** = samostatná výpočetní jednotka uvnitř CPU. Více jader = lepší **paralelní** zpracování (multitasking, render, kompilace). Desktop: 4–24 jader (např. AMD Ryzen 9 7950X = 16C/32T), server: až 128+ jader (AMD EPYC, Intel Xeon).
- **Vlákno (thread)** = sekvence instrukcí z pohledu OS. Díky **SMT (Simultaneous Multi-Threading)**, u Intelu zvané **Hyper-Threading**, jedno fyzické jádro obsluhuje **dvě vlákna současně**, protože během čekání jednoho vlákna na data využije volné výpočetní jednotky pro druhé. Zápis např. **8C/16T** = 8 jader, 16 vláken.
- **Hybridní architektura (Intel od 12. gen, ARM big.LITTLE)** – kombinace výkonných jader (P-cores) a úsporných (E-cores). OS scheduler přesouvá zátěž podle priority.

### Frekvence, TDP, výrobní proces, ISA

- **Frekvence (GHz)** – počet taktů za sekundu. Rozlišuje se **base clock** (běžný stav) a **boost / turbo** (krátkodobé zrychlení při dostatku tepelné rezervy).
- **TDP (Thermal Design Power, ve W)** – tepelný výkon, který musí být odveden chladičem; nepřímo i průměrná spotřeba. Moderní zápisy: **PL1** (dlouhodobý), **PL2** (krátký boost).
- **Výrobní proces (nm)** – velikost tranzistorů. Menší proces (3–7 nm) = více tranzistorů na čip, vyšší efektivita. Aktuálně TSMC 3 nm, plánováno 2 nm.
- **ISA (Instruction Set Architecture)** – instrukční sada, kterou CPU rozumí. **x86-64** (Intel, AMD – PC, servery), **ARM** (mobily, Apple Silicon, energeticky úsporné servery), **RISC-V** (otevřená architektura, embedded).

### Čipset – North Bridge a South Bridge

Historicky byla logika kolem CPU rozdělena do dvou čipů na základní desce:

- **North Bridge** – rychlá komunikace **CPU ↔ RAM ↔ GPU**. Vyžadoval vlastní chlazení.
- **South Bridge** – pomalejší periferie: USB, SATA, audio, LAN, BIOS.

**Moderní řešení (Intel od ~2010, AMD podobně):**

- North Bridge je **integrován přímo v CPU** (paměťový řadič, PCIe řadič, případně iGPU) → kratší cesta, nižší latence.
- Zbytek tvoří **PCH (Platform Controller Hub)** – fakticky dnešní „South Bridge" – komunikuje s CPU přes DMI sběrnici.

## POST, BIOS a UEFI

Po stisku tlačítka napájení neběží hned OS – CPU spustí firmware na desce, který otestuje HW a předá řízení zavaděči OS.

- **POST (Power-On Self-Test)** – první test po zapnutí. Ověří CPU, RAM, GPU. Chybu signalizuje **pípnutím PC speakeru** (sekvence kódů) nebo **diagnostickými LED** na desce. Bez úspěšného POSTu se nepokračuje.
- **BIOS (Basic Input/Output System)** – starší firmware (od 80. let). Textové UI ovládané klávesnicí. Boot sektor v **MBR (Master Boot Record)** – limit 2 TB disku, max. 4 primární oddíly.
- **UEFI (Unified Extensible Firmware Interface)** – moderní nástupce BIOSu. Grafické UI s podporou myši, rychlejší start, **GPT (GUID Partition Table)** – disky >2 TB, až 128 oddílů. **Secure Boot** ověřuje podpisy zaváděného OS proti rootkitům. **Fast Boot** přeskakuje některé POST kontroly. Zachovává **CSM (Compatibility Support Module)** pro kompatibilitu se starým BIOS bootem.

## Výběr komponent při návrhu sestavy

Komponenty se vybírají v pořadí, které respektuje vzájemnou závislost. Špatný socket = nejde sestavit; slabý zdroj = nestabilita; nekompatibilní RAM = nenastartuje.

1. **CPU** – určuje výkonnostní třídu i ekosystém (Intel LGA 1700/1851 nebo AMD AM5). Vybereme generaci, počet jader, frekvenci, integrovanou GPU (pokud nechceme dedikovanou).
2. **Základní deska** – musí mít **stejný socket** jako CPU a **kompatibilní čipset** (např. Intel Z790 nebo AMD B650/X670). Určuje max. RAM, počet M.2 a PCIe slotů, generaci PCIe, VRM (kvalita napájení CPU).
3. **RAM** – typ (DDR4/DDR5) **podle desky a CPU**, frekvence v rámci podporovaných hodnot, kapacita, dual-channel kit (2 nebo 4 moduly stejného typu).
4. **GPU** – výkon dle účelu (hraní, render, jen kancelář s integrovanou). Pozor na **délku** karty (musí se vejít do skříně) a **spotřebu** (počítá se do PSU).
5. **Chladič CPU** – kompatibilita socketu, **TDP chladiče ≥ TDP CPU** s rezervou. Boxed chladič stačí jen pro úspornější CPU.
6. **Úložiště** – **NVMe SSD** pro systém a aplikace (M.2 slot na desce – pozor na podporovanou generaci PCIe). HDD jako kapacitní archiv.
7. **Zdroj (PSU)** – výkon ≥ součet TDP CPU + TGP GPU + ~150 W rezerva. Certifikace 80 Plus Gold a vyšší. Dostatek konektorů (24-pin ATX, 8-pin EPS, PCIe 6+2, SATA).
8. **Skříň** – pojme délku GPU, výšku chladiče, form factor desky; dostatek pozic pro disky a místa pro ventilátory.

## Postup oživení počítače

### Nový PC (po sestavení)

1. **Vizuální kontrola** – všechny kabely (24-pin, 8-pin EPS, PCIe pro GPU, SATA), RAM zacvaknutá, ventilátor CPU běží.
2. **Zapnutí, kontrola POST** – žádné chybové pípání ani diagnostické LED. Pokud nestartuje: krok zpět ke kontrole RAM, CPU napájení, monitoru.
3. **Vstup do BIOS/UEFI** (klávesa Del / F2 podle desky) – ověříme detekci CPU, kapacitu RAM, připojené disky, teploty, otáčky ventilátorů.
4. **Aktivace XMP / EXPO profilu RAM** – Intel: **XMP**, AMD: **EXPO**. Bez něj běží paměti na konzervativní default frekvenci (např. DDR5-4800 místo deklarovaných 6000).
5. **Příprava instalačního USB** – Microsoft Media Creation Tool (Windows) nebo `dd` / Rufus / Ventoy (Linux). V BIOSu nastavit boot priority na USB.
6. **Instalace OS** na nejrychlejší disk (NVMe SSD).
7. **Instalace ovladačů** – chipset, GPU (NVIDIA / AMD / Intel Arc), audio, LAN/Wi-Fi, BIOS update z webu výrobce desky.
8. **Zahoření (burn-in / stress test)** – **Prime95** nebo **Cinebench** pro CPU, **FurMark** / **3DMark** pro GPU, **MemTest86** pro RAM, **CrystalDiskMark** pro disky. Sleduje teploty a stabilitu.

### Stávající PC (údržba a oprava)

- **Bod obnovení (System Restore)** – návrat OS do dřívějšího funkčního stavu při zachování dat. Vhodné po nepovedené aktualizaci ovladače.
- **Reset / tovární nastavení** – Windows: *Resetovat tento počítač* (s/bez zachování souborů). Linux: reinstalace z live USB.
- **Čistka systému** – odstranění malwaru (Malwarebytes, Windows Defender), odebrání bloatwaru, čištění temp souborů (Disk Cleanup), aktualizace ovladačů a firmware (BIOS).
- **HW údržba** – odprášení (zejména chladičů a filtrů skříně), výměna teplovodivé pasty CPU po ~3–5 letech, kontrola SMART na discích (CrystalDiskInfo).
- **Cílená oprava** – diagnostika podle příznaků (teploty, chybové kódy v Event Vieweru / `dmesg`, MemTest86 při náhodných pádech) → výměna konkrétní komponenty.

## Nástroje pro inventář CPU

- **Linux:** `lscpu` zobrazí Architecture, CPU(s), Thread(s) per core, Core(s) per socket, Socket(s), Vendor, Model name, frekvence, velikosti L1d/L1i/L2/L3, podporu virtualizace. Doplňkově `cat /proc/cpuinfo`, `lshw -class processor`, `dmidecode -t processor`.
- **Windows:** Správce úloh → karta **Výkon**; **msinfo32** (System Information); CMD: `systeminfo`, `wmic cpu get name,numberofcores,maxclockspeed`; PowerShell: `Get-CimInstance Win32_Processor`.
- **Multiplatformní:** **CPU-Z** (detailní info o CPU/RAM/desce), **HWiNFO** (kompletní senzory), **Sandra**.
