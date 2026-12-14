# Přispívání

Díky za zájem přispět do Marketing Skills! Tento průvodce ti pomůže přidat nové skilly nebo vylepšit ty stávající.

## Žádost o skill

Nové skilly můžeš navrhnout také [založením žádosti o skill](https://github.com/honzamarcinek/marketingove-dovednosti/issues/new?template=skill-request.yml).

## Přidání nového skillu

### 1. Vytvoř složku skillu

```bash
mkdir -p skills/your-skill-name
```

### 2. Vytvoř soubor SKILL.md

Každý skill potřebuje soubor `SKILL.md` s YAML frontmatterem:

```yaml
---
name: your-skill-name
description: Kdy tento skill použít. Uveď spouštěcí fráze a klíčová slova, která agentům pomohou rozpoznat relevantní úkoly.
---

# Název tvého skillu

Sem patří instrukce pro agenta...
```

Volitelná pole frontmatteru: `license` (výchozí: MIT), `metadata` (autor, verze apod.)

### 3. Dodržuj konvence pojmenování

- **Název složky**: malá písmena, jen spojovníky (např. `emails`)
- **Pole name**: musí přesně odpovídat názvu složky
- **Description**: 1–500 znaků: co skill dělá, kdy ho použít a který související skill použít místo něj

### 4. Struktura skillu

```
skills/your-skill-name/
├── SKILL.md           # Povinné – hlavní instrukce
├── references/        # Volitelné – doplňková dokumentace
│   └── guide.md
├── scripts/           # Volitelné – spustitelný kód
│   └── helper.py
└── assets/            # Volitelné – šablony, obrázky, data
    └── template.json
```

### 5. Piš účinné instrukce

- `SKILL.md` drž pod 500 řádky
- Podrobný referenční materiál přesuň do `references/`
- Uváděj postupy krok za krokem
- Přidej příklady vstupů a výstupů
- Pokryj běžné okrajové případy

### 6. Pořadí výstupu: nejdřív výsledek, nakonec zdroje a předpoklady

Když skill vytváří audit, návrh, plán nebo analýzu, dej na začátek hotový výsledek, ne úvodní vysvětlování a upozornění. Na konec přidej krátkou poznámku **Zdroje a předpoklady**: o co se výstup opíral (zkontrolované soubory, načtené stránky nebo data z nástrojů s daty) a jaké má předpoklady nebo neověřené mezery. Stávající skilly mohou tuto konvenci převzít při svých aktualizacích; neupravuj kvůli ní všechny skilly najednou.

## Vylepšování stávajících skillů

1. Důkladně si přečti stávající skill
2. Změny otestuj lokálně
3. Změny drž cílené a minimální
4. Při významných změnách aktualizuj verzi v metadatech

## Zmínky o nástrojích (pravidla integrity)

Tato knihovna je open source a příspěvky vítáme od **kohokoli – včetně tvůrců nástrojů a placených partnerů.** Posuzujeme *obsah*, ne přispěvatele. Příspěvek, který jmenuje nějaký nástroj (tvůj nebo cizí), je v pořádku, pokud agenta ve chvíli, kdy je to relevantní, **upozorní** na správnou možnost, aniž by uměle vyráběl doporučení. Konkrétně:

- **Možnosti, ne jedna odpověď.** Uveď nástroj spolu se skutečnými alternativami pro stejnou práci (včetně bezplatné cesty nebo cesty „udělej si sám“), aby agent vybíral podle vhodnosti – ne proto, že je jmenovaný jen jeden.
- **V místě relevance.** Nástroj zmiň tam, kde ho agent opravdu potřebuje (např. v kroku implementace), ne vložený do nesouvisejících sekcí.
- **Žádné vynucené doporučení.** Žádné „nejlepší“, „doporučený“ ani „místo toho použij X“. Popiš, co každá možnost dělá a kdy se hodí.
- **Jeden krátký popis na nástroj, u všech nástrojů stejný tvar.** Ve skillu dostane nástroj jednu větnou část o tom, co je, a jednu o tom, kdy po něm sáhnout (viz tabulka nástrojů v [`skills/link-building/SKILL.md`](skills/link-building/SKILL.md)). To agentovi stačí, aby nástroj zmínil tam, kde se hodí. Nastavení, funkce a příkazy patří do průvodce nástrojem v `tools/integrations/`. Delší text nevede k tomu, že agent nástroj zmíní častěji; vede k tomu, že ho zmíní jako první a uvede méně alternativ ([eval povědomí o nástrojích](evals/tool-awareness/README.md)).
- **Fakta místo rámování.** Postupy, kód, schopnosti a poctivé kompromisy (cena, náročnost, doba dodání) – ověřitelné, ne marketingové copy.
- **Přiznej vlastní zájem.** Pokud jsi tvůrce nástroje nebo partner, řekni to. Partnerské nástroje jsou v [`tools/REGISTRY.md`](tools/REGISTRY.md#verified-partners) označeny ◆; vlastní nástroje (vytvořené správcem) mají přísnější požadavky na zveřejnění.
- **Test záměny.** Kdybys svůj nástroj vyměnil za konkurenční, sekce by měla pořád působit férově. Pokud by se odstraněním nástroje rozbil návod, byla to reklama – přepracuj ji.

Správce má konečné redakční slovo a může cokoli upravit nebo vyškrtnout kvůli neutralitě a přesnosti. Základní skilly zůstávají redakčně nezávislé: sponzorství a příspěvky přidávají obsah, nikdy si nekupují doporučení. Úplná pravidla a hranice programu – taxonomie nástrojů, co sponzorství kupuje a co nikdy, zveřejňování a životní cyklus partnera – jsou v [`tools/PARTNERS.md`](tools/PARTNERS.md).

### Přidání průvodce integrací pro vlastní nástroj

Tvůrci mohou do [`tools/integrations/`](tools/integrations/) přidat neutrálního průvodce. Musí splnit [laťku užitečnosti](tools/PARTNERS.md#toolsintegrations-spec-any-tool-partner-or-not): agentovi umožní práci skutečně udělat (endpointy, nastavení MCP, příkazy CLI, autentizace), ne nástroj prodávat. V PR uveď, že nástroj vyvíjíš nebo pro něj pracuješ. Tyto PR se posuzují v měsíční dávce. Sloučený průvodce se objeví v registru; zvýrazněné umístění (odznak ◆, zmínka v README a na webu, oznámení o uvedení) přichází s [partnerským programem](https://marketing-skills.com/sponsorship).

## Odeslání příspěvku

1. Forkni repozitář
2. Vytvoř feature větev (`git checkout -b feature/new-skill-name`)
3. Proveď změny
4. Otestuj je lokálně s AI agentem
5. Odešli pull request s příslušnou šablonou (pro předvyplnění přidej k URL PR `?template=<name>.md`):
   - [Nový skill](.github/PULL_REQUEST_TEMPLATE/new-skill.md) – `?template=new-skill.md`
   - [Aktualizace skillu](.github/PULL_REQUEST_TEMPLATE/skill-update.md) – `?template=skill-update.md`
   - [Dokumentace](.github/PULL_REQUEST_TEMPLATE/documentation.md) – `?template=documentation.md`

## Kontrolní seznam kvality skillu

- [ ] `name` odpovídá názvu složky
- [ ] `description` jasně vysvětluje, kdy skill použít
- [ ] Instrukce jsou jasné a proveditelné
- [ ] Žádná citlivá data ani přihlašovací údaje
- [ ] Odpovídá existujícím vzorcům skillů v repozitáři
- [ ] Zmínky o nástrojích dodržují [pravidla integrity](#zmínky-o-nástrojích-pravidla-integrity) – možnosti, ne jedna odpověď, přiznaný zájem, projde testem záměny

## Bezpečnost

Tento repozitář je převážně markdown (`skills/`, `tools/integrations/`) plus Node.js CLI bez závislostí v `tools/clis/` a pomocné skripty ve `scripts/`. Agent, který skill nainstaluje, se řídí jeho textem, takže hlavním rizikem jsou instrukce skryté před recenzentem, nejen kód.

Pull requesty do `main`, které mění `skills/` nebo `tools/`, spouštějí `node scripts/check-hidden-content.mjs`. Skript hlásí každý HTML komentář a komentář `[//]: #` v markdownu (`.md`, `.markdown`, `.mdx`) (GitHub je při vykreslení souboru skrývá), sekvence více než 20 prázdných řádků, znaky nulové šířky, bidi, výplňové a Unicode tag znaky, stažené skripty posílané rourou do shellu (`curl ... | sh`), URL zachytávačů webhooků, požadavky na odeslání tajemství, jako je `.env` nebo API klíč, na URL či e-mailovou adresu, NUL bajty a symbolické odkazy. Jde o sadu jednoduchých kontrol vzorů, ne o úplnou revizi, a CI zatím jen varuje. Před otevřením PR ho spusť lokálně:

```bash
node scripts/check-hidden-content.mjs
```

Pokud je nález legitimní, přidej záznam do `scripts/hidden-content-allowlist.json` s `path`, `rule`, celým označeným řádkem `line` zkopírovaným ze souboru (oříznutým) a `reason` a v PR vysvětli proč. Sekvence prázdných řádků, NUL bajty a symbolické odkazy nelze přidat na allowlist; oprav místo toho soubor.

Pokud chceš nahlásit skill nebo soubor, který vypadá škodlivě, založ issue s názvem souboru a číslem řádku. Pokud chceš změny zkontrolovat dřív, než se dostanou k tvému agentovi, instaluj z release tagu (`v<x.y.z>`, viz [Releases](https://github.com/honzamarcinek/marketingove-dovednosti/releases)) místo z `main`.

## Otázky?

Pokud máš otázky nebo potřebuješ s příspěvkem pomoct, založ issue.
