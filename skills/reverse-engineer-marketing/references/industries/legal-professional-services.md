# Právní a odborné služby: balíček pro rozbor

Tento balíček načti, když cíl prodává odbornost po hodinách, případech nebo zakázkách: advokátní kanceláře, účetní a daňové firmy, poradenské firmy a firmy poskytující finanční poradenství. Růst je tu reputace plus příjem klientů (intake). Většina klientů přichází z doporučení, adresářů a vyhledávání konkrétního problému a pár vysoce hodnotných zakázek může udělat celý rok.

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

- Stránky oblastí praxe (`/practice-areas/`, `/services/<area>`), profily advokátů nebo partnerů a CTA „konzultace zdarma“ nebo „posouzení případu“.
- Intake a chatovací nástroje stavěné pro právní a odborné služby (Clio Grow, Lawmatics, Intaker, Ngage, Smith.ai), které najde `teardown.mjs stack <domain>`.
- Sledování hovorů na webech pro újmu na zdraví a spotřebitelské právo, které najde `teardown.mjs phones <url>`.
- Upozornění: „attorney advertising“ (advokátní reklama), „dřívější výsledky nezaručují…“ a u poradců odkazy na „Form ADV“ nebo „registered investment adviser“.
- `teardown.mjs detect <domain>` podle těchto vzorců označí právní a poradenské weby.

## Co tu pohání růst

- **Dva odlišné modely.** Firmy pro spotřebitele (újma na zdraví, rodinné, trestní a imigrační právo, řešení daňových problémů) nakupují poptávku: reklamy ve vyhledávání, TV, billboardy, generátory leadů. Firmy pro byznys (korporátní právo, audit, poradenství) budují reputaci: obsah, přednášky, žebříčky, doporučení.
- **Hodnota případu určuje rozpočet.** Jediný případ újmy na zdraví může financovat vysoké reklamní výdaje, a proto patří právní výrazy k nejdražším v placeném vyhledávání.
- **Úzkým hrdlem je příjem klientů.** Mnoho firem ztrácí případy kvůli pomalému zpětnému volání. Rychlý intake (příjem hovorů 24/7, chat, odpověď SMS) je často skutečný růstový tah.
- **Sítě doporučení jsou kanály.** Práci doporučují jiní odborníci. Sleduj partnery pro vzájemná doporučení, doporučovací služby advokátních komor a sítě sdílení leadů.
- **Žebříčky a adresáře mají váhu:** Chambers, Legal 500, Best Lawyers, Super Lawyers, Avvo pro právo; adresáře a členství v asociacích pro účetní a poradce. V ČR např. Chambers, Legal 500 a soutěž Právnická firma roku.
- **Pravidla vlastnictví rozhodují, kdo může škálovat.** Pravidlo ABA Model Rule 5.4 a většina států zakazují, aby advokátní kanceláře vlastnili neadvokáti, což omezuje externí kapitál. Alternative Business Structures v Arizoně a regulatorní sandbox v Utahu to umožňují, takže rychle rostoucí spotřebitelská firma může být subjekt s externím financováním licencovaný tam. Účetní firmy mají vlastní vlnu private equity. Než předpokládáš, že růst přišel jen z marketingu, ověř vlastnictví. V ČR také mohou advokacii vykonávat jen advokáti a společníky advokátní společnosti mohou být jen advokáti.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| Spouštění stránek oblastí praxe a lokalit | `teardown.mjs site` a `sitemap-growth` | Na jaké věci cílí a kdy expandovali; každé spuštění je tah v moves.csv |
| ★ Placené vyhledávání na problémové výrazy | Kontroly placených SERP pro „[oblast] advokát [město]“ a jména konkurentů | Kde utrácejí a zda licitují na konkurenční firmy |
| Reklamy v TV, rádiu, na billboardech a v podcastech | Jejich mediální stránky nebo stránky „známe z…“, vyhledávání podcastových reklam, příspěvky na sociálních sítích | Spotřebitelské firmy s masovou reklamou; data jsou tahy |
| Přítomnost v adresářích a žebříčcích | Avvo, Justia, FindLaw, Martindale, Chambers, Legal 500; adresáře účetních a poradců (v ČR vyhledávač advokátů ČAK, seznam Komory daňových poradců, Firmy.cz) | Kde hledají klienti a doporučující |
| Počet advokátů nebo partnerů v čase | Záznamy stránky týmu ve Wayback | Růst, přestupy z jiných firem a nové pobočky; každá vlna náboru je tah |
| ★ Stránky s výsledky případů a rozsudků | Stránky výsledků v čase přes Wayback | Čím se chlubí a jak výhry recyklují v marketingu |
| Thought leadership | Blog, upozornění pro klienty, webináře, přednášky, autorské články v oborovém tisku | Reputační motor firem pro byznys |
| Recenze | Oficiální Places API nebo ruční čtení; recenze na Avvo a v adresářích | Rychlost přibývání recenzí a styl odpovědí |
| Intake a chatovací nástroje | `teardown.mjs stack <domain>` | Zachycení mimo pracovní dobu a rychlost reakce na lead |
| ★ Podání poradců | SEC Investment Adviser Public Disclosure (Form ADV) | Spravovaná aktiva a počty klientů v čase u poradenských firem |
| Soudní a komorové záznamy | Veřejné soudní spisy (PACER pro federální soudy, zpoplatněný po stránkách) a profily na státních advokátních komorách | Objem případů a zaměření praxe; čti ručně |
| ★ Vlastnictví a licence | Seznam licencovaných ABS v Arizoně, účastníci sandboxu v Utahu, registrace firem u státních advokátních komor | Firmy s externím financováním a kdy získaly licenci; tah v moves.csv |
| Přítomnost u generátorů leadů | Leadové weby v dané oblasti praxe, sponzorované výpisy | Zda leady kupují, místo aby je generovali |

## Pohled zevnitř

- **Neotevírej falešnou věc.** Falešná žádost o konzultaci zabere čas advokáta nebo poradce a může vytvořit záznamy v kontrole střetu zájmů. Kontaktuj je jen tehdy, když má uživatel skutečnou potřebu.
- Se souhlasem a skutečnou potřebou: odešli intake formulář nebo zavolej, pak změř odezvu hovorem, SMS a e-mailem a zaznamenej vstupní otázky, rozhovor o odměně a follow-up.
- Bez skutečné potřeby použij veřejné intake stránky, úvodní zprávy chatovacích widgetů a zveřejněné ceníky.
- Nikdy nesdílej ani nevyžaduj důvěrné údaje o skutečné právní nebo finanční situaci, která není uživatelova.

## Pravidla, která omezují kopírování

- **Pravidla pro reklamu advokátů:** ABA Model Rules 7.1 až 7.3 a jejich verze v jednotlivých státech upravují zavádějící tvrzení, reference, tvrzení o specializaci, slovo „expert“ a přímé oslovování klientů. Některé státy vyžadují označení „attorney advertising“ nebo předkládání reklam komoře. Konzultuj s právníkem v každém státě.
- **Odměny za doporučení:** ABA Model Rule 7.2(b) zakazuje dávat cokoli hodnotného za doporučení, s výjimkami pro náklady na reklamu, kvalifikované doporučovací služby a některé reciproční dohody o doporučování. Pravidlo 5.4 ve většině států zakazuje dělit se o odměnu s neadvokáty. Zda služba s platbou za lead představuje doporučení, se liší podle státu, takže postup s nákupem leadů nemusí být povolený.
- **Účetnictví a daně:** pravidla AICPA a státních komor upravují reklamu a nezávislost a auditorské firmy mají další omezení. Daňoví praktici před IRS se navíc řídí Circular 230, který upravuje oslovování klientů a reklamu.
- **Finanční poradci:** SEC Marketing Rule upravuje reference, doporučení a reklamu na výkonnost u registrovaných investičních poradců. Na brokery-dealery se vztahují pravidla FINRA.
- **Pravidla platforem:** Google omezuje některé právní reklamní kategorie (reklamy na kauce jsou v USA zakázány) a v mnoha zemích vyžaduje ověření u reklam na finanční služby.
- **V ČR:** advokáty váže stavovský předpis ČAK (etický kodex), který omezuje nabízení služeb, srovnávání s jinými advokáty a zveřejňování údajů o klientech a výsledcích bez souhlasu; obdobná pravidla mají Komora daňových poradců a Komora auditorů. Investiční zprostředkovatele a poradce dozoruje ČNB. E-mailový marketing se řídí zákonem č. 480/2004 Sb.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Stránky oblastí praxe a lokalit postavené kolem konkrétních problémů | **programmatic-seo**, **site-architecture** |
| Intake 24/7 s rychlým follow-upem hovorem, SMS a chatem | **revops**, **sms** |
| Zápisy do adresářů a žebříčků | **directory-submissions** |
| Thought leadership program: upozornění, webináře, přednášky | **content-strategy**, **events**, **public-relations** |
| Program doporučujících partnerů s jinými odborníky | **co-marketing**, **referrals** |
| Sledování hovorů a atribuce hodnoty případů | **conversion-tracking**, **attribution** |
| Pokrytí FAQ a AI odpovědí na běžné právní otázky | **ai-seo** |

## Metriky, na které se ptát

- **Náklady na podepsaného klienta:** výdaje dělené klienty, kteří uzavřeli smlouvu, ne leady.
- **Konverze intake:** podíl poptávek, ze kterých se stanou konzultace, a konzultací, které skončí podpisem.
- **Rychlost reakce na lead:** minuty od poptávky do prvního kontaktu.
- **Průměrná odměna nebo hodnota případu:** podle oblasti praxe a kanálu.
- **Podíl doporučení:** práce od doporučujících partnerů vs. z marketingu.
- **Vytížení a realizace:** u firem pro byznys fakturovatelné využití kapacity a vybrané vs. vyfakturované.
- **Růst AUM:** u poradců čistá nová aktiva bez vlivu pohybu trhu.
