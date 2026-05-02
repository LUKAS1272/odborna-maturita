# Odborná maturita

Vypracované otázky k odborné maturitě z IT na DELTĚ. Každá otázka má vlastní složku s `README.md`.

## Zadání otázek

### Povinné otázky

#### [1. Hardware počítačů](<./1. Hardware počítačů/>)
Význam a využití základních části počítače (výpočetního systému), schéma Von Neumannovy a Harvardské architektury procesoru, klíčové parametry ovlivňující výkon procesoru (L1, L2, L3 cache, architektura North bridge a South bridge, počet jader, podpora vláken per jádro apod.). Výběr základních součástí počítače při návrhu (nákupu) sestavy s ohledem na vzájemnou závislost jednotlivých komponent a postup oživení počítače.

#### [2. Operační systémy](<./2. Operační systémy/>)
Základní funkce operačního systému. Definice procesu a jeho základní stavy a vlastnosti definované v Process Control Block. Vývoj a druhy operačních systémů včetně jejich základních vlastností. Architekturou mikrojádra a monolitického jádra.

#### [3. Periferní zařízení](<./3. Periferní zařízení/>)
Kategorie periferií a jejich charakteristické vlastnosti jednotlivých kategorií. Význam a princip USB, Thunderbolt, oblast využití, používané standardy (verze) včetně technických parametrů. Průběh instalace a operace vykonávané při instalaci periferního zařízení a rozdíly při instalaci na OS Windows a OS Linux (balíčkovací systémy). Princip připojení a komunikace HW komponent v OS Linux a roli démona udev.

#### [4. Počítačové sítě, topologie](<./4. Počítačové sítě, topologie/>)
Síťový model ISO/OSI a architektura TCP/IP, popis základních funkcí jednotlivých vrstev a jejich aplikace v příkladu. Adresování na jednotlivých vrstvách architektury TCP/IP. Síťové protokoly a jejich příklady na jednotlivých vrstvách architektury TCP/IP. Fyzická a síťová topologie.

#### [5. Síťové prvky](<./5. Síťové prvky/>)
Klasifikace síťových prvků dle jejich funkce do jednotlivých vrstev síťového modelu ISO/OSI a architektury TCP/IP. Komparace funkcionalit a využití síťových prvků Switch a Router. Kolizní a broadcast doména ve vztahu k aktivním síťovým prvkům. Význam Gateway pro propojení LAN sítí a význam funkce NAT a vlastnosti, funkce a význam firewallu v počítačové síti.

#### [6. TCP/IP, síťové služby](<./6. TCP_IP, síťové služby/>)
Komparace modelu ISO/OSI a architektury TCP/IP a určení rozdílu mezi těmito síťovými modely. Příklady využívaných protokolů a popište jejich funkci a standardizované názvy PDU na jednotlivých vrstvách architektury TCP/IP. Význam aplikační vrstvy, transportní vrstvy, síťové vrstvy a vrstvy síťových rozhraní z pohledu adresace při síťové komunikaci. IP adresace (IPv4 a IPv6) v sítích TCP/IP a včetně strukturu a úlohy jednotlivých části IP adresy a masky a hlavičky IPv4 a IPv6.

#### [7. Návrh jednoduché sítě](<./7. Návrh jednoduché sítě/>)
Pravidla a postupy při návrhu sítě typu LAN. Strukturovaná kabeláž, možnosti připojení LAN sítě do internetu. Funkce a význam switche v sítích typu LAN, princip a využití VLAN. Možnosti podsíťování metodou VLSM pro protokol IPv4. Využití adresace LAN sítě za využití protokolu IPv6 s důrazem na Link-local adresy, Global unicast adresy. Princip fungování a komunikace mezi serverem a klientem u služby DHPCv4, DHCPv6 včetně technologie SLAAC.

#### [8. Bezdrátové technologie](<./8. Bezdrátové technologie/>)
Skupiny (typologie) bezdrátové datové technologie dle dosahu signálu (WPAN, WLAN, WMAN, WWAN). Základní parametry standardu 802.11 (a, b, g, n, ac). Význam jednotlivých položek rámce protokolu 802.11. Rozdíly mezi prvky označované jako Home Router, Wireless Access Points, autonomní APs a Controller-based APs. Význam využívání přenosových kanálů. Princip a rozdíl ve fungování protokolu CSMA/CD a CSMA/CA.

#### [9. Souborové systémy](<./9. Souborové systémy/>)
Úloha souborového systému a příklady použití souborových systémů v různých operačních systémech. VFS (virtual file system) v OS Linux a jeho role při zpracování požadavku práce se souborem. Komunikace v rámci OS Linux (roury, zprávy a sockety) a jejich vazbu na souborový systémy. Způsob využití NTFS pro správu dat, vlastnictví a slučování oprávnění v kontextu zabezpečení dat na úrovni NTFS. Principy oprávnění a jejich aplikace při přesunu a kopírování dat v rámci jednoho uložiště nebo mezi různými uložišti.

#### [10. Zabezpečení sítí LAN](<./10. Zabezpečení sítí LAN/>)
Triáda CIA a význam pojmů Důvěrnost, Integrita a Dostupnost. Identifikace potenciálních cílů útoku v sítích typu LAN. Funkce jednotlivých částí bezpečnostního modelu a jeho význam. Kategorizace útočníků do skupin a jejich odlišnost. Útoků ARP attacks, STP attack, DHCP attack, address spoofing attack a návrh obrany z pohledu konfigurace switche. Zásady a postupy konfigurace Wi-Fi síťového prvku pro zajištění dostatečného zabezpečení při využití Shared Key Authentication metod (WEP, WPA, WPA2, WPA3). Základní metody šifrování pro WLAN (Temporal Key Integrity Protocol (TKIP) a Advanced Encryption Standard (AES)).

#### [11. Serverové OS, role](<./11. Serverové OS, role/>)
Důvody využití serverových řešení. Funkcionality rolí, které může plnit síťový server (např. Active Directory Certificate Services, Active Directory Domain Service, DHCP Server, DNS Server, File and Storage Services, Hyper-V, Windows Server Update Services). Důvody nasazení Domain controller. Princip fungování DHPCv4, DHCPv6 (včetně technologie SLAAC) způsob počáteční komunikace mezi klientem a serverem. Protokolu DNS a struktura domén. Rozdíl mezi správou a serverového operačního systému a desktop operačního systému.

#### [12. Operační systémy Linux](<./12. Operační systémy Linux/>)
Funkce a význam operačního systému, důvody implementace režimu jádra a uživatelském režimu s ohledem na mapování RINGů procesoru. Porovnání operačního systému Linux s jinými operačními systémy a možnosti použití a využití v praxi. Příklad Linuxových distribucí, vhodnost jejich použití význam Live distribuce (Live CD, Live USB) a role LTS verzí.

#### [13. Základní správa OS Linux](<./13. Základní správa OS Linux/>)
Význam souborů passwd a shadow z pohledu správy operačního systému. Oprávnění v OS Linux a jejich administrace. Možnosti správy uživatelů a skupin v operačním systému Linux (useradd, groupadd, groupmod, groupdel apod.). Parametry nového uživatele. Základní principy a možnosti tvorby skriptů v shellu.

### Volitelné předměty

#### [14. CPR(3): Základy programování](<./14. Základy programování/>)
Základní popis programování a jeho různé pojetí. Proměnná a její definice. Řízení toku programu (podmínky, cykly). Metody a jejich využití.

#### [15. CPR(3): Základy OOP](<./15. Základy OOP/>)
Položky, vlastnosti a metody. Statické a instanční atributy. Zapouzdření, dědičnost, polymorfismus, abstrakce. Interface.

#### [16. ALM(3): Unified Modeling Language (UML)](<./16. Unified Modeling Language (UML)/>)
Význam a využití Unified Modeling Language – UML. Význam a užití využití Use Case Diagram, Use Case Specifikace, Doménový model a vztahy v tomto modelu, Class diagram.

#### [17. ALM(3): Vybrané algoritmizační problémy](<./17. Vybrané algoritmizační problémy/>)
Základní vlastnosti algoritmů, časová náročnost algoritmů a příklady odhadu složitosti. Principy základních datových struktur (pole, list, spojový seznam, fronta, zásobník, strom). Třídicí/řadicí algoritmy a grafové algoritmy pro hledání nejkratší cesty.

#### [18. WWW(3): Základy webové tvorby](<./18. Základy webové tvorby/>)
Komunikace webového serveru s prohlížečem; Definice frameworku pro statický web; Základy HTML – rozdělení tagů a sémantické prvky stránky; Bezvýznamové prvky a jejich využítí; Formuláře a práce s nimi; Grafická stránka webu v rámci CSS – selektory, pozicování prvků, responzivita. Zobrazení prvků pomocí gridu a flexu.

#### [19. WWW(3): Webový server a PHP](<./19. Webový server a PHP/>)
Webový server, skriptovací jazyk, metody odeslání formuláře (POST a GET), jeho zpracování a validace dat, Sessions a Cookies, PHP a práce s databází, zabezpečení PHP aplikace (nejčastější typy útoků), ukládání hesel, PHP framework. MVC architektura.

#### 20. IM(3): Online marketingová komunikace
Definice online marketingová komunikace a její cíle. Výhody a nevýhody online kanálů oproti tradičním médiím. Klíčové faktory pro výběr vhodných kanálů. Sociální sítě jako marketingový kanál (Facebook, Instagram, LinkedIn, TikTok). Placená reklama (Google Ads, Facebook Ads) – výhody a nevýhody. Obsahový marketing (blogy, videa) a vhodné kanály. Influencer marketing a výběr influencerů. E-mail marketing a efektivní komunikace. Remarketing a jeho využití. Metriky pro měření úspěšnosti kampaní. A/B testování a jeho význam. Role SEO a nástroje pro zlepšení viditelnosti.

#### 21. IM(3): Realizace marketingového plánu
Definice a význam marketingového plánu pro firmu. Hlavní cíle a části marketingového plánu (situační analýza, SWOT). Analýza konkurence a stanovení marketingových cílů (SMART kritéria). Vztah marketingových cílů ke strategii firmy (kvantitativní vs. kvalitativní cíle). Marketingová strategie, výběr cílové skupiny a pozicování produktu. Marketingový mix (4P: produkt, cena, místo, propagace). Tvorba rozpočtu a hodnocení efektivity marketingových aktivit. Metody sledování a kontroly plnění plánu, úpravy při změnách tržních podmínek.

#### 22. CPF(3): Počítačová grafika
Rozdíl mezi rastrovou a vektorovou grafikou, barevná hloubka obrazu, indexovaná barva, barevné modely, formáty rastrové a vektorové grafiky.

#### 23. CPF(3): Webový design
UI grafické programy, webový grid, webové fonty, hierarchie obsahu, meziřádkový proklad, znaky na řádce, zarovnání a kontrast textu.

#### 24. VID(3): Digitální video-technika
Historie a současnost pořizování videozáznamu. Konstrukce současných kamer typu VCR, DSLR a EVF. Vlastnosti a druhy objektivů pro kamerovou techniku. Používání clony, citlivosti snímače a časové závěrky při expozici videa.

#### 25. VID(3): Editace videa, videoformáty
Obrazové kodeky a kontejnery, současné normy TV vysílání (PAL, NTSC, H264, H265, interlaced/progresive video, Full HD video, 4K video). Velikosti záběrů a filmové směry. Filmová osa. Preprodukce, produkce, postprodukce videa.

#### [26. CPR(4): Datové struktury a serializace](<./26. Datové struktury a serializace/>)
Základní datové typy, jejich reprezentace v paměti. Referenční datové typy. Předávání proměnných odkazem a hodnotou. Datové typy a struktury. Generické kolekce. Serializace a deserializace dat.

#### [27. CPR(4): JavaScript](<./27. JavaScript/>)
Využití DNS; Rozdíly mezi dynamickým a statickým webem; Základní definice jazyka JavaScript a jeho rozdíly oproti jiným programovacím jazykům; Propojení JS s DOM; Úprava CSS pomocí skriptu; Využití událostí (events); Timer a Fetch API; Základní přehled JS frameworků.

#### [28. PSQL(4): RDBMS a jazyk SQL](<./28. RDBMS a jazyk SQL/>)
Relační databáze a jazyk SQL, příkazy jazyka SQL, spojování tabulek, operátory, aliasy, souhrnné a skupinové dotazy.

#### [29. PSQL(4): PL/SQL – rozšíření SQL](<./29. PL_SQL – rozšíření SQL/>)
PL/SQL blok, proměnné, zobrazení a správa dat v PL/SQL, řízení toku programu, implicitní a explicitní kurzory, uložené procedury, funkce a triggery a PL/SQL balíčky.

#### [30. NSQL(4): NoSQL 1](<./30. NoSQL 1/>)
NoSQL databáze, základní principy databází typu klíč-hodnota a sloupcových databází, příklady vhodných nasazení a příkazů.

#### [31. NSQL(4): NoSQL 2](<./31. NoSQL 2/>)
NoSQL databáze, základní principy databází dokumentových a grafových databází, příklady vhodných nasazení a příkazů.

#### 32. AMT(4): Videostreamy a digitální vysílání
Historie a vývoj televizního vysílání. Videokodeky-videoformáty pro televizní vysílání a jejich vývoj. Technologie a technika Black Magic, DataVideo, NewTek. Současné streamovací technologie pro sociální sítě.

#### 33. AMT(4): Multimediální grafika
HW technika pro pořizování 360 digitální fotografie a videa. Možnosti editace 360 fotografie a videa pomocí nástrojů Adobe CC. Formáty grafiky pro televizní vysílání a grafický jednotný vizuální styl.

#### 34. ZT(4): Zvuková technika
Rychlost zvuku a jeho šíření v závislosti na prostředí. Akustické vlastnosti prostoru. Historie a vývoj zvukové techniky. Konstrukce, citlivost, směrová charakteristika a šum mikrofonů. Zvukové formáty komprimované a nekomprimované.

#### 35. ZT(4): Zvuková postprodukce
Zvukový podkres a možnosti dramaturgie v digitálním videu. Hardwarová technika pro záznam zvuku. Interní a externí zvukové karty ve výpočetní technice. Audio mixážní pulty analogové a digitální. Nejpoužívanější zvukové formáty komprimované.

#### 36. CMMT(4): Animace grafiky
Možnosti rekonstrukce digitální fotografie pomocí současných SW nástrojů a AI. Nástroje pro animace statické rastrové a vektorové grafiky (digitální fotografie, loga, titulky). Současné nástroje pro produkci a postprodukci grafiky pro sociální sítě.

#### 37. CMMT(4): Vizuální efekty ve videu
Monochromatické pozadí a nástroje chroma key ve videopostprodukci. Možnosti generování objektů pomocí AI v editorech Adobe CC. Klíčové snímky v nástrojích Adobe CC a jejich použití pro pokročilé videoefekty.
