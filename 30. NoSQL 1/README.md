# 30. NoSQL 1 – Klíč-hodnota a sloupcové databáze

Otázka pokrývá **základní principy NoSQL databází typu klíč-hodnota a sloupcových databází, příklady vhodných nasazení a typické příkazy**. Začínáme obecným úvodem do NoSQL světa (rozdíly oproti RDBMS, ACID vs. BASE, CAP teorém) a pak detailně řešíme konkrétní zástupce.

## Specifika NoSQL databází a rozdíl oproti RDBMS

**NoSQL (Not Only SQL)** databáze jsou databázové systémy navržené primárně pro **distribuované prostředí, velké objemy dat a vysoký výkon**. Vznikly v reakci na limity klasických relačních databází u webových služeb 2000+.

### Hlavní specifika NoSQL databází

- **Flexibilní schéma (schema-flexible)** – není nutné předem definovat strukturu tabulek, **každý záznam může mít jinou strukturu**.
- **Horizontální škálování (scale-out)** – data se rozdělují mezi více serverů (cluster), místo pořizování silnějšího jednoho.
- **Denormalizace dat** – data se často ukládají **redundantně pro rychlejší čtení** (akceptujeme duplicitu).
- **Optimalizace na výkon** – často specializované na konkrétní typ operací (čtení / zápis / analytika).
- **Různé datové modely** – key-value, dokumentové, sloupcové, grafové.

### Rozdíl oproti relačním databázím (RDBMS)

| Aspekt | RDBMS | NoSQL |
|---|---|---|
| **Struktura** | tabulky, pevné schéma | flexibilní (JSON, key-value, dokumenty…) |
| **Vztahy** | JOIN, cizí klíče | typicky bez JOINů |
| **Normalizace** | vysoká (3NF) | nízká (denormalizace) |
| **Škálování** | spíše vertikální (silnější server) | spíše horizontální (více serverů) |
| **Transakce** | **ACID** | typicky **BASE**, některé podporují omezené ACID |
| **Konzistence** | silná | často **eventuální** |
| **Dotazování** | SQL (standardizováno) | různá API (CQL, MongoDB query…) |

### ACID (typické pro relační databáze)

- **A**tomicity – operace proběhne **celá, nebo vůbec** (transakce nikdy zpola).
- **C**onsistency – databáze zůstane v **konzistentním stavu** (constraints, FK).
- **I**solation – transakce se **navzájem neovlivňují** (jako by běžely sekvenčně).
- **D**urability – po potvrzení (commit) změna **přetrvá i po pádu** systému.

### BASE (typické pro NoSQL databáze)

- **Basically Available** – systém je **většinou dostupný**, i za cenu částečně zastaralých dat.
- **Soft State** – stav systému se **může měnit i bez vstupu** (kvůli synchronizaci mezi uzly).
- **Eventual Consistency** – data **budou nakonec konzistentní** napříč uzly (může to ale chvíli trvat).

## CAP teorém

**Autor:** Eric Brewer (prezentován 2000, formálně dokázán Gilbertem a Lynchovou v r. 2002).

**CAP teorém** říká, že distribuovaný systém **nemůže současně plně splňovat všechny tři vlastnosti**:

- **Consistency (C)** – všechny uzly vidí ve stejný okamžik **stejná data**.
- **Availability (A)** – systém **vždy odpoví** na požadavek (i když data nemusí být nejnovější).
- **Partition Tolerance (P)** – systém **funguje i při výpadku komunikace** mezi uzly.

V praxi každý distribuovaný systém **MUSÍ řešit Partition Tolerance** (síťové problémy jsou nevyhnutelné), takže se rozhoduje mezi:

### Kombinace CAP

- **CP (Consistency + Partition Tolerance)** – upřednostní konzistenci; při výpadku **může část požadavků selhat**. Příklad: **MongoDB**, **HBase**.
- **AP (Availability + Partition Tolerance)** – upřednostní dostupnost; **data nemusí být okamžitě všude stejná**. Příklad: **Cassandra**, **DynamoDB**.
- **CA (Consistency + Availability)** – bez tolerance partition; prakticky **jen nedistribuované systémy** (tradiční RDBMS na jednom serveru).

## NoSQL databáze typu klíč-hodnota

### Princip

Data jsou uložena jako dvojice **klíč → hodnota**:

- **Klíč** = unikátní identifikátor (typicky string),
- **Hodnota** = libovolná data (string, JSON, binární data, serializovaný objekt).

### Vlastnosti

- **Extrémně rychlé** – `O(1)` přístup přes klíč (hash table).
- **Jednoduchá struktura** – žádné komplexní schéma.
- **Žádné JOINy, žádné relace.**
- **Omezené dotazování** – data lze získat **pouze přes klíč** (ne podle hodnoty).
- Vhodné pro **cache, session storage, fronty, čítače**.

### Zástupce: Redis

**Redis** (Remote Dictionary Server) je open-source **in-memory** databáze. Vytvořil ji **Salvatore Sanfilippo (antirez) v roce 2009**, napsaná v jazyce **C**.

#### Základní principy Redis

- **In-memory databáze** – data primárně **v RAM** → extrémně rychlá (řádově **mikrosekundy**).
- Podporuje **bohaté datové struktury** (ne jen prosté páry):
  - **String, List, Set, Sorted Set, Hash, Stream, Bitmap, HyperLogLog**.
- **Single-threaded model** pro zpracování příkazů (event loop); od Redis 6.0 I/O threading pro síťové operace.
- Podporuje **pub/sub** (publish/subscribe) pro real-time messaging.
- Podporuje **Lua scripting** pro atomické operace.
- **TTL (Time To Live)** – možnost automatické **expirace klíčů**.

#### Možnosti distribuce dat

- **Single node** – jedna instance Redis.
- **Master–Replica replikace** – master přijímá zápisy, repliky **asynchronně** replikují data (pro čtení).
- **Redis Sentinel** – monitoring a **automatický failover** při výpadku masteru.
- **Redis Cluster** – **automatický sharding** dat do **16 384 hash slotů**, více masterů + repliky; horizontální škálování.

#### Persistence (trvalé uložení dat)

- **RDB (Redis Database)** – periodické **snapshoty** celé databáze na disk (binární soubor).
- **AOF (Append Only File)** – **loguje každou write operaci**; přesnější, ale pomalejší.
- Doporučená **kombinace obou** přístupů.

#### CAP u Redisu

Redis Cluster se chová spíše jako **CP systém** – při síťovém rozdělení se *minority uzly* po timeoutu stávají nedostupnými. Kvůli **asynchronní replikaci** mezi masterem a replikami však může v krátkém okně dojít ke ztrátě potvrzených zápisů.

#### Vhodné použití

- **Cache** (nejčastější použití – odlehčení databáze a webserverů),
- **Session storage** (webové aplikace, sdílené mezi servery),
- **Realtime statistiky a čítače** (`INCR` / `DECR`),
- **Message broker** (pub/sub),
- **Leaderboardy, žebříčky** (Sorted Set),
- **Fronty úloh** (List jako FIFO/LIFO),
- **Rate limiting** (omezení počtu požadavků za čas).

#### Nevhodné použití

- Velká data **přesahující kapacitu RAM**,
- Složité **relační dotazy** (JOINy),
- Data vyžadující **komplexní vztahy** mezi entitami,
- Dlouhodobé archivní úložiště.

#### Příklady příkazů Redis

**Základní operace se stringy:**

```
SET user:1 "Jan"
GET user:1
DEL user:1
```

**Práce se seznamy (List):**

```
LPUSH fronta "zprava1"
RPOP fronta
LRANGE fronta 0 -1
```

**Práce s množinami (Set):**

```
SADD mnozina "prvek1" "prvek2"
SMEMBERS mnozina
SISMEMBER mnozina "prvek1"
```

**Práce s hashi (Hash):**

```
HSET uzivatel:1 jmeno "Jan" vek 20
HGET uzivatel:1 jmeno
HGETALL uzivatel:1
```

**Sorted Set (žebříček):**

```
ZADD leaderboard 100 "Alice"
ZADD leaderboard 80 "Bob"
ZREVRANGE leaderboard 0 9 WITHSCORES   # top 10
```

**Expirace a čítače:**

```
EXPIRE session:abc 3600
TTL session:abc
INCR pocitadlo
INCRBY pocitadlo 5
```

**Pub/Sub:**

```
SUBSCRIBE channel
PUBLISH channel "zprava"
```

## Sloupcové NoSQL databáze

### Princip

Data jsou ukládána v **široce sloupcovém formátu (wide-column store)**. Optimalizace pro čtení a zápis **velkého množství dat**.

> **Poznámka:** Cassandra je **wide-column store** (data organizovaná do řádků se sloupcovými rodinami), ne klasická **analytická column DB** (jako ClickHouse či Apache Parquet), která ukládá data **po sloupcích** pro analytické operace.

### Základní pojmy

- **Primary Key** = **Partition Key + Clustering Key**
- **Partition Key** – určuje, na **kterém uzlu budou data uložena** (pomocí hash funkce). Stejná partition key = stejný uzel.
- **Clustering Key** – určuje **pořadí řádků v rámci partition**.
- **Organizace dat:** Keyspace → Tabulka → Řádek → Sloupec.
- **Keyspace** – obdoba databáze v RDBMS; definuje **replikační strategii**.

### Zástupce: Apache Cassandra

**Apache Cassandra** je distribuovaná **wide-column** NoSQL databáze. Původně vyvinutá na **Facebooku (2008)**, od r. 2010 top-level **Apache projekt**. Napsaná v **Javě**.

#### Principy Cassandry

**1. Peer-to-peer architektura**

- **Žádný master uzel** – všechny uzly jsou rovnocenné,
- **Žádný single point of failure**.

**2. Distribuce dat**

- **Consistent hashing** – data rozdělená podle hash hodnoty partition key do **token rozsahů**,
- **Replication factor (RF)** – počet kopií každého záznamu (např. RF = 3 znamená 3 kopie),
- **Podpora více datacenter** – replikace napříč geograficky vzdálenými datacentry.

**3. Eventual consistency (nastavitelná)**

Data se synchronizují postupně mezi uzly. **Úroveň konzistence lze nastavit per dotaz:**

- **ONE** – stačí potvrzení od **jednoho** uzlu (nejrychlejší),
- **QUORUM** – **většina** replik musí potvrdit (kompromis),
- **ALL** – **všechny** repliky musí potvrdit (nejpomalejší, nejvyšší konzistence),
- **LOCAL_QUORUM** – QUORUM pouze v rámci lokálního datacentra.

**4. Gossip protokol**

- Uzly si **navzájem vyměňují informace** o stavu clusteru,
- Každý uzel periodicky komunikuje s náhodně vybranými uzly,
- Šíří informace o dostupnosti, verzích dat a topologii.

**5. Write-optimized systém**

- Zápis: **Commit Log (disk, sekvenční)** → **Memtable (RAM)** → **SSTable (disk, immutable)**,
- Zápis je velmi rychlý (append-only operace),
- **Compaction** – periodické slučování SSTables pro optimalizaci čtení a odstranění tombstones.

**6. Query-first design**

- **Schéma se navrhuje podle dotazů**, které budou prováděny (ne podle entit jako v RDBMS),
- **Denormalizace je běžná a žádoucí**.

#### CQL (Cassandra Query Language)

Dotazovací jazyk podobný SQL, ale s **omezeními**:

- **Žádné JOINy**,
- **Žádné poddotazy** (subqueries),
- **WHERE klauzule omezena** na sloupce v primárním klíči (nebo indexované),
- Podpora **kolekcí**: List, Set, Map.

#### CAP u Cassandry

Cassandra je **typicky AP systém** – upřednostňuje dostupnost a toleranci partition. Díky nastavitelné konzistenci (consistency level) lze dosáhnout i silnější konzistence, ale za cenu dostupnosti.

#### Vhodné použití

- **Big Data** aplikace,
- **IoT data, senzorová data**,
- **Logování a metriky**,
- **Časové řady (time series)**,
- **Globálně distribuované aplikace** (multi-datacenter),
- Messaging systémy,
- Katalogy produktů.

#### Nevhodné použití

- Složité dotazy vyžadující **JOIN**,
- Systémy vyžadující **silnou konzistenci** (bankovní transakce),
- Malé aplikace (zbytečně složité nasazení a správa),
- Ad-hoc analytické dotazy.

#### Příklady CQL příkazů

**Vytvoření keyspace a tabulky:**

```sql
CREATE KEYSPACE eshop WITH replication = {
    'class': 'SimpleStrategy',
    'replication_factor': 3
};

USE eshop;

CREATE TABLE produkty (
    id UUID PRIMARY KEY,
    nazev TEXT,
    cena DECIMAL,
    kategorie TEXT
);
```

**Vložení dat:**

```sql
INSERT INTO produkty (id, nazev, cena, kategorie)
VALUES (uuid(), 'Notebook', 25000, 'elektronika');
```

**Dotazování:**

```sql
SELECT * FROM produkty;
SELECT nazev, cena FROM produkty WHERE id = ...;
```

**Tabulka s clustering key:**

```sql
CREATE TABLE objednavky (
    uzivatel_id UUID,
    datum TIMESTAMP,
    produkt TEXT,
    cena DECIMAL,
    PRIMARY KEY (uzivatel_id, datum)
) WITH CLUSTERING ORDER BY (datum DESC);
```

**Úprava a smazání:**

```sql
UPDATE produkty SET cena = 23000 WHERE id = ...;
DELETE FROM produkty WHERE id = ...;
```

## Důležité pojmy

- **Tombstone** – „značka smazání" v Cassandře; data se nemažou okamžitě, ale **označí se tombstone** a odstraní se při compaction. Při příliš mnoha tombstones klesá výkon dotazů.
- **Denormalizace** – data se **ukládají duplicitně** pro výkon čtení; v NoSQL světě je to běžný a žádoucí postup (na rozdíl od RDBMS).
- **Compaction** – proces **slučování SSTables** v Cassandře; odstraňuje tombstones a duplikáty, optimalizuje čtení.
- **Sharding** – horizontální rozdělení dat mezi více serverů.

## Shrnutí

- **NoSQL** = flexibilita + škálování pro distribuované prostředí.
- **CAP teorém** = v distribuovaném systému **nelze mít C + A + P zároveň**.
- **Key-value (Redis)** = extrémní rychlost a jednoduchost; cache, session, fronty.
- **Sloupcové (Cassandra)** = horizontální škálování + big data; IoT, logy, globální aplikace.
