# ABM playbook (placená reklama)

Account-based marketing přes reklamy: cílení na jmenované účty na LinkedInu a Metě, zrychlování otevřené pipeline a propojování kanálů. ABM reklamy jsou motor *ovlivnění pipeline*, ne generování leadů — podle toho je měř.

## Obsah

- Kdy ABM (ano/ne)
- ABM na LinkedInu
- ABM na Metě
- Akcelerační kampaně (reklamy na otevřenou pipeline)
- Orchestrace napříč kanály
- Remarketing napříč kanály přes UTM
- Orchestrace s obchodem
- Měření ABM

## Kdy ABM (ano/ne)

Placené ABM spusť, když: seznam cílových účtů ≥ ~1 000 firem (nebo přijímáš ekonomiku 1:1/1:few), velikost obchodu ~$25K+, prodejní cyklus 60+ dní, obchod a marketing se na seznamu skutečně shodnou a (pro Metu) je k dispozici obohacení kontaktů.

Vynech ho, když: TAL pod ~500 bez obohacení, žádná first-party data, rozpočet pod ~$3K měsíčně nebo krátký transakční cyklus — standardní cílení podle ICP bude fungovat líp. Na českém trhu je mnoho segmentů pod hranicí 1 000 firem; zvaž, jestli nedává větší smysl 1:few nebo kombinace s outboundem.

## ABM na LinkedInu

Tři režimy podle velikosti seznamu:

- **1:1** — přidej firmu podle názvu; plně personalizovaná kreativa pro jeden účet.
- **1:few** — až ~10–20 účtů na kampaň, společný úhel bolesti/oboru.
- **1:many** — nahraný seznam (nebo nativní cílení), škálovaná kreativa.

**Práce se seznamy:**
- LinkedIn potřebuje k doručování **minimálně 300 spárovaných členů**; miř na 1 000+ řádků (duplikovat názvy firem pro „vycpání“ uploadu je v pořádku — při párování se deduplikují). Seznamy kontaktů se nejlépe párují ve velkém (LinkedIn doporučuje ~10K e-mailů); **seznamy firem porážejí seznamy kontaktů** pro většinu týmů — snáz se získávají, lépe se párují a méně se udržují.
- Studená ABM publika potřebují ~15K členů, aby spolehlivě doručovala.
- **Smíšené seznamy segmentuj.** Když je necháš jako jedno publikum, LinkedIn přehlcuje největší enterprise firmy v seznamu — účty zůstávaly na 15% pokrytí seznamu, protože algoritmus zaparkoval na pár velkých firmách. Rozděl je do homogenních pásem (např. enterprise / mid-market / SMB) se samostatnými kampaněmi a rozpočty.
- Cílení podle seznamu obvykle kupuje dosah výrazně levněji než nativní firmografické cílení a se silnějším zapojením rozhodovatelů.
- Pomocí reportu zapojení po firmách (Publika → klikni do seznamu) najdi nedostatečně oslovené prioritní účty a vyčleň je do vlastní kampaně.

**Stránky pro účty.** U 1:1 a 1:few posílej klik na stránku postavenou pro daný účet nebo segment, ne na obecnou homepage. Jak je postavit:
- **Personalizační vrstva na stávajícím webu** (Mutiny a podobné): mění titulky a důkazy podle navštěvující firmy.
- **CMS šablona plněná ze seznamu** (Webflow, WordPress nebo Framer CMS; Clay, Whalesync nebo API CMS vyplní jednu položku na účet).
- **Ručně kódovaná dynamická routa** čtoucí z CRM nebo tabulky.
- **AI platforma pro weby** (Ploy ◆ dokumentuje řádek z Clay, který odešle webhook spouštějící Ploybook a publikuje `/for/<company>`; ◆ označuje [Verified Partnera](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) tohoto repozitáře — jde o zveřejnění vztahu, ne doporučení).

Ať použiješ cokoli: stránky pro účty drž jako `noindex` a mimo sitemapu, používej jen veřejná nebo first-party fakta o účtu a před publikací ať vše zkontroluje člověk.

**Personalizovaná 1:1 kreativa:** název/logo cílového účtu v kreativě může zvednout CTR ~5–10× proti obecným reklamám. **Právní výjimka: nespouštěj reklamy personalizované názvem/logem firmy do Německa** — jde o právo na ochranu soukromí, ne o pravidla platformy. Ani v ČR to není bez rizika (GDPR, ochrana obchodní firmy a ochranných známek); u konkrétních jmen osob to vůbec nedělej a sporné případy konzultuj s právníkem.

**Limit frekvence:** v prioritních účtech miř na ~3 zobrazení na osobu týdně. Mechanika: vytvoř publikum zapojení firem z účtů, které za posledních 7 dní překročily ~500 zobrazení, a přidej ho jako *vyloučení* — účty se samy vystřídají, jakmile vychladnou. Práh dolaď (300 při známkách únavy, 750 pro větší tlak).

## ABM na Metě

Meta nemá nativní cílení na firmy — hra se jmenuje **přines si vlastní spárované publikum**:

- **Problém míry párování:** syrové exporty pracovních e-mailů z CRM se na Metě párují pod ~5 %. Poskytovatelé obohacení (nástroje identity graph, které převádějí pracovní identity na osobní profily — např. Primer, Metadata, ZoomInfo) zvednou párování na ~40–85 %. Postup: firmografická kritéria → párování přes identity graph → upload jako Custom Audience → cil přímo nebo použij jako seed pro 1% lookalike. V EU: obohacování a nahrávání osobních údajů do Mety potřebuje právní základ dle GDPR (oprávněný zájem s balančním testem, informování subjektů); ověř to s DPO.
- **Minimální velikosti:** publika ze seznamu účtů ~1 000 firem (optimum 5–10K); retargetingové výseky fungují až do ~100 účtů; seed pro lookalike chce 500+.
- Advantage+ je **v rozporu s přísným ABM** — neudrží se uzamčené na tvůj seznam. ABM kampaně provozuj manuálně (nebo hybridně: manuál pro seznam, Advantage+ pro širokou vrstvu).
- Rolí Mety v ABM je levné **krytí ze vzduchu a multi-threading** (oslovení nákupní komise nad rámec tvého championa), zatímco LinkedIn dělá přesnost — viz rozdělení níže.

## Akcelerační kampaně (reklamy na otevřenou pipeline)

Reklamy mířené na účty, které už jsou v pipeline, aby se obchody zrychlily, ne aby vznikly:

- Segmentuj CRM podle fáze (hodnocení / nabídka / vyjednávání), vyfiltruj obchody, které útratu ospravedlní, nahraj je jako publikum a aktualizuj týdně.
- **Použij cíl povědomí/dosahu, ne konverzí** — udržuješ dodavatele v hlavě nákupní komise, nežádáš účty v pipeline, aby si „zarezervovaly demo“, které už mají.
- Kreativa: případové studie, důkazy, vyvracení námitek — sladěné s fází. Rozpočet roste s hodnotou obchodu (větší otevřené obchody ospravedlní $100–200 denně krytí; zaseknuté obchody dostanou udržovací dávku).

## Orchestrace napříč kanály

Výchozí rozdělení pro B2B ABM: **~60 % LinkedIn / ~30 % Meta / ~10 % ostatní**. LinkedIn kupuje přesnost (správný člověk, správná firma) za CPM $40–70; Meta kupuje přítomnost a dosah na komisi za $10–25. Nejdřív LinkedIn pro validaci publika, pak rozšiř na Metu. Vícekanálové ABM soustavně a výrazně překonává jednokanálové v zapojení i konverzi — kanály se sčítají, nekonkurují si.

## Remarketing napříč kanály přes UTM

Nejlevnější kvalitní publikum, které můžeš postavit: retargetuj ověřené klikače z jedné platformy na jiné.

1. Veškerou placenou návštěvnost označuj konzistentními UTM (`utm_source=linkedin`, `utm_source=google&utm_medium=cpc`).
2. Na Metě vytvoř webové Custom Audience s pravidlem **„URL contains `utm_source=linkedin`“** (nebo `utm_source=google`).
3. Toto publikum retargetuj na Metě — kvalita publika jako na LinkedInu za CPM jako na Metě (dosah obvykle o 50–70 % levnější).

Funguje oběma směry (klikači z vyhledávání → remarketing na LinkedInu potřebuje znatelný objem hledání — vyplatí se zhruba nad $30K měsíčně útraty ve vyhledávání). Vyžaduje dost návštěvnosti ze zdrojového kanálu, aby publikum překročilo minimální velikosti. V UTM používej konzistentní token účtu/kampaně, aby atribuce přežila přeskok. Funguje to i se `utm_source=sklik`. Pamatuj, že v EU se do publik dostanou jen návštěvníci se souhlasem s marketingovými cookies.

## Orchestrace s obchodem

ABM reklamy bez follow-upu obchodu jsou útrata za billboard:

- Posílej signály zapojení z reklam do CRM (exporty zapojení firem z LinkedInu nebo konektory synchronizující zapojení po účtech) a skok zapojení ber jako spouštěč pro obchod — **oslovení do ~48 hodin** od skoku.
- Nové leady posílej do sdíleného kanálu (Slack webhook) s reakcí na kvalitu po kampaních (👍/👎) — nejlevnější smyčka zpětné vazby o kvalitě leadů, jaká existuje.
- Jednou měsíčně udělej schůzku obchodu a marketingu nad samotným seznamem: kdo reaguje, kdo je potichu, kdo uzavřel — a seznam přeřízni.
- Počítej s tím, že ~7–10 kontaktů napříč kanály před obchodním rozhovorem je u velikostí ABM obchodů normální.

## Měření ABM

ABM posuzuj podle pohybu účtů, ne podle CPL:

- **Penetrace účtů** (% oslovených ze seznamu): cíl ~40–60 %.
- **Cena za zapojený účet** (ne za klik): ~$100–300 je funkční pásmo.
- **Míra účet → příležitost:** ~10–20 %.
- **Ovlivněná pipeline:** miř na 3–5× útraty; čekej lepší míru výher a rychlost u zapojených vs. nezapojených účtů.
- **Inkrementalita:** vyřaď ~20 % seznamu z reklam a po 21+ dnech porovnej tvorbu pipeline — jediná poctivá odpověď na otázku „udělaly reklamy vůbec něco?“

---

*Původ rámce: převzato (znovu formulováno a přestrukturováno) z playbooků praktiků, zejména z ads-skills Ivana Falca. Prahy jsou výchozí body hlášené praktiky — překalibruj je na vlastních účtech.*
