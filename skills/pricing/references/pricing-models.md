# Cenové modely

Osm základních způsobů, jak strukturovat to, *jak* si účtuješ. Liší se od hodnotové metriky (za jakou jednotku účtuješ) i od struktury tarifů (jak produkt bališ). Většina skutečných produktů **kombinuje** dva nebo více z nich.

## Obsah
- 8 cenových modelů
- Kombinace modelů
- Poměr hodnota/cena
- Protiargument: nízká cena a udržení zákazníků

---

## 8 cenových modelů

| Model | Jak funguje | Nejlepší, když | Příklad |
|-------|-------------|-----------|-----------|
| **Paušál (flat-rate)** | Jedna cena, jeden produkt, všichni platí stejně | Jednoduchý produkt, jedna persona, chceš nulové cenové tření | Basecamp |
| **Podle spotřeby (usage-based)** | Platíš za to, co spotřebuješ (měřeno) | Hodnota roste přímo s objemem; spotřeba je proměnlivá a snadno měřitelná | Stripe |
| **Podle tarifů (tier-based)** | Balíčky good-better-best za pevné ceny | Odlišné segmenty s rozdílnými potřebami a rozpočty | Kinsta |
| **Podle uživatelů (user-based)** | Cena za licenci/uživatele | Hodnota roste, když produkt v organizaci používá víc lidí (spolupráce) | Notion |
| **Podle funkcí (feature-based)** | Cena podle toho, které schopnosti jsou odemčené | Jasné úrovně funkcí odpovídají ochotě platit | Intercom |
| **Kreditový (credit-based)** | Kupuješ balík kreditů a utrácíš je za akce | Využití je nárazové nebo nepravidelné; chceš předplacený závazek a jednoduché mentální účetnictví | Audible |
| **Podle výsledku (outcome-based)** | Platíš za dodaný výsledek (vyřešený požadavek, dokončený úkol) | Výsledek umíš změřit a přiřadit, a je to přesně to, co kupující chce | Intercom Fin, Zapier |
| **Hybridní** | Záměrná kombinace (např. platformní poplatek + spotřeba, nebo licence + kredity) | Jediný model různým zákazníkům účtuje příliš málo nebo příliš moc | Drift |

### Kdy po kterém sáhnout

- **Paušál** — sáhni po něm jako první, pokud to jde. Nejsnáz se prodává, nejsnáz se chápe, nejsnáz se predikuje. Kompromis: u největších zákazníků necháváš peníze ležet na stole.
- **Podle spotřeby** — nejférovější model, když spotřeba odpovídá hodnotě, ale tržby jsou méně předvídatelné a kupující se bojí překvapivého účtu. Kombinuj s limity výdajů nebo upozorněními.
- **Podle tarifů** — výchozí volba pro self-serve SaaS. Jedna stránka obslouží malé firmy i střední trh.
- **Podle uživatelů** — jen pokud hodnota skutečně roste s počtem lidí. Pokud ne, licence trestají adopci (týmy sdílejí přihlašovací údaje, aby neplatily).
- **Podle funkcí** — silné pro segmentaci, ale nezamykej funkci, která přináší jádro hodnoty; zamykej ty, které oddělují příležitostné uživatele od náročných.
- **Kreditový** — dobrý pro AI produkty a produkty založené na akcích, kde má každá akce náklad. Kredity oddělí cenu od jediné jednotky a předplacení působí přirozeně.
- **Podle výsledku** — nastupující model pro AI agenty (účtování za vyřešený tiket, za běh automatizace). Nejvyšší důvěra, protože kupující platí, jen když vyhraje — ale životaschopný jen tehdy, když je výsledek měřitelný a jasně přiřaditelný tobě.
- **Hybridní** — kam se dostane většina vyspělých produktů. Základní platformní poplatek pro předvídatelnost plus složka podle spotřeby/výsledku pro růst.

---

## Kombinace modelů

Tyto modely se navzájem nevylučují. Běžné kombinace:

- **Tarify + za uživatele** — licence v rámci každého balíčku (většina B2B SaaS)
- **Platformní poplatek + spotřeba** — předvídatelný základ, proměnlivý růst (styl Twilia)
- **Licence + kredity** — platba za osobu, pak dobíjení kreditů pro náročné akce
- **Tarify funkcí + výsledek** — schopnosti odemčené podle tarifu, navíc účtování za výsledek

Hlavní model zvol podle hodnotové metriky a druhý přidej jen tehdy, když jediný model zjevně špatně oceňuje skutečný segment.

---

## Poměr hodnota/cena

Miř zhruba na **poměr hodnoty k ceně 10 : 1** (Ryan Kulp): zákazník by měl vnímat přibližně **10× vyšší hodnotu, než platí**. Tato rezerva způsobí, že nákup působí samozřejmě, ne jako vyjednávání, a nechává prostor pro pozdější zdražení s přibývající hodnotou.

Pokud neumíš formulovat 10× hodnotu, problém je obvykle v nabídce nebo positioningu, ne v cenové hladině.

---

## Protiargument: nízká cena a udržení zákazníků

Účtovat si příliš málo není bezpečná volba. **Nízké ceny zhoršují udržení zákazníků** (data Patricka Campbella / ProfitWell, potvrzují to i praktici jako Josh Pigford ze SpyFu a Tyler Tringas): podhodnocení zákazníci odcházejí *víc*, ne méně, protože nízká cena signalizuje nízkou hodnotu a přitahuje nejméně oddané a cenově nejcitlivější kupující.

Souvisí s tím **signál zákazníka, který žádá slevu** — zákazníci, kteří si vyjednají slevu, odcházejí zhruba **2×** častěji než zákazníci platící plnou cenu. Sleva na uzavření obchodu často koupí zákazníka, který stejně odejde.

**Důsledek:** v případě pochybností nastav cenu výš. Je snazší cenu stávajícím zákazníkům zachovat nebo snížit než ji vybojovat nahoru, a vyšší cena vybírá lépe padnoucí zákazníky, kteří zůstávají déle.
