# Testování signálů

Signál je hypotéza: „lidé, u kterých se projevil, odpovědí častěji než ti, u kterých ne.“ Tahle reference popisuje, jak to otestovat proti kontrolní větvi, co musí nést každý lead ze signálu, aby ses z něj později mohl poučit, kolik nalezení signálů stálo ve skutečných bězích a jak prohledávat veřejné posty a přepisy, aby se do textu nedostala chybná citace.

Které signály zkusit a jak čerstvé mají být, viz [signal-plays.md](signal-plays.md). Jak velká má být každá kohorta, viz [list-sizing-and-refill.md](list-sizing-and-refill.md).

## Signál musí souviset s bolestí

Signál pomáhá, jen když souvisí s problémem, který nabídka řeší. Jinak je to jen hezčí první věta. V jednom běhu získaly obecné úvody se signálem (zmínka o signálu bez vazby na problém) 1 odpověď a 1 odhlášení z 27 oslovených leadů. Inzerát na marketingovou pozici je signál pro marketingovou agenturu; pro účetní nástroj je to jen zajímavost.

Než začneš signál hledat, napiš jednu větu: „Tento signál znamená, že pravděpodobně mají [problém], protože [důvod].“ Pokud ji napsat nedokážeš, signál nehledej.

## Rozdělení na signál a kontrolu

Abys zjistil, zda signál vydělá na náklady svého hledání, rozděl jednu zásobu leadů na dvě větve, které se liší jen signálem:

| | Větev se signálem | Kontrolní větev |
|---|---|---|
| Leady | Náhodná polovina zásoby | Druhá polovina |
| První věta | Konkrétní signál spojený s problémem | Bez věty o signálu |
| Nabídka, text, CTA | Stejné | Stejné |
| Schránky, denní limity, okno odesílání | Stejné | Stejné |

Pravidla:

1. **Stejná zásoba, náhodně rozdělená 50 : 50.** Nejlépe vypadající leady nedávej do větve se signálem. Seřaď podle náhodného sloupce a pak střídej.
2. **Měň jen větu se signálem.** Pokud se liší nabídka nebo schránky, výsledek o signálu nic neříká.
3. **Před spuštěním si zapiš**: metriku (lidské odpovědi na osloveného, bez automatických odpovědí a zpráv o nepřítomnosti), datum vyhodnocení, počet leadů na větev a nejmenší rozdíl, který taková velikost dokáže zachytit.
4. **Předem řekni, co test dokáže zachytit.** Malé větve zachytí jen velké efekty. Při 19 leadech na větev potřebuje větev se signálem asi 5 lidských odpovědí proti 0 v kontrolní, aby rozdíl nebyl pravděpodobně náhoda (dvoustranný Fisherův exaktní test, p < 0,05). Při 80 na větev potřebuje asi 8 proti 1. Když test při těchto velikostech vyjde „bez rozdílu“, znamená to „bez velkého rozdílu“, ne „signál nefunguje“.
5. **Nevyhodnocuj předčasně.** Počkej na datum vyhodnocení, až měl poslední follow-up čas zapůsobit.

Pilot s 19 leady na větev stojí za spuštění, protože levně zachytí velký efekt. Cokoli menšího ber jako směr a potvrď to další vlnou. Další výpočty velikosti vzorku najdeš ve skillu **ab-testing**.

## Povinné proměnné leadu

Každý lead ze signálu si svůj důkaz nese jako pole nastavená při nahrání:

| Proměnná | Příklad | Pravidlo |
|----------|---------|------|
| `project` | `acme-outbound-q4` | Povinná: když chybí, nahrání se zablokuje |
| `source_tool` | `x-search`, `job-board`, `podcast-index` | Povinná: když chybí, nahrání se zablokuje |
| `signal_name` | `hiring_marketing_role` | Povinná: když chybí, nahrání se zablokuje |
| `persona` | `founder_agency` | Povinná: když chybí, nahrání se zablokuje |
| `wave` | `w3` | Povinná: když chybí, nahrání se zablokuje. Díky ní jdou doplnění ve vyhodnocení oddělit (viz [list-sizing-and-refill.md](list-sizing-and-refill.md)) |
| `signal_detail` | `Posted a Head of Growth role` | Povinná, než lead dostane větu se signálem |
| `signal_date` | `2026-11-12` | Povinná před odesláním. Datové pole, ne poznámka, aby šla zastaralost při odesílání zkontrolovat podle oken čerstvosti v [signal-plays.md](signal-plays.md) |
| `signal_url` | Odkaz na post, stránku nebo epizodu | Povinná před odesláním. Slouží jen k dohledání původu, v textu se nikdy neukazuje |
| `validation_status` | `valid`, `accept_all_resolved` | Povinná před odesláním. Viz [sourcing-and-enrichment.md](sourcing-and-enrichment.md) |

Lead bez těchto polí nejde zpětně spojit se signálem, takže se do vyhodnocení nemůže počítat. Leady v kontrolní větvi nesou stejná pole i s vyplněným signálem; text je jen nepoužívá.

## Matice zdrojů signálů

Tabulku vyplňuj jen ze skutečných běhů a s každým měřením přidej řádek. Náklady nebo úspěšnost opsané ze stránky dodavatele sem nepatří.

| Signál | Kde ho najít | Cena za lead | Úspěšnost | Jak selhává |
|--------|------------------|---------------|----------|---------------|
| Veřejné posty o problému (X) | Vyhledávání klíčových slov s datovými operátory (`since:`, `until:`) | Výrazně pod 0,001 USD za volání vyhledávání | Zatím neměřeno | Posty, které slova zmiňují bez problému; účty bez firmy, kterou by šlo kvalifikovat |
| Přepisy podcastů o problému | Vyhledávání frází v přepisech s filtrem data; jména mluvčích ze zvýrazněných výsledků | Zatím neměřeno | Zatím neměřeno | Chybí filtr kategorií, takže výsledky je nutné ověřit proti ICP; označení mluvčích a parafráze mohou být chybné (viz níže) |
| Nábor na marketingovou pozici | Pracovní portály (v ČR např. Jobs.cz, StartupJobs), kariérní stránky | Zatím neměřeno | Zatím neměřeno | Pozice už je obsazená; opakované inzeráty personalistů |
| Čerstvá investice | Databáze investic, tiskové zprávy | Zatím neměřeno | Zatím neměřeno | Vidí ji každý dodavatel; po 60 dnech je zastaralá |
| Změna ceníku na webu | Datované snímky stránky s ceníkem | Zatím neměřeno | Zatím neměřeno | Bez uložené kopie nebo snímku z archivu není datum změny |
| Silné recenze, slabý web | Recenzní weby a vlastní web firmy | Zatím neměřeno | Zatím neměřeno | „Slabý“ je úsudek; zapiš, co jsi zkontroloval |
| Platí reklamy, slabý web | Veřejné knihovny reklam a landing page | Zatím neměřeno | Zatím neměřeno | Viz pravidla pro gap plays v [signal-plays.md](signal-plays.md) |
| Místní pracovní inzerát | Místní pracovní portály | Zatím neměřeno | Zatím neměřeno | Malé firmy opakují stejnou pozici celé měsíce |

Najít kontakt podle signálu je samostatný náklad. Naměřeno v jedné sadě běhů:

| Dohledání | Cena | Úspěšnost | Poznámka |
|--------|------|----------|------|
| Pracovní e-mail z URL profilu na LinkedInu | Asi 1 cent za nález, při neúspěchu zdarma | 35 z 42 profilů (83 %) | Nejlepší poměr ceny a výkonu ze zkoušených nástrojů. URL profilu musí pocházet z licencovaného zdroje nebo z ruční kontroly, ne ze scrapování |
| Pracovní e-mail ze jména a domény firmy | Za dotaz | 4 z 12 (33 %) | Použij, jen když URL profilu není k dispozici |

Při srovnání nástrojů děl cenu úspěšností: rozhoduje cena za nalezený kontakt, ne za dotaz.

(Pozn. pro ČR: i pracovní e-mail konkrétní osoby je osobní údaj podle GDPR a obchodní sdělení upravuje zákon č. 480/2004 Sb. Právní základ si ověř před oslovením.)

## Hledání frází v postech, na blozích a v podcastech

Když je signálem to, že někdo veřejně popisuje problém:

1. **Hledej problém slovy kupujícího**, ne názvem své kategorie. „Naše onboardingové e-maily nikdo neotevírá“ najde víc než „lifecycle marketing“.
2. **Přidej filtr data**, aby každý nález spadal do okna čerstvosti. Na X použij `since:` a `until:`. U přepisů podcastů, které nemusejí mít filtr kategorií, hledej fráze v přepisu s filtrem data a jména mluvčích vezmi ze zvýrazněných výsledků.
3. **Každý nález ověř proti ICP.** Dobrá citace od někoho mimo ICP se pořád přeskakuje.
4. **Než citaci použiješ v textu, ověř ji slovo od slova proti zdroji.** Otevři post, stránku nebo epizodu a porovnej přesné znění. V jednom běhu se takto zachytilo a před použitím přepsalo šest vět, které byly parafráze, ne slova mluvčího. Když shodu nenajdeš, popiš myšlenku vlastními slovy a nedávej ji do uvozovek.
5. **Potvrď, kdo to řekl.** Označení mluvčích v přepisech bývá chybné a moderátoři hosty parafrázují. Zkontroluj stránku epizody.
6. **URL ulož do `signal_url`**, ne do zprávy.

## Časté chyby

- Považovat signál za prokázaný, protože větev se signálem dostala jednu nebo dvě odpovědi.
- Změnit mezi větvemi nabídku a pak zásluhu připsat signálu.
- Číst test s 19 leady na větev jako „signál nefunguje“, když dokázal zachytit jen velký efekt.
- Mít datum signálu ve volném textu, takže ho při odesílání nikdo nezkontroluje.
- Citovat parafrázi, jako by to byla slova potenciálního zákazníka.
