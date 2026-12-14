# ZIP archivy jednotlivých skillů v releasech

Release assety nabízejí cestu ke stažení pro lidi, kteří používají Claude bez agenta v terminálu. Každý ZIP obsahuje jednu pojmenovanou složku skillu, jeho instrukce, autorské references/scripts/assets a MIT licenci repozitáře. Evaly, cache, nesledované soubory a zbytek repozitáře jsou vynechány.

## Použití release assetu v Claude

1. Otevři [nejnovější release](https://github.com/honzamarcinek/marketingove-dovednosti/releases/latest) a vyber `<name>-claude-web.zip` pro úkol, který potřebuješ. `claude-web-manifest.json` uvádí skilly vynechané proto, že jejich krátké popisy čekají na kontrolu; source ZIP vynechaného skillu nenahrazuje webový upload.
2. Před zapnutím si projdi instrukce skillu a případné skripty.
3. V Claude otevři **Customize → Skills → + Create skill → Upload a skill** a vyber ZIP. Tvůj účet nebo organizace musí povolovat skilly a spouštění kódu.
4. Zapni skill a vyzkoušej úkol, který odpovídá jeho popisu. Ověř, že Claude používá zamýšlený skill a zdroje.

ZIP má strukturu s jednou složkou podle [průvodce vlastními skilly v Claude](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills). Nahráním do živého účtu ověřen nebyl. Dostupná oprávnění účtu, limity nahrávání a chování při vyvolání je stále potřeba ověřit v cílovém klientovi. Přípona `.skill` není vyžadována a tento builder netvrdí, že je kompatibilní.

Instalace jednoho archivu nenainstaluje další skilly, lokální CLI nástroje, MCP servery, přihlašovací údaje ani marketingový kontext. Instrukce k souvisejícím skillům a nástrojům zůstávají závislostmi. Pokud potřebuješ celou knihovnu a lokální nástroje, použij stávající [možnosti instalace přes terminál](../README.md#instalace). API skilly mají oddělené prostředí pro spouštění a nemohou volat živá externí API; nepředpokládej, že ti tyto archivy takovou schopnost dají.

## Tři explicitní cíle

- **`source`**: `<name>-source.zip` zachovává původní `SKILL.md` a bajty zdrojů. Jeho dlouhý zdrojový popis může překročit zdokumentovaný limit metadat Claude web; tento cíl se neprezentuje jako upload připravený pro web.
- **`perplexity`**: `<name>-perplexity.zip` zachovává původní `SKILL.md` a zdroje, ale umísťuje je do kořene archivu, jak to Perplexity Computer vyžaduje pro **Plugins → Add custom → Skill → Upload skill**. Build selže, pokud skill překročí zdokumentované limity Perplexity (100 souborů, 20 MB po rozbalení, popis 1 024 znaků; [centrum nápovědy](https://www.perplexity.ai/help-center/en/articles/13914413-how-to-use-computer-skills), ověřeno 27. 10. 2026).
- **`claude-web`**: `<name>-claude-web.zip` mění pouze řádek YAML `description` a používá zkontrolovaný záznam ze `scripts/claude-web-descriptions.json`. Tělo markdownu, ostatní metadata a všechny zabalené zdroje zůstávají beze změny. Krátký popis mění formulace pro objevení skillu; zkontroluj ho, místo abys předpokládal, že původní seznam spouštěčů přežije doslova.

Aktuální webový průvodce uvádí limit popisu 200 znaků, zatímco [specifikace Agent Skills](https://agentskills.io/specification) a [průvodce API](https://platform.claude.com/docs/en/build-with-claude/skills-guide) povolují 1024. Přepisy jsou explicitní, ne automatické zkracování. Každý přepis ukládá hash původního popisu; změněné spouštěče vyžadují novou kontrolu.

## Lokální build

Jediné požadavky na build jsou Python 3 a Git. Buildy čtou sledované zdroje ze zmrazeného commitu, nikdy ne neuložené nebo nesledované pracovní soubory:

```bash
python3 scripts/package_skills.py --target source --skill cro --output /tmp/marketing-skill-zips
python3 scripts/package_skills.py --target claude-web --skill cro --output /tmp/marketing-skill-zips
python3 scripts/package_skills.py --target source --ref v2.11.18 --output /tmp/marketing-release-zips
python3 -m unittest discover -s tests -p test_skill_packaging.py -v
```

Vynech `--skill`, chceš-li vybrat všechny skilly, nebo ho opakuj pro podmnožinu. Striktní webový build odmítne chybějící, příliš dlouhé nebo zastaralé přepisy popisů ještě před zápisem artefaktů. Pro release použij čerstvou výstupní složku; staré soubory z předchozích výběrů se automaticky nemažou.

Release workflow pro webový cíl výslovně používá `--mapped-only`. Nové skilly bez přepisu a skilly, jejichž zdrojové spouštěče se změnily, se z tohoto cíle vynechají a důvody se uvedou v manifestu, v nově vytvořených poznámkách k releasu a v souhrnu workflow. Source ZIPy stále obsahují všechny skilly. Neplatné zkontrolované přepisy (například delší než 200 znaků) build shodí. Nesouvisející releasy tak dál fungují a neúplný webový katalog je přitom vidět. Správce může přepis přidat nebo upravit až po kontrole aktuálního znění spouštěčů a pak aktualizovat jeho `source_description_sha256` z dekódovaného zdrojového popisu.

Při opakovaném spuštění workflow zabalí zmrazený commit existujícího tagu a nahradí jen pojmenované ZIP/manifest assety. Poznámky existujícího releasu zachová, místo aby přepsal redakční změny; v takovém případě je autoritativním přehledem vynechaných skillů přiložený manifest. Žádný tag se nepřesouvá a lokální builder neprovádí žádný upload ani operaci s releasem.

Manifesty zaznamenávají zdrojový commit, SHA-256 archivu, hashe původních i zabalených souborů, přesné změny popisů a počty nekomprimovaných bajtů. Výchozí limit 30 000 000 bajtů na balíček je lokální pojistka buildu, **ne ověřený limit pro upload do Claude web**. Zdokumentovaný limit API je samostatný. Po ověření požadavků cílového klienta můžeš lokální limit změnit pomocí `--max-uncompressed-bytes`.

Pořadí v archivu, časová razítka a režimy souborů jsou pevně dané, aby byly buildy ve stejném prostředí Python/zlib opakovatelné. Režimy spustitelných skriptů se zachovávají. Symbolické odkazy a nebezpečné cesty ke zdrojům se odmítají, nesledují se. Build ani testy skill nenahrávají ani nespouštějí žádný marketingový nástroj.
