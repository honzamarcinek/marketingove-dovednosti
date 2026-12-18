# Open Knowledge Format (OKF)

Markdownová specifikace Googlu ve verzi v0.1 pro reprezentaci obsahu webu jako balíčku čitelného pro agenty. Představena na [blogu Google Cloud](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) 12. 6. 2026 a dodávána jako součást Knowledge Catalogu.

## Obsah

- [Co to je](#co-to-je)
- [Poctivé rámování](#poctivé-rámování)
- [Co dnes dělá pro AI vyhledávání](#co-dnes-dělá-pro-ai-vyhledávání)
- [Kam OKF zapadá ve vrstvách čitelných pro agenty](#kam-okf-zapadá-ve-vrstvách-čitelných-pro-agenty)
- [Jak ho nasadit](#jak-ho-nasadit)
- [Hosting a objevování](#hosting-a-objevování)
- [Kdy to vynechat](#kdy-to-vynechat)
- [Co sledovat](#co-sledovat)

## Co to je

OKF je adresář vzájemně prolinkovaných markdownových souborů. Každý soubor má:

- Blok YAML frontmatteru (`type` povinné; `title`, `description`, `resource`, `tags`, `timestamp` doporučené)
- Standardní markdownové tělo
- Standardní markdownové odkazy na další soubory v balíčku (které specifikace chápe jako vztahy mezi koncepty)

Volitelný `index.md` vypisuje soubory pro postupné odhalování. Balíček lze distribuovat jako git repozitář (doporučeno), tarball/zip nebo podadresář většího repozitáře.

[Celá specifikace](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/HEAD/okf/SPEC.md) se vejde na jednu stránku. Repozitář je pod `GoogleCloudPlatform` (upozornění „not an official Google product“ je standardní boilerplate Googlu pro open source, ne popření — objevuje se na většině open-source repozitářů Googlu včetně jejich hlavního repozitáře s ukázkami AI).

### Minimální soubor s konceptem

```markdown
---
type: Article
title: Jak připojit MCP server Ahrefs k Manusu
description: Oficiální MCP servery, proč se nepřipojily, a jak to opravit.
resource: https://yoursite.com/blog/ahrefs-mcp-manus/
tags: [mcp, ahrefs]
---

# Jak připojit MCP server Ahrefs k Manusu

Tělo článku jako čistý markdown.
```

Přidej `index.md`, který vypíše všechny soubory, aby agent viděl tvar balíčku dřív, než otevře jednotlivé soubory — a to je celý formát.

## Poctivé rámování

**Google vytvořil OKF pro datové týmy, které sdílejí katalogová metadata** — tabulky v BigQuery, API endpointy, metriky, playbooky. Většina příkladů ve specifikaci jsou artefakty datových týmů, ne blogové články. Rámování v blogovém příspěvku Googlu: „zlepšit sdílení dat“ a „standardizovaná dokumentace“ pro spolupráci napříč týmy.

Nasměrovat OKF na marketingový web je **chytré přepoužití**, které zpopularizoval [Suganthan Mohanadasan](https://suganthan.com/blog/open-knowledge-format/). Je to legitimní use case formátu, ale ne ten primární od Googlu. Když to vysvětluješ zakladatelům nebo marketingovým týmům, rámuj to přesně.

## Co dnes dělá pro AI vyhledávání

Nic okamžitého. Zatím nic neprochází web kvůli OKF balíčkům — specifikace je pár týdnů stará, žádný AI vyhledávač neoznámil integraci a Knowledge Catalog načítá balíčky jen pro datové týmy platících enterprise zákazníků.

Ber OKF jako **registraci na úrovni protokolu** — sázku stejného tvaru, jakou byla před deseti lety raná adopce `schema.org`. Schématu trvalo skoro deset let, než se vyplatilo; lidé, kteří ho nasadili brzy, jsou za to dodnes rádi.

Vedlejší přínos, který se vyplatí už dnes: **generování balíčku je samo o sobě auditem interního prolinkování**. Suganthanův nástroj vykreslí každou stránku jako uzel a každý interní odkaz jako hranu, takže izolované a osiřelé stránky jsou vidět na první pohled.

## Kam OKF zapadá ve vrstvách čitelných pro agenty

| Vrstva | Účel |
|---|---|
| `sitemap.xml` | Říká crawleru, které URL existují |
| `robots.txt` (s pravidly pro AI boty) | Povoluje nebo blokuje AI crawlery |
| `llms.txt` | Navádí agenta na hrstku stránek, které chceš mít přečtené nejvíc |
| `/pricing.md` | Strukturované ceny pro srovnání ze strany agentů-kupujících |
| **Balíček `/okf/`** | Předává samotný obsah jako vzájemně prolinkované koncepty |
| Schema markup | Strukturovaná data pro jednotlivé stránky (Article, Organization, Product atd.) |

Vrstvy se doplňují, nekonkurují si. `llms.txt` je rozcestník, OKF je knihovna.

## Jak ho nasadit

Tři možnosti seřazené podle náročnosti:

### 1. Suganthanův bezplatný webový nástroj (doporučeno pro většinu webů)

[suganthan.com/okf-generator](https://suganthan.com/okf-generator/) — vložíš URL nebo sitemapu, projde až 100 stránek a vrátí balíček ke stažení. Navíc vykreslí výsledný graf stránek, takže před publikací odhalíš nepropojené stránky.

### 2. Plugin pro WordPress (čeká na schválení na wp.org)

Suganthanův plugin (zdarma, GPL, v době psaní čekající na schválení na wp.org) se nainstaluje za minutu, servíruje balíček na `/okf/` a přestaví ho při každé publikaci nebo úpravě, takže zůstává synchronizovaný. Přímý odkaz ke stažení je v [jeho blogovém článku](https://suganthan.com/blog/open-knowledge-format/). Vyžaduje WordPress 6.0+ a PHP 7.4+. Jen pro čtení — nikdy neupravuje příspěvky ani nastavení.

### 3. Ručně

Prakticky jen pro hrstku stránek. Každý článek se stane markdownovým souborem s frontmatterem, který ručně prolinkuješ. Pro celý web utrpení.

## Hosting a objevování

Balíček servíruj na `yoursite.com/okf/`, počínaje `yoursite.com/okf/index.md`:

- **Statické hostingy / Cloudflare**: přetáhni a pusť
- **WordPress**: servírování obstará Suganthanův plugin
- **Statické weby s vlastními cestami**: nahraj adresář do `/okf/`
- **Uzavřené platformy (Wix, Squarespace, většina page builderů; v ČR typicky i hostované e-shopové platformy jako Shoptet — ověř, zda povolují vlastní cesty)**: soubory na vlastních cestách většinou servírovat nejde — OKF úplně vynech

Jakmile balíček běží, přidej do `llms.txt` řádek, který na něj odkazuje, aby agenti, kteří čtou `llms.txt` (dnes), mohli balíček objevit (později).

## Kdy to vynechat

- Web má <10 stránek — režie převýší přínos
- Web je na uzavřené platformě, která nepovoluje vlastní cesty
- Neudržuješ `llms.txt`, schema markup ani jiné strojově čitelné soubory (OKF se s nimi sčítá; samo o sobě nedělá nic)
- Nemůžeš si vyhradit 30 minut za čtvrtletí na obnovu balíčku při změnách obsahu

## Co sledovat

OKF je v0.1, pár týdnů staré. Stojí za sledování, ne za posedlost:

- Zda Google oznámí podporu OKF v AI Overviews / Knowledge Graphu (zatím žádný signál)
- Zda vyhledávače mimo Google (ChatGPT, Perplexity, Claude) oznámí čtení OKF
- Zda se specifikace posune na v1.0 (před verzí 1.0 jsou možné nekompatibilní změny)
- Zda Knowledge Catalog přidá veřejné endpointy pro načítání
- Signály adopce — vyhledej na GitHubu `okf/index.md` a uvidíš, kdo balíčky nasazuje
