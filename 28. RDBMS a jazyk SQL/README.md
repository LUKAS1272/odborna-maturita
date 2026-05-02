# 28. RDBMS a jazyk SQL

Otázka pokrývá **relační databáze a jazyk SQL, příkazy jazyka SQL, spojování tabulek, operátory, aliasy, souhrnné a skupinové dotazy**.

## Relační databáze (RDBMS) – základy

**RDBMS (Relational Database Management System)** je systém pro **správu dat uspořádaných do tabulek (relací)**, mezi kterými existují definované vztahy.

**Klíčové pojmy:**

- **Tabulka (relace)** – množina **řádků (n-tic, tuples / records)** a **sloupců (atributů)**.
- **Řádek (záznam)** – jedna entita; sada hodnot jednotlivých sloupců.
- **Sloupec (atribut)** – jeden údaj o entitě; má **datový typ** (`INT`, `VARCHAR`, `DATE`).
- **Primární klíč (PK)** – jednoznačný identifikátor řádku v tabulce; nesmí být `NULL`, je unikátní.
- **Cizí klíč (FK)** – odkaz na primární klíč jiné tabulky; udržuje **referenční integritu**.
- **Index** – datová struktura urychlující vyhledávání (typicky **B-strom**).
- **Schéma** – definice struktury databáze (tabulky, sloupce, vztahy).
- **ACID transakce** – Atomicity, Consistency, Isolation, Durability (viz Q30).

**Příklady RDBMS:**

- **Open-source:** MySQL / MariaDB, PostgreSQL, SQLite,
- **Komerční:** Oracle Database, Microsoft SQL Server, IBM Db2,
- **Embedded:** SQLite (mobilní aplikace, prohlížeče).

## Jazyk SQL

**SQL (Structured Query Language)** je **standardizovaný (ISO) deklarativní jazyk 4GL** pro práci s relačními databázemi. Říkáme **CO** chceme, ne **JAK** to získat – to řeší **optimalizátor** databáze.

**Hlavní účel:** manipulace s daty uloženými v tabulkách – výběr, vkládání, aktualizace, mazání.

### Základní příkazy

- **`SELECT`** – výběr dat z databáze,
- **`INSERT`** – vkládání nových dat,
- **`UPDATE`** – aktualizace existujících záznamů,
- **`DELETE`** – odstranění záznamů,
- **`CREATE`** – vytvoření tabulky / indexu / dalšího objektu,
- **`ALTER`** – změna struktury existujícího objektu,
- **`DROP`** – odstranění objektu.

### Klíčové vlastnosti

- **Databázové transakce** – soubory příkazů jako celek (`COMMIT` / `ROLLBACK`),
- **Filtrování a řazení** – `WHERE`, `ORDER BY`,
- **Skupinování a agregace** – `GROUP BY`, `HAVING`, `SUM`, `AVG`, `MIN`, `MAX`, `COUNT`,
- **Pohledy (Views)** – virtuální tabulky definované dotazem,
- **Indexy** – urychlují vyhledávání,
- **Triggery** – uložené procedury spouštěné při události (INSERT/UPDATE/DELETE),
- **Transakční izolace a zámky** – řízení paralelního přístupu.

## Kategorie SQL jazyka

SQL příkazy se dělí do několika kategorií podle účelu.

### DDL – Data Definition Language

**Definice struktury** databázových objektů.

- **`CREATE`** – vytvoření tabulky, indexu, pohledu, sekvence, …,
- **`ALTER`** – modifikace existující struktury,
- **`DROP`** – odstranění objektu.

### DML – Data Manipulation Language

**Manipulace s daty** v tabulkách.

- **`INSERT`** – vložení dat,
- **`UPDATE`** – modifikace dat,
- **`DELETE`** – odstranění dat,
- **`SELECT`** – výběr dat (někdy klasifikováno samostatně jako DQL).

### DCL – Data Control Language

**Řízení přístupu** k datům.

- **`GRANT`** – udělení oprávnění uživateli/skupině,
- **`REVOKE`** – odebrání oprávnění,
- **`ALTER USER`** – změna uživatele (`ALTER USER bob IDENTIFIED BY 'heslo'`),
- **`DROP USER`** – odstranění uživatele.

### TCL – Transaction Control Language

**Řízení transakcí**.

- **`COMMIT`** – potvrzení transakce,
- **`ROLLBACK`** – návrat zpět (i k `SAVEPOINT`),
- **`SAVEPOINT`** – návratový bod uvnitř transakce,
- **`SET TRANSACTION`** – nastavení vlastností transakce (izolační úroveň).

## Příkazy DDL

### Vytvoření tabulky

```sql
CREATE TABLE produkty (
    id          NUMBER       NOT NULL,
    nazev       VARCHAR2(50) PRIMARY KEY,
    cena        NUMBER(10,2) DEFAULT 0,
    kod         CHAR(10)     UNIQUE,
    kategorie_id NUMBER,
    vytvoreno   DATE         DEFAULT SYSDATE,

    CONSTRAINT fk_kategorie
        FOREIGN KEY (kategorie_id)
        REFERENCES kategorie(id),
    CONSTRAINT chk_cena
        CHECK (cena >= 0)
);
```

**Omezení (constraints):**

- **`NOT NULL`** – sloupec musí mít hodnotu,
- **`PRIMARY KEY`** – primární klíč,
- **`UNIQUE`** – jedinečné hodnoty,
- **`FOREIGN KEY ... REFERENCES`** – cizí klíč,
- **`DEFAULT`** – výchozí hodnota,
- **`CHECK`** – validační podmínka.

### Modifikace tabulky

```sql
ALTER TABLE produkty ADD popis VARCHAR2(500);
ALTER TABLE produkty MODIFY cena NUMBER(12,2);
ALTER TABLE produkty RENAME COLUMN nazev TO nazev_produktu;
ALTER TABLE produkty DROP COLUMN popis;
```

### Odstranění tabulky

```sql
DROP TABLE produkty;            -- odstraní tabulku včetně dat
TRUNCATE TABLE produkty;        -- vyprázdní tabulku, zachová strukturu
```

`TRUNCATE` je rychlejší než `DELETE` (neloguje řádky); většinou nelze rollback.

## Příkazy DML

### Vkládání záznamů

```sql
-- Plný výčet sloupců
INSERT INTO produkty (id, nazev, cena)
VALUES (1, 'Notebook', 25000);

-- Bez výčtu (musí odpovídat pořadí sloupců)
INSERT INTO produkty VALUES (2, 'Myš', 500, 'M001', NULL, SYSDATE);

-- Hromadný insert
INSERT INTO produkty (id, nazev, cena) VALUES
    (3, 'Klávesnice', 1200),
    (4, 'Monitor', 8000);

-- Insert ze SELECTu
INSERT INTO produkty_zaloha
SELECT * FROM produkty WHERE cena > 10000;
```

### Modifikace záznamů

```sql
UPDATE produkty
SET cena = cena * 1.21          -- DPH
WHERE kategorie_id = 5;

UPDATE produkty
SET cena = 0, popis = 'výprodej'
WHERE id = 42;
```

**Bez `WHERE` se aktualizují všechny řádky!**

### Odstranění záznamů

```sql
DELETE FROM produkty WHERE id = 100;
DELETE FROM produkty WHERE cena IS NULL;

DELETE FROM produkty;            -- smaže všechny řádky (loguje, lze rollback)
TRUNCATE TABLE produkty;         -- rychlejší alternativa pro vyprázdnění
```

### Výběr dat (`SELECT`)

```sql
SELECT * FROM produkty;
SELECT nazev, cena FROM produkty;
SELECT DISTINCT kategorie_id FROM produkty;       -- unikátní hodnoty
SELECT nazev, cena FROM produkty WHERE cena > 1000;
SELECT nazev, cena FROM produkty
    WHERE cena BETWEEN 1000 AND 5000
    ORDER BY cena DESC;
```

## Operátory

### Logické operátory – AND, OR, NOT

Vyhodnocují se podle pravdivostních tabulek **třístavové logiky** (TRUE / FALSE / NULL).

**AND:**

| P1 | P2 | Výsledek |
|---|---|---|
| 1 | 1 | 1 |
| 1 | 0 | 0 |
| 0 | 0 | 0 |
| 1 | NULL | NULL |
| 0 | NULL | 0 |
| NULL | NULL | NULL |

**OR:**

| P1 | P2 | Výsledek |
|---|---|---|
| 1 | 1 | 1 |
| 1 | 0 | 1 |
| 0 | 0 | 0 |
| 1 | NULL | 1 |
| 0 | NULL | NULL |
| NULL | NULL | NULL |

**Příklad:**

```sql
SELECT nazev, cena FROM produkty
WHERE cena > 1000 AND kategorie_id = 5;

SELECT * FROM zamestnanci
WHERE (oddeleni = 'IT' OR oddeleni = 'HR') AND plat > 30000;

SELECT * FROM produkty WHERE NOT cena < 100;
```

### Porovnávací operátory

| Operátor | Význam |
|---|---|
| `=`, `!=` (`<>`) | rovnost / nerovnost |
| `<`, `>`, `<=`, `>=` | porovnání |
| `BETWEEN a AND b` | rozsah |
| `IN (...)` | hodnota v seznamu |
| `LIKE 'vzor'` | textový vzor (`%` = libovolný počet znaků, `_` = jeden znak) |
| `IS NULL` / `IS NOT NULL` | test na NULL |

```sql
SELECT * FROM zamestnanci WHERE jmeno LIKE 'J%';     -- začínající na J
SELECT * FROM produkty WHERE cena BETWEEN 100 AND 500;
SELECT * FROM produkty WHERE kategorie_id IN (1, 2, 3);
SELECT * FROM produkty WHERE popis IS NULL;
```

### NULL

`NULL` znamená **„neznámá hodnota"**. **Nelze testovat přes `=` ani `!=`** – vždy `IS NULL` / `IS NOT NULL`. Funkce `NVL(x, default)` (Oracle) nebo `COALESCE(x, default)` (SQL standard) nahradí NULL výchozí hodnotou.

```sql
SELECT NVL(prezdivka, 'bez přezdívky') FROM uzivatele;
SELECT COALESCE(telefon, mobil, email) FROM kontakty;   -- první nenull
```

## Aliasy

**Alias** je dočasný název pro sloupec, tabulku nebo vnořený dotaz. **Zlepšuje čitelnost** a v některých případech je **povinný**.

### Alias sloupce

```sql
SELECT nazev AS produkt, cena AS cena_kc
FROM produkty;

SELECT cena * 1.21 AS cena_s_dph FROM produkty;
```

`AS` je volitelné: `SELECT nazev produkt FROM produkty;`.

### Alias tabulky

```sql
SELECT z.jmeno, o.nazev
FROM zamestnanci z
JOIN oddeleni o ON z.oddeleni_id = o.id;
```

### Kdy je alias povinný

- **`UNION`** – sjednocení dvou dotazů musí mít stejné názvy sloupců (jinak default z první tabulky),
- **Při použití aliasu v `GROUP BY`** je nutné použít stejný alias,
- **Self-join** (spojení tabulky samé se sebou):

  ```sql
  SELECT a.id, b.id
  FROM zamestnanci a JOIN zamestnanci b ON a.manager_id = b.id;
  ```

- **Vnořené dotazy (subqueries)** musí mít alias.

## Spojování tabulek (JOINs)

JOINy nejlépe ilustruje **Vennův diagram** dvou množin (tabulek A a B):

```
       A         B            A         B            A         B
      ┌─┐       ┌─┐          ┌─┐       ┌─┐          ┌─┐       ┌─┐
      │ │ ┌───┐ │ │          │ │ ┌───┐ │ │          │ │ ┌───┐ │ │
      │ │ │   │ │ │          │■│ │ ■ │ │ │          │ │ │ ■ │ │■│
      │ │ │ ■ │ │ │          │■│ │ ■ │ │ │          │ │ │ ■ │ │■│
      │ │ │   │ │ │          │■│ │ ■ │ │ │          │ │ │ ■ │ │■│
      └─┘ └───┘ └─┘          └─┘ └───┘ └─┘          └─┘ └───┘ └─┘
       INNER JOIN              LEFT JOIN              RIGHT JOIN
       (průnik)                (vše z A + průnik)     (vše z B + průnik)

       A         B            A         B
      ┌─┐       ┌─┐          ┌─┐       ┌─┐
      │■│ ┌───┐ │■│          │■│ ┌───┐ │■│
      │■│ │ ■ │ │■│          │■│ │   │ │■│
      │■│ │ ■ │ │■│          │■│ │   │ │■│
      │■│ │ ■ │ │■│          │■│ │   │ │■│
      └─┘ └───┘ └─┘          └─┘ └───┘ └─┘
       FULL OUTER JOIN        EXCEPT / MINUS (A − B)
       (sjednocení)
```

### INNER JOIN – vnitřní spojení

Vrací **pouze řádky, kde existuje shoda v obou tabulkách**.

```sql
SELECT z.jmeno, o.nazev
FROM zamestnanci z
INNER JOIN oddeleni o ON z.oddeleni_id = o.id;

-- Alternativní zápis (starý SQL standard)
SELECT z.jmeno, o.nazev
FROM zamestnanci z, oddeleni o
WHERE z.oddeleni_id = o.id;
```

`ON` je vyhledávací podmínka spojení. `WHERE` lze použít navíc pro další filtrování.

### NATURAL JOIN

**Databázový engine se sám rozhodne** podle čeho tabulky spojit – podle **stejně pojmenovaných sloupců**. Riskantní – přidání sloupce může změnit chování.

```sql
SELECT * FROM zamestnanci NATURAL JOIN oddeleni;
```

### CROSS JOIN

**Kartézský součin** – každý záznam z první tabulky se spojí s každým ze druhé. Bez `ON` podmínky.

```sql
SELECT * FROM a CROSS JOIN b;
```

Pokud `a` má 100 řádků a `b` 50, výsledek má 5 000 řádků. Vhodné jen ve specifických případech.

### LEFT (OUTER) JOIN

a) všechny řádky, kde je shoda (jako INNER JOIN),
b) **navíc všechny řádky z levé tabulky, kde není shoda**, sloupce z pravé doplněné `NULL`.

```sql
SELECT z.jmeno, o.nazev
FROM zamestnanci z
LEFT JOIN oddeleni o ON z.oddeleni_id = o.id;
-- Vrátí i zaměstnance bez oddělení
```

### RIGHT (OUTER) JOIN

Symetrický – všechny řádky z pravé tabulky.

```sql
SELECT z.jmeno, o.nazev
FROM zamestnanci z
RIGHT JOIN oddeleni o ON z.oddeleni_id = o.id;
-- Vrátí i oddělení bez zaměstnanců
```

### FULL (OUTER) JOIN

Všechny řádky z **obou** tabulek; chybějící strana doplněná `NULL`.

```sql
SELECT z.jmeno, o.nazev
FROM zamestnanci z
FULL OUTER JOIN oddeleni o ON z.oddeleni_id = o.id;
```

V MySQL `FULL OUTER JOIN` chybí, dá se nasimulovat:

```sql
SELECT * FROM a LEFT JOIN b ON a.id = b.a_id
UNION
SELECT * FROM a RIGHT JOIN b ON a.id = b.a_id;
```

### USING

V Oracle / PostgreSQL alternativní zápis při shodném názvu sloupce:

```sql
SELECT * FROM a JOIN b USING (id);
```

## Množinové operace

```
   A    B           A    B           A    B
  ┌─┐  ┌─┐         ┌─┐  ┌─┐         ┌─┐  ┌─┐
  │■│  │■│         │ │  │ │         │■│  │ │
  │■│  │■│         │ │ ■│ │         │■│  │ │
  │■│  │■│         │ │  │ │         │■│  │ │
  └─┘  └─┘         └─┘  └─┘         └─┘  └─┘
   UNION           INTERSECT         EXCEPT (MINUS)
   (sjednocení)    (průnik)          (rozdíl A − B)
```

### UNION

**Sjednocení** dvou výsledků; **odstraní duplicity**. Sloupce v obou dotazech musí mít stejný **počet a kompatibilní typy**.

```sql
SELECT nazev FROM produkty
UNION
SELECT nazev FROM kategorie;
```

**`UNION ALL`** – ponechá duplicity, rychlejší.

### INTERSECT

**Průnik** – řádky, které jsou v obou výsledcích. Bez duplicit.

```sql
SELECT email FROM zakaznici
INTERSECT
SELECT email FROM newsletter;
```

### EXCEPT (MINUS v Oracle)

**Rozdíl** – řádky z prvního dotazu, **které nejsou** ve druhém.

```sql
SELECT email FROM zakaznici
EXCEPT
SELECT email FROM odhlaseni;
```

## Souhrnné a skupinové dotazy

### Agregační funkce

Operují **nad množinou hodnot** a vrátí **jednu hodnotu**.

| Funkce | Popis | Datový typ |
|---|---|---|
| `COUNT(*)` | počet řádků (i s NULLy) | – |
| `COUNT(sloupec)` | počet ne-NULL hodnot | – |
| `SUM(sloupec)` | součet | čísla |
| `AVG(sloupec)` | průměr | čísla |
| `MIN(sloupec)` | minimum | čísla, datum, řetězec |
| `MAX(sloupec)` | maximum | čísla, datum, řetězec |
| `MEDIAN(sloupec)` | medián | čísla, datum |

```sql
SELECT COUNT(*), AVG(plat), MAX(plat), MIN(plat)
FROM zamestnanci;
```

**Pozor na NULL** – `COUNT(*)` zahrnuje NULL řádky, ostatní agregace **NULL ignorují**:

```sql
-- sloupec poznamka je celý NULL
SELECT SUM(poznamka)   FROM tabulka;   -- NULL
SELECT AVG(poznamka)   FROM tabulka;   -- NULL
SELECT COUNT(poznamka) FROM tabulka;   -- 0
SELECT COUNT(*)        FROM tabulka;   -- počet řádků
```

**Doporučení:** používat `NVL` / `COALESCE` a `DISTINCT` v agregacích.

### GROUP BY – skupinové dotazy

Rozdělí výsledný dataset na **„skupiny"**, mezi kterými lze provádět agregace.

```sql
SELECT kategorie_id, COUNT(*), AVG(cena)
FROM produkty
GROUP BY kategorie_id;
```

**Pravidlo:** ve `SELECT` mohou být **buď sloupce uvedené v `GROUP BY`, nebo agregační funkce**. Jinak chyba.

```sql
-- OK
SELECT kategorie_id, datum, MAX(cena)
FROM produkty GROUP BY kategorie_id, datum;

-- ŠPATNĚ – nazev není v GROUP BY ani v agregaci
SELECT kategorie_id, nazev, MAX(cena)
FROM produkty GROUP BY kategorie_id;
```

### HAVING

**Filtrování výsledků v rámci skupin** (po `GROUP BY`). Liší se od `WHERE`, který filtruje **před** seskupením.

```sql
SELECT kategorie_id, COUNT(*) AS pocet
FROM produkty
GROUP BY kategorie_id
HAVING COUNT(*) > 5;
```

`WHERE` × `HAVING`: `WHERE` filtruje **řádky** před agregací, `HAVING` filtruje **skupiny** po agregaci.

### Logické pořadí vyhodnocení

Generování výsledku dotazu probíhá v krocích:

1. **`FROM`** + `JOIN` – sestavení spojení tabulek dle podmínek,
2. **`WHERE`** – aplikace vyhledávací podmínky na každý řádek,
3. **`GROUP BY`** – rozdělení do skupin,
4. **Agregační funkce** – vyhodnocení pro každou skupinu,
5. **`HAVING`** – filtrování souhrnných řádků,
6. **`SELECT`** – výběr sloupců,
7. **`ORDER BY`** – seřazení výstupu,
8. **`LIMIT` / `OFFSET`** – stránkování (resp. `ROWNUM` v Oracle, `TOP` v MSSQL).

> Konkrétní postup řídí **optimalizátor databáze**, ale logické pořadí výsledku odpovídá výše uvedenému.

## Podmínkové výrazy

### CASE WHEN

```sql
SELECT
    nazev,
    cena,
    CASE
        WHEN cena < 1000          THEN 'levné'
        WHEN cena BETWEEN 1000 AND 10000 THEN 'střední'
        ELSE 'drahé'
    END AS kategorie_ceny
FROM produkty;
```

### Pohledy (Views)

**Virtuální tabulka** definovaná dotazem. Skrývá složitost, omezuje přístup.

```sql
CREATE VIEW levne_produkty AS
SELECT nazev, cena FROM produkty WHERE cena < 1000;

SELECT * FROM levne_produkty;
```

## Indexy

Datová struktura (typicky **B-strom**), která **urychluje vyhledávání**. Cena: pomalejší zápis, místo na disku.

```sql
CREATE INDEX idx_produkty_kategorie ON produkty(kategorie_id);
CREATE UNIQUE INDEX idx_uzivatele_email ON uzivatele(email);
DROP INDEX idx_produkty_kategorie;
```

**Kdy index použít:** sloupce v `WHERE`, `JOIN ON`, `ORDER BY`, vysoká selektivita (málo duplicit).

## Zabezpečení DB serveru – SQL injection

**SQL injection** – technika napadení databázové vrstvy **vsunutím (injection) škodlivého SQL kódu** přes neošetřený vstup.

**Příklad útoku:** uživatel zadá do pole `email` text `' OR '1'='1`. Pokud aplikace skládá dotaz konkatenací:

```sql
SELECT * FROM users WHERE email = '' OR '1'='1';
```

→ podmínka je vždy `TRUE` → vrátí všechny uživatele.

**Možné dopady:** přečtení / smazání / změna dat, eskalace privilegií, dump celé DB, přístup do OS přes UDF.

**Obrana:**

- **Prepared statements / parametrizované dotazy** – primární ochrana,
- Validace a sanitizace vstupů,
- **Princip nejmenších oprávnění** pro DB uživatele aplikace (jen `SELECT` / `INSERT`, žádné `DROP TABLE`),
- ORM s parametrizovanou syntaxí (Hibernate, Eloquent, Entity Framework),
- WAF (Web Application Firewall) jako další vrstva.

```php
// PHP PDO – prepared statement
$stmt = $pdo->prepare("SELECT * FROM users WHERE email = :email");
$stmt->bindParam(':email', $email);
$stmt->execute();
```

## Transakce – ACID

**Transakce** je **soubor SQL příkazů, které se provádějí jako jeden celek**. Buď se **provedou všechny (COMMIT), nebo žádný (ROLLBACK)**.

```sql
BEGIN;
UPDATE ucty SET zustatek = zustatek - 1000 WHERE id = 1;
UPDATE ucty SET zustatek = zustatek + 1000 WHERE id = 2;
COMMIT;     -- nebo ROLLBACK
```

**ACID** vlastnosti:

- **A**tomicity – proběhne celá, nebo vůbec,
- **C**onsistency – DB zůstane v konzistentním stavu,
- **I**solation – transakce se neovlivňují (úrovně izolace: READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE),
- **D**urability – po `COMMIT` přetrvá i po pádu systému.

**`SAVEPOINT`** – návratový bod uvnitř transakce.

```sql
BEGIN;
INSERT INTO objednavky ...;
SAVEPOINT po_objednavce;
INSERT INTO polozky ...;
-- Při chybě:
ROLLBACK TO po_objednavce;   -- vrátí jen druhý insert
COMMIT;
```
