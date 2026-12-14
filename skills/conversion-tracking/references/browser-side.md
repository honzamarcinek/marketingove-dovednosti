# Měření v prohlížeči: kompletní bezplatná cesta

Načti tento soubor, když instaluješ pixely a tagy přímo, nebo přes Google Tag Manager se systémem receptů tohoto skillu. Tato cesta je zdarma, svépomocná a kompletní; pro čistě analytické cíle je to rozumná výchozí volba, i když server-side pořád získá zpět konverze zastavené blokátory reklam a dává přesnější čísla. Když je cílem reklamní platforma, uveď poctivě její strop, a ten má dvě části. Některé konverze, typicky 10–30 % podle publika, se reklamě nikdy nepřipíšou (blokátory reklam, limity cookies v Safari a cesty napříč zařízeními, kdy se na reklamu klikne na jednom zařízení a konverze proběhne na jiném; řády v `discrepancies.md`), a výchozí tag nese jen click ID, IP adresu a user agent. Tagy v prohlížeči umí posílat i hashovaný e-mail a telefon (Google Enhanced Conversions pro web, advanced matching od Mety, TikTok `ttq.identify`); zapni je jako první s vědomím, že sdílejí ztráty tagu. Řekni obojí, aby se uživatel rozhodoval informovaně.

Dělba práce se sousedními referencemi: tento soubor je kód na stránce. Konfigurace na straně účtu (vytváření konverzních akcí, datasetů a cílů) a diagnostika pro jednotlivé platformy jsou v `google-ads.md`, `meta.md` a `other-platforms.md`. Detekce momentu, která by měla všechno tady spouštět, je v `conversion-moments.md`. Obecné řemeslo GTM (pojmenování, pracovní prostory, consent mode, ladění) pokrývá skill **analytics** a tady se neduplikuje.

Ať nainstaluješ cokoli z níže uvedeného, platí nepodkročitelná pravidla: spouštěj na potvrzený úspěch (nikdy na klik na tlačítko) a ověř doručení v platformě, ne jen spuštění v prohlížeči.

V EU/ČR navíc platí, že všechny níže uvedené pixely a tagy ukládají reklamní nebo analytické cookies, a smí se proto spouštět až po souhlasu návštěvníka (zákon č. 127/2005 Sb., GDPR). Nastav výchozí stav Consent Mode a napojení na CMP dřív, než přidáš první tag.

## Přehled pixelů platforem

| Platforma | Název pixelu/tagu | Events API | Klíčové události |
|----------|---------------|:----------:|------------|
| **Google Ads** | Google tag (gtag.js) | Data Manager API (nahrávání offline konverzí a enhanced conversions for leads) | purchase, sign_up, generate_lead |
| **Meta** | Meta Pixel + CAPI | Conversions API | Purchase, Lead, ViewContent, AddToCart |
| **LinkedIn** | Insight Tag | Conversions API | conversion (podle URL nebo události) |
| **TikTok** | TikTok Pixel | Events API | Purchase, ViewContent, AddToCart, CompleteRegistration |
| **Twitter/X** | X Pixel | Conversion API | Purchase, SignUp, Download |

---

## Google Ads

### Instalace Google tagu

Přidej na každou stránku, do `<head>`:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXX');
</script>
```

Nahraď `AW-XXXXXXXXX` svým Conversion ID, které najdeš v nastavení tagu konverzní akce v Google Ads (Goals, pak Conversions, pak Summary).

### Nastavení konverzních akcí

V Google Ads jdi do Goals, pak Conversions, pak Summary a klikni na + Create conversion action. Použij tato nastavení:

| Konverze | Kategorie | Hodnota | Počítání |
|-----------|----------|-------|-------|
| Nákup | Purchase | Dynamická (hodnota objednávky) | Every |
| Registrace / lead | Sign up | Pevná (odhadovaná hodnota X Kč) | One |
| Žádost o demo | Submit lead form (nebo Book appointment u rezervovaného dema) | Pevná (odhadovaná hodnota X Kč) | One |
| Zahájení trialu | Sign up | Pevná (odhadovaná hodnota X Kč) | One |

### Spouštění konverzních událostí

```javascript
// Nákup
gtag('event', 'conversion', {
  'send_to': 'AW-XXXXXXXXX/CONVERSION_LABEL',
  'value': 99.00,
  'currency': 'USD',
  'transaction_id': 'ORDER-123'
});

// Lead / registrace
gtag('event', 'conversion', {
  'send_to': 'AW-XXXXXXXXX/CONVERSION_LABEL',
  'value': 50.00,
  'currency': 'USD'
});
```

(U českých účtů použij `'currency': 'CZK'` a hodnotu v korunách.)

### Enhanced Conversions

Posílá hashovaná first-party data (e-mail, telefon), aby se zlepšila atribuce po omezení cookies. Zapni v Google Ads > Goals > Settings > Enhanced conversions.

```javascript
gtag('set', 'user_data', {
  'email': 'user@example.com',      // gtag hashuje automaticky
  'phone_number': '+11234567890'
});
```

### Cesta přes GTM a systém receptů

S nainstalovaným GTM raději importuj předpřipravený kontejner, než abys tagy stavěl ručně. Tento skill dodává importovatelné recepty pro 22 formulářových a rezervačních nástrojů, 4 univerzální vzory a 6 cílů:

```
python3 ../scripts/build_recipe.py --tool gravity-forms --send google-ads \
    --conversion-id 123456789 --conversion-label AbCdEfGhIj -o import-me.json
```

Výstupní soubor obsahuje detekční listener nástroje, spouštěč vlastní události na kanonickou dataLayer událost, Conversion Linker a konverzní tag cíle, všechno propojené. Naimportuj ho v GTM (Admin, pak Import Container, zvol stávající pracovní prostor, zvol **Merge** s přejmenováním), zkontroluj rozdíly v náhledu, otestuj v režimu Preview a pak publikuj. Slugy nástrojů a názvy událostí jsou v `../assets/gtm-recipes/event-map.json`; podrobný postup s očekávanými výstupy a typy selhání je v `google-ads.md`, část A.

Bez GTM vlož detekční snippet nástroje z `../assets/snippets/` do head webu přes nastavení vlastního kódu platformy a pak napoj tag platformy na dataLayer událost, kterou pushuje.

## Meta (Facebook/Instagram)

### Instalace Meta Pixelu

Přidej na každou stránku, do `<head>`:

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

Nahraď `YOUR_PIXEL_ID` hodnotou z Meta Events Manageru.

### Standardní události

```javascript
// Zobrazení produktu nebo klíčové stránky
fbq('track', 'ViewContent', {
  content_name: 'Pro Plan',
  content_category: 'Pricing',
  value: 29.00,
  currency: 'USD'
});

// Získání leadu (odeslání formuláře, žádost o demo)
fbq('track', 'Lead', {
  content_name: 'Demo Request',
  value: 50.00,
  currency: 'USD'
});

// Nákup
fbq('track', 'Purchase', {
  value: 99.00,
  currency: 'USD',
  content_type: 'product',
  contents: [{ id: 'pro-plan', quantity: 1 }]
});

// Přidání do košíku (e-commerce)
fbq('track', 'AddToCart', {
  content_ids: ['SKU-123'],
  content_type: 'product',
  value: 49.00,
  currency: 'USD'
});
```

### Conversions API (CAPI)

Server-side měření, které funguje vedle pixelu. Od iOS 14 a omezení cookies v prohlížečích se doporučuje provozovat ho vedle pixelu.

Nastavení přes:
- **Přímou integraci** — posílej události ze svého serveru do API Mety
- **Partnerské integrace** — Shopify, WooCommerce, Segment atd. mají vestavěnou podporu CAPI
- **Conversions API Gateway** — vlastní server Mety, hostovaný na AWS (EKS nebo ECS) nebo GCP, případně u partnerského hostitele jako Stape nebo TAGGRS

Klíčové: posílej stejné události z pixelu (prohlížeč) I z CAPI (server), se sdíleným `event_id` pro deduplikaci.

### Aggregated Event Measurement (historická poznámka)

Meta v květnu 2023 oznámila, že ruší limit 8 událostí v AEM a požadavek na ověření domény, a konfigurační záložka AEM zmizela z Events Manageru do poloviny roku 2025; návody, které je stále popisují, jsou zastaralé. Z éry iOS 14 zbývají modelované a zpožděné konverze z iOS, které patří do nastavování očekávání, ne do nastavení. Ověření domény je pořád dobrá praxe kvůli bezpečnosti účtu a některé funkce ho vyžadují, jen už to není podmínka AEM.

## LinkedIn

### Instalace Insight Tagu

Přidej na každou stránku, před `</body>`:

```html
<script type="text/javascript">
  _linkedin_partner_id = "YOUR_PARTNER_ID";
  window._linkedin_data_partner_ids = window._linkedin_data_partner_ids || [];
  window._linkedin_data_partner_ids.push(_linkedin_partner_id);
  (function(l) {
    if (!l){window.lintrk = function(a,b){window.lintrk.q.push([a,b])};
    window.lintrk.q=[]}
    var s = document.getElementsByTagName("script")[0];
    var b = document.createElement("script");
    b.type = "text/javascript";b.async = true;
    b.src = "https://snap.licdn.com/li.lms-analytics/insight.min.js";
    s.parentNode.insertBefore(b, s);})(window.lintrk);
</script>
```

### Měření konverzí

LinkedIn podporuje dvě metody:

**Podle URL**: spustí se, když někdo navštíví konkrétní URL (např. `/thank-you`).
Nastavení v Campaign Manager > Analyze > Conversion Tracking > Create Conversion.

**Podle události**: spouštěj ručně při konkrétních akcích:

```javascript
window.lintrk('track', { conversion_id: YOUR_CONVERSION_ID });
```

### LinkedIn CAPI

Pro server-side měření nabízí LinkedIn Conversions API. Nastavení přes partnerské integrace (Segment, Tealium) nebo přímá volání API. Deduplikace není automatická: vytvoř jedno konverzní pravidlo pro každý zdroj (Insight Tag a CAPI) a z obou posílej stejné `eventId`, a LinkedIn duplikát zahodí.

---

## TikTok

### Instalace TikTok Pixelu

Přidej na každou stránku, do `<head>`:

```html
<script>
  !function (w, d, t) {
    w.TiktokAnalyticsObject=t;var ttq=w[t]=w[t]||[];
    ttq.methods=["page","track","identify","instances","debug","on","off",
    "once","ready","alias","group","enableCookie","disableCookie","holdConsent",
    "revokeConsent","grantConsent"],ttq.setAndDefer=function(t,e)
    {t[e]=function(){t.push([e].concat(Array.prototype.slice.call(arguments,0)))}};
    for(var i=0;i<ttq.methods.length;i++)ttq.setAndDefer(ttq,ttq.methods[i]);
    ttq.instance=function(t){for(var e=ttq._i[t]||[],n=0;
    n<ttq.methods.length;n++)ttq.setAndDefer(e,ttq.methods[n]);return e};
    ttq.load=function(e,n){var r="https://analytics.tiktok.com/i18n/pixel/events.js",
    o=n&&n.partner;ttq._i=ttq._i||{},ttq._i[e]=[],ttq._i[e]._u=r,
    ttq._t=ttq._t||{},ttq._t[e]=+new Date,ttq._o=ttq._o||{},
    ttq._o[e]=n||{};var s=document.createElement("script");
    s.type="text/javascript",s.async=!0,s.src=r+"?sdkid="+e+"&lib="+t;
    var a=document.getElementsByTagName("script")[0];
    a.parentNode.insertBefore(s,a)};
    ttq.load('YOUR_PIXEL_ID');
    ttq.page();
  }(window, document, 'ttq');
</script>
```

### Standardní události

```javascript
// Zobrazení obsahu
ttq.track('ViewContent', {
  content_id: 'pro-plan',
  content_type: 'product',
  content_name: 'Pro Plan',
  value: 29.00,
  currency: 'USD'
});

// Dokončení registrace / registrace
ttq.track('CompleteRegistration', {
  content_name: 'Free Trial'
});

// Nákup
ttq.track('Purchase', {
  content_id: 'pro-plan',
  content_type: 'product',
  value: 99.00,
  currency: 'USD',
  quantity: 1
});

// Přidání do košíku
ttq.track('AddToCart', {
  content_id: 'SKU-123',
  content_type: 'product',
  value: 49.00,
  currency: 'USD'
});
```

### Events API (server-side)

Events API od TikToku funguje jako CAPI od Mety — posílej stejné události ze svého serveru pro lepší atribuci. Pro deduplikaci s událostmi pixelu v prohlížeči použij `event_id`.

### Advanced Matching

Předávej hashovaná uživatelská data pro lepší atribuci:

```javascript
ttq.identify({
  email: 'user@example.com',       // hashuje se automaticky
  phone_number: '+11234567890'
});
```

---

## GA4 jako cíl

Řízené nastavení pro zaznamenávání konverzí z formulářů a rezervací v Google Analytics 4, s volitelným importem do Google Ads. Kroky v účtu jsou řízené (řekni uživateli, kam kliknout, a ať ti nahlásí výsledek). Kroky na webu a v GTM možná zvládne agent přímo.

**Obsah**
- Krok 1, zkontroluj, jestli GA4 už běží
- Kroky 2 až 3, vytvoř property a získej Measurement ID
- Kroky 4 až 6, zapoj konverzi (cesta A s GTM, cesta B bez)
- Kroky 7 až 8, označ klíčovou událost a ověř v DebugView
- Kroky 9 až 10, importuj klíčovou událost do Google Ads, pak Ověření a Běžná selhání

### Nastavení

**Krok 1 – Zkontroluj, jestli na webu GA4 už běží**
- **Cíl.** Vyhnout se vytvoření duplicitní property nebo dvojité instalaci tagu.
- **Udělej tohle.** Stáhni nebo zobraz zdrojový kód stránky webu a hledej `G-` uvnitř skriptu `googletagmanager.com/gtag/js?id=G-`, volání `gtag('config', 'G-` nebo kontejner `GTM-` (GTM může GA4 načítat interně). Pokud zdrojový kód zkontrolovat nemůžeš, zeptej se uživatele, jestli vidí data webu na analytics.google.com.
- **Očekávej.** Buď G- Measurement ID (GA4 běží, přeskoč na krok 4), nebo nic (pokračuj krokem 2). Poznamenej si, jestli je přítomný GTM, to později rozhodne o cestě A vs B.
- **Při chybě.** Samotný řetězec `G-` může být falešná shoda. Ověř, že je uvnitř skriptu gtag nebo volání config. Pokud je přítomný GTM, tag GA4 může žít uvnitř kontejneru, i když ve zdrojovém kódu stránky nic vidět není.

**Krok 2 – Vytvoř property (přeskoč, pokud GA4 už běží)**
- **Cíl.** Získat property GA4, která bude uchovávat data webu.
- **Udělej tohle.** Požádej uživatele, aby se přihlásil na analytics.google.com, klikl na Admin (vlevo dole), pak Create, pak Property. Ať zadá název property, časové pásmo reportů a měnu, proklikne se přes otázky o firmě tlačítkem Next a pak klikne na Create.
- **Očekávej.** Průvodce nastavením, který rovnou přejde k výběru platformy pro sběr dat.
- **Při chybě.** Chybějící tlačítko Create znamená, že jeho účet nemá editorský přístup na úrovni účtu, musí to udělat někdo s administrátorskými právy. Pokud skončí na staré obrazovce Universal Analytics, je ve špatném účtu.

**Krok 3 – Přidej webový datový stream a získej Measurement ID**
- **Cíl.** Získat G- Measurement ID, na které odkazuje veškeré tagování.
- **Udělej tohle.** V Admin, v sekci Data collection and modification, klikni na Data streams, pak Add stream, pak Web. Zadej URL webu a název streamu, pak Create stream. Ať ti uživatel přečte Measurement ID z panelu Stream details.
- **Očekávej.** Measurement ID začínající na G-, například G-ABC123XYZ.
- **Při chybě.** Pokud ID začíná na AW- nebo GTM-, zkopíroval špatnou věc, požádej o hodnotu označenou přesně „Measurement ID“ na stránce s podrobnostmi webového streamu.

### Zapojení konverze

Vyber 1 cestu. Cestu A, když web provozuje Google Tag Manager, cestu B, když ne. Nikdy obě, to dvojitě započítává.

**Krok 4 (cesta A): Sestav a importuj soubor pro GTM**
- **Cíl.** Přidat detekční tag nástroje plus tag události GA4, který pošle `generate_lead`, když se spustí událost nástroje.
- **Udělej tohle.** Z kořene repozitáře spusť, s dosazeným klíčem nástroje z `../assets/gtm-recipes/event-map.json`: `python3 ../scripts/build_recipe.py --tool {tool} --send ga4 --measurement-id G-XXXXXXXXXX -o import-me.json` (`--event-name` přidej, jen pokud účet chce jiný název než výchozí `generate_lead`). Pak v GTM klikni na Admin, pak Import Container, vyber soubor, zvol Existing workspace, zvol Merge, pak Rename conflicting tags, triggers, and variables a Confirm. Pokud je property úplně nová a GA4 zatím nic nenačítá, přidej v GTM i základní tag (Tags, New, Google tag, zadej G- ID, spouštěj na Initialization, All Pages).
- **Očekávej.** Náhled importu uvádí přidané tagy a 1 spouštěč, žádná smazání.
- **Při chybě.** „measurement ID should start with G-“ znamená, že bylo předáno ID AW- nebo GTM-. Smazání v náhledu importu znamenají, že bylo vybráno Overwrite místo Merge, zruš a udělej znovu.

**Krok 5 (cesta A): Náhled, test, publikování**
- **Cíl.** Prokázat, že se událost GA4 spustí při skutečném odeslání, než se to pustí naostro.
- **Udělej tohle.** Klikni v GTM na Preview, připoj se ke stránce s formulářem a odešli testovací záznam (na produkci se před odesláním zeptej uživatele). Ověř, že se objeví detekční událost nástroje (například `gravity_form_submitted`, kanonické názvy jsou v `../assets/gtm-recipes/event-map.json` a `../assets/snippets/README.md`) a že se na ni spustil tag události GA4. Pak Submit a Publish.
- **Očekávej.** Detekční událost přesně jednou na odeslání a tag události GA4 označený jako Fired.
- **Při chybě.** Žádná detekční událost znamená špatný klíč nástroje nebo formulář v iframu z jiné domény, znovu zkontroluj `../assets/snippets/README.md`. Událost spuštěná dvakrát znamená, že je detekční kód nainstalovaný dvakrát (head webu plus GTM), jeden odstraň.

**Krok 6 (cesta B): Vlož snippet a gtag listener**
- **Cíl.** Stejný výsledek bez GTM, přes nastavení vlastního kódu platformy.
- **Udělej tohle.** Vlož odpovídající soubor `../assets/snippets/{tool}.js` do tagu `<script>` v `<head>` webu a pak přidej kód níže. Nahraď `G-XXXXXXXXXX` Measurement ID a `TOOL_EVENT_NAME` kanonickým názvem události. První blok přeskoč, pokud se GA4 na webu už načítá.

```html
<!-- Google tag (gtag.js). Skip if GA4 already loads on this site -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>

<!-- Listener. Sends generate_lead when the detection event is pushed -->
<script>
  (function () {
    window.dataLayer = window.dataLayer || [];
    var originalPush = window.dataLayer.push;
    window.dataLayer.push = function (obj) {
      var result = originalPush.apply(this, arguments);
      if (obj && obj.event === 'TOOL_EVENT_NAME') {
        gtag('event', 'generate_lead');
      }
      return result;
    };
  })();
</script>
```

- **Očekávej.** Při testovacím odeslání ukáže záložka Network v prohlížeči požadavek na google-analytics.com obsahující `en=generate_lead`.
- **Při chybě.** Žádný požadavek obvykle znamená, že zůstal nenahrazený zástupný text, nebo název události přesně neodpovídá kanonickému názvu. Pokud stránka zároveň provozuje GTM, zastav se, je to web pro cestu A a provoz obou cest dvojitě započítává.

**Krok 7 – Označ generate_lead jako klíčovou událost**
- **Cíl.** Říct GA4, že tahle událost je ta, na které záleží, což ji zároveň umožní importovat do Google Ads.
- **Udělej tohle.** Nejdřív pošli 1 testovací odeslání, aby událost existovala. Pak požádej uživatele, aby otevřel Admin, v sekci Data display klikl na Events, našel v tabulce `generate_lead` a zapnul přepínač „Mark as key event“. Objevení události v této tabulce může trvat až 24 hodin (DebugView v kroku 8 ji ukáže během sekund, takže spuštění mezitím ověřuj tam).
- **Očekávej.** Zapnutý přepínač a `generate_lead` uvedené v Admin, Data display, Key events.
- **Při chybě.** Událost zatím v tabulce není kvůli zpoždění zpracování, počkej až 24 hodin. Pokud se nikdy neobjeví, tag se nespouští, vrať se ke kroku 5 nebo 6.

**Krok 8 – Ověř v DebugView**
- **Cíl.** Sledovat, jak událost dorazí do GA4 v reálném čase.
- **Udělej tohle.** Zapni ladicí režim otevřením tagassistant.google.com a připojením k webu (režim Preview v GTM ho zapíná automaticky také). Pak ať uživatel otevře Admin, v sekci Data display klikne na DebugView, vlevo nahoře vybere ladicí zařízení a odešle na webu test.
- **Očekávej.** `generate_lead` se objeví v proudu událostí během sekund po odeslání.
- **Při chybě.** Prázdné DebugView znamená, že ladicí režim není aktivní v prohlížeči, ze kterého se testuje, nebo zásahy požírá blokátor reklam, zkus to znovu v čistém profilu. Události v DebugView, ale nikdy v reportech, ukazují na problém se souhlasem nebo filtrováním, viz `discrepancies.md`.

### Import klíčové události do Google Ads

Dává smysl jen tehdy, když na webu není přímý konverzní tag Google Ads (cesta A nebo B v `google-ads.md`, část A). Přímý tag Ads je rychlejší a úplnější, importy přicházejí 1 až 3 dny staré.

**Krok 9 – Propoj GA4 a Google Ads**
- **Cíl.** Dát Google Ads oprávnění vidět klíčové události property.
- **Udělej tohle.** Požádej uživatele, aby otevřel Admin v GA4, v sekci Product links klikl na Google Ads links, pak Link, a vybral svůj účet Google Ads. Potřebuje editorská práva k property GA4 a administrátorský přístup v Google Ads. Ověř také, že je v Google Ads zapnuté automatické označování (ikona Admin, Account settings, Auto-tagging).
- **Očekávej.** Účet Ads uvedený v Google Ads links.
- **Při chybě.** Žádné nabízené účty znamenají, že stejné přihlášení Google nemá administrátorský přístup k účtu Ads, propoj to z přihlášení, které má obojí.

**Krok 10 – Importuj klíčovou událost v Google Ads**
- **Cíl.** Vytvořit konverzi Google Ads na základě klíčové události GA4.
- **Udělej tohle.** Požádej uživatele, aby otevřel Google Ads, klikl na ikonu Goals, pak Conversions, pak Summary, pak + Create conversion action (starší účty ukazují + New conversion action), zvolil Import, pak Google Analytics 4 properties, pak Web, pak Continue. Vybere `generate_lead` a klikne na Import and continue. Dokumentace Googlu nabízí tento tok i zevnitř GA4 v Advertising, Conversion management.
- **Očekávej.** Novou konverzní akci v tabulce Summary v Ads se zdrojem Google Analytics.
- **Při chybě.** Klíčová událost není v seznamu, což znamená, že krok 7 nebo 9 není dokončený, nebo je událost mladší než 24 hodin. To, že se data objevují až za několik dní, je normální, importy mají zpoždění 1 až 3 dny.

**Past dvojího započítání.** Nikdy nenechávej zároveň webovou konverzní akci Ads I importovanou klíčovou událost GA4 nastavené jako Primary pro stejnou reálnou akci. Bidding pak počítá každý lead dvakrát. Google obvykle import automaticky označí jako Secondary, když překryv zjistí, ale ověř to v tabulce Summary. Pokud existují obě, nech přímý tag Ads jako Primary a import jako Secondary. Podrobnosti v `google-ads.md` a `discrepancies.md`.

### Ověření

Jen pozorovatelné kontroly:

1. **DebugView.** `generate_lead` se objeví během sekund po testovacím odeslání (krok 8).
2. **Realtime.** Reports, Realtime ukazuje událost během několika minut i bez ladicího režimu.
3. **Další den.** Událost ukazuje počty v Admin, Data display, Key events a v Reports, Engagement, Events. Zpracování v GA4 trvá 24 až 48 hodin, takže nikdy nesuď čísla ze stejného dne.
4. **Nastav očekávání.** I dokonalé nastavení v prohlížeči typicky mine 10–30 % (podle publika) konverzí kvůli blokátorům reklam, limitům cookies v Safari a cestám napříč zařízeními, které prohlížeč nedokáže propojit zpět s kliknutím na reklamu. A GA4 se s Google Ads nikdy přesně neshodne, to je normální. Obojí pokrývá `discrepancies.md`.

### Běžná selhání

U otázek „GA4 a Google Ads nesedí“ a jakéhokoli tichého podhodnocení projdi `discrepancies.md`. U problémů na straně Ads při importu (stavy, Primary vs Secondary, atribuce) použij `google-ads.md`.

## Ověření toho, co jsi nainstaloval

Rychlý kontrolní seznam prvního průchodu, kompletní postup sběru důkazů a formát reportu jsou v `audit-playbook.md`; disciplína „spuštěno versus doručeno“ a rychlé zpětnovazební plochy pro jednotlivé platformy jsou v `SKILL.md` v části Disciplína ověřování. Bez nich nastavení neuzavírej.

### Ladicí nástroje

| Platforma | Nástroj |
|----------|------|
| Google | Google Tag Assistant, záložka Network v Chrome DevTools |
| Meta | Rozšíření Chrome Meta Ads Data Advisor (dříve Pixel Helper), Test Events v Events Manageru |
| LinkedIn | Stav Insight Tagu v Campaign Manageru (Active může trvat až 24 hodin) a záložka Network v prohlížeči (požadavek na ads.linkedin.com vracející 302) |
| TikTok | TikTok Pixel Helper (rozšíření Chrome), Events Manager |
| Všechny | Režim Preview v GTM (pokud používáš Google Tag Manager) |
