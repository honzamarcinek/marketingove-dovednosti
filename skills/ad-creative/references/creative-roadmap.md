# Smyčka kreativní strategie

Generování (režimy 1–3) odpovídá na „udělej mi reklamy“. Tato reference odpovídá na otázku, která přichází dřív: **které reklamy stojí za to vyrobit, v jakém pořadí a za jakou produkční cenu** — a na retrospektivu, která z výsledků každého měsíce udělá plán na další měsíc. Je to stálá provozní smyčka kreativního stratéga, kterou obsluhuje agent a rozhoduje člověk.

```
Signály → Koncepty (seřazené podle důkazů) → Roadmapa (s úrovněmi, ověřená proti kapacitě) → Briefy → [výroba v režimech 1–3] → Měsíční retrospektiva → zpět do zásobníku
```

---

## Krok 1: Přečti tři signály

Kreativní směr vzniká syntézou tří nezávislých zdrojů signálů. Jediný zdroj klame: účet ti řekne, co fungovalo *mezi věcmi, které jsi zkusil*, zákazníci ti řeknou, proč kupují, *svými slovy*, a organický obsah ti řekne, co se publikum *rozhodne sledovat, když nikdo neplatí*.

| Signál | Co vytáhnout | Jak |
|---|---|---|
| **Výkon účtu** | Vítězové/poražení podle úhlu, hooku, formátu; metriky funnelu pro každý koncept (viz diagnostický funnel v [hook-system.md](hook-system.md)); stav únavy | CLI `google-ads` / `meta-ads` / `linkedin-ads` / `tiktok-ads` (viz Integrace nástrojů v SKILL.md) |
| **Zákazníci/značka** | Doslovný jazyk bolestí/tužeb/námitek; nečekaná použití; kdo *skutečně* kupuje vs. na koho se cílí | Korpus ukotvených vstupů (`inputs/reviews/`, `inputs/comments/`), poznámky z obchodních hovorů, témata z podpory — podle **customer-research** |
| **Externí organický obsah** | Co obor sleduje bez placení: nejlepší organický obsah, jeho hooky, formáty, slovník; reklamy konkurentů, které běží dost dlouho na to, aby se dalo předpokládat, že fungují | **scraping**, nástroje pro social listening ve skillu **social**, knihovny reklam, **competitor-profiling** |

**Kadence:** jednou měsíčně hloubková analýza (60–90 min, všechny tři zdroje, živí měsíční roadmapu) plus každý týden ~20minutové osvěžení (co se změnilo: noví vítězové/poražení, nová témata v recenzích, cokoli, co organicky vystřelilo). Výzkum nad rámec toho, co potřebuje další rozhodnutí, je zaměstnávací terapie — každá syntéza má skončit koncepty, ne poznámkami.

**Pravidlo důvěry:** každý poznatek, který agent přinese, musí nést svůj doklad — kterou recenzi, metriky které reklamy, který organický příspěvek. Poznatek bez zdroje do zásobníku nevstoupí. (Stejná pravidla ukotvení jako všude jinde v tomto skillu.)

---

## Krok 2: Proměň signály v koncepty seřazené podle důkazů

**Koncept** je jedna testovatelná kreativní hypotéza: *segment × motivace × úhel × formát*, s přiloženými důkazy. „UGC pro maminky“ není koncept; „čerství rodiče trpící nespavostí (podle 40+ recenzí zmiňujících krmení ve 3 ráno) × ‚tak tichý, že neprobudí miminko‘ × demo před/po × noční POV video“ ano.

Každý koncept seřaď podle nejsilnějšího důkazu, který ho podpírá:

| Úroveň | Důkaz | Váha |
|---|---|---|
| 1 | Tvůj vlastní účet: konvertující reklama se stejným úhlem/segmentem | Nejsilnější — iteruj a rozšiřuj |
| 2 | Doslovná slova tvých zákazníků: opakující se jazyk z recenzí/hovorů | Silná — stav na něm novou kreativu |
| 3 | Kreativa konkurence běžící 60+ dní (předpokládá se, že funguje) | Dobrá — adaptuj úhel, nikdy reklamu |
| 4 | Organické zapojení v oboru (neplacená zhlédnutí/uložení k tématu) | Střední — nejdřív levně ověř |
| 5 | Vzorec z jiného oboru (fungoval v sousední kategorii) | Slabá — do zásobníku, dokud se nepotvrdí |
| 6 | Tušení týmu bez vnějšího signálu | Nejslabší — low-fi test, nebo zahodit |

Silnější důkaz si zaslouží *prioritu* v roadmapě — dřívější místo ve várce. Úroveň produkce je samostatné rozhodnutí podle síly validace, existujících podkladů, kapacity a rizika: i koncept úrovně 2 postavený na jazyku zákazníků začíná v nízké kvalitě, dokud neukáže signál ve funnelu. Tušení nejsou zakázaná — jsou jen levná a na konci fronty.

---

## Krok 3: Rozvětvi podle stavu účtu

Správný kreativní mix závisí na tom, v jakém ze dvou stavů účet je. Diagnostikuj před tvorbou roadmapy — plán postavený pro špatný stav promrhá měsíc.

**Stav průzkumu** — nic (nebo nic nového) nefunguje:
- Jdi **do šířky, ne do hloubky**: většinou zcela nové koncepty napříč různými segmenty a úhly; iterace drž v malé menšině — iterace na poražených násobí poražené
- **Předefinuj „výhru“ podle metriky**: bez vítězů v celém funnelu je zlepšení jediné metriky (zvýšení hold rate, pokles CPC, nárůst CVR) v jakémkoli testu zásahem, za který stojí zatáhnout — viz diagnostický funnel
- Iteruj **jen na zásazích**; vše ostatní zůstává průzkumné
- Běžné kořenové příčiny, které při testování ověřit: kreativa je nudná (bezpečná, už viděná), sdělení je překomplikované, nabídka/UVP je nejasná, nebo CPM trestají příliš úzké publikum (na malém českém trhu častý problém)

**Stav škálování** — jeden nebo více konceptů ziskově konvertuje:
- Jdi **do hloubky na vítězi**, dokud je okno otevřené: várka vedená vítězem s vizuálně odlišnými variantami vítězného konceptu (stejné sdělení, nové provedení — téměř duplicity většinou kanibalizují dosah originálu a nic nového tě nenaučí, takže varianty musí vypadat znatelně jinak), plus pruh remixů (tónová/emoční nová provedení) a sondy do dílčích úhlů, které jdou *dovnitř* vítězného segmentu; poměr laď podle rozpočtu, rychlosti únavy a rychlosti produkce
- I uprostřed škálování si udrž malou alokaci na průzkum — vítězové se unaví a další vítěz je zřídka iterací toho současného
- Rychlost je v tomto stavu důležitější: okno pro škálování je konečné

---

## Krok 4: Artefakt roadmapy

Udržuj jeden živý dokument (doporučeno: `roadmap.md` vedle korpusu ukotvených vstupů) se třemi horizonty:

```
## Zásobník        — každý koncept, s úrovní důkazu + zdrojem, nic naplánovaného
## Tento kvartál   — 2–4 témata vybraná ze zásobníku (sázky), s odůvodněním „proč teď“
## Tento měsíc     — várka: koncept | úroveň důkazu | úroveň produkce | vlastník | stav
```

Každý koncept z měsíční várky dostane **úroveň produkce**:

| Úroveň | Náklady | Co to je | Použij pro |
|---|---|---|---|
| **T1 — Iterace** | Hodiny | Nový hook/popisek/ořez na existujícím assetu | Rozšiřování ověřených vítězů |
| **T2 — Remix** | Dny | Nová kreativa z existujících záběrů/podkladů/AI generování | Koncepty se slušnými důkazy nebo prvním low-fi signálem |
| **T3 — Produkce** | Týdny | Zcela nové natáčení, tvůrci, kompletní výroba | Jen úhly s důkazem z vlastního účtu nebo předchozím low-fi signálem ve funnelu (žebříček kvality v [hook-system.md](hook-system.md)) |

**Kontrola kapacity — pravidlo, které drží roadmapy poctivé:** spočítej, co tým (nebo AI pipeline) tento měsíc dokáže vyrobit *v kvalitě*, a roadmapu postav na tomto čísle. Várka 20 konceptů proti skutečné kapacitě 8 nevytvoří 20 reklam; vytvoří 20 zkompromitovaných a vyhořelý tým. Škrtej podle pořadí důkazů, dokud se várka nevejde.

Z várky vygeneruj **jeden brief na koncept** (segment, motivace + doslovný zdroj, úhel, formát, řádky matice hooků, úroveň produkce, metrika úspěchu) a každý předej k výrobě do režimů 1–3.

---

## Krok 5: Měsíční kreativní retrospektiva

Poslední krok smyčky, první vstup té další. Jeden artefakt za měsíc (doporučeno: `retros/YYYY-MM.md`):

```
## Vítězové      — koncept, čísla funnelu a PROČ (který prvek si to zasloužil)
## Poražení      — koncept, kde ve funnelu zemřel, hypotéza proč
## Výhry metrik  — poražení v celém funnelu s jednou silnou metrikou (to jsou stopy, ne prohry)
## Poučení       — poznámky na úrovni vzorců → zapsané zpět do zásobníku jako nové/upravené koncepty
## Vyřazené      — koncepty vyřazené ze zásobníku, s důvodem
## Další várka   — první draft dalšího měsíce, aktualizované pořadí důkazů
```

Pravidla retrospektivy:

- **Posuzuj koncepty, ne reklamy.** Když selžou tři provedení jednoho konceptu, je špatný koncept; když selže jedno, bylo špatné provedení.
- **Čti funnel, ne sloupec ROAS.** Diagnostický funnel řekne, *co* opravit; samotný ROAS řekne jen, *že* je něco rozbité.
- **Dost dat před verdiktem** — respektuj prahy zobrazení/útraty v Častých chybách a rozhodovací systémy skillu **ads**; čtení po dvou dnech je hod mincí.
- **Každé poučení někam dopadne**: aktualizace zásobníku, přeřazení důkazů nebo vyřazení. Retrospektiva, která v roadmapě nic nezmění, byla porada, ne retrospektiva.

Pro spouštění této smyčky podle plánu (retrospektiva 1. dne v měsíci, týdenní osvěžení v pondělí, denní dávky přes režim 3) viz kreativní smyčky ve skillu **marketing-loops**.

---

## Způsoby selhání

- **Roadmapa bez diagnózy** — várka postavená před přečtením tří signálů je seznam přání; testování bez diagnózy není strategie
- **Várky plné iterací ve stavu průzkumu** — leštění poražených, zatímco skutečný problém (úhel, nabídka, publikum) zůstává netestovaný
- **Ignorování kapacity** — plán, který tým nedokáže vyrobit v kvalitě, je plán na výrobu balastu
- **Koncepty bez důkazů předbíhají frontu** — tušení nejhlasitějšího stakeholdera se vyrábí jako natáčení T3, zatímco jazyk zákazníků úrovně 2 leží v zásobníku
- **Retrospektiva jako divadlo** — vítězové oslaveni, nic nepřeřazeno, zásobník nedotčen
- **Samolibost ve stavu škálování** — 100 % várky na variantách vítěze; když se vítěz unaví, pipeline je prázdná
