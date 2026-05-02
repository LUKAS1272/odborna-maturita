# 29. PL/SQL – rozšíření SQL

PL/SQL (**Procedural Language / SQL**) je **procedurální rozšíření jazyka SQL** od Oraclu. Umožňuje psát programovou logiku přímo v databázi – cykly, podmínky, proměnné, kurzory, uložené procedury, funkce, triggery a balíčky. Otázka pokrývá **PL/SQL blok, proměnné, zobrazení a správu dat, řízení toku programu, implicitní a explicitní kurzory, uložené procedury, funkce, triggery a PL/SQL balíčky**.

## Úvod – proč PL/SQL

Klasický **SQL je deklarativní** (řekneme co chceme), ale neumí cykly, podmínky ani vlastní proměnné. **PL/SQL** přidává procedurální konstrukce a běží přímo **v databázovém serveru**.

**Hlavní výhody:**

- **Lepší výkon** – kód běží **na serveru**, jedním voláním lze provést sérii dotazů (méně síťových roundtripů),
- **Modularita** – uložené procedury, funkce, balíčky lze opakovaně volat,
- **Bezpečnost** – aplikace volá jen procedury, **nemá přímý přístup k tabulkám**,
- **Integrita** – business logika v DB je vynucená pro všechny klienty (web, mobil, desktop),
- **Triggery** – automatické reakce na změny dat,
- **Centrální správa** – logika je na jednom místě, ne v každé aplikaci zvlášť.

**Implementace v jiných DB:** PostgreSQL **PL/pgSQL**, MS SQL **T-SQL**, MySQL používá vlastní procedurální syntaxi. Princip je podobný, syntaxe se liší.

## PL/SQL blok – základní jednotka

**PL/SQL blok** je základní stavební jednotka. Skládá se ze tří částí:

```plsql
DECLARE
    -- 1. deklarační sekce (volitelná) - proměnné, kurzory, typy, výjimky
    v_jmeno VARCHAR2(50);
    v_pocet NUMBER := 0;
BEGIN
    -- 2. exekuční sekce (povinná) - příkazy, SQL, volání funkcí
    SELECT jmeno INTO v_jmeno FROM zamestnanci WHERE id = 1;
    DBMS_OUTPUT.PUT_LINE('Jméno: ' || v_jmeno);
EXCEPTION
    -- 3. obsluha výjimek (volitelná)
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Žádný záznam nenalezen');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Chyba: ' || SQLERRM);
END;
/
```

**Lomítko `/`** na konci v SQL*Plus / SQL Developer spustí blok.

### Druhy bloků

- **Anonymní blok** – nemá jméno, nelze opakovaně volat (ad-hoc skript).
- **Pojmenovaný blok** = **uložená procedura, funkce, trigger, balíček** – uložen v DB, lze opakovaně volat.

### Vnořené bloky

PL/SQL bloky lze do sebe **vnořovat**. Vnitřní blok má přístup k proměnným vnějšího; vnitřní `EXCEPTION` zachytí jen své chyby (pokud je nezpracuje, propaguje se výš).

## Proměnné a datové typy

### Deklarace proměnné

```plsql
DECLARE
    v_jmeno    VARCHAR2(50);
    v_vek      NUMBER := 25;                -- s inicializací
    v_datum    DATE     DEFAULT SYSDATE;
    c_pi       CONSTANT NUMBER := 3.14159;  -- konstanta
    v_log      BOOLEAN  := FALSE;
BEGIN
    NULL;  -- prázdný blok
END;
```

**Konvence:** prefix `v_` pro proměnné, `c_` pro konstanty, `p_` pro parametry – pomáhá odlišit od názvů sloupců.

### Hlavní datové typy

| Kategorie | Typ | Popis |
|---|---|---|
| Číselné | `NUMBER(p,s)` | desetinné, p = celkem cifer, s = za desetinnou |
| Číselné | `INTEGER`, `PLS_INTEGER` | celá čísla (PLS_INTEGER je rychlejší) |
| Textové | `VARCHAR2(n)` | proměnlivá délka, max. 32767 znaků v PL/SQL |
| Textové | `CHAR(n)` | pevná délka |
| Textové | `CLOB` | velký text (až 4 GB) |
| Datum | `DATE` | datum + čas (sekundová přesnost) |
| Datum | `TIMESTAMP` | přesnější (mikrosekundy) |
| Logické | `BOOLEAN` | TRUE/FALSE/NULL (jen v PL/SQL, ne v SQL) |
| Binární | `BLOB`, `RAW` | binární data |

### `%TYPE` a `%ROWTYPE`

Velmi užitečné odkazy na typ existujícího sloupce nebo celého řádku tabulky.

```plsql
DECLARE
    v_jmeno   zamestnanci.jmeno%TYPE;       -- stejný typ jako sloupec
    v_zam     zamestnanci%ROWTYPE;          -- celý řádek jako záznam
BEGIN
    SELECT * INTO v_zam FROM zamestnanci WHERE id = 1;
    DBMS_OUTPUT.PUT_LINE(v_zam.jmeno);      -- přístup k poli
END;
```

**Výhoda:** pokud změníme datový typ sloupce v DB, kód se automaticky přizpůsobí.

### Vlastní záznamy a kolekce

```plsql
DECLARE
    -- Vlastní záznam
    TYPE t_osoba IS RECORD (
        jmeno VARCHAR2(50),
        vek   NUMBER
    );
    v_osoba t_osoba;

    -- Asociativní pole (PL/SQL table)
    TYPE t_seznam IS TABLE OF NUMBER INDEX BY PLS_INTEGER;
    v_seznam t_seznam;
BEGIN
    v_osoba.jmeno := 'Jan';
    v_seznam(1) := 100;
    v_seznam(2) := 200;
END;
```

## Zobrazení a správa dat v PL/SQL

V PL/SQL bloku můžeme používat **standardní DML příkazy** (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).

### SELECT INTO

Načte **právě jeden řádek** do proměnných.

```plsql
DECLARE
    v_jmeno   VARCHAR2(50);
    v_plat    NUMBER;
BEGIN
    SELECT jmeno, plat
    INTO   v_jmeno, v_plat
    FROM   zamestnanci
    WHERE  id = 42;

    DBMS_OUTPUT.PUT_LINE(v_jmeno || ': ' || v_plat);
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Zaměstnanec neexistuje');
    WHEN TOO_MANY_ROWS THEN
        DBMS_OUTPUT.PUT_LINE('Vrátil víc řádků – nutný kurzor');
END;
```

**Pozor:** `SELECT INTO` musí vrátit **právě 1 řádek**. Pro 0 řádků vyhodí `NO_DATA_FOUND`, pro víc řádků `TOO_MANY_ROWS`. Pro více řádků je nutné použít **kurzor**.

### INSERT, UPDATE, DELETE

Stejné jako v čistém SQL, lze v nich používat PL/SQL proměnné:

```plsql
DECLARE
    v_id NUMBER := 100;
BEGIN
    INSERT INTO zamestnanci (id, jmeno, plat)
    VALUES (v_id, 'Nový', 30000);

    UPDATE zamestnanci SET plat = plat * 1.1 WHERE id = v_id;
    DBMS_OUTPUT.PUT_LINE('Aktualizováno řádků: ' || SQL%ROWCOUNT);

    DELETE FROM zamestnanci WHERE plat < 10000;

    COMMIT;     -- potvrzení transakce
END;
```

### Implicitní atributy SQL kurzoru

Po každém SQL příkazu lze číst:

- **`SQL%ROWCOUNT`** – počet zasažených řádků,
- **`SQL%FOUND`** – TRUE, pokud byl zasažen alespoň jeden řádek,
- **`SQL%NOTFOUND`** – TRUE, pokud nebyl zasažen žádný řádek.

### Výstup pomocí DBMS_OUTPUT

```plsql
BEGIN
    DBMS_OUTPUT.PUT_LINE('Hello world');
END;
```

V SQL*Plus / SQL Developer je nutné nejdřív zapnout `SET SERVEROUTPUT ON`.

## Řízení toku programu

PL/SQL podporuje běžné kontrolní struktury – podmínky, větvení, cykly.

### IF–THEN–ELSIF–ELSE

```plsql
IF v_plat > 50000 THEN
    DBMS_OUTPUT.PUT_LINE('Vysoký plat');
ELSIF v_plat > 30000 THEN
    DBMS_OUTPUT.PUT_LINE('Střední plat');
ELSE
    DBMS_OUTPUT.PUT_LINE('Nízký plat');
END IF;
```

### CASE

**Jednoduchý CASE:**

```plsql
CASE v_kategorie
    WHEN 'A' THEN v_sleva := 0.10;
    WHEN 'B' THEN v_sleva := 0.05;
    ELSE         v_sleva := 0;
END CASE;
```

**Hledaný CASE (s podmínkami):**

```plsql
v_kategorie := CASE
    WHEN v_plat > 50000 THEN 'A'
    WHEN v_plat > 30000 THEN 'B'
    ELSE 'C'
END;
```

### Cykly

#### Základní LOOP

Nekonečný cyklus, ukončen `EXIT`.

```plsql
DECLARE
    v_i NUMBER := 1;
BEGIN
    LOOP
        EXIT WHEN v_i > 5;
        DBMS_OUTPUT.PUT_LINE(v_i);
        v_i := v_i + 1;
    END LOOP;
END;
```

#### WHILE LOOP

```plsql
DECLARE
    v_i NUMBER := 1;
BEGIN
    WHILE v_i <= 5 LOOP
        DBMS_OUTPUT.PUT_LINE(v_i);
        v_i := v_i + 1;
    END LOOP;
END;
```

#### FOR LOOP

```plsql
BEGIN
    FOR i IN 1..5 LOOP
        DBMS_OUTPUT.PUT_LINE(i);
    END LOOP;

    -- Reverzní
    FOR i IN REVERSE 1..5 LOOP
        DBMS_OUTPUT.PUT_LINE(i);
    END LOOP;
END;
```

Proměnná `i` se **automaticky deklaruje** a má rozsah pouze v rámci cyklu.

#### Cursor FOR LOOP

Iterace přes výsledky kurzoru – PL/SQL automaticky **otevře, načte, zavře** kurzor:

```plsql
BEGIN
    FOR rec IN (SELECT id, jmeno FROM zamestnanci) LOOP
        DBMS_OUTPUT.PUT_LINE(rec.id || ': ' || rec.jmeno);
    END LOOP;
END;
```

### EXIT, CONTINUE

```plsql
FOR i IN 1..10 LOOP
    IF i = 5 THEN EXIT;     END IF;   -- ukončí cyklus
    IF MOD(i, 2) = 0 THEN CONTINUE; END IF;  -- přeskočí iteraci
    DBMS_OUTPUT.PUT_LINE(i);
END LOOP;
```

## Kurzory (cursors)

**Kurzor** je **ukazatel na množinu řádků** vrácenou SQL dotazem. Umožňuje **postupně procházet výsledky** řádek po řádku, což `SELECT INTO` neumí (ten zvládne jen 1 řádek).

### Implicitní kurzor

**Vytvoří se automaticky** pro každý SQL příkaz v PL/SQL bloku (SELECT INTO, INSERT, UPDATE, DELETE). Programátor s ním nepřímo pracuje přes atributy `SQL%ROWCOUNT`, `SQL%FOUND`, `SQL%NOTFOUND`.

```plsql
BEGIN
    UPDATE zamestnanci SET plat = plat * 1.05 WHERE oddeleni = 'IT';

    IF SQL%FOUND THEN
        DBMS_OUTPUT.PUT_LINE('Aktualizováno: ' || SQL%ROWCOUNT || ' řádků');
    ELSE
        DBMS_OUTPUT.PUT_LINE('Nic se nezměnilo');
    END IF;
END;
```

### Explicitní kurzor

**Programátor ho deklaruje a ručně řídí** otevření, čtení a zavření. Použití pro **iteraci přes množinu řádků**.

**Životní cyklus:**

1. **DECLARE** – pojmenovaný kurzor s SQL dotazem,
2. **OPEN** – otevře kurzor (vykoná dotaz),
3. **FETCH** – načte další řádek do proměnných,
4. **CLOSE** – uvolní zdroje.

```plsql
DECLARE
    CURSOR c_zamestnanci IS
        SELECT id, jmeno, plat FROM zamestnanci WHERE oddeleni = 'IT';

    v_id    zamestnanci.id%TYPE;
    v_jmeno zamestnanci.jmeno%TYPE;
    v_plat  zamestnanci.plat%TYPE;
BEGIN
    OPEN c_zamestnanci;
    LOOP
        FETCH c_zamestnanci INTO v_id, v_jmeno, v_plat;
        EXIT WHEN c_zamestnanci%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(v_id || ': ' || v_jmeno || ' - ' || v_plat);
    END LOOP;
    CLOSE c_zamestnanci;
END;
```

### Atributy explicitního kurzoru

- **`%FOUND`** – TRUE, pokud poslední FETCH vrátil řádek,
- **`%NOTFOUND`** – TRUE, pokud poslední FETCH **nenašel** další řádek (typicky podmínka pro `EXIT`),
- **`%ROWCOUNT`** – počet dosud načtených řádků,
- **`%ISOPEN`** – TRUE, pokud je kurzor otevřený.

### Parametrický kurzor

```plsql
DECLARE
    CURSOR c_zam(p_oddeleni VARCHAR2) IS
        SELECT id, jmeno FROM zamestnanci WHERE oddeleni = p_oddeleni;
BEGIN
    FOR rec IN c_zam('IT') LOOP
        DBMS_OUTPUT.PUT_LINE(rec.jmeno);
    END LOOP;
END;
```

### Cursor FOR LOOP – nejjednodušší

Implicitně otevře, načítá a zavírá kurzor:

```plsql
BEGIN
    FOR rec IN (SELECT id, jmeno FROM zamestnanci) LOOP
        DBMS_OUTPUT.PUT_LINE(rec.id || ': ' || rec.jmeno);
    END LOOP;
END;
```

**Doporučená syntaxe** – kratší, přehlednější, méně chyb (zapomenuté CLOSE).

### Implicitní × explicitní – srovnání

| Aspekt | Implicitní | Explicitní |
|---|---|---|
| Vytvoření | automaticky pro každý SQL | DECLARE programátorem |
| Řízení | žádné (atributy `SQL%`) | OPEN, FETCH, CLOSE |
| Vrátí | jen 1 řádek (jinak chyba) | libovolný počet |
| Použití | jednoduchý DML | iterace přes množinu řádků |
| Atributy | `SQL%FOUND`, `SQL%ROWCOUNT` | `kurzor%FOUND`, `kurzor%ROWCOUNT` |

## Uložené procedury (Stored Procedures)

**Uložená procedura** je **pojmenovaný PL/SQL blok uložený v databázi**, který lze opakovaně volat. Nemá návratovou hodnotu (ale může mít OUT parametry).

### Syntaxe

```plsql
CREATE OR REPLACE PROCEDURE zvys_plat(
    p_id      IN  NUMBER,
    p_procent IN  NUMBER DEFAULT 5,
    p_novy    OUT NUMBER
) AS
BEGIN
    UPDATE zamestnanci
    SET    plat = plat * (1 + p_procent / 100)
    WHERE  id = p_id
    RETURNING plat INTO p_novy;

    IF SQL%NOTFOUND THEN
        RAISE_APPLICATION_ERROR(-20001, 'Zaměstnanec nenalezen');
    END IF;

    COMMIT;
END;
/
```

### Volání procedury

```plsql
DECLARE
    v_novy_plat NUMBER;
BEGIN
    zvys_plat(p_id => 42, p_procent => 10, p_novy => v_novy_plat);
    DBMS_OUTPUT.PUT_LINE('Nový plat: ' || v_novy_plat);
END;
/

-- nebo pojmenované volání
EXEC zvys_plat(42, 10, :v_out);
```

### Typy parametrů

- **`IN`** – vstupní (default), nelze měnit uvnitř,
- **`OUT`** – výstupní, lze nastavit uvnitř, hodnota se předá ven,
- **`IN OUT`** – obojí.

### Výhody uložených procedur

- **Výkon** – kód běží na DB serveru (méně síťových roundtripů),
- **Bezpečnost** – aplikace volá jen procedury, nepotřebuje práva na tabulky,
- **Centralizace** – jedna kopie business logiky pro všechny klienty,
- **Modularita** – znovupoužitelnost, pojmenované volání.

## Funkce (Functions)

**Funkce** je obdoba procedury, ale **vrací hodnotu** (`RETURN`). Lze ji volat z **SQL dotazu** (na rozdíl od procedury).

### Syntaxe

```plsql
CREATE OR REPLACE FUNCTION dph(
    p_cena   IN NUMBER,
    p_sazba  IN NUMBER DEFAULT 21
) RETURN NUMBER
AS
BEGIN
    RETURN p_cena * (1 + p_sazba / 100);
END;
/
```

### Volání funkce

```plsql
-- Z PL/SQL bloku
DECLARE
    v_celkem NUMBER;
BEGIN
    v_celkem := dph(100, 21);              -- 121
    DBMS_OUTPUT.PUT_LINE(v_celkem);
END;

-- Přímo v SQL dotazu
SELECT nazev, cena, dph(cena, 21) AS s_dph FROM produkty;
```

### Procedura × funkce – kdy co použít

| Aspekt | Procedura | Funkce |
|---|---|---|
| Návratová hodnota | nemá (jen OUT parametry) | povinné `RETURN` |
| Volání | `EXEC procedure(...)` | jako výraz, v SQL i PL/SQL |
| Použití v SQL | nelze | ano (např. ve `SELECT`) |
| DML uvnitř | obvykle ano | omezeně (deterministické funkce) |
| Účel | provádí akci | vrací hodnotu |

## Triggery (spouště)

**Trigger** je **uložená procedura, která se automaticky spouští v reakci na událost** – INSERT, UPDATE, DELETE na tabulce. Slouží pro vynucení integrity, audit, automatické výpočty.

### Syntaxe

```plsql
CREATE OR REPLACE TRIGGER trg_audit_zam
BEFORE UPDATE OF plat ON zamestnanci
FOR EACH ROW
WHEN (NEW.plat <> OLD.plat)
BEGIN
    INSERT INTO audit_plat (zam_id, stary_plat, novy_plat, kdo, kdy)
    VALUES (:OLD.id, :OLD.plat, :NEW.plat, USER, SYSDATE);
END;
/
```

### Komponenty triggeru

- **Časování:** `BEFORE` (před akcí), `AFTER` (po akci), `INSTEAD OF` (jen na pohledech – místo akce).
- **Událost:** `INSERT`, `UPDATE`, `DELETE`, případně `UPDATE OF sloupec`.
- **Tabulka:** `ON tabulka`.
- **Úroveň:**
  - **`FOR EACH ROW`** (řádkový) – spustí se pro každý zasažený řádek; má přístup k `:OLD` a `:NEW`.
  - **Statement-level** (default) – spustí se jednou pro celý příkaz.
- **`WHEN`** – volitelná podmínka.

### `:OLD` a `:NEW`

V row-level triggeru se používají k přístupu k hodnotám:

- **`:OLD.sloupec`** – hodnota **před** změnou (UPDATE / DELETE),
- **`:NEW.sloupec`** – hodnota **po** změně (INSERT / UPDATE),
- INSERT: `:OLD` je NULL,
- DELETE: `:NEW` je NULL.

### Příklady použití triggerů

- **Audit log** – každá změna se zaznamená do tabulky `audit_*`,
- **Automatické vyplnění** – `created_at`, `updated_at`, `created_by`,
- **Validace** – kontrola business pravidla (např. `plat > 0`),
- **Synchronizace** – udržování derivovaných hodnot (např. cache součtů),
- **Vynucení integrity** – složité kontroly, které nelze vyjádřit `CHECK` constraintem.

### Pozor na triggery

- **Skryté chování** – lidé čekají, že INSERT je jen INSERT, ale trigger může udělat víc → debugování je obtížné.
- **Výkon** – pro každý zasažený řádek se trigger spouští,
- **Mutating table error** – řádkový trigger nemůže číst z tabulky, na které je definován (Oracle restrikce).

### Zákaz / povolení / smazání triggeru

```plsql
ALTER TRIGGER trg_audit_zam DISABLE;
ALTER TRIGGER trg_audit_zam ENABLE;
DROP   TRIGGER trg_audit_zam;
```

## PL/SQL balíčky (Packages)

**Balíček** je **kontejner sdružující související procedury, funkce, kurzory, typy a proměnné** do jednoho logického celku. Hlavní mechanismus pro **modularizaci kódu v Oracle DB**.

Skládá se ze **dvou částí**:

### Specifikace (header)

**Veřejné rozhraní** – co balíček nabízí navenek. Bez implementací.

```plsql
CREATE OR REPLACE PACKAGE plat_paket AS
    -- Konstanty
    c_min_plat CONSTANT NUMBER := 12000;

    -- Typy
    TYPE t_zam_seznam IS TABLE OF zamestnanci.id%TYPE;

    -- Procedury / funkce
    PROCEDURE zvys_plat(p_id NUMBER, p_procent NUMBER);
    FUNCTION  prumerny_plat(p_oddeleni VARCHAR2) RETURN NUMBER;
    FUNCTION  je_dostatecny(p_plat NUMBER) RETURN BOOLEAN;
END plat_paket;
/
```

### Tělo (body)

**Implementace** – soukromé pomocné procedury / funkce + kód těch veřejných.

```plsql
CREATE OR REPLACE PACKAGE BODY plat_paket AS

    -- Soukromá pomocná funkce (není ve specifikaci)
    FUNCTION nasobicProInflaci RETURN NUMBER IS
    BEGIN
        RETURN 1.05;
    END;

    -- Implementace veřejné procedury
    PROCEDURE zvys_plat(p_id NUMBER, p_procent NUMBER) IS
    BEGIN
        UPDATE zamestnanci
        SET    plat = plat * (1 + p_procent / 100) * nasobicProInflaci
        WHERE  id = p_id;
    END;

    -- Implementace veřejné funkce
    FUNCTION prumerny_plat(p_oddeleni VARCHAR2) RETURN NUMBER IS
        v_avg NUMBER;
    BEGIN
        SELECT AVG(plat) INTO v_avg
        FROM   zamestnanci
        WHERE  oddeleni = p_oddeleni;
        RETURN v_avg;
    END;

    FUNCTION je_dostatecny(p_plat NUMBER) RETURN BOOLEAN IS
    BEGIN
        RETURN p_plat >= c_min_plat;
    END;

END plat_paket;
/
```

### Volání z balíčku

```plsql
DECLARE
    v_avg NUMBER;
BEGIN
    plat_paket.zvys_plat(42, 10);
    v_avg := plat_paket.prumerny_plat('IT');
    DBMS_OUTPUT.PUT_LINE('Průměr IT: ' || v_avg);

    IF plat_paket.je_dostatecny(15000) THEN
        DBMS_OUTPUT.PUT_LINE('OK');
    END IF;
END;
```

### Výhody balíčků

- **Logické seskupení** souvisejících procedur / funkcí,
- **Veřejné × soukromé** rozhraní (encapsulation),
- **Lepší výkon** – při prvním volání se balíček načte celý do paměti session,
- **Odstranění závislostí** – změna těla nevyžaduje rekompilaci klientů, pokud se nemění specifikace,
- **Trvalý stav v rámci session** – proměnné v balíčku si drží hodnotu mezi voláními (alternativa k DB tabulkám pro dočasná data).

## Obsluha výjimek (Exception Handling)

PL/SQL používá **strukturované zpracování chyb** v `EXCEPTION` sekci.

### Předdefinované výjimky

| Výjimka | Význam |
|---|---|
| `NO_DATA_FOUND` | SELECT INTO nenašel řádek |
| `TOO_MANY_ROWS` | SELECT INTO vrátil více řádků |
| `DUP_VAL_ON_INDEX` | porušen unique constraint |
| `ZERO_DIVIDE` | dělení nulou |
| `VALUE_ERROR` | konverzní chyba, přetečení |
| `INVALID_NUMBER` | neplatná konverze textu na číslo |
| `OTHERS` | univerzální záchyt všech ostatních chyb |

### Vlastní výjimky

```plsql
DECLARE
    e_neplatny_vek EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_neplatny_vek, -20001);
    v_vek NUMBER := -5;
BEGIN
    IF v_vek < 0 THEN
        RAISE e_neplatny_vek;
    END IF;
EXCEPTION
    WHEN e_neplatny_vek THEN
        DBMS_OUTPUT.PUT_LINE('Neplatný věk!');
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Chyba: ' || SQLCODE || ' / ' || SQLERRM);
END;
```

### `RAISE_APPLICATION_ERROR`

Vyhodí výjimku s vlastním číslem (–20000 až –20999) a textem, kterou aplikace dostane:

```plsql
IF v_plat < 0 THEN
    RAISE_APPLICATION_ERROR(-20002, 'Plat musí být nezáporný');
END IF;
```

## Slovník metadata – kde co najít

Oracle ukládá informace o všech objektech v **datovém slovníku**:

```sql
SELECT * FROM user_objects WHERE object_type = 'PROCEDURE';
SELECT * FROM user_source  WHERE name = 'ZVYS_PLAT';   -- zdrojový kód
SELECT * FROM user_triggers;
SELECT * FROM user_dependencies;
```

## Souhrnné srovnání PL/SQL prvků

| Prvek | Vrací hodnotu | Volá se z SQL | Spouští se | Modulární |
|---|---|---|---|---|
| **Procedura** | NE (jen OUT) | NE | manuálně | ano |
| **Funkce** | ANO | ANO | manuálně | ano |
| **Trigger** | NE | – | **automaticky** při události | ne |
| **Anonymní blok** | – | – | manuálně | ne (jednorázový) |
| **Balíček** | – | – | – | **agreguje výše uvedené** |
