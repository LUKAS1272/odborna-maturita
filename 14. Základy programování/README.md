# 14. Základy programování

Programování je proces, kterým **převádíme zadání problému na kód**, který počítač vykoná. Otázka pokrývá **základní popis programování a jeho různé pojetí (paradigmata), proměnnou a její definici, řízení toku programu (podmínky, cykly) a metody a jejich využití**.

## Programování a jeho pojetí

**Programování** je proces tvorby počítačového programu – tj. **posloupnosti instrukcí, které řeší zadaný problém**. Zahrnuje návrh algoritmu, zápis zdrojového kódu v programovacím jazyce, překlad do strojové podoby a testování.

**Klíčové pojmy:**

- **Algoritmus** – konečný postup řešení problému; základ každého programu. Vlastnosti: **determinovanost** (stejný vstup → stejný výstup), **konečnost** (skončí v konečném čase), **obecnost** (řeší celou třídu problémů), **jednoznačnost** každého kroku.
- **Zdrojový kód** – text psaný v programovacím jazyce (Python, Java, C, C#…), pro člověka čitelný.
- **Strojový kód** – binární instrukce, které přímo rozumí CPU.
- **Překladač (compiler)** – zdrojový kód **převede naráz** do strojového kódu (C, C++, Go, Rust). Vznikne spustitelný soubor (`.exe`, ELF) → rychlý běh.
- **Interpret** – zdrojový kód **vykonává řádek po řádku za běhu** (Python, JavaScript, Bash). Pomalejší, ale snazší vývoj.
- **Virtuální stroj (JVM, CLR)** – hybridní přístup – překlad do **mezikódu (bytecode)**, který vykoná VM (Java – JVM, C# – CLR). Kombinuje přenositelnost s rychlostí.
- **JIT (Just-In-Time)** – kompilace bytecode do strojového kódu **až při běhu** (HotSpot JVM, V8 pro JS).

## Programovací paradigmata

**Paradigma** určuje způsob, jakým programátor problém strukturuje a jaký model výpočtu používá. **Jeden jazyk může podporovat více paradigmat** (Python, C#, Scala).

![Základní rozdělení programovacích paradigmat s typickými zástupci](./images/paradigmata-rozdeleni.png)

*Základní rozdělení programovacích paradigmat s typickými zástupci.*

### Imperativní paradigma

- Program = **posloupnost příkazů měnících stav** (proměnné). CPU-blízký model.
- Programátor říká **„JAK"** se má úloha provést.
- Příklady: C, Pascal, Fortran (rané verze).

**Strukturované programování** (podmnožina imperativního):

- Používá **bloky, funkce, cykly**, zakazuje `goto` (Dijkstra: „Goto considered harmful").
- C, Pascal, Modula.

**Procedurální programování:**

- Procedury / funkce (podprogramy) jako základní jednotka.

### Objektově orientované paradigma (OOP)

- **Data a chování sloučeny do objektů**; modeluje reálné entity.
- Principy: **zapouzdření** (data uvnitř třídy), **dědičnost** (znovupoužití kódu), **polymorfismus** (různé chování stejné metody), **abstrakce**.
- Příklady: **Java**, **C#**, **C++**, Python (multi-paradigma).

### Funkcionální paradigma

- Výpočet = **vyhodnocení funkcí bez vedlejších efektů** (pure functions), neměnné hodnoty (immutability).
- Klíčové koncepty: **first-class functions**, **higher-order functions**, **rekurze místo cyklů**.
- Příklady: **Haskell**, Lisp, Erlang; částečně **JavaScript**, Scala, Kotlin.

### Logické paradigma

- Program **popisuje fakta a pravidla**; výsledek hledá **inferenční engine**.
- Příklady: **Prolog**.

### Deklarativní vs. imperativní

- **Deklarativní** říká **CO chceme** (SQL, HTML, regex, Prolog).
- **Imperativní** říká **JAK toho dosáhnout** (C, Java, Python skripty).

### Skriptovací jazyky

- Interpretované, dynamicky typované, rychlé prototypování (**Python, JavaScript, Bash, Lua**).

## Proměnná a její definice

**Proměnná (variable)** je **pojmenované místo v paměti** počítače, které drží hodnotu určitého datového typu. Během běhu programu lze její hodnotu **číst i měnit**. **Identifikátor (název) je ustálen, obsah variabilní.**

### Datové typy

| Typ | Popis | Příklad |
|---|---|---|
| `int` | celé číslo (obvykle 32/64 bit) | `42`, `-7`, `1000000` |
| `float` / `double` | desetinné číslo s plov. čárkou (IEEE 754) | `3.14`, `-0.5`, `2.0e10` |
| `char` | jeden znak (1 B nebo UTF) | `'A'`, `'?'`, `'\n'` |
| `String` | řetězec znaků (objekt) | `"Ahoj svete"` |
| `bool` | logická hodnota | `true` / `false` |
| `pole / list / array` | uspořádaná kolekce stejných prvků | `[1, 2, 3, 4]` |

**Statické vs. dynamické typování:**

- **Statické typování** – typ je určen **při překladu** a nelze jej změnit (Java, C#, C++, TypeScript). Bezpečnější, lepší IDE podpora.
- **Dynamické typování** – typ je určen **až za běhu** podle přiřazené hodnoty (Python, JavaScript, Ruby). Rychlejší prototypování, riziko runtime chyb.

**Primitivní vs. referenční typy:**

- **Primitivní typy** – uloženy přímo (int, bool, float). Hodnota leží v zásobníku (stack) nebo v poli objektu.
- **Referenční (objektové) typy** – proměnná drží **odkaz (referenci) na objekt v haldě (heap)** – String, pole, instance tříd.

### Deklarace, inicializace, platnost (scope)

- **Deklarace** – vytvoření proměnné s typem a jménem, bez hodnoty: `int pocet;`
- **Inicializace** – první přiřazení hodnoty: `pocet = 0;` nebo `int pocet = 0;`
- **Přiřazení (assignment)** – operátor `=` uloží hodnotu vpravo do proměnné vlevo.
- **Konstanta** – proměnná s neměnnou hodnotou (`final` v Javě, `const` v C++/JS).
- **Lokální proměnná** – platí jen uvnitř bloku/metody, kde byla deklarována (block / function **scope**).
- **Globální proměnná** – dostupná v celém programu; **používat střídmě** – zhoršuje přehlednost a testovatelnost.
- **Konvence pojmenování:** **camelCase** (`pocetUzivatelu`) v Javě/JS/C#, **snake_case** (`pocet_uzivatelu`) v Pythonu, **PascalCase** pro třídy, **UPPER_CASE** pro konstanty. Vždy **výstižné názvy**.

## Řízení toku programu

Program se standardně vykonává **shora dolů**. **Řídicí konstrukce umožňují průběh větvit nebo opakovat** podle podmínek. Tvoří základ každého algoritmu.

### Podmínky (větvení)

- **`if`** – blok se vykoná pouze tehdy, je-li podmínka `true`.
- **`if-else`** – jedna větev pro `true`, druhá pro `false` – vždy se provede právě jedna.
- **`else if` (`elif` v Pythonu)** – řetězení více vzájemně se vylučujících podmínek.
- **`switch / case` (Java, C#, C++)** – přepínač hodnot proměnné – přehlednější než dlouhý `if-else-if`.
- **Ternární operátor** – zkrácený `if-else` jako výraz: `vysledek = (a > b) ? a : b;`.

```java
if (vek >= 18) {
    System.out.println("dospělý");
} else if (vek >= 15) {
    System.out.println("dospívající");
} else {
    System.out.println("dítě");
}
```

### Cykly (iterace)

- **`while`** – cyklus s **podmínkou na začátku** – test → tělo → test… **Může se neprovést ani jednou.**
- **`do-while`** – podmínka **až na konci** – tělo se provede **vždy minimálně jednou**.
- **`for`** – cyklus s řídicí proměnnou, **známým počtem opakování**: `for (int i = 0; i < 10; i++) { ... }`.
- **`foreach` / `for-each`** – průchod všemi prvky kolekce **bez indexu**: `for (int x : pole) { ... }`.
- **`break`** – okamžitě ukončí aktuální cyklus.
- **`continue`** – přeskočí zbytek iterace a pokračuje další.
- **Nekonečný cyklus** – podmínka je vždy `true` – záměrně (event-loop, server) nebo chybou (bug).

```java
// for cyklus
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}

// while cyklus
int n = 10;
while (n > 0) {
    System.out.println(n);
    n--;
}

// foreach
int[] cisla = {1, 2, 3};
for (int c : cisla) {
    System.out.println(c);
}
```

![Vývojové diagramy dvou nejčastějších řídicích konstrukcí – větvení if/else a cyklu while](./images/if-while-vyvojove-diagramy.png)

*Vývojové diagramy dvou nejčastějších řídicích konstrukcí – větvení if/else a cyklu while.*

## Metody (funkce, procedury) a jejich využití

**Metoda (funkce, procedura)** je **pojmenovaný blok kódu, který lze opakovaně volat**. Rozděluje program na menší logické části, **eliminuje duplicitu** a umožňuje **znovupoužitelnost**.

### Struktura metody

- **Hlavička (signature)** – obsahuje **modifikátor, návratový typ, název, parametry**. Např. `public int soucet(int a, int b)`.
- **Tělo** – blok ve složených závorkách `{}` s vlastním kódem metody.
- **Parametry** – vstupní data; mohou být povinné, s výchozí hodnotou (Python, C#), nebo proměnlivý počet (varargs `...` v Javě, `*args` v Pythonu).
- **Návratová hodnota (return)** – výstup metody; **`void` = nic nevrací**.
- **Volání metody** – zápis s argumenty: `int vysl = soucet(3, 5);` → skok do metody, po provedení návrat na místo volání.

![Tok dat při volání metody – parametry dovnitř, návratová hodnota ven](./images/volani-metody-tok.png)

*Tok dat při volání metody – parametry dovnitř, návratová hodnota ven.*

### Vlastnosti a typy metod

- **Přetěžování (overloading)** – více metod se **stejným názvem**, liší se počtem nebo typem parametrů. Kompilátor vybere správnou variantu.
- **Rekurze** – metoda **volá sama sebe**; **nutná ukončovací podmínka**, jinak `StackOverflowError`. Příklady: faktoriál, Fibonacciho čísla, prohledávání stromu.
- **Statická metoda** – patří **třídě, ne instanci**, volá se bez objektu (`Math.sqrt(2)`). Nemá přístup k instančním proměnným.
- **Instanční metoda** – volá se **na konkrétním objektu** (`auto.start()`), má přístup k jeho datům.
- **Předání parametrů hodnotou vs. odkazem:**
  - **hodnotou** (primitivní typy v Javě) – metoda dostane kopii; změna se venku neprojeví,
  - **odkazem / referencí** (objekty v Javě, `*` / `&` v C++) – metoda dostane odkaz na objekt; změna se projeví venku.
- **Pure function (čistá funkce)** – nemá vedlejší efekty, výsledek závisí jen na parametrech (důležité ve funkcionálním programování).

### Výhody metod

- **Znovupoužitelnost** – jednou napsaný kód voláme z více míst.
- **Čitelnost** – pojmenování metody dokumentuje záměr.
- **Snadné testování** – izolovaná logika v malých metodách.
- **Abstrakce detailů** – uživatel metody nepotřebuje vědět, jak je implementovaná.
- **DRY princip** (*Don't Repeat Yourself*) – odstranění duplicit.

### Ukázka – volání metody v Javě

```java
public class Priklad {
    // metoda se dvěma parametry a návratovou hodnotou
    public static int soucet(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        int vysledek = soucet(3, 5);     // volání metody
        System.out.println(vysledek);    // výstup: 8
    }
}
```

### Ukázka – rekurzivní výpočet faktoriálu

Metoda volá sama sebe se zmenšeným vstupem. **Ukončovací podmínka** (`n <= 1`) zabrání nekonečné rekurzi a vrací výchozí hodnotu `1`.

```java
public static int faktorial(int n) {
    if (n <= 1) return 1;            // ukončovací podmínka
    return n * faktorial(n - 1);     // rekurzivní volání
}
// faktorial(5) = 5 * 4 * 3 * 2 * 1 = 120
```

### Ukázka – přetížení metody

```java
public static int max(int a, int b) {
    return a > b ? a : b;
}
public static double max(double a, double b) {
    return a > b ? a : b;
}
public static int max(int a, int b, int c) {
    return max(max(a, b), c);
}
```

## Vývojové prostředí a nástroje

Pro psaní programů se používá:

- **Editor / IDE** – IntelliJ IDEA, VS Code, Eclipse, PyCharm – syntax highlight, debugger, refactoring.
- **Verzovací systém** – **Git** + GitHub/GitLab pro sdílení a historii.
- **Build nástroj** – Maven/Gradle (Java), npm (JS), pip/Poetry (Python), MSBuild (C#).
- **Debugger** – krokování kódu, breakpointy, sledování proměnných.
- **Testovací framework** – JUnit (Java), pytest (Python), NUnit (C#).
