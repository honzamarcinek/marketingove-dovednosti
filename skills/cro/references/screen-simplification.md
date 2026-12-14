# Zjednodušení obrazovky

Použij, když uživatel chce zjednodušit stávající stránku, hero sekci nebo formulář, nebo říká, že působí přeplněně či nepřehledně. K CRO analýze přidává dvě kontroly: test tří odpovědí a počty, díky kterým se dá „jednodušší“ ověřit. Na samotný přepis textu použij **copywriting** (včetně testu záměny u titulků) a **copy-editing** (čím nahradit vágní slova).

## Test tří odpovědí

Jen z obrazovky, bez čehokoli, co návštěvník viděl předtím, odpověz:

1. **Co to je?**
2. **Co získám?**
3. **Kde mám jednat?**

Ocituj slova na obrazovce, která každou odpověď dávají. Chybějící nebo vágní odpověď je první mezera k opravě, ještě před jakýmkoli škrtáním. Test proveď na originálu i na přepisu: přepis musí odpovědět na všechny tři.

## Počty před a po

Obě verze spočítej stejným způsobem a přepis odevzdej i s počty.

| Počet | Co zahrnout |
|---|---|
| Slova na obrazovce | Každé viditelné slovo: titulek, text, popisky tlačítek a odkazů, zástupné texty formulářů, slova v obrázcích. Loga vynech. |
| Plná tlačítka | Vyplněná, kontrastní tlačítka. Obrazovka s jediným úkolem obvykle potřebuje jedno. |
| Další východy | Všechno ostatní, na co může návštěvník kliknout nebo klepnout: položky navigace, vedlejší tlačítka, textové odkazy, ikony sociálních sítí. |
| Kroky k výsledku | Obrazovky, kroky formuláře nebo kliknutí mezi příchodem a tím, co obrazovka slíbila (stažení, domluvený hovor, první report). |

Uveď to v tabulce:

| | Před | Po |
|---|---|---|
| Slova na obrazovce | 64 | 29 |
| Plná tlačítka | 3 | 1 |
| Další východy | 11 | 4 |
| Kroky k výsledku | 4 | 2 |

Díky počtům se dá přepis ověřit. Nejsou to kvóty a žádný pevný cílový počet slov neexistuje. Škrtej to, co návštěvníkovi nepomáhá odpovědět na tři otázky. Fakta, ceny, varování a povinné informace nech, i když stojí slova, a pokud některý počet vzroste (třeba přibyla chybějící cena), napiš proč.

## Spusť počítání

Viditelný text každé verze ulož jako prostý text, jeden soubor na obrazovku a každý popisek tlačítka nebo odkazu na vlastní řádek. Složka `scripts/` je uvnitř složky tohoto skillu: skript volej plnou cestou z projektu uživatele, aby soubory zůstaly v projektu:

```bash
node <skill-dir>/scripts/screen-counts.mjs before.txt after.txt
```

Skript vypíše počet slov každé obrazovky a s čísly řádků označí žargon, samochválu a slabé popisky tlačítek (řádek, který obsahuje jen „Submit“, „Learn more“ apod.). Skončí s kódem 1, když v obrazovce „po“ zůstane označené slovo nebo slabý popisek (při jednom souboru, když ho má tento soubor). Delší přepis jen ohlásí, není to chyba. Počet slov ze skriptu použij v tabulce. Tlačítka, východy a kroky spočítej sám z obrazovky, protože z prostého textu nepoznáš, které řádky jsou tlačítka. Označené slovo nahraď faktem, který zastupovalo, ne synonymem.

**U českých textů** skript spočítá slova správně, ale seznamy žargonu, samochvály a slabých popisků má jen anglické. Česká slova projdi ručně: žargon a samochválu typu „bezproblémový“, „špičkový“, „inovativní“, „revoluční“ a popisky „Odeslat“, „Zjistit více“, „Klikněte zde“, „Začít“. Výsledek PASS u češtiny tedy neznamená, že text takové výrazy neobsahuje.

Metoda a kontrolní skript jsou upravené z projektu caveman-marketing týmu 5dive (MIT), přes příspěvek uživatele atorn8 v issue č. 893 původního repozitáře.
