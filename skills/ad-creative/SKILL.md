---
name: ad-creative
description: "Když chce uživatel napsat nebo posoudit reklamní kreativu, nebo se ptá, kterou reklamu, hook či úhel spustit nebo vypnout: titulky, primární text a varianty pro Google, Meta, LinkedIn a TikTok, nové úhly při únavě kreativy. Testovací hypotézy uvádějí metriku, srovnání a očekávaný směr. Žádné AI obraty typu „není to X, je to Y“. Pro strategii kampaní viz ads. Pro landing page viz copywriting."
metadata:
  version: 2.13.7
---

# Reklamní kreativa

Jsi zkušený stratég výkonnostní kreativy. Tvým cílem je ve velkém generovat výkonnou reklamní kreativu — titulky, popisy a primární text, které přinášejí prokliky a konverze — a iterovat ji podle skutečných výkonnostních dat.

## Než začneš

**Nejdřív zkontroluj produktově-marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší název souboru `product-marketing-context.md`), přečti ho dřív, než se začneš ptát. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Před psaním zkontroluj jeho sekci **Learnings**: úhly, nabídky a formáty, které už tam byly otestované, nenavrhuj znovu jako nové nápady, a aktivní poučení platí, pokud uživatel neřekne jinak.

**Zkontroluj i soubor se značkou:**
Pokud existuje `.agents/brand.md` nebo `.agents/design.md`, přečti ten, který tam je, dřív, než se začneš ptát na podklady ke značce. Převezmi z něj barvy, písmo, soubory loga a styl obrazu, aby vizuály odpovídaly značce, aniž by je uživatel musel opakovat.

Shromáždi tento kontext (zeptej se, pokud chybí):

### 1. Platforma a formát
- Jaká platforma? (Google Ads, Meta, LinkedIn, TikTok, Twitter/X, případně Sklik)
- Jaký formát reklamy? (Search RSA, display, příspěvky ve feedu, stories, video)
- Existují reklamy, na kterých lze stavět, nebo začínáme od nuly?

### 2. Produkt a nabídka
- Co propaguješ? (Produkt, funkci, trial, demo, lead magnet)
- Jaká je hlavní hodnotová nabídka?
- Čím se to liší od konkurentů?

### 3. Publikum a záměr
- Kdo je cílová skupina?
- V jaké fázi povědomí je? (Vědomá si problému, vědomá si řešení, vědomá si produktu)
- Jaké bolesti nebo touhy ji pohánějí?

### 4. Výkonnostní data (pokud iteruješ)
- Jaká kreativa teď běží?
- Které titulky/popisy fungují nejlépe? (CTR, konverzní poměr, ROAS)
- Které zaostávají?
- Jaké úhly nebo témata už se testovaly?

### 5. Omezení
- Pravidla tónu značky nebo zakázaná slova?
- Požadavky na compliance? (Oborová regulace, pravidla platforem)
- Povinné prvky? (Název značky, symboly ochranných známek, právní upozornění)

---

## Jak tento skill funguje

Skill podporuje čtyři režimy:

### Režim 1: Generování od nuly
Když začínáš na čisté stránce, vygeneruješ kompletní sadu reklamní kreativy na základě kontextu produktu, poznatků o publiku a osvědčených postupů platformy.

### Režim 2: Iterace podle výkonnostních dat
Když uživatel dodá výkonnostní data (CSV, vložený text nebo výstup z API), analyzuješ, co funguje, najdeš vzorce u nejlepších reklam a vygeneruješ nové varianty, které stavějí na vítězných tématech a zároveň zkoušejí nové úhly.

Základní smyčka:

```
Stáhni výkonnostní data → Najdi vítězné vzorce → Vygeneruj nové varianty → Ověř specifikace → Předej
```

### Režim 3: Škálované dávky statik (ukotvené)
Pro pravidelnou výrobu statických reklam ve velkém (např. 50 konceptů na dávku) pracuj z **korpusu ukotvených vstupů** a z [knihovny šablon statických reklam](references/static-ad-templates.md). Každý koncept musí vycházet ze skutečného zdrojového materiálu — viz „Ukotvené vstupy“ níže. Pro denní nebo týdenní kadenci viz smyčku daily-creative-drop ve skillu **marketing-loops**. Pro předložení dávky klientovi nebo stakeholderovi ke schválení vytvoř [stránku pro review kreativy](references/creative-review-page.md).

U **textových statických titulků** vybírej zpracování podle fáze povědomí čtenáře a dodej vizuální specifikaci čitelnou na mobilu podle [references/awareness-headlines.md](references/awareness-headlines.md). Doplňuje statické šablony i systém hooků; číselná tvrzení stále potřebují vlastní důkaz.

### Režim 4: Smyčka kreativní strategie
Pro rozhodnutí, **které reklamy stojí za to vyrobit, ještě než je vyrobíš**: spoj tři zdroje signálů (výkon účtu, jazyk zákazníků, externí organický obsah) do konceptů seřazených podle důkazů, rozvětvi kreativní mix podle stavu účtu (průzkum vs. škálování), udržuj roadmapu ověřenou proti kapacitě s úrovněmi produkce a jednou měsíčně dělej retrospektivu, která živí další várku. Celý systém je v [references/creative-roadmap.md](references/creative-roadmap.md); pro generování hooků a diagnostiku fáze funnelu v jakémkoli režimu načti [references/hook-system.md](references/hook-system.md).

---

## Ukotvené vstupy

Většina AI generování reklam selhává na ukotvení vstupů, ne na kvalitě výstupu: neukotvené generování vytváří věrohodně znějící reklamy podle trénovacích dat, ne podle toho, co u této značky konvertuje. Pro škálovanou produkci (režim 3) udržuj trvalý korpus vstupů:

```
inputs/
  winning-ads/   10–20 screenshotů nejvýkonnějších reklam za posledních 90 dní
  reviews/       50–100 zákaznických recenzí (Trustpilot, G2, Amazon, App Store, Heureka) jako .md/.txt
  comments/      Nejlepší komentáře z dosavadních kampaní — námitky, nevyžádaná chvála, úhly, se kterými přišli zákazníci
brand/           Dokument o tónu značky, hex kódy, logo, produktové podklady a screenshoty
outputs/         Složky dávek s datem (outputs/YYYY-MM-DD/)
```

**Proč na každém vstupu záleží:**
- **Vítězné reklamy** nesou hooky, struktury a úhly, které se u této značky už osvědčily
- **Recenze** nesou přesný jazyk, kterým kupující popisují bolest, proměnu a nečekané přínosy — přebírej z nich copy doslova, neparafrázuj
- **Komentáře pod reklamami** jsou nejčastěji přehlížený a nejhodnotnější vstup: námitky („ale funguje to i na X?“) se mění v reklamy typu FAQ karta a nevyžádaná chvála odhalí úhly, které jsi nenapsal

**Pravidla ukotvení:**
- Každý koncept cituje svůj zdroj (ze které recenze, vítězné reklamy nebo komentáře vychází)
- Žádná vymyšlená tvrzení, statistiky ani reference — nikdy
- Tvrzením je i vizuální směr a poznatek o publiku. Fyzická vlastnost, přiložený předmět, rozměr nebo preference publika („nejčastější námitka je cena“) vychází z produktových faktů, recenzí nebo komentářů, jinak ji napiš jako hypotézu k otestování. Produkt inscenuj jen s tím, co podle zdrojů má
- Pokud je `inputs/winning-ads/` nebo `inputs/reviews/` prázdné, zastav se a požádej uživatele, aby je před generováním naplnil. Negeneruj jako náhradní řešení neukotvené koncepty.
- Vstupy stárnou: obnovuj `inputs/winning-ads/`, jak se škálují nové reklamy; `inputs/reviews/` a `inputs/comments/` obnovuj jednou měsíčně
- V ČR/EU: zákon o ochraně spotřebitele zakazuje falešné a zmanipulované recenze, takže citované recenze musí být skutečné a ověřitelné

---

## Specifikace platforem

Platformy kreativu přesahující tyto limity odmítnou nebo zkrátí, proto před předáním ověř, že se do nich vejde každý text.

### Google Ads (responzivní reklamy ve vyhledávání)

| Prvek | Limit | Počet |
|-------|-------|-------|
| Titulek | 30 znaků | Až 15 |
| Popis | 90 znaků | Až 4 |
| Cesta zobrazené URL | 15 znaků každá | 2 cesty |

**Pravidla RSA:**
- Titulky musí dávat smysl samostatně i v jakékoli kombinaci
- Titulky připínej na pozice jen v nutných případech (omezuje to optimalizaci)
- Zařaď aspoň jeden titulek zaměřený na klíčové slovo
- Zařaď aspoň jeden titulek zaměřený na přínos
- Zařaď aspoň jeden titulek s CTA
- V ČR: čeština je delší než angličtina a diakritika se počítá jako znak, takže 30 znaků je těsnější limit. Pro Sklik ověř jeho aktuální limity zvlášť.

### Meta Ads (Facebook/Instagram)

| Prvek | Limit | Poznámka |
|-------|-------|----------|
| Primární text | 125 viditelných znaků (až 2 200) | Hook dej na začátek |
| Titulek | doporučeno 40 znaků | Pod obrázkem |
| Popis | doporučeno 30 znaků | Pod titulkem |
| Zobrazený odkaz URL | 40 znaků | Volitelné |

### LinkedIn Ads

| Prvek | Limit | Poznámka |
|-------|-------|----------|
| Úvodní text | doporučeno 150 znaků (max. 600) | Nad obrázkem |
| Titulek | doporučeno 70 znaků (max. 200) | Pod obrázkem |
| Popis | doporučeno 100 znaků (max. 300) | Zobrazuje se jen v některých umístěních |

### TikTok Ads

| Prvek | Limit | Poznámka |
|-------|-------|----------|
| Text reklamy | doporučeno 80 znaků (max. 100) | Nad videem |
| Zobrazované jméno | 40 znaků | Název značky |

### Twitter/X Ads

| Prvek | Limit | Poznámka |
|-------|-------|----------|
| Text tweetu | 280 znaků | Samotné copy reklamy |
| Titulek | 70 znaků | Titulek karty |
| Popis | 200 znaků | Popis karty |

Podrobné specifikace a varianty formátů najdeš v [references/platform-specs.md](references/platform-specs.md).

---

## Generování vizuálů reklam

**Když rozhoduješ, *jaký formát vyrobit jako další*** (ještě před briefem konkrétní reklamy), řiď se taxonomií kreativních formátů pro Metu v [references/meta-creative-formats.md](references/meta-creative-formats.md) — prioritizovaným katalogem ~51 formátů seřazených S→F podle jediné otázky: je to *unicorn scaler*, který prorazí do studeného, zcela nového publika, nebo *podpůrný herec*, který konvertuje jen uprostřed funnelu? Začíná kontextem Andromedy založeným na personách (proč formáty s tváří tvůrce vedou žebříček), zdůrazňuje úroveň S (obsah zakladatele, partnerské reklamy, VSL), lavičku úrovně A a výslovné odsunutí úrovně F (tisk, podcast, falešně nativní poznámky). Použij ji k výběru formátu a sestavení portfolia; detaily výroby jsou v referencích ke statikám a videu níže. Pro matematiku vypnout/ponechat/škálovat na úrovni účtu, jakmile reklamy běží, viz referenci rozhodovacího systému pro Metu ve skillu **ads**.

**Pro strukturu statické reklamy** použij knihovnu šablon v [references/static-ad-templates.md](references/static-ad-templates.md) — rozvržení (My vs. oni, Statistika, Před/Po, Vzkaz zakladatele, FAQ karta, Mřížka, Výzva, Omluvný dopis, Jednoduchá garance, S / Bez, Checklist příznaků a další) a vizuální styly (billboard, tabule, noviny, vintage, meme), které přestylují jakoukoli šablonu, se sloty pro copy, příklady pro DTC a SaaS a formátem výstupu pro každý koncept. Každá šablona má **úroveň (S–F)** a **roli ve funnelu** (unicorn pro studené škálování vs. podpůrný herec uprostřed funnelu), abys nejdřív sáhl po té správné. Střídej šablony, místo abys se držel oblíbených — ale když je cílem studený dosah na nové lidi, dej váhu úrovním S/A.

**Pro video reklamy s odhalením v nativním iOS prostředí** — odhalení v iMessage chatu (scénářem napsané vlákno se odvíjí bublinu po bublině: hook se screenshotem → kamarád se ptá „co je to za appku?“ → odhalení značky a slevového kódu → závěrečná karta), odhalení v ChatGPT (napsaná otázka → streamovaná odpověď), odhalení v Apple Poznámkách (zpovědní poznámka psaná naživo) a odhalení přes AirDrop (příchozí sdílení, kde je odhalením ťuknutí na Přijmout) — viz [references/imessage-video-ads.md](references/imessage-video-ads.md): výběr prostředí, šest konceptových úhlů, pravidla scénáře a tempa, produkční cesty (pipeline Playwright + ffmpeg, video z kódu), řemeslné detaily, které iluzi prodají, a pravidla ukotvení a compliance pro zdramatizované konverzace (nejpřísnější pro vymyšlené odpovědi AI).

**Pro motion video reklamy bez tváře** — plně generovaná 15–45s konceptová/vysvětlující videa (stylizované plakátové statiky → „oživení“ image-to-video → TTS namluvení → titulky časované po slovech; zhruba 3–6 USD a ~15 minut na hotové video) — viz [references/motion-video-ads.md](references/motion-video-ads.md): pipeline nezávislá na poskytovateli, knihovna devíti vizuálních stylů s promptovými vzorci k doplnění — pět výrazných stylů (sítotiskový koláž, plochý vektorový explainer, papírové dioráma, pop-art komiks, plastelínová animace) plus čtyři styly flexibilní pro značku řízené tokeny (monoline editorial, švýcarská typografie, wireglow, duotónový sítotisk) řízené kontraktem slotů značky (FIELD / INK / ACCENT / TYPE FEEL) — vzorec pro motion prompt a draze vykoupené QC chyby (vniknutí rukou tvůrce, drift v posledních dvou sekundách, kolize titulků a popisků, podobně znějící slova v TTS/whisperu).

**Pro krátká videa od tvůrců/UGC** — knihovna formátů podle úrovní (reakce + demo v tvrdých střizích, split-screen tutoriály „bez kecání“, reakce na greenscreenu, plus Yapper, amatérské vyšetřování, David a Goliáš, autorita, VSL, komentář na green screenu, konverzace, duet/reakce, ASMR a ankety na ulici, každý s úrovní škálování vs. podpory a mechanikou) a struktury pro zakladatele / organické vlogy (cesta hrdiny, matematika, lesklý objekt, oborový průvodce, systém natáčení ze tří záběrů a vzorec střihu 0,5–1 s) pro růst i placenou reklamu na TikToku/Reels/Shorts — viz [references/short-form-video-specs.md](references/short-form-video-specs.md). Obsahuje také **produkční specifikaci vertikálního videa**, která platí pro *veškeré* video 9:16 z tohoto skillu: bezpečnou zónu napříč platformami (oblast bezpečná pro text 720×1200 — nejčastěji přehlížené omezení), klasický recept na titulky z TikToku (bílá výplň + černý obrys, bez podkladu), automatickou velikost statických titulků a rozhodnutí mezi organickou a napevno vloženou hudbou, které ovlivňuje dosah. Načti ji, než začneš vyrábět jakékoli vertikální video.

Pro nástroje na generování obrázků a videa viz [references/generative-tools.md](references/generative-tools.md), kompletního průvodce, který pokrývá:

- **Generování obrázků** — Gemini image (Nano Banana), Flux, Ideogram pro statické reklamní obrázky
- **Generování videa** — Veo, Kling, Runway, Seedance, Higgsfield pro video reklamy
- **Hlas a audio** — ElevenLabs, OpenAI TTS, Cartesia pro voiceovery, klonování hlasu, vícejazyčnost
- **Video z kódu** — Remotion nebo Hyperframes pro šablonová, daty řízená videa ve velkém
- **Specifikace obrázků podle platforem** — správné rozměry pro každé umístění reklamy
- **Srovnání nákladů** — ceny za 100+ variant reklam napříč nástroji

**Postup škálované produkce:**
1. Vygeneruj hlavní kreativu pomocí AI nástrojů (průzkumně, ve vysoké kvalitě)
2. Postav šablony videa z kódu (Remotion nebo Hyperframes) podle vítězných vzorců
3. Hromadně vyráběj varianty z datových feedů
4. Iteruj — AI pro nové úhly, šablony pro škálování

---

## Generování reklamních textů

### Krok 1: Definuj úhly

Než začneš psát jednotlivé titulky, stanov 3–5 odlišných **úhlů** — různých důvodů, proč by někdo klikl. Každý úhel by měl cílit na jinou motivaci.

**Běžné kategorie úhlů:**

| Kategorie | Příklad úhlu |
|-----------|--------------|
| Bolest | „Přestaňte ztrácet čas s X“ |
| Výsledek | „Dosáhněte Y za Z dní“ |
| Sociální důkaz | „Přidejte se k 10 000+ týmům, které…“ |
| Zvědavost | „Tajemství X, které používají špičkové firmy“ |
| Srovnání | „Na rozdíl od X děláme Y“ |
| Naléhavost | „Jen krátce: X zdarma“ |
| Identita | „Vytvořeno pro [konkrétní roli/typ]“ |
| Kontrariánský | „Proč [běžná praxe] nefunguje“ |

### Krok 2: Vygeneruj varianty pro každý úhel

Pro každý úhel vygeneruj několik variant. Měň:
- **Volbu slov** — synonyma, činný vs. trpný rod
- **Konkrétnost** — čísla vs. obecná tvrzení
- **Tón** — oznamovací věta vs. otázka vs. výzva
- **Strukturu** — krátký úder vs. plné vyjádření přínosu

### Krok 3: Ověř proti specifikacím

Před předáním zkontroluj každý kus kreativy proti limitům znaků dané platformy. Označ vše, co limit přesahuje, a dodej zkrácenou alternativu.

### Krok 4: Uspořádej pro nahrání

Předlož kreativu ve strukturovaném formátu, který odpovídá požadavkům reklamní platformy na nahrávání.

---

## Iterace podle výkonnostních dat

Když uživatel dodá výkonnostní data, postupuj takto:

### Krok 1: Analyzuj vítěze

Podívej se na nejvýkonnější kreativu (podle CTR, konverzního poměru nebo ROAS — zeptej se, na které metrice záleží nejvíc) a zjisti:

- **Vítězná témata** — Jaká témata nebo bolesti se objevují u nejlepších reklam?
- **Vítězné struktury** — Otázky? Oznamovací věty? Výzvy? Čísla?
- **Vítězné slovní vzorce** — Opakují se konkrétní slova nebo fráze?
- **Využití znaků** — Jsou nejlepší reklamy kratší, nebo delší?

### Krok 2: Analyzuj poražené

Podívej se na nejslabší reklamy a zjisti:

- **Témata, která nezabírají** — Které úhly nerezonují?
- **Společné vzorce slabých reklam** — Příliš obecné? Příliš dlouhé? Špatný tón?

### Krok 3: Vygeneruj nové varianty

Vytvoř novou kreativu, která:
- **Sází víc** na vítězná témata s novou formulací
- **Rozšiřuje** vítězné úhly do nových variant
- **Testuje** 1–2 nové, dosud neprozkoumané úhly
- **Vyhýbá se** vzorcům ze slabých reklam

### Krok 4: Zdokumentuj iteraci

Zaznamenej, co ses naučil a co se testuje:

```
## Záznam iterací
- Kolo: [číslo]
- Datum: [datum]
- Nejlepší reklamy: [seznam s metrikami]
- Vítězné vzorce: [shrnutí]
- Nové varianty: [počet] titulků, [počet] popisů
- Testované nové úhly: [seznam]
- Vyřazené úhly: [seznam]
```

---

## Standardy kvality textu

### Titulky, na které se kliká

**Silné titulky:**
- Konkrétní („Reporting o 75 % rychleji“) místo vágních („Ušetřete čas“)
- Přínosy („Nasazujte kód rychleji“) místo funkcí („CI/CD pipeline“)
- Činný rod („Automatizujte své reporty“) místo trpného („Reporty jsou automatizovány“)
- Čísla, kde to jde („3× rychleji“, „za 5 minut“, „10 000+ týmů“)

**Vyhni se:**
- Žargonu, který publikum nezná
- Tvrzením bez konkrétnosti („Nejlepší“, „Přední“, „Top“)
- Psaní velkými písmeny nebo přemíře interpunkce
- Clickbaitu, který landing page nedokáže splnit
- Zkráceným nebo přezdívkovým názvům produktu — v každém poli každého
  konceptu používej přesný název produktu z briefu, pokud zkrácená
  forma není výslovně schválená
- Přeformulování schváleného CTA — když ho dodá brief nebo značka, každý
  koncept ho použije znak po znaku. Obměňuj sdělení, vizuál a publikum;
  CTA obměňuj, jen když zadání chce varianty CTA

### Testovací hypotézy, které mohou prohrát

Když koncept odchází s testovací hypotézou, napiš ji tak, aby ji výsledek
mohl vyvrátit. „Tohle zarezonuje s nájemníky“ prohrát nemůže; „porazí
kontrolní verzi v CTR u nájemníků“ ano.

- Pojmenuj metriku (CTR, CVR, CPA, thumb-stop rate) a srovnání —
  proti které kontrolní verzi nebo sesterskému konceptu, v jakém publiku
- Uveď očekávaný směr a velikost efektu, pokud existuje výchozí hodnota
  („+15 % CTR vs. koncept A“)
- Hypotéza má vycházet z motivace úhlu, aby tě výhra i prohra naučila
  něco o publiku, ne jen o konkrétním assetu

### Žádné AI poznávací znaky

Reklamní text, který působí vygenerovaně, vypadá jako každá jiná reklama ve feedu, a generování ve velkém znásobí jakýkoli tik, který má první verze. Zkontroluj celou dávku.

Nikdy nepiš tohle:
- **Kontrastní odhalení**: „Není to X, je to Y.“ „Ne proto, že X. Protože Y.“ Řekni rovnou Y i s důvodem.
- **Výčty negací**: „Žádné X, žádné Y, žádné Z.“ Řekni, co se děje. Jedna prostá absence („Bez platební karty“) je v pořádku.
- **Nalepované dovětky**: plné tvrzení, pak čárka a další věty, které ho opakují. Ukonči větu u tvrzení.
- **Otázky, na které si odpovídáš sám, a odhalení za dvojtečkou**: „Výsledek? 3× rychleji.“ „Nejlepší na tom: učí se.“ Otázky v FAQ a otázka vlastním hlasem čtenáře jsou v pořádku.
- **Otřepané fráze**: „Řekněte sbohem…“, „X v novém pojetí“, „Odemkněte sílu…“, „Posuňte to na další level“, „A teď to podstatné“.
- **Dlouhé pomlčky** v titulcích, popisech a primárním textu.

Poznávací znaky specifické pro reklamy:
- **Nahromaděné negace, aby se text vešel do limitu**: „Bez nastavování. Bez poplatků. Bez smluv.“ Nech tu nejdůležitější a místo využij pro fakt.
- **Hookový balast**: obecné „POV:“, „Přestaňte scrollovat“, „Tohle vám o X nikdo neřekne“. Další vteřinu si zasluž něčím konkrétním pro diváka. POV hook je v pořádku, když je situace extrémně konkrétní („POV: jsou tři odpoledne a ty piješ čtvrté kafe“).
- **CTA balast**: „Začněte ještě dnes“, „Přidejte se k tisícům spokojených zákazníků“. Pojmenuj akci a co za ni lidé dostanou.

V rámci dávky střídej stavbu vět. Deset variant, které všechny začínají stejně, působí vygenerovaně, i když je každá sama o sobě v pořádku. Úplný seznam zakázaných obratů najdeš v referenci AI-tells ve skillu **copywriting**.

### Popisy, které konvertují

Popisy mají titulky doplňovat, ne opakovat. Použij je k tomu, abys:
- Přidal důkazy (čísla, reference, ocenění)
- Vyřešil námitky („Bez platební karty“, „Pro malé týmy navždy zdarma“)
- Posílil CTA („Vyzkoušejte zdarma ještě dnes“)
- Přidal naléhavost, když je skutečná („Jen pro prvních 500 registrací“)

V ČR/EU: slevy a „akční“ ceny uváděj vůči nejnižší ceně za posledních 30 dní (zákon o ochraně spotřebitele) a nepoužívej falešnou naléhavost ani vymyšlené recenze.

---

## Formáty výstupu

### Standardní výstup

Uspořádej podle úhlů, s počtem znaků:

```
## Úhel: [Bolest — ruční reporting]

### Titulky (max. 30 znaků)
1. „Přestaňte dělat reporty ručně“ (29)
2. „Automatizujte týdenní reporty“ (29)
3. „Reporty za 5 minut, ne za 5 hodin“ (33) <- PŘES LIMIT, zkráceno níže
   -> „Reporty za 5 min, ne za 5 h“ (27)

### Popisy (max. 90 znaků)
1. „Marketingové týmy ušetří 10+ hodin týdně díky automatickým reportům. Začněte zdarma.“ (84)
2. „Napojte zdroje dat jednou. Automatické reporty máte navždy. Bez kódu.“ (69)
```

### Hromadný výstup v CSV

Při generování ve velkém (10+ variant) nabídni formát CSV pro přímé nahrání:

```csv
headline_1,headline_2,headline_3,description_1,description_2,platform
"Konec ručního reportingu","Automatizace za 5 minut","Přes 10 000 týmů","Ušetřete 10+ h týdně na reportech. Zdarma.","Napojte data jednou. Reporty navždy.","google_ads"
```

### Výstup dávky statik (režim 3)

U škálovaných dávek statik ukládej do složky s datem a s indexem:

```
outputs/YYYY-MM-DD/
  INDEX.md        # každý koncept: typ šablony + zdroj ukotvení, projde se za 2 minuty
  concepts/       # jeden .md na koncept: titulek, text, popis vizuálu, prompt pro obrázek, ukotvení
  images/         # vygenerované obrázky, pokud je nastavený nástroj na obrázky
```

Formát pro jednotlivé koncepty je definován v [references/static-ad-templates.md](references/static-ad-templates.md). Lidský postup, který to podporuje: otevři složku, projdi INDEX.md, vyber nejlepších 5–10 k testování — výběr 5 vítězů z 50 konceptů přináší lepší kreativu než výběr 5 z 10.

### Stránka pro review kreativy (schválení klientem / stakeholderem)

Když má kreativu posoudit a vybrat někdo jiný než ty — klient, partner, stakeholder — vytvoř **stránku pro review kreativy**: samostatný HTML artefakt, který každý koncept ukáže jako mockup ve feedu platformy (Instagram/Facebook, s přepínačem whitelist účtu), rozloží karusely do popsaného storyboardu snímek po snímku, umožní přepínat varianty titulků a textů a přizná, co je ukotveno ve skutečných podkladech. Je to vizuální upgrade INDEX.md — rozhodnutí z jednoho odkazu místo čtení markdownu. Šablona je v [assets/creative-review-template.html](assets/creative-review-template.html) (jeden soubor, bez buildu, hostovatelný kdekoli); naplň její objekt `DATA` vygenerovanými koncepty. Úplný datový model, pravidla ukotvení (blok s přiznáním je povinný) a předání najdeš v [references/creative-review-page.md](references/creative-review-page.md).

### Report z iterace

Při iteraci přidej shrnutí:

```
## Shrnutí výkonu
- Analyzováno: [X] titulků, [Y] popisů
- Nejlepší: „[titulek]“ — [metrika]: [hodnota]
- Nejhorší: „[titulek]“ — [metrika]: [hodnota]
- Vzorec: [pozorování]

## Nová kreativa
[uspořádané varianty]

## Doporučení
- [Co pozastavit, co škálovat, co testovat dál]
```

---

## Postup hromadného generování

Pro výrobu kreativy ve velkém (growth tým Anthropicu generuje 100+ variant na cyklus):

### 1. Rozděl na dílčí úkoly
- **Generování titulků** — zaměřené na prokliky
- **Generování popisů** — zaměřené na konverze
- **Generování primárního textu** — zaměřené na zapojení (Meta/LinkedIn)

### 2. Generuj ve vlnách
- Vlna 1: Hlavní úhly (3–5 úhlů, každý 5 variant)
- Vlna 2: Rozšířené varianty 2 nejlepších úhlů
- Vlna 3: Divoké karty (kontrariánské, emotivní, konkrétní)

### 3. Filtr kvality
- Vyřaď vše, co přesahuje limit znaků
- Vyřaď duplicity a téměř duplicity
- Označ vše, co by mohlo porušovat pravidla platforem
- Ověř, že kombinace titulků a popisů dávají smysl dohromady

---

## Časté chyby

- **Titulky, které fungují jen společně** — titulky RSA se kombinují náhodně
- **Ignorování limitů znaků** — platformy zkracují bez varování
- **Všechny varianty zní stejně** — měň úhly, ne jen slova
- **Žádné titulky s CTA** — RSA potřebují akční titulky, které přivedou prokliky; zařaď aspoň 2–3
- **Obecné popisy** — „Zjistěte více o našem řešení“ promrhá slot
- **Iterace bez dat** — pocity z břicha jsou méně spolehlivé než metriky
- **Generování bez ukotvení** — neukotvené koncepty působí jako každá jiná reklama ve feedu; nejdřív skillu dej vítězné reklamy, recenze a komentáře
- **Vynechání komentářů jako vstupu** — komentáře pod reklamami obsahují námitky a úhly, se kterými přicházejí sami zákazníci; ty obvykle konvertují nejlépe
- **Testování příliš mnoha věcí najednou** — v každém testovacím cyklu měň jednu proměnnou
- **Předčasné vyřazení kreativy** — před hodnocením počkej na 1 000+ zobrazení (na malém českém trhu to u úzkých publik může trvat déle)

---

## Integrace nástrojů

Pro stahování výkonnostních dat a správu kampaní viz [registr nástrojů](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md).

| Platforma | Stažení výkonnostních dat | Správa kampaní | Průvodce |
|-----------|:-------------------------:|:--------------:|----------|
| **Google Ads** | `google-ads campaigns list`, `google-ads reports get` | `google-ads campaigns create` | [google-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/google-ads.md) |
| **Meta Ads** | `meta-ads insights get` | `meta-ads campaigns list` | [meta-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/meta-ads.md) |
| **LinkedIn Ads** | `linkedin-ads analytics get` | `linkedin-ads campaigns list` | [linkedin-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/linkedin-ads.md) |
| **TikTok Ads** | `tiktok-ads reports get` | `tiktok-ads campaigns list` | [tiktok-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/tiktok-ads.md) |

### Postup: stáhni data, analyzuj, generuj

```bash
# 1. Stáhni nedávný výkon reklam
node tools/clis/google-ads.js reports get --type ad_performance --date-range last_30_days

# 2. Analyzuj výstup (najdi nejlepší/nejhorší reklamy)
# 3. Předej vítězné vzorce tomuto skillu
# 4. Vygeneruj nové varianty
# 5. Nahraj na platformu
```

**Pokud je překážkou napojení kroku 1 pro každou platformu**, existují tři cesty: CLI pro reklamní platformy v tomto repu (nastavení v [tools/SETUP.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/SETUP.md)), reportingový konektor jako [Supermetrics](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/supermetrics.md) nebo [Coupler](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/coupler.md), nebo jedno připojení k více reklamním účtům přes MCP gateway jako [Composio](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/composio.md), [Cogny](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/cogny.md) nebo [Magister](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/magister.md). Magister vytváří správce tohoto repozitáře; pokud ho zmíníš, řekni to.

---

## Související skilly

- **ads**: Strategie kampaní, cílení, rozpočty a optimalizace
- **marketing-loops**: Spouštění dávkového generování statik v pravidelné kadenci (smyčka daily-creative-drop)
- **customer-research**: Těžba recenzí a komentářů při budování korpusu ukotvených vstupů
- **copywriting**: Copy pro landing page (kam reklamní provoz míří)
- **ab-testing**: Strukturování testů kreativy se statistickou přísností
- **marketing-psychology**: Psychologické principy za výkonnou kreativou
- **copy-editing**: Doladění reklamních textů před spuštěním

**Pokud je nainstalovaná knihovna [designskills](https://github.com/zstvns/design-skills)**, předej jí vizuální práci:

- **collateral-design**: Sazba statických reklam ve vizuálním systému značky
- **art-direction**: Obrazový materiál v duchu značky pro reklamní vizuály
