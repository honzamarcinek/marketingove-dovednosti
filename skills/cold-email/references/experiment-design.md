# Outbound vedený jako experimenty

Hromada kampaní, z nichž každá měla jiný seznam, úhel i nabídku, ti neřekne nic, protože žádné dvě nejdou porovnat. Tato reference nastavuje kampaně tak, aby se jejich výsledky daly srovnávat a sčítat: jeden zdroj na kampaň, pevné pozice textů, jednotné pojmenování a jedna evidence.

Obsah: [jeden zdroj na kampaň](#jedna-kampaň-na-zdroj-nebo-signál) · [čtyři pozice kroku 1](#čtyři-pozice-kroku-1) · [pojmenování](#pojmenování) · [evidence](#evidence) · [definice metrik](#definice-metrik) · [co se počítá jako úspěch](#co-se-počítá-jako-úspěch) · [přidání nového projektu](#přidání-nového-projektu)

Tato struktura vychází z outboundu vedeného ve třech projektech najednou. Psaní textu pro každý segment řeší hlavní skill; tento soubor je o struktuře kampaní a měření. Jak výsledky číst, najdeš v [readout-and-sample-size.md](readout-and-sample-size.md).

## Jedna kampaň na zdroj nebo signál

Každá kampaň obsahuje leady právě z jednoho zdroje nebo signálu: jeden katalog, jedno hledání v pracovních inzerátech, jeden seznam investic, jeden spouštěč z používání produktu. Rozdíl mezi kampaněmi pak ukazuje na zdroj, ne na směs, kterou nejde rozplést.

- **Seznam, který míchá signály, rozděl** před nahráním na jednu kampaň na signál, i když tím vzniknou malé kampaně. Smíchaný seznam dává smíchaný výsledek.
- **Uvnitř kampaně drž stálou i personu.** Pokud jeden zdroj dává zakladatele i provozní manažery, jsou to dvě kampaně.
- **Tady se ukáže ostrost segmentu.** V jednom projektu byl počet lidských odpovědí na osloveného 5,9 % (11 ze 186) u úzkého segmentu s konkrétní bolestí, 2,1 % (9 ze 422) u širokého seznamu agentur a 1,25 % (5 ze 400) u staršího seznamu velkých firem. Jeden projekt a malé počty, ale takový rozdíl uvidíš, jen když jsou zdroje oddělené.

Odkud zdroje a signály vzít, řeší skill **prospecting** (viz jeho reference k signálovým postupům a k získávání kontaktů).

## Čtyři pozice kroku 1

Krok 1 každé kampaně nese stejné čtyři varianty a každá pozice znamená všude totéž:

| Pozice | Úvod a text | Nabídka | Prosba | Co testuje |
|------|-----------------|-------|-----|---------------|
| **V1** (kontrola) | Problém segmentu | Výchozí nabídka | CTA založené na zájmu („Stojí to za pohled?“) | Základ |
| **V2** | Signál, díky kterému jsou na seznamu | Měkká nabídka hotové práce: ukázka, na kterou jde říct ano bez hovoru | „Mám vám ji poslat?“ | Zda dát nejdřív práci funguje lépe než žádat |
| **V3** | Jeden pravdivý důkaz od podobného zákazníka | Hovor | Krátký hovor se dvěma navrženými termíny | Zda přímá žádost o hovor domluví víc |
| **V4** | Dva řádky | Všechny | Číslované menu odpovědí 1/2/3 | Zda odpověď téměř bez námahy pohne víc lidmi |

Šablony jednotlivých proseb jsou v hlavním skillu v části „Která prosba kam patří“.

Protože pozice znamenají v každé kampani totéž, výsledky jedné pozice se sčítají napříč kampaněmi i značkami. Jen díky tomuto sčítání se malé kampaně vůbec někdy dostanou na čitelný vzorek.

**Pravidla**
- **Kroky od 2 dál drž v rámci kampaně ve všech čtyřech pozicích totožné**, aby rozdíl ukazoval na krok 1. Velkou část odpovědí stejně přinášejí follow-upy; odpověď připiš té pozici kroku 1, kterou lead dostal.
- **Vypni automatickou optimalizaci nebo výběr vítěze** v odesílacím nástroji u kroku 1. Vítěze vybírá z hrstky odpovědí, což je při tomto objemu šum, a ostatním pozicím bere vzorek, který potřebují.
- **Leady rozděl rovnoměrně** a náhodně mezi všechny čtyři pozice. Nejlépe vypadající leady nepřiděluj ručně pozici, která se ti líbí.
- **Každý důkaz ve V3 musí být pravdivý** a schválený. Pokud pro segment žádný nemáš, V3 z kampaně vynech, místo abys ho vymyslel.

## Pojmenování

- **Kampaně:** `{PROJECT}-SRC-{nn} {signal}`, například `ACME-SRC-07 hiring-revops`.
- **Varianty:** `{campaign}-V{n}`, například `ACME-SRC-07-V3`.
- **Přepsaný text dostane písmeno, nikdy nové číslo.** Když přepíšeš text V2, nová verze je `V2b`. Pozice si zachová význam (úvod signálem plus měkká nabídka) a `V2` a `V2b` jde číst zvlášť i dohromady.

Název, který nese zdroj a pozici, umožní komukoli, i agentovi, sečíst výsledky bez otevírání jednotlivých kampaní.

## Evidence

Pro všechny projekty veď jednu sdílenou evidenci, jeden řádek na kampaň a variantu. Stačí tabulka.

| Sloupec | Příklad |
|--------|---------|
| Kampaň | ACME-SRC-07 hiring-revops |
| Varianta | V3 |
| Zdroj / signál | Inzeráty na pozici RevOps, posledních 30 dní |
| Persona | Vedoucí obchodu, 50–200 zaměstnanců |
| Úhel | Nový člověk na RevOps znamená, že se budou přestavovat nástroje |
| Nabídka | 15minutový hovor |
| Leady | 20 |
| Oslovení | 20 |
| Odesláno | 68 |
| Odpovědi | 2 |
| Pozitivní | 1 |
| Hovory | 1 |
| Bounce | 0 |
| První / poslední odeslání | 2. 11. 2026 / 27. 11. 2026 |
| Stav | běží · neprůkazné · ponechat · prodloužit · ukončit |

Stavy a pravidla přechodu mezi nimi jsou v [readout-and-sample-size.md](readout-and-sample-size.md). Typ odpovědi a výsledek u každého kontaktu dál drží CRM (viz [reply-handling.md](reply-handling.md)); evidence je souhrn, podle kterého rozhoduješ.

## Definice metrik

Definuj je před prvním odesláním a ve všech projektech používej stejné, jinak sečtená čísla nic neznamenají:

| Metrika | Definice |
|--------|------------|
| **Leady** | Nahrané do kampaně |
| **Oslovení** | Dostali krok 1 |
| **Odesláno** | Všechny odeslané e-maily, každý krok |
| **Odpovědi** | Unikátní lidé, kteří odpověděli. Bez automatických odpovědí a zpráv mimo kancelář |
| **Pozitivní** | V odpovědi projevili zájem, zeptali se na cenu nebo podrobnosti, přijali nabídku nebo požádali o hovor. Nic jiného se nepočítá: „ne“, „vyřaďte mě“, „špatná osoba“ ani „teď ne“ pozitivní nejsou |
| **Hovory** | Domluvené hovory |
| **Bounce** | Trvalé chyby doručení (hard bounce) |

Vedle každého procenta uváděj počet („1 pozitivní z 80 oslovených“, ne „1,25 %“).

## Co se počítá jako úspěch

- **Cílovou metrikou jsou domluvené hovory.**
- **Předstihovým ukazatelem jsou pozitivní odpovědi**, protože hovory jsou příliš vzácné na to, aby se podle nich dalo řídit týden po týdnu.
- **Hrubá míra odpovědí není metrika úspěchu.** Většina odpovědí je „ne“ a řádek pro odhlášení, který žádá o odpověď („odpovězte ‚ne‘ a už se neozvu“), si o ně říká. V jednom čtvrtletí bylo asi 15 z 22 lidských odpovědí ne, odhlášení nebo špatná osoba. Kampaň si může míru odpovědí zvýšit tím, že naštve víc lidí.

## Přidání nového projektu

Než nová značka nebo produkt cokoli odešle:

- [ ] Pracovní prostor a přístupy v odesílacím nástroji nastavené, vlastník pojmenovaný
- [ ] Odesílací domény a schránky **jen pro tuto značku** (oddělení značek viz [sending-ops.md](sending-ops.md))
- [ ] Adresa v patičce převzatá ze zveřejněných zásad ochrany soukromí nebo podmínek značky
- [ ] Vybraný podepisující: majitel značky, ne ten, kdo outreach provozuje
- [ ] Sepsané ICP a vyloučení (zákazníci, otevřené obchody, konkurenti, suppression list)
- [ ] Napsané čtyři nabídky: výchozí, měkká nabídka hotové práce, důkaz plus hovor, číslované menu
- [ ] Matice zdrojů: ze kterých zdrojů nebo signálů budou které kampaně (ze skillu **prospecting**)
- [ ] Pro každý seznam před nahráním zvolený způsob ověření
- [ ] Založená evidence s definicemi metrik uvedenými výše
- [ ] První vlna přizpůsobená dostupným zdravým schránkám (výpočet kapacity viz [sending-ops.md](sending-ops.md)), asi 80 leadů na kampaň
- [ ] U příjemců v ČR/EU ověřený právní základ oslovení (souhlas podle zákona č. 480/2004 Sb., právní titul podle GDPR); viz „Než odešleš“ v hlavním skillu
