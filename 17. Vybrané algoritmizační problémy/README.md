# 17. Vybrané algoritmizační problémy

Otázka pokrývá **základní vlastnosti algoritmů, časovou náročnost a odhad složitosti, principy základních datových struktur (pole, list, spojový seznam, fronta, zásobník, strom) a třídicí/řadicí + grafové algoritmy pro hledání nejkratší cesty**.

## Základní vlastnosti algoritmů

**Algoritmus** je **přesný postup řešení úlohy** – konečná posloupnost kroků vedoucí ke správnému výsledku.

**Pět základních vlastností:**

- **Konečnost** – algoritmus musí skončit po konečném počtu kroků. Nekonečná smyčka bez podmínky ukončení není algoritmus.
- **Determinismus** – každý krok je **jednoznačně definován**; ze stejného vstupu vždy vznikne stejný výsledek.
- **Obecnost** – řeší **celou třídu problémů**, ne jen jeden konkrétní případ (např. třídicí algoritmus seřadí libovolné pole čísel).
- **Správnost** – pro každý platný vstup vrací **správný výsledek**.
- **Vstup / Výstup** – má definovaný alespoň jeden vstup (může být i žádný) a **musí mít alespoň jeden výstup**.

### Způsoby zápisu algoritmu

- **Přirozený jazyk** – textový popis (české věty); nejednoznačný, jen pro hrubý nárys.
- **Vývojový diagram** – grafická forma s blokovými symboly (obdélník = příkaz, kosočtverec = rozhodnutí, paralelogram = I/O).
- **Pseudokód** – mezi přirozeným jazykem a programovacím jazykem; čitelný, neovlivněný syntaxí konkrétního jazyka.
- **Programovací jazyk** – přímo spustitelný kód.

### Dělení algoritmů

- **Iterativní** – používají **cykly** (`for`, `while`).
- **Rekurzivní** – funkce **volá sama sebe**, musí mít **podmínku ukončení**.
- **Rozděl a panuj (Divide and Conquer)** – problém se rozdělí na menší části, ty se vyřeší samostatně a výsledky se sloučí (**QuickSort, MergeSort, binární vyhledávání**).
- **Hladové algoritmy (Greedy)** – v každém kroku volí **lokálně nejlepší řešení**, doufá, že vede ke globálnímu optimu (**Dijkstra, Kruskal, Huffmanovo kódování**).
- **Dynamické programování** – ukládá výsledky podproblémů (memoizace), aby je nemusel počítat znovu (**Floyd-Warshall, Fibonacci s memoizací, knapsack**).
- **Backtracking** – systematicky zkouší možnosti a vrací se, pokud narazí na slepou uličku (**N-dam, sudoku**).

## Časová náročnost algoritmů a odhad složitosti

Časová složitost udává, **jak roste počet operací v závislosti na velikosti vstupu `n`**. Používá se **Big-O notace**, která popisuje **horní odhad (worst case)**. **Konstanty a nedominantní členy se zanedbávají**, např. `O(3n + 5)` = `O(n)`, `O(n² + n)` = `O(n²)`.

![Big O notace – grafické srovnání růstu časové složitosti pro O(1), O(log n), O(n), O(n log n), O(n²), O(2ⁿ) a O(n!)](./images/big-o-slozitosti-graf.jpg)

*Big O notace – grafické srovnání růstu časové složitosti.*

### Přehled tříd složitosti

| Složitost | Název | Příklad |
|---|---|---|
| `O(1)` | konstantní | přístup k prvku pole, hash table lookup |
| `O(log n)` | logaritmická | binární vyhledávání, vyhledání v BST |
| `O(n)` | lineární | průchod polem, lineární vyhledávání |
| `O(n log n)` | lineárně-logaritmická | QuickSort (avg), MergeSort, HeapSort |
| `O(n²)` | kvadratická | BubbleSort, SelectionSort, InsertionSort |
| `O(n³)` | kubická | Floyd-Warshall, násobení matic naivně |
| `O(2ⁿ)` | exponenciální | brute force, Fibonacci rekurzivně |
| `O(n!)` | faktoriální | TSP brute force, permutace |

### Odhad složitosti z kódu

- **Jeden průchod polem** → `O(n)`,
- **Vnořené smyčky** přes `n` prvků → `O(n²)`,
- **Půlení intervalu** → `O(log n)` (např. binární vyhledávání),
- **Lineární smyčka + půlení** → `O(n log n)` (např. třídění s rekurzivním půlením).

### Best / Average / Worst case

Algoritmy mají různou složitost podle **typu vstupu**:

- **Bubble Sort:** best `O(n)` (už setříděné, s flagem optimization), worst `O(n²)`,
- **Quick Sort:** average `O(n log n)`, worst `O(n²)` (špatně zvolený pivot),
- **Merge Sort:** **vždy** `O(n log n)` (deterministická složitost),
- **Hash table:** average `O(1)`, worst `O(n)` (kolize).

## Základní datové struktury

Datové struktury **určují způsob organizace dat v paměti**. Volba struktury **zásadně ovlivňuje efektivitu algoritmu**.

### Pole (Array)

- **Pevná velikost**, prvky uložené **za sebou v paměti** (souvislý blok).
- Přístup k prvku přes index v `O(1)`.
- **Vyhledávání:** `O(n)` (lineárně), `O(log n)` v setříděném poli (binárně).
- **Vkládání / mazání uprostřed:** `O(n)` (přesun prvků).
- **Použití:** vše s pevným počtem prvků a častým náhodným přístupem.

### Dynamické pole / List

- Pole s **variabilní velikostí** (Java `ArrayList`, Python `list`, C++ `std::vector`).
- Při zaplnění se vytvoří větší pole a obsah se zkopíruje.
- Amortizované přidání na konec `O(1)`, vkládání uprostřed `O(n)`.

### Spojový seznam (Linked List)

- **Uzly** obsahují **data + odkaz na další uzel** (singly linked) nebo i předchozí (doubly linked).
- **Dynamická velikost**, prvky **nemusí být v souvislém bloku paměti**.
- **Přístup k N-tému prvku:** `O(n)` (musí se projít),
- **Vkládání / mazání na známém místě:** `O(1)` (jen přepojení odkazů),
- **Použití:** časté vkládání/mazání na začátku/konci, implementace fronty/zásobníku.

### Zásobník (Stack)

- **LIFO – Last In, First Out** (poslední dovnitř, první ven).
- Operace: **`push`** (přidání na vrchol), **`pop`** (odebrání z vrcholu), **`peek`** (přečtení bez odebrání).
- Složitost operací: `O(1)`.
- **Využití:** rekurze (volání zásobník), DFS, undo/redo, vyhodnocování výrazů.

### Fronta (Queue)

- **FIFO – First In, First Out** (první dovnitř, první ven).
- Operace: **`enqueue`** (vložit na konec), **`dequeue`** (odebrat ze začátku).
- Složitost operací: `O(1)`.
- **Varianty:**
  - **Priority Queue** – prvky se odebírají podle priority, ne podle pořadí (implementováno haldou),
  - **Deque** (double-ended queue) – vkládání/odebírání z obou stran.
- **Využití:** BFS, tiskové fronty, plánování procesů, message queues.

### Strom (Tree)

- **Hierarchická struktura** – kořen (root), uzly (nodes), listy (leaves), hrany (edges).
- **Binární strom** – každý uzel má **maximálně dva potomky** (left, right).
- Klíčové pojmy: hloubka, výška, vyvážený strom (rozdíl výšek podstromů ≤ 1).

### Binární vyhledávací strom (BST)

- **Vlastnost:** levý podstrom < uzel < pravý podstrom.
- Vyhledávání / vkládání / mazání: **průměr `O(log n)`, nejhorší `O(n)`** (degenerovaný strom = lineární řetěz).
- **Vyvážené stromy:** AVL, Red-Black, B-tree (databáze) – garantují `O(log n)`.
- **Použití:** databázové indexy, filesystémy, **haldy (heap)** pro priority queue.

### Hash table (Hashovací tabulka)

- Mapuje klíč na hodnotu pomocí **hashovací funkce**.
- Průměr `O(1)` pro vložení / vyhledání / mazání.
- Při kolizích (více klíčů → stejný index) řeší řetězením nebo open addressingem.
- **Použití:** Java `HashMap`, Python `dict`, C++ `unordered_map`.

### Graf (Graph)

- Množina vrcholů (V) a hran (E). **Orientovaný / neorientovaný**, **ohodnocený / neohodnocený**.
- **Reprezentace:** matice sousednosti `O(V²)` paměti, seznam sousedů `O(V+E)` paměti.

## Třídicí (řadicí) algoritmy

Třídicí algoritmy řadí prvky pole do požadovaného pořadí. Liší se **rychlostí, stabilitou** (zachování původního pořadí stejných prvků) a **principem**.

### Selection Sort (výběrem)

Najde **minimum v nesetříděné části** a dá ho na správné místo. Jednoduchý, ale pomalý.

- **Složitost:** `O(n²)` vždy (i pro setříděné pole).
- **Stabilita:** nestabilní.

### Bubble Sort (bublinkový)

Porovnává sousední prvky a **prohazuje je** – největší prvek postupně „probublá" na konec. Opakuje se, dokud je pole nesetříděné.

- **Složitost:** `O(n²)`, best `O(n)` s příznakem (early exit, pokud nedošlo k swapu).
- **Stabilita:** stabilní.

### Insertion Sort (vkládáním)

Bere prvky postupně a **vkládá je na správné místo** v už setříděné části (jako řazení karet v ruce).

- **Složitost:** `O(n²)`, best `O(n)`.
- **Stabilita:** stabilní.
- **Praktická výhoda:** rychlý pro **malá pole** a **téměř setříděná pole**.

### Quick Sort (rychlé)

Vybere **pivot**, **rozdělí pole** na menší a větší část (než pivot), obě **rekurzivně** seřadí. V praxi nejrychlejší.

- **Složitost:** `O(n log n)` average, `O(n²)` worst (špatný pivot).
- **Stabilita:** nestabilní.

### Merge Sort (sléváním)

Rozdělí pole **na dvě poloviny**, ty rekurzivně seřadí a pak je **slije** do jednoho setříděného pole.

- **Složitost:** vždy `O(n log n)`.
- **Stabilita:** stabilní.
- **Použití:** velké datasety, externí třídění (na disku).

### Heap Sort (haldou)

Postaví **max-haldu**, opakovaně bere kořen (max) a dává na konec.

- **Složitost:** `O(n log n)` vždy.
- **Stabilita:** nestabilní.

### Průběh na poli `[2, 9, 3, 5, 1, 8, 5]`

**Selection Sort:**

1. min=1 → swap(2,1) → `[1, 9, 3, 5, 2, 8, 5]`
2. min=2 → swap(9,2) → `[1, 2, 3, 5, 9, 8, 5]`
3. min=3 → na místě → `[1, 2, 3, 5, 9, 8, 5]`
4. min=5 → na místě → `[1, 2, 3, 5, 9, 8, 5]`
5. min=5 → swap(9,5) → `[1, 2, 3, 5, 5, 8, 9]`
6. min=8 → na místě → hotovo

**Bubble Sort (1. průchod):**

- (2,9)✓ (9,3)swap (9,5)swap (9,1)swap (9,8)swap (9,5)swap
- → `[2, 3, 5, 1, 8, 5, 9]`
- Další průchody analogicky, dokud nedojde k žádnému swapu.

**Quick Sort (pivot=2):**

- partition: `[1]` | `2` | `[9,3,5,8,5]`
- rekurzivně řadíme `[9,3,5,8,5]` (pivot=9 → `[3,5,8,5]` | `9` | `[]`) → atd.

## Grafové algoritmy – nejkratší cesta

Hledají **nejkratší (nejlevnější) cestu** mezi vrcholy v **ohodnoceném grafu**.

### Dijkstrův algoritmus

Hledá nejkratší cestu **z jednoho zdroje** do všech ostatních vrcholů. **Funguje jen s nezápornými hranami.** Hladový algoritmus.

**Princip:**

1. Start = 0, ostatní vrcholy = ∞.
2. Vyber nenavštívený vrchol s **nejmenší vzdáleností**.
3. **Relaxuj jeho sousedy:** pokud `d[u] + w(u,v) < d[v]` → aktualizuj `d[v]`.
4. Označ vrchol jako navštívený, opakuj, dokud nejsou všechny navštíveny.

**Složitost:** `O(V²)` s polem nebo `O((V+E) log V)` s haldou (priority queue).

### Bellman-Ford

Také hledá nejkratší cestu z jednoho zdroje, ale **zvládne i záporné hrany** a **detekuje záporné cykly**.

**Princip:**

1. Start = 0, ostatní = ∞.
2. **(V−1)× projdi všechny hrany** a relaxuj.
3. **V-tý průchod:** pokud se ještě něco zlepší → **záporný cyklus** (cesta nedefinovaná).

**Složitost:** `O(V·E)`.

### Floyd-Warshall

Najde nejkratší cesty **mezi všemi páry vrcholů** najednou. Dynamické programování.

**Princip:**

1. Matice `D[i][j]` = váha hrany (nebo ∞ pokud hrana neexistuje, 0 na diagonále).
2. Pro každý prostřední vrchol `k`: `D[i][j] = min(D[i][j], D[i][k] + D[k][j])`.

**Složitost:** `O(V³)`.

### A* (A-star)

Rozšíření Dijkstry o **heuristiku** – odhad zbývající vzdálenosti k cíli. Používá se v **navigaci a hrách**. Pokud je heuristika přípustná (nepřeceňuje), garantuje optimální cestu.

### Příklad – Dijkstra na grafu

![Orientovaný ohodnocený graf pro ukázku Dijkstrova algoritmu – 6 vrcholů s váženými hranami](./images/dijkstra-graf.png)

*Orientovaný ohodnocený graf – 6 vrcholů s váženými hranami.*

Označme vrcholy: **A** (vlevo), **B** (nahoře vlevo), **C** (nahoře vpravo), **D** (vpravo), **E** (dole vlevo), **F** (uprostřed vpravo).

**Hrany:** A→B=10, A→E=3, B→C=2, B→F=8, E→C=3, E→F=1, C→D=4, F→C=4, F→D=4.

**Dijkstra ze startu A:**

| Krok | Aktuální | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|
| init | – | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | A | **0** | 10 | ∞ | ∞ | 3 | ∞ |
| 2 | E (d=3) | – | 10 | 6 | ∞ | **3** | 4 |
| 3 | F (d=4) | – | 10 | 6 | 8 | – | **4** |
| 4 | C (d=6) | – | 10 | **6** | 8 | – | – |
| 5 | D (d=8) | – | 10 | – | **8** | – | – |
| 6 | B (d=10) | – | **10** | – | – | – | – |

**Výsledek nejkratších cest z A:**

- A → A: 0
- A → E: 3 (přímo)
- A → F: 4 (A→E→F)
- A → C: 6 (A→E→C)
- A → D: 8 (A→E→F→D nebo A→E→C→D)
- A → B: 10 (přímo)

## Grafové algoritmy – průchod grafem

- **BFS (Breadth-First Search)** – průchod **do šířky**, používá frontu. Najde nejkratší cestu v neohodnoceném grafu. `O(V+E)`.
- **DFS (Depth-First Search)** – průchod **do hloubky**, používá zásobník (nebo rekurzi). Detekce cyklů, topologické řazení. `O(V+E)`.

## Další klasické algoritmy

- **Kruskal / Prim** – minimální kostra grafu (Minimum Spanning Tree), `O(E log V)`.
- **Topological sort** – uspořádání DAG do lineární posloupnosti.
- **Knapsack problem** – problém batohu (dynamické programování).
- **Eukleidův algoritmus** – největší společný dělitel: `gcd(a, b) = gcd(b, a mod b)`.
