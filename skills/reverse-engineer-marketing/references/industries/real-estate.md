# Reality: balíček pro rozbor

Tento balíček načti, když je cílem realitní kancelář nebo tým makléřů, proptech firma, developer rodinných domů, správce nemovitostí nebo firma z komerčních realit. Růst tu závisí na nabídkách a leadech. Mezi kupující a makléře se staví realitní portály, takže mnoho firem bojuje o to, aby lead vlastnily dřív než portál, a skutečným motorem růstu je často počet makléřů.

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

- Vyhledávání nabídek s daty z IDX nebo MLS (`/listings`, `/homes-for-sale/<city>`, `/property/<id>`) a dodavatelé IDX (IDX Broker, iHomefinder, Showcase IDX), které najde `teardown.mjs stack <domain>`.
- Realitní CRM a leadové nástroje (Follow Up Boss, kvCORE, BoldTrail, Lofty, Sierra Interactive, Real Geeks).
- Stránky odhadu ceny „Kolik má můj dům hodnotu“, průvodce čtvrtěmi a adresáře makléřů.
- Developeři: stránky projektů, půdorysy, nabídka „k okamžitému nastěhování“ a seznamy zájemců.
- Správci nemovitostí: portály pro vlastníky a nájemníky (AppFolio, Buildium, Yardi, Entrata). Většinu z toho označí `teardown.mjs detect <domain>`.

## Co tu pohání růst

- **U realitních kanceláří jsou motorem růstu makléři.** Mnoho kanceláří roste náborem makléřů, ne generováním spotřebitelských leadů. Než začneš hodnotit spotřebitelský marketing, zkontroluj počet makléřů a náborové stránky.
- **Vyhledávání vlastní portály.** Vyhledávání nabídek ovládají Zillow, Realtor.com, Redfin a Homes.com. Nezávislí vyhrávají lokálním obsahem, stránkami čtvrtí a dlouhým chvostem dotazů, který portály nepokrývají dobře. V ČR roli hlavního portálu hraje Sreality.cz (Seznam), dále Bezrealitky a Reality.iDNES.cz.
- **Cykly pohánějí sazby a nabídka.** Objem leadů kolísá s hypotečními sazbami a nabídkou nemovitostí. Než připíšeš zásluhu nějakému tahu, zkontroluj makroekonomickou křivku.
- **Pravidla hry se v letech 2024–2025 změnila.** Po dohodě NAR zmizely z MLS nabídky odměny pro makléře kupujícího a před prohlídkou se vyžaduje písemná smlouva s kupujícím (od 17. srpna 2024). V březnu 2025 NAR ponechala Clear Cooperation, ale přidala výjimku pro nabídky s odloženým marketingem, a portály si stanovily vlastní standardy pro soukromě nabízené nemovitosti. Mnoho nedávných tahů (paušální nabídky pro kupující, sítě soukromých nabídek, funnely přes smlouvy s kupujícími) je reakcí na tyto změny. (Jde o specifika USA; český trh MLS nemá.)
- **Leady prodávajících mají větší hodnotu než leady kupujících.** Nástroje pro odhad ceny a nabídky „prodejte svůj dům“ cílí na prodávající, protože jedna nabídka vytvoří mnoho leadů kupujících.
- **Developeři a správci nemovitostí dělají marketing jako produktové firmy:** u developerů placené sociální sítě pro projekty, seznamy zájemců a pobídky; u správců získávání vlastníků a udržení nájemníků.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Počet makléřů v čase | Záznamy adresáře makléřů ve Wayback; náborové stránky kanceláře | Zda růst pochází z náboru; skoky jsou tahy v moves.csv |
| Náborové nabídky | Stránky „Přidejte se k nám“, podíly na tržbách a akciové plány, čtené ve Wayback (`teardown.mjs history <url>` zachytí změny poplatků a stropů) | Hodnotová nabídka pro makléře a kdy se změnila |
| Spouštění stránek čtvrtí a měst | `teardown.mjs site` a `sitemap-growth` | Jejich lokální SEO motor; každá vlna je tah |
| Počet a čerstvost nabídek | Jejich vlastní vyhledávací stránky a profily na portálech, čtené ručně | Signál tržního podílu a jak aktuální je jejich IDX feed |
| ★ Nástroje pro odhad ceny a prodávající | Stránky „Hodnota domu“, „okamžitá nabídka“ a výkup za hotové | Jak zachytávají leady prodávajících dřív než portál |
| Přítomnost na portálech a reklamní produkty | Profily makléřů a kanceláří na Zillow, Realtor.com, Homes.com (v ČR Sreality.cz a další portály) | Závislost na placených portálech |
| Placené sociální sítě a vyhledávání | `teardown.mjs ads` a `sc-ads` | Spouštění projektů, reklamy na nabídky, náborové reklamy |
| Video a obsah k nabídkám | YouTube kanál, prohlídky domů, přehledy trhu | Obsahové motory vedené makléři |
| Recenze | Oficiální Places API nebo ruční čtení; recenze na portálech podle makléře | Reputace podle makléře a pobočky |
| Spouštění developerských projektů | Stránky projektů a seznamy zájemců přes Wayback a `subdomains` | Načasování spuštění; každý projekt je tah |
| ★ Veřejná podání | `teardown.mjs filings <company>` u veřejně obchodovaných kanceláří, developerů a REIT | Počty makléřů, uzavřené obchody, objednávky a marketingové výdaje |
| Nástroje pro směrování leadů | `teardown.mjs stack <domain>` | Jak se leady dostávají k makléřům a jak rychle |
| ★ Programy soukromých a exkluzivních nabídek | Stránky „již brzy“, „soukromá exkluzivní nabídka“ nebo off-market, datované ve Wayback | Zda kontrolu nad nabídkami používají k náboru makléřů a získávání prodávajících; data spuštění jsou tahy |

## Pohled zevnitř

- **Nežádej o prohlídky ani odhady u nemovitostí, které nekoupíš ani neprodáš.** Makléři tráví nad každou žádostí skutečný čas a často se o provizi dělí s dalšími. Zapoj se jen tehdy, když má uživatel skutečnou potřebu.
- Se souhlasem a skutečnou potřebou: zaregistruj se ve vyhledávání nabídek, ulož si hledání a 30 dní zaznamenávej každý e-mail, SMS a hovor. Zaznamenej rychlost prvního kontaktu a jak se leady přidělují makléřům.
- Bez skutečné potřeby: použij veřejné vyhledávací stránky, první obrazovky nástroje pro odhad ceny (zastav se před zadáním skutečné adresy, která není uživatelova) a zveřejněné náborové materiály.
- Nikdy nezadávej do nástroje pro odhad ceny cizí adresu nebo osobní údaje.

## Pravidla, která omezují kopírování

- **Fair Housing Act:** reklamy nesmějí vyjadřovat preferenci nebo omezení na základě chráněných charakteristik a HUD a ministerstvo spravedlnosti to aplikovaly i na cílení a doručování reklam. Meta vede realitní reklamy jako zvláštní reklamní kategorii s omezeným cílením a Google u realitních reklam v USA a Kanadě omezuje cílení podle věku, pohlaví, rodičovského statusu, rodinného stavu a PSČ. V EU: Meta a Google uplatňují obdobná omezení pro kategorii bydlení i v Evropě; diskriminaci zakazuje i antidiskriminační zákon.
- **Pravidla MLS a IDX:** každá MLS stanoví pravidla zobrazení dat o nabídkách, uvádění zdroje a obnovy. Data o nabídkách z jiného webu kopírovat nemůžeš.
- **RESPA Section 8:** omezuje odměny za doporučení a provize mezi poskytovateli služeb při vypořádání obchodu. Společný marketing a smlouvy o marketingových službách s věřiteli a title společnostmi přitáhly pozornost CFPB. Konzultuj s právníkem.
- **Státní licenční pravidla:** většina států vyžaduje v reklamách název kanceláře a údaje o licenci a reguluje názvy týmů.
- **Smlouvy s kupujícími a odměny:** od srpna 2024 potřebují účastníci MLS před prohlídkou písemnou smlouvu s kupujícím a nabídky odměny se nesmějí objevit v MLS. Převzetí funnelu pro kupující z doby před rokem 2024 nemusí fungovat.
- **Telemarketing a SMS:** na follow-up leadů se vztahují pravidla souhlasu TCPA. Pravidlo FCC o souhlasu one-to-one bylo v lednu 2025 zrušeno, ale předchozí výslovný písemný souhlas stále platí pro marketingové hovory a SMS přes autodialer nebo s předem nahraným či umělým hlasem. Vlastní omezení přidávají pravidla do-not-call a státní zákony.
- **V ČR:** realitní zprostředkování upravuje zákon č. 39/2020 Sb. o realitním zprostředkování (živnostenské oprávnění, pojištění, písemná smlouva, povinné informace). Inzerce musí uvádět skutečnou cenu včetně poplatků a průkaz energetické náročnosti (třída PENB). Obchodní sdělení e-mailem a SMS se řídí zákonem č. 480/2004 Sb.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Rodina stránek čtvrtí a měst s lokálními daty | **programmatic-seo**, **content-strategy** |
| Nástroj pro odhad ceny pro prodávající jako lead magnet | **free-tools**, **lead-magnets** |
| Rychlé směrování leadů a follow-up sekvence | **revops**, **emails**, **sms** |
| Náborová stránka a nabídka pro makléře | **product-marketing**, **offers** |
| Videoseriál s přehledy trhu | **video**, **social** |
| Program recenzí pro každého makléře | **referrals** |
| Lokální schema na stránkách nabídek a poboček | **schema** |

## Metriky, na které se ptát

- **Počet a produktivita makléřů:** makléři a uzavřené obchody nebo objem na makléře.
- **Náklady na uzavřený obchod:** výdaje dělené uzavřenými obchody, podle kanálu.
- **Míra převodu leadu na schůzku:** podíl leadů, které se setkají s makléřem.
- **Rychlost reakce na lead:** minuty do prvního kontaktu.
- **Podíl leadů prodávajících:** leady na nabídky vs. leady kupujících.
- **U developerů:** od seznamu zájemců k obchodní schůzce a prodeje na projekt za měsíc.
- **U správců nemovitostí:** počet spravovaných jednotek, odchody vlastníků a míra prodlužování nájmů.
