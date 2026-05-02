# 19. Webový server a PHP

Otázka pokrývá **serverovou část webu**: webový server a skriptovací jazyk, **metody odeslání formuláře (GET / POST)**, validaci dat, **Sessions a Cookies**, PHP a práci s databází, **zabezpečení PHP aplikace** (nejčastější útoky), ukládání hesel, PHP framework a **MVC architekturu**.

## Webový server a skriptovací jazyk

### Webový server

**Webový server** je software, který přijímá HTTP požadavky od prohlížečů a posílá zpět odpovědi. Naslouchá na portech **80 (HTTP) / 443 (HTTPS)**.

**Nejpoužívanější webové servery:**

- **Apache HTTP Server** – nejstarší, modulární, konfigurace přes `.htaccess` a `httpd.conf`,
- **Nginx** – moderní, vysoký výkon, dobrý jako reverzní proxy a load balancer,
- **IIS (Internet Information Services)** – Microsoft, integrace s Windows Server a ASP.NET,
- **LiteSpeed**, **Caddy** (automatické HTTPS).

**Architektura zpracování:**

1. Server přijme HTTP request,
2. Pokud je URL **statický soubor** (HTML, CSS, JS, obrázek), vrátí ho přímo z disku,
3. Pokud je **dynamická stránka** (PHP, Python, Node), předá request **interpreteru / aplikaci** (PHP-FPM, WSGI, FastCGI),
4. Aplikace vygeneruje HTML, server ho pošle klientovi.

### Skriptovací jazyk

**Skriptovací jazyk** je interpretovaný programovací jazyk používaný k automatizaci úloh nebo generování obsahu.

#### Client-side jazyky (prohlížeč)

Provádějí se **v prohlížeči uživatele**. Umožňují interaktivitu bez komunikace se serverem.

- **JavaScript** – nejrozšířenější client-side jazyk; manipulace s DOM, validace formulářů, AJAX,
- **WebAssembly (Wasm)** – binární instrukční formát pro výkonné webové aplikace; kompatibilita s C/C++/Rust.

#### Server-side jazyky (server)

Provádějí se **na serveru** před odesláním výsledku klientovi. Generují dynamický obsah, komunikují s databází.

- **PHP** – jazyk specificky navržený pro web (WordPress, Drupal, Laravel),
- **Node.js** – JavaScript runtime pro server-side; Express, NestJS,
- **Python** – Django, Flask, FastAPI; vědecké aplikace,
- **Java** – Spring, Spring Boot; enterprise systémy,
- **C# / ASP.NET** – Microsoft ekosystém,
- **Ruby** – Ruby on Rails,
- **Go** – výkonné backend služby.

#### Klíčové rozdíly client-side vs. server-side

| Aspekt | Client-side | Server-side |
|---|---|---|
| **Provedení** | v prohlížeči uživatele | na serveru |
| **Výkon** | omezený zařízením uživatele | větší (server může být silný) |
| **Bezpečnost** | méně bezpečné (kód viditelný) | bezpečnější (kód skrytý) |
| **Přístup k DB** | nemá přímý | ano |
| **Odezva** | rychlá (lokálně) | latence kvůli síti |

**Moderní web kombinuje oba přístupy** – server generuje HTML a poskytuje API, client-side JS přidává interaktivitu (SPA – Single Page Application, PWA).

## Formuláře – metody POST a GET

HTTP definuje sadu metod; **pro formuláře se prakticky používají dvě**:

### GET

- **Parametry v URL** (`?name=Jan&age=20`),
- **Nemění stav serveru** (idempotentní),
- **Lze cachovat**, lze sdílet odkazem, ukládat do historie,
- **Limit na délku URL** (~2000 znaků),
- **Nevhodné pro citlivá data** – parametry jsou viditelné v URL i v server logech.
- Použití: **vyhledávání**, filtrování, čtení.

### POST

- **Parametry v těle požadavku** (HTTP body), ne v URL,
- **Mění stav serveru** (vytvoření, změna),
- **Necachovatelné**, neukládají se do historie,
- **Bez limitu** délky (resp. výrazně vyšší),
- Vhodné pro **citlivá data** (hesla), velká data a jakoukoli **změnu stavu**.
- Použití: **přihlášení, registrace, vytvoření objednávky, upload souborů**.

### Zpracování v PHP

```php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = $_POST['name'];
    $email = $_POST['email'];
} else {
    $search = $_GET['q'];
}
```

**Další HTTP metody** (`PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`) – běžně nejsou pro `<form>` použitelné v HTML přímo, ale v REST API přes JS (Fetch / AJAX) ano.

## Validace a sanitizace dat

**Data ze vstupů VŽDY validujeme**, a to **na obou stranách** (klient i server)!

- **Klient** = lepší UX (okamžitá zpětná vazba, žádný roundtrip).
- **Server** = jediná spolehlivá ochrana (klientskou validaci útočník snadno obejde).

### Validace

**Ověření správnosti a úplnosti dat.**

- Kontrola, zda je pole **vyplněné**,
- Kontrola **formátu** (e-mail, URL, telefon, regex),
- Ověření **délky** řetězce,
- Kontrola **rozsahu** čísel,
- Kontrola, že **hodnota je z očekávané sady** (allow-list).

### Sanitizace

**Sjednocení formátu a obrana proti útokům.**

- Ořezání mezer (`trim`),
- Převedení na malá písmena,
- Odstranění / escapování škodlivých znaků,
- Použití **prepared statements** pro SQL.

```php
// Validace + sanitizace
$name = trim($_POST['name']);
if (strlen($name) < 2) die("Jméno je příliš krátké");

$email = filter_var($_POST['email'], FILTER_SANITIZE_EMAIL);
if (!filter_var($email, FILTER_VALIDATE_EMAIL)) die("Neplatný e-mail");

$age = filter_var($_POST['age'], FILTER_VALIDATE_INT,
    ['options' => ['min_range' => 0, 'max_range' => 120]]);
```

## Sessions a Cookies

HTTP je **bezstavový protokol** – server si nepamatuje předchozí požadavky. Pro přihlášené uživatele a košíky je ale potřeba uchovávat stav. Řeší to **cookies a sessions**.

### Cookies

**Cookie** je malý textový řetězec, který **server pošle prohlížeči** v hlavičce `Set-Cookie`. Prohlížeč ho **u každého dalšího requestu posílá zpět** v hlavičce `Cookie`.

- **Uloženy v prohlížeči** (na disku nebo v paměti),
- Mají **doménu, cestu, expiraci**,
- Velikost limitována (~4 KB),
- **Bezpečnostní atributy:**
  - `HttpOnly` – cookie není přístupná z JavaScriptu (ochrana proti XSS),
  - `Secure` – posílá se jen přes HTTPS,
  - `SameSite=Strict/Lax/None` – ochrana proti CSRF (cookie se neposílá při cross-site requestech).

```php
// Nastavení cookie v PHP
setcookie("uzivatel", "Jan", time() + 3600, "/", "", true, true);
//        název       hodnota expirace path domain Secure HttpOnly

// Čtení
echo $_COOKIE["uzivatel"];
```

### Sessions

**Session** je **server-side** uložiště dat o konkrétním uživateli. Klient drží jen **session ID** (typicky v cookie `PHPSESSID`), data jsou na serveru (v souboru, Redis, databázi).

```php
session_start();
$_SESSION["uzivatel_id"] = 42;
$_SESSION["jmeno"] = "Jan";
// ... v jiném requestu:
session_start();
echo $_SESSION["jmeno"];
session_destroy();   // odhlášení
```

**Cookie vs. Session:**

| Aspekt | Cookie | Session |
|---|---|---|
| Uložení | klient (prohlížeč) | server |
| Velikost | ~4 KB | prakticky bez limitu |
| Bezpečnost | nižší (klient může změnit) | vyšší (klient má jen ID) |
| Životnost | nastavitelná (i roky) | typicky konec prohlížení |
| Použití | preference, tracking, „zůstat přihlášen" | přihlášení, košík, dočasná data |

### JWT (JSON Web Tokens)

Alternativa session cookies pro **stateless API**. Token obsahuje JSON s daty o uživateli a je **digitálně podepsán** (server pak token jen ověří podpisem, nemusí udržovat session storage).

```javascript
// Vytvoření při přihlášení
const token = jwt.sign({ userId: user.id }, 'secret', { expiresIn: '1h' });

// Ověření při každém požadavku
const decoded = jwt.verify(token, 'secret');
```

Token má 3 části: **header.payload.signature** (Base64).

## PHP a práce s databází

PHP je **nejpoužívanější server-side jazyk pro web** (WordPress, Wikipedia, Facebook v začátcích). Skriptovací, dynamicky typovaný, primárně pro web.

PHP nabízí několik způsobů, jak pracovat s databázemi:

- **MySQLi** – konkrétní rozhraní pro **MySQL/MariaDB**,
- **PDO (PHP Data Objects)** – **flexibilní rozhraní** podporující více DB (MySQL, PostgreSQL, SQLite, Oracle, MSSQL).

### Příklad PDO

```php
try {
    $dbh = new PDO('mysql:host=localhost;dbname=eshop;charset=utf8mb4',
                   $username, $password);
    $dbh->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

    foreach ($dbh->query('SELECT * FROM users') as $row) {
        print_r($row);
    }
    $dbh = null;   // ukončení spojení
} catch (PDOException $e) {
    echo "DB chyba: " . $e->getMessage();
}
```

### Prepared statements (parametrizované dotazy)

**Klíčová obrana proti SQL injection.** Hodnoty se předávají odděleně od dotazu, databáze je nikdy neinterpretuje jako kód.

```php
$stmt = $dbh->prepare("SELECT * FROM users WHERE email = :email");
$stmt->bindParam(':email', $email);
$stmt->execute();
$user = $stmt->fetch(PDO::FETCH_ASSOC);
```

## Webové útoky a ochrana

### SQL Injection

**Vložení škodlivého SQL kódu do vstupu**, který se spustí na serveru. Útočník může číst, měnit, nebo mazat data.

**Nebezpečný kód:**

```php
// ŠPATNĚ
$query = "SELECT * FROM users WHERE name = '" . $_POST['name'] . "'";
// vstup: ' OR '1'='1 → vrátí všechny uživatele
```

**Obrana:**

- **Prepared statements** (parametrizované dotazy) – primární ochrana,
- Sanitizace a validace vstupů,
- **Princip nejmenších oprávnění** pro DB uživatele aplikace.

### XSS (Cross-Site Scripting)

**Podstrčení vlastního JavaScriptu**, který se vykoná v prohlížeči ostatních uživatelů. Krádež cookies, phishing, defacement.

**Tři typy:**

- **Stored XSS** – skript je uložený v DB (komentář s `<script>`),
- **Reflected XSS** – skript je v URL parametru (`?q=<script>...</script>`),
- **DOM-based XSS** – skript zneužívá klientský JS.

**Obrana:**

- **Escapování výstupu** podle kontextu (`htmlspecialchars()` v PHP),
- Použití `innerText` místo `innerHTML` v JS,
- **Content Security Policy (CSP)** – HTTP hlavička omezující zdroje skriptů,
- `HttpOnly` cookies (skript je nemůže přečíst).

### CSRF (Cross-Site Request Forgery)

**Útok, který nutí přihlášeného uživatele vykonat nežádoucí akci** na webu, kde má aktivní session. Útočník připraví web, který automaticky odešle formulář na cílový web pomocí oběti (cookie session se přidá automaticky).

**Obrana:**

- **CSRF tokeny** – náhodný unikátní token v každém formuláři, server jej ověří,
- **`SameSite` cookie atribut** – cookie se neposílá při cross-site requestech,
- Ověření **`Referer` / `Origin` hlavičky**.

```php
// Laravel: @csrf směrnice automaticky vloží skrytý token
<form method="POST" action="/profile">
    @csrf
    <input name="name">
    <button type="submit">Uložit</button>
</form>
```

### Brute Force

Útočník zkouší **různé kombinace hesel**, dokud nenajde správné.

**Obrana:**

- **Omezení počtu pokusů** o přihlášení (rate limiting, account lockout),
- **CAPTCHA** po několika neúspěšných pokusech,
- **Silné heslové politiky** (délka, komplexita),
- **MFA / 2FA**.

### Další útoky

- **Session hijacking** – krádež session ID (řešení: HTTPS, HttpOnly, regenerace ID po loginu),
- **Path traversal** (`../../etc/passwd`) – obrana: validace cest, nepřipouštět `..`,
- **File upload** – validovat typ a velikost; ukládat mimo webroot, přejmenovat.

## Ukládání hesel

**Hesla NIKDY neukládáme v čisté podobě.** I při úniku databáze musí útočník stále heslo „zlomit".

### Hashování

**Hashovací funkce** je **jednosměrná** matematická funkce: vstup → fixní výstup, ze kterého **nelze rekonstruovat originál**. Vhodné funkce pro hesla:

- **bcrypt** – navržen specificky pro hesla, pomalý (proti brute force),
- **Argon2** – modernější, vítěz Password Hashing Competition,
- **scrypt** – odolný proti útokům přes specializovaný HW.

**Nevhodné pro hesla:** MD5, SHA-1, SHA-256 (jsou rychlé a optimalizované pro jiné účely).

### Sůl (salt)

**Náhodná data přidaná k heslu před hashováním.** Zaručí, že **stejné heslo má pokaždé jiný hash** (dva uživatelé se stejným heslem `123456` mají různé hashe). Sůl se ukládá společně s hashem.

**Bez soli:** útočník použije **rainbow tables** (předpočítané hashe běžných hesel).

### PHP – `password_hash` a `password_verify`

```php
// Při registraci
$hash = password_hash($password, PASSWORD_BCRYPT);
// uložit $hash do DB

// Při přihlášení
if (password_verify($password, $hashFromDB)) {
    echo "OK";
}
```

PHP automaticky generuje sůl a ukládá ji do hashe. `password_hash` je doporučený moderní způsob.

### Příklad bcrypt v Node.js

```javascript
const bcrypt = require('bcrypt');
const hash = await bcrypt.hash('myPlaintextPassword', 10);  // 10 rounds
const valid = await bcrypt.compare('myPlaintextPassword', hash);
```

## Frameworky

**Framework** poskytuje **předdefinovanou strukturu a sadu nástrojů**, které usnadňují vývoj webových aplikací: routování URL, ORM pro DB, šablonovací systém, autentizaci, testování, validaci.

**Příklady populárních frameworků:**

| Jazyk | Framework |
|---|---|
| **PHP** | **Laravel**, Symfony, Nette, Slim |
| **JavaScript / Node.js** | Express, NestJS, Next.js, Fastify |
| **Python** | Django, Flask, FastAPI |
| **Ruby** | Ruby on Rails |
| **Java** | Spring Boot, Quarkus |
| **C# / .NET** | ASP.NET Core |
| **Go** | Gin, Echo, Fiber |

### Příklad Laravel (PHP)

```php
// routes/web.php
Route::get('/users/{id}', [UserController::class, 'show']);

// app/Http/Controllers/UserController.php
class UserController extends Controller {
    public function show($id) {
        $user = User::findOrFail($id);
        return view('users.show', ['user' => $user]);
    }
}

// resources/views/users/show.blade.php
<h1>{{ $user->name }}</h1>
```

### Příklad Express (Node.js)

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Hello World!');
});

app.listen(3000);
```

## Architektura MVC

**MVC (Model–View–Controller)** je architektonický vzor, který **rozděluje logiku aplikace do tří odpovědností**. Zlepšuje přehlednost, organizaci, údržbu a budoucí rozšíření.

- **Model** – **zpracování dat** a business logika; práce s databází (entity, repository).
- **View** – **prezentační vrstva**; jak se data zobrazí (HTML šablony, JSON odpověď).
- **Controller** – **řízení toku** mezi Modelem a View; přijme HTTP request, načte data z modelu, předá View.

**Tok requestu v MVC:**

```
HTTP request → Router → Controller → Model (DB) → Controller → View → HTTP response
```

### Příklad konkrétní operace

Uživatel klikne na `/produkty/42`:

1. **Router** namapuje URL na `ProduktController@detail`.
2. **Controller** zavolá Model: `$produkt = Produkt::find(42)`.
3. **Model** načte data z DB.
4. **Controller** předá data šabloně: `return view('produkt.detail', $produkt)`.
5. **View** vyrenderuje HTML s daty.

### Variantní architektury

- **MVVM (Model-View-ViewModel)** – ještě více oddělené odpovědnosti, ViewModel obstarává prezentační stav (Vue.js, Angular).
- **MVP (Model-View-Presenter)** – Presenter místo Controlleru, View je pasivní.
- **REST API** – jen Model + Controller, View je nahrazena JSON serializací; konzument je samostatný frontend (SPA).

## JavaScript a DOM (klientská strana)

**JavaScript** je nejrozšířenější programovací jazyk pro vývoj webových aplikací – běží jak v prohlížeči, tak na serveru (Node.js).

### DOM (Document Object Model)

**DOM** je **stromová struktura**, která reprezentuje HTML dokument v paměti prohlížeče. Každý element má rodiče (parent) a potomky (children). JavaScript může DOM **číst i měnit** za běhu.

```javascript
const heading = document.getElementById("nadpis");
heading.textContent = "Nový text";
heading.style.color = "red";
```

### AJAX a Fetch API

**AJAX (Asynchronous JavaScript And XML)** – asynchronní načítání dat. Dnes se místo XML používá hlavně **JSON**. Stránka si vyžádá jen kus dat, ne celou novou stránku → plynulé UX.

```javascript
fetch('/api/users/42')
    .then(res => res.json())
    .then(user => {
        document.getElementById('jmeno').textContent = user.name;
    });
```

## Bezstavový protokol HTTP – shrnutí

**HTTP je bezstavový (stateless)** – každý požadavek je zpracován **samostatně a nezávisle** na ostatních. Server **neuchovává žádné informace o předchozích požadavcích**.

**Charakteristiky:**

- **Nezávislost požadavků** – server si nepamatuje historii,
- **Škálovatelnost** – snadné rozšíření (load balancery jen rozhazují požadavky),
- **Jednoduchost implementace** – server se nemusí starat o stav klienta.

**Jak řešit přihlášení a stav:** session cookies (server si pamatuje stav podle ID), JWT tokeny, OAuth.
