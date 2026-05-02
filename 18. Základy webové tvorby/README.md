# 18. Základy webové tvorby

Otázka pokrývá **základy klientské části webu**: komunikaci webového serveru s prohlížečem, definici frameworku pro statický web, **HTML** (rozdělení tagů, sémantické a bezvýznamové prvky, formuláře) a **CSS** (selektory, pozicování, responzivita, grid a flexbox).

## Komunikace webového serveru s prohlížečem

Web stojí na **klient-server architektuře** a protokolu **HTTP / HTTPS**. Prohlížeč (klient) si vyžádá zdroj, server odpoví HTML/CSS/JS/obrázky.

**Průběh načtení stránky:**

1. **DNS dotaz** – prohlížeč přeloží `example.com` → IP adresu.
2. **TCP / TLS handshake** – naváže se spojení (port 80 pro HTTP, 443 pro HTTPS); u HTTPS se navíc dohodne TLS šifrování.
3. **HTTP request** – prohlížeč pošle požadavek `GET /index.html HTTP/1.1` s hlavičkami (Host, User-Agent, Accept, Cookie).
4. **HTTP response** – server odpoví status kódem (200 OK, 301 Redirect, 404 Not Found, 500 Server Error), hlavičkami (Content-Type, Content-Length, Set-Cookie) a tělem (HTML).
5. **Render** – prohlížeč parsuje HTML, dohledá další zdroje (CSS, JS, obrázky) a každý si vyžádá samostatným requestem; sestaví **DOM strom** + **CSSOM** → **render tree** → layout → paint.
6. **JS** – pokud má stránka skripty, spustí je (může změnit DOM, načíst další data přes AJAX/Fetch).

**HTTP metody:**

| Metoda | Použití |
|---|---|
| `GET` | čtení dat (parametry v URL) |
| `POST` | odesílání dat (formuláře, vytváření) |
| `PUT` | nahrazení / aktualizace |
| `PATCH` | částečná aktualizace |
| `DELETE` | smazání zdroje |
| `HEAD` | jen hlavičky bez těla |

**Statický vs. dynamický web:**

- **Statický web** – server vrací **předem připravené soubory** (HTML, CSS, obrázky). Stejný obsah pro všechny návštěvníky. Rychlý, levný hosting, snadno cachovatelný.
- **Dynamický web** – server **generuje HTML za běhu** podle dat (PHP, Node.js, Python). Personalizovaný obsah, formuláře, login.

## Framework pro statický web (Static Site Generator)

**Statický generátor (SSG)** je nástroj, který v build čase **z šablon, obsahových souborů (Markdown) a dat vygeneruje hotové statické HTML soubory**. Výsledek se nasadí na CDN nebo prostý webhosting bez backendu.

**Výhody:**

- **Rychlost** – HTML soubory se servírují přímo, žádné generování na požádání,
- **Bezpečnost** – žádná databáze, žádné PHP/SQL injekce,
- **Levný hosting** – stačí Netlify, Vercel, GitHub Pages, S3 (často zdarma),
- **Verzování v Gitu** – obsah jako kód.

**Populární SSG:**

- **Jekyll** (Ruby) – nejstarší, používá GitHub Pages,
- **Hugo** (Go) – velmi rychlý,
- **Next.js / Astro** (JS) – kombinace SSG, SSR a klientského JS,
- **Gatsby** (React),
- **Eleventy / 11ty** (JS) – jednoduchý.

**Architektura JAMstack** – **J**avaScript + **A**PIs + **M**arkup. Frontend je statický, dynamické funkce zajišťují externí API a serverless funkce.

## HTML – HyperText Markup Language

**HTML** je **značkovací jazyk** pro strukturu webových stránek. Aktuální verze **HTML5** (2014). Není to programovací jazyk – říká, **co která část stránky znamená**, ne jak se má počítat.

**Základní struktura dokumentu:**

```html
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Titulek stránky</title>
    <link rel="stylesheet" href="styl.css">
</head>
<body>
    <h1>Nadpis</h1>
    <p>Odstavec textu.</p>
    <script src="skript.js"></script>
</body>
</html>
```

**Doctype** `<!DOCTYPE html>` říká prohlížeči, že jde o HTML5 dokument, ať ho nezpracuje v *quirks mode*.

### Rozdělení tagů

- **Párové** – mají otevírací i zavírací tag: `<div>obsah</div>`, `<p>...</p>`, `<a href="..">odkaz</a>`.
- **Nepárové (samouzavírající)** – nemají obsah a nezavírají se: `<img>`, `<br>`, `<hr>`, `<input>`, `<meta>`. V XHTML se píší jako `<img />`.
- **Block-level** prvky – berou celou šířku, začínají na novém řádku: `<div>`, `<h1>`–`<h6>`, `<p>`, `<section>`.
- **Inline** prvky – jen tolik, kolik potřebují, nezalomí řádek: `<span>`, `<a>`, `<strong>`, `<em>`, `<img>`.

### Sémantické prvky stránky

HTML5 přineslo **sémantické tagy**, které mají **konkrétní význam** (na rozdíl od bezvýznamového `<div>`). Pomáhají SEO, čtečkám pro nevidomé a strukturování dokumentu.

| Tag | Význam |
|---|---|
| `<header>` | hlavička stránky/sekce (logo, nav) |
| `<nav>` | navigace (menu) |
| `<main>` | hlavní obsah stránky (jeden na stránce) |
| `<article>` | samostatný článek / příspěvek |
| `<section>` | tematická sekce v obsahu |
| `<aside>` | postranní obsah (sidebar, související články) |
| `<footer>` | patička stránky/sekce |
| `<figure>` + `<figcaption>` | obrázek s popiskem |
| `<time>` | datum / čas (`datetime` atribut) |
| `<address>` | kontaktní údaje |

### Bezvýznamové prvky

- **`<div>`** – generický **block-level** kontejner. Žádný sémantický význam, používá se pro **stylování a layout**.
- **`<span>`** – generický **inline** kontejner. Pro stylování části textu.

Používají se, když **žádný sémantický tag nesedí**. V moderním HTML5 se ale primárně volí sémantické alternativy.

### Formuláře

**Formulář** umožňuje uživateli zadat data a odeslat je serveru.

```html
<form action="/zpracuj" method="POST">
    <label for="jmeno">Jméno:</label>
    <input type="text" id="jmeno" name="jmeno" required>

    <label for="email">E-mail:</label>
    <input type="email" id="email" name="email" required>

    <button type="submit">Odeslat</button>
</form>
```

**Atributy `<form>`:** `action` (URL pro odeslání), `method` (`GET`/`POST`), `enctype` (`multipart/form-data` pro upload souborů).

#### Typy `<input>`

| Typ | Popis |
|---|---|
| `text` | univerzální textové pole |
| `password` | text se skrytým vstupem |
| `email` | e-mail (validace, klávesnice na mobilu) |
| `url` | URL adresa |
| `tel` | telefonní číslo |
| `number` | číslo (`min`, `max`, `step`) |
| `range` | posuvník |
| `date` / `time` / `datetime-local` | datum / čas |
| `color` | výběr barvy |
| `search` | vyhledávací pole |
| `checkbox` | zaškrtávací (vícero voleb) |
| `radio` | rádio (jedna z možností) |
| `file` | nahrání souboru |
| `hidden` | skryté pole |
| `submit` / `reset` / `button` | akční tlačítka |

**Další prvky:** `<textarea>` (víceřádkový text), `<select>` + `<option>` (rozbalovací seznam), `<label>` (popisek), `<fieldset>` + `<legend>` (skupina polí).

**Validace:**

- atributy `required`, `min`, `max`, `pattern`, `minlength`, `maxlength`,
- prohlížeč automaticky odmítne odeslání, pokud validace neprojde.

## XML, xHTML – pro úplnost

- **XML (eXtensible Markup Language)** – flexibilní značkovací jazyk pro **přenos a ukládání dat**, ne pro zobrazení. Uživatel si definuje vlastní tagy. Striktní (case-sensitive, povinné uzavírání). Validace přes **DTD / XSD**. Použití: SOAP webové služby, konfigurační soubory, RSS.
- **xHTML** – HTML dodržující pravidla XML (striktní, atributy v uvozovkách, povinné uzavírání). Dnes spíše historické – HTML5 je dominantní.

**HTML × XML – rozdíl:** HTML zobrazuje, XML přenáší data; HTML má pevnou sadu tagů, XML uživatel definuje vlastní.

## CSS – Cascading Style Sheets

**CSS** je jazyk pro **vzhled stránky**. Říká, jak prvky vypadají (barva, velikost, pozice). Aktuální **CSS3**.

**Princip kaskádování a specificity:**

- **Čím níž v dokumentu, tím vyšší priorita** (později definované přebíjí dříve definované při stejné specificitě).
- **Čím specifičtější selektor, tím vyšší priorita** (`#id` > `.trida` > `tag`).
- **`!important`** – přebije všechno (používat výjimečně).

**Tři způsoby zápisu:**

```html
<!-- 1. Externí soubor (doporučeno) -->
<link rel="stylesheet" href="styl.css">

<!-- 2. V <head> -->
<style>p { color: red; }</style>

<!-- 3. Inline atribut (nejméně doporučeno) -->
<p style="color: red;">text</p>
```

### Selektory

| Selektor | Význam |
|---|---|
| `*` | všechny prvky |
| `tag` | všechny prvky daného tagu (`div`, `p`) |
| `.trida` | prvky s danou třídou |
| `#id` | prvek s daným ID |
| `tag.trida` | tagy s konkrétní třídou |
| `div p` | všechny `<p>` uvnitř `<div>` (potomci v libovolné hloubce) |
| `div > p` | jen přímí potomci `<p>` divu |
| `div + p` | první `<p>` hned za `<div>` (sourozenec) |
| `p ~ img` | všechny `<img>` po `<p>` ve stejném rodiči |
| `[attr="hodnota"]` | atributy (`input[type="text"]`) |
| `:hover`, `:focus`, `:nth-child(2n)` | pseudotřídy |
| `::before`, `::after` | pseudoelementy |

**Sekvencování:** `.trida1.trida2` = prvky, které mají **obě** třídy zároveň.

### Box model

Každý prvek je obdélník složený z:

- **content** – samotný obsah (text, obrázek),
- **padding** – vnitřní mezera (mezi obsahem a okrajem),
- **border** – rámeček,
- **margin** – vnější mezera (mezi prvkem a okolím).

**`box-sizing: border-box;`** – padding a border se započítají do nastavené šířky (intuitivnější, dnes standard).

### Pozicování prvků

| `position` | Chování |
|---|---|
| `static` | výchozí; prvek je v normálním toku |
| `relative` | jako static, ale lze posunout přes `top/left` |
| `absolute` | vyjmutý z toku, pozice vůči nejbližšímu pozicovanému předku |
| `fixed` | vůči viewportu (zůstává při scrollování) |
| `sticky` | jako relative, dokud nedosáhne určité pozice → pak fixed |

**Vlastnosti:** `top`, `right`, `bottom`, `left`, `z-index`.

### Responzivita

**Responzivní design** = stránka se přizpůsobí velikosti obrazovky.

**Klíčové techniky:**

- **`<meta name="viewport">`** – nutný v `<head>`,
- **Média dotazy (media queries):**

```css
/* Mobile-first přístup */
.container { width: 100%; }

@media (min-width: 768px) {
    .container { width: 750px; }
}
@media (min-width: 1200px) {
    .container { width: 1170px; }
}
```

- **Relativní jednotky** – `%`, `em`, `rem`, `vw`, `vh` místo pevných pixelů,
- **Flexibilní obrázky** – `max-width: 100%; height: auto;`,
- **Mobile-first design** – nejdřív design pro malé obrazovky, pak rozšiřujeme pro větší.

### Flexbox – jednorozměrný layout

**`display: flex;`** vytvoří flexibilní kontejner. Ideální pro **rozvržení v jedné dimenzi** (řádek nebo sloupec).

**Klíčové vlastnosti:**

- **`flex-direction`** – směr hlavní osy: `row` (default), `column`, `row-reverse`, `column-reverse`,
- **`justify-content`** – zarovnání podél hlavní osy: `flex-start`, `center`, `flex-end`, `space-between`, `space-around`, `space-evenly`,
- **`align-items`** – zarovnání podél vedlejší osy: `stretch` (default), `flex-start`, `center`, `flex-end`, `baseline`,
- **`flex-wrap`** – zalamování: `nowrap` (default), `wrap`,
- **`gap`** – mezera mezi prvky.

**Na flex položkách:**

- `flex-grow`, `flex-shrink`, `flex-basis` (zkratka `flex: 1 1 auto`),
- `align-self` – přebije `align-items` pro konkrétní prvek,
- `order` – změní vizuální pořadí.

```css
.container {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
}
.item { flex: 1; }
```

### Grid – dvourozměrný layout

**`display: grid;`** vytvoří **mřížku se sloupci a řádky**. Pro **dvourozměrné rozvržení**.

**Klíčové vlastnosti:**

- **`grid-template-columns`** / **`grid-template-rows`** – definice mřížky:
  - `grid-template-columns: 1fr 2fr 1fr;` (frakce volného prostoru),
  - `grid-template-columns: repeat(3, 1fr);`,
  - `grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));` (responzivní auto-grid),
- **`gap`** (`row-gap`, `column-gap`) – mezery mezi buňkami,
- **`grid-column`** / **`grid-row`** – umístění konkrétního prvku přes víc sloupců/řádků,
- **`grid-template-areas`** – pojmenované oblasti pro layout.

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
.featured {
    grid-column: span 2;   /* zabere 2 sloupce */
}
```

**Flex vs. Grid:**

- **Flex** – jednorozměrný layout (řádek nebo sloupec), prvky se přirozeně zalamují,
- **Grid** – dvourozměrný layout (řádky i sloupce současně), přesné umístění prvků.

## CSS frameworky a preprocesory

### Bootstrap

**Bootstrap** je populární front-endový framework pro responzivní weby (vytvořen Twitterem). Nabízí:

- **Mřížkový systém** (12 sloupců) pro responzivní layout,
- **Předpřipravené komponenty** – tlačítka, navigace, modály, formuláře, karusely,
- **JavaScriptové komponenty** pro interaktivitu,
- **Snadnou integraci** přes CDN.

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5/dist/css/bootstrap.min.css" rel="stylesheet">

<div class="container">
    <button class="btn btn-primary">Click me</button>
</div>
```

### Tailwind CSS

**Tailwind** je **utility-first** framework. Místo komponent poskytuje **utility třídy** (jedna vlastnost = jedna třída).

```html
<button class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
    Click me
</button>
```

**Výhody:** flexibilita, malé výstupy (PurgeCSS odstraní nepoužité třídy), žádná unifikovaná „bootstrap" estetika.

**Nevýhody:** dlouhé `class` v HTML, strmější křivka učení.

### LESS a Sass (CSS preprocesory)

**Preprocesor** rozšiřuje CSS o programátorské funkce: **proměnné, zanořování, mixiny, funkce**. Před nasazením se kompiluje do běžného CSS.

**LESS:**

```less
@primary: #4D926F;
.container {
    color: @primary;
    .header { background: @primary; }   // zanořování
}
```

**Sass / SCSS:**

```scss
$primary: #333;
.container {
    color: $primary;
    .header { background: $primary; }
    @mixin shadow { box-shadow: 0 2px 4px rgba(0,0,0,.1); }
}
```

**Sass × LESS:** Sass má bohatší funkce (kontrolní struktury, lepší dědičnost přes `@extend`); LESS je jednodušší a má syntaxi blíže CSS.

## Doporučená struktura statického webu

```
mujweb/
├── index.html
├── about.html
├── css/
│   ├── reset.css
│   ├── main.css
│   └── responsive.css
├── js/
│   └── main.js
├── images/
│   ├── logo.svg
│   └── hero.jpg
└── fonts/
    └── ...
```

**Best practices:**

- **Sémantický HTML** – pomáhá SEO a přístupnosti,
- **Externí CSS a JS** (cachovatelné),
- **`<meta viewport>`** v každém dokumentu,
- **Alt texty u obrázků** (`<img alt="Popis">`),
- **Optimalizované obrázky** (WebP, AVIF, lazy loading `loading="lazy"`),
- **Validace** přes [W3C Validator](https://validator.w3.org/).
