# Proč čísla nikdy nesedí

Načti tento soubor u jakékoli otázky na nesoulad („GA4 a Google Ads nesedí“, „Meta ukazuje víc než Google“) a pro nastavení očekávání na konci nastavení. Sestaveno v srpnu 2026, materiál o vratkách v září 2026. Tvrzení dodavatelů jsou označena [VENDOR].

**Získání ztrát zpět.** Server-side doručení z first-party domény loaderu získá zpět část podílu blokátorů reklam, protože mnoho blocklistů cílí na známé domény trackerů třetích stran a subdoména samotného webu mezi ně nepatří (výchozí loadery jsou na seznamech pořád blokované; viz 2.3). Posílání identity leadu (hashovaný e-mail a telefon) s každou konverzí, z prohlížeče (Enhanced Conversions pro web, advanced matching od Mety) nebo ze serveru, získá zpět velkou část podílu ITP a napříč zařízeními, protože platforma pak dokáže konverzi spárovat s přihlášeným člověkem, který klikl, i když click ID chybí. Výjimkou je odmítnutí souhlasu. Žádná metoda ho nezíská zpět a ani by neměla. Poctivé srovnání možností je v `server-side.md`.

## 0. Základní rámec: GA4 a Google Ads NIKDY nesedí – a to je normální

Nastav očekávání dřív, než začneš diagnostikovat. Důvody, proč se i dokonalé nastavení rozchází:
1. **Datum připsání**: Ads zapisuje konverze k datu kliku; GA4 k datu konverze. Konverze se do Ads zapisují až 90 dní po kliku; nedávná období v Ads zpětně rostou.
2. **Atribuční model**: Ads připisuje kredit vlastním klikům; GA4 DDA dělí napříč VŠEMI kanály. GA4 vždy přiřadí placenému vyhledávání méně konverzí.
3. **View-through / engage-through / napříč zařízeními**: Ads počítá view-through a konverze napříč zařízeními, které GA4 nevidí. Meta počítá 1denní view a (2026) engage-through.
4. **Pravidla počítání**: Každá vs Jedna (Ads), Všechny vs První (Meta), za událost vs za relaci (GA4).
5. **Modelování**: s Consent Mode provozuje Ads i GA4 každý VLASTNÍ modelovací engine.
6. **Zpoždění zpracování**: GA4 24–48 h; importy GA4→Ads +1–3 dny. Nikdy neporovnávej okna končící před méně než 3 dny.
7. **Nesoulad časových pásem/měn** posouvá hranice dnů.

**Normální vs rozbité**: rozdíl 10–30 % mezi Ads a GA4 je normální. Prošetřuj, když: rozdíl >40 %, směr se otočí, rozdíl se náhle změní, nebo jedna platforma ukazuje nulu.

## 1. Inherentní příčiny napříč platformami (nastavení očekávání)
- Účtování k datu kliku vs k datu konverze – celý rozdíl v nedávném okně u dlouhých cyklů
- Rozsah atribučního modelu – součást normálních 10–30 %
- View/engage-through + napříč zařízeními – liší se podle útraty za Display/Video/PMax
- Atribuční okna: Google Ads 1–90 dní po kliku (výchozí 30); Meta max. 7 dní po kliku / 1 den po zobrazení (po roce 2026: jen kliky na odkaz); lead z 10. dne existuje pro Google, pro Metu je neviditelný
- Nesoulad metod počítání
- **Import z GA4 + nativní tag, oba primární = až 2× dvojí započítání** (oprava: jeden degraduj na sekundární; jako primární upřednostni nativní tag – je rychlejší, podporuje EC a view-through; importy přicházejí 1–3 dny staré)
- Modelované konverze: modelování v consent mode potřebuje ~700 kliků na reklamy za 7 dní na skupinu země a domény; pod prahem žádné modelované doplnění – většina webů malých a středních firem se nikdy nekvalifikuje (na malém českém trhu to platí o to víc). Uživatelé se souhlasem konvertují 2–5× víc než průměr, takže extrapolace překoriguje.
- Prahování/kardinalita v GA4 skrývá řádky: (other), (not set); ~5–10 % ztráta v reportech [VENDOR]

## 2. Podhodnocení prostředím (měření nainstalované správně, přesto ztrácí data)

### 2.1 Cookie lišta natvrdo blokující GTM/gtag
- Symptom: prudký pokles VŠECH metrik datovaný ke spuštění CMP; vychýlený k EU.
- Mechanismus: CMP blokuje gtm.js/gtag.js do udělení souhlasu (blokování skriptů, ne Consent Mode). Každý, kdo lištu ignoruje nebo odmítne, je neviditelný.
- Ověření: anonymní okno, lišty se nedotýkej, v Network zkontroluj gtm.js/collect; přelož datum instalace CMP přes graf návštěvnosti.
- Oprava: Consent Mode v2 (tagy se načtou, při odmítnutí pingy bez cookies → modelování možné).
- Velikost: Německo/Francie v některých studiích <25 % souhlasů vs 80 %+ v USA; až ~55 % ztráta na přísných trzích EU.
- V ČR: souhlas s analytickými a reklamními cookies je podle zákona č. 127/2005 Sb. a GDPR povinný předem, takže tuto ztrátu nelze „opravit“ obejitím lišty – jen správným zapojením Consent Mode v2.

### 2.2 Chybná implementace Consent Mode v2 (tichý zabiják Google Ads)
- Symptom: konverze v Ads se zhroutí (zdokumentovaný 90% pokles přes noc), zatímco kliky/útrata pokračují.
- Mechanismus: lišta vypadá funkčně, ale nikdy nepředá ad_user_data/ad_personalization → Google konverze zahodí. Přísnější vymáhání od července 2025 je široce hlášené (nejde o formální oznámení Googlu).
- Ověření: záložka Consent v náhledu GTM; parametry gcs/gcd; diagnostika Googlu má zpoždění 48–72 h.
- Velikost: po opravě je přes modelování obnovitelných jen ~40 % ztracené atribuce.

### 2.3 Blokátory reklam / rozšíření pro soukromí / Brave
- ~29,5 % uživatelů celosvětově používá blokátory reklam (Q2 2025 GWI); USA ~32,5 %. Publika vývojářů/SaaS 40–60 %, B2B software 30–50 %, finance 25–35 %, spotřebitelský e-commerce 15–25 % [odhady VENDOR].
- Zablokování GTM kontejneru umlčí NAJEDNOU KAŽDÝ tag v něm.
- Ověření: porovnej počet leadů ve formulářovém pluginu/CRM s konverzemi v platformě.
- sGTM s výchozími loadery je na seznamech POŘÁD blokovaný – jsou potřeba vlastní loadery. Nikdy plně opravitelné.

### 2.4 Safari ITP
- First-party cookies nastavené přes JS (_ga, _gcl_aw, _fbp, _fbc) omezené na 7 dní; omezené na 24 HODIN, když vstupní URL nese známé měřicí parametry (gclid/fbclid); CNAME cloaking je detekován a omezen.
- Symptom: rostoucí „přímé“ konverze; vracející se uživatelé Safari počítaní jako noví; cykly rozhodování delší než 7 dní ztrácejí atribuci. Tvrdě zasahuje leadgen v B2B, financích a službách pro domácnost.
- Oprava: HTTP Set-Cookie z vlastního serveru je vyjmutý (až 400 dní) = argument pro server-side. Zmírnění na klientské straně: zachyť atribuci do CRM při prvním kontaktu přes skrytá pole.
- Velikost: Safari ≈ 20–30 % leadgenového provozu v USA/AU.

### 2.5 Firefox ETP / Edge Tracking Prevention
- Firefox ve standardním režimu ve výchozím stavu blokuje pixel Mety, GA ve striktním/anonymním režimu; Edge v režimu Balanced blokuje trackery nenavštívených webů. 5–10 % provozu; soustředěno na pixely třetích stran.

### 2.6 Ekosystém iOS (specifika leadgenu)
- ATT omezuje identifikátory v aplikacích (kliky v in-app prohlížeči Mety/TikToku); iCloud Private Relay maskuje IP (zhoršuje párování); Link Tracking Protection v iOS 17+ odstraňuje click ID v Mailu/Zprávách/anonymním prohlížení; in-app prohlížeč Mety + ITP zkracuje životnost _fbp/_fbc.
- Výsledek: leady z iOS jsou neúměrně často „direct/unassigned“; Meta na iOS spoléhá na modelování. Částečná oprava: CAPI/enhanced conversions s hashovaným e-mailem z formuláře.

### 2.7 Cesty napříč zařízeními
- Reklama kliknutá na jednom zařízení (obvykle telefonu), konverze dokončená na jiném (obvykle desktopu). Cookie s click ID žije na prvním zařízení, takže konvertující prohlížeč nemá co nahlásit a konverze skončí nepřipsaná.
- Nejvíc zasahuje uvážené nákupy a B2B leadgen, kde výzkum probíhá na mobilu a formuláře se vyplňují u stolu.
- Oprava: posílej s konverzí identitu (hashovaný e-mail a telefon přes Enhanced Conversions v prohlížeči nebo advanced matching od Mety, nebo server-side přes CAPI), aby ji platforma spárovala s přihlášeným uživatelem, který klikl. Google a Meta navíc provozují vlastní grafy přihlášených uživatelů napříč zařízeními, což je jeden z důvodů, proč jejich součty převyšují GA4.
- Samotným click ID neopravitelné; identitní možnosti v prohlížeči pomáhají, když se tag spustí, server-side odesílání pomáhá, když ne. Ze stránky neviditelné.

## 3. Příčiny na úrovni webu
### 3.1 Přesměrování odstraňující gclid/fbclid
- http→https, bez www→www, koncové lomítko, migrace, vanity URL, geografická přesměrování, přeskoky mezi doménami. Ads může ukazovat „Website redirects are losing click data“.
- Ověření: `curl -I "https://final-url?gclid=TEST123"` projdi řetězec; po příchodu zkontroluj _gcl_aw; manko mezi kliky v Ads a relacemi google/cpc v GA4.
- Oprava: zachovej query stringy (Apache QSA, Nginx $is_args$args), nebo směruj reklamy na finální URL. 100% ztráta na zasažených cestách.

### 3.2 Vypnuté automatické označování nebo URL přepsaná na klientské straně
- GA4 ukazuje google/organic pro placený provoz; frameworky/routery odstraňující query parametry při prvním načtení (např. Angular).

### 3.3 SPA / děkovací stránka se nikdy skutečně „nenačte“
- Virtuální route = žádné načtení stránky = spouštěče podle URL zobrazení stránky se nikdy nespustí. Také: AJAXové formuláře s inline úspěchem nikam nenavigují. Sekundárně: falešné odkazující zdroje resetují atribuci; zastaralé hodnoty v dataLayer.
- Oprava: spouštěče History Change nebo dataLayer událost pushnutá vývojářem při úspěšném odeslání. Binární: 100 % chybí u zasaženého formuláře.

### 3.4 Formuláře třetích stran/v iframu (Typeform, Calendly, HubSpot...)
- Nadřazený GTM nevidí dovnitř cross-origin iframu; události uvnitř patří doméně dodavatele; toky s přesměrováním mezi doménami resetují atribuci (self-referral).
- Oprava: postMessage callbacky dodavatele → dataLayer; vyloučení odkazujících zdrojů; nebo webhook dodavatele → server-side konverze.

### 3.5 Duplicitní konverze (nadpočítávání)
- Tag dvakrát (GTM + natvrdo vložený, plugin + ruční, dva kontejnery); obnovení/záložka/tlačítko zpět na děkovací stránce; Počítání=Každá; import z GA4 + nativní, oba primární; žádná deduplikace event_id mezi prohlížečem a serverem.
- Ověření: dvojí spuštění v náhledu GTM; obnov děkovací stránku; sesterské konverzní akce; diagnostika deduplikace v Metě.

## 4. „Konverze, ale žádné leady v e-mailu“ – a naopak
### 4.1 Konverze, ale žádné (skutečné) leady
- Odeslání formulářů boty (tag se spouští poctivě): nesmyslná jména, prázdné zprávy, identické vyhledávací dotazy s ~100% konverzním poměrem, konverzní poměry 20–30 % s nulou zpětných hovorů
- Podvody v síti Search Partners (jeden audit: polovina podezřelých konverzí z ~5 % zobrazení); nekvalitní umístění v PMax
- Nevyloučená testovací odeslání; dvojí započítání; selhání doručení e-mailu (než obviníš měření, zkontroluj VLASTNÍ seznam záznamů formulářového nástroje); mentální model view-through vs očekávání kliků
- Opravy: vypni Search Partners, reCAPTCHA/honeypot, vyloučení IP, offline import, aby bidding trénovaly jen leady kvalifikované v CRM
### 4.2 Leady v e-mailu, ale žádné konverze
- Blokátor reklam / souhlas / ITP; děkovací stránka se nikdy nenačte / iframe; gclid odstraněný (konverze přistane jako organická); lead přes neměřenou cestu (telefon, odpověď na e-mail, chat); vypršelé atribuční okno; zaznamenáno jako sekundární nebo jiná akce; zpoždění reportů

## 5. Server-side: co získá zpět a proč je DIY těžké
- Tvrzení dodavatelů [VŠE VENDOR]: často citované číslo samotné Mety pro CAPI: o 19 % více připsaných nákupů, o 13 % nižší cena za výsledek. Případovky Stape: o 46 % více nahlášených konverzí Google Ads (Square), 38% obnovení atribuce. Ber jako horní hranice.
- Mechanismy skutečného obnovení: HTTP first-party cookies s plnou životností (vs 7 dní/24 h u ITP); servírování z first-party subdomény obchází NĚKTERÉ blocklisty (výchozí loadery sGTM jsou pořád blokované); doručení server-to-server je imunní vůči blokování v prohlížeči.
- Číslo z praxe, ne benchmark: u leadgenu mimo EU bylo hlášeno podhodnocení samotné klientské strany kolem 30 % oproti databázi formulářů/CRM, horší u EU a technických publik. Místo citování tohoto čísla změř vlastní rozdíl účtu (CRM vs platforma).
- Proč je DIY sGTM těžké: produkce na GCP ≈ $90+/měs., nebo hostované od $17/měs. při ročním účtování (Stape Pro), $83/měs. při ročním účtování za Business; vlastní subdoména + DNS; přestavba každého tagu na server-side; 50–120 hodin vývoje na nastavení [VENDOR, horní odhad]; tiché rozbití („konverze zhasnou 72 h předtím, než si toho kdokoli všimne“); souhlas platí i na server-side (spouštění pro uživatele, kteří odmítli = porušení).

## 6. Tabulka velikostí

| Příčina | Směr | Velikost | Třída opravy |
|---|---|---|---|
| Datum kliku vs datum konverze | Ads dříve | celý rozdíl v nedávném okně | Inherentní |
| Rozsah atribučního modelu | GA4 níž | část z 10–30 % | Inherentní |
| View/engage-through | Ads/Meta výš | liší se podle displeje | Inherentní |
| Import z GA4 + tag, oba primární | Ads nafouknuté | až 2× | Nastavení |
| Duplicitní tagy / obnovení | Nafouknuté | případ od případu | Klientská strana |
| Natvrdo blokující lišta souhlasu | Vše dolů | až 55 % (EU) | Klientská strana (CMv2) |
| Rozbitý Consent Mode v2 | Ads se zhroutí | až 90 %; ~40 % obnovitelné | Klientská strana |
| Blokátory reklam | Vše dolů | ~30 % globálně; 40–60 % B2B/vývojáři | Server-side (částečně) |
| Safari ITP | → přímé | podíl Safari × konvertující po >7 dnech | Server-side |
| Cesty napříč zařízeními | → nepřipsané | liší se podle podílu mobilních reklam | Identitní data (identita z prohlížeče nebo server-side) |
| Firefox/Edge | Pixely dolů | 5–10 % provozu | Server-side (částečně) |
| Přesměrování odstraňující gclid | Ads → 0 | 100 % zasažené cesty | Klientská strana |
| Děkovací stránka v SPA/iframu | → 0 | binární | Klientská strana |
| Vyplnění boty/spamem | Konverze > leady | může být ~polovina | Klientská strana |
| Nesoulad oken | Meta < Google | leady s pomalým cyklem | Inherentní |

## 7. Asymetrie vratek (e-commerce)

Platformy se neshodnou, jestli vrácený nákup někdy přestane být konverzí:

- **Google Ads** podporuje úpravy konverzí. Restate mění hodnotu (částečná vratka), retract konverzi úplně odstraní. Úpravy fungují s gclid a gbraid, ne s wbraid, obecně potřebují order_id, musí proběhnout do 54 dní (do 7 dní, aby je využil bidding) a jsou jednorázové: stažená konverze se už nikdy nedá upravit.
- **GA4** má standardní událost `refund` s klíčem transaction_id.
- **Meta** žádný mechanismus pro vratky nedokumentuje, takže odeslaný Purchase zůstává započítaný.

Dva praktické důsledky. Zaprvé, obchod, který svědomitě upravuje Google a posílá vratky do GA4, bude ukazovat strukturálně vyšší ROAS v Metě než v Googlu, a to je asymetrie platforem, ne chyba měření. Zadruhé, skoro nikdo úpravy vůbec nezapojí, takže u každého obchodu s vysokou mírou vratek je ROAS na každé platformě nadsazený zhruba o míru vratek a „upravují se někde vratky?“ je auditní otázka, na kterou je obvyklá odpověď ne.

Klíčové zdroje: support.google.com/google-ads/answer/7457111 (faktory nesouladu), /10548233 (modelování souhlasu), /15629968 (přesměrování); nicelookingdata.com; seresa.io; ppcpanos.com; ppc.land vymáhání CMv2; cookieyes.com trendy souhlasu; introtrace.com statistiky blokátorů reklam; simoahava.com měření blokátorů reklam; dataunlocker.com sGTM vs blokátory; stape.io (ITP, přínosy, nesoulady) [VENDOR]; convert.com ETP/ITP; cardinalpath.com iOS17 LTP; adnanagic.com gclid; analyticsmania.com SPA; webeminence.com spamové konverze; jonloomer.com atribuce Meta 2026; clickport.io ztráta dat [VENDOR]; hallam.agency vlastní loadery.
