# Výzkum zákazníků — průvodce zdroji

Podrobné postupy zdroj po zdroji pro získávání informací o zákaznících z online napajedel.

---

## Výzkum na Redditu

### Jak najít správné subreddity

Začni tím, že zjistíš, kde tráví čas tvůj ICP, ne kde se mluví o tvém produktu.

**Metody objevování:**
- Hledej `site:reddit.com "[job title] tools"` nebo `site:reddit.com "[problem category] software"`
- Použij [vyhledávání subredditů](https://www.reddit.com/subreddits/search) s klíčovými slovy z problémové oblasti
- Podívej se, které subreddity se ukazují ve výsledcích Googlu, když hledáš problémy ICP
- Zjisti, které subreddity zmiňují zákazníci konkurence v recenzích

**Běžné hodnotné subreddity podle kategorie:**
- B2B SaaS: r/sales, r/marketing, r/entrepreneur, r/startups, r/smallbusiness
- Vývojářské nástroje: r/programming, r/devops, r/webdev, r/cscareerquestions
- Analytika/data: r/analytics, r/dataengineering, r/BusinessIntelligence
- Marketing: r/PPC, r/SEO, r/emailmarketing, r/content_marketing
- HR/nábor: r/recruiting, r/humanresources, r/jobs
- Finance/provoz: r/accounting, r/financialplanning, r/projectmanagement

Pro český trh: r/czech, r/Czech_Republic a r/podnikani bývají menší, ale česky mluvící zákazníci tam píšou o místních problémech (účetnictví, EET/daně, dopravci, banky). Česká diskuze se ale víc odehrává ve facebookových skupinách a na oborových fórech.

### Vyhledávací operátory

```
site:reddit.com/r/[subreddit] "[keyword]"
site:reddit.com "[problem]" "recommend" OR "suggestion" OR "alternative"
site:reddit.com "[competitor name]" "vs" OR "alternative" OR "switched"
```

U českých zdrojů použij české ekvivalenty, např. `"[problém]" "doporučte" OR "zkušenosti" OR "alternativa"` nebo `"[konkurent]" "vs" OR "přechod z"`.

### Co hledat

**Typy příspěvků se silným signálem:**
- „Jaké nástroje používáte na X?“ → odhalí alternativy a slovník
- „Štve mě [konkurent], hledám alternativy“ → odhalí bolest a spouštěče přechodu
- „Jak řešíte X?“ → odhalí pracovní postup a náhradní řešení
- „Vyplatí se [tvoje kategorie]?“ → odhalí námitky a kritéria hodnocení
- Vlákna se stížnostmi na konkurenci → odhalí mezery, které můžeš zaplnit

**Co vytáhnout:**
- Přesný problém popsaný v příspěvku
- Nejvíc hodnocená řešení (co praktici skutečně doporučují?)
- Stížnosti na existující řešení v komentářích
- Použitý jazyk — poznamenej si konkrétní slova a fráze
- Vzorce hlasování — shoda vs. kontroverze

### Nástroje
- Nativní vyhledávání Redditu (omezené, ale rychlé)
- Google: `site:reddit.com [query]` (lepší výsledky)
- Pullpush.io — vyhledávání v archivovaných příspěvcích Redditu (dobré pro starší vlákna)

---

## Vytěžování G2 a recenzních webů

### Recenze vlastního produktu

Pro maximální signál čti v tomto pořadí:

1. **Tříhvězdičkové recenze** — jsou nejupřímnější. Zákazníkovi se produkt líbil natolik, aby zůstal, ale něco mu chybělo.
2. **Jednohvězdičkové recenze** — pochop způsoby selhání. Odděl problémy produktu od problémů s podporou/onboardingem.
3. **Pětihvězdičkové recenze** — vytáhni jazyk „co milují“. To jsou tvé důkazy.
4. **Čtyřhvězdičkové recenze** — často obsahují „jediné, co bych si přál…“ schované v chvále.

**Co vytáhnout:**
- K čemu podle sebe produkt *používají* (job to be done)
- Co je podle nich nejtěžší nebo nejvíc frustrující
- S čím ho srovnávají („přešel jsem z [X]“, „lepší než [Y]“)
- Signály o odvětví a roli v profilech recenzentů

### Recenze konkurence na G2

Čtyřhvězdičkové recenze konkurence jsou zlatý důl — zákazníci, kterým se produkt líbí, ale přesto mají výhrady.

**Struktura G2, kterou využiješ:**
- „Co se vám líbí nejvíc?“ → jejich silné stránky (podklady pro tvé battlecardy)
- „Co se vám nelíbí?“ → jejich slabiny (tvé příležitosti)
- „Jaké problémy řešíte?“ → job to be done

**Capterra** má podobnou strukturu. **Trustpilot** se vychyluje k B2C. Recenze na **AppSumo** jsou užitečné pro SaaS pro malé firmy/prosumery.

**Český trh:** pro e-commerce a spotřebitelské produkty jsou klíčové **Heureka** (recenze produktů i ověřené recenze obchodů, často s výčtem kladů a záporů) a **Zboží.cz**; pro lokální služby **Firmy.cz** a hodnocení na Google Maps/Mapy.com. Struktura „klady/zápory“ na Heurece se vytěžuje podobně jako „líbí/nelíbí“ na G2.

### Šablona pro vytěžování recenzí

Z čtyřhvězdičkových recenzí každého konkurenta vytáhni:

| Kategorie | Poznámky |
|----------|-------|
| Job to be done | Proč produkt používají? |
| Hlavní chvála | Co milují (a co pro tebe může být těžké dorovnat)? |
| Hlavní stížnost | Co je frustruje? |
| Kontext přechodu | Zmínili přechod z něčeho jiného? |
| Nenaplněná potřeba | „Kéž by to umělo…“ nebo „Bylo by lepší, kdyby…“ |

---

## Indie Hackers a Product Hunt

### Indie Hackers

Silný signál pro ICP typu zakladatel/tvůrce/malá firma.

**Kde hledat:**
- Příspěvky „Ask IH“: otázky na problémy, které tvůj produkt řeší
- Příspěvky o milnících: když zakladatelé popisují svůj stack, odhalí preference nástrojů a bolesti
- Komentářová vlákna u launchů produktů ve tvé kategorii

**Vyhledávání:** `site:indiehackers.com "[problem]"` nebo nativní vyhledávání IH.

### Product Hunt

**Diskuzní záložky** u konkurenčních produktů jsou výzkumný zlatý důl:
- Položené otázky = předprodejní obavy = námitky
- Komentáře = reakce prvních uživatelů = předstihové ukazatele přijetí
- Kolekce „Alternativy k X“ odhalí konkurenční prostředí tak, jak ho vidí uživatelé

---

## Hacker News

Silný signál pro technický/vývojářský ICP. Vychyluje se k tvůrcům a skeptikům.

**Hodnotná vyhledávání:**
- `site:news.ycombinator.com "[competitor or category]"`
- Vlákna „Ask HN: best tools for X“
- Příspěvky „Show HN“ konkurence — čti skeptické komentáře

**Čím se HN liší:**
- Uživatelé spíš kritizují architekturu a obchodní model
- Silné názory na cenové modely (zvlášť cokoli založeného na předplatném)
- Námitky z prvních principů, které jinde neuslyšíš

---

## Výzkum na LinkedIn

### Příspěvky a komentáře

Hledej příspěvky praktiků, kteří popisují své pracovní postupy:
- „[Role] ve [velikost firmy]“ + klíčové slovo problému
- Příběhy „Dřív jsme [starý způsob], teď [nový způsob]“
- Příspěvky s prosbou o doporučení nástroje sbírají komentáře od aktivních kupujících

### Inzeráty na pracovní pozice

Inzerát na pozici je přiznání bolesti firmy.

**Co hledat:**
- Které nástroje jsou uvedené jako „výhoda“ vs. „požadavek“? (odhalí stack a navazující nástroje)
- Jaké metriky a výsledky popis role zmiňuje?
- Čím role tráví nejvíc času? (odhalí job to be done)

**Vyhledávání:** `site:linkedin.com/jobs "[role title]" "[relevant tool or category]"`

V ČR prohledej i Jobs.cz, Prace.cz a StartupJobs — české firmy často inzerují jen tam.

---

## Komentáře na YouTube

### Jak najít videa se silným signálem

- Návody na problémy, které tvůj produkt řeší
- Souhrnná videa „Nejlepší nástroje na X v [rok]“
- Ukázky a průvodce produkty konkurence

**Co hledat v komentářích:**
- „Funguje to pro [konkrétní použití]?“ → okrajové případy a nenaplněné potřeby
- „Zkoušel jsem to, ale…“ → místa selhání
- „A co [konkurent]?“ → aktivní hodnocení
- Časové značky s otázkami → místa zmatení v pracovním postupu

---

## Výzkum na Twitteru / X

### Vyhledávací operátory

```
"[competitor]" -filter:replies min_faves:10
"[problem keyword]" "anyone know" OR "recommend" OR "alternative"
"[category] is broken" OR "frustrated with [category]"
```

### Co najít

- Stížnosti na konkurenci v reálném čase
- Praktiky, kteří diskutují o svém stacku
- Influencery/myšlenkové lídry, které tvůj ICP sleduje (užitečné pro distribuci)

---

## Výzkum blogů a fór

### Srovnávací obsah

Google: `"[competitor 1] vs [competitor 2]"` nebo `"best [category] software [year]"`

Čti komentáře pod těmito články — lidé, kteří hledají srovnávací obsah, aktivně vybírají. Jejich komentáře jsou otázky, na které by měl odpovědět tvůj prodejní proces.

### Specializované komunity

- **Komunity na Slacku**: Mnoho oborů má veřejné nebo polouveřejné skupiny na Slacku. Hledej „[industry] Slack community“.
- **Servery na Discordu**: Rostou u vývojářských a tvůrčích komunit.
- **Skupiny na Facebooku**: Stále silné pro ICP malých firem, e-commerce, agentur a koučů/konzultantů. V ČR často nejaktivnější místo oborových diskuzí (e-shopaři, marketéři, podnikatelé, rodiče).
- **Komunity na Circle/Mighty Networks**: Zjisti, zda v prostoru tvého ICP existují placené komunity.

---

## Výzkum B2C a spotřebitelských aplikací

Výzkum B2C vyžaduje jiné zdroje než B2B SaaS. Spotřebitelé se neshromažďují na LinkedIn ani na G2 — zanechávají stopy v obchodech s aplikacemi, na sociálních sítích a v komunitách kolem činnosti, které tvůj produkt slouží.

### Recenze v obchodech s aplikacemi (iOS App Store / Google Play)

Jeden z nejbohatších nefiltrovaných zdrojů pro mobilní/spotřebitelské produkty.

**Čti v tomto pořadí:**
1. **Recenze s 1–2 hvězdičkami** — způsoby selhání, nenaplněná očekávání, vrcholy frustrace
2. **Tříhvězdičkové recenze** — upřímné kompromisy a zpětná vazba typu „je to dobré, ale…“
3. **Pětihvězdičkové recenze** — co milují jejich vlastními slovy (důkazy a positioning)

**Co vytáhnout:**
- K jakému úkolu si aplikaci „najali“ („Používám to na…“)
- Moment, kdy jim přestala fungovat
- S čím ji srovnávali nebo z čeho přešli
- Emoční jazyk — „Miluju, jak…“, „Strašně mě štve, že…“

**Tip pro hledání:** Seřaď podle „Nejnovější“ kvůli čerstvému signálu, pak podle „Nejkritičtější“ kvůli tématům bolesti. V obchodech s aplikacemi si přepni zemi/jazyk na Česko, abys viděl české recenze.

### Recenze na Amazonu (u fyzických produktů nebo softwaru s přítomností na Amazonu)

Stejné pořadí priorit jako u obchodů s aplikacemi: nejdřív tříhvězdičkové recenze. V ČR analogicky Heureka, Alza a Mall.

**Analogie G2 pro spotřebitelský SaaS**: Trustpilot, Sitejabber a agregátory recenzí specifické pro produkt.

### Spotřebitelské komunity na Redditu

B2C Reddit je silně vertikální — jdi do hobby/lifestyle subredditu, ne do obecných.

**Příklady podle typu produktu:**
- Fitness aplikace: r/running, r/loseit, r/fitness, r/MyFitnessPal
- Osobní finance: r/personalfinance, r/financialindependence, r/ynab
- Produktivita/poznámky: r/productivity, r/Notion, r/ObsidianMD
- Cestování: r/travel, r/solotravel, r/digitalnomad
- Rodičovství: r/Parenting, r/beyondthebump, r/daddit

**Vzor vyhledávání:** `site:reddit.com/r/[community] "[app name OR problem]"`

### Komentáře na TikToku a Instagramu

Silný signál u spotřebitelských produktů s vizuální/lifestylovou přitažlivostí.

**Jak najít signál:**
- Hledej na TikToku „[název produktu] recenze“ nebo „vyplatí se [produkt]“
- Podívej se na 5–10 nejlepších videí; čti VŠECHNY komentáře — ne jen lajky
- Na Instagramu kontroluj označené příspěvky skutečných uživatelů (ne příspěvky značky)

**Co vytáhnout:**
- Otázky v komentářích = nenaplněné potřeby nebo nejasný positioning
- „Funguje to pro…?“ = úkoly, na které si to chtějí „najmout“
- Komentáře „přešel jsem z X“ = spouštěče přechodu
- Stížnosti na cenu, chybějící funkce nebo nesplněné sliby

### Třídění komentářového vlákna

Komentáře pod videem nebo příspěvkem jsou krátké, nevyžádané a smíšené. Roztřiď je před shlukováním, aby vtip a nákupní otázka neskončily ve stejném tématu:

| Přihrádka | Vypadá jako | Slouží pro |
|--------|-----------|-------|
| Otázky | „Funguje to s…?“ | FAQ, nejasný positioning |
| Námitky | „Na to, co to umí, moc drahé“ | Práci s námitkami, stránku s ceníkem |
| Stížnosti | „Mně to po měsíci přestalo fungovat“ | Jazyk bolesti, produktovou zpětnou vazbu |
| Zmatení | „Počkat, je to aplikace, nebo služba?“ | Srozumitelnost sdělení |
| Přání | „Kéž by to umělo X“ | Nápady na funkce a obsah |
| Nákupní záměr | „Kde se to dá koupit?“ | Signály poptávky, nabídku |
| Debata | Dvě strany se přou v odpovědích | Úhly, kde se trh neshoduje |
| Chvála | „Tohle mi ušetřilo hodiny“ | Jazyk důkazů |

Vtipy a memy ti řeknou kulturu, ne potřebu; poznamenej si je a jdi dál. Pak použij hodnocení témat z hlavního skillu (četnost a intenzita, s ponecháním přesného znění).

Dvě upozornění. Nejlajkovanější komentáře jsou ty nejsouhlasnější nebo nejvtipnější, ne nejreprezentativnější, takže čti i pod nimi. A komentující jsou publikum, ne seznam zákazníků: používej to, co říkají, souhrnně a nesbírej, kdo to řekl (v EU to je i otázka GDPR).

Hromadné stahování komentářů popisuje [průvodce ScrapeCreators](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/scrapecreators.md).

### Komentáře na YouTube (spotřebitelé)

Stejný přístup jako u B2B, ale jiné typy videí:

- „X aplikace upřímná recenze“ nebo „X aplikace po 6 měsících“
- Srovnávací videa „Nejlepší [kategorie] aplikace [rok]“
- Unboxingy nebo videa o „nastavení“ hardwaru/fyzických produktů

Komentáře pod recenzními videi jsou zvlášť cenné — píšou je lidé, kteří jsou právě ve fázi zvažování.

### Spotřebitelské komunitní platformy

- **Skupiny na Facebooku**: Stále dominantní v mnoha spotřebitelských vertikálách (rodičovství, fitness, lokální služby, koníčky)
- **Servery na Discordu**: Rostou u her, nástrojů pro tvůrce, produktivity, kryptoměn a lifestylových komunit
- **Nextdoor**: Užitečné pro lokální služby (v ČR se příliš nepoužívá; místo něj lokální facebookové skupiny)
- **Quora**: Dlouhé otázky odhalí rozhodovací úzkost a kritéria hodnocení
- **České zdroje**: diskuze na Modrý koník (rodičovství), eMimino, oborová fóra a diskuze pod články na zpravodajských webech

---

## SparkToro (informace o publiku)

SparkToro je nástroj pro behaviorální výzkum publika. Místo vytěžování jednotlivých příspěvků a komentářů agreguje data o prokliků, vyhledávání a sociálních sítích a ukazuje, co tvé publikum dělá ve velkém — co čte, sleduje, poslouchá, koho sleduje a co hledá.

### Kdy použít SparkToro vs. ruční výzkum

- **Nejdřív SparkToro**, když potřebuješ pochopit, kde tvůj ICP tráví čas, jaký obsah konzumuje a které influencery sleduje — na tyto otázky odpoví za pár sekund z agregovaných dat
- **Nejdřív ruční výzkum** (Reddit, G2, komunity), když potřebuješ surový jazyk, přesné citace, emoční kontext a „proč“ za chováním
- **Nejlépe společně**: SparkToro použij k určení podcastů, subredditů a webů, na kterých záleží, a pak tyto zdroje ručně vytěž kvůli jazyku zákazníků

### Klíčové dotazy

**Podle konkurenta:**
- „Lidé, kteří sledují @konkurent“ — odhalí sdílené afinity publika
- „Lidé, kteří navštěvují konkurent.cz“ — ukáže, co dalšího konzumují

**Podle popisu publika:**
- „Lidé, kteří často mluví o [téma]“ — najde chování publika
- „Lidé, jejichž bio obsahuje [pozice]“ — profiluje segment podle role

**Podle vlastního publika:**
- „Lidé, kteří navštěvují tvadomena.cz“ — pochop své skutečné publikum
- Porovnej s profily publik konkurence a najdi mezery

### Co vytáhnout

| Typ dat | Co ti řekne | Použij pro |
|-----------|------------------|------------|
| Nejnavštěvovanější weby | Kde tvé publikum čte | Obsahová partnerství, cíle pro hostující články |
| Nejposlouchanější podcasty | Co poslouchají | Hostování v podcastech, rozhodnutí o sponzoringu |
| Nejsledovanější kanály na YouTube | Na co se dívají | Strategii video obsahu, umístění reklam |
| Nejčastější subreddity | Kde diskutují | Účast v komunitách, cílení reklam na Redditu |
| Vyhledávaná klíčová slova | Co googlí | Plánování SEO a obsahových témat |
| Témata promptů pro AI | Na co se ptají AI nástrojů | Nové obsahové příležitosti |
| Sledované sociální účty | Kdo je ovlivňuje | Partnerství s influencery, co-marketing |
| Demografie | Kdo jsou | Tvorbu person, cílení reklam |

### Váha zdroje

Data SparkToro jsou agregovaná a anonymizovaná — ukazují vzorce, ne názory jednotlivců. Ber je jako:
- **Vysoká jistota** u behaviorálních dat (co navštěvují, koho sledují, co hledají)
- **Střední jistota** u demografických dat (uváděná samotnými uživateli, mohou být neúplná)
- **Žádná náhrada** kvalitativního výzkumu (nezachytí jazyk, emoce ani „proč“)

### Omezení

- Bezplatná verze: 5 reportů měsíčně, mělké výsledky (top 5–10)
- Žádné veřejné API — veškerý výzkum přes webové rozhraní
- Vychyluje se k angličtině a USA
- Ukazuje, co publika dělají, ne proč — kombinuj s kvalitativními zdroji

Pro české publikum budou data SparkToro často řídká nebo nereprezentativní; doplň je daty z Google Search Console, Skliku (návrhy klíčových slov) a z nástrojů na měření sociálních sítí.

Podrobnosti o nástroji a cenách najdeš v [tools/integrations/sparktoro.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/sparktoro.md).

---

## Organizace výzkumu

Napříč všemi zdroji používej jednoduchý systém štítků:

| Štítek | Význam |
|-----|---------|
| `#pain` | Problém nebo frustrace |
| `#trigger` | Událost, která vyvolala hledání |
| `#outcome` | Jak vypadá úspěch |
| `#language` | Přesné fráze, které stojí za použití v copy |
| `#alternative` | Jiné řešení, které zvažovali nebo používají |
| `#objection` | Důvod váhat nebo nekoupit |
| `#competitor` | Cokoli o konkurenčním produktu |

Veď průběžný dokument se sloupci: Zdroj | Datum | Citace | Štítky | Poznámky

Po 20–30 záznamech se začnou objevovat vzorce. Hledej citace, které se objevují ve více nesouvisejících zdrojích — to jsou tvé poznatky s nejvyšší jistotou.

---

## Spolehlivost zdrojů a hodnocení jistoty

Ne všechny zdroje mají stejnou váhu. Tento průvodce použij při přidělování úrovní jistoty.

### Váha zdrojů

| Zdroj | Síla signálu | Zkreslení, na které myslet |
|--------|----------------|--------------|
| Rozhovory se zákazníky (nevyzvané) | Velmi vysoká | Malý vzorek; výběrové zkreslení směrem k zapojeným zákazníkům |
| Win/loss rozhovory | Vysoká | Jen čerstvá paměť; časté racionalizace |
| Recenze v obchodech s aplikacemi / na G2 / Heurece | Vysoká | Vychylují se k silným názorům (láska nebo nenávist) |
| Příspěvky na Redditu / v komunitách | Středně vysoká | Vychylují se k technickým, skeptickým, hlasitým menšinám |
| Tikety na podporu | Střední | Vychylují se k problémům; mlčící většina není zastoupena |
| Dotazník (otevřené otázky) | Střední | Ovlivněné formulací otázky |
| Dotazník (výběr možností) | Nízká–střední | Artefakty nabídnutých možností |
| Doslovné odpovědi NPS | Střední | Korelují se skóre; vyvolané momentem dotazníku |
| Komentáře na YouTube/TikToku | Střední | Vychylují se k zapojeným divákům; sociální předvádění |
| Data o publiku ze SparkToro | Středně vysoká | Agregovaná behaviorální data; silná pro „co“, ne pro „proč“ |
| Inzeráty na pracovní pozice | Nízká–střední | Aspirační, nemusí odrážet současnou bolest |

### Úrovně jistoty v praxi

Při prezentaci poznatků začínej jistotou:

```
[VYSOKÁ JISTOTA] Zákazníci se cítí zahlceni ručním reportováním — objevuje se ve 12 z 20 rozhovorů,
ve 4 vláknech na Redditu a je stížností č. 1 v tříhvězdičkových recenzích na G2. Konzistentní u malých i středních firem.

[STŘEDNÍ JISTOTA] Zákazníci nás srovnávají spíš s tabulkami než s přímými konkurenty —
zmíněno v 6 rozhovorech a 3 vláknech na Redditu, ale v datech z recenzí zatím ne.

[NÍZKÁ JISTOTA] Enterprise kupující mohou mít obavy kvůli nákupnímu procesu — zmínili 2 respondenti
z firem s 500+ zaměstnanci. Před jednáním je potřeba víc signálu.
```

### Okno aktuálnosti

- **Použij jako primární zdroj**: data z posledních 12 měsíců
- **Použij opatrně**: 12–24 měsíců (produkt i trh se mohly posunout)
- **Použij jen jako základní kontext**: 2+ roky stará data

Když se téma konzistentně objevuje ve starých i nových datech, je to trvalý signál, podle kterého stojí za to jednat.
