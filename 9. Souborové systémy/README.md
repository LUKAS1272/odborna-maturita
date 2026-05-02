# 9. Souborové systémy

Souborový systém (FS) je způsob, jakým OS organizuje data na úložišti. Bez FS bychom měli jen surové bloky bez struktury. Otázka pokrývá **úlohu FS a příklady v různých OS, roli VFS v Linuxu, vazbu IPC (roury, fronty, sockety) na FS a NTFS – správu vlastnictví, slučování oprávnění a chování práv při přesunu/kopírování dat**.

## Základní pojmy

- **Souborový systém (FS)** – způsob organizace dat na úložišti ve formě **souborů a adresářů** tak, aby k nim bylo možné srozumitelně přistupovat.
- **Žurnálovací FS** – zapisuje chystané změny **do žurnálu před vlastním zápisem** na disk; chrání konzistenci dat při výpadku napájení nebo pádu systému (ext4, NTFS, XFS).
- **Inode** – datová struktura v UNIX/Linux FS popisující soubor – velikost, vlastník, oprávnění, časy, odkazy na datové bloky. **Sám nese metadata, ne jméno** (jméno je až v adresáři jako odkaz na inode).
- **Kvóty** – limity nastavené správcem; **block quota** (velikost využitého místa) nebo **inode quota** (počet souborů).
- **NTFS (New Technology File System)** – primární FS Windows; 64bitové adresy clusterů; celý FS jako velká databáze, **1 záznam = 1 soubor**; páteřní strukturou je tabulka **`$MFT` (Master File Table)**.
- **Dědičnost (inheritance)** – soubor/adresář **automaticky přebírá vlastnosti z nadřazeného adresáře** (oprávnění, vlastnictví, kvóty).
- **VFS (Virtual File System)** – abstraktní vrstva OS, která poskytuje **jednotné rozhraní** pro práci s různými souborovými systémy. V Linuxu centrální část jádra.
- **ACL (Access Control List)** – seznam záznamů `uživatel/skupina → povolené operace`; umožňuje přesnější oprávnění než klasický UNIX `rwx`.
- **Mount point (Linux) / drive letter (Windows)** – místo, kam se FS „připojí" do hierarchie (`/mnt/data`, `D:\`).

## Úloha souborového systému

Souborový systém zajišťuje organizaci, ukládání a správu dat na úložišti. Převádí požadavky typu „otevři soubor `data.txt`" na **konkrétní bloky na disku/SSD**.

**Hlavní úkoly FS:**

- **organizace dat** do souborů a hierarchie adresářů,
- **správa metadat** (vlastník, oprávnění, časy vytvoření/modifikace, velikost),
- **řízení přístupu** (kdo a co smí se souborem dělat),
- **správa místa** – alokace bloků, evidence volného místa, prevence/řešení **fragmentace**,
- **zajištění integrity dat** – žurnálování, kontrolní součty (Btrfs, ZFS, ReFS),
- **odolnost proti pádu** – restart bez ztráty dat (díky žurnálu).

### Příklady souborových systémů v různých OS

| OS | FS | Klíčové vlastnosti |
|---|---|---|
| **Windows** | NTFS | výchozí dnes; žurnálování, ACL, šifrování (EFS), komprese, hardlinky |
| Windows | FAT32 | starší, univerzální (USB); max soubor 4 GB, bez oprávnění |
| Windows | exFAT | nástupce FAT32 pro velké soubory a karty (SD); kompatibilita s macOS |
| Windows | ReFS | nový (Server 2012+); kontrolní součty, samoléčení, velmi velké svazky |
| **Linux** | ext2 / ext3 / ext4 | standard; ext4 žurnálovací, do 1 EiB |
| Linux | XFS | pro servery a velké objemy, vysoký výkon |
| Linux | Btrfs | moderní; snapshoty, kontrolní součty, komprese, RAID |
| Linux | ZFS | enterprise; snapshoty, deduplikace, integrita; portováno z Solarisu |
| **macOS / iOS** | APFS | moderní; snapshoty, šifrování, optimalizace pro SSD |
| macOS | HFS+ | starší, do roku 2017 |
| **přenosné** | FAT32 / exFAT | univerzální mezi Windows, macOS, Linux |
| **CD/DVD** | ISO 9660, UDF | optická média |

## VFS – Virtual File System v Linuxu

VFS je abstrakční vrstva uvnitř jádra Linuxu, která **sjednocuje práci s různými souborovými systémy**. Aplikace pracuje se soubory stejně, ať jsou na ext4, NTFS, vfat, sysfs nebo přes síť (NFS, SMB) – o detaily se stará VFS.

![Cesta požadavku read() od aplikace přes VFS a konkrétní FS až k hardware](./images/vfs-read-cesta.png)

*Cesta požadavku `read()` od aplikace přes VFS a konkrétní FS až k hardware.*

### Role VFS

- Poskytuje **jednotná systémová volání**: `open()`, `read()`, `write()`, `close()`, `stat()`, …
- **Kontroluje oprávnění** uživatele ještě před předáním ovladači FS.
- Spravuje interní struktury jádra:
  - **inode** – metadata souboru,
  - **dentry (directory entry)** – položka adresáře (mapuje jméno na inode),
  - **file** – otevřený deskriptor (pozice čtení, příznaky),
  - **superblock** – informace o celém FS (typ, velikost, mount point).
- Přesměrovává operaci na **konkrétní implementaci FS** (ext4, NTFS, vfat, …).

### Průběh požadavku read()

1. Aplikace zavolá `read(fd, buf, size)` – funkci ze standardní knihovny (libc).
2. Knihovna vyvolá **systémové volání** → řízení přechází do jádra.
3. **VFS** ověří platnost file descriptoru a oprávnění → určí, ke kterému FS soubor patří → přesměruje volání na konkrétní implementaci (ext4, vfat, …).
4. **Souborový systém (ext4)** zjistí podle inode a bloků, **kde data na disku leží**, a předá požadavek ovladači.
5. **Ovladač** přeloží na konkrétní příkaz pro HW (SATA, NVMe) → HW vrátí data zpět stejnou cestou.
6. VFS zkopíruje data do **bufferu procesu** a vrátí počet přečtených bajtů aplikaci.

## Komunikace v Linuxu – vazba na souborový systém

V Linuxu platí princip **„všechno je soubor"** – roury, fronty zpráv i sockety mají reprezentaci v souborovém systému nebo se k nim přistupuje přes file descriptory. Díky tomu funguje VFS **i pro meziprocesovou komunikaci (IPC)**.

### Roury (pipes)

- **Nepojmenovaná (anonymní) roura** – jádro vytvoří dočasný objekt typu pipe; procesy čtou/zapisují přes file descriptory. Typicky v shellu: `ps aux | grep firefox` – výstup `ps` jde na vstup `grep`.
- **Pojmenovaná roura (FIFO – named pipe)** – speciální soubor typu `p` v FS (`ls` ukáže `prw-r--r--`). Vytvoří se příkazem `mkfifo` nebo systémovým voláním `mkfifo()`. Má inode a oprávnění jako běžný soubor; nezávislé procesy si ji otevřou podle jména.

### Fronty zpráv (message queues)

- **POSIX message queues** se mapují do virtuálního FS `/dev/mqueue` → dají se vypsat příkazem `ls`.
- Zprávy mají pevnou strukturu a prioritu; ideální pro **strukturovanou komunikaci** mezi nesouvisejícími procesy.
- **SysV IPC fronty** používají `ipcs` / `ipcrm` (klasický UNIX); také jsou spravovány přes VFS.

### Sokety

- **UNIX domain socket** – reprezentovaný jako **soubor v adresářovém stromě** (typ `s`, `ls`: `srwxr-xr-x`). Má inode a oprávnění; lze tak omezit přístup. Používá ho např. **Docker** (`/var/run/docker.sock`), **X11** (`/tmp/.X11-unix/X0`).
- **TCP/IP socket** – síťový, **není uložen na disku**. Přistupuje se k němu přes file descriptor získaný `socket()` → aplikace pracuje stejně jako se souborem (`read()` / `write()`), jen místo cesty má dvojici IP+port.

## Výstup příkazu `ls -l`

![Ukázkový výstup ls -l – tři různé typy objektů (symlink, soubor, adresář)](./images/ls-vystup-typy.png)

*Ukázkový výstup `ls -l` – tři různé typy objektů (symlink, soubor, adresář).*

**Struktura řádku:** `[typ + práva] [počet odkazů] [vlastník] [skupina] [velikost] [datum] [název]`.

### Typ objektu (první znak)

- `-` běžný soubor
- `d` adresář
- `l` symbolický odkaz (symlink)
- `p` pojmenovaná roura (FIFO)
- `s` socket
- `c` znakové zařízení (`/dev/tty`)
- `b` blokové zařízení (`/dev/sda`)

### Oprávnění (znaky 2–10)

Tři trojice znaků: **vlastník (owner) / skupina (group) / ostatní (others)**.

| Znak | Hodnota | Soubor | Adresář |
|---|---|---|---|
| `r` (read) | 4 | číst obsah | vypsat obsah (`ls`) |
| `w` (write) | 2 | zapisovat / měnit | vytvářet, mazat, přejmenovávat soubory uvnitř |
| `x` (execute) | 1 | spustit jako program | vstoupit (`cd`), přistupovat k souborům |

Chybějící právo = pomlčka. **Číselný zápis:** `chmod 755` = `rwxr-xr-x` (7 = rwx, 5 = r-x, 5 = r-x).

### Ukázkové řádky

- `lrwxrwxrwx ... vtrgb -> /etc/alternatives/vtrgb` – **symbolický odkaz**; `rwxrwxrwx` = každý má všechna práva; ukazuje na cestu cíle.
- `-rw-r--r-- ... 4942 ... wgetrc` – **běžný soubor**; vlastník čte/zapisuje, skupina i ostatní pouze čtou; velikost 4942 B.
- `drwxr-xr-x ... 4096 ... xdg` – **adresář**; vlastník má plná práva, skupina a ostatní mohou číst obsah a vstoupit (execute); velikost 4096 B = typická velikost bloku.

## NTFS – správa dat, vlastnictví a oprávnění

NTFS je výchozí souborový systém Windows (od **NT 3.1, 1993**). Kombinuje vlastnosti moderního FS – **žurnálování, oprávnění (ACL), šifrování, komprese, velké svazky a soubory**.

### Klíčové funkce NTFS

- **`$MFT` (Master File Table)** – centrální tabulka. Každý soubor má **záznam 1 KB** se všemi metadaty i (u malých souborů) přímo s daty (optimalizace pro malé soubory).
- **Žurnálování** – zapisuje chystané změny do **žurnálu** → při výpadku lze FS rychle obnovit do konzistentního stavu (rollback nedokončených operací).
- **Velké soubory a svazky** – teoreticky až 16 EiB; prakticky limitováno Windows (Windows 11: 256 TB na svazek NTFS).
- **Další funkce** – komprese (per-file/folder), šifrování **EFS** (Encrypting File System), hardlinky, symbolické odkazy (junction points), **alternativní datové proudy (ADS)**, diskové **kvóty**.

### Vlastnictví a oprávnění (ACL)

- Každý objekt má **vlastníka (Owner)** – může vždy měnit oprávnění, i když nemá „Change permissions" právo.
- Oprávnění jsou uložena v **DACL (Discretionary ACL)** – seznam **ACE (Access Control Entry)** záznamů: `uživatel / skupina → povolené / zakázané operace`.
- **Standardní úrovně oprávnění:**
  - **Read** – číst obsah, atributy,
  - **Write** – zapisovat, vytvářet,
  - **Read & Execute** – jako Read + spouštění,
  - **List Contents** (jen adresář) – vypisovat obsah,
  - **Modify** – Read & Execute + Write + Delete,
  - **Full Control** – kompletní práva včetně změny oprávnění a vlastnictví.

### Slučování a pravidla oprávnění

Pokud uživatel patří do **více skupin**, výsledné oprávnění = **kumulativní součet všech povolení**. Uplatňují se následující pravidla:

- **Deny > Allow** – explicitní zákaz vždy přebije povolení z jiné skupiny (bezpečnostní princip).
- **Explicit > Inherited** – oprávnění přímo nastavené na souboru/složce přebíjí ta, která se dědí z nadřazeného adresáře.
- **Kumulativní součet pro Allow** – pokud jsem ve skupině A s právem Read a ve skupině B s právem Write, mám Read + Write.

**Pořadí vyhodnocení:**

1. Explicit Deny
2. Explicit Allow
3. Inherited Deny
4. Inherited Allow
5. Pokud nic nevyhovuje → **implicit Deny** (default deny).

## Pravidla oprávnění při kopírování a přesunu

Chování oprávnění se **liší podle toho, zda operace probíhá v rámci jednoho oddílu nebo mezi různými úložišti**. Je to jedna z nejčastějších oblastí, kde administrátoři chybují (např. po přesunu na flash disk se ztratí ACL).

| Operace | V rámci téhož NTFS svazku | Mezi různými NTFS svazky | Z NTFS na jiný FS (FAT32, exFAT) |
|---|---|---|---|
| **Kopírování** | dědí oprávnění **cílové** složky | dědí oprávnění **cílové** složky | oprávnění se **ztratí** (cílový FS je nepodporuje) |
| **Přesun** | **zachovává původní oprávnění** (jen se přepíše záznam v `$MFT`) | chová se jako kopie + smaž: dědí oprávnění **cílové** složky | oprávnění se **ztratí**; zachovají se jen základní atributy (read-only, hidden) |

### Jak si to zapamatovat

- **Přesun v rámci svazku** = rychlá operace (mění se **jen záznam v MFT**) → oprávnění se nepřepisují.
- **Přesun mezi svazky** = fakticky **kopie dat + smazání originálu** → uplatní se nová pravidla dědění z cíle.
- **Pokud je cílem FS bez podpory ACL** (FAT32, exFAT), oprávnění NTFS se nemají kam uložit → prostě **zmizí**.
- **Pozor při archivaci dat** z NTFS na USB flash (často FAT32/exFAT) – ztratí se oprávnění i vlastnictví. Řešením je:
  - použít **NTFS i na USB**,
  - archivovat do **ZIP/7z**, který oprávnění uchová v metadatech (případně robocopy `/COPYALL`).
