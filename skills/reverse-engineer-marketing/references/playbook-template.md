# Šablona playbooku

Hlavní výstup rozboru, `teardowns/<target>/playbook.md`. Režim Quick používá stejné sekce, zkrácené: pět postupů, jen hlavní zjištění, bez sekce o obsahu.

---

```markdown
# [Cíl]: Jak vyrostl, [měsíc rok] až [měsíc rok]

Pro [firma uživatele], [datum]. Sestaveno z veřejných důkazů; bez jakéhokoli spojení s [Cíl].
Štítky: Observed (prolinkovaný důkaz), Inferred (vyvozeno z důkazů), Not found (nenalezeno).

## Ve zkratce

- **Křivka:** [~X → ~Y návštěv měsíčně, dodavatel, datum stažení]. Inflexní bod: [měsíc/měsíce].
- **Shodovalo se s růstem:** [hlavní 1–3 shluky, každý jedním řádkem, s nárůstem]
- **Tvoje největší mezera:** [jeden řádek]
- **Začni tento týden:** [postup č. 1 jedním řádkem]

## Scorecard

| Metrika | Hodnota | Zdroj a datum |
|---|---|---|
| Měsíční návštěvy (stejný dodavatel jako u křivky) | | |
| Podíl brandu na návštěvnosti z vyhledávání | | |
| Podíl hlavní rodiny stránek na nebrandové návštěvnosti | | |
| Citace v AI nebo podíl hlasu | | |
| Odkazující domény (a změna, pokud ji nástroj má) | | |
| Dosavadní náklady na data | | |

Když nástroj nebyl připojený, napiš `unavailable`. Číslo si nevymýšlej.

## Křivka a kroky

[Graf nebo tabulka křivky po měsících s každým krokem připíchnutým k jeho měsíci]

| Datum | Kanál | Krok | Dosah | Nárůst (návštěvy / brand) | Štítek |
|---|---|---|---|---|---|

## Funnel

| Fáze | Co dělá [Cíl] | Štítek + odkaz |
|---|---|---|
| Akvizice | [rodiny ve vyhledávání, AI odpovědi, placené sítě, sociální sítě, PR] | |
| Aktivace | [způsob registrace, první akce, čas do prvního výsledku] | |
| Tržby | [tarify, pravidlo trialu, změny ceníku a data] | |
| Doporučení | [odznaky, sdílené výstupy, pozvánky, affiliate program] | |
| Signály udržení | [lifecycle nástroje, kadence changelogu] | |
| Nábor | [kanály, které se škálují] | |

## Rodiny stránek

| Rodina | Jak stránky vznikají | Podíl | Hlavní URL | Před, nebo po inflexi |
|---|---|---|---|---|
| [např. /templates/*] | [psané jednotlivě, nebo jedna šablona plněná z datové sady] | [podíl nebrandové návštěvnosti nebo klíčových slov] | | [před, nebo po inflexním bodu] |

Otevři hlavní stránku tří rodin s největší nebrandovou návštěvností a řekni, jak je každá postavená. Pokud není připojený SEO nástroj, vypiš rodiny ze `site` a podíly označ jako nedostupné.

## Nejsilnější odkazy

| Typ stránky | Co to je | Odkazující domény | Ukázkové URL |
|---|---|---|---|
| [nástroj, report, rodina šablon nebo jedna citovaná stránka] | | [kolik z nejsilnějších odkazujících domén na ni míří] | |

Vypiš jen typy mimo homepage, které stále přitahují silné odkazy. Pokud není připojený zdroj backlinků, označ tuto sekci jako nedostupnou a nevymýšlej počty.

## Uvnitř produktu

| Krok | Co jsme viděli | Screenshot |
|---|---|---|
| Registrace | | `inside/screens/01-...png` |
| První výsledek | [minuty, kroky] | |
| E-maily | [n e-mailů za 30 dní; vzorec po dnech] | `inside/emails.csv` |
| Zeď upgradu | | |
| Tok zrušení | [záchranné nabídky] | |
| Prodej | [rezervační nástroj, doba odezvy, kadence follow-upů] | |
| Sonda chatu | [jejich odpověď na „čím se lišíte od nás?“, doslova] | |

## Co říká tým

| Kde zaznělo | Kdo | Tvrzení (reported) | Přibližně kdy | Odpovídá datům? | Odkaz |
|---|---|---|---|---|---|

## Skryté signály

- **Infrastruktura:** [poštovní nástroje, ověření, nové subdomény s daty]
- **Posuny positioningu:** [změny titulku po měsících]
- **Zavádění stránek:** [růst sitemapy a data prvního výskytu rodin]
- **Placená propagace:** [sponzoring, affiliate, kupóny, akce]
- **Počítadla:** [skoky v recenzích, zápisy na marketplacech, velikost komunity]

## Obsah

### [Kanál]
- **Vzorek:** [n příspěvků, časové rozpětí]
- **Co mají vítězové společného:** [spočítané znaky, horní třetina vs. dolní třetina]
- **Styl značky:** [barvy s hex, písmo, šablony]
- **Vzorce:** [šablony k vyplnění, každá s jedním skutečným příkladem]
- **Kontaktní arch:** [odkaz]

## Tvoje mezera

| Fáze funnelu | [Cíl] | Ty | Mezera |
|---|---|---|---|

[Poznamenej, zda jde o porovnání odhad vs. odhad, nebo se používají tvoje vlastní data.]

## Co se nepřenese

- **Brandové vyhledávání:** [podíl na návštěvnosti nebo na hlavních klíčových slovech, zdroj, datum]. Není to postup.
- **Nastřádané odkazy nebo stáří:** [odkazující domény a případné stáří či trend, který nástroj poskytuje]. Není to postup.
- **Další výhody, které nemáš:** [publikum, investice, sláva zakladatele, exkluzivní distribuce].

Tyto položky do seznamu postupů nepatří. Konkrétní postupy, které selhávají z jiných důvodů, patří do Postupů k přeskočení.

## Postupy

### 1. [Název postupu]
- **Důkaz:** [Observed/Inferred, odkazy; před, nebo po inflexním bodu; nárůst]
- **Tvoje mezera:** [z tabulky mezer]
- **Spusť pomocí:** [skill] · **Udržuj pomocí:** [smyčka, nebo „jednorázově“]
- **Náročnost:** [den / týden / čtvrtletí] · **První výsledek:** [čas] · **Sleduj:** [metrika] · **Náklady na vyzkoušení:** [Kč]
- **Prompt:**
  > Použij skill [skill]. [Důkaz v jedné větě.] [Verze uživatele, konkrétně.] [Vzorec nebo styl značky, u obsahových postupů.] [Metrika a kdy ji zkontrolovat.]

## Postupy k přeskočení

- **[Postup]:** [proč: slabé důkazy, nebo stál na něčem, co nemáš]

## Start na 14 dní

| Den | Udělej | Skill |
|---|---|---|
| 1 | | |
| 14 | Zkontroluj [metrika] | |

## Poznámky k metodě

- **Zdroje a data stažení:**
- **Blokované nebo nedostupné:**
- **Nepřečtené obrázky:**
- **Vytvořené účty a rezervovaná dema:** [s daty, pod čím jménem]
- **Tvrzení Inferred:**
- **Náklady na data:** [celkem a po fázích]
```

---

## Šablona reportu Watch

`teardowns/<target>/watch-<YYYY-MM>.md`:

```markdown
# [Cíl]: Nové kroky, [měsíc rok]

Porovnáno se záznamem z [předchozí datum].

| Datum | Kanál | Krok | Štítek + odkaz | Mění postup? | Předat |
|---|---|---|---|---|---|

[Nebo: „Tento měsíc žádné nové kroky.“]
```

## Slabé vs. silné postupy

| Slabé | Silné |
|---|---|
| „Víc publikovat na LinkedInu“ | „Použij skill social: každé pondělí publikuj týdenní počet registrací jako kartu s jedním číslem, formát, který stojí za 6 z 8 nejlepších příspěvků [Cíl] na LinkedInu“ |
| „Dělat SEO“ | „Použij skill programmatic-seo: postav stránky `/templates/[use-case]`, rodinu, která nese ~41 % nebrandové návštěvnosti [Cíl]“ |
| „Udělat to virální“ | „Použij skill referrals: na výstupy z bezplatného tarifu přidej odstranitelný odkaz ‚Vytvořeno pomocí [Produkt]‘, mířící na registrační stránku, která otevře stejnou šablonu“ |
