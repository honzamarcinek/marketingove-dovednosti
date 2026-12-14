# Google Ads

## Část A: nastavení od nuly

Řízené nastavení pro propojení formulářového nebo rezervačního nástroje s Google Ads. Agent se do reklamního účtu uživatele obvykle přihlásit nemůže, takže kroky v účtu přesně říkají, kam kliknout a co nahlásit zpět. Kroky na webu a v GTM možná zvládne agent přímo.

Poznámka k rozhraní: názvy položek menu níže jsou v anglické verzi rozhraní. Pokud má uživatel Google Ads v češtině, odpovídají jim české popisky (např. Goals → Cíle, Conversions → Konverze, Summary → Souhrn).

**Obsah**
- Než začneš (vyber cestu A, nebo B)
- Cesta A, s Google Tag Managerem (kroky 1 až 5, doporučeno)
- Cesta B, bez Google Tag Manageru (kroky 6 až 8)
- Krok 9, kontrola automatického označování (obě cesty)
- Poznámka k Enhanced Conversions, pak Ověření a Běžná selhání

### Než začneš

Potřebuješ tři věci:

- Přístup k účtu Google Ads (má ho uživatel, ty ho navádíš).
- Formulářový nebo rezervační nástroj, o který jde. Tento skill má detekční recepty pro 22 formulářových a rezervačních nástrojů a k tomu 4 univerzální vzory (kliky na telefon, stažení souborů, děkovací stránky a obecné AJAXové formuláře). Úplný seznam s kanonickými názvy dataLayer událostí je v `../assets/gtm-recipes/event-map.json` a `../assets/snippets/README.md`. Příklad: Gravity Forms pushuje `gravity_form_submitted`. Podporované nástroje jsou Acuity Scheduling, Cal.com, Calendly, Contact Form 7, Divi Forms, Elementor Forms, Fluent Forms, Formidable Forms, Forminator, Framer Forms, Gravity Forms, HubSpot Forms, Jotform, Ninja Forms, Squarespace Forms, Tally, Typeform, Webflow Forms, Wix Forms, Wix Bookings, WPForms a WS Form.
- Rozhodnutí o instalační cestě. Zkontroluj ve zdrojovém kódu stránky snippet kontejneru `GTM-`, nebo se zeptej uživatele. Pokud je GTM nainstalovaný, použij cestu A. Pokud ne, použij cestu B. Nikdy nedělej obojí, to dvojitě započítává.

Před instalací čehokoli proveď také rychlou předběžnou kontrolu duplicit. Stáhni zdrojový kód stránky a hledej stávající ID `AW-`, volání `gtag('event', 'conversion'` nebo stávající konverzní tag Google Ads uvnitř GTM kontejneru. Pokud se stejná reálná akce už měří, oprav nebo nahraď to nastavení, místo abys navrch přidával druhé. Dva tagy pro jeden formulář jsou klasické nastavení pro nadpočítávání.

Jak do sebe části zapadají, abys to mohl uživateli vysvětlit:

1. Detekční kód sleduje formulář a pushne dataLayer událost v okamžiku, kdy ho někdo skutečně odešle.
2. Konverzní tag Google Ads tu událost zachytí a nahlásí konverzi pomocí Conversion ID a Label.
3. Conversion Linker (cesta A) nebo Google tag (cesta B) uloží gclid, click ID, které Google připojuje k URL reklam, když je zapnuté automatické označování.
4. Google spáruje konverzi s uloženým click ID a konverze se zobrazí u kampaně, která si ji vysloužila.

Hodnoty, které cestou od uživatele sesbírej, aby se nic nezaseklo uprostřed:

- Conversion ID a Conversion label (krok 2).
- Jestli je zapnuté automatické označování (krok 9).
- Co ukazuje sloupec Status u konverzní akce, kdykoli je ověření sporné.

### Cesta A, s Google Tag Managerem (doporučeno)

Cílový stav: GTM obstarává veškeré naslouchání a spouštění a do kódu webu se nic nevkládá. Uživatel udělá kroky 1 a 2 ve svém účtu Google Ads a nahlásí zpět 2 hodnoty. Kroky 3 až 5 agent obvykle zvládne sám, pokud má přístup do GTM, jinak jimi uživatele provede.

**Krok 1 – Vytvoř konverzní akci v Google Ads**
- **Cíl.** Vytvořit konverzní akci typu Website, aby Google Ads měl k čemu odeslání zaznamenávat.
- **Udělej tohle.** Požádej uživatele, aby se přihlásil do Google Ads, klikl v levém menu na ikonu Goals, pak Conversions, pak Summary a pak na + Create conversion action (starší účty ukazují + New conversion action). Zvolí Website. Pokud se Google zeptá na adresu webu a web proskenuje, přeskoč návrhy „Automatically without code“ a zvol ruční přidání konverzní akce. Kategorii nastav na Submit lead form (u Acuity Scheduling, Cal.com, Calendly nebo Wix Bookings použij Book appointment), dej akci jasný název jako „Odeslaný leadový formulář“, hodnotu nech vypnutou nebo použij jednu hodnotu na konverzi, počítání nastav na One a ulož.
- **Očekávej.** Nová akce se objeví v Goals, Conversions, Summary se stavem „Unverified“. Ten stav je v tuto chvíli normální.
- **Při chybě.** Pokud uživatel vidí jen zjednodušenou obrazovku bez menu Goals, účet je v Smart Mode a nejdřív se musí přepnout do expertního režimu. Pokud jediná nabízená možnost měří návštěvy stránek podle URL, šel cestou „Automatically without code“, která počítá načtení stránek místo skutečných odeslání. Vrať se a přidej akci ručně.

**Krok 2 – Získej Conversion ID a Conversion Label**
- **Cíl.** Získat 2 hodnoty, které tag potřebuje: Conversion ID (číslice za AW-) a Conversion Label.
- **Udělej tohle.** Požádej uživatele, aby v tabulce Summary klikl na název nové konverzní akce, sjel k sekci „Tag setup“ a klikl na „Use Google Tag Manager“. Ať ti přečte Conversion ID a Conversion label, které se tam ukazují. Možnost „Install the tag yourself“ ukazuje stejné 2 hodnoty uvnitř kódu, za `AW-` a za lomítkem v `send_to`.
- **Očekávej.** Conversion ID složené jen z číslic (např. 123456789) a Conversion label jako krátký řetězec s velkými i malými písmeny (např. AbCdEfGhIj).
- **Při chybě.** Chybějící sekce „Tag setup“ obvykle znamená, že akce byla vytvořena jako akce podle URL nebo importovaná akce, která label nemá. Vytvoř ji znovu ručně podle kroku 1. Pokud ID, které ti přečte, začíná na AW-, prostě prefix odstraň, skript ho odstraní i sám.

**Krok 3 – Sestav importní soubor**
- **Cíl.** Vytvořit 1 soubor GTM kontejneru, který obsahuje detekční tag nástroje, konverzní tag Google Ads a tag Conversion Linker.
- **Udělej tohle.** Spusť tohle, s dosazeným klíčem nástroje z `../assets/gtm-recipes/event-map.json` a 2 hodnotami z kroku 2. `python3 ../scripts/build_recipe.py --tool {tool} --send google-ads --conversion-id {id} --conversion-label {label} -o import-me.json` Skript používá jen standardní knihovnu Pythonu a lze ho spustit z jakékoli složky, cesty se odvozují relativně k souboru skriptu.
- **Očekávej.** Skript vypíše „wrote import-me.json“ a k tomu, jakou dataLayer událost detekuje a kam posílá.
- **Při chybě.** „invalid choice“ u --tool znamená, že klíč nástroje je překlepnutý nebo nepodporovaný, zkontroluj 26 klíčů v `../assets/gtm-recipes/event-map.json`. Stížnost na chybějící --conversion-id nebo --conversion-label znamená, že hodnoty z kroku 2 nebyly předány.
- **Jen Acuity.** Acuity potřebuje druhý soubor. Vlož `../assets/snippets/acuity-scheduling-field.html` do pole Custom Conversion Tracking v Acuity (Integrations, pak Custom Conversion Tracking) s vlastní adresou webu v `SITES`, jinak se žádná rezervace na stránku nikdy nedostane. Acuity to pole spouští i pro nákupy balíčků a dárkových poukazů, takže počítej jen události, kde je `acuity_type` rovno `appointment`.

**Krok 4 – Importuj soubor do GTM**
- **Cíl.** Načíst 3 tagy a jejich spouštěč do stávajícího GTM kontejneru webu, aniž by se cokoli, co už tam je, změnilo.
- **Udělej tohle.** V Google Tag Manageru otevři kontejner webu, klikni na Admin, pak Import Container. Vyber soubor import-me.json, zvol Existing workspace (obvykle Default Workspace), zvol Merge a pak Rename conflicting tags, triggers, and variables. Zkontroluj náhledový dialog a klikni na Confirm.
- **Očekávej.** Náhledový dialog uvádí zhruba 3 přidané tagy a 1 přidaný spouštěč, žádná smazání. Po potvrzení ukazuje pracovní prostor nové tagy.
- **Při chybě.** Pokud kontejner už tag Conversion Linker měl, import vytvoří přejmenovaný duplikát. Nech 1 a druhý smaž. Pokud náhled ukazuje smazání, zastav se, místo Merge bylo vybráno Overwrite.

**Krok 5 – Náhled, test, publikování**
- **Cíl.** Prokázat, že se tagy spustí při skutečném odeslání, než je pustíš naostro.
- **Udělej tohle.** V GTM klikni na Preview, připoj se ke stránce s formulářem a odešli testovací záznam (na produkčním webu se nejdřív zeptej uživatele). V okně Tag Assistant hledej událost nástroje (například `gravity_form_submitted`) na časové ose vlevo a ověř, že se na ni spustil tag „Google Ads Conversion“. Pak se vrať do GTM a klikni na Submit, pak Publish.
- **Očekávej.** Detekční událost se objeví přesně jednou na odeslání a konverzní tag se ukazuje jako Fired.
- **Při chybě.** Pokud se detekční událost nikdy neobjeví, formulář může být v iframu z jiné domény, nebo byl nástroj špatně odhadnut. Znovu to porovnej s tabulkou v `../assets/snippets/README.md`. Pokud se událost objeví dvakrát, detekční snippet je nainstalovaný dvakrát (vložený v head webu a naimportovaný do GTM), jeden odstraň.

### Cesta B, bez Google Tag Manageru

Cílový stav: 3 části kódu jsou v `<head>` webu přes nastavení vlastního kódu platformy. Detekční snippet, Google tag a malý listener, který spustí konverzi. Účet GTM není potřeba.

**Krok 6 – Vytvoř konverzní akci a získej ID**
- **Cíl.** Stejný jako v cestě A: získat konverzní akci plus její Conversion ID a Conversion Label.
- **Udělej tohle.** Postupuj přesně podle kroků 1 a 2 výše. Na obrazovce Tag setup je tu přirozenou volbou „Install the tag yourself“ a obě hodnoty jsou vidět uvnitř kódu, který ukazuje.
- **Očekávej.** Konverzní akci se stavem „Unverified“ plus zapsané ID a label.
- **Při chybě.** Stejné typy selhání jako v krocích 1 a 2.

**Krok 7 – Nainstaluj detekční snippet**
- **Cíl.** Zařídit, aby web oznamoval každé odeslání jako dataLayer událost.
- **Udělej tohle.** Zkopíruj odpovídající soubor `../assets/snippets/{tool}.js` z tohoto repozitáře a vlož ho do tagu `<script>` v `<head>` webu přes nastavení vlastního kódu platformy (například skripty v hlavičce WordPressu, vlastní kód ve Webflow, vlastní kód ve Frameru).
- **Očekávej.** Po testovacím odeslání ukáže spuštění `window.dataLayer.filter(e => e.event)` v konzoli prohlížeče událost nástroje (například `typeform_form_submitted`) přesně jednou.
- **Při chybě.** Nic v dataLayer znamená, že snippet není na stránce s formulářem, nebo byl použit snippet pro jiný nástroj. Událost spuštěná dvakrát znamená, že byl nainstalovaný dvakrát.
- **Jen Acuity.** Acuity potřebuje druhý soubor. Vlož `../assets/snippets/acuity-scheduling-field.html` do pole Custom Conversion Tracking v Acuity (Integrations, pak Custom Conversion Tracking) s vlastní adresou webu v `SITES`, jinak se žádná rezervace na stránku nikdy nedostane. Acuity to pole spouští i pro nákupy balíčků a dárkových poukazů, takže počítej jen události, kde je `acuity_type` rovno `appointment`.

**Krok 8 – Přidej Google tag a konverzní listener**
- **Cíl.** Načíst tag Googlu a spustit konverzi, kdykoli se objeví detekční událost.
- **Udělej tohle.** Vlož tohle do `<head>` webu, až bude na místě i detekční snippet. Nahraď `AW-XXXXXXXXX` řetězcem AW- plus Conversion ID, `YYYYYYYYYYY` Conversion Labelem a `TOOL_EVENT_NAME` kanonickou událostí z `../assets/gtm-recipes/event-map.json`.

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXX');
</script>

<!-- Conversion listener. Fires when the detection event is pushed -->
<script>
  (function () {
    window.dataLayer = window.dataLayer || [];
    var originalPush = window.dataLayer.push;
    window.dataLayer.push = function (obj) {
      var result = originalPush.apply(this, arguments);
      if (obj && obj.event === 'TOOL_EVENT_NAME') {
        gtag('event', 'conversion', {
          'send_to': 'AW-XXXXXXXXX/YYYYYYYYYYY'
        });
      }
      return result;
    };
  })();
</script>
```

V EU/ČR: před tímto kódem musí být nastavený výchozí stav Consent Mode (`gtag('consent', 'default', ...)` s odmítnutím) a jeho aktualizace z CMP po udělení souhlasu, jinak tag poruší pravidla pro cookies, nebo naopak konverze ztratí (viz D1 níže).

- **Očekávej.** Při testovacím odeslání ukáže záložka Network v prohlížeči požadavek na googleadservices.com nebo google.com obsahující `/pagead/conversion/` s ID a labelem.
- **Při chybě.** Žádný konverzní požadavek obvykle znamená, že zůstal nenahrazený zástupný text (hledej ve zdrojovém kódu stránky XXXXXXXXX), nebo že název události přesně neodpovídá kanonickému názvu. Odpověď typu 400 často znamená špatný label.

### Kontrola automatického označování (obě cesty)

**Krok 9 – Ověř, že je automatické označování zapnuté**
- **Cíl.** Zajistit, aby každý klik na reklamu nesl gclid, click ID, podle kterého Google páruje konverzi zpět s reklamou. Bez něj nelze označeným konverzím připsat kredit.
- **Udělej tohle.** Požádej uživatele, aby v Google Ads klikl na ikonu Admin, pak Account settings, pak sekci Auto-tagging, a ověřil, že je zaškrtnuté políčko „Tag the URL that people click through from my ad“. Pokud ne, ať ho zaškrtne a klikne na Save.
- **Očekávej.** Zaškrtnuté políčko. Klik na některou z jejich vlastních reklam vede na URL obsahující `?gclid=`.
- **Při chybě.** Pokud je políčko zapnuté, ale vstupní URL gclid nemají, web odstraňuje parametry URL přesměrováním. Viz kontroly řetězce click ID v části B níže a v `audit-playbook.md`.

### Enhanced Conversions

Toto nastavení zaznamená konverzi, ale e-mail leadu s ní neposílá. Bezplatný další krok je v prohlížeči: zapni enhanced conversions u konverzní akce a dodej user-provided data v GTM (automatická detekce, CSS selektor, nebo dataLayer proměnná) nebo v Google tagu. Trpí stejnými ztrátami z blokátorů a cookies jako tag. Server-side cesty (uploader, spravovaný nástroj, nebo odeslání z vlastního backendu) jsou alternativou tam, kde blokátory nebo iframy brání prohlížeči e-mail vidět. Pokud na kvalitě párování účtu záleží, viz `server-side.md`.

### Ověření

Jen pozorovatelné kontroly, v tomto pořadí:

1. **Tag Assistant.** Otevři tagassistant.google.com, připoj se k webu, odešli test a ověř, že se konverzní tag Google Ads spustí na detekční událost.
2. **Sloupec Status.** V Goals, Conversions, Summary ukazuje akce zpočátku „Unverified“. To je normální až 48 hodin, občas 72. Pak by se měl stav změnit na „Recording conversions“. „No recent conversions“ poté pořád znamená, že je tag zdravý, jen je ticho.
3. **Odkaz Troubleshoot.** Najetí myší na zaseknutý stav „Unverified“ nebo „Tag inactive“ ukáže odkaz Troubleshoot, který spustí Tag Assistant proti webu. Použij ho, než budeš předpokládat nejhorší.
4. **Test skutečným klikem na reklamu.** Konverze z webu se počítají jen po kliknutí na reklamu. Holé testovací odeslání dokazuje, že se tag spouští, ale jako konverze se neobjeví. Klikni na živou reklamu, odešli formulář a další den zkontroluj.
5. **Pravidlo 3 dnů.** Nikdy nesuď reportovací okno, které skončilo před méně než 3 dny. Konverze se zapisují k datu kliku a dál přicházejí se zpožděním, takže nedávné součty vždy zpětně rostou.
6. **Kontrola duplicit.** V tabulce Summary ověř, že pro tuto reálnou akci existuje jen 1 primární konverzní akce. Pokud je jako primární nastavený i import klíčové události z GA4 pro stejný formulář, jednu degraduj na sekundární, jinak bidding počítá každý lead dvakrát (podrobnosti v části B níže).
7. **Nastav očekávání.** I dokonalé nastavení v prohlížeči typicky mine 10–30 % (podle publika) konverzí kvůli blokátorům reklam, limitům cookies v Safari a cestám napříč zařízeními (klik na telefonu, konverze na notebooku). Tato mezera je daná prostředím, není to chyba. Viz `discrepancies.md`.

### Běžná selhání

U čehokoli, co se po nastavení pokazí (stavy zaseknuté na Unverified, data u Tag inactive, dvojí započítání, Consent Mode zabíjející konverze, odstraňování gclid), projdi katalog selhání v části B níže.

(V ČR běží vedle Google Ads často i Sklik od Seznamu. Ten má vlastní konverzní a retargetingový kód a vlastní pravidla souhlasu; stejný detekční snippet a dataLayer událost se dají použít i pro jeho konverzní tag.)

## Konverze z hovorů: nastavení od nuly

Řízené nastavení pro firmy, kterým zákazníci hlavně volají a které používají Google Ads. Pokrývá výběr správného typu konverze z hovoru a zapojení dvou vlastních cest Googlu (**Calls from ads** a **Website call conversions**). Nastavení formulářů a rezervací je v části A výše; offline nahrávání z CRM a ze záznamů hovorů je v části B, kategorie G, a v `server-side.md`.

V ČR si nejdřív ověř v aktuální nápovědě Google Ads, zda jsou pro zemi účtu dostupná přesměrovací čísla Googlu. Když nejsou, obě vlastní cesty odpadají a zůstává klik na `tel:`, call tracker třetí strany nebo offline import hovorů. Nahrávání hovorů a přiřazování volajícího ke kliknutí je zpracování osobních údajů: potřebuje právní titul podle GDPR, informování volajícího a u identifikátorů z kliknutí také souhlas s cookies.

### Vyber správnou cestu pro konverze z hovorů

Firmy postavené na telefonátech mají pět různých možností. Vybírej podle toho, na co mají Google Ads skutečně optimalizovat, a u každé jasně řekni, co měří:

| Možnost | Co počítá | Cena a rozsah | Kdy ji použít |
|---|---|---|---|
| **Klik na `tel:` (`phone_click`)** | Klepnutí nebo kliknutí na odkazy `tel:` na webu | Zdarma, v prohlížeči, funguje v každé zemi | Základ, když nejsou k dispozici přesměrovací čísla ani call tracker, nebo jako **sekundární** (Secondary) signál záměru. **Neměří přijaté hovory** |
| **Calls from ads** (přesměrovací číslo Googlu u podkladů reklam) | Hovory přímo z podkladů s voláním, podkladů s adresou nebo volacích reklam, které splní minimální délku | Zdarma v Google Ads (jen ve způsobilých zemích); jen návštěvnost z Google Ads | Zapni vždy, když používáš podklady s voláním nebo s adresou, aby se vedle hovorů z webu měřily i hovory z výsledků vyhledávání |
| **Website call conversions** (výměna čísla Googlem) | Hovory na dynamicky vyměněné přesměrovací číslo Googlu po kliknutí na reklamu Google, které splní minimální délku | Zdarma v Google Ads (jen ve způsobilých zemích); jen návštěvnost z Google Ads; jen čísla v prostém textu | Výchozí bezplatná cesta k přijatým hovorům pro lokální firmy, které používají jen Google Ads a mají vhodný web |
| **Call tracker třetí strany** (CallRail, CallTrackingMetrics, Invoca, WhatConverts) | Přijaté hovory, nahrávky, délku a kvalifikaci napříč Google Ads, Metou, organikou i přímou návštěvností pomocí dynamického vkládání čísel (DNI) | Placený měsíční tarif plus čísla a minuty | Když záleží na atribuci mimo Google, na nahrávkách, na IVR/whisper nebo na regionech bez přesměrovacích čísel Googlu |
| **Offline import přijatých nebo domluvených hovorů** | Kvalifikované hovory, domluvené zakázky nebo uzavřené obchody poslané zpět z CRM nebo záznamu hovorů | 0 USD přes Google Data Manager API (nebo placené synchronizační nástroje v `server-side.md`); potřebuje `gclid` nebo normalizovaný telefon/e-mail leadu. Vlastní import Googlu **Calls via uploads** páruje podle čísla volajícího a času začátku hovoru (potřebuje přesměrovací čísla Googlu, ne gclid) a v kategorii **Phone call lead** není dostupný | Když má bidding optimalizovat na domluvené nebo kvalifikované hovory místo každého 60sekundového zazvonění, nebo ve dvojici s trackerem třetí strany |

**Pravidla pro `../assets/snippets/phone-click.js` (detektor kliků na `tel:`):**
- `phone-click.js` měří **záměr zavolat** (někdo klepl nebo klikl na odkaz `tel:`), ne přijatý hovor. Hlavně na počítači mnoho kliků nikdy nic nevytočí; na mobilu mohou návštěvníci klepnout a hovor zrušit.
- `phone-click.js` použij přes `../assets/gtm-recipes/README.md` (`build_recipe.py --tool phone-click --send google-ads --conversion-id {id} --conversion-label {label}`) nebo tok cest A/B z části A, když není k dispozici cesta s přesměrovacím číslem ani call trackerem, a uživateli jasně řekni, že počítá záměr, ne přijaté hovory. (Pozor na pravidlo o osobních údajích v `../assets/snippets/README.md`: pokud stránka ukazuje čísla obchodníků specifická pro návštěvníka, vynech z pushe `phone_number` a `link_text`.)
- **Když spustíš skutečné měření hovorů, nahraď ho nebo mu sniž váhu.** Jakmile jsou pro totéž číslo aktivní Website call conversions, tracker třetí strany nebo offline importy hovorů, odstraň akci pro klik na `tel:` nebo ji přepni na **Secondary**, aby Smart Bidding nepočítal jednoho volajícího dvakrát (jednou za klepnutí a jednou za hovor).
- **Calls from ads a Website call conversions používej společně.** Pokrývají různá místa (vytočení z reklamy a vytočení na webu) a nepřekrývají se.

### Než začneš (konverze z hovorů)

Než sáhneš na tagy, zkontroluj duplicity a konflikty:
1. Ve zdrojovém kódu stránky a v GTM kontejneru hledej stávající tagy `AW-`, snippety `phone_conversion_number`, GTM tagy „Google Ads Calls from Website Conversion“ a jakýkoli DNI skript třetí strany (CallRail, CallTrackingMetrics, Invoca, WhatConverts apod.). Nikdy nespouštěj dva skripty na výměnu čísla nad stejným zobrazeným číslem.
2. V **Goals > Conversions > Summary** zkontroluj stávající akce typu Phone calls nebo primární akci pro klik na `tel:`, abys nevytvořil duplicitní primární cíl.
3. Ověř, že je firma v zemi, kde jsou přesměrovací čísla Googlu dostupná, a opiš si telefonní číslo přesně tak, jak je na webu zobrazené (hlavička, patička, hero sekce a stránka s kontakty).

### Cesta 1: Calls from ads (podklady s voláním a s adresou na úrovni reklam)

Cílový stav: na úrovni účtu je zapnutý Call reporting a jediná primární akce „Calls from ads“ odfiltruje krátké omyly. Kód na webu není potřeba.

**Krok 1 – Zapni Call reporting na úrovni účtu**
- **Cíl.** Umožnit Google Ads přidělovat přesměrovací čísla Googlu podkladům s voláním, podkladům s adresou a volacím reklamám, aby mohl měřit délku hovoru.
- **Udělej tohle.** Požádej uživatele, aby se přihlásil do Google Ads, klikl na ikonu **Admin**, otevřel **Account settings**, rozbalil **Call reporting**, nastavil ho na **On** a klikl na **Save**. Ať potvrdí, že **Call reporting** zůstal na **On**, a poznamená si zemi firmy.
- **Očekávej.** Call reporting je v Account settings zobrazený jako **On**.
- **Při chybě.** Pokud Call reporting není dostupný nebo cílová země přesměrovací čísla Googlu nepodporuje, Google délku hovorů z reklam měřit nemůže. Místo toho použij `phone-click.js` pro záměr u `tel:` na webu, call tracker třetí strany nebo offline importy hovorů.

**Krok 2 – Vytvoř nebo ověř konverzní akci Calls from ads**
- **Cíl.** Mít jednu povolenou konverzní akci, která měří hovory z reklam s vhodnou minimální délkou.
- **Udělej tohle.** Požádej uživatele, aby otevřel **Goals** > **Conversions** > **Summary**. Nejdřív zkontrolujte, zda už aktivní akce „Calls from ads“ neexistuje. Pokud ne, klikne na **+ Create conversion action**, zvolí **Conversions from phone calls**, vybere kategorii, klikne na **+ Create conversion** a zvolí **Calls from ads**. Kategorii nastaví na **Phone call lead** (nebo **Contact**), akci jasně pojmenuje (například `Calls from ads (60s+)`), **Count** nastaví na **One**, **Call length** na minimum sekund, které odpovídá skutečné poptávce (výchozích **60** sekund; na 30 s zkrať, jen když se rychlé rezervace vyřídí dřív, u kategorií s velkým šumem zvyš na 90–120 s), **Primary** zvolí, pokud má bidding optimalizovat na hovory, a uloží. Ať ti nahlásí **Status**, nastavení **Primary/Secondary** a **Call length**.
- **Očekávej.** Akce se v Summary zobrazí jako Enabled (u Calls from ads se žádný krok s nastavením tagu na webu nezobrazuje).
- **Při chybě.** Pokud už výchozí akce Calls from ads existuje, uprav její nastavení místo vytváření druhé. Ověř, že kampaně s podklady s voláním nebo s adresou mají tento konverzní cíl zahrnutý (ne vlastní cíl, který ho vylučuje).

### Cesta 2: Website call conversions (výměna čísla na webu)

Cílový stav: návštěvníci z reklamy Google vidí na webu dynamicky vyměněné přesměrovací číslo Googlu a hovory, které splní minimální délku, se zaznamenají do Google Ads. Uživatel udělá krok 1 v Google Ads a nahlásí zpět 3 hodnoty (Conversion ID, Conversion Label, přesné zobrazené telefonní číslo); kroky 2 a 3 udělá agent nebo uživatel.

**Krok 1 – Vytvoř v Google Ads konverzní akci pro hovory z webu**
- **Cíl.** Vytvořit konverzní akci a získat Conversion ID, Conversion Label a přesné zobrazené telefonní číslo.
- **Udělej tohle.** Ověř, že **Call reporting** je **On** (cesta 1, krok 1). Pak požádej uživatele, aby šel do **Goals** > **Conversions** > **Summary**, klikl na **+ Create conversion action**, zvolil **Conversions from phone calls**, vybral kategorii, klikl na **+ Create conversion**, zvolil **Calls from website visits** a vybral **Someone calls a number shown on my website**. Tato akce potřebuje také **podklad s voláním** (call asset) připojený na úrovni účtu, kampaně nebo reklamní sestavy. Nastaví kategorii (**Phone call lead** nebo **Contact**), název (například `Website calls (60s+)`), **Count** na **One**, **Call length** (výchozích **60** sekund) a zadá **Phone number** a **Destination number** shodné s firemním číslem na webu. Uloží, sjede na **Tag setup**, otevře **Use Google Tag Manager** (nebo **Install the tag yourself**) a nahlásí zpět:
  1. **Conversion ID** (číslice za `AW-`)
  2. **Conversion Label**
  3. Přesný **řetězec zobrazeného telefonního čísla** na webu (formát, mezery, závorky, pomlčky)
- **Očekávej.** Nová akce je v Summary se stavem **Unverified**, dokud se tag na webu nespustí.
- **Při chybě.** Pokud **Calls from website visits** nemůže použít přesměrovací číslo, zkontroluj, že je Call reporting zapnutý a země podporovaná. Výchozí tag měří **jedno číslo na stránku**. Pokud stránka ukazuje několik čísel (podle poboček), nainstaluj tag ručně s jednou konfigurací na číslo; `phone_conversion_css_class` jen označuje, které prvky číslo ukazují, další čísla nepřidává.

**Krok 2 – Nainstaluj na web tag pro výměnu čísla**

Pokud na webu už běží kontejner `GTM-`, zvol GTM, jinak `gtag.js`. Nikdy neinstaluj obojí. V obou cestách ověř, že je automatické označování **On** (krok 9 v části A výše), protože Google číslo vymění, jen když zaznamená kliknutí na reklamu (`gclid` / `_gcl_aw`).

*Možnost A, s Google Tag Managerem:*
- **Cíl.** Spouštět tag Googlu pro výměnu čísla spolu s Conversion Linkerem, aniž bys do webu vkládal holé skripty.
- **Udělej tohle.** V GTM vytvoř tag **Google Ads Calls from Website Conversion**. Do **Displayed Phone Number to Replace** vyplň přesný řetězec viditelný na stránce v národním formátu bez úvodního `+` (znak po znaku včetně mezer, závorek a pomlček, nebo použij volbu s CSS selektorem, pokud se formát na různých místech liší), dále **Conversion ID** a **Conversion Label**. Spouštěč nastav na **All Pages** (nebo na každou stránku, která číslo ukazuje). Ověř, že na **All Pages** existuje a spouští se tag **Conversion Linker**. Zkontroluj náhled v Tag Assistantu a pak dej **Submit** a **Publish**.
- **Očekávej.** Tag Assistant ukáže, že se při načtení stránky spouštějí **Conversion Linker** i **Google Ads Calls from Website Conversion**.

*Možnost B, bez Google Tag Manageru (`gtag.js`):*
- **Cíl.** Jednou načíst Google tag a v `<head>` připojit konfiguraci `phone_conversion_number`.
- **Udělej tohle.** Zajisti, aby byl základní Google tag (`gtag.js` pro `AW-XXXXXXXXX`) v `<head>` jednou (pokud ho už nainstalovala cesta B z části A, druhý základní skript nevkládej), a hned za `gtag('config', 'AW-XXXXXXXXX');` přidej snippet s telefonní konfigurací:

```html
<script>
  gtag('config', 'AW-XXXXXXXXX/YYYYYYYYYYY', {
    'phone_conversion_number': '1-650-555-5555'
  });
</script>
```

`AW-XXXXXXXXX` nahraď řetězcem `AW-` plus Conversion ID, `YYYYYYYYYYY` hodnotou Conversion Label a `'1-650-555-5555'` přesným řetězcem telefonu zobrazeným v HTML stránky (nebo dodej `'phone_conversion_css_class'`, pokud různé formáty sdílejí třídu).
- **Očekávej.** Telefonní číslo je v HTML stránky jako souvislý prostý text a přesně odpovídá `'phone_conversion_number'`. Výchozí snippet mění jen viditelný text; u mobilních odkazů pro volání kliknutím aktualizuj i `tel:` v href pomocí `phone_conversion_callback` podle příkladu Googlu, jinak klepnutí vytočí firemní číslo a hovor se nezapočítá.
- **Při chybě.** Nekombinuj tento tag s DNI skriptem třetí strany (CallRail, CallTrackingMetrics, Invoca, WhatConverts) na stejném telefonním čísle. Vyber jednoho vlastníka výměny; pokud ji vlastní tracker třetí strany, použij místo toho offline importy hovorů (kategorie G a `server-side.md`).

**Krok 3 – Ověř výměnu čísla a příchod konverze**
- **Cíl.** Dokázat v prohlížeči, že výměna funguje, bez plýtvání útratou za reklamu, a pak potvrdit živý příchod do Google Ads.
- **Udělej tohle.**
  1. **Spusť test Force přes `#google-wcc-debug`.** V anonymním okně s vypnutými blokátory reklam otevři živou stránku s `#google-wcc-debug` na konci URL (například `https://example.com/contact#google-wcc-debug`). V levém dolním rohu se objeví malý ladicí panel Googlu; klikni na **Force** a ověř, že se každý výskyt telefonního čísla na stránce (hlavička, patička, text, plovoucí lišta na mobilu) změní na testovací zástupné číslo Googlu (například `(999) 999-9999` nebo `999-999-9999`).
  2. **Zkontroluj Tag Assistant.** Připoj `tagassistant.google.com` a potvrď, že proběhl tag Website Call Conversion / `gtag('config', 'AW-.../...')` i Conversion Linker.
  3. **Ověř stav v živém účtu a zpoždění.** Skutečná přesměrovací čísla Googlu se objevují jen při návštěvách z opravdového kliknutí na reklamu (ne při přímých) a konverze se zaznamená, jen když hovor překročí minimální délku. V **Goals > Conversions > Summary** čekej do 48 hodin označené reklamní návštěvnosti přechod z **Unverified** na **No recent conversions** nebo **Recording conversions** a před hodnocením součtů uplatni pravidlo 3denního zpoždění reportů.
  4. **Potvrď, že se nic nepočítá dvakrát.** Ověř, že případná akce pro klik na `tel:` (`phone_click`) u stejného čísla je odstraněná nebo nastavená na **Secondary**.
- **Očekávej.** Kliknutí na **Force** v `#google-wcc-debug` změní zobrazené číslo na celé stránce. U každého odkazu pro volání zkontroluj i href, nejen text.
- **Při chybě.** Když **Force** nechá číslo beze změny, projdi kategorii H níže (čísla v obrázku/SVG, rozdělené HTML značky, nesoulad formátu, cache/CSP nebo call tracker třetí strany přepisující DOM).
## Část B: diagnostická reference

Sestaveno v srpnu 2026 z dokumentace nápovědy Google Ads, blogů praktiků (Analytics Mania, Adalysis, Adnan Agic, PPC Land, Cometly, TagFly, Elevar, ConversionTracking.io) a komunitních vláken.

**Assety pro opravu.** Kroky nastavení od nuly jsou v části A výše. Chybějící nebo špatné spouštěče obvykle opraví otestované assety tohoto skillu: `../assets/snippets/`, `../assets/gtm-recipes/`, sloučené a doplněné o ID pomocí `../scripts/build_recipe.py`.

### Část B.1: Diagnostické plochy (zkontroluj nejdřív, v tomto pořadí)

### 1.1 Stav konverzní akce – Goals > Conversions > Summary

Sloupec „Status“ u každé konverzní akce je jediný diagnostický signál s nejvyšší hodnotou:

| Stav | Význam | Důsledek |
|---|---|---|
| **Unverified** | Google nikdy neviděl, že by se tag pro tuto akci spustil. Několik hodin (až 48 h) po nastavení normální; pokud trvá dny, tag nebyl nikdy nainstalován, má špatné ID/label, nebo se spouští na stránce, kterou nikdo nenavštěvuje | Rozbité nastavení – tag se nikdy ani jednou nespustil |
| **Recording conversions** | Tag zaznamenán a konverze zaznamenány za posledních 7 dní | Zdravé |
| **No recent conversions** | Tag JE detekován, ale za posledních 7 dní nula konverzí | Tag funguje; buď žádné konverze skutečně nebyly, objem je nízký, nebo je stránka se snippetem události nedostupná. Nemusí být rozbité |
| **Tag inactive** / **Inactive** | Google už tag nevidí A za 7 dní žádné konverze. UI ukazuje datum posledního zjištění a datum poslední konverze | Tag byl odstraněn/rozbit ke konkrétnímu datu – porovnej s redesigny webu, publikováními v GTM, aktualizacemi pluginů |
| **Needs attention** | Aktivní, ale s chybami (běžně problémy s daty pro enhanced conversions) | Částečně funkční; otevři Diagnostics |
| **Removed** | Konverzní akce v účtu smazána/vypnuta | Akci znovu zapni |

**Tři další stavy, které tabulka výše nezachycuje.** Převzato z vlastní dokumentace stavů od Googlu
a každý znamená něco jiného než čtyři výše:

- **Misconfigured.** Konverze se *úplně* přestaly zaznamenávat kvůli chybě v nastavení
  nebo rozbitému tagu. Je to nejnaléhavější stav, jaký existuje, a není to totéž co
  Unverified: Unverified znamená nikdy neviděno, Misconfigured znamená, že to fungovalo a teď ne.
- **Awaiting conversions.** Žádné konverze za 7 dní, očekávané, když byla akce vytvořena
  před méně než 48 hodinami, kampaně jsou pozastavené nebo je provoz příliš nízký na to, aby nějakou vytvořil. Nediagnostikuj
  z tohoto problém s tagem, aniž bys nejdřív zkontroloval, jestli kampaně vůbec běží.
- **Removed (deleted or archived).** Odlišné od řádku vypnuté akce „Removed“ výše: akce
  byla ručně smazána nebo archivována. Nic není rozbité; někdo to udělal záměrně, možná
  předchozí agentura. Než ji znovu vytvoříš, zeptej se.

Zvlášť Tag Diagnostics hodnotí tagy jako **excellent / good / needs attention / urgent** a
existují tři samostatné diagnostické reporty pro enhanced conversions (web tag, web API a
leads). Uživatel, který říká „diagnostika hlásí problém“, může myslet kterýkoli z nich, takže se zeptej,
na kterou obrazovku se dívá, než to budeš interpretovat.

**Datum posledního zjištění** u Tag inactive datuje rozbití – zeptej se „co se ten den změnilo na webu/v GTM/v pluginech?“

### 1.2 Vestavěný tok Troubleshoot / Tag Assistant
Najetí myší na stav „Unverified“/„Tag inactive“/„Needs attention“ ukáže odkaz **Troubleshoot**, který spustí Google Tag Assistant (tagassistant.google.com).

### 1.3 Záložka Diagnostics (enhanced conversions)
Goals > Summary > Diagnostics: hodnocení Excellent / Good / Needs attention / No recent data / Urgent, plus upozornění (chybějící pole user_data, chyby formátování, nízká míra párování).

### 1.4 Nastavení automatického označování
Admin > Account settings > Auto-tagging – musí být ZAPNUTÉ pro atribuci přes gclid a jakýkoli offline/CRM import.

### 1.5 Další plochy na úrovni účtu
- „Maintain your Google tag“ – zobrazuje varování „Website redirects are losing click data“
- Nastavení konverzní akce: počítání (One/Every), okno po kliku (výchozí 30 dní), atribuční model, Primary/Secondary
- Segment > Conversions > Conversion action v tabulkách kampaní – odhalí, KTERÁ akce čísla vytvořila (zachytí dvojí započítání)
- Sloupce „by conv. time“ – jinak se konverze reportují k datu kliku, ne k datu konverze

### Část B.2: Anatomie tagu

### 2.1 Google tag (gtag.js)
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=AW-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'AW-XXXXXXXXXX');
</script>
```
ID: `AW-` Google Ads, `G-` GA4, `GTM-` kontejner, `DC-` Floodlight. Stránka jen s `G-`/`GTM-` může pořád fungovat, pokud konverze Ads běží přes GTM – než prohlásíš, že chybí, zkontroluj obsah kontejneru.

### 2.2 Snippet události
```html
gtag('event', 'conversion', {'send_to': 'AW-XXXXXXXXXX/AbCdEfGhIj0123456789', 'value': 0.0, 'currency': 'USD'});
```
`send_to` = `AW-CONVERSION_ID/CONVERSION_LABEL`. Google nabízí varianty „page load“ (děkovací stránka) nebo „click“ (`gtag_report_conversion(url)`). (U českých účtů nastav `currency` na `CZK`.)

### 2.3 Vzor GTM
Snippet `GTM-XXXXXXX` v head + noscript iframe. Uvnitř: tag Google Ads Conversion Tracking (ID + Label) plus tag Conversion Linker na All Pages.

### 2.4 Síťové požadavky, které dokazují spuštění konverze
- Klasický ping: `googleadservices.com/pagead/conversion/{ID}/?...label={LABEL}`
- Cesty s ohledem na souhlas: `google.com/pagead/1p-conversion/...` a `.../ccm/collect`
- Parametr `gcs` kóduje souhlas (`G111` uděleno, `G100` odmítnuto); `gcd` = stav Consent Mode v2. `gcs=G100` na pingu = konverze v lepším případě modelovaná, ne zaznamenaná.

### 2.5 Životní cyklus gclid
1. Automatické označování připojí při kliku `?gclid=` (kontexty iOS/soukromí používají `gbraid`/`wbraid`)
2. gclid musí přežít každé přesměrování na označenou stránku
3. Google tag / Conversion Linker ho uloží do first-party cookies: `_gcl_aw` (gclid), `_gcl_gb` (wbraid/gbraid), `_gcl_dc` (dclid). Linker se musí spouštět na VŠECH stránkách, před konverzními tagy.
4. Snippet události přečte cookie a pošle ji s pingem
5. Google uchovává gclid 90 dní; offline importy odkazující na starší kliky selžou. Konverze musí přistát uvnitř okna po kliku dané akce (výchozí 30 dní).

Test řetězce: navštiv `landingpage?gclid=TEST123` → ověř, že přežije přesměrování → zkontroluj cookies, jestli `_gcl_aw` obsahuje TEST123 → odešli formulář → hledej konverzní ping v Network.

### Část B.3: Katalog selhání

### Kategorie A – Tag chybí nebo se nikdy nespouští
- **A1. Tag nikdy nenainstalován / na špatných stránkách** (VELMI ČASTÉ): stav zaseknutý na Unverified; útrata a nikdy žádné konverze. Zkontroluj zdrojový kód vstupní I děkovací stránky na `AW-`/`GTM-`.
- **A2. Tag odstraněn při redesignu/migraci/aktualizaci šablony nebo pluginu** (VELMI ČASTÉ): bylo Recording, teď Tag inactive; konverze se k určitému datu zploští. Porovnej datum posledního zjištění s nasazeními.
- **A3. Změny v GTM nikdy nepublikovány** (VELMI ČASTÉ): tagy existují jen v nepublikovaném konceptu pracovního prostoru. Zkontroluj GTM Versions.
- **A4. Špatné Conversion ID nebo Label** (ČASTÉ): náhled GTM ukazuje spuštění tagu, Ads nic nezaznamená. Porovnej hodnoty v GTM s Tag setup akce znak po znaku.
- **A5. Tag ze špatného účtu / zmatek v MCC** (OBČAS, specifické pro agentury): konverze přistávají v účtu předchozí agentury, nebo kolidují s měřením napříč účty v MCC. Porovnej ID AW- na stránce s ID měření konverzí účtu.
- **A6. Výkonnostní/cachovací vrstvy blokující tag** (OBČAS): Cloudflare Rocket Loader/APO, odložení JS ve WP Rocket, blokace CSP. Chyby v konzoli; žádný požadavek na googletagmanager.com.

### Kategorie B – Tag se spouští, ale konverzní moment se mine (jádro leadgenových auditů)
- **B1. Spouštěč Form Submission v GTM se nespustí** (VELMI ČASTÉ): AJAXové formuláře bez standardních událostí odeslání, špatně nastavená validace/podmínky, rozbitá dataLayer. Oprava: zobrazení děkovací stránky, Element Visibility na zprávě o úspěchu, callback platformy, nebo dataLayer push.
- **B2. Formulář v cross-origin iframu** (VELMI ČASTÉ): Typeform, Calendly, HubSpot, Jotform. Nadřazený GTM odeslání nevidí; iframe nevidí `_gcl_aw` nadřazené stránky. Oprava: postMessage listenery, přesměrování poskytovatele na first-party děkovací stránku, nebo zachycení gclid do skrytého pole + server-side import.
- **B3. Konverze se spouští na stránce, která přesměruje dřív, než se ping dokončí** (ČASTÉ): prohlížeč zabije rozběhnutý požadavek. Oprava: spouštění na děkovací stránce nebo callback gtag_report_conversion.
- **B4. Změněná URL děkovací stránky / nesoulad spouštěče** (VELMI ČASTÉ): spouštěč odpovídá `/thank-you`, stránka se změnila na `/thanks`; koncové lomítko nebo query string rozbíjí podmínky „equals“.
- **B5. Žádná děkovací stránka, jen inline zpráva o úspěchu** (ČASTÉ): potřeba spouštěče Element Visibility nebo callbacku poskytovatele.
- **B6. Nadpočítávání: špatná stránka / za každé zobrazení / dvojitá implementace** (ČASTÉ): snippet na každé stránce; obnovení děkovací stránky započítá znovu (Count=Every); natvrdo vložený gtag I tag v GTM se spouštějí oba; webový tag I importovaná klíčová událost z GA4 jsou oba primární.

### Kategorie C – Přerušený řetězec click ID / atribuce
- **C1. Vypnuté automatické označování** (ČASTÉ): tag ověřený, konverze téměř nulové; žádný gclid ve vstupních URL; GA4 ukazuje provoz z Ads jako organický.
- **C2. gclid odstraněný přesměrováním** (VELMI ČASTÉ, neviditelné): http→https, bez www→www, koncové lomítko, geografická přesměrování, zkracovače. Test: `curl -IL "https://landingpage?gclid=TEST123"` a sleduj každý skok. Oprava: finální URL v reklamách, nebo přeposílání query stringů (Apache QSA, Nginx `$is_args$args`).
- **C3. Chybí Conversion Linker** (ČASTÉ v nastaveních s GTM): žádná cookie `_gcl_aw`; silné podhodnocení, hlavně v Safari.
- **C4. Cesta napříč doménami** (ČASTÉ): `_gcl_aw` omezená na první doménu. Oprava: cross-domain linking v Linkeru nebo předávání gclid v URL.
- **C5. Pozměněný gclid** (VZÁCNÉ): CMS/skripty převedou gclid na malá písmena nebo ho zkrátí – Google ho bere jako jiné ID.
- **C6. V testovací cestě chybí klik na reklamu** (ČASTÝ falešný poplach): konverze z webu se počítají jen po kliku na reklamu. Přímá testovací odeslání se v Ads nikdy neobjeví.

### Kategorie D – Souhlas a soukromí
- **D1. Špatně nastavený Consent Mode** (VELMI ČASTÉ v EHP/UK, tedy i v ČR): konverze po instalaci CMP klesnou o 30–90 %; CMP nikdy nepřepne ad_storage/ad_user_data na granted. Ověření: záložka Consent v Tag Assistantu; `gcs=G100` přetrvávající po souhlasu. Od března 2024 Google pro EHP vyžaduje ad_user_data/ad_personalization; přísnější vymáhání od července 2025 je široce hlášené (nejde o formální oznámení Googlu).
- **D2. Provoz bez souhlasu + mezery v modelování**: odmítnuté konverze zahozené nebo modelované; Ads a GA4 modelují nezávisle. URL passthrough (`url_passthrough: true`) část obnoví.
- **D3. Základní ztráta kvůli blokátorům reklam / ITP** (PŘÍTOMNÁ VŽDY): typicky 10–30 % se na klientské straně nikdy nezměří, podle publika. Zmírni přes enhanced conversions / server-side.

### Kategorie E – Konfigurace účtu
- **E1. Akce nastavená jako Secondary** (VELMI ČASTÝ zmatek): počítá se jen v „All conversions“, ne v „Conversions“; neřídí Smart Bidding. Opačně: dvě primární pro stejnou událost = dvojí započítání.
- **E2. Příliš krátké konverzní okno / špatně přečtené zpoždění** (ČASTÉ): konverze se zpětně datují k datu kliku; nedávné dny se doplňují zpětně; zpracování od hodin po 72 h (gbraid/wbraid); importy z GA4 +1–2 dny. Nesuď poslední 3 dny.
- **E3. Počítání Every vs One** (ČASTÉ): leady mají být One.
- **E4. Vyloučení cílů na úrovni kampaně**: kampaň používá vlastní cíle, které akci vylučují.

### Kategorie F – Konverze importované z GA4
- **F1. Klíčová událost GA4 neimportována** (VELMI ČASTÉ): neoznačená jako Key event, nikdy neimportovaná, účty nepropojené, nebo vypnuté sdílení dat. Import počítá jen od okamžiku zapnutí dál.
- **F2. Čísla GA4 vs Ads „nesedí“** (NEUSTÁLE, není to chyba): datum kliku vs datum události, dvojí započítání, když jsou obě primární, různé atribuční modely, Ads počítá view-through/napříč zařízeními, oddělené modelování souhlasu, zpoždění, časové pásmo. Rozdíl 10–30 % je normální. Pro každou akci zvol JEDEN zdroj pravdy; druhý degraduj na sekundární.

### Kategorie G – Offline / CRM importy a enhanced conversions
- **G1. Chyby nahrávání**: „identifiers too old“ (gclid 90 dní), „click too recent“ (počkej ~6 h), „invalid conversion time“ (chyby v časových pásmech), „unknown click“ (poškozený gclid, zmrzačení v Excelu, špatný účet, automatické označování vypnuté v době kliku), „conversion action not found“ (zdroj musí být Import from clicks), nehashovaná/špatně naformátovaná uživatelská data (e-maily malými písmeny, telefony v E.164, SHA-256).
- **G2. gclid se do CRM nikdy nezachytí** (VELMI ČASTÉ kořenové selhání): žádné skryté pole, nebo čte jen URL (ztratí se na vícestránkových cestách – čti z cookie `_gcl_aw`), vícekrokové formuláře ho zahazují.
- **G3. Enhanced conversions (web) neposkytují user_data** (ČASTÉ): EC zapnuté, ale žádné mapování user_data; rozbité CSS selektory; chyby formátu. Ověř, že Tag Assistant ukazuje na pingu hashované `em`/`pn`.
- **G4. Špatně nastavené enhanced conversions for leads** (ČASTÉ): tag musí při odeslání zachytit hashovaný e-mail/telefon; později nahraj stejné normalizované identifikátory; místa selhání: nepřijaté podmínky, špatný zdroj akce, nenormalizovaná nahrávání.
- **G5. Assety leadových formulářů (hostované Googlem)**: konverze se počítají nativně; leady leží v Ads 30 dní, pokud je nedoručí webhook/integrace s CRM. Webové tagy jsou pro ně irelevantní.

### Kategorie H – Konverze z telefonátů
- **H1. Telefonní číslo se nevymění: nesoulad formátu, rozdělené značky nebo obrázek/SVG** (VELMI ČASTÉ): skript Googlu pro hovory z webu hledá v DOM přesnou textovou shodu s `phone_conversion_number`. Tiše selže, když je číslo obrázek nebo SVG, když má v hlavičce, patičce a mobilní liště různý formát (například `(650) 555-5555` na stránce a `1-650-555-5555` v tagu) nebo když je rozdělené do vnořených HTML značek (`<span>(650)</span> <span>555-5555</span>`). Otestuj otevřením URL s `#google-wcc-debug` a kliknutím na **Force**. Oprava: vykresli číslo jako souvislý prostý text, který znak po znaku odpovídá řetězci v tagu (href odkazu `tel:` se mění jen s `phone_conversion_callback`), nebo zacil sdílenou CSS třídu přes `phone_conversion_css_class`.
- **H2. Konflikt s call trackerem třetí strany (soupeřící výměny čísla)** (ČASTÉ): skript třetí strany pro dynamické vkládání čísel (DNI: CallRail, CallTrackingMetrics, Invoca, WhatConverts) vymění číslo dřív, než se spustí skript Googlu, takže Google původní číslo nenajde, nebo přesměrovací číslo Googlu následně přepíše. Google Ads zůstává na Unverified nebo ukazuje nula hovorů z webu, zatímco tracker hovory zaznamenává. Oprava: jeden vlastník výměny na telefonní číslo. Buď importuj kvalifikované hovory z trackeru/CRM do Google Ads (kategorie G) a tag Googlu pro hovory z webu odstraň, nebo při použití přesměrovacích čísel Googlu vypni DNI třetí strany pro návštěvnost z Google Ads.
- **H3. Filtr minimální délky hovoru neodpovídá skutečným poptávkám** (ČASTÉ): výchozí hodnota je 60 sekund. Firmy, kde recepce objedná nebo vyšle technika za 30 až 45 sekund, kvůli prahu přicházejí o platné konverze; naopak práh 5 až 15 sekund počítá jako leady omyly, zavěšení a odchody z IVR. Podívej se v Google Ads nebo v call trackeru na rozložení délek hovorů a minimální délku nastav podle skutečně kvalifikovaných hovorů.
- **H4. Vypnuté automatické označování, chybějící Conversion Linker nebo odstraněný gclid** (ČASTÉ): Google vymění telefonní číslo na webu, jen když návštěva nese atribuci kliknutí z Google Ads (`gclid` / `_gcl_aw`). Přímí návštěvníci a kliknutí, kterým `gclid` odstranilo přesměrování (C2) nebo se ztratil kvůli chybějícímu Conversion Linkeru (C3), vidí statické číslo a hovor z webu nikdy nezaznamenají. Než prohlásíš snippet pro hovory za rozbitý, proveď kontrolu `?gclid=TEST123` + `_gcl_aw`.
- **H5. Měření kliků na `tel:` zaměněné za přijaté hovory nebo započítané dvakrát** (VELMI ČASTÉ): `phone-click.js` (nebo spouštěč GTM pro klik na `tel:`) počítá záměr (klepnutí), včetně kliknutí na počítači bez telefonní aplikace a nepřijatých volání. Když je akce pro klik na `tel:` i Website call conversion (nebo import z call trackeru) nastavená na **Primary**, jeden telefonát zaznamená dvě konverze. Oprava: jakmile běží měření přijatých hovorů, akci pro klik na `tel:` odstraň nebo přepni na **Secondary**.
- **H6. Vypnutý Call reporting na účtu, nezpůsobilá země nebo nesoulad podkladů** (OBČASNÉ): **Calls from ads** zůstává na nule, když je **Call reporting** v `Admin > Account settings` vypnutý, když země firmy přesměrovací čísla Googlu nepodporuje nebo když jsou podklady s voláním či s adresou zamítnuté nebo vyloučené konverzními cíli kampaně (E4). Zkontroluj Call reporting, způsobilost země, schválení podkladů a cíle kampaně.
- **H7. Odmítnutí v Consent Mode, blokátory reklam nebo časování rout v SPA** (ČASTÉ): když Consent Mode drží `ad_storage` zamítnuté nebo blokátor zabrání načtení `gtag.js`/`gtm.js`, skript na výměnu se vůbec nespustí a návštěvníci vytáčejí statické číslo. V jednostránkových aplikacích (React, Next.js) může tag spouštěný jen na Pageview minout číslo vykreslené později na klientské routě nebo v líně načtené komponentě; tag pro hovory z webu spusť znovu na History Change nebo po připojení komponenty.

### Část B.4: Seřazená četnost
1. Tag/spouštěč se pro skutečný tok formuláře nikdy nespustí (B1/B2/B4)
2. Tag odstraněný nebo GTM nepublikovaný po změnách webu (A2/A3)
3. Secondary vs Primary / špatně přečtené sloupce (E1)
4. Špatně nastavený Consent Mode po zavedení CMP (D1)
5. Přerušený řetězec gclid (C1–C3)
6. Špatné ID/label nebo špatný účet (A4/A5)
7. Zmatek s importem z GA4 a panika z nesouladu (F1/F2)
8. Špatně přečtené časování (E2)
9. Dvojí započítání (B6)
10. Selhání offline/EC importů (G1–G4) – nižší objem, nejvyšší složitost na případ

### Část B.5: Doporučené pořadí auditu
1. Nejdřív plocha účtu: stavy + data posledního zjištění; Primary/Secondary; počítání; okna; automatické označování; cíle kampaní; Diagnostics; segmentace podle akce
2. Korelace dat: datum zploštění vs nasazení/verze GTM/instalace CMP
3. Zdrojový kód stránky: AW-/GTM- na vstupní + děkovací stránce; duplicity; výchozí stav souhlasu
4. Živý průchod: `?gclid=TEST` → přežití přesměrování → `_gcl_aw` → odeslání → konverzní ping + hodnota gcs; Tag Assistant
5. Atribuční backend: propojení/import GA4; zachycení gclid v CRM; chyby nahrávání; diagnostika EC
6. Teprve pak uzavři „měření je v pořádku, kampaň jen nekonvertuje“

Klíčové zdroje: support.google.com/google-ads (odpovědi 7548399, 15629968, 13321563, 11956168, 15713840, 10989978), analyticsmania.com (28 důvodů; spouštěče formulářů; conversion linker), adalysis.com top 10 chyb, adnanagic.com přesměrování gclid, ppc.land vymáhání consent mode v2, nicelookingdata.com GA4 vs Ads, conversiontracking.io iframy, cometly.com, tagfly.io, freak.marketing neaktivní tagy, playhouse.digital skryté pole pro gclid, pemavor.com offline importy.
