# 3. Periferní zařízení

Periferní zařízení (periferie) jsou hardwarové komponenty, které **rozšiřují funkce počítače** o vstup, výstup, úložiště nebo komunikaci. Otázka pokrývá **kategorie periferií, princip USB a Thunderbolt s technickými parametry, postup instalace na Windows i Linuxu (včetně balíčkovacích systémů) a roli démona udev v Linuxu**.

## Základní pojmy

- **Periferní zařízení (periferie)** – HW komponenta připojená k počítači, která rozšiřuje jeho funkce.
- **Ovladač (driver)** – software pro komunikaci mezi OS a HW; překládá obecné požadavky OS (např. „vytiskni stránku") na konkrétní příkazy zařízení.
- **Plug-and-Play (PnP)** – automatické rozpoznání a konfigurace HW po připojení. OS identifikuje zařízení podle **VID/PID** (Vendor ID / Product ID) a sám najde a nainstaluje správný ovladač.
- **Hot-plug** – schopnost připojit nebo odpojit periferii **za běhu** systému, bez restartu. Podporují to USB, Thunderbolt, eSATA, SATA hot-swap; starší rozhraní (PS/2, klasické PCI, IDE) vyžadují vypnutý systém.
- **VID/PID** – dva 16bitové identifikátory v deskriptoru USB / PCI zařízení; přidělované konsorciem (USB-IF, PCI-SIG); OS podle nich vyhledá odpovídající ovladač.

## Kategorie periferních zařízení

Dělíme podle **směru toku dat** mezi uživatelem (resp. okolím) a počítačem.

### Vstupní zařízení (input)

Jednosměrný tok **uživatel → PC**. Převádí fyzickou akci na digitální data.

- **klávesnice** – mechanické / membránové / nůžkové spínače pod každou klávesou,
- **myš** – optická (LED + CMOS senzor) nebo laserová,
- **touchpad / dotykový panel** – kapacitní snímání prstu,
- **scanner** – CCD/CIS senzor + lineární pohyb po předloze,
- **mikrofon** – membrána převádí akustický tlak na elektrický signál,
- **webkamera** – CMOS senzor + objektiv, připojení přes USB,
- **grafický tablet** – snímá pozici a tlak hrotu pera (Wacom – elektromagnetická rezonance),
- **gamepad / joystick** – tlačítka + analogové páčky.

**Charakteristické vlastnosti:** rozlišení (DPI u myši, klávesy/min u klávesnice), latence, citlivost, ergonomie.

### Výstupní zařízení (output)

Jednosměrný tok **PC → uživatel**. Převádí digitální data na vjem (obraz, zvuk, papír).

- **monitor** – LCD, OLED, mini-LED panel; rozlišení (1920×1080, 4K), obnovovací frekvence (60–360 Hz), barevný gamut (sRGB, DCI-P3),
- **tiskárna** – inkoustová, laserová, termální, 3D,
- **reproduktory / sluchátka** – převod elektrického signálu na zvuk (membrána),
- **projektor** – DLP / LCD, lumeny, rozlišení, kontrast,
- **kreslicí plotter** – velkoformátové výkresy.

### Vstupně-výstupní zařízení (I/O)

Obousměrný tok dat. Často mají vlastní řadič a komplexní ovladač.

- **dotykový displej (touchscreen)** – výstup obraz + vstup dotyk,
- **multifunkční tiskárna** – tisk + scan + kopírka + fax,
- **síťová karta (NIC)** – odesílá i přijímá rámce,
- **externí disk** – čtení i zápis dat,
- **USB flash disk** – dtto,
- **VR headset (Quest, Vive)** – výstup obraz/zvuk + vstup pohyb hlavy a controllerů,
- **modem** – modulace/demodulace (kabelový, DSL, mobilní LTE/5G).

## Principy vybraných periferií

- **Optická myš** – LED nebo laser osvětluje povrch pod myší, **CMOS senzor** snímá 1 000–12 000 snímků za sekundu, **DSP** porovnává po sobě jdoucí snímky a z posunu vzoru spočítá směr a rychlost. Data jdou do PC přes USB (kabel) nebo Bluetooth/2,4 GHz dongle.
- **LCD monitor** – LED podsvícení prochází dvěma polarizačními filtry. Mezi nimi je vrstva tekutých krystalů, jejichž orientaci mění napětí → reguluje propustnost světla. Každý pixel má **3 subpixely (R, G, B)**, kombinací intenzit vznikne výsledná barva.

  ![Detail RGB subpixelů LCD panelu](./images/lcd-rgb-subpixely.png)

  *Detail RGB subpixelů LCD panelu.*

- **SSD disk** – data jsou uložena jako **elektrický náboj ve floating-gate tranzistorech** v NAND flash čipech. Řadič přes **SATA** (6 Gb/s) nebo **NVMe / PCIe** (řádově rychlejší). Specifické funkce: **wear leveling** (rovnoměrně rozkládá zápisy na všechny buňky kvůli omezené životnosti), **TRIM** (OS informuje SSD o smazaných blocích, aby je řadič mohl při dalším zápisu efektivně přepsat).

## USB (Universal Serial Bus)

USB je nejrozšířenější průmyslový standard pro **sériovou sběrnici** připojení periferií. Podporuje hot-plug, Plug-and-Play, napájení zařízení (až 240 W u nejnovějších verzí), huby (až **127 zařízení na jednoho hosta**) a topologii hvězdy.

### Typy konektorů

- **USB-A** – plochý obdélníkový; používá se na straně hostitele (PC, hub); není reverzibilní,
- **USB-B** – čtvercový/lichoběžníkový; strana periferie (tiskárny, scannery),
- **Mini USB** – starší menší varianta (digitální fotoaparáty),
- **Micro USB** – zmenšená verze, před USB-C standard pro smartphony,
- **USB-C** – moderní reverzibilní konektor (8,4 × 2,6 mm); **24 pinů**; podporuje vyšší napájení (Power Delivery), alternativní režimy (DisplayPort, Thunderbolt, USB4).

![Typy USB konektorů podle standardu](./images/usb-typy-konektoru.png)

*Typy USB konektorů podle standardu.*

### Verze a rychlosti

| Verze | Rok | Max. rychlost | Označení | Napájení |
|---|---|---|---|---|
| USB 1.0/1.1 | 1996/98 | 1,5 / 12 Mb/s | Low / Full Speed | 5 V / 500 mA (2,5 W) |
| USB 2.0 | 2000 | 480 Mb/s | High Speed | 5 V / 500 mA |
| USB 3.0 / 3.1 Gen 1 | 2008 | 5 Gb/s | SuperSpeed (modrý konektor) | 5 V / 900 mA (4,5 W) |
| USB 3.1 / 3.2 Gen 2 | 2013 | 10 Gb/s | SuperSpeed+ | PD až 100 W |
| USB 3.2 Gen 2×2 | 2017 | 20 Gb/s | jen USB-C | PD až 100 W |
| USB4 | 2019 | 40 Gb/s | jen USB-C, založeno na TB3 | PD 3.1 až 240 W |
| USB4 v2 | 2022 | 80 Gb/s | jen USB-C | PD 3.1 až 240 W |

USB 3.x přidalo nové datové páry – v USB-A konektoru má **9 pinů** (oproti 4 u USB 2.0):

![USB Type-A: 4 piny (USB 1.x/2.0) vs 9 pinů (USB 3.x)](./images/usb-typeA-piny.png)

*USB Type-A: 4 piny (USB 1.x/2.0) vs. 9 pinů (USB 3.x).*

### Oblasti využití USB

- **periferie** – klávesnice, myši, tiskárny, scannery, herní ovladače,
- **úložiště** – flash disky, externí HDD/SSD,
- **napájení a nabíjení** – mobilní telefony, tablety, díky **Power Delivery** i notebooky (až 240 W),
- **přenos A/V signálu** – DisplayPort Alt Mode přes USB-C → monitor jedním kabelem,
- **síť** – USB-Ethernet adaptéry, mobilní 4G/5G modemy,
- **tunelování PCIe** – USB4 umí přenášet PCIe data → externí GPU (eGPU).

## Thunderbolt

Thunderbolt je vysokorychlostní rozhraní vyvinuté **Intel + Apple** (původně Light Peak). Kombinuje **data, video, audio a napájení v jediném kabelu**. Od verze 3 používá konektor **USB-C** a od USB4 sdílí specifikaci.

| Verze | Rok | Rychlost | Konektor | Napájení | Display |
|---|---|---|---|---|---|
| TB 1 | 2011 | 10 Gb/s | Mini DisplayPort | 10 W | – |
| TB 2 | 2013 | 20 Gb/s | Mini DisplayPort | 10 W | – |
| TB 3 | 2015 | 40 Gb/s | USB-C | 100 W | 2× 4K nebo 1× 5K |
| TB 4 | 2020 | 40 Gb/s | USB-C | 100 W | 2× 4K nebo 1× 8K |
| TB 5 | 2023 | 80 Gb/s (až 120) | USB-C | 240 W | 3× 4K |

**Klíčové vlastnosti:**

- tunelování **PCIe** (externí GPU, NVMe RAID),
- tunelování **DisplayPort** (více monitorů),
- **daisy-chaining** – zřetězení až 6 zařízení na jeden port,
- **TB4** garantuje (oproti TB3 dříve volitelným) ochranu proti **DMA útokům** a min. PCIe 32 Gb/s.

**Využití:** profesionální video editace, eGPU pro notebooky, dockovací stanice (jeden kabel = monitor + síť + nabíjení + USB porty), RAID pole.

### Srovnání USB vs. Thunderbolt

| Vlastnost | USB 3.2 2×2 | USB4 | TB 3 | TB 4 |
|---|---|---|---|---|
| Max. rychlost | 20 Gb/s | 40 Gb/s | 40 Gb/s | 40 Gb/s |
| Konektor | USB-C | USB-C | USB-C | USB-C |
| PCIe tunel | ne | ano | ano | ano (≥ 32 Gb/s) |
| Min. video | – | 1× 4K | 1× 4K | 2× 4K |
| Max. napájení | 100 W | 240 W | 100 W | 100 W |

USB4 a TB4 jsou pro většinu uživatelů funkčně rovnocenné; TB4 přidává záruky výkonu (povinné minimum) a bezpečnostní funkce.

## Instalace periferního zařízení – obecný postup

1. **Fyzické připojení** – zapojení do portu (USB-A, USB-C, HDMI, RJ-45…). U hot-plug rozhraní bez restartu, u starších se zařízení nejdříve vypne.
2. **Detekce** – OS za běhu zjistí přítomnost zařízení podle elektrického signálu na sběrnici a přečte deskriptor (VID/PID, název, třídu zařízení).
3. **Načtení ovladače** – OS hledá ovladač v pořadí: vestavěné generické ovladače → driver cache → online aktualizace (Windows Update) → médium / web výrobce.
4. **Konfigurace** – přidělení systémových zdrojů (IRQ, I/O adresy, paměťové oblasti), vytvoření **device node** (`/dev/...` v Linuxu, Device Manager objekt ve Windows), registrace v OS.
5. **Test a aktivace** – ověření funkčnosti (testovací stránka tiskárny, kontrola signálu monitoru) a notifikace uživatele.

## Instalace na Windows vs. Linux

### Windows

- **Plug-and-Play Manager** detekuje HW při zapojení → získá Hardware ID (VID/PID) → hledá v **Driver Store** (`C:\Windows\System32\DriverStore`).
- Pokud ovladač není lokálně, **Windows Update** stáhne podepsaný ovladač z Microsoft katalogu (od Windows 10 jsou nepodepsané ovladače standardně blokované).
- **Manuální instalace:** spuštění `.exe` / `.msi` instalátoru od výrobce (NVIDIA GeForce Experience, HP Easy Start, Brother) nebo `Add Hardware` → výběr `.inf` souboru. Někdy nutný restart.
- **Správa:**
  - **Správce zařízení** (`devmgmt.msc`) – GUI nástroj,
  - **PnPUtil.exe** – CLI pro správu Driver Store (`pnputil /add-driver`, `/enum-drivers`),
  - **Windows Update** – online aktualizace.

### Linux

- **Většina ovladačů je přímo v jádře** jako moduly (soubory `.ko` v `/lib/modules/$(uname -r)/`). Při zapojení HW jádro načte vhodný modul a **udev** vytvoří odpovídající `/dev/` uzel.
- Komerční nebo specifické ovladače se instalují z **balíčkovacího systému distribuce**:
  - **APT** (Debian, Ubuntu, Mint) – balíčky `.deb`; `apt search xxx` / `apt install xxx`,
  - **DNF / YUM** (Fedora, RHEL, CentOS, Rocky) – balíčky `.rpm`; `dnf search xxx` / `dnf install xxx`,
  - **Pacman** (Arch, Manjaro) – `pacman -Ss xxx` / `pacman -S xxx`; komunitní repozitář **AUR**,
  - **Zypper** (openSUSE) – `zypper search` / `zypper install`,
  - **Portage** (Gentoo) – `emerge xxx` (kompiluje ze zdroje).
- **Správa modulů jádra:**
  - `lsmod` – výpis načtených modulů,
  - `modprobe nazev` – načtení modulu (i se závislostmi),
  - `modprobe -r nazev` – odebrání,
  - `modinfo nazev` – detaily modulu,
  - `dmesg` – kernel log (užitečné při troubleshootingu).
- **DKMS (Dynamic Kernel Module Support)** – framework, který automaticky znovu zkompiluje out-of-tree moduly (NVIDIA, VirtualBox, ZFS) při aktualizaci jádra.

### Hlavní rozdíly Windows vs. Linux

| Aspekt | Windows | Linux |
|---|---|---|
| Hlavní zdroj ovladačů | weby výrobců, Windows Update | jádro, repozitáře distribuce |
| Formát | `.exe`, `.msi`, `.inf` | `.ko` moduly, balíčky `.deb`/`.rpm`/… |
| Správa | Správce zařízení (GUI) | CLI – `udev`, `modprobe`, `apt`/`dnf` |
| Restart | často | zřídka (jen při aktualizaci jádra) |
| Podpora HW po release OS | omezená u starších verzí | aktualizace jádra průběžně přidává |

## Připojení a komunikace HW v Linuxu – role démona udev

Linux odděluje **prostor jádra (kernel space)** od **uživatelského prostoru (user space)**. Jádro spravuje HW přímo, ale uživatelské aplikace se k němu dostanou přes abstrakci. **udev** (userspace `/dev`) je most, který události z jádra převádí na akce v userspace – primárně vytváří soubory zařízení v `/dev/`, nastavuje oprávnění a notifikuje další služby.

![Architektura: udev + správci (modře) ↔ jádro (růžově)](./images/udev-architektura.png)

*Architektura: udev + správci v userspace ↔ jádro.*

### Hlavní komponenty

- **Jádro (kernel)** – detekuje HW, vytváří v `/sys/` strukturu zařízení, generuje **uevent** zprávy při změnách (add, remove, change).
- **sysfs (`/sys/`)** – virtuální souborový systém, **strukturovaná reprezentace HW**: `/sys/bus/usb/devices/`, `/sys/block/`, `/sys/class/`. Každé zařízení = adresář s atributy (idVendor, idProduct, manufacturer, …).
- **VFS (Virtual File System)** – abstrakční vrstva v jádře poskytující **jednotné API** (open/read/write/close) pro všechny FS, včetně sysfs.
- **netlink** – speciální typ socketu pro **komunikaci kernel ↔ userspace**; kanál, kterým jádro posílá uevent zprávy démonu udev.
- **udev démon (`systemd-udevd`)** – naslouchá na netlinku, přijímá uevent, dohledá atributy v sysfs, **aplikuje pravidla** z `/etc/udev/rules.d/` a `/lib/udev/rules.d/`, vytvoří soubor zařízení v `/dev/`, nastaví oprávnění, případně spustí skripty (např. připojí flash disk).
- **D-Bus** – meziprocesová sběrnice zpráv; udev přes ni notifikuje vyšší služby.
- **Správci služeb (managers)** – udisks2 (disky – mount/umount/format), upower (baterie/napájení), NetworkManager (síťová rozhraní, Wi-Fi, DHCP).

### Průběh připojení USB flash disku (krok za krokem)

1. Uživatel zasune USB flash disk → USB subsystém jádra detekuje zařízení a vytvoří objekt v `/sys/devices/.../1-2/` s atributy (`idVendor`, `idProduct`, `manufacturer`).
2. Jádro vygeneruje **uevent**: `ACTION=add`, `SUBSYSTEM=block`, `DEVNAME=sdb`. Pošle ho přes netlink.
3. **udev** zprávu přijme → dohledá v sysfs další informace → najde shodu v pravidlech v `/etc/udev/rules.d/` → vytvoří `/dev/sdb`, nastaví oprávnění (`chown root:disk`, `chmod 660`).
4. udev pošle **D-Bus** zprávu → **udisks2** přečte tabulku oddílů (`/dev/sdb1`), detekuje souborový systém (FAT32/NTFS/ext4), automaticky **namountuje** do `/media/<user>/<label>/`.
5. **File manager** (GNOME Files, Dolphin) dostane D-Bus notifikaci → zobrazí ikonu disku / vyskočí dialog.
6. Při odpojení proběhne opačná sekvence (`ACTION=remove`).

### Užitečné nástroje pro debugging

- `udevadm monitor` – sleduje uevent události v reálném čase,
- `udevadm info /dev/sdb` – vypíše atributy zařízení,
- `lsusb` – seznam připojených USB zařízení,
- `lspci` – PCI/PCIe zařízení,
- `lsblk` – blokové zařízení (disky, oddíly),
- `dmesg | tail` – posledních zpráv z kernel logu (užitečné, pokud zařízení nefunguje).
