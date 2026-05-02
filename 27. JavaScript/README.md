# 27. JavaScript

JavaScript je nejrozšířenější programovací jazyk pro web – běží v každém prohlížeči i na serveru (Node.js). Otázka pokrývá **využití DNS, rozdíl mezi statickým a dynamickým webem, základní definici JS a jeho rozdíly oproti jiným jazykům, propojení JS s DOM, úpravu CSS pomocí skriptu, využití událostí, Timer a Fetch API a základní přehled JS frameworků**.

## Využití DNS v kontextu webu

**DNS (Domain Name System)** překládá lidsky čitelná doménová jména (`example.com`) na **IP adresy** (`93.184.216.34`). Bez DNS by si uživatelé museli pamatovat čísla, klientský JavaScript by neměl jak doručit `fetch()` ani načíst další zdroje.

### Průběh načtení stránky a role DNS

1. Uživatel zadá URL → prohlížeč zjistí **doménu**.
2. **DNS resolver** přeloží doménu na IP (postupně: cache prohlížeče → OS cache → router → DNS server ISP → root → TLD → autoritativní server).
3. Prohlížeč naváže **TCP / TLS spojení** na IP a port (typicky 443 pro HTTPS).
4. Pošle **HTTP request**, dostane HTML.
5. Při parsování HTML nachází `<script>`, `<link>`, `<img>` → pro každou další doménu **další DNS lookup**.
6. **Až teď začne běžet JavaScript** – sám může pomocí `fetch()` / `XMLHttpRequest` vyvolat další DNS lookupy.

### DNS a výkon webu

DNS lookup je **blokující operace** (typicky 20–120 ms). Pro první návštěvu stránky se může nasčítat z více domén (CDN, analytika, fonty, reklama). Optimalizace:

- **`<link rel="dns-prefetch" href="//cdn.example.com">`** – řekne prohlížeči, ať předem přeloží doménu, kterou budeme později používat. Ušetří latenci u pozdějších requestů.
- **`<link rel="preconnect" href="https://api.example.com">`** – ještě silnější: DNS + TCP + TLS handshake předem.
- **CDN (Content Delivery Network)** – obsah je **geograficky blízko** uživateli (DNS vrátí nejbližší edge server).
- **HTTP/2 a HTTP/3** – multiplexování requestů přes jedno spojení; HTTP/3 navíc běží přes QUIC (UDP), který kombinuje TCP+TLS handshake do jednoho RTT.
- **Anycast DNS** – jedna doména směřuje na více serverů po světě, BGP routing vede k nejbližšímu (Google `8.8.8.8`, Cloudflare `1.1.1.1`).

### DNS přímo z JavaScriptu

Webový JS **nemá přímé API pro DNS** (není to `dns.lookup()` jako v Node.js). DNS běží **pod kapotou prohlížeče** při každém `fetch()`, `<img>` načtení atd. Server-side **Node.js** má modul `dns`:

```javascript
const dns = require('dns');
dns.lookup('example.com', (err, address) => {
    console.log(address);  // IP adresa
});
```

## Statický vs. dynamický web

### Statický web

- Server vrací **předem připravené HTML soubory** ze souborového systému (nebo CDN).
- **Každý uživatel vidí stejný obsah** (alespoň při prvním načtení).
- Žádné generování za běhu, žádná databáze.
- **Rychlý, levný, bezpečný** (žádné PHP/SQL injekce na serveru).
- Použití: blog, dokumentace, marketingová stránka, landing page.
- Nasazení: GitHub Pages, Netlify, Vercel, Cloudflare Pages, S3.

### Dynamický web

- Server **generuje HTML za běhu** podle dat z databáze nebo session.
- **Personalizovaný obsah** – přihlášený uživatel vidí jiné menu, cenu po slevě, doporučení.
- Vyžaduje **backend** (PHP, Node.js, Python, .NET, Java) a typicky **databázi**.
- Pomalejší (každý request něco generuje), složitější, dražší hosting.
- Použití: e-shop, sociální síť, banking, CMS, SaaS aplikace.

### Srovnání

| Aspekt | Statický web | Dynamický web |
|---|---|---|
| Obsah | předgenerovaný | generovaný za běhu |
| Backend | žádný | PHP / Node / Python / … |
| Databáze | typicky žádná | typicky relační nebo NoSQL |
| Personalizace | omezená | plná |
| Výkon | velmi rychlý | pomalejší (DB, šablony) |
| Cena hostingu | nízká / zdarma | vyšší |
| Bezpečnost | velmi vysoká | nutné aktivně řešit |
| Příklady | blog, docs, landing | e-shop, soc. síť, admin |

### JavaScript a hybridní přístupy

JavaScript stírá hranici mezi statickým a dynamickým webem:

- **SPA (Single Page Application)** – statický shell + JS, který si načítá data přes API a překresluje stránku bez reloadu (React, Vue, Angular).
- **SSR (Server-Side Rendering)** – Node.js vyrenderuje HTML na serveru a klient pak „pokračuje" stejnou aplikací (Next.js, Nuxt).
- **SSG (Static Site Generation)** – build čase se z dat vygenerují statické stránky (Astro, Hugo, Eleventy).
- **ISR (Incremental Static Regeneration)** – kombinace: stránky jsou statické, ale server je periodicky regeneruje.
- **JAMstack** – **J**avaScript + **A**PIs + **M**arkup. Statický frontend, dynamiku zajišťují externí API a serverless funkce.

## JavaScript – základní definice a rozdíly oproti jiným jazykům

### Co je JavaScript

**JavaScript** je vysokoúrovňový **interpretovaný (přesněji JIT-kompilovaný)** programovací jazyk. Vznikl v roce **1995** (Brendan Eich, Netscape) za 10 dní jako skriptovací jazyk pro prohlížeč. Standard se jmenuje **ECMAScript** (ECMA-262); JavaScript je jeho hlavní implementace.

**Klíčové vlastnosti:**

- **Multi-paradigmatický** – imperativní, objektový (přes prototypy a od ES6 i třídy), funkcionální (first-class functions, lambdy).
- **Dynamicky a slabě typovaný** – proměnná může držet libovolný typ; `"5" + 3` = `"53"`.
- **Interpretovaný / JIT** – moderní enginy (V8 v Chrome/Node, SpiderMonkey ve Firefoxu) kompilují horká místa kódu do strojového kódu.
- **Single-threaded s event loop** – jeden hlavní thread, asynchronní operace běží neblokujícím způsobem.
- **Běh všude** – prohlížeč, server (Node.js), desktop (Electron), mobil (React Native), embedded (Espruino).

### Klíčová slova a syntaxe

```javascript
// Proměnné
let x = 5;              // proměnlivá, blokový scope
const PI = 3.14;        // konstanta (reference, ne hodnota)
var y = 10;             // staré, function scope – nepoužívat

// Datové typy
let cislo = 42;
let text = "Ahoj";
let logika = true;
let prazdne = null;
let nedefinovano = undefined;
let pole = [1, 2, 3];
let objekt = { jmeno: "Jan", vek: 20 };

// Funkce
function pozdrav(jmeno) { return "Ahoj, " + jmeno; }
const pozdravArrow = (jmeno) => `Ahoj, ${jmeno}`;

// Třída (od ES6 / ES2015)
class Auto {
    constructor(znacka) { this.znacka = znacka; }
    info() { return this.znacka; }
}
```

### Rozdíly oproti jiným programovacím jazykům

| Aspekt | JavaScript | Java / C# | Python |
|---|---|---|---|
| **Typování** | dynamické, slabé | statické, silné | dynamické, silné |
| **Kompilace** | interpretovaný / JIT | bytecode + JIT (JVM/CLR) | interpretovaný |
| **Vlákna** | single-thread + async | multi-thread | GIL (skoro single-thread) |
| **OOP model** | prototypy + třídy (ES6) | klasické třídy | klasické třídy |
| **Memory** | GC | GC | GC |
| **Hlavní použití** | web (klient + server) | enterprise, Android | data, vědy, web |
| **Číselné typy** | jen `Number` (+ `BigInt`) | int, long, float, double | int, float (vždy 64bit) |
| **NULL** | `null` + `undefined` | `null` | `None` |

**Specifika JavaScriptu:**

- **`==` vs. `===`** – `==` provádí typové konverze (`1 == "1"` je `true`), `===` ne (`1 === "1"` je `false`). **Používejte `===`**.
- **Truthy / falsy** – `false`, `0`, `""`, `null`, `undefined`, `NaN` jsou *falsy*; vše ostatní *truthy*.
- **Hoisting** – deklarace `var` a `function` se „přesunou nahoru" v rozsahu (`let` / `const` ne).
- **Closures** – funkce si pamatuje proměnné z místa své definice.
- **`this`** – závisí na kontextu volání (jiné než ve většině jazyků); arrow funkce zachovávají `this` z okolí.
- **Asynchronní** – `setTimeout`, `Promise`, `async/await`, callback hell, event loop.

## Propojení JavaScriptu s DOM

**DOM (Document Object Model)** je **objektová reprezentace HTML dokumentu** v paměti prohlížeče. Tvoří **stromovou strukturu** (každý element má rodiče a potomky). JavaScript přes DOM API **čte i mění obsah, atributy a strukturu stránky za běhu**.

### Vyhledávání elementů

```javascript
// Podle ID
const heading = document.getElementById("nadpis");

// Podle CSS selektoru – první nalezený
const btn = document.querySelector(".btn-primary");

// Všechny odpovídající
const allBtns = document.querySelectorAll(".btn");

// Starší API
document.getElementsByClassName("trida");
document.getElementsByTagName("p");
```

### Čtení a úprava obsahu

```javascript
const el = document.getElementById("text");

el.textContent = "Nový text";        // jen text, bezpečné proti XSS
el.innerHTML = "<strong>Tučně</strong>";  // HTML – pozor na XSS!
el.value = "abc";                     // pro <input>, <textarea>

// Atributy
el.setAttribute("data-id", "42");
const id = el.getAttribute("data-id");
el.id = "novyId";                     // přímý přístup k některým atributům
```

### Vytváření a mazání elementů

```javascript
// Vytvoření
const novy = document.createElement("li");
novy.textContent = "Nová položka";

// Vložení
const seznam = document.querySelector("ul");
seznam.appendChild(novy);              // na konec
seznam.prepend(novy);                  // na začátek
seznam.insertBefore(novy, refEl);      // před konkrétní

// Smazání
novy.remove();                         // odstraní se z DOMu
seznam.removeChild(novy);              // varianta
```

### Procházení stromu

```javascript
const el = document.querySelector("li");
el.parentElement;                      // rodič
el.children;                           // přímí potomci (HTMLCollection)
el.firstElementChild;
el.lastElementChild;
el.nextElementSibling;
el.previousElementSibling;
```

## Úprava CSS pomocí skriptu

JavaScript může měnit vzhled prvků – inline styly, třídy nebo přímo dynamické vytvoření / úpravu pravidel.

### Inline styl přes `.style`

Přímý zápis do atributu `style`. Vlastnosti **camelCase** (`backgroundColor` místo `background-color`).

```javascript
const el = document.getElementById("box");
el.style.color = "red";
el.style.backgroundColor = "yellow";
el.style.fontSize = "24px";
el.style.display = "none";          // skrytí
```

### Třídy přes `.classList`

**Doporučovaný způsob** – mění CSS třídy, vzhled je definován v CSS souboru. Kód zůstává čistý.

```javascript
const el = document.getElementById("box");

el.classList.add("aktivni");
el.classList.remove("aktivni");
el.classList.toggle("aktivni");      // přidá pokud chybí, odebere pokud je
el.classList.contains("aktivni");    // true/false
el.classList.replace("stary", "novy");
```

### CSS proměnné z JS

```javascript
// Nastavení CSS custom property
document.documentElement.style.setProperty('--primary-color', '#3498db');

// Čtení
const val = getComputedStyle(document.documentElement).getPropertyValue('--primary-color');
```

### Computed style

`element.style` čte jen **inline** styly. Pro **finální (vypočítaný) styl** po aplikaci všech CSS pravidel:

```javascript
const styles = window.getComputedStyle(el);
console.log(styles.color);           // např. "rgb(255, 0, 0)"
```

## Využití událostí (events)

**Události (events)** jsou **akce v prohlížeči**, na které může JS reagovat – kliknutí myši, stisk klávesy, načtení stránky, odeslání formuláře, scroll, změna velikosti okna.

### Registrace event listeneru

```javascript
const btn = document.getElementById("tlacitko");

btn.addEventListener("click", function(event) {
    console.log("Kliknuto!");
    console.log(event.target);       // element, na kterém událost vznikla
});

// Arrow funkce
btn.addEventListener("click", (e) => alert("Hi"));

// Odebrání
function handler() { console.log("once"); }
btn.addEventListener("click", handler);
btn.removeEventListener("click", handler);
```

### Důležité události

| Kategorie | Událost | Popis |
|---|---|---|
| Myš | `click`, `dblclick` | kliknutí |
| Myš | `mouseenter`, `mouseleave` | najetí / opuštění |
| Myš | `mousemove` | pohyb |
| Klávesnice | `keydown`, `keyup` | stisk / uvolnění klávesy |
| Formulář | `submit` | odeslání formuláře |
| Formulář | `change`, `input` | změna hodnoty |
| Formulář | `focus`, `blur` | aktivace / opuštění pole |
| Okno | `load` | načtení celé stránky se zdroji |
| Okno | `DOMContentLoaded` | parsováno HTML (rychleji než load) |
| Okno | `resize`, `scroll` | změna velikosti, posun |
| Touch | `touchstart`, `touchmove`, `touchend` | dotyková zařízení |

### Event objekt

Listener dostane objekt `event` s detaily:

```javascript
form.addEventListener("submit", (e) => {
    e.preventDefault();              // zruší výchozí akci (odeslání)
    console.log(e.target);           // element zdroje
    console.log(e.type);             // "submit"
});

input.addEventListener("keydown", (e) => {
    console.log(e.key);              // "Enter", "a", "ArrowUp"
    console.log(e.ctrlKey);          // bool – byl stisknutý Ctrl?
});
```

### Bubbling (probublávání) a delegation

Událost se šíří **od cílového elementu nahoru** přes rodiče (bubbling). Toho lze využít pro **event delegation** – jeden listener na rodiči zachytí události všech potomků (efektivní pro dynamicky přidávané prvky).

```javascript
// Místo listeneru na každém <li> dáme jeden na <ul>
document.getElementById("seznam").addEventListener("click", (e) => {
    if (e.target.tagName === "LI") {
        console.log("Klik na položku:", e.target.textContent);
    }
});
```

`event.stopPropagation()` zastaví bubbling, `event.preventDefault()` zruší výchozí chování (např. odeslání formuláře, otevření odkazu).

## Timer API

JavaScript poskytuje **časovače** pro odložené nebo opakované volání funkcí. Všechny vrací ID, kterým lze časovač zrušit.

### `setTimeout` – jednorázové zpoždění

```javascript
const id = setTimeout(() => {
    console.log("Po 2 sekundách");
}, 2000);

clearTimeout(id);                    // zruší naplánovaný timeout
```

### `setInterval` – opakované volání

```javascript
const id = setInterval(() => {
    console.log("Každou sekundu");
}, 1000);

clearInterval(id);                   // zastaví opakování
```

### `requestAnimationFrame` – synchronizované s vykreslováním

Používá se pro **animace**. Volá se cca 60× za sekundu, synchronizovaně s refresh rate monitoru.

```javascript
function animate(timestamp) {
    // pohyb prvku
    requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

### Důležité: časovače nejsou přesné

JS běží na **single thread + event loop**. `setTimeout(fn, 100)` znamená „za **alespoň** 100 ms, jakmile bude thread volný". Když je hlavní thread blokovaný (těžký výpočet), čas se zpozdí.

## Fetch API – HTTP requesty z JavaScriptu

**Fetch API** je moderní způsob, jak z JS posílat HTTP requesty (nahrazuje starší `XMLHttpRequest`). Vrací **`Promise`**.

### Jednoduchý GET

```javascript
fetch("/api/users/42")
    .then(response => response.json())
    .then(user => {
        console.log(user.name);
    })
    .catch(err => console.error("Chyba:", err));
```

### POST s JSON tělem

```javascript
fetch("/api/users", {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
        "Authorization": "Bearer " + token
    },
    body: JSON.stringify({ jmeno: "Jan", vek: 20 })
})
    .then(res => res.json())
    .then(data => console.log(data));
```

### Async / await – modernější syntaxe

```javascript
async function nactiUzivatele() {
    try {
        const res = await fetch("/api/users");
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const users = await res.json();
        return users;
    } catch (err) {
        console.error("Chyba:", err);
    }
}
```

### Časté metody na `Response`

- **`response.ok`** – `true` pokud status 200–299,
- **`response.status`** – číselný HTTP status (200, 404, 500),
- **`response.json()`** – parsuje tělo jako JSON (vrací Promise),
- **`response.text()`** – tělo jako string,
- **`response.blob()`** – binární data (obrázky),
- **`response.headers.get("Content-Type")`** – HTTP hlavičky.

### CORS

**CORS (Cross-Origin Resource Sharing)** – prohlížeč **blokuje requesty z JS na jinou doménu**, pokud cílový server explicitně nepovolí přes hlavičku `Access-Control-Allow-Origin: *`. Bezpečnostní mechanismus proti zlomyslným skriptům.

## AJAX

**AJAX (Asynchronous JavaScript And XML)** – původní termín pro asynchronní načítání dat bez přenačtení stránky. Dnes se místo XML používá **JSON**. Místo `XMLHttpRequest` se píše **Fetch API**, ale princip zůstává: stránka si vyžádá kus dat, vykreslí ho, **bez full page reloadu**.

```javascript
// Klasický XMLHttpRequest (legacy)
const xhr = new XMLHttpRequest();
xhr.open("GET", "/api/users");
xhr.onload = () => {
    if (xhr.status === 200) console.log(JSON.parse(xhr.responseText));
};
xhr.send();
```

## JavaScript frameworky a knihovny

JavaScript ekosystém je obrovský – pro stavbu komplexních aplikací se používají frameworky / knihovny.

### Klientské (frontend)

#### React (knihovna)

- Vyvinul **Facebook (Meta)** v roce 2013.
- **Komponentový model** – UI rozdělené na znovupoužitelné komponenty.
- **JSX** – syntaxe kombinující HTML a JS.
- **Virtual DOM** – diff mezi minulým a novým stavem, efektivní rerender.
- **Hooks** (`useState`, `useEffect`, …) pro stav a side-effekty.
- Použití: SPA, web a mobilní aplikace (React Native).

```jsx
function Counter() {
    const [count, setCount] = useState(0);
    return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

#### Vue.js

- Vytvořil Evan You (2014).
- **Reaktivní data binding** – změna ve stavu se automaticky promítne do UI.
- Single File Components (`.vue` soubor s `<template>`, `<script>`, `<style>`).
- Mírně přívětivější křivka učení než React.
- Použití: Alibaba, GitLab, Nintendo.

#### Angular

- Google, plnohodnotný **framework** (na rozdíl od Reactu, který je jen knihovna).
- **TypeScript first** (typový kontrolní systém).
- **Two-way binding**, dependency injection, vestavěný router, formuláře.
- Používá se pro velké enterprise aplikace.

#### Svelte

- Moderní (2016), **kompiluje** komponenty do vanilla JS při buildu.
- Žádný runtime overhead, malý bundle.
- Velmi přívětivá syntaxe.

### Server-side (Node.js frameworky)

- **Express** – minimalistický, nejstarší (2010); základ mnoha dalších.
- **NestJS** – inspirovaný Angularem, dependency injection, TypeScript.
- **Next.js** – fullstack React framework (SSR + SSG + API routes).
- **Nuxt.js** – ekvivalent Next.js pro Vue.
- **Fastify** – rychlejší alternativa Expressu.

### Build a vývojářské nástroje

- **Vite** – moderní, velmi rychlý dev server a builder.
- **Webpack** – klasický bundler.
- **Babel** – transpiluje moderní JS na starší (kompatibilita s prohlížeči).
- **ESLint, Prettier** – linting a formátování kódu.
- **TypeScript** – statické typování pro JS, kompiluje se do JS.

### Knihovny pro běžné úkoly

- **jQuery** – kdysi standard, dnes nahrazený nativním DOM API.
- **Lodash** – utility funkce (`debounce`, `cloneDeep`, ...).
- **Axios** – HTTP klient (alternativa Fetch API, lepší interceptory).
- **Day.js / date-fns** – práce s datem.
- **Three.js** – 3D grafika v prohlížeči (WebGL).
- **D3.js** – datová vizualizace (grafy).

### Volba frameworku

Žádný framework není „nejlepší" – záleží na požadavcích, týmu a ekosystému:

- **Malý projekt** → vanilla JS nebo Svelte / Alpine.js,
- **Velká SPA** → React, Vue, Angular,
- **SEO + výkon** → Next.js (SSR/SSG),
- **Enterprise** → Angular nebo NestJS,
- **Real-time / streaming** → Node.js + Socket.io.
