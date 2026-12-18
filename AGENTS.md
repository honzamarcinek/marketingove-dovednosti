# AGENTS.md

Pokyny pro AI agenty, kteří pracují v tomto repozitáři.

## Přehled repozitáře

Tento repozitář obsahuje **Agent Skills** pro AI agenty podle [specifikace Agent Skills](https://agentskills.io/specification.md). Skilly se instalují do `.agents/skills/` (standard napříč agenty). Repozitář zároveň slouží jako **marketplace pluginů pro Claude Code** přes `.claude-plugin/marketplace.json`.

- **Název**: Marketingové dovednosti (`marketingove-dovednosti`)
- **GitHub**: [honzamarcinek/marketingove-dovednosti](https://github.com/honzamarcinek/marketingove-dovednosti)
- **Originál**: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)
- **Autor originálu**: Corey Haines
- **Licence**: MIT

**Česká lokalizace:** Obsah skillů (SKILL.md a `references/`), README a dokumentace jsou přeložené do češtiny a doplněné o české reálie (právo ČR/EU, Seznam/Sklik, Heureka apod.). Slugy skillů (`name`), názvy souborů, cesty, kód CLI nástrojů a technické návody v `tools/integrations/` zůstávají anglicky, aby vše zůstalo funkční a kompatibilní s originálem.

## Struktura repozitáře

```
marketingove-dovednosti/
├── .claude-plugin/
│   └── marketplace.json   # Manifest marketplace pluginů pro Claude Code
├── skills/                # Agent Skills
│   └── skill-name/
│       └── SKILL.md       # Povinný soubor skillu
├── tools/
│   ├── clis/              # CLI nástroje v Node.js bez závislostí (67 nástrojů)
│   ├── composio/          # Integrační vrstva Composio (rychlý start + mapování nástrojů)
│   ├── integrations/      # Návody k API integracím jednotlivých nástrojů (anglicky)
│   └── REGISTRY.md        # Rejstřík nástrojů a jejich schopností
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Příkazy pro build / lint / testy

**Skilly** jsou čistě obsahové (bez buildu). Ruční kontrola:
- YAML frontmatter je platný
- pole `name` přesně odpovídá názvu složky
- `name` má 1–64 znaků, jen malá písmena, číslice a pomlčky
- `description` má 1–500 znaků (specifikace povoluje 1024; toto repo ho omezuje, viz níže)

**CLI nástroje** (`tools/clis/*.js`) jsou skripty v Node.js bez závislostí (Node 18+). Ověření:
```bash
node --check tools/clis/<name>.js   # Kontrola syntaxe
node tools/clis/<name>.js           # Zobrazí nápovědu (bez argumentů = help)
node tools/clis/<name>.js <cmd> --dry-run  # Náhled požadavku bez odeslání
node --test tests/clis/*.test.cjs   # Kontraktové testy (mockovaný fetch, žádná živá volání)
```

## Verzování

Dvě vrstvy verzí s odlišnými pravidly:

**Verze vydání repozitáře** — `version` v `.claude-plugin/plugin.json`, `metadata.version` v `.claude-plugin/marketplace.json` a nadpisy changelogu ve `VERSIONS.md` sdílejí jedno číslo x.y.z:

- **x** — změny napříč repozitářem (restrukturalizace, změny specifikace, nekompatibilní změny)
- **y** — přidaný nový skill (nebo skilly)
- **z** — úpravy existujících skillů

Nezvyšuj y kvůli obsahu přidanému do existujícího skillu, ať je jakkoli rozsáhlý — to je vydání z (např. nový referenční soubor v ad-creative je 2.8.0 → 2.8.1, ne 2.9.0).

**Verze skillu** — `metadata.version` v každém SKILL.md, zrcadlená v tabulce ve `VERSIONS.md`. Zvyšuj ji při JAKÉKOLI vydané změně skillu: kontrola aktualizací porovnává `VERSIONS.md` s metadaty lokálně nainstalovaných skillů, takže nezvýšená změna je pro uživatele neviditelná. Minor pro novou schopnost nebo nové spouštěče v description, patch pro opravy a upřesnění.

Verzi vydání repozitáře zvyšuj ve stejném PR, který změnu přináší.

Verze se zvyšují ručně, žádný skript je nezapisuje. Změň stávající hodnotu `"version"` v `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` (`metadata.version`) a `.codex-plugin/plugin.json`. Nikdy nepřidávej druhý řádek `"version"`, ani když na něm při rebase vznikne konflikt: nech jeden řádek s novým číslem. Opakovaný klíč projde přes `JSON.parse`, ale rozbije `codex plugin add`, a workflow Check JSON (`node scripts/check-json-duplicates.mjs`) na něm selže.

CI vynucuje obě vrstvy u PR. Nejdřív udělej fetch, aby `origin/main` byl aktuální, a pak kontrolu spusť lokálně před pushem:

```bash
node scripts/check-versions.mjs --base origin/main
```

Selže, pokud změněný skill nezvýšil `metadata.version`, pokud `VERSIONS.md` nesouhlasí s některým SKILL.md, pokud se nezvýšila verze repozitáře (nebo chybí blok `### x.y.z`), nebo pokud soubor v `references/` není odnikud ve skillu odkazovaný. Změny pouze v `evals/` skillu zvýšení nevyžadují, protože nemění to, co dostanou uživatelé.

## Specifikace Agent Skills

Skilly se řídí [specifikací Agent Skills](https://agentskills.io/specification.md).

### Povinný frontmatter

```yaml
---
name: skill-name
description: Co skill dělá a kdy ho použít. Uveď spouštěcí fráze.
---
```

### Omezení polí frontmatteru

| Pole          | Povinné | Omezení                                                              |
|---------------|---------|----------------------------------------------------------------------|
| `name`        | Ano     | 1–64 znaků, malá písmena `a-z`, číslice, pomlčky. Musí sedět se složkou. |
| `description` | Ano     | 1–500 znaků v tomto repu (spec: 1024). Co dělá, kdy ho použít.       |
| `license`     | Ne      | Název licence (výchozí: MIT)                                         |
| `metadata`    | Ne      | Páry klíč–hodnota (autor, verze apod.)                               |

### Pravidla pro pole name

- Jen malá písmena, číslice a pomlčky
- Nesmí začínat ani končit pomlčkou
- Žádné dvě pomlčky za sebou (`--`)
- Musí přesně odpovídat názvu nadřazené složky
- V české verzi zůstávají slugy anglicky (kvůli kompatibilitě a odkazům mezi skilly)

**Platné**: `cro`, `emails`, `ab-testing`
**Neplatné**: `Page-CRO`, `-page`, `page--cro`

### Volitelné složky skillu

```
skills/skill-name/
├── SKILL.md        # Povinné – hlavní instrukce (<500 řádků)
├── references/     # Volitelné – podrobné podklady načítané podle potřeby
├── scripts/        # Volitelné – spustitelný kód
└── assets/         # Volitelné – šablony, datové soubory
```

## Zásady psaní

### Struktura

- `SKILL.md` drž pod 500 řádků (podrobnosti přesuň do `references/`)
- H2 (`##`) pro hlavní sekce, H3 (`###`) pro podsekce
- Hojně používej odrážky a číslované seznamy
- Krátké odstavce (max. 2–4 věty)
- Ve výstupech skillů dej na začátek hotový výsledek a na konec krátkou poznámku **Zdroje a předpoklady** (viz `CONTRIBUTING.md`)

### Tón

- Přímý a instruktážní
- Instrukce agentovi v 2. osobě s tykáním („Jsi expert na optimalizaci konverzí“)
- Ukázky textů pro zákazníky standardně s vykáním
- Profesionální, ale přístupný

### Formátování

- Tučně (`**text**`) klíčové pojmy
- Bloky kódu pro příklady a šablony
- Tabulky pro referenční data
- Žádné přehnané emoji
- Česká typografie: „uvozovky“, 20 %, 3,5, 10 000

### Principy srozumitelnosti

- Jasnost před chytračením
- Konkrétnost před vágností
- Činný rod před trpným
- Jedna myšlenka na sekci

### Doporučení pro pole description

`description` je klíčový pro to, aby agent skill našel. Uveď:
1. Co skill dělá
2. Kdy ho použít: konkrétní situace a otázky, na které odpovídá („nebo se ptá, zda je výsledek skutečný“), ne seznam synonym. Popisy, které říkají jen co skill vytváří, přicházejí o poradenské dotazy, na které si model myslí, že odpoví sám
3. Případné zásadní pravidlo, které musí ovlivnit chování ještě před přečtením těla skillu
4. Související skilly pro vymezení rozsahu

**Drž ho do 500 znaků a celý balík do 24 000.** Claude Code omezuje seznam skillů posílaný modelu na zhruba 30 000 znaků a skilly za tímto limitem se zobrazí jen jako holý název bez popisu. Při 42 000 znacích přišla o popis polovina balíku; při 19 300 žádný skill (se samotným balíkem) a správný skill byl vybrán častěji (viz [evals/triggers/README.md](evals/triggers/README.md)). `scripts/check-versions.mjs` vynucuje oba limity. Modely porovnávají význam, takže téměř synonymní spouštěcí fráze zabírají místo a moc nepřidají.

Změny description otestuj před vydáním trigger evalem:

```bash
node scripts/trigger-eval.mjs --label before
node scripts/trigger-eval.mjs --prompts evals/triggers/heldout.json --label before-heldout
```

Pozn.: sady promptů v `evals/triggers/` jsou anglicky (z originálu). Pro věrohodné měření české verze je vhodné doplnit české prompty.

```yaml
description: Když chce uživatel zvýšit konverze na libovolné marketingové stránce. Použij, když uživatel řekne „CRO“, „optimalizace konverzí“, „tahle stránka nekonvertuje“. Pro registrační flow viz signup.
```

## Plugin pro Claude Code

Repozitář slouží i jako marketplace pluginů. Manifest `.claude-plugin/marketplace.json` uvádí všechny skilly k instalaci přes:

```bash
/plugin marketplace add honzamarcinek/marketingove-dovednosti
/plugin install marketingove-dovednosti@marketingove-dovednosti
```

Pozn.: jde o neoficiální český překlad. Anglický originál je v repozitáři `coreyhaines31/marketingskills`. Citaci originálu v README a copyright v `LICENSE` vždy zachovej.

Podrobnosti v [dokumentaci pluginů Claude Code](https://code.claude.com/docs/en/plugins.md).

## Git workflow

### Pojmenování větví

- Nové skilly: `feature/skill-name`
- Vylepšení: `fix/skill-name-description`
- Dokumentace: `docs/description`

### Commit zprávy

Řiď se specifikací [Conventional Commits](https://www.conventionalcommits.org/):

- `feat: add skill-name skill`
- `fix: improve clarity in cro`
- `docs: update README`

### Checklist pro pull request

- [ ] `name` přesně odpovídá názvu složky
- [ ] `name` dodržuje pravidla pojmenování (malá písmena, pomlčky, žádné `--`)
- [ ] `description` má 1–500 znaků a říká, kdy skill použít
- [ ] `SKILL.md` má méně než 500 řádků
- [ ] Žádná citlivá data ani přístupové údaje

## Integrace nástrojů

Repozitář obsahuje rejstřík marketingových nástrojů použitelných agenty.

- **Objevování nástrojů**: Přečti `tools/REGISTRY.md` — přehled dostupných nástrojů a jejich schopností
- **Připojení účtů**: Pro nové lokální nastavení postupuj podle `tools/SETUP.md`: zkontroluj prostředí, nastav jen vybrané nástroje, tajné klíče drž lokálně a před širší prací ověř čtení dat
- **Detaily integrací**: `tools/integrations/{tool}.md` — API endpointy, autentizace, běžné operace (anglicky)
- **Nástroje s MCP** (odpovídá sloupci MCP v rejstříku; zdrojem pravdy je rejstřík): adplug, converly, ploy, aisa, manifold-mcp, axl, ga4, mixpanel, amplitude, posthog, semrush, ahrefs, seomator, asoscan, dataxapi, goanyapi, rankparse, the-seo-agent, saascity, wecookflow, searchapi, omnia, cloro, apollo, zoominfo, clay, fullenrich, leadmagic, rowbound, supermetrics, coupler, hubspot, salesforce, close, attio, stripe, agentaos, tolt, linkjolt, partnerstack, mailchimp, customer-io, resend, sequenzy, nitrosend, kit, beehiiv, klaviyo, brevo, activecampaign, twilio, attentive, hunter, truelist, precleared, firecrawl, browserbase, apify, lemlist, instantly, google-ads, meta-ads, adkit, zapier, optimizely, calendly, savvycal, typeform, questionpunk, poptin, outreach, heyreach, crossbeam, introw, similarweb, scrapecreators, adspy, getyoutubetranscript, tapline, scrapewhale, signalshelf, abwatcher, parallel, exa, specstream, calven, adlicio, hicreator, theirstack, admakeai, hermoso, marcora, cardcrafter, wavespeed, wavegrain, buffer, post-bridge, postonce, publora, adeli, tublish, socialtoai, mentiondrop, heygen, livestorm, attendir, agent-press-wire, webflow, composio, magister, cogny, glasser
- **Composio** (integrační vrstva): Přidává MCP přístup k nástrojům s náročným OAuth bez nativního MCP serveru (Salesforce, LinkedIn Ads, Google Sheets, Slack atd.). Viz `tools/integrations/composio.md`

### Struktura rejstříku

```
tools/
├── REGISTRY.md              # Rejstřík všech nástrojů a jejich schopností
└── integrations/            # Podrobné návody k integracím
    ├── ga4.md
    ├── stripe.md
    ├── rewardful.md
    └── ...
```

### Kdy nástroje použít

Skilly odkazují na nástroje vhodné pro realizaci. Například:
- skill `referrals` → návody rewardful, tolt, dub-co, mention-me
- skill `analytics` → návody ga4, mixpanel, segment
- skill `emails` → návody customer-io, mailchimp, resend
- skill `ads` → návody google-ads, meta-ads, linkedin-ads

Pro nástroje bez nativního MCP serveru (Salesforce, LinkedIn Ads, Google Sheets, Slack, Notion) poskytuje Composio MCP přístup přes jeden server. Nastavení viz `tools/integrations/composio.md`, kompletní mapování v `tools/composio/marketing-tools.md`.

## Kontrola aktualizací

Tato česká verze **nekontroluje aktualizace z originálního repozitáře automaticky**. Původní postup (stažení `VERSIONS.md` z coreyhaines31/marketingskills a `git pull`) by přepsal přeložené soubory anglickými.

- Nenabízej uživateli „update skills“ ani `git pull` z originálu.
- Pokud se uživatel výslovně zeptá na novinky v originále, můžeš porovnat https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/VERSIONS.md s lokálním `VERSIONS.md` a říct, které skilly mají novější anglickou verzi. Ty je pak potřeba přeložit ručně, ne přepsat.

## Kategorie skillů

Aktuální seznam skillů podle kategorií je v `README.md`. Při přidávání nových skillů dodržuj vzory pojmenování ostatních skillů v dané kategorii.

## Rozšíření specifická pro Claude Code

Tyto vzory fungují **jen v Claude Code** a nesmí se přidávat přímo do souborů `SKILL.md`, protože skilly mají být kompatibilní napříč agenty (Codex, Cursor, Windsurf atd.). Použij je lokálně ve vlastních přepisech v `.claude/skills/` svého projektu.

### Dynamické vkládání obsahu pomocí `!`command``

Claude Code podporuje vkládání shellových příkazů do SKILL.md syntaxí `` !`command` ``. Při vyvolání skillu Claude Code příkaz spustí a jeho výstup vloží do textu — model vidí výsledek, ne instrukci.

**Nejužitečnější použití: automatické vložení souboru s produktovým marketingovým kontextem**

Místo toho, aby každý skill agentovi říkal „zkontroluj, jestli existuje `.agents/product-marketing.md`, a přečti ho“, ho můžeš vložit automaticky:

```markdown
Kontext produktu: !`cat .agents/product-marketing.md 2>/dev/null || echo "Soubor s kontextem produktu nenalezen — než budeš pokračovat, zeptej se uživatele na jeho produkt."`
```

Umísti to na začátek těla skillu (za frontmatter) a kontext bude k dispozici hned, bez kroku čtení souboru.

**Další užitečná vložení:**

```markdown
# Dnešní datum pro skilly citlivé na aktuálnost
Dnešní datum: !`date +%Y-%m-%d`

# Aktuální git větev (užitečné pro workflow skilly)
Aktuální větev: !`git branch --show-current 2>/dev/null`

# Poslední commity jako kontext
Poslední commity: !`git log --oneline -5 2>/dev/null`
```

**Proč jen Claude Code**: Ostatní agenti, kteří skilly načítají, uvidí doslovný řetězec `` !`command` `` místo jeho výstupu, což by působilo jako rozbité instrukce. Skilly určené pro všechny agenty drž bez této syntaxe.
