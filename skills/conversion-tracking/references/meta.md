# Meta

## Část A: nastavení od nuly

Obsah:
1. Vytvoř dataset a získej Pixel ID
2. Nainstaluj základní kód (přes GTM, nebo přímým vložením)
3. Spusť událost Lead v konverzní moment
4. Otestuj přes Test Events
5. Event Match Quality a Conversions API (poctivý strop)
6. Ověření a běžná selhání

Jak tohoto průvodce používat. Do účtu Meta uživatele se obvykle přihlásit nemůžeš, takže kroky v reklamním účtu jsou řízené. Dej uživateli přesné kliky a požádej ho, aby ti nahlásil, co vidí. Kroky na webu a v GTM často zvládneš sám, pokud máš přístup.

Terminologie. Meta přejmenovala kontejner pixelu. To, co bývalo „pixel“, teď žije uvnitř datasetu v Events Manageru. Tag na webu se pořád jmenuje Meta Pixel a ID funguje stejně, takže Dataset ID a Pixel ID ber jako stejné číslo.

### 1. Vytvoř dataset

**Krok 1 – Otevři Events Manager**
- Cíl. Dostat uživatele na obrazovku, kde se datasety vytvářejí a vypisují.
- Udělej tohle. Požádej uživatele, aby šel na business.facebook.com, v levém menu klikl na All tools a otevřel Events Manager. Ověř, že je vlevo nahoře vybrané správné firemní portfolio.
- Očekávej. Panel Data sources, buď prázdný, nebo s výpisem stávajících datasetů. Požádej uživatele, aby přečetl názvy a ID datasetů, které tam už jsou.
- Při chybě. Pokud skončí v osobním reklamním účtu bez firemního portfolia, musí použít účet, který vlastní reklamní kampaně. Pokud dataset pro tento web už existuje, použij ho znovu a krok 2 přeskoč. Vytvoření druhého datasetu pro stejný web rozdělí data a svádí k duplicitním instalacím.

**Krok 2 – Vytvoř dataset**
- Cíl. Vytvořit kontejner, který přijímá události a generuje Pixel ID.
- Udělej tohle. Klikni na zelené tlačítko Connect data, zvol Web a pak klikni na Connect. Pojmenuj dataset podle webu (například „acme.cz web“) a dokonči vytvoření. Pokud se Meta zeptá, jestli nastavit „Conversions API and Meta Pixel“, nebo „Meta Pixel only“, zvol zatím Meta Pixel only. Odmítni nabídky partnerských integrací, protože kód nainstaluješ přímo.
- Očekávej. Nový dataset v Data sources.
- Při chybě. Pokud tlačítko Connect data chybí, role uživatele nemá oprávnění. Potřebuje přístup Manage k firemnímu portfoliu, nebo mu dataset může vytvořit admin. Pokud tok vynucuje obrazovku partnerské integrace, obvykle je u spodního okraje odkaz pro přeskočení nebo „udělat ručně“.

**Krok 3 – Získej Pixel ID**
- Cíl. Zachytit přesné ID, které snippety kódu potřebují.
- Udělej tohle. Otevři nový dataset a klikni na jeho záložku Settings. Požádej uživatele, aby zkopíroval Dataset ID a vložil ti ho zpátky.
- Očekávej. Číslo o 15 až 16 číslicích.
- Při chybě. Pokud uživatel vloží krátké číslo nebo něco s písmeny, zkopíroval špatné pole (často ID firmy). Dataset ID je nahoře v Settings. Pokud existují 2 datasety, ověř, na který kampaně optimalizují, než cokoli zapojíš.

### 2. Nainstaluj základní kód

Základní kód načítá skript Mety na každé stránce a zaznamenává PageView. Leady zatím nezaznamenává. Vyber 1 instalační cestu, nikdy obě. Dvojitá instalace je nejčastější příčina duplicitních událostí.

Tohle je standardní základní snippet. Nahraď YOUR_PIXEL_ID (na obou místech) ID z kroku 3.

```html
<!-- Meta Pixel base code -->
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
<noscript><img height="1" width="1" style="display:none"
src="https://www.facebook.com/tr?id=YOUR_PIXEL_ID&ev=PageView&noscript=1"
/></noscript>
```

V EU/ČR: pixel Mety je reklamní cookie a smí se načíst až po souhlasu (zákon č. 127/2005 Sb., GDPR). V GTM proto tag podmiň souhlasem `ad_storage` (nebo ho spouštěj přes CMP), při přímém vložení použij mechanismus blokování skriptů tvé CMP.

**Krok 4 – Instalace přes GTM (cesta A)**
- Cíl. Načíst základní kód na každé stránce přes Google Tag Manager.
- Udělej tohle. Na tagmanager.google.com otevři kontejner webu. Klikni na Tags, pak New. Pojmenuj ho „Meta Pixel - Base Code“. Zvol Tag Configuration, pak Custom HTML, a vlož snippet výše bez bloku noscript (GTM vkládá přes JavaScript, takže část noscript tam nic nedělá). V Triggering zvol All Pages. Ulož, pak klikni na Submit a Publish.
- Očekávej. Novou publikovanou verzi kontejneru s tímto tagem. Na libovolné stránce živého webu ukáže záložka Network v prohlížeči požadavek na connect.facebook.net.
- Při chybě. Klasická chyba je uložit bez publikování. Náhled GTM tag ukáže, zatímco živý web zůstane zticha, dokud nekliknete na Submit. Druhá je další základní kód už v šabloně webu nebo pluginu, který se později projeví jako „pixel activated multiple times“ v Meta Ads Data Advisor (dříve Pixel Helper). Nech přesně 1.

**Krok 5 – Vložení do hlavičky webu (cesta B)**
- Cíl. Načíst základní kód na celém webu bez GTM.
- Udělej tohle. Vlož celý snippet, včetně noscript, do globální oblasti head webu přes nastavení vlastního kódu platformy (například Webflow Site settings v Custom code, WordPress přes plugin pro snippety v hlavičce, Framer Site settings v Custom Code). Musí se načíst na každé stránce, ne jen na stránce s formulářem.
- Očekávej. Zobrazení zdrojového kódu libovolné stránky ukáže fbq('init' se správným ID a záložka Network ukazuje načítání connect.facebook.net.
- Při chybě. Kód vložený do nastavení jedné stránky místo nastavení celého webu znamená, že děkovací stránky a další vstupní body zůstanou neměřené. Kód vložený do body funguje, ale spouští se pozdě a o některé události přijde, takže ho přesuň do head, pokud to platforma dovolí.

### 3. Spusť událost Lead v konverzní moment

Samotný základní kód neměří nic, na čem záleží. Potřebuješ, aby se fbq('track', 'Lead') spustilo přesně v okamžiku odeslání formuláře.

Použij standardní událost Lead, ne vlastní název. Meta nově zaznamenané vlastní názvy událostí odkládá jako blokované, dokud je vlastník účtu neschválí, a vlastní názvy potřebují navíc obal v podobě vlastní konverze, než na ně kampaně můžou optimalizovat. Lead funguje všude okamžitě. Tento repozitář dodává detekční snippety, které sledují každý formulářový nástroj a v okamžiku skutečného odeslání pushnou kanonickou dataLayer událost. Kanonické názvy jsou v ../assets/gtm-recipes/event-map.json a snippets/README.md. Například snippet pro Typeform pushuje typeform_form_submitted. Nejdřív nainstaluj detekční snippet nebo GTM recept pro formulářový nástroj uživatele a pak tu událost propoj s Metou jedním ze 2 kroků níže.

**Krok 6 – S GTM: spouštěč Custom Event plus tag Lead**
- Cíl. Spustit událost Lead, kdykoli se objeví kanonická dataLayer událost.
- Udělej tohle. V GTM klikni na Triggers, pak New. Zvol Custom Event a jako Event name nastav kanonickou událost nástroje, například typeform_form_submitted (tu svou najdeš v ../assets/gtm-recipes/event-map.json). Spouštěč pojmenuj odpovídajícím způsobem. Pak klikni na Tags, pak New, zvol Custom HTML a vlož přesně tohle. Připoj spouštěč, který jsi právě vytvořil, ulož, Submit a Publish.

```html
<script>
  fbq('track', 'Lead');
</script>
```

- Očekávej. V náhledu GTM testovací odeslání formuláře ukáže kanonickou událost na časové ose vlevo a tag Lead v seznamu Tags Fired.
- Při chybě. Pokud náhled ukazuje událost, ale tag se nespustí, Event name spouštěče neodpovídá řetězci v dataLayer znak po znaku. Zkopíruj ho z event-map.json, místo abys ho přepisoval. Pokud se samotná událost v náhledu nikdy neobjeví, detekční snippet nebo recept není nainstalovaný, nebo byl formulářový nástroj špatně identifikován.

**Krok 7 – Bez GTM: malý hlídač dataLayer**
- Cíl. Spustit událost Lead z čistého kódu, když detekční snippet pushne svou událost.
- Udělej tohle. Snippety z repozitáře oznamují konverze přes dataLayer.push, takže tento obal vlož do head webu za základní kód Mety. Název události nahraď tím, který odpovídá nástroji uživatele v ../assets/gtm-recipes/event-map.json.

```html
<script>
(function () {
  var EVENT_NAME = 'typeform_form_submitted'; // název události tvého nástroje

  window.dataLayer = window.dataLayer || [];
  var originalPush = window.dataLayer.push;
  window.dataLayer.push = function () {
    for (var i = 0; i < arguments.length; i++) {
      var entry = arguments[i];
      if (entry && entry.event === EVENT_NAME && typeof fbq === 'function') {
        fbq('track', 'Lead');
      }
    }
    return originalPush.apply(window.dataLayer, arguments);
  };
})();
</script>
```

- Očekávej. Při testovacím odeslání ukáže záložka Network požadavek na facebook.com/tr obsahující ev=Lead.
- Při chybě. Pokud se nic nespustí, zkontroluj pořadí načítání. Tento obal musí běžet poté, co základní kód definuje fbq, a před odesláním formuláře, takže všechny 3 části (základní kód, obal, detekční snippet) drž v head. Pokud se Lead spustí dvakrát na jedno odeslání, web má zároveň tento obal i tag v GTM, který dělá totéž. Nech 1.

### 4. Otestuj přes Test Events

**Krok 8 – Spusť živý test**
- Cíl. Sledovat, jak události dorazí do Mety v reálném čase.
- Udělej tohle. Požádej uživatele, aby otevřel Events Manager, otevřel dataset a klikl na záložku Test events. Zadá URL stránky s formulářem a klikne na tlačítko pro její otevření. V té nové záložce odešle ve formuláři testovací záznam. Volitelně si předtím nainstaluje rozšíření Chrome Meta Ads Data Advisor, které přidá odznak s tím, co se na stránce spustilo.
- Očekávej. Při načtení stránky se objeví řádek PageView a během několika sekund po odeslání řádek Lead. Zdravý Lead ukazuje správné Pixel ID, dorazí přesně jednou na odeslání a je označený jako přijatý z prohlížeče. Meta Ads Data Advisor ukazuje 1 pixel se správným ID a vypisuje PageView a Lead.
- Při chybě. PageView se objeví, ale Lead nikdy, což znamená, že konverzní moment není zapojený (vrať se ke kroku 6 nebo 7 a ověř, že je nainstalovaný detekční snippet). Nebo se na jedno odeslání objeví 2 řádky Lead, což znamená dvojitou instalaci. Když se neobjeví vůbec nic, obvykle to znamená, že testovací prohlížeč má blokátor reklam nebo byla cookie lišta potichu odmítnuta, takže otestuj znovu v normálním okně a lištu odsouhlas.

### 5. Event Match Quality a Conversions API

Event Match Quality (EMQ) je skóre Mety od 1 do 10, které vyjadřuje, jak dobře dokáže každou událost spárovat se skutečným člověkem. Uživatel ho uvidí, když v Events Manageru otevře kartu události Lead a klikne na View details. Skóre se aktualizuje pomalu, takže po změnách počítej s 24 až 48 hodinami.

Lead jen z prohlížeče, jako ten postavený výše, má typicky skóre 3 až 5. To je očekávané, ne rozbité. Nese jen signály z cookies a prohlížeče (cookies _fbp a _fbc, IP, user agent) a žádné údaje o zákazníkovi. (Tato skóre hlásí praktici, Meta je nepublikuje.) Zvýšení EMQ vyžaduje posílat skutečné údaje leadu, jako hashovaný e-mail a telefon, přes advanced matching nebo Conversions API. Nejdřív zapni automatický advanced matching v Events Manageru (zdarma); CAPI je další krok, s možnostmi v `server-side.md`.

Conversions API (CAPI) posílá stejné události server-to-server, na což blokátory reklam ani limity cookies v Safari nedosáhnou, a umí připojit údaje o zákazníkovi, které zvedají EMQ. Když běží pixel i CAPI, záleží nade vše na jednom pravidle. Každá reálná konverze poslaná z obou musí sdílet stejné event_id a event_name, protože Meta deduplikuje jen podle této dvojice. Neshodná ID znamenají, že se každý lead započítá dvakrát, a „lead“ versus „Lead“ jsou různé názvy. Zdravá dvojice ukazuje v Test Events 1 řádek označený jako Deduplicated.

Poctivá hranice. Postavit si CAPI sám vyžaduje server nebo placeného dodavatele, přístupový token, SHA-256 hashování normalizovaných zákaznických dat a koordinaci event_id s pixelem. To je nad rámec nastavení metodou kopírovat–vložit, takže toto rozhodnutí veď přes server-side.md, místo abys improvizoval.

Nastav očekávání tak jako tak. I dokonale nakonfigurované nastavení v prohlížeči typicky mine 10–30 % (podle publika) konverzí kvůli blokátorům reklam, limitům cookies v Safari a cestám napříč zařízeními, které prohlížeč nedokáže propojit zpět s kliknutím na reklamu. Podrobnosti a řády jsou v discrepancies.md.

### Ověření

Proveď každou kontrolu, která se hodí. Všechny jsou pozorovatelné, žádné hádání.

- Test Events ukazuje přesně 1 řádek Lead na každé testovací odeslání, nikdy 0 a nikdy 2.
- Záložka Network v prohlížeči ukazuje při odeslání požadavek na facebook.com/tr s ev=Lead, který vrací stav 2xx.
- Meta Ads Data Advisor hlásí přesně 1 pixel a jeho ID odpovídá Dataset ID z kroku 3.
- Do 24 až 48 hodin ukazuje záložka Overview datasetu událost Lead s nenulovým počtem.
- V Ads Manageru lze při úpravě kampaně vybrat událost Lead jako konverzní cíl.

### Běžná selhání

Když kterákoli kontrola výše selže nebo se události po nastavení chovají divně, diagnostikuj podle části B tohoto souboru (anatomie pixelu, životní cyklus click ID a typy selhání M1 až M12).

## Část B: diagnostická reference

**Čtení záložky Diagnostics.** Meta tu ukazuje problémy, které neukáže ani Overview, ani Test
Events. Dvě chování, která je dobré znát, než budeš interpretovat, co uživatel hlásí:

- **Problémy zmizí z dohledu stářím.** Pokud Meta problém další den znovu nezjistí, přesune se
  z **Active** do **Previously detected**. „Záložka diagnostiky je čistá“ tedy neznamená, že je
  problém opravený, může to znamenat jen to, že ho zatím znovu nezaznamenala. Požádej uživatele,
  ať zkontroluje i Previously detected.
- **Deduplikace selhává na formátování, nejen na chybějících ID.** Když prohlížeč posílá
  `ord-123` a server `ord_123`, je to neshoda, a stejně tak rozdíl ve velikosti písmen.
  Symptomem jsou zdvojené konverze, přičemž oba zdroje jsou zdánlivě nakonfigurované správně,
  což vypadá jako úspěšná implementace až do chvíle, kdy jsou čísla špatně.

### Anatomie pixelu
- Script src: `connect.facebook.net/en_US/fbevents.js`
- Init: `fbq('init', '<15-16 digit id>')`; advanced matching přidává druhý argument `{em:..., ph:...}`
- Události: `fbq('track', 'Lead')` standardní; `fbq('trackCustom', 'X')`; připravenost na deduplikaci přidává 4. argument `{eventID: '...'}`
- Noscript: `facebook.com/tr?id=<pixel>&ev=PageView&noscript=1`
- Rozhodující důkaz: požadavek 2xx na `facebook.com/tr/?id=<pixel>&ev=<event>`
- Konzole: `typeof fbq === 'function'`

### Životní cyklus click ID
- `?fbclid=` připojené ke každému kliku na reklamu → pixel zapíše first-party cookie `_fbc` = `fb.1.<timestampMs>.<fbclid>` (nominálně 90 dní). Vytvoří se jen tehdy, když se pixel načte na vstupní stránce s přítomným fbclid.
- `_fbp` = cookie s ID prohlížeče, nastavená při první návštěvě (90 dní).
- Co řetězec přeruší: Safari ITP omezuje JS cookies na 7 dní a na 24 HODIN u URL se známými měřicími parametry jako fbclid; blokátory reklam odstraňují fbclid; řetězce přesměrování zahazují query parametry; cookie lišty blokující pixel na vstupní stránce = žádná _fbc nikdy.
- Ztracená _fbc = konverze dorazí bez připsání → ukazuje se jako organická; ROAS je podhodnocená.

### Typy selhání
- **M1. Základní kód chybí/nenačítá se** (VELMI ČASTÉ): žádná aktivita v Events Manageru. Zkontroluj DOM na `fbq`/`connect.facebook.net`; Network na `/tr`.
- **M2. Špatné Pixel ID / špatný Business Manager** (ČASTÉ): pixel se spouští do cizího datasetu (bývalá agentura). Porovnej `/tr?id=` s Events Manager > Data Sources.
- **M3. CMP blokuje pixel** (VELMI ČASTÉ v EU/UK): funguje, když testuješ (souhlasil jsi), produkční objem je zlomek provozu. Testuj v anonymním okně bez souhlasu. (Blokování do udělení souhlasu je v EU povinné; chybou je jen to, když se pixel nespustí ani po souhlasu.)
- **M4. Událost Lead se při odeslání nikdy nespustí** (VELMI ČASTÉ, selhání leadgenu č. 1): (a) nainstalovaný jen základní kód, žádné volání Lead; (b) spouští se na klik, ale stránka přesměruje dřív, než se /tr dokončí; (c) vložené iframy – odeslání proběhne na doméně třetí strany; (d) spouštěč v GTM navázaný na změněný CSS selektor; (e) SPA/vícekrokový formulář, děkovací stránka je změna route.
- **M5. Nové vlastní události „Blocked by Meta“** (OBČAS): nově zaznamenané vlastní názvy událostí odložené jako blokované, dokud je vlastník neschválí. Events Manager > Settings > Manage Event Blocking. Po odblokování ~20 min do aktivace.
- **M6. Duplicitní události** (VELMI ČASTÉ): dvě instalace (šablona+GTM+plugin); spouští se zároveň klik I děkovací stránka; Pixel + CAPI bez shodného event_id. Meta deduplikuje JEN podle event_name + event_id. Neshoda velikosti písmen („lead“ vs „Lead“), přegenerovaná ID i znovu použitá ID deduplikaci rozbijí. Zdravá dvojice ukazuje v Test Events jeden řádek označený „Deduplicated“.
- **M7. CAPI dorazí, ale nízká Event Match Quality** (VELMI ČASTÉ): EMQ 1–10; hnací faktory v pořadí: hashovaný e-mail, hashovaný telefon (E.164), fbc, fbp, IP+UA, jméno/PSČ, external_id. Osobní údaje musí být SHA-256 po normalizaci (malá písmena, oříznuté mezery). Chybějící telefon nebo nepředané _fbp/_fbc skóre potopí. Zkontroluj kartu události > View Details; po změnách počítej s 24–48 h. (České telefonní číslo v E.164: +420…)
- **M8. Selhání potrubí CAPI** (ČASTÉ): vypršený token, špatné ID datasetu, event_time starší než 7 dní je odmítnut (události z kamenných prodejen až 62 dní), chybějící action_source, žádná user_data. Použij Test Events s test_event_code.
- **M9. Varování Meta Ads Data Advisor**: „did not load“ = fbevents.js zablokovaný; „activated multiple times“ = duplicita; „took too long“ = ztraceno při přesměrování; „new domain sending data“ = unesený pixel (oprav přes Traffic Permissions).
- **M10. Ztráty v prohlížeči/zařízení** (STRUKTURÁLNÍ): typicky o 10–30 % pod backendem formuláře podle publika; nejhorší je iOS. Hlavní argument pro CAPI.
- **M11. Dědictví iOS14/AEM** (většinou vyřešeno): limit 8 událostí + požadavek na ověření domény zrušeny (oznámeno v květnu 2023); záložka AEM zmizela z Events Manageru zhruba v polovině roku 2025. Zbytek: modelované/zpožděné konverze z iOS.
- **M12. Vlastní událost nejde vybrat v Ads Manageru** (OBČAS): vlastní názvy potřebují k optimalizaci obal v podobě vlastní konverze. Upřednostni standardní událost `Lead`.

### Požadavky Meta CAPI
Samostatné Offline Conversions API od Mety bylo vypnuto 14. května 2025; offline události a události z CRM teď jdou přes Conversions API s `action_source`.

Dataset ID + přístupový token (Events Manager > Settings), POST na `graph.facebook.com/v*/{dataset_id}/events`. Potřebuje event_name, event_time (≤7 dní), action_source, event_id (deduplikace), user_data s ≥1 identifikátorem (e-mail/telefon SHA-256, malá písmena/oříznuté; fbp/fbc/IP/UA nehashované). Obtížnost pro malé a střední firmy: serverový kód nebo placený prostředník, koordinace event_id, pravidla hashování, správa tokenů, ověřování deduplikace.

### Testovací nástroje
Test Events (prohlížeč + server přes test_event_code, ukazuje stav deduplikace), rozšíření Meta Ads Data Advisor, záložka Diagnostics v Events Manageru.
