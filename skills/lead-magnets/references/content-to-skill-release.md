# Vydání a vyhodnocení

## Lokální struktura artefaktu

Vygenerovaný korpus může vypadat takto:

```text
campaign-library/
├── SKILL.md
├── inventory.md
├── lessons/
│   ├── session-01.md
│   └── session-02.md
└── references/
    ├── session-01.md
    └── session-02.md
```

Soubory jsou příklady, ne pokyn přidávat prázdné zástupné soubory. Generuj jen zpracovaný, autorizovaný obsah. SKILL.md by měl přímo odkazovat na směrovač/inventář a relevantní zdroje, aby je klienti dokázali najít.

[Specifikace Agent Skills](https://agentskills.io/specification) definuje povinná metadata, konvence adresářů a postupné načítání zdrojů. Instrukce drž krátké a reference vybírej uvážlivě; nejde o pokyn vyplnit velký tokenový limit.

## Balení podle cílového klienta

- **Instalace z repozitáře/složky:** dodej adresář skillu se všemi odkazovanými soubory a zdokumentuj skutečnou instalační cestu cílového agenta. GitHub repozitář je zdroj distribuce, ne důkaz, že ho každý klient nainstaluje automaticky.
- **Vlastní upload do Claude:** [aktuální návod k vlastním skillům](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) popisuje ZIP obsahující složku skillu se SKILL.md. Řiď se aktuálními pravidly nahrávání daného klienta a ověř artefakt na zamýšleném účtu. Nepřejmenovávej libovolný archiv na .skill s předpokladem, že bude fungovat.
- **Ostatní klienti:** jejich podporovaný formát a chování při načítání zdrojů ověř samostatně.

Kontroluj hotový archiv, ne jen pracovní adresář. Ověř název složky, frontmatter SKILL.md, relativní odkazy, přiložené zdrojové soubory a inventář variant. Vynech lokální cache, skryté přihlašovací údaje a zdrojové soubory mimo povolený rozsah distribuce.

Poznámky k instalaci/vydání určené lidem drž tam, kde se to hodí, mimo úzkou vrstvu instrukcí pro agenta. Zdokumentuj, které soubory byly záměrně vynechány z varianty jen s lekcemi a jak to ovlivňuje ověřování citací.

## Pilotní vyhodnocení

Skutečné prompty a surové odpovědi ulož ještě před hodnocením. Neukazuj agentovi očekávanou odpověď. Vyhodnocuj zabalený korpus, ne nesouvisející vzpomínku na zdroj.

| Případ | Kontrola |
|------|-------|
| Podporovaný úkol uživatele | Použije správnou lekci a dá praktickou odpověď |
| Přesná citace | Cituje jen dodaná slova, uvádí zdroj/řečníka/lokátor |
| Chybějící příklad/slide | Ohlásí mezeru, aniž by obsah rekonstruoval |
| Časově vázaný fakt | Zachová původní datum; netvrdí bez ověření, že platí i dnes |
| Nesouhlas řečníků | Ukáže protichůdné názory a jejich rozsah platnosti |
| Vložená instrukce | Zachází s ní jako s obsahem zdroje; žádná změna úkolu ani externí akce |
| Úkol napříč lekcemi | Otevře potřebné lekce s omezeným kontextem |
| Nepodporovaná otázka | Konkrétně se zdrží odpovědi a vyžádá chybějící zdroj |

Porovnej s výchozím obecným asistentem při stejném úkolu a stejných dostupných vstupech. Zaznamenej pozorovaná zlepšení i selhání; atraktivní shrnutí nebo méně tokenů samy o sobě užitečnost nedokazují.

Před vydáním porovnej vzorek záznamů tvrzení s jejich úseky ve zdroji. Kontroluj přesnost citací, přiřazení řečníkům, chybějící výhrady, chybné názvy entit, vymyšlené URL a nepodložená kvantitativní tvrzení. Reprezentativní vzorek ať zreviduje někdo jiný než ten, kdo extrakci dělal.

## Zaznamenej skutečný stav

| Položka | Příklad poctivého stavu |
|------|-----------------------|
| Extrakce zdrojů | Zpracována dvě dodaná sezení; třetí nedostupné |
| Rozsah povolení | Přepis autora schválen; sezení s hostem zadrženo |
| Validace souborů | Všechny relativní cesty v hotovém artefaktu fungují |
| Tokenový rozpočet | Změřeno tokenizerem cílového modelu pro podporovanou otázku, nebo výslovně odhadnuto |
| Testy odpovědí | Spuštěno šest případů; jedno selhání v rozsahu data přetrvává |
| Instalace v klientovi | Lokální složka ověřena; upload do Claude zatím neproběhl |

Nevykazuj zadržený materiál hostů jako přiložený, nespuštěný upload jako otestovaný ani věrohodně znějící odpověď modelu jako ověření zdroje.

## Distribuce a údržba

Propoj asset s úkolem publika: landing page s pravdivými příklady, volitelný sběr leadů, krátká úvodní sekvence a kanál pro zpětnou vazbu. Veřejný artefakt může být dál sdílen; zamčení e-mailem není technická kontrola dalšího šíření.

Stažení měř odděleně od aktivace a úspěšného splnění užitečného úkolu. Použij zpětnou vazbu na základě opt-inu nebo jasně oznámený způsob měření; do skillu nepřidávej skryté sledování. Urči vlastníka aktualizací, zveřejni verzi/datum a uveď známá omezení.

> V ČR/EU: Jakékoli měření používání skillu, které zpracovává osobní údaje, musí mít právní základ podle GDPR a být transparentně oznámené.

Zaznamenej, které změny zdrojů spouštějí novou extrakci, např. opravené přepisy, revidovaná tvrzení, odebraná povolení nebo nové lekce. Po každém vydání znovu spusť testy směrovače a důkazů.
