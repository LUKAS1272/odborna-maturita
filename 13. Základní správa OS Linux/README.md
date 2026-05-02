# 13. Základní správa OS Linux

Otázka pokrývá **správu uživatelů a oprávnění v Linuxu na úrovni admina**: význam souborů `passwd` a `shadow`, oprávnění souborů a adresářů a jejich administraci, správu uživatelů a skupin (`useradd`, `groupadd`, `usermod`, ...), parametry nového uživatele a základní principy a možnosti tvorby skriptů v shellu.

## Soubory `/etc/passwd` a `/etc/shadow`

Linux uchovává informace o uživatelích ve **dvou klíčových souborech**. Historicky byla hesla v `/etc/passwd`, ale protože ho musí umět číst každý (kvůli překladu UID → jméno), **hashovaná hesla se z bezpečnostních důvodů přesunula** do samostatného souboru `/etc/shadow`, ke kterému smí přistupovat jen root.

### `/etc/passwd` – veřejné údaje o uživatelích

Každý řádek popisuje jednoho uživatele; **7 polí oddělených dvojtečkou**. Soubor je čitelný všemi uživateli (`644`, vlastník `root:root`).

```
bob:x:1001:1001:Bob Novak,,,:/home/bob:/bin/bash
│   │  │    │    │            │         │
│   │  │    │    │            │         └─ přihlašovací shell
│   │  │    │    │            └─ domovský adresář
│   │  │    │    └─ GECOS pole – komentář / celé jméno
│   │  │    └─ GID – primární skupina
│   │  └─ UID – ID uživatele (0 = root, 1–999 systém, 1000+ běžní)
│   └─ heslo – dnes vždy "x" (odkaz na /etc/shadow)
└─ přihlašovací jméno
```

### `/etc/shadow` – hashovaná hesla

Čtení i zápis povolen **POUZE uživateli root** (práva `640`, vlastník `root:shadow`). Obsahuje hash hesla a politiku expirace. **9 polí oddělených dvojtečkou**:

```
bob:$6$abc...$xyz...:19782:0:99999:7:::
│   │                │     │ │     │
│   │                │     │ │     └─ warn – varování před expirací (dní)
│   │                │     │ └─ max – max. platnost hesla
│   │                │     └─ min – min. počet dní mezi změnami
│   │                └─ lastchange – datum poslední změny (dny od 1.1.1970)
│   └─ hash hesla + algoritmus: $6$ = SHA-512, $1$ MD5, $2$ Blowfish
└─ uživatelské jméno (odpovídá /etc/passwd)
```

**Související soubory:**

- `/etc/group` – seznam skupin a jejich členů (čitelný),
- `/etc/gshadow` – hashe hesel skupin (jen root).

**Bezpečnostní trik:** příkaz `passwd` musí umět zapisovat do `/etc/shadow` – má nastavený **SUID bit** (`s` v právech vlastníka) → spouští se s oprávněními vlastníka (root), i když ho volá běžný uživatel.

## Oprávnění v Linuxu

Každý soubor a adresář má **tři kategorie oprávnění** (vlastník / skupina / ostatní) **× tři typy práv** (`r` / `w` / `x`). Ve výpisu `ls -l` jsou znaky 2–10 po typu souboru.

### Struktura výpisu `ls -l`

```
-rwxr-xr--  1  bob  users  1024  Oct 10 10:30  abc.txt
│└┬┘└┬┘└┬┘  │   │    │      │         │           │
│ │  │  │   │   │    │      │         │           └─ název
│ │  │  │   │   │    │      │         └─ poslední modifikace
│ │  │  │   │   │    │      └─ velikost v bajtech
│ │  │  │   │   │    └─ skupina
│ │  │  │   │   └─ vlastník
│ │  │  │   └─ počet pevných odkazů
│ │  │  └─ ostatní (others):     r--  = čtení
│ │  └─ skupina (group):         r-x  = čtení + spuštění
│ └─ vlastník (user/owner):      rwx  = čtení, zápis, spuštění
└─ typ: - soubor, d adresář, l symlink, p pipe, s socket
```

### Význam práv pro soubor × adresář

| Právo | Soubor | Adresář |
|---|---|---|
| **r** (read, 4) | číst obsah | vypsat obsah (`ls`) |
| **w** (write, 2) | zapisovat / měnit obsah | vytvářet / mazat / přejmenovávat soubory uvnitř |
| **x** (execute, 1) | spustit jako program | vstoupit do něj (`cd`), přistupovat k souborům uvnitř |

### Změna oprávnění – chmod, chown, chgrp

**Číselný (oktalový) zápis:** součet práv – `rwx` = `4+2+1` = `7`, `r-x` = `5`, `r--` = `4`.

| Příkaz | Význam |
|---|---|
| `chmod 755 script.sh` | vlastník `rwx`, skupina i ostatní `r-x` |
| `chmod 644 file.txt` | vlastník `rw-`, skupina i ostatní `r--` |
| `chmod u+x script.sh` | symbolicky – přidá execute vlastníkovi |
| `chmod go-w file.txt` | odebere write skupině (`g`) i ostatním (`o`) |
| `chmod -R 750 /data` | rekurzivně pro celý adresář |
| `chown bob file.txt` | změna vlastníka na bob |
| `chown bob:devs file.txt` | změna vlastníka i skupiny |
| `chgrp devs file.txt` | změna jen skupiny |

### Speciální bity

- **SUID (`s` v pozici uživatele)** – program se spouští **s právy vlastníka, ne volajícího**. Příklad: `/usr/bin/passwd` (běžný user mění `/etc/shadow`). Nastavení: `chmod u+s soubor`.
- **SGID (`s` v pozici skupiny)** – u souboru: spustí se s právy skupiny; **u adresáře**: nové soubory dědí skupinu adresáře (sdílené složky). Nastavení: `chmod g+s adresar`.
- **Sticky bit (`t` v pozici others)** – smazat soubor smí **jen jeho vlastník**; příklad `/tmp` (`drwxrwxrwt`) – všichni zapisují, ale nikdo nesmaže cizí soubor. Nastavení: `chmod +t adresar`.

### Praktický příklad – přístup bob k `/data/abc.txt`

```
drwxr-xr-x  root  root  /
drwxr-xr--  root  root  /data         ← bob (other) má jen r--
-rwxr-xr--  bob   bob   /data/abc.txt
```

Přestože **bob vlastní samotný soubor** s plnými právy (`rwx`), **NEDOSTANE SE K NĚMU**. Adresář `/data` mu jako ostatnímu chybí právo `x` → nemůže do něj „vstoupit" a přečíst jeho obsah. Řeší se úpravou oprávnění `/data` (`chmod o+x /data`).

## Pevné a symbolické odkazy

V Linuxu **jméno souboru ≠ samotný soubor**. Vazba: název v adresáři → **inode** → datové bloky. Inode drží metadata (oprávnění, velikost, časy), jméno je na něj jen „ukazatel". Díky tomu může mít stejný soubor víc jmen.

### Pevný odkaz (hard link)

- **Další jméno pro tentýž inode** – všechna jména jsou rovnocenná, neexistuje „originál" a „odkaz".
- **Vytvoření:** `ln soubor.txt hard.txt`.
- Každé jméno zvyšuje **link count** v inode; `rm` smaže jen jméno, **data zmizí až když link count = 0**.
- **Omezení:** nefunguje napříč filesystémy (každý FS má vlastní tabulku inode); **nelze na adresáře** (vznikly by smyčky).

### Symbolický odkaz (symlink)

- **Speciální soubor (typ `l`)** ve výpisu `ls -l`, který obsahuje **cestu** k jinému souboru – ne odkaz na inode.
- **Vytvoření:** `ln -s puvodni.txt symlink.txt`.
- **Výhody:** funguje napříč FS, lze odkazovat i na adresáře, flexibilní (aliasy, zkratky).
- **Nevýhoda:** ***broken symlink*** – při smazání/přesunu cíle zůstane odkaz, ale ukazuje na neexistující cestu.

## Správa uživatelů a skupin

Pro správu uživatelů a skupin existuje rodina příkazů. Všechny vyžadují **práva root** (nebo `sudo`).

### Uživatelé – useradd, usermod, userdel, passwd

| Příkaz | Funkce |
|---|---|
| `useradd bob` | vytvoří uživatele bob (bez domovského adresáře) |
| `useradd -m bob` | `-m` vytvoří i `/home/bob` z kostry (`/etc/skel`) |
| `useradd -m -s /bin/bash -G sudo,devs bob` | kompletně: home, shell, sekundární skupiny |
| `passwd bob` | nastaví / změní heslo uživateli bob |
| `usermod -aG docker bob` | `-a` append, `-G` skupiny (bez `-a` by přepsal!) |
| `usermod -s /bin/zsh bob` | změna přihlašovacího shellu |
| `usermod -L bob` / `-U bob` | zamkne / odemkne účet (přidá/odebere `!` před hash) |
| `usermod -l newname bob` | přejmenování |
| `userdel bob` | smaže uživatele (ponechá `/home/bob`) |
| `userdel -r bob` | `-r` smaže i domovský adresář a mail spool |
| `id bob` | vypíše UID, GID a skupiny uživatele |
| `chage -l bob` | zobrazí politiku expirace hesla |

### Skupiny – groupadd, groupmod, groupdel, gpasswd

| Příkaz | Funkce |
|---|---|
| `groupadd devs` | vytvoří skupinu devs |
| `groupadd -g 1500 devs` | `-g` určuje konkrétní GID |
| `groupmod -n team devs` | `-n` přejmenuje skupinu devs na team |
| `groupmod -g 2000 devs` | změní GID skupiny |
| `groupdel devs` | smaže skupinu (nelze, pokud je něčí primární) |
| `gpasswd -a bob devs` | přidá uživatele bob do skupiny devs |
| `gpasswd -d bob devs` | odebere uživatele bob ze skupiny devs |
| `groups bob` | vypíše skupiny, do kterých bob patří |

**Skupiny:** **primární** (GID v `/etc/passwd`) a **sekundární** (členství v `/etc/group`); uživatel může být v mnoha skupinách současně.

### Parametry nového uživatele

Defaultní hodnoty pro nové uživatele jsou v `/etc/login.defs` a `/etc/default/useradd`. Většinu lze později změnit pomocí `usermod` (hesla přes `passwd`, expiraci přes `chage`).

| Parametr | Popis | Parametr `useradd` |
|---|---|---|
| **UID** | ID uživatele (celé číslo) | `-u` |
| **GID** | primární skupina | `-g` |
| **Sekundární skupiny** | další skupiny (čárkou oddělené) | `-G` |
| **Domovský adresář** | typicky `/home/<jméno>` | `-d` / `-m` |
| **Shell** | `/bin/bash`, `/bin/zsh`, `/sbin/nologin`… | `-s` |
| **Komentář (GECOS)** | celé jméno, telefon | `-c` |
| **Expirace účtu** | datum vypršení platnosti | `-e` |
| **Heslo** | nastaví se zvlášť pomocí `passwd` | – |

## Shell skripty – základní principy

**Shell skript** = textový soubor s posloupností příkazů, které vykoná shell (typicky **Bash**). Slouží pro **automatizaci opakovaných úloh, správu systému a spojování programů do pipeline**.

### Struktura skriptu

```bash
#!/bin/bash                        # shebang – interpret
# Komentář začíná znakem #
NAME="Bob"                         # proměnná (bez mezer kolem =)
echo "Ahoj, $NAME"                 # výstup + expanze proměnné
DATUM=$(date +%F)                  # substituce – výstup příkazu
echo "Dnes je $DATUM"
exit 0                             # návratový kód (0 = OK)
```

**Spuštění:**

1. `chmod +x skript.sh` → `./skript.sh` (potřebuje shebang a execute právo),
2. nebo `bash skript.sh` (bez nutnosti execute).

**Speciální proměnné:**

- `$1`, `$2`… – poziční argumenty,
- `$0` – název skriptu,
- `$#` – počet argumentů,
- `$@` – všechny argumenty,
- `$?` – návratový kód předchozího příkazu (0 = úspěch),
- `$$` – PID skriptu.

### Podmínky, cykly, funkce

```bash
# Podmínka
if [ -f "/etc/passwd" ]; then
    echo "Soubor existuje"
elif [ -d "$1" ]; then
    echo "$1 je adresář"
else
    echo "Nic z toho"
fi

# Cyklus for přes seznam
for USER in alice bob carol; do
    echo "Ahoj $USER"
done

# Cyklus while se čtením vstupu
read -p "Zadej jméno: " NAME
while [ -z "$NAME" ]; do
    read -p "Prázdné! Zadej: " NAME
done

# Funkce
pozdrav() {
    echo "Ahoj, $1!"
}
pozdrav "Bob"
```

**Testy v `[ ... ]`:**

- `-f soubor` – existuje soubor,
- `-d adresář` – existuje adresář,
- `-e` – existuje cokoli,
- `-z string` – string je prázdný,
- `-n string` – string je neprázdný,
- `-eq` / `-ne` / `-lt` / `-gt` – pro čísla (`==`, `!=`, `<`, `>`),
- `=` / `!=` – pro stringy.

### Pipeline, přesměrování, globbing

| Konstrukce | Význam |
|---|---|
| `cmd > file.txt` | přesměrování stdout (přepis) |
| `cmd >> file.txt` | přesměrování stdout (přidání na konec) |
| `cmd 2> err.log` | přesměrování stderr |
| `cmd &> all.log` | přesměrování obojího |
| `cmd1 \| cmd2` | roura – výstup `cmd1` je vstupem `cmd2` |
| `*.txt`, `?.log`, `[abc]*` | globbing – zástupné znaky pro jména souborů |
| `$(příkaz)` / `` `příkaz` `` | substituce – vloží výstup příkazu do textu |

### Typické použití skriptů

- **Automatické zálohy** (cron + rsync / tar),
- **Instalační skripty** pro provisioning serverů,
- **Monitoring** disků, logů, služeb,
- **Dávkové přejmenování** souborů,
- **CI/CD pipeline** (build, test, deploy),
- **Konfigurace nových serverů** (provisioning – Ansible, cloud-init).

## Archivace a komprimace

Archivace a komprese jsou dvě **různé operace**, které se často kombinují. Archivace zabalí více souborů do jednoho, komprese zmenší jejich velikost.

### Archivace – tar

- **Zabalí více souborů do jednoho archivu**; *nezmenšuje velikost* – zachovává obsah i metadata (jméno, práva, vlastníka, čas, typ).
- **Princip:** pro každý soubor uloží **hlavičku 512 B** + data + padding (nulami) na násobek 512 B → vše zapsané za sebou do jednoho souboru.

| Příkaz | Význam |
|---|---|
| `tar -cvf archiv.tar slozka/` | `c` = create, `v` = verbose, `f` = file → vytvoří archiv |
| `tar -xvf archiv.tar` | `x` = extract → rozbalí archiv |
| `tar -tvf archiv.tar` | `t` = list → jen vypíše obsah bez rozbalení |
| `tar -czvf archiv.tar.gz slozka/` | `-z` přidá gzip kompresi (běžná praxe) |
| `tar -xjvf archiv.tar.bz2` | `-j` pro bzip2; `-J` pro xz |

### Komprimace

- **Zmenšuje velikost dat** – hledá opakující se vzory a ukládá je efektivněji; pracuje obvykle na jednom souboru.
- **Algoritmy:**
  - **RLE (Run-Length Encoding)** – „AAAAAA" → „6A",
  - **Huffmanovo kódování** – časté znaky mají krátký kód, vzácné dlouhý,
  - **LZ77 / LZ78** (gzip),
  - **BWT (Burrows-Wheeler Transform)** (bzip2),
  - **LZMA** (xz).
- **Nástroje:**
  - **gzip** (`.gz`) – rychlý, standard,
  - **bzip2** (`.bz2`) – menší, pomalejší,
  - **xz** (`.xz`) – nejlepší komprese, pomalejší,
  - **zstd** – moderní, rychlý i s dobrým poměrem.

### Příklad – Huffmanovo kódování řetězce „AABCBAD"

Spočítáme četnost znaků a přiřadíme nejčastějším nejkratší kód:

| Písmeno | Četnost | Kód |
|---|---|---|
| **A** | 3 | `1` |
| **B** | 2 | `00` |
| **C** | 1 | `010` |
| **D** | 1 | `011` |

- Naivní zápis v ASCII: 7 znaků × 8 bitů = **56 bitů**.
- Huffmanem: `1+1+00+010+00+1+011` = **12 bitů** → úspora **~78 %**.
