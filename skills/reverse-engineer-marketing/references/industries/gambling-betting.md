# Hazard a sázení: balíček pro rozbor

Tento balíček načti u sázkových kanceláří, online kasin, sweepstakes a sociálních kasin, daily fantasy, pokeru a loterií. Růst tu hlídá zákon: firma může růst jen tam, kde má licenci nebo kde je její model legální, takže vstupy do států a zemí jsou největšími tahy na časové ose a každá marketingová taktika podléhá pravidlům pro reklamu a zodpovědné hraní, která se často mění.

Právní status se liší podle jurisdikce a produktu a často se mění. Ber všechno v tomto balíčku jako výchozí bod, aktuální stav ověř u regulátora a než převezmeš jakoukoli taktiku, poraď se s právníkem.

## Obsah
- Jak segment poznat
- Co tu pohání růst
- Signály ke sběru
- Pohled zevnitř
- Pravidla, která omezují kopírování
- Postupy, které se obvykle dají převzít
- Metriky, na které se ptát

---

## Jak segment poznat

- Kurzy, „vsadit“, „free spiny“, „promo kód“ nebo „bonus za registraci“ jako hlavní výzva k akci, často s výběrem státu nebo kontrolou geolokace.
- Patičky o zodpovědném hraní: věkové limity (21+ nebo 18+), číslo linky pomoci, čísla licencí a názvy regulátorů.
- Nástroje pro geolokaci a ověření věku na stránce nebo v aplikaci a subdomény či cesty pro jednotlivé státy (`nj.`, `/pa/`).
- Sweepstakes a sociální kasina ukazují formulace „nákup není podmínkou“ a dvě měny (jednu na hraní, jednu směnitelnou).
- `teardown.mjs detect <domain>` označí jazyk sázkových kanceláří a kurzů, nabídky navýšení vkladu, linky pomoci při problémovém hraní a podmínky sweepstakes. Odvětví potvrď s uživatelem.

## Co tu pohání růst

- **Vstupy na trhy jsou růst.** Každá nová licence ve státě, provincii nebo zemi otevře trh naráz, obvykle s bonusovou válkou v den spuštění. Nejdřív porovnej křivku s daty vstupů.
- **Akvizice stojí na bonusech a je drahá.** Nabídky pro nové zákazníky, navýšené kurzy a navýšení vkladu pohánějí registrace, takže ekonomiku formují náklady na akvizici a zneužívání bonusů. Sleduj, jak se nabídky s dozráváním trhu zmenšují.
- **Affiliate partneři jsou hlavní kanál.** Recenzní weby, srovnávače kurzů a tipérské weby vydělávají provize za vkladatele nebo podíl na tržbách. Umístění na těchto webech se často kupuje a affiliate partneři mohou potřebovat vlastní licenci nebo registraci.
- **Udržení stojí na produktu a promoakcích.** Sázky na více událostí jednoho zápasu, živé sázení, věrnostní úrovně a personalizované promoakce udržují hráče. Hlavní pákou je cross-sell ze sázek do kasina tam, kde je kasino legální.
- **Modely sweepstakes a predikčních trhů rostly tam, kde licencované produkty legální nebyly,** a oba čelí rychle se měnícím právním sporům; několik států USA v roce 2025 sweepstakes kasina zakázalo.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Licence a data vstupů podle jurisdikce | Seznamy licencí a tiskové zprávy regulátorů států a zemí, jejich stránka „kde působíme“ a `teardown.mjs history <url>` na ní; v ČR seznam povolených provozovatelů na webu Ministerstva financí | Skutečná časová osa růstu; každý vstup se stává tahem v moves.csv |
| ★ Výkazy tržeb a objemu sázek od regulátorů | Měsíční výkazy, které mnoho státních regulátorů v USA zveřejňuje podle provozovatele | Skutečné, datované tržby, objem sázek a podíl na trhu, ne odhady |
| Historie uvítací nabídky | `teardown.mjs history <url>` a `teardown.mjs hero <url>` na promo stránkách; archivované výpisy nabídek na affiliate webech | Velikost a struktura nabídky po měsících a trzích; změny se stávají tahy |
| ★ Affiliate stopa | Srovnávače kurzů a recenzní weby, stránka jejich affiliate programu a affiliate odkazy se sledovacími parametry | Kolik akvizice jde přes affiliate partnery a které weby je řadí na první místo |
| Kampaně s promo kódy | Kódy v jejich reklamách, sponzoringu a obsahu tvůrců | Kteří partneři dostávají sledovatelné kódy, což ukazuje kanály, které měří |
| Sponzoring a partnerství | Oznámení partnerství s týmy, ligami, médii a sportovišti | Výdaje na značku podle trhu, často načasované na vstupy |
| Placené reklamy | `teardown.mjs sc-ads <name> --domain <domain>` a knihovny reklam | Kreativa, nabídky a na které trhy cílí; reklamní platformy povolují reklamy na hazard jen certifikovaným inzerentům |
| Přítomnost v obchodech s aplikacemi | Stránky obchodů podle země a poznámky o dostupnosti ve státech | Kde je aplikace se skutečnými penězi spuštěná a trendy hodnocení |
| Produktové novinky | Changelogy, poznámky k vydání aplikace, tisk | Sázky na více událostí zápasu, živé sázení, doplňky kasina a nové sporty; datované tahy |
| Funkce zodpovědného hraní | Stránky s limity vkladů, časovými pauzami a sebevyloučením | Přístup ke compliance, který kontrolují regulátoři a partneři |
| Výkazy veřejně obchodovaných firem | `teardown.mjs filings <company>` | Počty zákazníků, výdaje na promoakce a výsledky po trzích u kótovaných provozovatelů |

## Pohled zevnitř

- Jen se souhlasem uživatele, pod jeho skutečnou identitou a jen pokud je uživatel plnoletý a nachází se tam, kde je produkt legální. Kontroly geolokace mají svůj důvod; nikdy je neobcházej přes VPN ani falešnou polohu.
- Projdi registraci až k ověření identity a zastav se, pokud uživatel neschválí pokračování. Pořiď snímky podmínek nabídky, požadavků na protočení a zobrazených výzev k zodpovědnému hraní.
- Bez výslovného souhlasu a stanovené částky nevkládej peníze ani nesázej. Nikdy nečerpej bonusy přes více účtů; to je zneužívání bonusů a porušuje podmínky.
- Pokud uživatel souhlasí s odběrem, zaznamenávej 30 dní propagační e-maily, SMS a push notifikace a sleduj, jak rychle po registraci přicházejí.

## Pravidla, která omezují kopírování

- **Licence:** produkty se skutečnými penězi a jejich marketing jsou legální jen tam, kde má provozovatel licenci. Marketing na trh, kde legální nejsou, může porušit státní nebo národní právo. Poraď se s právníkem. V ČR upravuje hazard zákon č. 186/2016 Sb. o hazardních hrách a online hazard smějí nabízet jen provozovatelé s povolením Ministerstva financí.
- **Reklamní kodexy:** v USA stanovují pravidla reklamy státní regulátoři (věkové limity, tvrzení „bez rizika“, cílení na vysokoškoláky) a průmyslové standardy určuje Responsible Marketing Code asociace American Gaming Association. Ve Spojeném království platí pravidla Gambling Commission a kodexy CAP a BCAP a požadavky na protočení bonusu jsou od ledna 2026 omezeny na desetinásobek bonusu. V ČR omezuje reklamu na hazard zákon o regulaci reklamy (mimo jiné nesmí cílit na osoby mladší 18 let).
- **Nikdy necil na nezletilé ani zranitelné osoby.** Žádný marketing pro lidi pod zákonným věkem, na vysokoškolských kampusech ani pro hráče se sebevyloučením. Nekopíruj žádnou taktiku, která stojí na cílení na lidi s problémy s hazardem.
- **Reklamní platformy:** Google vyžaduje certifikaci inzerentů hazardu, Meta vyžaduje předchozí písemné povolení a obě omezují cílení podle země a státu.
- **Affiliate partneři a podmínky promoakcí:** mnoho regulátorů činí provozovatele odpovědnými za tvrzení affiliate partnerů a někteří vyžadují jejich registraci. Podmínky nabídky musí být jasné a nezavádějící.
- **Sweepstakes a sociální kasina:** právní status se liší podle státu a rychle se mění. Bez aktuální právní rady model nekopíruj.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Playbook pro vstup na každý nový trh s datovaným plánem nabídek a partnerů | **launch**, **offers** |
| Affiliate program s jasnými podmínkami v souladu s předpisy | **referrals** |
| Landing pages pro jednotlivé trhy s místními týmy a událostmi | **programmatic-seo**, **site-architecture** |
| Aktivace partnerství a sponzoringu se sledovatelnými kódy | **co-marketing**, **attribution** |
| Lifecycle promoakce navázané na sportovní kalendář | **emails**, **sms** |
| Přítomnost na srovnávačích a recenzních webech | **competitors**, **link-building** |

## Metriky, na které se ptát

- **Noví vkladatelé (FTD):** noví hráči, kteří vloží peníze, podle trhu a kanálu.
- **Náklady na akvizici zákazníka:** včetně nákladů na bonusy, nejen médií.
- **Handle a hold:** celková vsazená částka a podíl, který si provozovatel ponechá.
- **Čisté herní příjmy:** příjmy po odečtení promo kreditů.
- **Intenzita promoakcí:** výdaje na promoakce jako podíl hrubých příjmů.
- **Udržení a cross-sell:** hráči aktivní po 30 a 90 dnech a podíl těch, kteří používají více než jeden produkt.
- **Podíl affiliate partnerů na akvizici.**
