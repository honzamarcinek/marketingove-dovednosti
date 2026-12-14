# Implementace GA4 — reference

Podrobný průvodce implementací Google Analytics 4.

## Obsah
- Konfigurace (datové streamy, události rozšířeného měření, doporučené události)
- Vlastní události (implementace gtag.js, Google Tag Manager)
- Nastavení konverzí (vytvoření konverzí, hodnoty konverzí)
- Vlastní dimenze a metriky (kdy použít, postup nastavení, příklady)
- Publika (vytvoření publik, příklady publik)
- Ladění (DebugView, přehledy v reálném čase, časté problémy)
- Kvalita dat (filtry, měření napříč doménami, nastavení relací)
- Propojení s Google Ads (propojení, export publik)

## Konfigurace

### Datové streamy

- Jeden stream na platformu (web, iOS, Android)
- Zapni rozšířené měření pro automatické sledování
- Nastav dobu uchování dat (výchozí 2 měsíce, max. 14 měsíců)
- Zapni Google Signals (pro měření napříč zařízeními, pokud je udělen souhlas)
- V EU nastav Consent Mode v2 ještě před spuštěním měření (viz sekce „V ČR/EU: cookie lišta a souhlas“ v [SKILL.md](../SKILL.md))

### Události rozšířeného měření (automatické)

| Událost | Popis | Konfigurace |
|-------|-------------|---------------|
| page_view | Načtení stránky | Automaticky |
| scroll | Hloubka scrollování 90 % | Zapnout/vypnout |
| click | Kliknutí na odchozí odkaz (`outbound: true`); domény z měření napříč doménami jsou vyloučeny | Zapnout/vypnout |
| view_search_results | Stránka výsledků vyhledávání s nastaveným parametrem vyhledávacího dotazu | Nastavit parametry dotazu |
| video_start, video_progress, video_complete | Spuštění, průběh a dokončení vloženého videa YouTube | Zapnout/vypnout; vyžaduje podporu JS API |
| file_download | PDF, dokumenty atd. | Nastavitelné přípony |

Ve filtrech a spouštěčích používej přesně tyto názvy. Popisky možností „odchozí kliknutí“, „vyhledávání na webu“ a „interakce s videem“ nejsou názvy automatických událostí. U videa vykazuj spuštění, milníky průběhu a dokončení odděleně; sečtení všech tří započítá jedno sledování dvakrát. Vlastní událost s jedním ze starých popisků potřebuje vlastní implementaci. Než budeš data očekávat, ověř v DebugView zapnuté možnosti a pozorované parametry.

Specifikace: [Události rozšířeného měření od Googlu](https://support.google.com/analytics/answer/9216061).

### Doporučené události

Kde to jde, používej předdefinované události Googlu kvůli lepším přehledům:

**Všechny služby:**
- login, sign_up
- share
- search

**E-commerce:**
- view_item, view_item_list
- add_to_cart, remove_from_cart
- begin_checkout
- add_payment_info
- purchase, refund

**Hry:**
- level_up, unlock_achievement
- post_score, spend_virtual_currency

Reference: https://support.google.com/analytics/answer/9267735

---

## Vlastní události

### Implementace gtag.js

```javascript
// Doporučená událost (signup_completed z tvého plánu se mapuje na GA4 sign_up)
gtag('event', 'sign_up', {
  'method': 'email',
  'plan': 'free'
});

// Událost s hodnotou
gtag('event', 'purchase', {
  'transaction_id': 'T12345',
  'value': 99.99,
  'currency': 'USD',
  'items': [{
    'item_id': 'SKU123',
    'item_name': 'Product Name',
    'price': 99.99
  }]
});

// Vlastnosti uživatele
gtag('set', 'user_properties', {
  'user_type': 'premium',
  'plan_name': 'pro'
});

// User ID (pro přihlášené uživatele)
gtag('config', 'GA_MEASUREMENT_ID', {
  'user_id': 'USER_ID'
});
```

U českých e-shopů posílej `currency` jako `CZK` (kód ISO 4217) a `value` jako číslo s desetinnou tečkou — formát kódu se nelokalizuje.

### Google Tag Manager (dataLayer)

```javascript
// Interní název události; značka GA4 Event v GTM ji pošle do GA4 jako sign_up
dataLayer.push({
  'event': 'signup_completed',
  'method': 'email',
  'plan': 'free'
});

// Nastavení vlastností uživatele
dataLayer.push({
  'user_id': '12345',
  'user_type': 'premium'
});

// E-commerce nákup
dataLayer.push({
  'event': 'purchase',
  'ecommerce': {
    'transaction_id': 'T12345',
    'value': 99.99,
    'currency': 'USD',
    'items': [{
      'item_id': 'SKU123',
      'item_name': 'Product Name',
      'price': 99.99,
      'quantity': 1
    }]
  }
});

// Před odesláním vyčisti ecommerce (osvědčený postup)
dataLayer.push({ ecommerce: null });
dataLayer.push({
  'event': 'view_item',
  'ecommerce': {
    // ...
  }
});
```

---

## Nastavení konverzí

### Vytvoření konverzí

1. **Sbírej událost** - Ověř, že se událost v GA4 spouští
2. **Označ jako konverzi** - Administrace > Události > Označit jako konverzi (klíčovou událost)
3. **Nastav způsob započítání**:
   - Jednou za relaci (leady, registrace)
   - Každá událost (nákupy)
4. **Importuj do Google Ads** - Pro bidding optimalizovaný na konverze

### Hodnoty konverzí

```javascript
// Událost s hodnotou konverze
gtag('event', 'purchase', {
  'value': 99.99,
  'currency': 'USD'
});
```

Nebo nastav výchozí hodnotu v Administraci GA4 při označení konverze.

---

## Vlastní dimenze a metriky

### Kdy použít

**Vlastní dimenze:**
- Vlastnosti, podle kterých chceš segmentovat/filtrovat
- Atributy uživatele (typ tarifu, odvětví)
- Atributy obsahu (autor, kategorie)

**Vlastní metriky:**
- Číselné hodnoty k agregaci
- Skóre, počty, délky trvání

### Postup nastavení

1. Administrace > Zobrazení dat > Vlastní definice
2. Vytvoř dimenzi nebo metriku
3. Zvol rozsah:
   - **Událost**: Na událost (content_type)
   - **Uživatel**: Na uživatele (account_type)
   - **Položka**: Na produkt (product_category)
4. Zadej název parametru (musí odpovídat parametru události)

### Příklady

| Dimenze | Rozsah | Parametr | Popis |
|-----------|-------|-----------|-------------|
| Typ uživatele | Uživatel | user_type | Free, trial, placený |
| Autor obsahu | Událost | author | Autor článku na blogu |
| Kategorie produktu | Položka | item_category | Kategorie e-shopu |

---

## Publika

### Vytvoření publik

Administrace > Zobrazení dat > Publika

**Použití:**
- Remarketingová publika (export do Ads)
- Analýza segmentů
- Události spouštěné publikem

### Příklady publik

**Návštěvníci s vysokým záměrem:**
- Zobrazili stránku s ceníkem
- Nekonvertovali
- Za posledních 7 dní

**Zapojení uživatelé:**
- 3+ relace
- Nebo celkem 5+ minut zapojení

**Kupující:**
- Událost purchase
- Pro vyloučení nebo podobná publika

V EU se do remarketingových publik dostanou jen uživatelé, kteří udělili souhlas (`ad_storage`, `ad_personalization`); publika budou menší, než naznačuje celková návštěvnost.

---

## Ladění

### DebugView

Zapni pomocí:
- Parametru URL: `?debug_mode=true`
- Rozšíření Chrome: GA Debugger
- gtag: `'debug_mode': true` v konfiguraci

Zobrazení: Přehledy > Konfigurace > DebugView

### Přehledy v reálném čase

Kontrola událostí za posledních 30 minut:
Přehledy > V reálném čase

### Časté problémy

**Události se nezobrazují:**
- Nejdřív zkontroluj DebugView
- Ověř, že se gtag/GTM spouští
- Zkontroluj vyloučení ve filtrech
- Zkontroluj, zda jsi v cookie liště udělil souhlas (bez souhlasu se v základním režimu Consent Mode nic neodešle)

**Chybí hodnoty parametrů:**
- Není vytvořená vlastní dimenze
- Nesoulad názvu parametru
- Data se ještě zpracovávají (24–48 h)

**Konverze se nezaznamenávají:**
- Událost není označená jako konverze
- Neshoduje se název události
- Způsob započítání (jednou vs. každá)

---

## Kvalita dat

### Filtry

Administrace > Datové streamy > [Stream] > Konfigurovat nastavení značky > Definovat interní návštěvnost

**Vylouč:**
- Interní IP adresy
- Návštěvnost vývojářů
- Testovací prostředí

### Měření napříč doménami

Pro více domén, které sdílejí analytiku:

1. Administrace > Datové streamy > [Stream] > Konfigurovat nastavení značky
2. Nakonfiguruj své domény
3. Uveď všechny domény, které mají sdílet relace

Typický český případ: e-shop na Shoptetu nebo vlastní doméně s platební bránou (Comgate, GoPay, ČSOB) — platební bránu přidej do vyloučení odkazujících webů (unwanted referrals), jinak se nákupy připíšou bráně jako zdroji.

### Nastavení relací

Administrace > Datové streamy > [Stream] > Konfigurovat nastavení značky

- Časový limit relace (výchozí 30 min)
- Délka zapojené relace (výchozí 10 s)

---

## Propojení s Google Ads

### Propojení

1. Administrace > Propojení služeb > Propojení s Google Ads
2. Zapni v Google Ads automatické značkování
3. Importuj konverze do Google Ads

### Export publik

Publika vytvořená v GA4 lze v Google Ads použít pro:
- Remarketingové kampaně
- Customer Match
- Podobná publika
