# Provozní kontrola: týdenní revize účtu, která končí rozhodnutím

Pravidelná kontrola účtu má smysl jen tehdy, když skončí verdiktem, podle kterého se dá jednat. Seznam metrik bez rozhodnutí je reportovací divadlo: všichni si ho přečtou, nic se nezmění a problém, na který naznačoval, dál stojí peníze.

Tuto kontrolu dělej každý týden na každém účtu a denně na účtech s běžícími testy, nedávnými spuštěními nebo vysokou denní útratou. Jakmile máš stažené vstupy, zabere zhruba 15 minut. Používej ji spolu s [audit-guardrails.md](audit-guardrails.md), který určuje, co se počítá jako důkaz.

## Vstupy

Stahuj pokaždé stejné vstupy pro stejné srovnávací okno (toto období vs. předchozí srovnatelné období, nebo u denní kontroly dnešek vs. posledních 7 dní). Stáhni také stejné metriky za **posledních 6–8 období** (týdny u týdenní kontroly, dny v týdnu u denní). Toto rozpětí je normální rozptyl účtu a verdikt HOLD níže na něm závisí:

- Útrata, rozpočet a čerpání podle kampaní
- Zobrazení, kliky, CPC, CTR, CPM a podíl zobrazení ztracený kvůli rozpočtu a hodnocení
- Konverze, konverzní poměr, CPA nebo ROAS a hodnota konverzí, u každé s uvedeným atribučním oknem
- Kvalita leadů nebo výsledek níž ve funnelu z CRM, pokud jde o lead gen účet
- Frekvence a trend CTR u reklam s nejvyšší útratou
- Konverzní poměr landing page podle zařízení, z analytiky
- Historie změn za období (kdo co změnil a kdy)

Pokud vstup není k dispozici, označ ho jako **MISSING** a pokračuj. Neodhaduj ho.

## Kontrola v pořadí

Postupuj shora dolů. Pořadí je důležité: problém výš v seznamu vysvětluje symptomy níž, takže se zastav u první skutečné příčiny, místo abys honil její následky.

| # | Otázka | Na co se dívat | Typická příčina, když se to pohnulo |
|---|---|---|---|
| 1 | **Pohnula se útrata?** | Čerpání vs. rozpočet, vyčerpané denní limity, omezení doručování, podíl zobrazení ztracený kvůli rozpočtu | Změna rozpočtu, vyčerpaný limit, omezená kampaň, problém s fakturací |
| 2 | **Změnila se návštěvnost?** | Kliky, CPC, CTR, CPM, nové vyhledávací dotazy nebo umístění | Tlak v aukci, nový konkurent, drift typů shody, skok v umístění |
| 3 | **Změnily se konverze?** | Konverzní poměr, CPA nebo ROAS, hodnota konverzí, kvalita leadů | Změna nabídky, sezónnost, pokles kvality leadů, zpoždění atribuce v posledních dnech |
| 4 | **Unavila se kreativa?** | Frekvence, CTR vs. vlastní maximum reklamy, útrata soustředěná do pár stárnoucích reklam | Nasycení publika, žádné nové koncepty v rotaci |
| 5 | **Rozbila se landing page?** | Rychlost stránky, chyby formuláře nebo pokladny, rozdíl konverzního poměru mobil vs. desktop | Nasazení nové verze, rozbitý formulář, měřicí skript blokující vykreslení |
| 6 | **Rozbilo se měření?** | Počty konverzí vs. analytika a CRM, kvalita párování událostí, míra souhlasu, offline importy | Odstraněný tag, duplicitní spouštění, změna cookie lišty, selhaný importní job |

Každý pohyb porovnej s historií změn. Metrika, která se pohnula den po úpravě rozpočtu, změně strategie nabídek nebo spuštění nové reklamy, se nejspíš pohnula kvůli tomu.

Změny na straně platformy se v historii změn neukážou. **Každé nové výchozí nastavení prověř v týdnu, kdy vyjde**, protože platforma mohla tvé reklamy změnit, aniž by na ně kdokoli z týmu sáhl. Aktuální příklady u Mety (procházení produktů u stávajících reklam, promo kódy z tvého webu, Product showcase u reklam vytvořených přes API, umístění na Threads) jsou v [kontrolách změn Mety](meta-andromeda-playbook.md#kontroly-změn-mety-z-prosince-2026); ty u Googlu v [kontrolách změn z prosince 2026](google-ads-audit-checklist.md#kontroly-změn-z-prosince-2026).
Poslední dny podhodnocují konverze na každém účtu se zpožděním konverzí. Poslední pár dní čti jako neúplné a nikdy z nich samotných nevyvozuj trend.

**Jedno období proti jednomu období není trend.** Týden, který vypadá špatně proti minulému, často jen znamená, že minulý týden byl neobvykle dobrý. Než u výkonové metriky vyneseš jiný verdikt než HOLD, ověř, kde toto období leží vůči posledním 6–8 obdobím: uvnitř rozpětí je normální rozptyl; mimo něj, nebo tři a víc období pohybujících se stejným směrem, je pohyb, který si zaslouží FIX, TEST nebo INVESTIGATE. Výjimkou jsou problémy s útratou, měřením a rozbitou stránkou: to jsou fakta, ne trendy, a výchozí hodnotu nepotřebují. Stejně tak explicitní prahy zastavení měřené vůči cíli, jako je cena za kvalifikovaný lead nad 1,5× TCPL v [rozhodovacím systému pro Metu](meta-decision-system.md): spouštějí se vůči cíli i tehdy, když metrika leží uvnitř vlastního rozpětí 6–8 období, protože trvale špatná reklama je sama pro sebe normální. Ze stejného důvodu jsou vyňata pásma únavy kreativ v rozhodovacím systému pro Metu (frekvence, cena a CTR vůči vlastním oknům) a jeho mantinel klouzavého dosahu: už měří přes týdny, ne jedno období.

## Rozhodnutí

Každá kontrola končí **právě jedním** verdiktem pro účet (a volitelně jedním pro každou kampaň, která se pohnula):

| Verdikt | Význam | Kdy ho použít |
|---|---|---|
| **HOLD** | Nic neměň; zkontroluj znovu za 24 hodin nebo při další plánované kontrole | Pohyb je uvnitř rozpětí posledních 6–8 období (normální rozptyl) a nejde o běh tří období ani o vyňatý práh, vzorek je příliš malý, kampaň je ve fázi učení nebo je příčinou zpoždění |
| **FIX** | Známý, pojmenovaný problém se známou opravou | Rozbitý formulář, omezený rozpočet u vítězné kampaně, zamítnutá reklama, měřicí tag, který přestal fungovat |
| **TEST** | Hypotéza, za jejíž zodpovězení stojí utratit peníze | Únava kreativy s novým konceptem k vyzkoušení, změna strategie nabídek s dostatečným objemem, varianta landing page |
| **INVESTIGATE** | Datům se zatím nedá věřit, takže o výkonu nelze rozhodnout | Konverze se liší mezi platformou, analytikou a CRM; počty vyskočily bez obchodního vysvětlení; zdroj je MISSING |

Pravidla pro verdikt:

- **INVESTIGATE přebíjí všechno.** Pokud je měření nejisté, žádný verdikt o výkonu neplatí, dokud se to nevyřeší.
- **FIX pojmenovává problém i opravu.** „Výkon klesl“ není FIX.
- **TEST pojmenovává hypotézu, metriku a pravidlo zastavení.** Test bez pravidla zastavení se změní v trvalou změnu, kterou nikdo nevybral.
- **I HOLD potřebuje důvod.** Řekni, proč držíš, a co by verdikt změnilo.
- **Žádný verdikt sám nehýbe penězi.** Změny rozpočtu, nabídek, stavu a měření jdou ke schválení člověku jako návrh (současný stav → změna → očekávaný efekt → návrat zpět).

Každý verdikt končí třemi krátkými seznamy: **fakta** (v datech), **hypotézy** (odvozené) a **chybějící data** (co by změnilo rozhodnutí).

## Páteční shrnutí

Týden uzavři shrnutím, které stakeholder přečte za minutu.

1. **Výsledky vs. cíl.** Jeden řádek na účet nebo program, označený zeleně, oranžově nebo červeně vůči cílovému CPA, ROAS nebo cíli pipeline.
2. **Co se pohnulo a proč.** Dva nebo tři největší pohyby, každý s pravděpodobnou příčinou a mírou jistoty (vysoká, střední, nízká).
3. **Rozhodnutí na příští týden.** Každé označené HOLD, FIX, TEST nebo INVESTIGATE, s jedním řádkem proč.

Vynech metriky, podle kterých nikdo nebude jednat. Pokud se číslo ve shrnutí objeví, mělo by podporovat výsledek, příčinu nebo rozhodnutí. Pojmenuj chybějící data, která omezují závěr, a dej jasně najevo, že každá změna, která hýbe penězi, čeká na schválení.

## Jak z toho udělat návyk

Dva týdny dělej kontrolu ručně, než jakoukoli její část zautomatizuješ. Ruční běhy ukážou, které vstupy se těžko získávají a které verdikty vynášíš opakovaně — a právě to musí automatizace zvládnout. Když ji budeš plánovat, skill **marketing-loops** pokrývá spouštění opakovaných kontrol se stavem mezi běhy.

---

*Původ rámce: kontrola v pořadí, rozhodnutí ze čtyř verdiktů a shrnutí pro stakeholdery jsou znovu formulovány podle „The Paid Ads Operator's Guide to Claude“ Marka Dąbrowského (Adlume, 2026-07-16) a přizpůsobeny mantinelům tohoto skillu.*
