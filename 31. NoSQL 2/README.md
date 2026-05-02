# 31. NoSQL 2 – Dokumentové a grafové databáze

Otázka pokrývá **základní principy dokumentových a grafových NoSQL databází, příklady vhodných nasazení a typické příkazy**. Začínáme krátkým úvodem do NoSQL světa (rozdíly oproti RDBMS, ACID vs. BASE, CAP teorém) a pak detailně řešíme zástupce – **MongoDB** (dokumentová) a **Neo4j** (grafová).

## Specifika NoSQL databází a rozdíl oproti RDBMS

**NoSQL (Not Only SQL)** databáze nejsou založené primárně na relačním modelu tabulek a vazeb jako klasické SQL databáze. Jsou navržené hlavně pro **velké objemy dat, horizontální škálování, vysokou dostupnost a distribuované systémy**.

### Hlavní vlastnosti NoSQL databází

- **Flexibilní schéma** – není nutné mít předem pevně definované tabulky a sloupce; struktura dat může být různá i mezi jednotlivými záznamy.
- **Horizontální škálování** – místo posilování jednoho serveru se přidávají další servery (cluster).
- **Různé datové modely** – dokumentové, klíč-hodnota, sloupcové, grafové.
- **Optimalizace pro konkrétní použití** – některé jsou rychlé na zápis, jiné na čtení nebo na práci se vztahy.

### Srovnání RDBMS vs. NoSQL

| Aspekt | RDBMS | NoSQL |
|---|---|---|
| **Struktura** | tabulky, pevné schéma | flexibilní modely |
| **Schéma** | pevně dané | schema-flexible |
| **Normalizace** | vysoká | často denormalizace |
| **Vazby** | cizí klíče, JOIN | jinak (vnoření, reference, přímé hrany) |
| **Škálování** | spíše vertikální | spíše horizontální |
| **Konzistence** | silná | často eventuální |
| **Transakce** | ACID | často omezené nebo jinak řešené |
| **Typické použití** | banky, ERP, účetnictví | webové aplikace, big data, distribuované systémy |

### ACID (typické pro relační databáze)

- **A**tomicity – operace proběhne **celá, nebo vůbec**,
- **C**onsistency – databáze zůstane v **konzistentním stavu**,
- **I**solation – transakce se **navzájem neruší**,
- **D**urability – po potvrzení změna **nezmizí ani po pádu** systému.

### BASE (často spojováno s NoSQL)

- **Basically Available** – systém je většinou dostupný,
- **Soft State** – stav se může měnit i bez vstupu (kvůli replikaci),
- **Eventual Consistency** – data budou nakonec konzistentní napříč uzly.

> **Poznámka:** Není pravda, že všechny NoSQL databáze nutně porušují ACID. Některé, například **MongoDB nebo Neo4j, určitou formu ACID transakcí podporují**.

## CAP teorém

**CAP teorém** formuloval Eric Brewer (2000). Říká, že u distribuovaného systému nelze současně plně zajistit všechny tři vlastnosti:

- **Consistency (C)** – všechny uzly vidí ve stejný okamžik **stejná data**,
- **Availability (A)** – každý požadavek dostane odpověď, i když nemusí obsahovat nejnovější data,
- **Partition Tolerance (P)** – systém **funguje i při výpadku komunikace** mezi částmi sítě.

V praxi distribuovaný systém musí počítat s možností síťového rozdělení, takže při partition se rozhoduje hlavně mezi:

- **CA** – konzistence + dostupnost, ale **bez tolerance partition** → vhodné jen pro nedistribuované systémy.
- **CP** – konzistence + tolerance partition; **při výpadku sítě může část požadavků selhat** (např. **MongoDB**).
- **AP** – dostupnost + tolerance partition; **systém odpovídá, ale data nemusí být okamžitě všude stejná** (např. **Cassandra**).

## Dokumentové NoSQL databáze

### Princip

Dokumentové databáze ukládají data ve formě **dokumentů**, nejčastěji ve formátu **JSON, BSON nebo XML**. Každý dokument obsahuje data jako strukturu **klíč–hodnota**, přičemž hodnoty mohou být jednoduché typy, **pole, vnořené objekty nebo seznamy** dalších dokumentů.

### Hlavní principy dokumentových databází

**1. Data jsou uložena jako dokumenty**

Každý záznam je samostatný dokument, který může nést **kompletní informace o entitě**. Například uživatel:

```json
{
  "jmeno": "Jan",
  "vek": 20,
  "adresa": {
    "mesto": "Praha",
    "psc": "11000"
  },
  "objednavky": [
    { "id": 1, "cena": 500 },
    { "id": 2, "cena": 1200 }
  ]
}
```

**2. Flexibilní schéma**

Dokumenty ve stejné kolekci **nemusí mít úplně stejnou strukturu**. Lze přidávat nová pole bez migrací.

**3. Vnořování dat**

Místo rozdělení do více tabulek lze **související data ukládat do jednoho dokumentu**. Šetří JOINy, ale za cenu duplicit.

**4. Indexování**

Na vybraná pole lze vytvářet **indexy** pro rychlé vyhledávání – jednoduché, složené, textové, geospatial, unique.

**5. Horizontální škálování**

Dokumentové databáze obvykle podporují **sharding** (rozdělení dat) a **replikaci** (kopie pro vysokou dostupnost).

### Vybraný zástupce: MongoDB

**MongoDB** je jedna z nejznámějších dokumentových NoSQL databází. Vytvořena firmou **10gen (dnes MongoDB, Inc.) v roce 2009**, napsaná v **C++**.

#### Základní charakteristika

- Ukládá data jako **BSON dokumenty** (Binary JSON – binární reprezentace JSON s dalšími datovými typy: Date, ObjectId, Decimal128).
- **Struktura:** Databáze → Kolekce → Dokumenty → Pole.
- Vhodná pro práci s **polostrukturovanými daty**.
- Podporuje indexy, agregace, replikaci i sharding.

#### Pole `_id` v MongoDB

- Každý dokument má pole **`_id`** – unikátní identifikátor (primární klíč).
- Pokud není zadán, MongoDB ho vytvoří **automaticky** (typ **ObjectId** – 12 bajtů: timestamp + machine ID + process ID + counter).
- Je **automaticky indexovaný**.

#### Možnosti distribuce dat

**1. Single server** – jedna instance databáze.

**2. Replica set:**

- Skupina serverů, kde **primary** uzel přijímá zápisy a **secondary** uzly drží kopie dat,
- Vysoká dostupnost, odolnost proti výpadku, **automatický failover**,
- Možnost čtení ze secondary uzlů (read preference).

**3. Sharding:**

- Data se dělí mezi více shardů podle **shard key**,
- Horizontální škálování, vyšší propustnost, zvládání velkého objemu dat.

#### Principy MongoDB

- **Dokumentový model** – data organizována v dokumentech, ne v tabulkách.
- **Flexibilní schéma** – každý dokument může mít trochu jinou strukturu.
- **Denormalizace** – související data se často ukládají dohromady.
- **Indexování** – jedno pole, složený, textový, geospatial, unique.
- **Agregační framework** – agregace, filtrování, seskupování a transformace dat (**pipeline**).

#### Transakce v MongoDB

- **Atomické operace nad jedním dokumentem** (vždy garantováno),
- **Od verze 4.0 i vícedokumentové ACID transakce** (multi-document transactions),
- Transakce jsou náročnější na výkon – MongoDB je stále navrženo hlavně pro škálování a výkon.

#### Validační schémata

Přestože je MongoDB flexibilní, lze nastavit **validaci dokumentů** – povinná pole, datové typy, rozsahy hodnot, regex patterny. To pomáhá udržet data konzistentní.

#### CAP u MongoDB

MongoDB je **typicky CP systém** – primární uzel řídí zápisy, při síťovém rozdělení preferuje **konzistenci nad dostupností**. Při výpadku primárního uzlu proběhne volba nového primary (failover), během níž jsou zápisy dočasně nedostupné.

#### Vhodné použití

- **Webové aplikace**,
- **CMS** systémy,
- **E-commerce katalogy**,
- Ukládání **uživatelských profilů**,
- Aplikace s rychle se měnící strukturou dat,
- **Logování událostí**,
- **Analytika v reálném čase**,
- Mobilní a cloudové aplikace.

#### Nevhodné použití

- Silně relační data s mnoha vazbami,
- Systémy vyžadující **mnoho složitých JOINů**,
- Klasické účetní a bankovní systémy,
- Případy, kde je nutná velmi přísná konzistence a složité transakce.

#### Příklady příkazů MongoDB

**Přepnutí databáze:**

```
use eshop
```

**Vložení dokumentu:**

```javascript
db.uzivatele.insertOne({
  jmeno: "Jan",
  vek: 20,
  mesto: "Praha"
})
```

**Vyhledání:**

```javascript
db.uzivatele.find({ mesto: "Praha" })
db.uzivatele.find({ vek: { $gte: 18 } })
```

**Úprava:**

```javascript
db.uzivatele.updateOne(
  { jmeno: "Jan" },
  { $set: { vek: 21 } }
)
```

**Smazání:**

```javascript
db.uzivatele.deleteOne({ jmeno: "Jan" })
```

**Vytvoření indexu:**

```javascript
db.uzivatele.createIndex({ mesto: 1 })
```

**Agregace (pipeline):**

```javascript
db.objednavky.aggregate([
  { $match: { stav: "dokoncena" } },
  { $group: { _id: "$uzivatel", celkem: { $sum: "$cena" } } },
  { $sort: { celkem: -1 } }
])
```

## Grafové NoSQL databáze

### Princip

Grafové databáze ukládají data **jako graf**, tedy pomocí **uzlů (nodes), hran/vztahů (relationships) a vlastností (properties)**. Jsou vhodné tam, kde **jsou vztahy mezi daty klíčové**.

### Základní pojmy

- **Uzly (Nodes)** – představují **entity** (např. osoba, firma, produkt, město).
- **Hrany / vztahy (Relationships / Edges)** – představují **vazby** mezi entitami (např. `JE_PRITEL`, `PRACUJE_PRO`, `KOUPIL`). Mohou být **orientované** a **typované**.
- **Vlastnosti (Properties)** – uzly i vztahy mohou mít atributy (jméno, věk, datum, cena).
- **Štítky (Labels)** – uzly lze označit **typem** (`Osoba`, `Produkt`, `Firma`).

### Hlavní principy grafových databází

- **Vztahy jsou uloženy přímo** (**index-free adjacency**) – nepočítají se přes JOINy.
- Databáze je **optimalizovaná pro traverzování grafu**.
- **Výkon dotazů závisí na počtu procházených vztahů**, ne na velikosti celé databáze.
- Velmi vhodné pro **hledání cest, vazeb a vzorů**.

### Typické použití grafových databází

- **Sociální sítě** (přátelé, kontakty, zájmy),
- **Doporučovací systémy** („uživatelé jako vy si také koupili…"),
- **Detekce podvodů (fraud detection)** – neobvyklé řetězce vztahů,
- **Mapování závislostí** v IT infrastruktuře,
- **Knowledge graph** (Google, Wikipedia data),
- **Biologické vztahy** (proteiny, geny),
- **Logistické sítě**.

### Vybraný zástupce: Neo4j

**Neo4j** je jedna z nejznámějších grafových databází. Vytvořena firmou **Neo4j, Inc.** (dříve Neo Technology), první vydání v roce **2007**. Napsaná v **Javě**.

#### Vlastnosti Neo4j

- Používá model **property graph**,
- Dotazovací jazyk **Cypher**,
- Podporuje **ACID transakce**,
- Optimalizovaná pro rychlou práci se vztahy mezi uzly,
- Podporuje **indexy a grafové algoritmy**.

#### Principy Neo4j

**1. Property Graph model**

Databáze se skládá z **uzlů, vztahů, vlastností a štítků**.

**2. Přímé uložení vztahů (index-free adjacency)**

Neo4j ukládá vazby **přímo mezi uzly**, takže při dotazech není potřeba provádět nákladné JOINy. Časová složitost přechodu po hraně je **O(1)**.

**3. Cypher**

**Cypher** je dotazovací jazyk podobný SQL, ale určený pro grafy. Používá **vizuální ASCII-art syntaxi** pro popis vzorů v grafu:

- **Uzel** se zapisuje v kulatých závorkách: `(p:Osoba)`,
- **Vztah** se zapisuje v hranatých závorkách s šipkou: `-[:PRITEL]->`,
- Příklad vzoru: `(a:Osoba)-[:PRITEL]->(b:Osoba)`.

**4. ACID transakce**

Neo4j podporuje **plné ACID vlastnosti**, což je výhoda oproti mnoha jiným NoSQL databázím.

**5. Grafové algoritmy**

- **Hledání nejkratší cesty** (Dijkstra, A*),
- **Doporučování** (collaborative filtering),
- **Komunitní analýza** (Louvain, Label Propagation),
- **Centrálnost uzlů** (PageRank, Betweenness),
- **Detekce anomálií**.

#### Možnosti distribuce dat v Neo4j

**1. Single instance** – jeden server.

**2. Causal Cluster (Enterprise):**

- **Leader** uzel řídí zápisy, **follower** uzly slouží pro čtení,
- **Automatický failover** a vysoká dostupnost,
- **Causal consistency** – klient vidí své vlastní zápisy.

**3. Fabric / federace:**

- Neo4j umí pracovat s **více databázemi** a dotazovat se přes ně, ale **není to totéž jako automatický sharding** známý z MongoDB nebo Cassandry.

> **Důležité:** Neo4j je vhodná pro škálování čtení a vysokou dostupnost, ale **masivní horizontální rozdělení jednoho velkého grafu je obecně složitější** než u dokumentových či sloupcových databází, protože grafové vztahy často překračují hranice shardů.

#### CAP u Neo4j

- **Single instance** je **CA systém** (konzistence + dostupnost, bez distribuce).
- V **cluster režimu** se chová jako **CP systém** – upřednostňuje konzistenci, při výpadku leaderu probíhá volba nového leaderu.

#### Vhodné použití

- **Sociální sítě**,
- **Doporučovací systémy**,
- **Fraud detection** (detekce podvodů),
- **Analýza vztahů** mezi firmami, osobami, zařízeními,
- Řízení **IT infrastruktury** (závislosti),
- **Knowledge graph**,
- **Route finding** (hledání cest),
- Biologické a vědecké vztahy.

#### Nevhodné použití

- Běžné účetnictví,
- Klasické tabulkové evidence,
- Datové sklady orientované hlavně na **agregace nad sloupci**,
- Jednoduché **CRUD** aplikace bez složitých vztahů,
- Scénáře, kde data **nejsou silně propojená**.

#### Příklady příkazů Neo4j / Cypher

**Vytvoření uzlů:**

```cypher
CREATE (p:Osoba {jmeno: "Jan", vek: 20})
CREATE (m:Osoba {jmeno: "Petr", vek: 22})
```

**Vytvoření vztahu:**

```cypher
MATCH (a:Osoba {jmeno: "Jan"}), (b:Osoba {jmeno: "Petr"})
CREATE (a)-[:PRITEL {od: 2020}]->(b)
```

**Vyhledání všech osob:**

```cypher
MATCH (p:Osoba) RETURN p
```

**Vyhledání přátel osoby Jan:**

```cypher
MATCH (p:Osoba {jmeno: "Jan"})-[:PRITEL]->(kamarad)
RETURN kamarad
```

**Smazání uzlu i vztahů:**

```cypher
MATCH (p:Osoba {jmeno: "Jan"})
DETACH DELETE p
```

**Hledání nejkratší cesty:**

```cypher
MATCH path = shortestPath(
  (a:Osoba {jmeno: "Jan"})-[*]-(b:Osoba {jmeno: "Petr"})
)
RETURN path
```

**Doporučení (přátelé přátel):**

```cypher
MATCH (jan:Osoba {jmeno: "Jan"})-[:PRITEL]->(:Osoba)-[:PRITEL]->(doporuceni)
WHERE NOT (jan)-[:PRITEL]->(doporuceni) AND jan <> doporuceni
RETURN doporuceni, count(*) AS skore
ORDER BY skore DESC
```

## Srovnání dokumentové vs. grafové databáze

| Aspekt | Dokumentová (MongoDB) | Grafová (Neo4j) |
|---|---|---|
| **Uložení dat** | dokumenty (JSON / BSON) | uzly a vztahy |
| **Vztahy** | často vnořené nebo odkazované | přímo uložené hrany |
| **Výhoda** | flexibilita dokumentů | rychlá práce se vztahy |
| **Typické použití** | weby, katalogy, profily | sociální sítě, doporučení, fraud |
| **CAP** | typicky CP | single CA, cluster CP |
| **Dotazovací jazyk** | dotazovací API + agregační pipeline | Cypher |

## Shrnutí

- **NoSQL databáze** jsou flexibilní, škálovatelné a vhodné pro distribuované systémy.
- **Dokumentové databáze** ukládají data do dokumentů – typický zástupce je **MongoDB**.
- **Grafové databáze** ukládají data jako uzly a vztahy – typický zástupce je **Neo4j**.
- **MongoDB** je vhodné pro flexibilní data a webové aplikace (CP systém).
- **Neo4j** je vhodné tam, kde jsou nejdůležitější **vztahy mezi daty**.
- **CAP teorém** říká, že v distribuovaném systému **nelze současně plně zajistit konzistenci, dostupnost a odolnost proti rozdělení sítě**.
