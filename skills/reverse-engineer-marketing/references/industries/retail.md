# Maloobchod: balíček pro rozbor

Tento balíček načti, když cíl prodává přes kamenné prodejny, samostatně nebo vedle online prodeje: řetězce, omnichannel prodejci a franšízový maloobchod. Růst tu přichází z otevírání správných prodejen, jejich zaplnění a propojení online a kamenného chování přes věrnostní program a lokální vyhledávání.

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

- Vyhledávač prodejen s mnoha místy a stránkou pro každou prodejnu (`/stores/<city>`, `/locations/<state>/<city>`).
- „Kupte online, vyzvedněte v prodejně“ (click & collect), kontrola zásob v prodejně nebo „skladem ve vaší prodejně“ na produktových stránkách.
- Věrnostní program a mobilní aplikace odkazované z webu.
- Pracovní inzeráty na vedoucí prodejen, oblastní manažery a role pro reality nebo výběr lokalit.
- U franšíz: stránka `/franchise` nebo „Staňte se franšízantem“.
- `teardown.mjs detect <domain>` označí vyhledávače prodejen a rodiny stránek poboček.

## Co tu pohání růst

- **Otevírání prodejen:** nové pobočky jsou hlavní pákou růstu, takže počet prodejen v čase je křivka růstu. Záleží na tempu, regionech a formátech (malý formát, outlet).
- **Tržby ve srovnatelných prodejnách:** růst ve stávajících prodejnách přichází z návštěvnosti a velikosti nákupu, které pohánějí akce, sortiment a věrnostní program.
- **Lokální vyhledávání:** zákazníci hledají „v okolí“. Stránky prodejen, profily Google Business a lokální zásoby rozhodují, kdo návštěvu získá. V ČR k tomu patří Firmy.cz a Mapy.com.
- **Věrnostní program a aplikace:** data z věrnostního programu pohánějí personalizované nabídky a opakované návštěvy. Instalace aplikace a registrace do věrnostního programu jsou klíčové tahy.
- **Franšízing:** růst může být prodej franšíz, takže funnel náboru franšízantů je druhý marketingový motor.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Počet prodejen v čase | Vyhledávač prodejen a jeho archivované záznamy; `teardown.mjs sitemap-growth <domain>` na stránkách poboček | Tempo otevírání a regiony. Každá dávka otevření se stává tahem |
| ★ Otevírání prodejen v pracovních inzerátech | Inzeráty na personál nových prodejen, podle města, s daty | Otevření dřív, než jsou oznámena |
| Kvalita stránek poboček | Vzorek stránek prodejen: otevírací doba, zásoby, akce, schema | Lokální SEO motor (viz **schema**) |
| Profily Google Business | Počty recenzí, hodnocení a míra odpovědí podle pobočky, přes oficiální Google Places API nebo ručně | Lokální reputace podle prodejny; nikdy nepoužívej scraper Map |
| Frekvence týdenních letáků | Stránka letáku nebo akcí a její archiv | Kalendář akcí a hloubka slev; akce se stávají tahy |
| Věrnostní program | Stránka věrnostního programu a její archivované verze | Struktura odměn a kdy se změnila |
| Pořadí a recenze aplikace | Stránky v App Store a Google Play (viz **aso**) | Jak silně tlačí aplikaci a jak je přijímána |
| Reklamy na lokální zásoby | Výsledky Google Shopping s označením „v prodejně“ | Zda přes vyhledávání tlačí vyzvednutí v prodejně |
| ★ Zavírání prodejen | Záznamy vyhledávače a tabulky FDD Item 20 | Zavírání se skrývá za čistým počtem prodejen; hrubá otevření a zavření ukazují skutečné tempo |
| ★ Retail media síť | Stránka „média“ nebo „inzerujte u nás“ určená značkám | Zda provozují retail media byznys, který financuje slevy |
| Akce a zážitky v prodejně | Stránky akcí prodejen a příspěvky na sociálních sítích | Hybatelé návštěvnosti mimo cenu |
| ★ Franšízové informační dokumenty | Franšízová stránka plus FDD ze státních franšízových databází (zveřejňuje je Kalifornie, Wisconsin, Minnesota a další) | Item 19 údaje o finanční výkonnosti (pokud jsou uvedeny), počty jednotek, otevření a zavření podle let (Item 20) a poplatky. Skutečná čísla, často i za roky zpět. (V ČR obdobná povinná dokumentace neexistuje; čísla hledej ve výročních zprávách ve veřejném rejstříku.) |
| Reality a zprávy o expanzi | Tisk, místní zprávy o nových nájmech, pracovní inzeráty v oblasti realit | Kam míří dál |

## Pohled zevnitř

Se souhlasem a pod skutečnou identitou uživatele:
- **Registrace do věrnostního programu:** přihlas se s vyhrazenou schránkou. Zaznamenej uvítací nabídku, pravidla bodů a frekvenci e-mailů a push notifikací.
- **Aplikace:** nainstaluj ji a pořiď snímky onboardingu, žádostí o oprávnění (poloha, notifikace) a první nabídky.
- **Kupte online, vyzvedněte v prodejně:** v rámci rozpočtu otestuj proces a zážitek z vyzvednutí.
- **Návštěva prodejny:** pokud uživatel nebo jeho tým prodejnu navštíví osobně, fotografuj veřejné expozice jen tam, kde to pravidla prodejny dovolují. Zaznamenej značení, QR kódy a výzvy k věrnostnímu programu u pokladny.
- Nefotografuj personál ani zákazníky a nevyptávej se personálu pod falešnou záminkou.

## Pravidla, která omezují kopírování

- **Ceny a akce:** „původní“ ceny a tvrzení o slevách se musí řídit pokyny FTC a státním právem o referenčních cenách. Než převezmeš tvrzení, konzultuj s právníkem. V ČR/EU: při oznámení slevy musí být jako původní cena uvedena nejnižší cena za posledních 30 dní (zákon o ochraně spotřebitele, směrnice Omnibus).
- **Věrnostní program a data:** státní zákony o soukromí (CCPA a CPRA v Kalifornii a další) se vztahují na data z věrnostních programů a oznámení o finančních pobídkách. Program kopíruj i s oznámeními. V EU se na data věrnostního programu vztahuje GDPR (právní základ, transparentnost profilování).
- **SMS a push notifikace z aplikace:** na marketingové SMS se vztahují pravidla TCPA. V ČR: obchodní sdělení e-mailem a SMS podle zákona č. 480/2004 Sb. (souhlas, výjimka pro stávající zákazníky, odhlášení).
- **Prodej franšíz:** pravidlo FTC Franchise Rule vyžaduje informační dokument a některé státy vyžadují registraci. Franšízový marketing konkurenta nelze převzít bez stejných informací.
- **Přístupnost:** americké soudy aplikovaly ADA na weby a aplikace maloobchodníků a žaloby kvůli přístupnosti jsou proti prodejcům běžné. Stav podle WCAG; konzultuj s právníkem. V EU platí od června 2025 Akt o přístupnosti (v ČR zákon č. 424/2023 Sb.) i pro e-shopy.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Rodina stránek prodejen a poboček | **programmatic-seo**, **schema** |
| Program lokálních recenzí pro každou pobočku | **referrals** |
| Věrnostní program a jeho e-mailové flow | **emails**, **offers** |
| Tlak na instalaci aplikace a onboarding | **aso**, **onboarding** |
| Kalendář akcí a událostí | **marketing-plan**, **events** |
| Slavnostní otevření každé prodejny | **launch**, **public-relations** |
| SMS nabídky s opt-inem v souladu s pravidly | **sms** |

## Metriky, na které se ptát

- **Růst tržeb ve srovnatelných prodejnách:** růst tržeb v prodejnách otevřených déle než rok.
- **Návštěvnost a konverze prodejny:** návštěvy na prodejnu a podíl návštěv, které nakoupí.
- **Průměrný nákup:** útrata na transakci.
- **Penetrace věrnostního programu:** podíl tržeb od členů věrnostního programu.
- **Podíl online → prodejna:** podíl online objednávek vyzvednutých v prodejně a návštěvy prodejen vyvolané online.
- **Náběh nové prodejny:** počet měsíců, než nová prodejna dosáhne cílových tržeb.
- **Akce z lokálního vyhledávání:** hovory, žádosti o navigaci a návštěvy z profilů Business podle prodejny.
