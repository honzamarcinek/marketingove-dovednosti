# Implementace Google Tag Manageru — reference

Podrobný průvodce implementací měření přes Google Tag Manager.

## Obsah
- Struktura kontejneru (značky, spouštěče, proměnné)
- Konvence pojmenování
- Vzory data layer
- Běžné konfigurace značek (konfigurační značka GA4, značka události GA4, Facebook pixel)
- Náhled a ladění
- Pracovní prostory a verzování
- Správa souhlasů
- Pokročilé vzory (řazení značek, výjimky, vlastní proměnné JavaScriptu)

## Struktura kontejneru

### Značky (tags)

Značky jsou úryvky kódu, které se spustí, když nastane spouštěč.

**Běžné typy značek:**
- GA4 Configuration (základní nastavení)
- GA4 Event (vlastní události)
- Google Ads Conversion
- Facebook Pixel
- LinkedIn Insight Tag
- Custom HTML (pro další pixely, např. retargetingový nebo konverzní kód Skliku)

### Spouštěče (triggers)

Spouštěče určují, kdy se značky spustí.

**Vestavěné spouštěče:**
- Zobrazení stránky: All Pages, DOM Ready, Window Loaded
- Kliknutí: All Elements, Just Links
- Odeslání formuláře
- Hloubka posouvání (Scroll Depth)
- Časovač
- Viditelnost prvku

**Vlastní spouštěče:**
- Custom Event (z dataLayer)
- Skupiny spouštěčů (více podmínek)

### Proměnné (variables)

Proměnné zachytávají dynamické hodnoty.

**Vestavěné (zapni podle potřeby):**
- Click Text, Click URL, Click ID, Click Classes
- Page Path, Page URL, Page Hostname
- Referrer
- Form Element, Form ID

**Uživatelem definované:**
- Proměnné data layer
- Proměnné JavaScriptu
- Vyhledávací tabulky (lookup tables)
- Tabulky regulárních výrazů (RegEx tables)
- Konstanty

---

## Konvence pojmenování

### Doporučený formát

```
[Typ] - [Popis] - [Detail]

Značky:
GA4 - Event - Signup Completed
GA4 - Config - Base Configuration
FB - Pixel - Page View
HTML - LiveChat Widget

Spouštěče:
Click - CTA Button
Submit - Contact Form
View - Pricing Page
Custom - signup_completed

Proměnné:
DL - user_id
JS - Current Timestamp
LT - Campaign Source Map
```

Názvy v kontejneru můžeš psát i česky, hlavně je drž v celém týmu jednotně a bez diakritiky, pokud kontejner spravují i zahraniční kolegové nebo agentury.

---

## Vzory data layer

### Základní struktura

```javascript
// Inicializace (v <head> před GTM)
window.dataLayer = window.dataLayer || [];

// Odeslání události
dataLayer.push({
  'event': 'event_name',
  'property1': 'value1',
  'property2': 'value2'
});
```

### Data při načtení stránky

```javascript
// Nastav při načtení stránky (před kontejnerem GTM)
window.dataLayer = window.dataLayer || [];
dataLayer.push({
  'pageType': 'product',
  'contentGroup': 'products',
  'user': {
    'loggedIn': true,
    'userId': '12345',
    'userType': 'premium'
  }
});
```

### Odeslání formuláře

```javascript
document.querySelector('#contact-form').addEventListener('submit', function() {
  dataLayer.push({
    'event': 'form_submitted',
    'formName': 'contact',
    'formLocation': 'footer'
  });
});
```

### Kliknutí na tlačítko

```javascript
document.querySelector('.cta-button').addEventListener('click', function() {
  dataLayer.push({
    'event': 'cta_clicked',
    'ctaText': this.innerText,
    'ctaLocation': 'hero'
  });
});
```

### E-commerce události

```javascript
// Zobrazení produktu
dataLayer.push({ ecommerce: null }); // Vyčištění předchozích dat
dataLayer.push({
  'event': 'view_item',
  'ecommerce': {
    'items': [{
      'item_id': 'SKU123',
      'item_name': 'Product Name',
      'price': 99.99,
      'item_category': 'Category',
      'quantity': 1
    }]
  }
});

// Přidání do košíku
dataLayer.push({ ecommerce: null });
dataLayer.push({
  'event': 'add_to_cart',
  'ecommerce': {
    'items': [{
      'item_id': 'SKU123',
      'item_name': 'Product Name',
      'price': 99.99,
      'quantity': 1
    }]
  }
});

// Nákup
dataLayer.push({ ecommerce: null });
dataLayer.push({
  'event': 'purchase',
  'ecommerce': {
    'transaction_id': 'T12345',
    'value': 99.99,
    'currency': 'USD',
    'tax': 5.00,
    'shipping': 10.00,
    'items': [{
      'item_id': 'SKU123',
      'item_name': 'Product Name',
      'price': 99.99,
      'quantity': 1
    }]
  }
});
```

Pro české e-shopy používej `'currency': 'CZK'` a rozhodni se, zda `value` posíláš s DPH, nebo bez — hlavně konzistentně napříč GA4, Google Ads a Skliku.

---

## Běžné konfigurace značek

### Konfigurační značka GA4

**Typ značky:** Google Analytics: GA4 Configuration

**Nastavení:**
- Measurement ID: G-XXXXXXXX
- Send page view: zaškrtnuto (pro zobrazení stránek)
- User Properties: přidej dimenze na úrovni uživatele

**Spouštěč:** All Pages (při použití Consent Mode ideálně Consent Initialization / Initialization podle nastavení CMP)

### Značka události GA4

**Typ značky:** Google Analytics: GA4 Event

**Nastavení:**
- Configuration Tag: vyber svou konfigurační značku
- Event Name: {{DL - event_name}} nebo pevná hodnota
- Event Parameters: přidej parametry z dataLayer

**Spouštěč:** Custom Event se shodou názvu události

### Facebook Pixel - základ

**Typ značky:** Custom HTML

```html
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

**Spouštěč:** All Pages (v EU až po udělení souhlasu s marketingovými cookies)

### Facebook Pixel - událost

**Typ značky:** Custom HTML

```html
<script>
  fbq('track', 'Lead', {
    content_name: '{{DL - form_name}}'
  });
</script>
```

**Spouštěč:** Custom Event - form_submitted

---

## Náhled a ladění

### Režim náhledu

1. V GTM klikni na „Preview“
2. Zadej URL webu
3. Otevře se ladicí panel GTM (Tag Assistant)

**Co kontrolovat:**
- Značky spuštěné při této události
- Nespuštěné značky (a proč)
- Proměnné a jejich hodnoty
- Obsah data layer
- Stav souhlasu (záložka Consent) před a po volbě v cookie liště

### Tipy pro ladění

**Značka se nespouští:**
- Zkontroluj podmínky spouštěče
- Ověř odeslání do data layer
- Zkontroluj řazení značek
- Zkontroluj, zda značku neblokuje chybějící souhlas

**Špatná hodnota proměnné:**
- Zkontroluj strukturu data layer
- Ověř cestu k proměnné (vnořené objekty)
- Zkontroluj načasování (data ještě nemusí existovat)

**Vícenásobné spuštění:**
- Zkontroluj jedinečnost spouštěče
- Hledej duplicitní značky
- Zkontroluj možnosti spouštění značky

---

## Pracovní prostory a verzování

### Pracovní prostory

Pro týmovou spolupráci používej pracovní prostory:
- Výchozí pracovní prostor pro produkci
- Samostatné pracovní prostory pro velké změny
- Až budou připravené, slouč je

### Správa verzí

**Osvědčené postupy:**
- Každou verzi výstižně pojmenuj
- Přidej poznámky vysvětlující změny
- Před publikováním změny zkontroluj
- Měj poznamenanou produkční verzi

**Příklad poznámek k verzi:**
```
v15: Přidáno měření konverze nákupu
- Nová značka: GA4 - Event - Purchase
- Nový spouštěč: Custom Event - purchase
- Nové proměnné: DL - transaction_id, DL - value
- Otestováno: Chrome, Safari, mobil
```

---

## Správa souhlasů

### Integrace Consent Mode

```javascript
// Výchozí stav (před udělením souhlasu)
gtag('consent', 'default', {
  'analytics_storage': 'denied',
  'ad_storage': 'denied'
});

// Aktualizace po udělení souhlasu
function grantConsent() {
  gtag('consent', 'update', {
    'analytics_storage': 'granted',
    'ad_storage': 'granted'
  });
}
```

### Consent Mode v2 (povinné pro uživatele v EHP)

Ukázka výše pokrývá jen původní dva signály. Pro EHP Google vyžaduje Consent Mode v2, který přidává `ad_user_data` (souhlas s odesíláním uživatelských dat Googlu pro reklamu) a `ad_personalization` (souhlas s personalizovanou reklamou a remarketingem):

```javascript
// Výchozí stav v2 — nastav ve značce typu Consent Initialization nebo před načtením GTM
gtag('consent', 'default', {
  'ad_storage': 'denied',
  'ad_user_data': 'denied',
  'ad_personalization': 'denied',
  'analytics_storage': 'denied',
  'wait_for_update': 500
});

// Aktualizace podle kategorií, které uživatel v cookie liště povolil
gtag('consent', 'update', {
  'analytics_storage': 'granted',     // kategorie „analytické“
  'ad_storage': 'granted',            // kategorie „marketingové“
  'ad_user_data': 'granted',
  'ad_personalization': 'granted'
});
```

- Mapuj kategorie z cookie lišty na signály jasně: analytické → `analytics_storage`; marketingové → `ad_storage`, `ad_user_data`, `ad_personalization`.
- V ČR je to nutné kvůli zákonu č. 127/2005 Sb. (opt-in pro nezbytně nenutné cookies od 1. 1. 2022) a GDPR. Výchozí stav musí být `denied` a nic, co souhlas vyžaduje, se nesmí spustit před volbou uživatele.
- Značky jiných dodavatelů (Meta, LinkedIn, Sklik, Hotjar…) Consent Mode Googlu automaticky nerespektují — spouštěj je přes doplňkové kontroly souhlasu nebo přes spouštěče navázané na událost z CMP.
- Ověř v režimu náhledu (záložka Consent), že výchozí stav proběhne jako první a aktualizace přijde po kliknutí v liště.

### Přehled souhlasů v GTM

1. V Administraci zapni přehled souhlasů (Consent Overview)
2. Nastav souhlas pro každou značku (vestavěné kontroly + doplňkové kontroly souhlasu)
3. Značky pak stav souhlasu respektují automaticky

---

## Pokročilé vzory

### Řazení značek

**Nastavení pořadí spouštění značek:**
Konfigurace značky > Pokročilá nastavení > Řazení značek

**Použití:**
- Konfigurační značka před značkami událostí
- Inicializace pixelu před měřením
- Úklid po konverzi

### Výjimky

**Výjimky spouštěčů** - zabrání spuštění značky:
- Vyloučení určitých stránek
- Vyloučení interní návštěvnosti
- Vyloučení během testování

### Vlastní proměnné JavaScriptu

```javascript
// Získání parametru z URL
function() {
  var params = new URLSearchParams(window.location.search);
  return params.get('campaign') || '(not set)';
}

// Získání hodnoty cookie
function() {
  var match = document.cookie.match('(^|;) ?user_id=([^;]*)(;|$)');
  return match ? match[2] : null;
}

// Čti strojově čitelnou částku, ne lokalizovaný zobrazovaný text.
// Příklad: <span class="product-price" data-price="1234.56">$1,234.56</span>
function() {
  var el = document.querySelector('.product-price');
  var raw = el ? el.getAttribute('data-price') : null;
  if (raw === null || !/^(?:0|[1-9][0-9]*)(?:\.[0-9]+)?$/.test(raw)) return null;
  var amount = Number(raw);
  return isFinite(amount) ? amount : null;
}
```

Pro měření peněžních hodnot upřednostni číselnou částku a měnu z aplikačního data layer. Pokud je proměnná z DOM nutná, nech aplikaci vykreslit `data-price` jako neformátované nezáporné desetinné číslo v hlavních jednotkách měny; měnu předej zvlášť. Částku ani měnu neodvozuj z prezentačního textu: `parseFloat` z `$1,234.56` po odstranění `$` udělá `1` a lokalizované oddělovače mají různý význam. V češtině je to ještě zrádnější — `1 234,56 Kč` používá mezeru (často nezlomitelnou) jako oddělovač tisíců a čárku jako desetinnou čárku. Chybějící nebo neplatná částka vrátí `null`, takže takovou peněžní událost vynech nebo ji před odesláním diagnostikuj; `0` si nech pro výslovně bezplatnou položku.
