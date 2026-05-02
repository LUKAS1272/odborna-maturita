# 16. Unified Modeling Language (UML)

UML je standardizovaný **grafický jazyk pro modelování softwaru**. Otázka pokrývá **význam a využití UML, Use Case diagram a Use Case specifikaci, doménový model a vztahy v tomto modelu, a Class diagram**.

## Význam a využití UML

**UML (Unified Modeling Language)** je standardizovaný **grafický modelovací jazyk**, který slouží k vizualizaci, specifikaci, návrhu a dokumentaci softwarových systémů. Byl vytvořen v 90. letech 20. století spojením metodik tří průkopníků objektově orientovaného návrhu – **Grady Boocha, Jamese Rumbaugha a Ivara Jacobsona** – a je spravován organizací **OMG (Object Management Group)**. Aktuální verze: UML 2.5.

### Proč UML používáme

- **Společný jazyk** – umožňuje komunikaci mezi vývojáři, analytiky, testery i zákazníky **bez ohledu na programovací jazyk**.
- **Vizualizace** – složité systémy je snazší pochopit v grafické podobě než v textu či kódu.
- **Dokumentace** – diagramy slouží jako **trvalá dokumentace architektury** systému.
- **Analýza a návrh** – pomáhá odhalit chyby a nejasnosti **ještě před napsáním kódu**.
- **Generování kódu** – některé CASE nástroje (Enterprise Architect, Visual Paradigm, StarUML) dokáží z UML modelu vygenerovat kostru zdrojového kódu (a naopak – reverse engineering).

### Typy UML diagramů

UML 2.x definuje **14 typů diagramů**, které se dělí do **dvou hlavních skupin**:

**1. Strukturální diagramy** (statický pohled na systém):

- **Diagram tříd (Class Diagram)** – třídy, atributy, metody, vztahy,
- **Diagram objektů** – konkrétní instance v určitém okamžiku,
- **Diagram komponent** – fyzické komponenty systému,
- **Diagram balíčků** – seskupení tříd do balíčků,
- **Diagram nasazení (Deployment)** – HW/SW infrastruktura,
- **Diagram složené struktury** – vnitřní struktura tříd.

**2. Diagramy chování** (dynamický pohled na systém):

- **Diagram případů užití (Use Case Diagram)** – funkční požadavky,
- **Sekvenční diagram** – posloupnost zpráv mezi objekty v čase,
- **Diagram aktivit** – workflow / business proces,
- **Stavový diagram (State machine)** – stavy a přechody objektu,
- **Diagram komunikace** – interakce objektů (jiný pohled na sekvenční),
- **Diagram časování** – chování v čase pro real-time systémy.

## Use Case Diagram – Kalkulačka

### Popis

**Use Case diagram (diagram případů užití)** zachycuje **funkční požadavky** systému z pohledu jeho uživatelů (**aktérů**). Znázorňuje, **CO** systém dělá, nikoliv **JAK** to dělá.

**Základní prvky:**

- **Aktér** (panáček) – externí entita, která se systémem interaguje (uživatel, jiný systém, zařízení).
- **Případ užití (use case)** – elipsa – funkce, kterou systém poskytuje (např. „Přihlásit se", „Vyhledat zboží").
- **Systémová hranice** – obdélník – vymezuje rozsah systému; aktéři jsou vně, use cases uvnitř.
- **Vztahy:**
  - **Asociace** – spojnice aktér ↔ use case,
  - **`«include»`** – jeden use case **vždy zahrnuje** jiný (povinné rozšíření),
  - **`«extend»`** – jeden use case **může rozšířit** jiný (volitelné chování),
  - **Generalizace** – mezi aktéry / use cases (děděné chování).

### Use Case Diagram – Jednoduchá kalkulačka

![Use case diagram kalkulačky – aktér Uživatel a 4 operace s «include» Zadání dvou čísel a operátoru](./images/usecase-kalkulacka.png)

*Use case diagram kalkulačky – aktér Uživatel a 4 operace, všechny s `«include»` „Zadání dvou čísel a operátoru".*

Všechny čtyři operace (sčítání, odčítání, násobení, dělení) **zahrnují** (`«include»`) případ užití „Zadání dvou čísel a operátoru", protože **bez vstupu od uživatele nemůže žádný výpočet proběhnout**.

## Use Case Specifikace – Sčítání

Pro každý use case se píše **textová specifikace** s pevnou strukturou. Doplňuje grafický diagram detaily.

| Pole | Hodnota |
|---|---|
| **Název** | Sčítání |
| **Krátký popis** | Uživatel zadá dvě čísla a systém provede jejich součet. Výsledek se zobrazí na obrazovce. |
| **Aktéři** | Uživatel (primární) |
| **Podmínky pro spuštění (preconditions)** | Aplikace kalkulačky je spuštěna a připravena přijímat vstup. |
| **Základní tok (basic flow)** | 1. Uživatel zadá první číslo do vstupního pole.<br>2. Uživatel zvolí operátor „+" z pole pro výběr operátoru.<br>3. Uživatel zadá druhé číslo do vstupního pole.<br>4. Uživatel stiskne tlačítko „Výpočet".<br>5. Systém provede sčítání obou čísel.<br>6. Systém zobrazí výsledek. |
| **Alternativní tok (alternative flow)** | 4a. Uživatel nezadal jedno nebo obě čísla ⇒ systém zobrazí chybovou hlášku „Zadejte obě čísla".<br>4b. Uživatel zadal neplatný vstup (písmena apod.) ⇒ systém zobrazí hlášku „Neplatný vstup". |
| **Podmínky pro dokončení (postconditions)** | Výsledek operace je správně zobrazen uživateli, nebo je zobrazena odpovídající chybová hláška. |

## Doménový model a vztahy

**Doménový model** je **konceptuální model**, který zachycuje **klíčové entity (pojmy) problémové domény a vztahy mezi nimi**. **Neobsahuje implementační detaily** – soustředí se na to, **CO v doméně existuje**, ne na technické řešení.

### Typy vztahů

#### Asociace

Obecný vztah mezi dvěma třídami; znázorňuje se **plnou čarou**. Obě třídy existují nezávisle. Příklad: *Uživatel* používá *Kalkulačku*.

#### Agregace

Vztah **„celek – část"**, kde **část může existovat i nezávisle na celku**. Značí se čarou s **prázdným kosočtvercem** na straně celku. Příklad: *Třída* a *Student* – student existuje i bez třídy.

#### Kompozice

**Silnější forma agregace** – část **NEMŮŽE existovat bez celku**. Když zanikne celek, zaniknou i jeho části. Značí se čarou s **plným kosočtvercem**. Příklad: *Kalkulačka* a *Displej* – displej nemá smysl bez kalkulačky.

#### Generalizace (dědičnost)

Vztah **„je druh"** (*is-a*). Značí se čarou s **prázdnou trojúhelníkovou šipkou** směrem k nadtřídě. Odpovídá `extends` v Javě. Příklad: *Operace* ← *Sčítání*, *Odčítání*, *Násobení*, *Dělení*.

#### Realizace (implementace)

Vztah mezi **rozhraním (interface)** a třídou, která toto rozhraní **implementuje**. Značí se **přerušovanou čarou s prázdnou trojúhelníkovou šipkou**. Odpovídá `implements` v Javě.

#### Závislost (dependency)

Třída A **používá** třídu B (např. jako parametr metody), ale není její trvalou součástí. Značí se **přerušovanou čarou s otevřenou šipkou**, často se stereotypem `«uses»`.

### Multiplicita

Udává, **kolik instancí jedné třídy může být ve vztahu** s instancí druhé třídy. Zapisuje se na konce spojnice.

| Zápis | Význam |
|---|---|
| `1` | právě jedna |
| `0..1` | žádná nebo jedna |
| `*` nebo `0..*` | libovolný počet (i nula) |
| `1..*` | alespoň jedna |
| `2` | právě dvě |
| `2..5` | dvě až pět |

### Doménový model kalkulačky

![Doménový model kalkulačky – třídy Displej, Kalkulačka, Vstup, Operace s podtřídami Sčítání/Odčítání/Násobení/Dělení; vztahy kompozice, asociace, agregace a generalizace](./images/domain-model-kalkulacka.png)

*Doménový model kalkulačky – kompozice (Displej), asociace (Vstup), agregace + generalizace (Operace a její podtřídy).*

**Čtení diagramu:**

- *Kalkulačka* se **skládá** z *Displeje* (**kompozice** – displej neexistuje bez kalkulačky).
- *Kalkulačka* **používá** *Vstup* (**asociace**).
- *Kalkulačka* **obsahuje** *Operace* (**agregace** – operace mohou existovat i samostatně jako algoritmy).
- *Sčítání*, *Odčítání*, *Násobení* a *Dělení* jsou **druhy** *Operace* (**generalizace / dědičnost**).

## Class Diagram – význam, vztahy a příklad

### Význam Class diagramu

**Class diagram (diagram tříd)** je **nejpoužívanější** UML diagram. Zobrazuje **třídy systému, jejich atributy, metody a vztahy** mezi nimi. **Na rozdíl od doménového modelu obsahuje implementační detaily** – datové typy, viditelnost, návratové hodnoty, statické členy.

Každá třída se kreslí jako obdélník rozdělený na tři části:

1. **Název třídy** (kurzívou pokud abstraktní),
2. **Atributy** – `viditelnost název: typ`,
3. **Metody** – `viditelnost název(parametry): návratovýTyp`.

### Viditelnost atributů a metod

| Symbol | Viditelnost | Popis |
|---|---|---|
| `+` | `public` | přístupné odkudkoli |
| `-` | `private` | přístupné pouze zevnitř třídy |
| `#` | `protected` | přístupné z třídy a jejích potomků |
| `~` | `package` | přístupné v rámci balíčku |

Statické (třídní) členy se v UML značí **podtržením**.

### Vztahy v Class diagramu

V Class diagramu se používají **stejné vztahy jako v doménovém modelu** (asociace, agregace, kompozice, generalizace) plus:

#### Realizace (implementace)

Vztah mezi **rozhraním (interface)** a třídou, která toto rozhraní **implementuje**. Značí se **přerušovanou čarou s prázdnou trojúhelníkovou šipkou**. V kódu odpovídá klíčovému slovu `implements` (Java, C#) nebo čistě virtuálním metodám (C++).

#### Asociační třída

Třída, která je **připojena k asociaci** mezi dvěma jinými třídami a **nese dodatečné informace** o tomto vztahu (např. třída *Registrace* mezi *Student* a *Kurz* obsahuje datum a známku). Značí se přerušovanou čarou od asociace k dané třídě.

### Příklad – Class diagram (Graph, Vertex, Edge)

Modelujeme **grafovou datovou strukturu** ze tří tříd:

```
┌─────────────────────────────────────┐
│            Graph                    │
├─────────────────────────────────────┤
│ +vertices: ImVector<Vertex*>        │
│ +edges:    ImVector<Edge*>          │
├─────────────────────────────────────┤
│ +bfs(Vertex* start): ImVector<...>  │
│ +dfs(Vertex* start): ImVector<...>  │
│ +reset(): void                      │
└─────────────────────────────────────┘
              │ «uses»
   ┌──────────┴──────────┐
   │                     │
┌──────────────┐   ┌─────────────────┐
│   Vertex     │   │      Edge       │
├──────────────┤   ├─────────────────┤
│ +id: int     │   │ +from: Vertex*  │
│ +pos: ImVec2 │   │ +to:   Vertex*  │
│ +color       │   │ +color          │
│ +visited     │   │                 │
└──────────────┘   └─────────────────┘
```

**Třída `Graph`** – hlavní třída reprezentující graf:

- `+vertices` – kolekce ukazatelů na vrcholy grafu,
- `+edges` – kolekce ukazatelů na hrany grafu,
- `+bfs()` – průchod grafem **do šířky** (*Breadth-First Search*),
- `+dfs()` – průchod grafem **do hloubky** (*Depth-First Search*),
- `+reset()` – resetuje stav grafu (`visited = false` na všech vrcholech).

**Třída `Vertex`** – reprezentuje **vrchol grafu**:

- `+id` – unikátní identifikátor,
- `+pos` – pozice pro vykreslení (2D vektor),
- `+color` – barva pro vizualizaci,
- `+visited` – příznak návštěvy při průchodu.

**Třída `Edge`** – reprezentuje **hranu grafu**:

- `+from` – ukazatel na počáteční vrchol,
- `+to` – ukazatel na koncový vrchol,
- `+color` – barva pro vizualizaci.

**Vztah mezi třídami:** přerušovaná čára s otevřenou šipkou značí **závislost (dependency)** se stereotypem `«uses»`. Třída `Graph` **závisí na** (používá) třídy `Vertex` a `Edge` – pracuje s nimi prostřednictvím svých atributů a metod.

### Přehled notace vztahů v UML

- **Asociace** – plná čára,
- **Agregace** – plná čára s **prázdným kosočtvercem** na straně celku,
- **Kompozice** – plná čára s **plným kosočtvercem** na straně celku,
- **Generalizace / Dědičnost** – plná čára s **prázdnou trojúhelníkovou šipkou** k nadtřídě,
- **Realizace / Implementace** – **přerušovaná** čára s **prázdnou trojúhelníkovou šipkou** k rozhraní,
- **Závislost (dependency)** – **přerušovaná** čára s **otevřenou šipkou**.
