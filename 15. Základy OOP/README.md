# 15. Základy OOP

OOP (Object-Oriented Programming – objektově orientované programování) je programovací paradigma postavené na **objektech**, které sdružují **data a chování** dohromady. Otázka pokrývá **položky, vlastnosti a metody, statické a instanční atributy, čtyři pilíře OOP (zapouzdření, dědičnost, polymorfismus, abstrakce) a interface**.

## Princip OOP a jeho přínosy

OOP modeluje program jako **soustavu vzájemně komunikujících objektů**. Každý objekt v sobě nese stav (data) i logiku, která s těmito daty pracuje – na rozdíl od procedurálního programování, kde data a funkce existují odděleně.

**Hlavní přínosy OOP:**

- **Lepší čitelnost** – kód odpovídá doménovému modelu, struktura je intuitivní.
- **Znovupoužitelnost** – třídy a komponenty lze sdílet mezi projekty, dědičnost umožňuje rozšiřování bez kopírování.
- **Snazší debugování** – odpovědnost je rozdělená; chyba se hledá v konkrétní třídě, ne v rozsáhlém procedurálním kódu.
- **Rozšiřitelnost** – principy jako Open/Closed (SOLID) umožňují přidávat funkce bez zásahu do hotového kódu.
- **Údržba a testovatelnost** – izolované třídy se dají snadno unit-testovat (mockováním závislostí).
- **Týmová spolupráce** – jasné rozdělení do modulů; více lidí pracuje na různých třídách paralelně.

OOP používá většina dnešních hlavních jazyků: **Java, C#, C++, Python, JavaScript (přes prototypy / třídy ES6), Kotlin, Swift, Ruby, PHP**.

## Třída a objekt

- **Třída (class)** – **abstraktní popis** datové struktury. Definuje, **jaké atributy a metody** instance budou mít. Třída je „šablona".
- **Objekt (instance)** – **konkrétní výskyt třídy** v paměti, vytvořený typicky operátorem `new`. Třída `Auto` má instance `tvojeAuto`, `mojeAuto` atd.

```java
class Auto {
    String znacka;     // atribut
    int rychlost;      // atribut

    void zrychli() {   // metoda
        rychlost += 10;
    }
}

Auto a = new Auto();   // objekt (instance)
a.znacka = "Skoda";
a.zrychli();
```

## Položky třídy: atributy, vlastnosti a metody

### Atributy (datové položky)

**Atributy** jsou proměnné uvnitř třídy. Drží **stav objektu**.

- **Instanční atribut** – každá instance má **vlastní kopii** (`rychlost` je u každého auta jiná).
- **Statický (třídní) atribut** – **společný pro všechny instance** (`pocetVyrobenych` je jeden pro celou třídu `Auto`). Deklaruje se klíčovým slovem `static`.

```java
class Auto {
    int rychlost;                   // instanční atribut
    static int pocetVyrobenych;     // statický atribut
}
```

### Properties (vlastnosti) – getter + setter

**Properties** jsou **sada obalujících metod** (getter, setter, případně další), které pracují **nad jedním datovým atributem**. Implementace zapouzdření v praxi.

- **Getter** (`getX()`) – čte hodnotu,
- **Setter** (`setX(value)`) – zapisuje hodnotu (a může validovat).

```java
class Osoba {
    private int vek;            // privátní atribut

    public int getVek() {       // getter
        return vek;
    }
    public void setVek(int v) { // setter s validací
        if (v < 0) throw new IllegalArgumentException();
        this.vek = v;
    }
}
```

V C# a Kotlinu existují **language-level properties** – přímý zápis `osoba.Vek = 20;` se transparentně přeloží na volání setteru.

### Metody

**Metody** jsou **funkce uvnitř třídy**. Definují chování objektu.

- **Instanční metoda** – volá se na konkrétním objektu (`auto.zrychli()`); má přístup k jeho instančním atributům přes `this`.
- **Statická metoda** – volá se přes název třídy bez instance (`Math.sqrt(2)`); **nemá přístup k instančním atributům** ani `this`.

**Speciální metody:**

- **Konstruktor** – metoda, která se volá při **vytvoření objektu**. Inicializuje stav (otevření spojení, výchozí hodnoty). V Javě má **stejný název jako třída**, nemá návratový typ.
- **Destruktor / finalizer** – metoda, která se volá při **zrušení objektu** (uvolnění zdrojů). V jazycích s GC (Java, C#) se používá zřídka; v C++ standardní mechanismus (`~Auto()`).

```java
class Auto {
    String znacka;

    public Auto(String znacka) {       // konstruktor
        this.znacka = znacka;
    }
}
Auto a = new Auto("Skoda");
```

### Statické × instanční – srovnání

| Aspekt | Statické | Instanční |
|---|---|---|
| Patří k | třídě | objektu (instanci) |
| Přístup | `Trida.metoda()` | `objekt.metoda()` |
| Kopie | jedna pro všechny instance | každá instance má vlastní |
| Přístup k `this` | NE | ANO |
| Použití | utility (`Math.sqrt`), počítadla, factory metody | běžná logika a stav objektu |

## Čtyři pilíře OOP

### 1. Zapouzdření (Encapsulation)

**Skrytí interního stavu objektu** – data jsou označená jako `private` a přístup k nim je možný **pouze přes definované metody třídy** (getter/setter, případně specializované metody).

**Cíl:** zaručit, že **objekt sám hlídá svá data** a udrží konzistentní vnitřní stav. Heslem: *„Objektům se nešahá do střívek."*

**Princip „nastav si hodnotu" místo „nastavuju hodnotu":** místo přímého přístupu `osoba.vek = -5` voláme `osoba.setVek(-5)`, kde setter zákaz odmítne.

**Modifikátory přístupu (Java):**

| Modifikátor | Třída | Balíček | Potomek | Svět |
|---|---|---|---|---|
| `public` | ✓ | ✓ | ✓ | ✓ |
| `protected` | ✓ | ✓ | ✓ | ✗ |
| (default / package) | ✓ | ✓ | ✗ | ✗ |
| `private` | ✓ | ✗ | ✗ | ✗ |

### 2. Dědičnost (Inheritance)

**Vytváření nových tříd na základě existujících**. Potomek (subclass) zdědí atributy a metody rodiče (superclass) a může je rozšiřovat nebo upravovat.

**Cíle:** **znovupoužitelnost** kódu, **hierarchická organizace**.

```java
class Vozidlo {
    int rychlost;
    void zrychli() { rychlost += 10; }
}

class Auto extends Vozidlo {     // dědičnost
    int pocetKol = 4;
}
```

**Pojmy:**

- **`extends`** v Javě, **`:` v C#**, **`(Base)` v Pythonu** – syntaxe dědičnosti.
- **Single inheritance** – jeden rodič (Java, C#).
- **Multiple inheritance** – více rodičů (C++, Python). V Javě řešeno přes interface.
- **`super`** – odkaz na rodičovskou třídu (`super.metoda()`).

### 3. Polymorfismus (Polymorphism)

**Schopnost objektu reagovat na stejný příkaz různým způsobem** podle své skutečné třídy. Umožňuje psát kód proti **abstrakci**, ne proti konkrétní implementaci.

```java
Vozidlo v;
v = new Auto();      v.zrychli();   // chová se jako Auto
v = new Motorka();   v.zrychli();   // chová se jako Motorka
```

**Druhy polymorfismu:**

- **Override (přepsání metody)** – potomek nahradí implementaci rodičovské metody (`@Override`),
- **Overload (přetěžování metod)** – více metod se **stejným názvem, ale jinými parametry** (počet/typ),
- **Přetěžování operátorů** – např. `a + b` pro vlastní třídu (C++, Python `__add__`, C#).

**Předpoklady polymorfismu** v Javě: dědičnost / implementace interface + virtuální dispatch (každá nestatic metoda je v Javě defaultně virtual).

### 4. Abstrakce (Abstraction)

**Oddělení důležitých informací od nevýznamných detailů.** Třídy poskytují abstrakci tím, že definují **rozhraní** (jak se s nimi pracuje navenek), které **skrývá interní implementaci**.

**Praktické projevy:**

- Uvnitř mám složitou logiku, navenek je vidět **jednoduché API**.
- **Správné pojmenování metod** – `objednej()` místo `vytvorRecordVDB()`.
- Programátor používající knihovnu nemusí znát její vnitřnosti.
- Modeluje se přes **abstraktní třídy** a **interface**.

## Abstraktní třída

**Abstraktní třída** je třída, která **nemůže být přímo instanciována** – slouží jako šablona pro potomky. Často obsahuje **abstraktní metody** (bez implementace), které musí potomci přepsat.

```java
abstract class Tvar {
    abstract double obsah();         // bez implementace
    void vypisObsah() {              // s implementací
        System.out.println(obsah());
    }
}

class Ctverec extends Tvar {
    double strana;
    @Override
    double obsah() { return strana * strana; }
}
```

**Použití:** modelování **hierarchie podobně vypadajících tříd** (např. `Zvire` jako abstract, `Pes`, `Lev`, `Tygr` jako konkrétní potomci).

## Rozhraní (Interface)

**Interface** je **kontrakt** – seznam metod (případně konstant), které třída musí implementovat. **Nemá stav ani implementaci** (od Javy 8 lze default metody, ale stále bez instančních atributů).

```java
interface Letajici {
    void vzletni();
    void pristani();
}

class Letadlo implements Letajici {
    public void vzletni() { /* ... */ }
    public void pristani() { /* ... */ }
}
```

### Interface vs. abstraktní třída

| Aspekt | Interface | Abstraktní třída |
|---|---|---|
| **Stav (atributy)** | NE (jen konstanty) | ANO |
| **Implementace metod** | NE (od Java 8 default metody) | ANO i NE |
| **Vícenásobná dědičnost** | ANO – třída může implementovat víc interface | NE (Java) – jen jedna abstract class |
| **Použití** | komunikace mezi různými třídami; *„umí letět"* | hierarchie podobných tříd; *„je to zvíře"* |
| **Klíčové slovo** | `implements` | `extends` |

**Praktické rozlišení:**

- **Abstract class** modeluje **hierarchii podobně vypadajících tříd** (`Zvire` → `Pes`, `Lev`, `Tygr`).
- **Interface** se používá pro **komunikaci mezi různými typy** tříd, kde nezáleží na typu (např. `IMaVysku` může implementovat `Clovek`, `Budova` i `Strom` – nesouvisí spolu, jen mají společnou vlastnost).

## Override × přetěžování

### Override (přepsání metody)

Potomek **přepíše** implementaci metody zděděné od rodiče. **Stejný podpis (název i parametry).**

- **Virtuální metoda** má v rodiči implementaci a potomek ji **smí** přepsat (`override`).
- **Abstraktní metoda** v rodiči nemá implementaci a potomek ji **musí** přepsat.

V Javě je každá nestatic metoda implicitně virtuální. V C# je třeba klíčové slovo `virtual` v rodiči a `override` v potomkovi.

### Overload (přetěžování metod)

**Více metod se stejným názvem, ale jinými parametry** (počet nebo typ). Kompilátor vybere správnou variantu při překladu.

```java
int max(int a, int b) { return a > b ? a : b; }
double max(double a, double b) { return a > b ? a : b; }
int max(int a, int b, int c) { return max(max(a, b), c); }
```

### Přetěžování operátorů

V C++, C# a Pythonu lze přetížit i **operátory** (`+`, `-`, `==`) pro vlastní třídy.

```python
class Vektor:
    def __init__(self, x, y): self.x, self.y = x, y
    def __add__(self, other):
        return Vektor(self.x + other.x, self.y + other.y)

v = Vektor(1,2) + Vektor(3,4)   # Vektor(4, 6)
```

## DRY a SOLID – principy návrhu

### DRY (Don't Repeat Yourself)

**Minimalizovat opakování kódu.** Místo opakovaného psaní stejné logiky ji **vyextrahujeme do jednoho místa** a tam ji znovu používáme.

**Proč:**

- **Snížení chyb** – při změně se mění kód jen na jednom místě.
- **Údržba** – změna v chování se provádí jednou, nezapomeneme aktualizovat všechny kopie.

### SOLID

**Pět principů objektově orientovaného návrhu tříd**. Soubor pravidel pro **dlouhodobě udržovatelný** kód.

- **S — SRP (Single Responsibility Principle)** – třída by měla mít **jen jednu odpovědnost** a jen jeden důvod ke změně.
- **O — OCP (Open/Closed Principle)** – software by měl být **otevřen pro rozšíření, ale zavřen pro modifikaci** (přidávat funkce bez změny existujícího kódu, typicky přes dědičnost a polymorfismus).
- **L — LSP (Liskov Substitution Principle)** – objekty potomka by měly být **plnohodnotně zaměnitelné** za objekty rodiče bez narušení správnosti programu.
- **I — ISP (Interface Segregation Principle)** – **mnoho specifických rozhraní je lepší než jedno univerzální**. Klient by neměl být nucen implementovat metody, které nepotřebuje.
- **D — DIP (Dependency Inversion Principle)** – vyšší vrstvy nemají záviset na nižších; **závislosti směřují na abstrakce, ne na konkrétní implementace**.
