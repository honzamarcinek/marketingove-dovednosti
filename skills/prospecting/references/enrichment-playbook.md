# Waterfall obohacení a opakované využití cache

Tento soubor načti, když seznam prospektů potřebuje více poskytovatelů dat, opakované dotazy nebo rozpočet kreditů. Zachovej ICP, doložení původu dat, ověření kontaktů a právní pravidla ze skillu prospecting. Jde o návrh workflow, ne o nové API ani slib pokrytí.

## Před voláním poskytovatelů definuj podmínku úspěchu

U každého chybějícího pole urči povinný vstup, přijatelný výstup, aktuálnost a maximální cenu. Neprázdná odpověď nestačí: odhadnutá adresa, shoda se špatnou firmou nebo stará pracovní pozice můžou pravidlo přijetí nesplnit.

Příklad: najdi zveřejněný firemní kontakt pro účet odpovídající ICP a doručitelnost pak ověř zvlášť. Poskytovatel, který vrátí jen jméno, úkol nesplnil. Nepřecházej na osobní e-maily jen proto, že poskytovatelé pracovních e-mailů nic nenašli.

Poskytovatele seřaď podle vhodnosti pro dané pole, pozorovaného pokrytí, ceny a latence. Univerzální pořadí Hunter/Apollo/FullEnrich neexistuje. Používej nástroje, které má uživatel už připojené; ruční dohledání ve veřejných zdrojích je také platný krok (u českých firem např. ARES nebo obchodní rejstřík).

## Spusť waterfall, ne všechny poskytovatele

1. Normalizuj vstupy a zkontroluj existující ověřená pole v CRM.
2. Přečti přesný záznam v cache pro první dotaz na poskytovatele.
3. Pokud žádný použitelný záznam neexistuje, proveď dotaz v rámci schváleného rozpočtu.
4. Ověř vrácenou identitu a pole; zaznamenej zdroj a čas získání.
5. Zastav se, jakmile je pravidlo přijetí splněné. Jinak přejdi k dalšímu vhodnému poskytovateli.
6. Pokud žádný krok nevrátí přijatelný výsledek, ponech řádek jako nevyřešený s uvedením důvodu. Prázdná místa nevyplňuj vymyšlenými hodnotami.

| Výsledek dotazu | Další krok |
|---|---|
| Čerstvý, přijatý výsledek | Použij ho; waterfall pro toto pole zastav |
| Skutečná neshoda | Pokračuj; neshodu případně krátce ulož do cache |
| Špatná entita nebo neplatný výstup | Zaznamenej zamítnutí; pokračuj, pokud to může vyřešit jiný zdroj |
| Chyba autentizace/oprávnění | Oprav připojení; kontakt neoznačuj jako neexistující |
| Limit požadavků, timeout, výpadek poskytovatele | Respektuj pokyny poskytovatele k opakování a rozpočet; odlož, nebo použij schválený nezávislý zdroj |
| Chybí povinný vstup | Nejdřív vyřeš identitu; další stejné volání s prázdným vstupem nepomůže |

Podmínky uplatňuj po řádcích. Na už ověřený kontakt se nemají utrácet kredity za opětovné hledání stejného pole. Závislé kroky čekají na předchozí výsledek; nezávislá chybějící pole můžou běžet souběžně v rámci limitů poskytovatele.

V Clay nastav pořadí poskytovatelů, vstupy a podmínky spuštění podle jeho [dokumentace k waterfallu](https://university.clay.com/docs/building-a-data-waterfall). Jeho [návod k workflow](https://university.clay.com/docs/enrichment-in-workflows) rozlišuje mezi zveřejněním nastavení a jeho spuštěním, při kterém se utrácejí kredity. Jiné nástroje mají vlastní zdokumentovanou logiku spouštění.

## Přesné klíče cache

Používej strukturovaný klíč s těmito dimenzemi:

```text
workspace/account + provider + endpoint/version + normalized inputs + requested fields/options
```

Rozsah účtu drž oddělený, i když dva zákazníci dotazují stejnou doménu. Domény normalizuj konzistentně (velikost písmen, host z URL, koncová tečka); cesty v URL odstraňuj jen u dotazů podle domény. Zachovej rozdíly, které poskytovatel považuje za významné: osoba vs. firma, subdoména, země, filtry a pravidla pro lokální část e-mailu. Přibližná shoda názvu firmy není přesný zásah v cache.

Ukládej stav, přijatá pole, identifikátory entity, zdroj, čas stažení, expiraci a výsledek validace. API klíče nikdy neukládej do klíčů ani do logů výsledků. Omez přístup ke kontaktním datům a dodržuj požadavky na výmaz a dobu uchování (v EU podle GDPR).

- **Čerstvý přijatý zásah:** použij bez dalšího zpoplatněného volání.
- **Expirovaný zásah:** obnov pole, která vyžadují aktuální doklad; případná provizorní zastaralá data výslovně označ.
- **Minutí:** dotaž se poskytovatele; zdokumentovaná odpověď 404 z endpointu cache může znamenat jen to, že v cache není záznam, ne že poskytovatel firmu nenašel.
- **Negativní zásah:** použij samostatnou, obvykle kratší expiraci; změna vstupů shodu ruší.
- **Chyba:** provozní selhání drž odděleně od záznamů bez shody.

Přijatá pole slučuj i s informací o původu, místo abys ověřená data v CRM přepisoval prázdnými hodnotami nebo slabšími shodami. U souběžných duplicitních dotazů použij jeden běžící požadavek, pokud to jde; finální zápis ohlídej tak, aby pozdní slabší výsledek nemohl nahradit novější ověřený.

## Výstup a pilot

Vrať tabulku s identitou řádku, chybějícím polem, pořadím poskytovatelů, pravidlem přijetí, rozhodnutím o cache, zdrojem/datem, výsledkem, stavem ověření, cenou a důvodem nevyřešení. Sleduj cenu za přijaté pole a za ověřený kontakt, míru využití cache, míru neshod, míru neplatných shod a přesnost na vzorku. Reportuj skutečně naměřené úspory; cache konkrétní snížení nákladů nezaručuje.

Před širokým spuštěním udělej pilot na reprezentativních řádcích: čerstvý zásah, expirovaný zásah, skutečná neshoda, nejednoznačná firma, selhání poskytovatele a duplicitní vstup. Porovnej ho s kontrolní variantou s jedním poskytovatelem při stejném pravidle přijetí a rozpočtu. Kvalifikované řádky předej do cold-email až po ověření kontaktu; pro živá odeslání formulářů použij playbook pro směrování inbound leadů ve skillu revops.

Vzory převzaté z GTM engineering toolkitu od eliasstravik pod licencí MIT. Tento playbook funguje s existujícími poskytovateli i s ručním výzkumem.
