# LinkedIn, TikTok, Microsoft a ostatní

## Část A: nastavení od nuly

Obsah:
1. Než začneš (platí pro všechny 3)
2. LinkedIn Ads (Insight Tag a konverzní pravidla)
3. Microsoft Ads (UET tag a konverzní cíle)
4. TikTok Ads (pixel a události formulářů)
5. Ověření a běžná selhání

Než začneš. Do reklamních účtů uživatele se obvykle přihlásit nemůžeš, takže kroky v účtech jsou řízené. Dávej přesné kliky a ptej se, co vidí. Kroky na webu a v GTM s přístupem zvládneš sám. Konverzní momenty pocházejí z detekčních snippetů tohoto repozitáře, které v okamžiku skutečného odeslání pushnou kanonické dataLayer události. Názvy jsou v ../assets/gtm-recipes/event-map.json a snippets/README.md (například Typeform pushuje typeform_form_submitted). A nastav očekávání jednou, hned na začátku. I dokonalé nastavení v prohlížeči typicky mine 10–30 % (podle publika) konverzí kvůli blokátorům reklam, limitům cookies v Safari a cestám napříč zařízeními, které prohlížeč nedokáže propojit zpět s kliknutím na reklamu. Viz discrepancies.md.

V EU/ČR: Insight Tag, UET i pixel TikToku jsou reklamní cookies, takže se smí spouštět až po souhlasu (zákon č. 127/2005 Sb., GDPR). V GTM je podmiň souhlasem `ad_storage`.

### LinkedIn Ads

LinkedIn je uprostřed zavádění nových názvů menu. Novější účty ukazují v levém menu Data, starší Analyze. Pokud uživatel obrazovku pod jedním nenajde, ať zkontroluje druhé.

**Krok 1 – Vytvoř Insight Tag**
- Cíl. Vygenerovat tag pro celý web a jeho Partner ID.
- Udělej tohle. V Campaign Manageru požádej uživatele, aby klikl v levém menu na Data, pak Signals Manager, sjel k sekci Sources catalog a klikl na Insight Tag (starší účty používají Analyze, pak Insight Tag). Pak zvolí „I will use a tag manager“, aby získal Partner ID, nebo „I will install the tag myself“, aby získal celý kód. Požádej ho, ať ti Partner ID nebo kód vloží zpátky.
- Očekávej. Krátké číselné Partner ID, nebo blok kódu obsahující _linkedin_partner_id.
- Při chybě. Pokud ani Data, ani Analyze tu možnost neukazuje, role uživatele v Campaign Manageru je příliš omezená (potřebuje Account Manager nebo vyšší). Pokud tag už existuje, použij ho znovu. Na stránce smí běžet jen 1 Insight Tag.

**Krok 2 – Nainstaluj tag**
- Cíl. Načíst Insight Tag na každé stránce.
- Udělej tohle. S GTM vytvoř nový tag pomocí komunitní šablony LinkedIn Insight (nebo tag Custom HTML s celým kódem), zadej Partner ID, nastav spouštěč na All Pages, pak Submit a Publish. Bez GTM vlož celý kód do globální patičky webu, těsně před uzavírací tag body, na každé stránce.
- Očekávej. Záložka Network na libovolné stránce ukazuje požadavky na snap.licdn.com a px.ads.linkedin.com/collect.
- Při chybě. Instalace jen na vstupní stránce znamená, že retargeting a konverze podle stránek potichu minou všechno ostatní, takže musí být na celém webu. Pokud se požadavky nikdy neobjeví, snap.licdn.com zastavuje cookie lišta nebo blokátor obsahu.

**Krok 3 – Vytvoř konverzní pravidlo**
- Cíl. Říct LinkedInu, co se počítá jako lead.
- Udělej tohle. Požádej uživatele, aby klikl na Analyze, pak Conversion tracking (některé účty to ukazují pod Data nebo Measurement), pak Create conversion. Pojmenuje ho, jako typ zvolí Lead a vybere způsob detekce. Upřednostni konverzi podle konkrétní události, nebo pravidlo načtení stránky odpovídající URL děkovací stránky. Pokud jde o pravidlo URL, zvol „contains“ na stabilním fragmentu cesty jako /thank-you (u českých webů třeba /dekujeme). Nepoužívej Exact match. LinkedIn ke vstupním URL připojuje vlastní parametry (včetně li_fat_id) a pravidla s přesnou shodou se na nich rozbijí.
- Očekávej. Nové pravidlo uvedené v Conversion tracking.
- Při chybě. Pravidla s přesnou shodou nezaznamenají nic, i když všechno ostatní funguje, což je nejčastější selhání specifické pro LinkedIn. A „contains /thank-you“ odpovídá i podstránkám, takže zkontroluj překrývající se pravidla, která dvojitě započítávají.

**Krok 4 – Přiřaď pravidlo ke kampaním**
- Cíl. Zařídit, aby se konverze skutečně zaznamenávaly. Tohle je zásadní past LinkedInu.
- Udělej tohle. V posledním kroku vytváření zaškrtni kampaně, na které se konverze vztahuje, než klikneš na Create. U stávajících pravidel otevři konverzi a uprav přiřazené kampaně.
- Očekávej. Řádek konverze ukazuje 1 nebo více přiřazených kampaní.
- Při chybě. Pravidlo bez přiřazené kampaně nezaznamená nic, nikdy, bez jakéhokoli varování. Kdykoli LinkedIn ukazuje 0 konverzí, zkontroluj nejdřív přiřazení.

Realita testování. Konverzi na LinkedInu může vytvořit jen skutečný klik na reklamu. Náhledy reklam, přímé návštěvy a testovací odeslání se nikdy nepočítají. Testuj skutečným klikem na reklamu v anonymním okně a počítej s tím, že se konverze může objevit až za 24 hodin.

### Microsoft Ads

**Krok 1 – Získej UET tag**
- Cíl. Najít ID tagu a kód.
- Udělej tohle. Požádej uživatele, aby v levém menu klikl na Conversions, pak UET tag (starší rozložení používají Tools, pak Conversion tracking). Nové účty mají tag obvykle vytvořený automaticky. Ve sloupci Action klikne na View tag, aby viděl kód, a vloží ti zpátky ID tagu.
- Očekávej. Číselné ID tagu a blok kódu odkazující na bat.bing.com/bat.js.
- Při chybě. Pokud žádný tag uvedený není, klikni na Create UET tag a pojmenuj ho podle webu. Pokud je tagů víc, ověř, který používají cíle účtu, a nainstaluj jen ten.

**Krok 2 – Nainstaluj tag**
- Cíl. Načíst UET na každé stránce, včetně děkovací.
- Udělej tohle. S GTM vytvoř tag pomocí vestavěné šablony Microsoft Advertising Universal Event Tracking, zadej ID tagu, spouštěj na All Pages, Submit a Publish. Bez GTM vlož kód do globální hlavičky (head) webu.
- Očekávej. Záložka Network ukazuje načítání bat.bing.com/bat.js a beacon na bat.bing.com/action/0.
- Při chybě. Tag jen na vstupních stránkách mine děkovací stránku, takže cíle podle cílové URL se nikdy nespustí. Aktualizace šablon nebo pluginů tag často potichu odstraní, takže po změnách webu znovu zkontroluj.

**Krok 3 – Vytvoř konverzní cíl**
- Cíl. Zařídit, aby se vůbec něco počítalo. Selhání Microsoftu číslo 1 je nainstalovaný UET tag bez cíle, a dokud cíl neexistuje, nic se nepočítá.
- Udělej tohle. Požádej uživatele, aby klikl na Conversions, pak Conversion goals, pak Create. Jako typ zvolí Website a pak buď cíl Destination URL (děkovací stránka), nebo cíl Event. U cílů podle URL použij „Contains“ s krátkým stabilním fragmentem jako /thank-you, nikdy Equals, protože koncová lomítka, varianty https a připojené parametry rozbíjejí přesné shody. U cílů Event rozlišují hodnoty action a category velikost písmen a musí přesně odpovídat volání uetq.push.
- Očekávej. Cíl uvedený nejdřív se stavem tagu Unverified.
- Při chybě. Cíl vytvořený, ale dny zaseknutý na Unverified, znamená, že se tag nikdy ani jednou nespustil (vrať se ke kroku 2). „No recent conversions“ s fungujícím tagem obvykle znamená, že pravidlo URL neodpovídá skutečné URL děkovací stránky, takže porovnávej znak po znaku.

**Krok 4 – Spusť leadový moment a ověř**
- Cíl. Poslat konverzní událost a prokázat instalaci.
- Udělej tohle. U cíle podle cílové URL už nic dalšího není potřeba, pokud formulář přesměruje na děkovací stránku. Jinak spusť vlastní událost na kanonickou dataLayer událost z ../assets/gtm-recipes/event-map.json přes tag Custom HTML v GTM obsahující window.uetq = window.uetq || []; uetq.push('event', 'submit_lead_form', {}); a vytvoř odpovídající cíl Event přesně s tímto řetězcem action. Pak nainstaluj rozšíření Chrome UET Tag Helper, načti web a zapni ho.
- Očekávej. UET Tag Helper hlásí „This UET tag is set up correctly“ a testovací odeslání ukáže vlastní událost v helperu plus požadavek na bat.bing.com/action/0.
- Při chybě. Helper funguje v reálném čase, ale UI stavu cíle má zpoždění až 24 hodin, takže nepanikař kvůli zpožděnému dashboardu, když je helper zelený. Událost se spouští, ale cíl zůstává na 0, obvykle znamená neshodu velikosti písmen mezi push a cílem.

### TikTok Ads

**Krok 1 – Vytvoř pixel**
- Cíl. Vytvořit webový zdroj dat a získat ID pixelu.
- Udělej tohle. Požádej uživatele, aby otevřel TikTok Ads Manager, šel do Tools, pak Events Manager. Klikne na Connect Data Source, vybere Web, zadá URL webu a zvolí Manual Setup (ne partnerskou integraci). Vytvoří a pojmenuje pixel a pak ti vloží zpátky ID pixelu a kód.
- Očekávej. Pixel uvedený v Events Manageru s ID a blokem instalačního kódu odkazujícím na analytics.tiktok.com.
- Při chybě. Volba toku partnerské integrace, když platforma webu v seznamu není, vede do slepé uličky. Vrať se a použij Manual Setup. Pixel, který už existuje, použij znovu, neduplikuj ho.

**Krok 2 – Nainstaluj základní kód**
- Cíl. Načíst pixel na celém webu, brzy ve stránce.
- Udělej tohle. S GTM použij oficiální šablonu TikTok Pixel z komunitní galerie s ID pixelu, spouštěj na All Pages, Submit a Publish. Bez GTM vlož kód vysoko do globální hlavičky webu.
- Očekávej. Záložka Network ukazuje načítání analytics.tiktok.com na každé stránce.
- Při chybě. TikTok hlásí „code not installed in header“, když se skript načte pozdě, a události ve frontě se zahodí. Posuň ho v head výš. Žádné požadavky ukazují na cookie lištu nebo blokátor.

**Krok 3 – Spusť událost formuláře**
- Cíl. Nahlásit leadový moment. Recepty tohoto skillu posílají SubmitForm, které TikTok podporuje bez časového omezení a reportuje jako Lead. Doporučení TikToku z května 2025 říká, že nová nastavení by měla používat Lead, zatímco jeho seznam událostí z dubna 2026 pořád ukazuje Submit Form, takže funguje obojí. Pro registrace účtů použij CompleteRegistration.
- Udělej tohle. V GTM vytvoř spouštěč Custom Event pro kanonickou dataLayer událost z ../assets/gtm-recipes/event-map.json a připoj tag Custom HTML obsahující skript s ttq.track('SubmitForm');. Bez GTM použij stejný vzor hlídače dataLayer jako v meta.md (krok 7, malý hlídač dataLayer), jen místo fbq volej ttq.track('SubmitForm').
- Očekávej. Při testovacím odeslání požadavek na analytics.tiktok.com nesoucí událost SubmitForm.
- Při chybě. Překlepy v názvu události nebo staré názvy potichu nezaznamenají nic, takže SubmitForm zkopíruj přesně. Pokud se tag spustí, ale do TikToku nic nedorazí, základní kód se načetl až po spuštění události.

**Krok 4 – Otestuj to**
- Cíl. Ověřit, že události do TikToku dorazí.
- Udělej tohle. Požádej uživatele, aby otevřel Events Manager, vybral pixel a použil funkci Test Events, zatímco načítá web a odesílá testovací záznam. Rozšíření Chrome TikTok Pixel Helper dává výpis na úrovni stránky a záložka Diagnostics ukazuje varování k instalaci.
- Očekávej. Pageview při načtení, pak SubmitForm jednou na odeslání, bez varování v Diagnostics.
- Při chybě. Události viditelné v Pixel Helperu, ale ne v Events Manageru, obvykle znamenají špatné ID pixelu. Duplicitní řádky SubmitForm znamenají 2 instalace tagu události.

Poznámka ke kvalitě leadů. TikTok u leadových kampaní silně tlačí na spárování pixelu s jeho Events API, a to je server-side úloha s tokeny a hashováním, ne snippet na vložení. Když to uživatel chce, veď ho přes server-side.md.

### Ověření

Vše pozorovatelné, pro každou platformu:

- LinkedIn. Insight Tag se po skutečném provozu ukazuje v Signals Manageru jako aktivní (počítej až s 24 hodinami). Konverzní pravidlo uvádí přiřazené kampaně. Skutečný klik na reklamu následovaný testovacím odesláním se objeví v Campaign Manageru do 24 hodin.
- Microsoft. UET Tag Helper ukazuje zelenou na každé klíčové stránce. Odeslání vytvoří požadavek na bat.bing.com/action/0. Stav cíle se po první skutečné konverzi změní z Unverified na Recording.
- TikTok. Test Events ukazuje přesně 1 SubmitForm na odeslání, Pixel Helper hlásí správné ID pixelu a Diagnostics neukazuje žádná varování k hlavičce ani pokrytí.

### Běžná selhání

Když kontrola selže nebo čísla později vypadají špatně, diagnostikuj podle katalogů selhání pro jednotlivé platformy v části B tohoto souboru (LinkedIn L1 až L8, Microsoft B1 až B9, TikTok T1 až T10, plus tahák napříč platformami).

## Část B: diagnostická reference

### Diagnostika LinkedIn

#### Anatomie Insight Tagu
- Proměnná `_linkedin_partner_id = "1234567"`; skript `snap.licdn.com/li.lms-analytics/insight.min.js`
- Noscript: `px.ads.linkedin.com/collect/?pid=<id>&fmt=gif`
- Konverze podle událostí: `window.lintrk('track', { conversion_id: 12345678 })`
- Konzole: `window._linkedin_data_partner_ids`, `typeof window.lintrk`

#### Click ID
- `li_fat_id` připojované při zapnutém Enhanced Conversion Tracking (u nových tagů výchozí); ukládá se do first-party cookie `li_fat_id`, 30 dní. CAPI idType: LINKEDIN_FIRST_PARTY_ADS_TRACKING_UUID – nejsilnější párovací klíč vedle hashovaného e-mailu.
- Párování v prohlížeči jinak závisí na přihlášené relaci LinkedInu (cookies třetích stran) – s blokováním cookies se výrazně zhoršuje; provoz od nečlenů se nespáruje nikdy.

#### Typy selhání
- **L1. Tag nenainstalovaný/neověřený** (VELMI ČASTÉ)
- **L2. Špatné Partner ID nebo neshoda conversion_id** (ČASTÉ)
- **L3. Špatně nastavené párování URL v konverzním pravidle** (VELMI ČASTÉ, hlavní příčina specifická pro LinkedIn): „Exact“ se rozbije na připojených parametrech VČETNĚ vlastního li_fat_id od LinkedInu; „Starts with“ + protokol se rozbije na http/https; tag může PŘEHÁZET pořadí parametrů URL. Používej „contains“ na stabilních fragmentech cesty.
- **L4. Konverze nepřipojená ke kampani** (ČASTÉ, specifické pro LinkedIn): nepřiřazená konverzní pravidla nezaznamenají NIC.
- **L5. Závislost na párování členů a pasti testování** (ČASTÝ falešný poplach): kliky v náhledu reklamy nikdy nekonvertují; testování při přihlášení do inzerentského účtu je potlačeno; zpoždění 2–24 h. Testuj skutečným klikem na reklamu v anonymním okně; počkej 24 h.
- **L6. Dvojí započítání kvůli překrývajícím se pravidlům URL** (OBČAS): „contains /thank-you“ odpovídá i podstránkám.
- **L7. CSP / blokátor reklam / duplicitní tagy** (ČASTÉ): CSP musí povolit snap.licdn.com + px.ads.linkedin.com; jen JEDEN Insight Tag na stránku.
- **L8. Neměřené změny route v SPA** (ČASTÉ): při změnách route volej `window.lintrk('track')`.

#### LinkedIn CAPI
Cesta přes Direct API: token bez expirace z Campaign Manager > Signals Manager > Direct API (schůdné pro malé a střední firmy). Cesta přes Developer Portal potřebuje schválenou aplikaci + revizi (pomalé). Identifikátory: SHA-256 e-mail nebo li_fat_id. Realita B2B: nesoulad osobního a pracovního e-mailu omezuje míru párování. Žádné oficiální testovací rozšíření pro prohlížeč – používej stav v Campaign Manageru + kontroly sítě.

### Diagnostika TikTok

#### Anatomie pixelu
- Globální `ttq`; skript `analytics.tiktok.com/i18n/pixel/events.js`
- `ttq.load('<id>')`, `ttq.page()`, `ttq.track('SubmitForm'|'Lead'|'Contact')`
- Advanced matching: `ttq.identify({email, phone_number})`

#### Click ID
- `ttclid` → first-party cookie `ttclid`. `_ttp` ID prohlížeče. Cookies pixelu TikToku vyprší po 13 měsících. ttclid je nejsilnější párovací signál pro Events API, _ttp druhý. Stejná rizika odstranění jako u fbclid.

#### Typy selhání
- **T1. Chybějící základní kód / špatné ID** (VELMI ČASTÉ)
- **T2. „Code not installed in header“** (ČASTÉ): načítá se příliš pozdě, události ve frontě se zahodí
- **T3. Lead se spouští ve špatný moment / chybějící parametry** (ČASTÉ): souboj s přesměrováním, problémy se selektory v GTM
- **T4. „First-party cookies not found“** (OBČAS): vypnuté v nastavení pixelu
- **T5. Chyby formátu u Advanced Matching** (ČASTÉ): e-mail malými písmeny, telefon v E.164, jinak potichu k ničemu
- **T6. Potlačení souhlasem/blokátorem reklam** (VELMI ČASTÉ): typicky ztráta 10–30 %, podle publika
- **T7. Špatně nastavená deduplikace Pixel vs Events API** (ČASTÉ): deduplikace podle event_id + názvu v okně 48 h
- **T8. Selhání autentizace/payloadu Events API** (ČASTÉ): vypršený token, chybně formátované časové značky, nehashované osobní údaje
- **T9. Neměřená navigace v SPA** (ČASTÉ): při změnách route volej ttq.page()
- **T10. Zastaralé/překlepnuté názvy událostí** (OBČAS)

#### Events API
Kód pixelu + samoobslužný přístupový token (jednodušší než LinkedIn). event_id zrcadlené s pixelem; e-mail SHA-256 malými písmeny; telefon SHA-256 E.164; IP+UA nehashované; ttclid z URL/cookie. Testovací nástroje: rozšíření TikTok Pixel Helper, záložka Test Events, záložka Diagnostics.

### Diagnostika Microsoft Ads (UET)

#### Anatomie UET
- Skript `bat.bing.com/bat.js`; globální fronta `window.uetq`; ID tagu `{ti:"XXXXXXXX"}`
- Vlastní události: `window.uetq.push('event', 'action', {event_category, event_label, event_value})`
- Beacony: `bat.bing.com/action/0?ti=...`

#### Click ID
- Automatické označování MSCLKID ve výchozím stavu zapnuté (Settings > Account level options); `msclkid=` → first-party cookie `_uetmsclkid` (~90 dní); `_uetsid` relace, `_uetvid` návštěvník (13 měs.). Rizika odstranění: přesměrování, napříč doménami (musí se přenášet ručně).

#### Typy selhání
- **B1. Omyl „UET nainstalován = konverze měřené“** (VELMI ČASTÉ, selhání Microsoftu č. 1): UET zaznamenává jen surovou aktivitu; NIC se nepočítá, dokud není vytvořen konverzní cíl.
- **B2. Cíl podle cílové URL nikdy neodpovídá** (VELMI ČASTÉ): koncová lomítka, http/https, velikost písmen, .html, připojené parametry. Používej „contains“.
- **B3. Dekodér stavu cíle**: Unverified (zatím žádná aktivita, počkej 24 h) / Tag inactive (žádné zásahy za 24 h) / InactiveDueToTagUnavailable (změna oprávnění) / No recent conversions (pravidlo neodpovídá) / Recording. UI má zpoždění až 24 h; UET Tag Helper funguje v reálném čase.
- **B4. Citlivost cílů Event na velikost písmen** (ČASTÉ): párování action/category/label rozlišuje velikost písmen.
- **B5. Tag jen na vstupních stránkách / odstraněný aktualizací šablony** (ČASTÉ): musí být na celém webu včetně děkovací stránky.
- **B6. Špatná konfigurace GTM** (ČASTÉ)
- **B7. Mezera v Consent Mode** (VELMI ČASTÉ od května 2025, často přehlížené): Microsoft od 5. května 2025 vyžaduje signály souhlasu; v základním režimu se odmítnuté konverze ÚPLNĚ ZTRATÍ (žádné modelování, na rozdíl od Googlu). Advanced Consent Mode lze zapnout od února 2026. Uživatelé GTM mohou převzít Google Consent Mode přes přepínač „Consent settings“ v UET tagu – musí být výslovně zapnutý.
- **B8. Duplicitní UET tagy** (OBČAS)
- **B9. Kopírování cílů z Googlu bez úprav** (OBČAS): importované kampaně neimportují fungující měření.

#### Server-side
Microsoft má Conversions API (UET CAPI). Tam, kde je dostupné, je samoobslužné, s tokenem z nastavení UET tagu (uprav tag, zvol Use Conversions API, pak Copy Token), i když stránka nápovědy Microsoftu pořád uvádí, že ho zatím nemá každý účet (ověřeno v říjnu 2026). Přijímá webové, CRM, offline a aplikační události, jejichž eventTime spadá do posledních 7 dní, až 1 000 v jedné dávce. Deduplikuje proti UET, když oba posílají stejné eventId a eventName na stejném tagu (u UET `event_id`). Jinak: importy offline konverzí přes msclkid zachycené do CRM, nebo UET enhanced conversions s hashovaným e-mailem/telefonem. Selhání: msclkid se nikdy nezachytí do skrytého pole, nebo je vypnuté automatické označování. Test: rozšíření UET Tag Helper (zelená/žlutá/červená), požadavky na bat.bing.com/action/0, Tracking Status cíle.

### Tahák napříč platformami

| | Meta | LinkedIn | TikTok | Microsoft |
|---|---|---|---|---|
| Hostitel skriptu | connect.facebook.net | snap.licdn.com | analytics.tiktok.com | bat.bing.com |
| Beacon | facebook.com/tr | px.ads.linkedin.com/collect | analytics.tiktok.com | bat.bing.com/action/0 |
| Globální objekt | fbq | lintrk, _linkedin_data_partner_ids | ttq | uetq |
| Click ID → cookie | fbclid → _fbc (90 dní; ITP 24 h/7 dní) | li_fat_id → li_fat_id (30 dní) | ttclid → ttclid (13 měs.) | msclkid → _uetmsclkid (~90 dní) |
| ID prohlížeče | _fbp (90 dní) | cookies členů (třetí strany) | _ttp (13 měs.) | _uetvid (13 měs.) |
| Deduplikační klíč | event_name + event_id | eventId sdílené Insight Tagem a CAPI, jedno konverzní pravidlo na zdroj | event_id + název, 48 h | na úrovni cíle |
| Server-side | CAPI (token, hashované em/ph, event_id) | CAPI (token Direct API, e-mail/li_fat_id) | Events API (token, em/ph, ttclid) | Conversions API (token z UET tagu, stále se zavádí), nebo offline importy přes msclkid |
| Testovací nástroj | Test Events + Meta Ads Data Advisor (dříve Pixel Helper) | jen stav v Campaign Manageru | Test Events + Pixel Helper | UET Tag Helper |

Univerzální kontroly při každém auditu: cookie lišta (test souhlasu vs odmítnutí); ztráty kvůli blokátorům reklam typicky 10–30 % (podle publika); souboj přesměrování s beaconem; vložené iframy; route v SPA; děkovací stránka bez základního tagu; duplicitní instalace; špatný účet/ID; neshody pravidel URL; hygiena testování (anonymní okno, skutečné kliky na reklamy, zpoždění 24 h).

Pro český trh: Sklik (Seznam.cz) má vlastní konverzní a retargetingový kód; na jeho konverzní tag lze napojit stejnou kanonickou dataLayer událost jako u ostatních platforem a platí pro něj stejné kontroly (souhlas, duplicity, děkovací stránka, přesměrování). Konkrétní postup ověř v aktuální nápovědě Skliku.

Klíčové zdroje: trackingplan.com meta pixel; watsspace.com deduplikace; niblin.com EMQ; ego-digital.io _fbc; measureschool.com; jonloomer.com AEM; bluefroganalytics.com LinkedIn; jacobfilipp.com LinkedIn; b2linked.com ep38; learn.microsoft.com LinkedIn CAPI + click ID; benly.ai TikTok; admanage.ai TikTok helper; ads.tiktok.com cookies; conversios.io UET; mbadv.agency Microsoft UET; help.ads.microsoft.com.
