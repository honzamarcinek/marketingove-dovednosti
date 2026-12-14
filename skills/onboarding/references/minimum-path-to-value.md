# Minimum Path to Value (MPTV)

**Minimum Path to Value (MPTV)** — nejmenší počet kroků, po kterých uživatel zažije *dost* hodnoty, aby se mohl s jistotou rozhodnout.

Nejde o nejrychlejší cestu k *jakékoli* hodnotě ani o kompletní prohlídku funkcí. Je to nejkratší cesta k momentu, který je dost přesvědčivý na to, aby si uživatel řekl „ano, tohle je pro mě“. Všechno ostatní počká.

## Proč vítězí méně kroků: Hickův zákon

**Hickův zákon** — čas a úsilí potřebné k rozhodnutí rostou s počtem a složitostí možností. Každý krok, pole a volba v onboardingu je další rozhodnutí. Víc rozhodnutí = víc váhání, víc odpadu.

MPTV je záměrné použití Hickova zákona na onboarding: osekej cestu na nejmenší počet rozhodnutí potřebných k dosažení hodnoty.

## Realita opouštění

Máš mnohem méně času a trpělivosti uživatelů, než si myslíš:

- **40–60 % uživatelů, kteří se zaregistrují do bezplatného trialu, ho opustí po jediné relaci** — a už se nevrátí.
- **75–80 % opuštění trialu se odehraje během prvního dne.**

Rozhodnutí zůstat, nebo odejít padá téměř okamžitě. Pokud hodnota nepřijde v první relaci, většina uživatelů už je pryč. MPTV existuje, protože to okno je tak malé.

## Proces: inventura → odstranění → rekonstrukce

Postav (nebo oprav) své MPTV ve třech průchodech:

1. **Udělej inventuru.** Vypiš *každý* krok mezi registrací a hodnotou — každou obrazovku, pole formuláře, kliknutí, potvrzení, žádost o oprávnění a prázdný stav. Buď vyčerpávající a upřímný. Většina týmů podceňuje vlastní počet kroků o polovinu.

2. **Odstraň nepodstatné.** U každého kroku se ptej: *musí* to uživatel udělat právě teď, aby dosáhl hodnoty? Pokud ne, vyřaď ho, odlož, předvyplň nebo udělej přeskočitelným. Výchozí volba je odstranění. Konfigurace, úplnost profilu, pokročilá nastavení a vzdělávání typu „je dobré vědět“ nejsou pro první hodnotu skoro nikdy nezbytné.

3. **Rekonstruuj / iteruj.** Postav cestu znovu jen z toho, co přežilo, v pořadí podle hodnoty. Pak měř a iteruj — první rekonstrukce je hypotéza, ne cílová páska. Sleduj, kde se uživatelé pořád zasekávají, a znovu škrtej.

## Benchmarkové vzorce

Produkty s pověstně krátkou cestou k hodnotě:

| Produkt | Vzorec MPTV |
|---------|--------------|
| **Stripe** | Funkční platební integrace na **~7 řádků kódu / ~60% aktivace** — hodnota (skutečná platba) dřív než jakékoli doladění účtu. |
| **Calendly** | Nastavení ve **3 krocích** k funkčnímu odkazu na rezervaci, který lze sdílet. Hodnota je odkaz, který můžeš hned poslat. |
| **Notion** | **Postupné odhalování** — začíná téměř prázdný a funkce odhaluje, až když je uživatel potřebuje. Cesta k první hodnotě (napsaná stránka) je triviální; hloubka se rozvine později. |

Společný vzorec všech tří: rychle dosáhnout skutečného, použitelného výsledku a schovat složitost, dokud o ni někdo nepožádá.

## Použití

- Nejdřív definuj moment hodnoty (aha moment — viz SKILL.md). MPTV je cesta *k* tomuto momentu.
- Před optimalizací spočítej současné kroky. Nemůžeš odstranit, co jsi nezinventarizoval.
- Každý ponechaný krok ber jako vinný, dokud se neprokáže, že je nezbytný.
- Po každé rekonstrukci měř dokončení kroků a čas do hodnoty; statistiky opouštění znamenají, že tvá rezerva na chybu je jedna relace.
