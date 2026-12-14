# Konverzní momenty: jak každý nástroj signalizuje úspěch

Načti tento soubor, když stanovuješ nebo diagnostikuješ konverzní moment. Sekce 1 je problém leadgenu (úspěch se musí odvodit ze signálu v prohlížeči a každý nástroj signalizuje jinak); obsahuje doslovné řetězce, které lze grepovat, pro práci z (A) mechaniky formulářů, (B) statického zdrojového kódu stránky, (C) headless prohlížeče a (D) kódové základny. Sekce 2 pokrývá momenty, pro které tento repozitář dodává otestované detektory. Sekce 3 je dlouhý chvost. Sekce 4 je e-commerce, kde problém většinou neexistuje.

**Assety pro opravu.** Když zjištění tady pojmenuje chybějící nebo špatný detekční hook, oprava obvykle už v tomto skillu existuje. Otestované listenery pro 22 formulářových a rezervačních nástrojů a 4 univerzální vzory (celkem 26) jsou v `../assets/snippets/` (JS na vložení) a `../assets/gtm-recipes/detect/` (importovatelné GTM kontejnery), obojí pushuje kanonické názvy dataLayer událostí uvedené v `../assets/gtm-recipes/event-map.json` (například `gravity_form_submitted`, `typeform_form_submitted`, `calendly_event_scheduled`). Diagnostikuj podle přesně těchto názvů, opravuj instalací přesně těchto assetů.

## 1. Leadgen

### A. Mechanika odesílání formulářů

#### A.1 Čtyři základní vzory

| Vzor | Co se děje | Proč měření selhává | Správný hook |
|---|---|---|---|
| Klasický POST + přesměrování | server vrátí 302 na /thank-you | Funguje, POKUD jsou na děkovací stránce tagy; rizika: děkovací stránka dostupná napřímo (falešné konverze), chybějící tagy na ní, přesměrování ztrácí parametry | Spouštěč zobrazení stránky na URL děkovací stránky |
| AJAX/fetch + inline úspěch | JS odeslání zachytí, URL se nikdy nezmění | Žádné zobrazení stránky → měření podle cílové stránky potichu počítá NULU. Typ selhání č. 1 | dataLayer push v callbacku úspěchu; Element Visibility na zprávě o úspěchu; události platformy |
| Vložený iframe třetí strany | formulář na doméně dodavatele v iframu | Nadřazený GTM nevidí dovnitř iframu; iframe nemůže číst cookies nadřazené stránky; měření uvnitř se připisuje doméně dodavatele | postMessage listener na události dodavatele; přesměrování dodavatele na first-party děkovací stránku; webhook dodavatele → server-side |
| Přesměrování na externího zpracovatele | Stripe Checkout, Calendly na celou stránku, formspree.io, formsubmit.co, Netlify Forms | Konverze se dokončí na doméně, kterou nemáš pod kontrolou | Přesměrování zpracovatele po úspěchu zpět na first-party /thank-you; jinak webhook → server-side API |

Komplikace, které se sčítají: vícekrokové formuláře (konvertuje jen poslední krok; události kroků se pletou s odesláními; atribuční skripty běží jen v kroku 1); popup/modální formuláře (při načtení nejsou v DOM – delegované listenery nebo Element Visibility s „observe DOM changes“); potvrzení s plným znovunačtením bez změny URL (výchozí ne-AJAX WPForms/Gravity – jediný hook je div s potvrzením).

#### A.2 Katalog podle platforem (doslovné řetězce)

**Typeform** – iframe. Embed: `embed.typeform.com/next/embed.js`; atributy `data-tf-live=`, `data-tf-widget=`; src iframu `form.typeform.com/to/<id>`. Nadřazená stránka dostává message události z originu `https://form.typeform.com` s `event.data.type === "form-submit"` (také „form-started“, „form-screen-changed“), payload má `formId`. Embed SDK: callback `onSubmit` s {formId, responseId}. Alternativa: přesměrování z koncové obrazovky na first-party děkovací stránku.

**Calendly** – iframe. Skript `assets.calendly.com/assets/external/widget.js`; `<div class="calendly-inline-widget" data-url=...>`. Zprávy nadřazené stránce, kde `e.data.event` začíná na `"calendly."`: profile_page_viewed, event_type_viewed, date_and_time_selected, **event_scheduled** (konverze). Payload má jen event.uri + invitee.uri – ŽÁDNÝ e-mail (enhanced conversions potřebují invitee API nebo zachycení z předvyplnění). Pozor: date_and_time_selected ≠ rezervováno.

**Cal.com** – iframe. Embed kód Cal.com (inline, popup, plovoucí tlačítko) se vykresluje z `https://app.cal.com` a rezervační stránka vložená jako obyčejný iframe se načítá z `https://cal.com`. Nová rezervace pošle nadřazené stránce z vlastního originu rámce `{originator: 'CAL', type: 'bookingSuccessfulV2', data: {uid, eventTypeId, status, ...}}`. `cal-com.js` se spustí jednou na rezervaci při `bookingSuccessfulV2`, přijímá ji jen z iframu Cal.com na stránce a každému rámci důvěřuje jen pro origin, kterým začíná jeho adresa, takže fungují obě nastavení. Přeplánování se nikdy nepočítají a zastaralá událost `bookingSuccessful` (která nese jméno a e-mail účastníka) se nikdy nepoužívá. Rezervace, které musí hostitel potvrdit, se spouštějí hned s `booking_status` `PENDING`; přidej podmínku spouštěče na `ACCEPTED`, pokud chceš počítat jen potvrzené. Nepokrývá self-hosted Cal.com. Živě ověřeno 15. 10. 2026 se skutečnými rezervacemi přes všechna čtyři nastavení (inline, popup, plovoucí tlačítko a obyčejný iframe).

**Acuity Scheduling** – iframe, a Acuity stránce nic neříká (jeho embed skript posílá jen zprávy o změně velikosti). Jeho pole Custom Conversion Tracking (Integrations, pak Custom Conversion Tracking) spouští po každé rezervaci HTML v sandboxovém rámci na `conversion-tracking-sandbox.acuityinnovation.com`, dva rámce pod stránkou, s vyplněnými `%id%`, `%type%`, `%appointmentType%` a `%price%`. Je to dodaný příklad tvaru 3 níže, kdy polovina kódu jde dovnitř nástroje dodavatele. `acuity-scheduling-field.html` patří do toho pole a posílá tyto čtyři hodnoty na vlastní adresu webu (tu adresu zadej do `SITES`, jinak se nic nezapočítá), a `acuity-scheduling.js` na webu přijímá jen HTTPS rámce `acuityinnovation.com` uvnitř stránky, jednou na ID schůzky. Acuity v poli uchová zhruba 2 KB a snippet má zhruba 1 KB. Přeplánování se nikdy nepočítají. Spouštějí se i nákupy balíčků a dárkových poukazů, takže filtruj na `acuity_type` rovno `appointment`. Veřejné snippety, které čtou `%email%` a posílají na `"*"`, posílají e-mail návštěvníka hornímu oknu, ať zobrazuje jakýkoli web. Tento nikdy nečte jméno, e-mail ani telefon. Živě ověřeno 15. 10. 2026 se dvěma skutečnými rezervacemi provedenými ručně, kvůli reCAPTCHA, a odmítnutý e-mail nezapočítal nic.

**HubSpot Forms** – DVĚ varianty, zkontroluj OBĚ:
- Starší v2: `js.hsforms.net/forms/embed/v2.js` + `hbspt.forms.create({portalId, formId})`; vykresluje se většinou INLINE. Message události na window: `event.data.type === 'hsFormCallback'`, `event.data.eventName` ∈ onFormReady | onFormSubmit | **onFormSubmitted** (použij tuto, po úspěchu) | onFormFailedValidation; `event.data.id` = GUID formuláře.
- Nová v4: `js.hsforms.net/forms/embed/<portalId>.js` + `<div class="hs-form-frame" data-form-id=...>`; vykresluje se v IFRAMU. Skutečné DOM události na window: `hs-form-event:on-ready`, **`hs-form-event:on-submission:success`**, `:failed`, `:on-interaction:navigate`; `event.detail.formId`; pomocník `window.HubSpotFormsV4` (má getConversionId()).
- Poznámka: `js.hs-scripts.com/<portalId>.js` je obecný měřicí skript HubSpotu – jeho přítomnost ≠ měření konverzí z reklam.
- `hubspot-forms.js` pokrývá obě a pushuje `hubspot_form_submitted` jen s `form_id`, nikdy s údaji leadu. U formuláře z aktuálního editoru s aktuálním embed kódem počítá `hs-form-event:on-submission:success` jen tehdy, když `HubSpotFormsV4.getFormFromEvent` potvrdí formulář a instanci, jednou na ID konverze. U formuláře ze staršího editoru s embedem v2.js počítá jen zprávu `onFormSubmitted` poslanou z vlastního okna stránky, nikdy `onFormSubmit`, která se spouští i u odeslání, která pak selžou. Starší formuláře v cross-origin iframu se nepočítají, protože jejich zprávu nelze přiřadit k formuláři. Formulář z aktuálního editoru umístěný starším kódem `hbspt.forms.create()` posílal stejnou událost úspěchu v dřívější sondě, ale nebyl součástí kontrol 15. 10., a vícekrokové formuláře, více formulářů na jedné stránce, přesměrování po odeslání a popup formuláře otestované nebyly. Odeslání, která bot filtr HubSpotu zařadí do Spamu, se pořád počítají, protože HubSpot pro ně také spouští svou událost úspěchu. Živě ověřeno 15. 10. 2026 na formuláři z aktuálního editoru a formuláři ze staršího editoru a znovu 16. 10. po opravě opakování, a Submissions v HubSpotu odpovídaly událostem jedna k jedné.

**Jotform** – iframe (`form.jotform.com/<id>` nebo skript `form.jotform.com/jsform/<id>`). Po úspěšném odeslání posílají iframe a skriptový embed Jotformu nadřazené stránce zprávu `{action: 'submission-completed', formID}` (živě ověřeno na obou, říjen 2026; podpora Jotformu ji popisuje, ale formálně ji nedokumentuje), na kterou naslouchá `jotform.js`. Embed s plným zdrojovým kódem neposílá žádnou. Nastavení Thank You → přesměrování vyskočí z iframu, přesměruje HORNÍ okno na tvou URL a může připojit hodnoty polí + parametr {id} – přesměrování je nejrobustnější metoda. Tagy vložené uvnitř builderu Jotformu se spouštějí na doméně jotform.com (špatný kontext).

**Contact Form 7 (WP)** – vždy AJAX. Probublávající DOM události na document (obyčejný addEventListener funguje): **`wpcf7mailsent`** (úspěch – použij tuto), wpcf7submit, wpcf7invalid, wpcf7spam, wpcf7mailfailed. `event.detail` obsahuje contactFormId, inputs (pole name/value – použitelné pro enhanced conversions).

**Gravity Forms (WP)** – typy potvrzení: Text (výchozí), Page, Redirect. S AJAX embedem: jQuery událost **`gform_confirmation_loaded`** na document (argument formId) – spouštěná přes jQuery, NEJDE zachytit přes addEventListener. Vícestránkové: gform_page_loaded. BEZ AJAXu + potvrzení Text: plné znovunačtení na stejnou URL – žádná událost, žádné nové zobrazení stránky; jediný hook je `.gform_confirmation_message` / `#gform_confirmation_wrapper_<id>` přes Element Visibility. Potvrzení Redirect → klasický vzor.

**WPForms (WP)** – výchozí ne-AJAX POST + znovunačtení, potvrzení na stejné URL `.wpforms-confirmation-container-full`; volitelný AJAX spouští jQuery **`wpformsAjaxSubmitSuccess`**. Typy potvrzení: Message / Show Page / Go to URL.

**Elementor Pro Forms (WP)** – AJAX; jQuery spouštěná **`submit_success`** na document – `jQuery(document).on('submit_success', fn)`; čistý addEventListener ji NEZACHYTÍ (běžné zjištění při auditu). evt.target.id identifikuje formulář. Popup formuláře se vkládají při otevření – delegace na úrovni document je stejně zachytí. Volitelná akce Redirect → klasický vzor.

**Webflow** – nativní formuláře `<form data-name=...>` v `.w-form`; AJAXové odeslání; úspěch skryje formulář a odkryje sourozence **`div.w-form-done`**; neúspěch `.w-form-fail`. Ve výchozím stavu ŽÁDNÁ dataLayer událost, ŽÁDNÁ změna URL. Hooky: Element Visibility na .w-form-done, vlastní listener, nebo nastavení přesměrování.

**Framer** – formuláře v Reactu, inline výměna za úspěch, žádná navigace, žádná vestavěná GTM událost. Měř přes vlastní listener/sledování elementu nebo přesměrování. Framer umí automaticky zachytit UTM/GCLID do polí formuláře (vestavěná funkce).

**Squarespace** – ve výchozím stavu AJAX + inline zpráva. Blok Form ve verzi 7.1 se vykresluje ve stránce (bez iframu) a ukládá přes `/api/form/SaveFormSubmission` a rozhoduje server Squarespace (204 uloženo, 400 chyba pole, 401 neúspěšná reCAPTCHA), takže samotné odeslání nikdy není konverze. `squarespace-forms.js` se spustí jen tehdy, když Squarespace potvrdí uložení záznamu, jednou na formulář a zobrazení stránky, a funguje i pro formuláře nastavené na přesměrování. Nepokrývá formuláře v lightboxu, formuláře verze 7.0 ani obchodní a členské formuláře. Živě ověřeno 15. 10. 2026 na inline formulářích, formulářích s přesměrováním a formulářích na sdílené stránce v Chromiu, WebKitu a Firefoxu. Další možnosti jsou URL pro přesměrování, nebo pole „Post-Submit HTML“, které vloží a spustí kód až po úspěšném odeslání (de facto konverzní hook; Squarespace podmiňuje JavaScript a vkládání kódu tarifem Core a vyšším a jeho dokumentace k formulářům pro toto pole samostatné omezení neuvádí).

**Wix** – AJAX + inline úspěch; měření přes vlastní integrace v dashboardu Wixu (automaticky spouští konverzi odeslání formuláře) nebo Velo `wixWindow.trackEvent`; surové DOM listenery v GTM jsou ve frameworku Wixu nespolehlivé. „Wix + ručně vložený pixel“ = vysoké riziko, že žádná událost odeslání nebude.

### B. Statické detekční signatury (grepuj stažené HTML + inline JS)

| Technologie | Grepuj | Poznámky |
|---|---|---|
| gtag.js | `googletagmanager.com/gtag/js?id=` ; `gtag('config'` ; `window.dataLayer` | `G-` jen GA4, `AW-` Google Ads. Cookies: _ga, _gcl_au, _gcl_aw |
| Konverze Google Ads | `AW-` ; `gtag('event', 'conversion'` ; `'send_to': 'AW-` | Konfigurace AW- BEZ jakékoli události send_to = jen remarketing; konverze může existovat jen v GTM |
| GTM | `GTM-` ; `googletagmanager.com/gtm.js?id=` ; noscript `ns.html?id=` | Přítomný GTM ≠ přítomný konverzní tag (viz B.2) |
| Meta Pixel | `connect.facebook.net/en_US/fbevents.js` ; `fbq('init'` ; `fbq('track'` ; `facebook.com/tr?id=` | Konverze jsou jen Lead/vlastní události; holé PageView ne. Cookies _fbp, _fbc |
| TikTok | `analytics.tiktok.com/i18n/pixel/events.js` ; `ttq.load(` ; `ttq.track(` | Cookie _ttp |
| LinkedIn | `_linkedin_partner_id` ; `snap.licdn.com/li.lms-analytics/insight.min.js` ; `px.ads.linkedin.com/collect?pid=` | Cookie li_fat_id |
| Microsoft UET | `bat.bing.com/bat.js` ; `window.uetq` ; `UET({ti:` | Cookies _uetsid, _uetvid |
| Cookiebot | `consent.cookiebot.com/uc.js` ; `data-cbid=` | CMP můžou blokovat tagy před souhlasem |
| OneTrust | `cdn.cookielaw.org` ; `otSDKStub.js` ; `OptanonWrapper` | Cookie OptanonConsent |
| CookieYes | `cdn-cookieyes.com/client_data/` | |
| Ostatní CMP | `app.usercentrics.eu` ; `cmp.osano.com` ; `app.termly.io/embed` ; `complianz` ; `klaro` | |
| Consent Mode | `gtag('consent', 'default'` ; `'ad_storage'` | výchozí zamítnutí + žádné napojení CMP = tichá ztráta |
| sGTM / Stape | `gtm.js`/`/gtag/js` načítaný z domény MIMO Google (subdomény jako load., sgtm., ss., data., track., metrics.); `server_container_url` ; `transport_url` ; vlastní loader = skript z vlastní domény s náhodnou cestou | Runtime cookie FPID = silný signál sGTM; zásahy GA na `<subdomain>/g/collect` |
| Embedy formulářů | `embed.typeform.com` ; `form.typeform.com/to/` ; `assets.calendly.com` ; `calendly-inline-widget` ; `js.hsforms.net/forms/embed/` ; `hbspt.forms.create` ; `hs-form-frame` ; `form.jotform.com` | Přítomný embed + jen tagy zobrazení stránky = pravděpodobně rozbité |
| Formulářové pluginy WP | `wp-content/plugins/contact-form-7/` ; `wpcf7` ; `gform_wrapper` ; `wpforms-` ; `elementor-form` | Řekne ti, jakou událost z §A čekat |
| Ostatní analytika | `cdn.segment.com` ; `plausible.io/js` ; `posthog` ; `static.hotjar.com` ; `clarity.ms/tag` | Kontext |
| Zachycení atribuce | skrytá pole pojmenovaná `utm_source`/`gclid` ve formulářích; atribuční skripty třetích stran | Pokus o zachycení atribuce |

V ČR hledej i měřicí kódy Skliku (Seznam.cz) a Heureky (konverzní měření „Ověřeno zákazníky“), které se často vkládají napřímo do šablony nebo přes nativní integraci e-shopové platformy.

#### B.1 Co statické stažení NEDOKÁŽE říct
1. Jestli se události při odeslání skutečně spouštějí (zapojení, souboje, chyby JS)
2. Jestli cookie lišta blokuje tagy uživatelům bez souhlasu
3. Co je uvnitř GTM – dokud kontejner nestáhneš (B.2)
4. Tagy vkládané server-side pro jednotlivé stránky (stahuj i varianty /thank-you)
5. Server-side konverze (CAPI, offline nahrávání) – neviditelné; hledej signály sGTM nebo požádej o kódovou základnu

#### B.2 Čtení GTM kontejneru BEZ přístupu k účtu
Kontejner je veřejný JS soubor: stáhni `https://www.googletagmanager.com/gtm.js?id=GTM-XXXXXXX`. Obsahuje `{"resource":{"macros":[...], "tags":[...], "predicates":[...], "rules":[...]}}` – kompletní konfiguraci. Grepy:
- `"function":"__awct"` → konverzní tag Google Ads EXISTUJE; poblíž `vtp_conversionId`/`vtp_conversionLabel` = přesné AW-id/label
- `__gaawe` tag události GA4; `__gaawc`/`__googtag` konfigurace; `__sp` remarketing Ads; `__flc` Floodlight; `__html` Custom HTML (lepidlo pro pixel/CAPI); `__cvt_` vlastní šablony (Facebook/TikTok/Stape)
- Spouštěče: `__fsl` listener odeslání formuláře; `__cl`/`__lcl` kliky; `__evl` viditelnost elementu; `__hl` změna historie (SPA)
- Predikáty: `"arg1":"gtm.formSubmit"`, názvy vlastních událostí jako `"arg1":"typeform_submit"` – přesně na kterou dataLayer událost konverzní tag čeká; pak ověř, že ji stránka skutečně pushuje
- **GTM vyjadřuje chyby konfigurace jako ABSENCI, a to je ta nejdůležitější věc,
  kterou je potřeba pochopit při čtení publikovaného kontejneru.** Špatně nakonfigurovaný tag
  se nepublikuje jako rozbitý tag. Nepublikuje se vůbec. Ověřené příčiny, proč tag
  zmizí z `gtm.js`, zatímco zbytek kontejneru se zkompiluje normálně:
  - tag je **pozastavený**
  - **povinné pole je prázdné** (tag Ads s prázdným conversion label)
  - **pole obsahuje neplatnou hodnotu** (conversion ID vložené jako `AW-123123123` místo
    samotných číslic)
  - tag nemá připojený **žádný spouštěč**

  Dále ověřeno neúspěšným pokusem postavit opak: GTM nepublikuje
  konverzní tag s prázdným polem měny ani tag události GA4 s prázdným measurement
  ID. Tyto chyby v publikovaném kontejneru nikdy nenajdeš, protože kontejner
  je obsahovat nemůže. Pokud uživatel popisuje symptom, který by takovou chybu vyžadoval, tag je buď
  nepublikovaný, pozastavený, nebo nebyl nikdy uložen.

  Chybějící `__awct` tedy znamená, že **žádný konverzní tag není živý**. Neznamená to, že žádný tag neexistuje, a
  nikdy to neopravňuje říct uživateli, který ho postavil, že žádný nemá. Každá z těchto možností je
  zvenku neviditelná a rozlišit je dokáže jen API (viz poznámka o přístupu ke kontejneru v `audit-playbook.md`). Proto také
  uživatel, který trvá na tom, že „tag tam je, právě se na něj dívám“, obvykle mluví pravdu.

- **Pozastavené tagy tu nejsou vidět a `__paused` je past.** GTM pozastavený tag z publikovaného kontejneru úplně vynechá, místo aby ho označil. Ověřeno na dvou jinak identických kontejnerech: živý nese `__awct`, své conversion ID a label; pozastavený nenese nic z toho.
  **`__paused:1` nečti jako důkaz.** Objevuje se v každém kontejneru jako součást interního registru typů tagů GTM, vedle `__tl`, `__tg` a `__ytl`. Říká, že typ tagu v GTM existuje, ne že tento kontejner má pozastavený tag. Testovaný agent došel ke správné odpovědi právě chybným čtením tohoto údaje, což je štěstí, ne diagnóza, a u dalšího kontejneru to povede k sebevědomé chybné odpovědi.
  Když uživatel věří, že tag existuje, a ty žádný nenajdeš, řekni, že žádný tag není **živý**, uveď pozastavení jako pravděpodobnou příčinu a potvrď to přes API (viz `audit-playbook.md`). Nikdy to nepředkládej jako něco, co jsi pozoroval v `gtm.js`.
- Prohledej celý soubor na `AW-`, `conversionLabel`, ID pixelů. Žádná shoda = kontejner NEMÁ žádné konverzní tagy, ať stránka slibuje cokoli.

#### B.3 Jak fungují stávající detektory
Wappalyzer/BuiltWith: databáze regulárních výrazů nad src skriptů, HTML, globálními proměnnými JS, cookies. Tag Assistant: instrumentuje živou stránku, ukazuje spuštěné tagy + parametry zásahů. Meta Ads Data Advisor (dříve Pixel Helper): kontroluje stav fbq + pozorované požadavky /tr. Headless ekvivalent: sleduj síť + vyhodnoť `fbq.getState()`.

### C. Dynamické kontroly (headless prohlížeč / Playwright)

Průchod načtením stránky – zaznamenej požadavky, porovnej:

| Dodavatel | Signatura zásahu |
|---|---|
| GA4 | `google-analytics.com/g/collect`, `analytics.google.com/g/collect`, `region1.google-analytics.com/g/collect` (v=2&tid=G-...&en=<event>) – nebo /g/collect na first-party doméně sGTM |
| Google Ads | `googleads.g.doubleclick.net/pagead/viewthroughconversion/<id>/`, `googleadservices.com/pagead/conversion/<id>/`, `google.com/pagead/1p-conversion/` |
| Meta | `facebook.com/tr` (id=<pixel>&ev=<event>; ev=Lead při odeslání) |
| TikTok | `analytics.tiktok.com/api/v2/pixel` |
| LinkedIn | `px.ads.linkedin.com/collect?pid=` |
| Microsoft | `bat.bing.com/action/0?ti=` |

Kontroly:
1. **Podmínění souhlasem**: načti bez interakce – které zásahy se spustí před souhlasem? Zkontroluj gcs=/gcd=. Spusť znovu po odsouhlasení CMP. (V EU/ČR se reklamní a analytické zásahy s cookies před souhlasem spouštět nesmějí; pingy Consent Mode bez cookies jsou jiná kategorie.)
2. **Stav za běhu**: výpis `window.dataLayer`, `typeof google_tag_manager`, `fbq.getState()`, `typeof ttq`, `window.uetq`, `window.HubSpotFormsV4`.
3. **Simulace odeslání** (staging/testovací data, označená jako test): nejdřív připoj listenery z §A (message události, wpcf7mailsent, jQuery hooky pro submit_success/gform_confirmation_loaded), vyplň + odešli, ověř: (a) pushnutá dataLayer událost, (b) spuštěný síťový požadavek třídy konverze, (c) klasifikované UX úspěchu (změna URL vs inline výměna). Porovnej window.dataLayer před a po.
4. **Přímá návštěva děkovací stránky**: načti /thank-you napřímo – spustí se konverzní tagy při holém načtení? (riziko falešných konverzí)
5. **Odposlech postMessage**: před interakcí s embedy vlož `window.addEventListener('message', m => log(m.origin, m.data))`.

### D. Seznam grepů pro kódovou základnu

Přítomnost:
```
grep -rn "gtag("  "GTM-"  "googletagmanager"  "dataLayer"  "fbq("  "ttq\."  "_linkedin_partner_id\|licdn"  "uetq\|bat.bing"
grep -rn "@next/third-parties\|GoogleTagManager\|GoogleAnalytics\|sendGTMEvent\|sendGAEvent"
grep -rn "react-gtm-module\|react-ga4\|nextjs-google-analytics"
grep -rn "analytics.track\|segment\|posthog.capture\|plausible("
```
Zapojení konverzí (obvykle chybějící část):
```
grep -rn "send_to"
grep -rn "'event', 'conversion'\|\"event\", \"conversion\""
grep -rn "generate_lead\|form_submit\|formSubmit"
grep -rn "onSubmit\|handleSubmit"   # pak každý handler PŘEČTI:
#   obsahuje větev úspěchu (po await fetch) gtag/fbq/dataLayer.push?
#   varovný signál: fetch('/api/contact') → setSubmitted(true) bez volání měření
grep -rn "router.push\|redirect(" -- **/contact* **/form*
```
Typy selhání v SPA: GA4/GTM načtený jednou, žádné měření změn historie; špatná strategie next/script; tagy jen v jednom layoutu; děkovací stránka navigovaná na straně klienta, takže spouštěč Page View při prvním načtení se nikdy nespustí.

Server-side:
```
grep -rn "graph.facebook.com"                                   # Meta CAPI
grep -rn "google-analytics.com/mp/collect\|api_secret"          # GA4 Measurement Protocol
grep -rn "googleads\|ConversionUploadService\|ClickConversion"  # offline konverze Ads
grep -rn "gclid\|wbraid\|gbraid\|fbclid\|msclkid\|li_fat_id"    # zachycení click ID
grep -rn "utm_source" -- **/*form*                              # zachycení do skrytých polí
```
Křížová kontrola: názvy dataLayer událostí pushované v kódu musí PŘESNĚ odpovídat řetězcům predikátů ve staženém kontejneru gtm.js – neshoda (`formSubmitted` v kódu vs `form_submit` v GTM) = úplné tiché selhání.

## 2. Dodávané detektory: otestovaný snippet plus importovatelný GTM recept

Pro kterýkoli z nich sestav sloučený kontejner proti libovolnému cíli:

```
python3 ../scripts/build_recipe.py --tool <slug> --send <google-ads|ga4|meta|linkedin|tiktok|microsoft> [ids] -o import-me.json
```

| Slug | Nástroj | Moment | dataLayer událost |
|---|---|---|---|
| `acuity-scheduling` | Acuity Scheduling | rezervace schůzky | `acuity_appointment_scheduled` |
| `cal-com` | Cal.com | rezervace schůzky | `calcom_booking_successful` |
| `calendly` | Calendly | rezervace schůzky | `calendly_event_scheduled` |
| `contact-form-7` | Contact Form 7 | odeslání formuláře | `contact_form_7_submitted` |
| `divi-forms` | Divi Forms | odeslání formuláře | `divi_form_submitted` |
| `elementor-forms` | Elementor Forms | odeslání formuláře | `elementor_form_submitted` |
| `fluent-forms` | Fluent Forms | odeslání formuláře | `fluent_forms_submitted` |
| `formidable-forms` | Formidable Forms | odeslání formuláře | `formidable_forms_submitted` |
| `forminator` | Forminator | odeslání formuláře | `forminator_form_submitted` |
| `framer-forms` | Framer Forms | odeslání formuláře | `framer_form_submitted` |
| `gravity-forms` | Gravity Forms | odeslání formuláře | `gravity_form_submitted` |
| `hubspot-forms` | HubSpot Forms | odeslání formuláře | `hubspot_form_submitted` |
| `jotform` | Jotform | odeslání formuláře | `jotform_form_submitted` |
| `ninja-forms` | Ninja Forms | odeslání formuláře | `ninja_forms_submitted` |
| `squarespace-forms` | Squarespace Forms | odeslání formuláře | `squarespace_form_submitted` |
| `tally` | Tally | odeslání formuláře | `tally_form_submitted` |
| `typeform` | Typeform | odeslání formuláře | `typeform_form_submitted` |
| `webflow-forms` | Webflow Forms | odeslání formuláře | `webflow_form_submitted` |
| `wix-forms` | Wix Forms | odeslání formuláře | `wix_form_submitted` |
| `wix-scheduling` | Wix Bookings | provedená rezervace | `wix_appointment_scheduled` |
| `wpforms` | WPForms | odeslání formuláře | `wpforms_form_submitted` |
| `ws-form` | WS Form | odeslání formuláře | `ws_form_submitted` |

**Spolehlivost detekce.** Většina z nich se spouští na vlastní událost úspěchu nástroje nebo na
potvrzený stav úspěchu, což je přesné. `acuity-scheduling` se spustí jen tehdy, když to nahlásí snippet,
který Acuity spouští po rezervaci, takže ten snippet potřebuje mít i v Acuity, a
počítá i nákupy balíčků a dárkových poukazů, pokud spouštěč nefiltruje `acuity_type` na
`appointment`. `cal-com` počítá i rezervace, které stále čekají na
potvrzení hostitelem, označené `booking_status` `PENDING`. `hubspot-forms` počítá i
odeslání, která bot filtr HubSpotu zařadí do Spamu. `framer-forms` se spouští, když vlastní formulářový
endpoint Frameru odpoví na jeho požadavek úspěchem. `squarespace-forms` se spouští jen tehdy, když Squarespace
potvrdí uložení, přes své vlastní značky úspěchu nebo svůj ukládací požadavek, nikdy jen na
samotné odeslání. `wix-forms` se spouští, když se uvnitř formuláře objeví vlastní děkovací
zpráva Wixu, kterou Wix ukáže až po uložení záznamu. Pokrývá
aktuální formuláře Wixu s inline děkovací zprávou, ne starší kontaktní formuláře Wixu ani formuláře
nastavené tak, aby po odeslání přešly na jinou stránku.

## Univerzální vzory

Nejsou to záložní řešení poslední instance. Dva z nich jsou správnou primární odpovědí pro
celé kategorie podnikání.

| Slug | Pokrývá | Poznámky |
|---|---|---|
| `phone-click` | Klik na odkaz `tel:` | **Nejvíce podměřovaná konverze vůbec.** Pro instalatéra, zubaře, pokrývače nebo právníka *je* konverzí telefonát a žádný formulář neexistuje. Počítá záměr, ne přijaté hovory; pokud potřebuješ přesnost na úrovni přijatých hovorů, použij číslo pro call tracking |
| `thank-you-page` | Příchod na potvrzovací stránku | Uprav seznam cest nahoře. Zvládá single-page aplikace sledováním změn historie, což je důležité, protože web v Reactu nebo Nextu mění URL bez zobrazení stránky a spouštěč děkovací stránky potichu počítá nulu |
| `generic-ajax-form` | Inline úspěch po AJAXovém odeslání | Dlouhý chvost neznámých formulářových nástrojů. Odmítá se spustit jen na samotné odeslání: čeká na signál úspěchu a vzdá to, pokud se objeví viditelná validační chyba. Slabší než pojmenovaný detektor, takže vždy upřednostni ten, pokud existuje |
| `file-download` | Klik na odkaz na dokument nebo médium | Ceníky, brožury, technické listy. GA4 to už sbírá nativně; použij ho, když signál potřebuješ v Google Ads nebo Metě, které ho nativně nesbírají |

## 3. Dlouhý chvost

**Nikdy nikomu neříkej, že jeho nástroj není podporovaný.** Každý konverzní moment spadá do jednoho z
instalačních tvarů níže a univerzální vzory pokrývají nástroje bez pojmenovaného detektoru.
Některé z těchto nástrojů mají také nativní server-side integrace od vlastní platformy a
spravované nástroje tam uvedené je můžou pokrývat jako vestavěné spouštěče; obojí je v `server-side.md`. Co
„žádný snippet“ znamená, je jen to, že bezplatný detektor v prohlížeči z tohoto skillu zatím neexistuje.

**Tvar 1, listener na stránce** (28): ActiveCampaign, Kit, AWeber, Mailchimp, Klaviyo,
Marketo, Pipedrive, Duda, Avada, Beaver Builder, GoHighLevel, Unbounce,
Instapage, Leadpages, Paperform, Fillout, Formstack, Zoho Forms, HelloBar, OptinMonster,
ConvertBox, Thrive Leads, HubSpot Meetings, Chili Piper, Intercom, Crisp,
Tawk.to, Drift.

(Pro české nástroje jako SmartEmailing nebo Ecomail, jejichž formuláře se vykreslují přímo ve stránce, obvykle platí také tvar 1; ověř chování konkrétního formuláře.)

**Tvar 2, WordPress, ale ne odeslání formuláře** (6): LearnDash, LearnPress, Tutor LMS, Paid
Memberships Pro, Ultimate Member, Easy Digital Downloads.

**Tvar 3, dvoudílná instalace** (2): Pardot, Salesforce Web-to-Lead.

**Tvar 4, konverze na cizí doméně** (5): Kajabi, Teachable, Thinkific,
ThriveCart, pokladna ClickFunnels.


## Instalační tvary

Zjisti, který platí, a pak jednej.

**Tvar 1. Funguje listener na stránce.** Nástroj se vykresluje ve stránce a vysílá něco
pozorovatelného: vlastní JS událost, callback úspěchu nebo objevení elementu úspěchu. Použij
`generic-ajax-form`, nebo napiš pojmenovaný detektor podle kteréhokoli dodaného snippetu.

**Tvar 2. Stejná doména, ale moment není odeslání formuláře.** Zápis do kurzu, registrace
členství, dokončení kurzu. Obvykle neexistuje žádná událost odeslání, na kterou se napojit. Použij
`thank-you-page` na URL po zápisu, nebo hook platformy, pokud existuje.

**Tvar 3. Polovina kódu musí jít dovnitř vlastního nástroje dodavatele.** Klasické formuláře Pardot
jsou iframy servírované z domény Salesforce, takže nic na nadřazené stránce do nich nevidí.
Oprava je kód vložený do vlastního děkovacího nebo dokončovacího pole dodavatele, který
pošle zprávu ven nadřazené stránce, plus listener, který ji zachytí. `acuity-scheduling` je
dodaný příklad (`acuity-scheduling-field.html` jde do pole Custom Conversion
Tracking v Acuity, `acuity-scheduling.js` zachytí jeho zprávu). Proveď uživatele
obrazovkou dodavatele; odpověď jen ve formě snippetu neexistuje.

**Tvar 3b. Moment, o kterém ví jen backend.** Registrace v SaaS, vytvořený účet,
lead přijatý přes API. Žádná událost v prohlížeči vůbec neexistuje, takže se nehodí žádný snippet a
nepomůže žádný GTM recept. Musí to nahlásit backend (přímá API platforem nebo spravovaný
nástroj, který páruje backendovou událost s click ID z prohlížeče, viz `server-side.md`), a
click ID se musí z relace v prohlížeči přenést zvlášť. Nákupy v e-commerce
tento tvar nejsou; ty se řeší přes `ecommerce-platforms.md`.

**Tvar 4. Konverze proběhne na doméně, kterou uživatel nevlastní.** Kajabi, Teachable,
Thinkific, ThriveCart, hostované pokladny. Několik z nich nabízí pole pro měřicí kód pokladny,
takže pixel se spustit může. **Co nepřejde, je click ID**, protože žije v cookie
na vlastní doméně uživatele a z domény dodavatele je nečitelné. Prodej se zaznamená bez
připojeného kliku, takže ho reklamní platforma nedokáže připsat.

Řekni to na rovinu. Není to chyba konfigurace a žádný snippet to neopraví. Možnosti
jsou propojení napříč doménami tam, kde ho dodavatel podporuje, nebo server-side zachycení, které
přenese identifikátor server-to-server (`server-side.md`). Je to nejsilnější
skutečný argument pro server-side měření v tomto skillu, takže je to zároveň případ, kde musí být každé
doporučení nejpečlivěji podložené, ne předpokládané.

## Když tu nic nesedí

1. **Zeptej se, co se stane po odeslání.** Přesměrování na novou URL, inline zpráva, nebo nic
   viditelného? Už samotná odpověď určí tvar.
2. **Podívej se na stránku.** Sekce A výše pokrývá čtyři
   vzory odeslání a jak je od sebe rozlišit.
3. **Zkontroluj, jestli to platforma už nedělá.** Nativní integrace jsou zdarma a
   udržované platformou tam, kde pokrývají moment a cíl (`server-side.md`).
   Začni nativní cestou a pak vedle ní předlož ostatní možnosti.
4. **Teprve pak** sáhni po `generic-ajax-form` nebo `thank-you-page`.

Pokud postavíš fungující detektor pro nástroj, který tu není uvedený, stojí za to ho přispět zpět.


## 4. Momenty v e-commerce

Problém odvozování popsaný výše u nákupů většinou neexistuje, protože existuje záznam
objednávky. Použij vlastní rozhraní platformy pro potvrzené objednávky a odvozování nikdy znovu nestav:

- **Shopify:** `checkout_completed` přes web pixel, nebo nativní kanál, který to udělá za tebe. Pravidlo spouštění na potvrzený úspěch je splněné už z principu.
- **WooCommerce:** server-side hooky objednávek (`woocommerce_payment_complete`, `woocommerce_thankyou`), s příznakem „změřeno“ v meta objednávky, aby obnovení stránky nikdy nezapočítalo dvakrát.
- **Easy Digital Downloads:** `edd_update_payment_status` pro životní cyklus objednávky.
- **Hostované pokladny na doméně dodavatele** (Kajabi, Teachable, ThriveCart a podobné) jsou tvar 4 výše: pixel se spustit může, ale click ID nepřejde mezi doménami, což je strukturální limit, ne chyba konfigurace.
- **Obchody na míru:** momentem je webhook nebo handler potvrzení objednávky. Nic není potřeba odvozovat.

Úplné podrobnosti o platformách, kalendář ukončení podpory a společná mechanika e-commerce (deduplikace, správnost hodnoty, feedy, vratky) jsou v `ecommerce-platforms.md`.
Klíčové zdroje: contactform7.com/dom-events; docs.gravityforms.com gform_confirmation_loaded; developer.calendly.com notifikace nadřazenému oknu; typeform.com/developers/embed/callbacks; developers.hubspot.com globální události formulářů (v4) + legacydocs (v2); developers.google.com/tag-platform/devguides/existing; simoahava.com vnitřnosti snippetu kontejneru; conversiontracking.io návody pro Jotform/Typeform/iframy; analyticsmania.com návody GTM pro jednotlivé platformy; trackingchef.com série o neprůstřelném měření formulářů; dumbdata.co listenery; freak.marketing Squarespace; framer.com nápověda k UTM/ID reklam; stape.io dokumentace vlastního loaderu; zdrojový kód wappalyzer.
