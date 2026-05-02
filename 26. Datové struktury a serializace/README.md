# 26. Datové struktury a serializace

Otázka pokrývá **základní datové typy a jejich reprezentaci v paměti, referenční datové typy, předávání proměnných odkazem a hodnotou, datové typy a struktury, generické kolekce a serializaci / deserializaci dat**.

## Základní datové typy a reprezentace v paměti

**Datový typ** určuje, **jak je hodnota interpretována a kolik místa zabírá v paměti**. Každá proměnná má v typovaném jazyce (Java, C#) přesně daný typ.

### Celá čísla

| Typ (Java) | Velikost | Rozsah |
|---|---|---|
| `byte` | 8 bit (1 B) | −128 až 127 |
| `short` | 16 bit | −32 768 až 32 767 |
| `int` | 32 bit | ≈ ±2,1 mld |
| `long` | 64 bit | ≈ ±9,2 × 10¹⁸ |

**Signed × unsigned:**

- **Unsigned** – jen kladná čísla, plný rozsah `0` až `2ⁿ − 1`.
- **Signed** – kladná i záporná, **první bit jako znaménko** (0 = +, 1 = −). Rozsah `−2ⁿ⁻¹` až `2ⁿ⁻¹ − 1`.
- **Dvojkový doplněk (two's complement)** – standardní reprezentace záporných čísel: bity invertujeme a přičteme 1. Důvod: `−x + x = 0` přirozeně.

**Příklad – signed byte:**

```
00000000 = 0
01111111 = 127       (max)
10000000 = -128      (min – pomocí dvojkového doplňku)
11111111 = -1
```

### Desetinná čísla (floating-point)

Reprezentace podle **IEEE 754**. Číslo se ukládá ve 3 částech: **znaménko (S) + exponent (E) + mantisa (M)**.

| Typ | Velikost | Sign | Exp | Mantisa |
|---|---|---|---|---|
| `float` | 32 bit | 1 | 8 | 23 |
| `double` | 64 bit | 1 | 11 | 52 |

```
4.206923 × 10⁴ = 42069.23
↑       ↑        ↑
S=0     M        E=4   (zjednodušeno – ve skutečnosti binárně)
```

**Floating point čísla jsou nepřesná!**

- `0.1 + 0.2` ≠ `0.3`, ale `0.30000000000000004`,
- `float == float` často `false` – porovnává se s **tolerancí** (`Math.abs(a - b) < 0.0001`),
- Pro **finanční výpočty** se používají typy s pevnou desetinnou čárkou (`BigDecimal` v Javě, `DECIMAL` v SQL, `Decimal` v C#).

### Znaky

- **`char`** – jeden znak. V Javě 16 bit (UTF-16), v C 8 bit.
- **Kódování:** ASCII (7 bit, anglická abeceda), Latin-1 (8 bit), UTF-8 / UTF-16 (Unicode – všechny jazyky světa).

### Logické hodnoty

- **`bool` / `boolean`** – `true` / `false`. Teoreticky 1 bit, ale typicky **1 bajt** kvůli zarovnání paměti.

### Datum a čas

- **`Date`, `LocalDate`, `LocalDateTime`, `Instant`** – kalendářní datum a čas. Vnitřně typicky jako **počet sekund/milisekund od 1. 1. 1970** (Unix epoch).

## Stack a Heap – uložení dat v paměti

Programy mají dvě hlavní oblasti pro data: **zásobník (stack) a halda (heap)**.

### Stack (zásobník)

- **Lokální proměnné a parametry funkcí**, návratové adresy.
- Pracuje **LIFO** (Last In, First Out) – zásobník volání (call stack).
- **Rychlý** přístup, omezená velikost (typicky ~1 MB / vlákno).
- Ukládá **jednoduché typy** (int, bool, char, double) a **odkazy (pointery) na heap**.
- Proměnné ve stacku se **při předání kopírují**.

### Heap (halda)

- **Dynamicky alokované objekty** a velká data.
- Pomalejší přístup, **velikost dle RAM** (gigabajty).
- Ukládají se sem **objekty, pole, instance tříd** – vše co je v Javě/C# vytvořené přes `new`.
- Proměnné v heapu se **při předání kopírují jen pointer**, ne celé objekty.

```
┌─────────── STACK ───────────┐    ┌──── HEAP ────┐
│ int x = 42        (hodnota) │    │              │
│ Auto a    ────────────────────────→ Auto{       │
│                            │    │   znacka,    │
│ Auto b    ────────────────────────→ rychlost   │
│                            │    │ }            │
└─────────────────────────────┘    └──────────────┘
       ↑                                    ↑
  primitiv. typy                  objekty (referenční typy)
  + pointery
```

## Hodnotové × referenční datové typy

### Hodnotové typy (value types)

- **Uloženy přímo v paměti** (na stacku nebo uvnitř objektu).
- **Při přiřazení nebo předání se kopírují celá hodnota.**
- Změna v jedné kopii **se neprojeví v druhé**.
- Příklady v Javě: **primitivní typy** (int, double, bool, char), v C# i `struct`.

```java
int a = 5;
int b = a;     // b je kopie hodnoty 5
b = 10;        // a je stále 5
```

### Referenční typy (reference types)

- **Hodnotou je odkaz (reference, pointer) na objekt v haldě.**
- **Při přiřazení se kopíruje jen odkaz**, ne objekt.
- Změna přes jeden odkaz **se projeví všude**, kde je stejný odkaz.
- Příklady v Javě: **objekty** (instance tříd), pole, `String`, kolekce.

```java
int[] poleA = {1, 2, 3};
int[] poleB = poleA;     // poleB je odkaz na stejné pole
poleB[0] = 99;           // změna se projeví i v poleA
System.out.println(poleA[0]);  // 99
```

**Pointery v C/C++:** `int* ptr = &x;` – proměnná držící adresu jiné proměnné. V Javě/C# pointery neexistují přímo, ale referenční typy se chovají podobně.

## Předávání proměnných hodnotou × odkazem

Když voláme funkci s argumentem, parametr může být předán dvěma způsoby:

### Předání hodnotou (pass by value)

- Funkce dostane **kopii** hodnoty,
- **Změna parametru uvnitř funkce neovlivní volající**,
- V Javě je takto vždy předáván **každý argument** (i odkazy na objekty – ale to je odkaz pass-by-value).

```java
void zvys(int x) {
    x = x + 1;
}

int n = 5;
zvys(n);
System.out.println(n);   // 5  (kopie x se zahodila)
```

### Předání odkazem (pass by reference)

- Funkce dostane **odkaz** na proměnnou v paměti volajícího,
- **Změna parametru se projeví venku**,
- V C/C++ explicitně přes `&` nebo `*`, v C# přes `ref` / `out` klíčové slovo.

```csharp
void Zvys(ref int x) {
    x = x + 1;
}

int n = 5;
Zvys(ref n);
Console.WriteLine(n);   // 6
```

### Java: pass-by-value, ale s odkazy

V Javě je **vše předáváno hodnotou**, ale u objektů je **hodnota = odkaz**. Funkce dostane kopii odkazu, ale **odkazuje na stejný objekt**, takže změny **stavu objektu** se projeví venku. **Změna samotného odkazu** uvnitř funkce ale ne.

```java
void zmen(int[] pole) {
    pole[0] = 99;        // ZMĚNÍ – stejné pole
    pole = new int[]{1}; // NEZMĚNÍ – jen lokální odkaz
}

int[] p = {0, 0, 0};
zmen(p);
System.out.println(p[0]);   // 99
System.out.println(p.length);  // 3 (nový pole se zahodilo)
```

## Přetypování (casting)

**Konverze datových typů.** Většina jazyků povoluje **implicitní přetypování**, pokud nedojde ke ztrátě dat (např. `int → double`).

- **Implicitní (rozšiřující)** – bez explicitního zápisu, např. `int → long → double`,
- **Explicitní (zužující)** – nutná pomocí operátoru, riziko ztráty:

```java
int i = 10;
double d = i;          // implicitně OK (int → double)

double d2 = 3.7;
int i2 = (int) d2;     // explicitně, ztráta desetinné části → 3

String s = "42";
int parsed = Integer.parseInt(s);   // konverze ze stringu
```

V C# se používá `(typ)` nebo `as` (vrátí null místo výjimky pokud nejde).

## Silně × slabě typované jazyky

- **Silně typované** – striktně **kontrolují typy** při překladu i běhu, vyžadují **explicitní konverze**. Java, C#, C++, Rust, TypeScript.
- **Slabě typované** – povolují **implicitní převody i mezi nesouvisejícími typy** (`"5" + 3` v JS = `"53"`). JavaScript, PHP (klasicky), C v některých případech.

## Statické × dynamické typování

- **Statické typování** – typ proměnné se určí při překladu a **nelze ho změnit**. Java, C#, C++, Go, Rust, TypeScript.
- **Dynamické typování** – typ se určuje **až za běhu** podle přiřazené hodnoty. Python, JavaScript, Ruby, PHP.

## Garbage Collection (správa paměti)

**GC** automaticky **detekuje a uvolňuje nepoužívanou paměť** v haldě. Programátor nemusí ručně volat `free()` jako v C.

**Jazyky s GC:** Java, C#, Python, JavaScript, Go, Kotlin, Swift (ARC).

**Jazyky bez GC (manuální správa):** C (`malloc` / `free`), C++ (`new` / `delete`), **Rust** (compile-time ownership/borrowing).

**Princip GC (mark-and-sweep):**

1. **Mark:** projde graf všech objektů dosažitelných z root setu (lokální proměnné, statické pole),
2. **Sweep:** uvolní vše ostatní.

**Generační GC** (Java, .NET) – objekty se dělí na **young generation** (nově vytvořené, často umírají) a **old generation** (přežily víc cyklů). Mladá se sbírá častěji.

## Datové struktury

**Statické struktury** mají **pevnou velikost** určenou při vytvoření. **Dynamické** rostou a zmenšují se za běhu.

### Statické

- **Pole (array)** – pevná velikost, prvky stejného typu uložené souvisle. Přístup `O(1)`.

### Dynamické

- **List / dynamické pole** – `ArrayList` v Javě, `List<T>` v C#, `list` v Pythonu.
- **Spojový seznam (Linked List)** – uzly s odkazem na další (case singly), nebo na předchozí i další (doubly).
- **Zásobník (Stack)** – LIFO; `push`, `pop`, `peek`.
- **Fronta (Queue)** – FIFO; `enqueue`, `dequeue`.
- **Mapa / slovník** – klíč → hodnota; `HashMap`, `Dictionary`, `dict`. `O(1)` průměr.
- **Množina (Set)** – unikátní prvky bez pořadí; `HashSet`.
- **Strom, BST, Heap** – hierarchické struktury.

## Generické kolekce

**Generika (generics)** umožňují **psát kód pracující s libovolným typem**, který se konkretizuje až při použití. Zvyšují **flexibilitu, znovupoužitelnost a typovou bezpečnost**.

### Bez generik (před Java 5)

```java
List list = new ArrayList();
list.add("Ahoj");
String s = (String) list.get(0);   // nutné explicitní přetypování
list.add(42);                       // špatně – list přijme cokoli
```

### S generiky (typový parametr)

```java
List<String> list = new ArrayList<>();
list.add("Ahoj");
String s = list.get(0);            // bez castu
list.add(42);                       // KOMPILAČNÍ CHYBA
```

### Generická třída

```java
public class Krabice<T> {
    private T obsah;
    public void uloz(T item) { obsah = item; }
    public T vyber() { return obsah; }
}

Krabice<Integer> k = new Krabice<>();
k.uloz(42);
int x = k.vyber();
```

### Omezení typových parametrů

```java
public class Trida<T extends IComparable> {  // T musí implementovat IComparable
    public T najdiVetsi(T a, T b) {
        return a.compareTo(b) > 0 ? a : b;
    }
}
```

C# používá `where T : IComparable`, Java `<T extends IComparable>`.

### Hlavní generické kolekce v Javě

| Kolekce | Popis |
|---|---|
| `List<T>` (`ArrayList<T>`, `LinkedList<T>`) | seznam s pořadím |
| `Set<T>` (`HashSet<T>`, `TreeSet<T>`) | unikátní prvky |
| `Map<K, V>` (`HashMap`, `TreeMap`) | klíč → hodnota |
| `Queue<T>` (`LinkedList`, `PriorityQueue`) | fronta |
| `Stack<T>` | zásobník |

## Serializace a deserializace dat

**Serializace** = převod **objektu (v paměti) na lineární sekvenci bajtů nebo textu**, aby se dal **uložit nebo přenést**.

**Deserializace** = opačný proces – **rekonstrukce objektu** z dat.

**Důvody:**

- **Uložení do souboru** (uložené hry, konfigurace),
- **Přenos po síti** (REST API, RPC, sockety),
- **Cachování v Redisu / databázi**,
- **Komunikace mezi procesy** (IPC, message queue),
- **Migrace dat** mezi systémy.

### Textové formáty

#### JSON (JavaScript Object Notation)

**Nejpoužívanější** dnes. Lehký, čitelný, podporovaný všemi jazyky.

```json
{
  "jmeno": "Jan",
  "vek": 20,
  "adresa": {
    "mesto": "Praha",
    "psc": "11000"
  },
  "predmety": ["matematika", "fyzika"]
}
```

**Java (Jackson):**

```java
ObjectMapper mapper = new ObjectMapper();
String json = mapper.writeValueAsString(osoba);   // serializace
Osoba o = mapper.readValue(json, Osoba.class);    // deserializace
```

**C# (System.Text.Json):**

```csharp
string json = JsonSerializer.Serialize(osoba);
Osoba o = JsonSerializer.Deserialize<Osoba>(json);
```

**Python:**

```python
import json
s = json.dumps(osoba)        # serializace na string
o = json.loads(s)            # deserializace zpět
```

#### XML

**Strukturovaný, samopopisný**, podporuje schémata (XSD). Verbose – víc znaků pro stejná data než JSON. Použití: SOAP webové služby, konfigurace, dokumenty.

```xml
<osoba>
    <jmeno>Jan</jmeno>
    <vek>20</vek>
    <adresa>
        <mesto>Praha</mesto>
    </adresa>
</osoba>
```

#### YAML

**Lidsky čitelný**, hojně používaný pro konfigurace (Docker Compose, Kubernetes, GitHub Actions, Ansible).

```yaml
osoba:
  jmeno: Jan
  vek: 20
  predmety:
    - matematika
    - fyzika
```

#### CSV

Tabulková data – řádek = záznam, sloupce oddělené čárkou.

```csv
jmeno,vek,mesto
Jan,20,Praha
Petr,22,Brno
```

### Binární formáty

Méně čitelné, ale **kompaktnější a rychlejší** než textové. Vhodné pro výkon-kritickou komunikaci.

- **Protocol Buffers (Protobuf)** – Google; schéma `.proto`, generátor kódu pro mnoho jazyků,
- **MessagePack** – „binární JSON",
- **Apache Avro** – schéma + data; populární v big data,
- **BSON** – binární JSON s rozšířenými typy (MongoDB),
- **Thrift** (Facebook), **FlatBuffers** (Google – zero-copy).

### Java serializace (`Serializable`)

Vestavěná binární serializace v Javě – třída implementuje rozhraní `Serializable`.

```java
class Osoba implements Serializable {
    private String jmeno;
    private int vek;
}

// Serializace do souboru
ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("osoba.bin"));
oos.writeObject(new Osoba("Jan", 20));

// Deserializace
ObjectInputStream ois = new ObjectInputStream(new FileInputStream("osoba.bin"));
Osoba o = (Osoba) ois.readObject();
```

**Pole `transient`** – atribut se neukládá (např. dočasná data, hesla, otevřené soketové spojení).

```java
private transient Connection db;   // nebude serializován
```

### Bezpečnostní rizika serializace

**Deserializace nedůvěryhodných dat je nebezpečná!** Lze tak útočníkovi spustit kód (deserialization attacks – známé CVE v Javě, PHP, Pythonu `pickle`).

**Obrana:**

- **Nikdy neserializovat data od neznámého zdroje bez ověření**,
- Používat **textové formáty bez kódu** (JSON, YAML) místo nativní binární serializace,
- **Validovat schéma** po deserializaci.

### Srovnání formátů

| Formát | Čitelnost | Velikost | Rychlost | Schéma |
|---|---|---|---|---|
| JSON | ✓✓ | střední | rychlá | volitelně (JSON Schema) |
| XML | ✓ | velká | pomalejší | XSD |
| YAML | ✓✓✓ | střední | pomalejší | volitelně |
| CSV | ✓ | malá | rychlá | žádné |
| Protobuf | ✗ | malá | velmi rychlá | povinné |
| Java Serializable | ✗ | střední | rychlá | žádné |
