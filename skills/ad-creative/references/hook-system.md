# Systém hooků

První tři sekundy rozhodují, jestli zbytek reklamy vůbec existuje. Hooky jsou jednotkou placené kreativní práce s největší pákou — a právě *rozmanitost* hooků přináší přírůstkové poznání: odlišné hooky zasáhnou odlišné kapsy publika, zatímco téměř stejné začátky většinou znovu testují to, co o té samé kapse už víš. Tato reference je kompletní systém pro generování, diagnostiku a iteraci hooků — ne seznam jednořádkovek.

Použij ji při generování v režimu 1/3 (hooky pro nové koncepty), při iteraci v režimu 2 (diagnostika, proč reklama zaostává) a ve smyčce kreativní strategie v [creative-roadmap.md](creative-roadmap.md).

---

## Hook jsou tři složky, ne jeden řádek

Ve videu je hook současnou kombinací:

| Složka | Co to je | Úkol |
|---|---|---|
| **Vizuální akce** | Co se doslova děje na obrazovce v sekundách 0–3 | Zastavit palec |
| **Mluvená replika** | První slova voiceoveru nebo dialogu | Otevřít smyčku zvědavosti |
| **Text titulku** | Hlavička/overlay text na obrazovce | Ukotvit tvrzení pro diváky bez zvuku |

**Pravidlo bez duplikace:** tři složky se musí doplňovat, nikdy opakovat. Když voiceover říká „Přestala jsem platit 2 000 Kč měsíčně za posilovnu“ a titulek zní „Přestala jsem platit 2 000 Kč měsíčně“ nad statickou mluvící hlavou, dva ze tří slotů jsou promrhané. Silné hooky si práci dělí — vizuál ukáže e-mail o zrušení, voiceover řekne repliku, titulek pojmenuje alternativu. Při psaní hooků piš výslovně všechny tři sloupce; specifikace hooku s jedním vyplněným sloupcem je třetina hooku.

Statické reklamy to zhušťují na dvě složky (vizuál + titulek) — platí stejné pravidlo: titulek nesmí popisovat obrázek.

---

## Generovací pipeline

Pracuj shora dolů; hooky napsané bez předchozích kroků zní jako reklamy všech ostatních.

```
Segment → Motivace → Formát → Hook (tři složky)
```

1. **Segment** — kterého konkrétního kupujícího tento hook oslovuje. Ne celý ICP: výsek se společnou situací (z korpusu ukotvených vstupů: recenze, komentáře, jazyk z obchodních hovorů). Čím užší segment, tím ostřejší hook.
2. **Motivace** — jediná bolest, touha nebo námitka, která tento segment hýbe, *jeho* slovy. Doslovné fráze vytahuj z recenzí a komentářů; jazyk korpusu vždy překoná marketingovou parafrázi.
3. **Formát** — dopravní prostředek: anketa na ulici, POV selfie, záznam obrazovky, unboxing, demo vedle sebe, statika s textem na obrazovce, zakladatel do kamery, reakce stitch. Formát vyber *dřív*, než napíšeš repliku — stejná motivace zní úplně jinak jako odpověď v anketě na ulici a jako zpověď do kamery.
4. **Hook** — teď napiš tři složky pro tuto buňku segment × motivace × formát.

**Výstup jako matice hooků**, aby bylo vidět pokrytí:

```
| # | Segment | Motivace (doslovný zdroj) | Formát | Vizuální akce | Mluvená replika | Titulek |
```

Generuj napříč maticí, ne dolů jedním sloupcem — deset hooků pro deset buněk segment×motivace porazí třicet přeformulování jedné buňky. Je to stejný princip rozmanitosti úhlů jako u knihovny statických šablon: rozmanitost matice je rozmanitost publika.

---

## Otevírací tahy hooků

Menu osvědčených otevíracích struktur. Střídej je jako statické šablony — nedrž se oblíbených:

| Tah | Tvar | Pozor na |
|---|---|---|
| **Mezera zvědavosti** | Zadrž podstatné jméno: „Složka, která stojí za většinou odpoledních propadů energie“ | Musí se vyplatit v rámci reklamy, jinak je to clickbait, který otráví CVR |
| **Odvážné tvrzení** | Konkrétní, vyvratitelný výrok: „Tohle mi nahradilo celou ranní rutinu“ | Potřebuje doložení na obrazovce nebo v nájezdu |
| **Přiznání v první osobě** | „Dělala jsem [běžnou věc] úplně špatně“ | Bez prožitých detailů působí falešně |
| **Kontrast / před-po** | Dva stavy ukázané nebo pojmenované v prvním taktu | Proměna musí být vizuálně poctivá — viz poznámky ke compliance v SKILL.md |
| **Ztotožnění / POV** | Zrcadli extrémně konkrétní situaci: „POV: jsou tři odpoledne a ty piješ čtvrté kafe“ | Konkrétnost je celá mechanika; obecné POV je neviditelné |
| **Otázka** | Polož přesně tu otázku, kterou kupující píše do vyhledávače nebo ChatGPT | Použij doslova jeho formulaci z korpusu |
| **Odpočet / gamifikace** | Časovač nebo výzva na obrazovce, která slibuje odměnu na konci | Odměna musí existovat; při podvodu se hold rate zhroutí |
| **Nejdřív důkaz** | Začni dokladem — screenshot výsledku, statistika, hlavní záběr dema | Nejsilnější, když se důkaz chlubí sám |
| **Volba** | Postav před diváka dvě možnosti: „Sandler, nebo MEDDIC na obchod za milion?“ | Obě možnosti musí být skutečné a publikum je musí zvažovat; diváci, kteří znají obě, zůstanou, aby viděli, která vyhraje, a ti, kteří neznají žádnou, zůstanou, aby se něco naučili |
| **Staré vs. nové** | „Dřív jsme pili elixíry. Teď všichni pijí prebiotickou limonádu. Co je pro střeva lepší?“ | Na otázku odpověz z pozice odbornosti; hook funguje, jen když se odměna postaví na jednu stranu |
| **My vs. oni** | „Většina [role] dělá X. Ti, kteří [výsledek], dělají Y.“ | Pojmenuj chování, které publikum pozná jako to, co „většina“ lidí opravdu dělá |
| **Mylný předpoklad** | Zpochybni něco, o čem si kupující myslí, že to potřebuje: „ClickFunnels můžete zrušit“ | Vyvolává nejsilnější reakce, včetně naštvaných; v těle buď k jmenovanému produktu férový a před jmenováním konkurenta v placené reklamě si zajisti právní posouzení (v ČR/EU pravidla srovnávací reklamy) |
| **Prohlášení, pak otázka** | Řekni, s čím publikum už souhlasí, a pak to zpochybni: „Na nábor přes Indeed musíte měsíčně utratit 500 000 Kč. Nebo ne?“ | Pochybnost potřebuje v těle skutečnou odpověď; praktici, kteří ji sdíleli, ji stále testují (říjen 2026) |

Posledních pět tvoří jednu rodinu: **kontrast**. Lidé věci chápou tak, že je srovnávají s něčím jiným, takže hook, který nastaví dva stavy, dvě možnosti nebo dvě skupiny, dává divákovi otázku, kvůli které zůstane. Proto se o „není to X, je to Y“ opírá i AI copy. Rozdíl je v tom, že dobrý kontrastní hook srovnává dvě věci, které publikum skutečně zvažuje, zatímco AI poznávací znak popírá tvrzení, které nikdo nevyslovil (viz referenci AI-tells ve skillu copywriting). Kontrastní hooky fungují nejlépe pro vzdělávací obsah a rozhodování; u impulzivních produktů začni raději důkazem nebo POV.

---

## Diagnostický funnel

Každá metrika v doručovacím funnelu izoluje jinou složku. Když reklama zaostává, přečti funnel a najdi, *kterou část* opravit, místo abys zahodil celou reklamu:

| Fáze | Metrika | Když je slabá, problém je | Oprava |
|---|---|---|---|
| Zastavení | Thumbstop / míra 3s zhlédnutí | **Vizuální akce** (a titulek) | Nový vizuální začátek; vše ostatní stejné |
| Setrvání | Hold rate (3 s → 15 s / 50% zhlédnutí) | **Nájezd** — co následuje po hooku | Přepracuj sekundy 3–15, ne hook |
| Proklik | CTR | Jasnost touhy/nabídky uprostřed reklamy | Zaostři slib, CTA nebo důkaz |
| Konverze | CVR po prokliku | Návaznost — stránka nepokračuje v reklamě | Oprav landing page nebo tvrzení, podle **cro** |

Dvě pravidla, která tabulka vynucuje:

- **Skvělý thumbstop není skvělá reklama.** Clickbaitový vizuál, který přitáhne nesprávné diváky, se projeví jako vysoký thumbstop + zhroucený hold rate/CVR. Než prohlásíš hook za vítězný, přečti celý funnel.
- **Jedna složka na iteraci.** V každém testovacím cyklu měň vizuál, NEBO nájezd, NEBO rámování nabídky — v souladu s pravidlem jedné proměnné v Častých chybách.

---

## Pravidlo nájezdu

Nájezd jsou sekundy ~3–15: most od hooku k tělu. **Dobrý nájezd logicky rozvíjí premisu hooku; špatný odbočí k produktovému pitchi, který ji opustí.** Pokud hook slibuje „co tohle doopravdy způsobuje“, další takt musí začít vysvětlovat příčinu — ne představovat příběh značky.

Důsledek: **každý test hooku je zároveň testem nájezdu.** Nasazení nového hooku na existující tělo reklamy obvykle rozbije most premisy; při testování hooků přepiš nájezd tak, aby odpovídal každému z nich. Hold rate je metrika nájezdu — diagnostikuj ji odděleně od thumbstopu.

---

## Žebříček kvality

Přizpůsob produkční náklady síle důkazů (úrovně produkce jsou definované v [creative-roadmap.md](creative-roadmap.md)):

- **Tušení jdou ven v nízké kvalitě do jednoho až dvou dnů:** statiky, video s textem na obrazovce, voiceover přes B-roll, remixy existujících záběrů. Cílem je levný signál o *úhlu*, ne vyleštěná reklama.
- **Ověřené úhly si zaslouží vysokou kvalitu:** natáčení s tvůrci, ankety na ulici, inscenovaná dema. Produkční rozpočet utrácej jen na hooky, jejichž low-fi verze už ukázala signál ve funnelu (i výhra v jediné metrice — skok hold rate u ošklivé statiky je důkaz).

Testovat tušení drahým natáčením a testovat ověřený úhel statikou na jedno použití jsou obě chyby — žebříček vede jen jedním směrem.

---

## Pravidla ukotvení (zděděná, nesmlouvavá)

Hooky dědí všechna pravidla ukotvení ze SKILL.md: každý hook cituje zdroj v korpusu, ze kterého pochází jeho motivace; žádná vymyšlená tvrzení, statistiky ani reference; doslovný jazyk zákazníků před parafrází. Navíc těž **organický obsah v oboru** (nejvýkonnější TikToky/Reels/příspěvky, přes skill **scraping** nebo nástroje pro social listening ve skillu **social**) kvůli skutečnému slovníku publika — slova, která obor používá („GLP-1“ vs. odborný termín, slang pro danou bolest), patří do titulku i mluvené repliky. Těžba organického obsahu je jazykový výzkum, ne kopírování: převezmi slovník a vizuální konvence, nikdy konkrétní kreativu tvůrce.

---

## Časté způsoby selhání

- **Třicet přeformulování jedné buňky** — variace bez pokrytí matice; smyslem je rozmanitost segment×motivace
- **Složky se navzájem duplikují** — tři sloty říkají jednu věc
- **Hook otestovaný, nájezd zděděný** — most premisy je rozbitý a za hold rate se viní hook
- **Čtení funnelu končí u thumbstopu** — clickbaitoví vítězové se škálují do kráterů CVR
- **Vyleštěná tušení** — vysoce kvalitní produkce utracená na neověřené úhly
- **Titulky marketingovým hlasem** — slovník určuje korpus a organický obsah oboru; „revoluční formule“ se neobjevuje ani v jednom
