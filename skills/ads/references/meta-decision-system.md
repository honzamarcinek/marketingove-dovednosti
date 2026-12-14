# Rozhodovací systém pro Metu (B2B)

Kvantifikovaný mechanismus vypnout/nechat/škálovat pro reklamy na Metě. Každý práh vychází z jednoho kotevního čísla, takže rozhodování je aritmetika, ne pocit. Doplňuje strategický Meta playbook v SKILL.md (kreativa jako cílení, objem kreativ) — tento soubor je *provozní* vrstva.

## Obsah

- TCPL: kotevní proměnná
- Strop počtu reklam
- Struktura dvou kampaní (Scaling / Testing)
- Testování cílových stránek (CBO na personu, jedna sada reklam na cíl)
- Fáze 1: kontrola doručování (7. den)
- Fáze 2: hodnocení kvality (týdně)
- Kritéria povýšení
- Detekce únavy
- Pravidla výměny
- Matematika produkce kreativ
- Protokol škálování
- Týdenní rytmus
- Lead formuláře a sociální amnézie
- Přechod na Advantage+
- Partnerské reklamy (páka nového dosahu)
- Klouzavý dosah jako signál zdraví
- Benchmarky a sezónnost

## TCPL: kotevní proměnná

TCPL = **Target Cost Per Qualified Lead**, cílová cena za kvalifikovaný lead (kvalifikovaný = splňuje laťku ICP, nejen vyplněný formulář). Nastav ho jedním ze tří způsobů:

1. **Z obchodní matematiky (nejlepší):** TCPL = cílová cena za demo × míra přechodu kvalifikovaný lead → demo. ($2 000/demo × 0,28 = $560.)
2. **Z historie:** TCPL = CPL (kvalifikované) za posledních 30 dní × 0,80 — 20% zlepšení je dosažitelné samotným provozním úklidem (vypnutí reklam s nulou QL, povýšení vítězů). Jakmile máš obojí, použij přísnější hodnotu.
3. **Nový účet:** cílové CAC × míra přechodu kvalifikovaný lead → zákazník, případně zástupná hodnota podle pásma ACV; po 30 dnech nahraď metodou 2.

Každé pravidlo níže je vyjádřené v násobcích TCPL. TCPL reviduj měsíčně.

## Strop počtu reklam

Víc aktivních reklam, než dokáže rozpočet uživit = každá reklama hladoví a nic nedostane férové vyhodnocení.

**Strop = (denní rozpočet × 14) / (2 × TCPL)** — tj. během 14denního okna vyhodnocení potřebuje každá reklama útratu aspoň 2× TCPL, aby se dala posoudit.

$1 000/den při TCPL $500 → strop 14 reklam; provozuj **6–10** (vítězové + 2–3 testovací sloty). Na stropu znamená spuštění nového testu, že nejdřív něco vypneš.

## Struktura dvou kampaní (Scaling / Testing)

Provozuj dvě CBO kampaně nad **stejným publikem**:

- **Škálovací kampaň (~80 % rozpočtu)** — obsahuje jen povýšené, ověřené reklamy.
- **Testovací kampaň (~20 %)** — obsahuje nové koncepty a iterace s vlastním chráněným rozpočtem.

Proč: uvnitř jednoho CBO ověřené reklamy vždy vyhladoví nové — testy nikdy nedostanou dost útraty, aby se daly posoudit. Proč ne ABO pro testování: vynucené rovnoměrné rozdělení dál utrácí za reklamy, které Meta už odsunula. Oddělení je *ochrana rozpočtu*, ne segmentace publika.

**Validace nejdřív obrázkem:** nové koncepty spouštěj nejdřív jako statiky; video/karusel/UGC verzi vyráběj až poté, co obrázek projde kontrolami níže. Výjimka: koncepty, které jsou ze své podstaty video (reference, demo, UGC).

## Testování cílových stránek (CBO na personu, jedna sada reklam na cíl)

Doplňková struktura pro situace, kdy **největší neznámou je landing page, ne kreativa**: jedno CBO na personu; uvnitř jedna sada reklam na typ cíle — produktová stránka, listicle/advertorial, kvíz, demo stránka — se **stejnými kreativami v každé sadě**. Konstantní kreativa dělá vyhodnocení čistým: jakýkoli rozdíl v CPM nebo výkonu mezi sadami způsobuje cíl.

Proč to funguje: cílová stránka je testovací osa stejné váhy jako kreativa — prohrávající funnel může schovat vítěznou kreativu a různé persony konvertují přes různé tvary funnelu. CBO rozděluje rozpočet mezi cíle stejně jako mezi reklamy a praktici, kteří to provozují, hlásí velké rozdíly v CPM/výkonu mezi cíli plus znatelný přírůstek nového dosahu (~30 %) díky větší rozmanitosti.

Návaznost na strukturu dvou kampaní: test cílových stránek ber jako test konceptu — spusť ho v testovací kampani s chráněným rozpočtem, každou sadu posuzuj proti TCPL na obvyklých prazích útraty a pak povyš vítěznou dvojici kreativa × cíl. *Vzorec hlášený praktiky (Alexander Pauwelyn, 2026), ne mechanika zdokumentovaná platformou — ověř na datech vlastního účtu.*

## Fáze 1: kontrola doručování (7. den)

Samotné rozdělení útraty v CBO je signál — Meta tvé reklamy předem prověřuje. 7. den u každé testovací reklamy:

- **Test férového podílu:** minimální očekávaná útrata = (denní rozpočet kampaně ÷ aktivní reklamy) × 7 × 0,5. Pod tím → **vypnout** (Meta ji aktivně odsunula). Nulová útrata → vypnout okamžitě.
- **Průběžně:** pokud reklama za celou dobu utratila ≥ 1× TCPL A za posledních 7 dní v průměru méně než ~$10/den → vypnout. (Podmínka celkové útraty brání vypnutí reklam, které CBO zatím jen neprozkoumalo.)

Při iteraci reklamy vypnuté kvůli doručování měň **jen hook/vizuál/formát** — publikum se nikdy nedostalo tak daleko, aby záleželo na textu nebo CTA.

## Fáze 2: hodnocení kvality (týdně, klouzavá 14denní data)

Postupuj v pořadí; zastav se u první spuštěné akce:

1. **Datová brána:** útrata < 3× TCPL → **počkej** (málo signálu). Pokud skutečná cena za QL = cíl, útrata 3× TCPL by měla přinést ~3 kvalifikované leady; nula QL při takové útratě má pravděpodobnost ~5 % — posouzení při 3× tedy dává ~95% jistotu bez plýtvání rozpočtem (2× má 13% míru falešně negativních výsledků; 5× přeplácí za jistotu).
2. **Nula leadů z pixelu** při ≥3× TCPL → **vyměň a opusť koncept** (neiteruj mrtvý koncept).
3. **Kontrola kvality** (vrstva, kterou Meta nevidí — vyžaduje tvoje CRM):
   - Leady z pixelu, ale nula kvalifikovaných → vyměň; formát nech, změň úhel.
   - Míra kvalifikace <40 % → vyměň; reklama přitahuje špatné lidi. Přidej jazyk, který filtruje podle ICP. (Při míře QL 40 % je skutečná cena za QL 2,5× vyšší než CPL z pixelu v Ads Manageru — dvě reklamy identické v platformě se mohou ve skutečné ceně lišit o 60 % i víc.)
   - 40–60 % → sleduj ještě týden. ≥60 % → pokračuj.
4. **Kontrola ceny:** cena za QL ≤ TCPL → kandidát na vítěze. 1–1,5× TCPL → sleduj (běžný rozptyl). >1,5× TCPL → vyměň (strukturální podvýkon, ne šum).

## Kritéria povýšení (Testing → Scaling)

Povyš jen tehdy, když platí **všechno**: ≥5 kvalifikovaných leadů · míra kvalifikace ≥60 % · cena za QL ≤ TCPL · běží ≥14 dní · ≥1 QL za posledních 7 dní.

## Detekce únavy

Pásma frekvence podle typu kampaně (bezpečné / varování / kritické):

| Typ kampaně | Bezpečné | Varování | Kritické |
|---|---|---|---|
| Studené oslovení | 1,0–2,5 | 2,5–4,0 | >4,0 |
| Retargeting | 2,0–4,0 | 4,0–6,0 | >6,0 |
| ABM (malá publika) | 2,0–5,0 | 5,0–8,0 | >8,0 |

Další signály podle naléhavosti: CTR za 7 dní pokleslo o 20 %+ proti výchozí hodnotě; CPM za 2 týdny vzrostlo o 30 %+ (předstihový ukazatel — pohne se dřív než CTR); hodnocení relevance reklamy „podprůměrné“; CPA roste při stabilním cílení.

U **reklam ve škálovací kampani** použij záměrně přísnější laťku než obecná pásma — nesou ~80 % útraty, takže únava tam stojí nejvíc: varování při frekvenci 3,0–3,5 nebo ceně +20 % → začni hned 2 iterace (příprava trvá ~14 dní); výměna při >3,5, ceně +40 % nebo >1,5× TCPL po 2 týdny.

**Očekávaná životnost (B2B):** statiky 14–28 dní; krátké video a karusely 21–35; UGC/reference 28–42. Malá B2B publika rychle nabírají frekvenci — plánuj obnovu každých 14–21 dní. V ČR jsou B2B publika ještě menší, počítej spíš se spodní hranicí.

**Vyřaď (neiteruj)**, když CTR klesne o 30 %+ od maxima nebo frekvence překročí kritické pásmo daného typu kampaně výše — vyčerpaný je koncept, ne provedení.

**Rotace bez resetu učení:** nikdy neupravuj kreativu uvnitř výkonné reklamy — resetuje to fázi učení. Spouštěj nové reklamy vedle stávajících, nebo založ novou sadu reklam se stejným cílením. Pozastavení učení neresetuje; úprava ano.

## Pravidla výměny

**Nikdy nepozastavuj bez náhrady.** Měj připravené 2–3 iterace; náhrada naživo do 7 dní, u kritické únavy okamžitě. Pokud je zásobník prázdný, přesměruj rozpočet na ověřené reklamy, místo abys nechal běžet zombie. Co změnit, záleží na příčině smrti: vypnutí kvůli doručování → hook/vizuál; kvůli kvalitě → úhel a jazyk ICP; kvůli ceně → nabídka a publikum; únava → nové provedení stejného ověřeného konceptu.

## Matematika produkce kreativ

- **Průchodnost testů** ≈ (měsíční rozpočet × 0,20) ÷ (3 × TCPL) měsíčně. Vypnutí kvůli doručování uvolní rozpočet dřív, takže skutečná průchodnost bývá ~1,5–2× vyšší než základ.
- **Míra výher:** iterace vítězů ~25 %; úplně nové koncepty ~10 %; celkově ~1 ze 6. Pro N vítězů naplánuj ~6× N testů.
- **Minimální zásoba ověřených reklam** ≈ měsíční rozpočet ÷ $5 000 — každá ověřená B2B reklama absorbuje zhruba $5K měsíčně, než se unaví. **Rozpočet nemůžeš škálovat rychleji než přísun kreativ**; pokud je ověřených reklam méně než minimum, nejdřív vyřeš deficit kreativ, až pak zvyšuj rozpočet.
- **Priorita iterací** při obnově vítěze (podle dopadu): 1. hook (mění, kdo se zastaví) → 2. vizuální zpracování → 3. formát → 4. text/CTA.

## Protokol škálování

Škáluj jen tehdy, když platí vše: počet ověřených reklam splňuje minimum pro další úroveň rozpočtu; frekvence účtu <3,0; cena za QL ≤ TCPL 2+ týdny po sobě; 3+ připravené náhrady.

- **Tempo:** +20 % každých 5 dní. Nikdy +30 % a víc jedním krokem — resetuje to učení.
- **Spouštěč návratu:** cena za QL >1,5× TCPL po kroku škálování → okamžitě sniž rozpočet o 20–30 %, 2 týdny stabilizuj a pokračuj tempem +10 % týdně.
- **Náraz do zdi** (průměrná frekvence celého účtu >3,5 — mantinel *škálování* na úrovni účtu, odlišný od pásem únavy jednotlivých reklam výše): rozšiř lookalike z 1 % na 2–3 %, přidej nová seed publika, otestuj široké cílení, aktivuj cross-channel UTM publika (viz [ABM playbook](abm-playbook.md)), znovu otevři remarketing.

## Týdenní rytmus

- **Pondělí — den rozhodnutí:** stáhni klouzavá 14denní data; spusť fázi 2 na každé testovací reklamě; zkontroluj únavu u každé škálovací reklamy.
- **Středa — den spuštění:** spusť nové testy do uvolněných slotů; spusť fázi 1 na reklamách, které dosáhly 7. dne.
- **Pátek — den škálování:** proveď kroky škálování nebo návraty.
- **Měsíčně:** audit knihovny kreativ + revize TCPL.

## Lead formuláře a sociální amnézie

Problém č. 1 s kvalitou B2B leadů na Metě: bezproblémové automaticky vyplněné formuláře produkují leady, kteří si nepamatují, že konvertovali („sociální amnézie“). **Záměrné tření = vědomí = kvalita:**

- Použij typ formuláře **Vyšší záměr** (přidá krok kontroly), ne Větší objem.
- **Vyžaduj pracovní e-mail** — nevyplní se automaticky z profilu na Facebooku, což vynutí vědomý úkon. Je to nejsilnější páka kvality.
- Přidej 1–3 kvalifikační otázky s výběrem odpovědi (4+ prudce zvyšují opuštění), seřazené od nejlehčí po nejtěžší.
- Potvrzovací zpráva nastaví očekávání, co se stane dál (bojuje s amnézií ve fázi follow-upu).
- V EU: formulář musí odkazovat na zásady ochrany osobních údajů (GDPR) a souhlas s obchodními sděleními sbírej odděleně (zákon č. 480/2004 Sb.).

Lead formulář vs. landing page: LP konvertuje ≥5 % → použij LP; LP pod ~2 % → lead formulář; nabídky dema/trialu → LP; obsah/webinář → formulář.

## Přechod na Advantage+

Manuál je místo, kde se učíš; Advantage+ je místo, kde vyděláváš. Kampaň převeď na Advantage+ až poté, co máš: ověřenou nabídku, validované publikum a **~50 konverzí týdně** na optimalizační událost (laťka pro opuštění fáze učení — potřebný rozpočet ≈ cílové CPA × 50 ÷ 7 denně). Pokud 50 týdně na cílovou událost nedáš, optimalizuj na častější událost výš ve funnelu a konvertující retargetuj. Advantage+ je v rozporu s přísným ABM (nedá se uzamknout na seznam) — viz [ABM playbook](abm-playbook.md). Campaign Score sleduj orientačně (70+ zdravé, <50 = bojuješ s algoritmem), ale nikdy neobětuj kvalitu leadů kvůli skóre.

## Partnerské reklamy (páka nového dosahu)

Všechno výše optimalizuje *konverzi uvnitř publika, které už Meta pro tebe zasahuje*. Partnerské reklamy jsou způsob, jak oslovit **úplně nové**. Andromeda cílí podle **persony**, ne podle seznamů zájmů — a vlastní sledující creatora *jsou* předem sestavená persona. Reklama spuštěná jako partnerská (branded content z účtu creatora) zdědí toto seed publikum, takže algoritmus se rozšiřuje od lidí, kteří už creatorovi věří. Je to momentálně nejsilnější páka na Metě; seriózní účet bez partnerských reklam jde s nožem na máslo do přestřelky.

**Kam zapadá do rozhodovacího systému:** partnerské reklamy jsou tah pro *škálování*, ne testovací trik. Když účet narazí na zeď (frekvence >3,5, klouzavý dosah se zplošťuje — viz níže), krok „přidej nová seed publika“ v [protokolu škálování](#protokol-škálování) je z velké části právě *tohle*. Posuzuj je proti TCPL jako jakoukoli jinou reklamu, ale počítej s jiným způsobem selhání: slabá partnerská reklama má obvykle špatného *creatora*, ne špatný hook.

**Playbook partnerských reklam:**

1. **Před propagací předtestuj.** Neplať za boost příspěvku creatora naslepo. Nech jeho obsah nejdřív běžet organicky (nebo v levném testu na návštěvnost/zapojení); propaguj jen kusy, které už sbírají uložení, sdílení a dokoukání. Placená útrata zesiluje, co funguje — nezachrání plochého creatora.
2. **Vybírej podle překryvu persony, ne podle počtu sledujících.** Seed publikum pomůže jen tehdy, když sledující creatora *jsou* tvoje ICP. Creator s 15K sledujícími, jehož publikum je přesně tvůj kupec, porazí generalistu s 500K. Prověř publikum, ne marnivou metriku.
3. **Základy struktury dohody:** zajisti si **whitelisting / přístup branded-content partnera** (reklamy běží *z účtu creatora*, ne jen jako repost — právě to odemyká seed publikum) s **právy na užití** na definované období (obvykle 3–6 měsíců, s možností prodloužení) plus **práva na placenou propagaci**. Plať paušální poplatek za obsah; další střihy oceň po kusech. Vyhni se čistému podílu z tržeb u nevyzkoušených creatorů — zatím to neumíš čistě atribuovat.
4. **Doplňková taktika — objednej si od každého creatora low-fi statiky.** Když s creatorem uzavíráš partnerské video, objednej si *také* pár rychlých low-fi statik (ve stylu screenshotu, „jak by to dal do svého příběhu“). Každý creator se pak stane **mini-funnelem**: partnerské video prorazí studený nový dosah, low-fi statiky podpoří konverzi uprostřed funnelu pod stejnou důvěryhodnou tváří. Levné na přidání a znásobí to návratnost vztahu s creatorem.

V ČR musí být partnerský obsah zřetelně označen jako reklama (štítek placeného partnerství, #spolupráce/#reklama).

Doporučení na úrovni formátů — *které* formáty s creatorem v popředí spouštět (obsah zakladatele, „yapper“, autorita, amatérské vyšetřování, creator low-fi statiky atd.) — najdeš v taxonomii formátů skillu ad-creative: [meta-creative-formats.md](../../ad-creative/references/meta-creative-formats.md).

## Klouzavý dosah jako signál zdraví

Klouzavý **meziměsíční dosah** (unikátní oslovení lidé, MoM) je ukazatel nového publika účtu — to, co ti konverzní metriky neřeknou. CPL a ROAS mohou vypadat dobře, zatímco potichu recykluješ stejný zmenšující se bazén; prozradí to dosah, který se meziměsíčně zplošťuje nebo klesá, i když útrata drží.

- **Sleduj ho měsíčně** spolu s revizí TCPL. Klesající klouzavý dosah je *předstihový* ukazatel frekvenční zdi (pohne se dřív, než frekvence překročí 3,5, a dřív, než vyskočí CPM).
- **Spouštěč:** klouzavý dosah meziměsíčně klesá → **nasaď partnerské reklamy**, abys obnovil nový dosah (nová seed publika), dřív než tě k tomu donutí pásma únavy. Ber to jako mantinel stejné třídy jako frekvenční strop v [protokolu škálování](#protokol-škálování) — signál škálování na úrovni účtu, ne vyhodnocení únavy jednotlivé reklamy.

## Benchmarky a sezónnost

Rozpětí pro B2B SaaS na Metě (hlášená praktiky; překalibruj na prvních 30 dnech vlastního účtu): CTR 1,0–1,5 % (varovný signál <0,8 %); CPM $10–20 (varovný signál >$25); CPL (formulář) $20–50 (varovný signál >$75); konverzní poměr landing page 8–12 %. Sezónnost: CPM v Q1 jsou nejnižší v roce (škáluj agresivně); Q4 běží +60–80 % (zvaž snížení B2B útraty a odložení rozpočtu na leden). Benchmarky pocházejí z amerického trhu; v ČR se mohou výrazně lišit — spoléhej hlavně na vlastní data.

---

*Původ rámce: tento rozhodovací systém je převzatý (znovu formulovaný, sladěný a přestrukturovaný) z provozních systémů praktiků, zejména z ads-skills Ivana Falca. Všechny prahy jsou výchozí body — překalibruj je na vlastním účtu.*
