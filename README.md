# Marketingové dovednosti pro AI agenty

> **Neoficiální český překlad.** Vychází z projektu [Marketing Skills](https://github.com/coreyhaines31/marketingskills), jehož autorem je [Corey Haines](https://corey.co?ref=marketingskills), a je šířený pod stejnou licencí [MIT](LICENSE). Texty jsou přeložené a lehce přizpůsobené českému trhu (GDPR, zákon č. 480/2004 Sb., Seznam/Sklik, Heureka apod.). Názvy skillů, příkazy a cesty zůstávají shodné s originálem. Podrobnosti najdete v části [Původ a licence](#původ-a-licence).

Sbírka skillů pro AI agenty zaměřených na marketingové úkoly. Vznikla pro technicky zdatné marketéry a zakladatele, kteří chtějí, aby jim AI agenti pro programování pomáhali s optimalizací konverzí, copywritingem, SEO, analytikou a growth engineeringem. Funguje s Claude Code, OpenAI Codex, Cursorem, Windsurfem a jakýmkoli agentem, který podporuje [specifikaci Agent Skills](https://agentskills.io).

Originál vytvořil [Corey Haines](https://corey.co?ref=marketingskills). Potřebujete praktickou pomoc? Podívejte se na [Conversion Factory](https://conversionfactory.co?ref=marketingskills) – Coreyho agenturu pro optimalizaci konverzí, landing pages a růstovou strategii. Chcete se o marketingu dozvědět víc? Přihlaste se k odběru [Swipe Files](https://swipefiles.com?ref=marketingskills). Chcete se naučit používat AI v marketingu na špičkové úrovni? Podívejte se na [AI Marketing Training](https://conversionfactory.co/offers/ai-marketing-training?ref=marketingskills). Chcete autonomního AI agenta, který tyto skilly používá jako váš CMO? Vyzkoušejte [Magister](https://magistermarketing.com?ref=marketingskills).

S terminálem a agenty pro programování začínáte? Podívejte se na doprovodného průvodce [Coding for Marketers](https://codingformarketers.com?ref=marketingskills).

Chcete, aby agent četl vaše marketingové účty? Postupujte podle [řízeného postupu pro připojení nástrojů](tools/SETUP.md) s omezenými přístupovými údaji a prvním výsledkem jen pro čtení.

**Příspěvky vítáme!** Našli jste způsob, jak skill vylepšit, nebo máte nový? [Otevřete PR](#přispívání).

Narazili jste na problém nebo máte dotaz? [Založte issue](https://github.com/honzamarcinek/marketingove-dovednosti/issues) – rádi pomůžeme.

## Partneři

Knihovna je zdarma a pod licencí MIT. Partneři uvedení níže financují **originální projekt** Coreyho Hainese, ne tento překlad. Jde o [ověřené partnery](tools/REGISTRY.md#verified-partners) – prověřené a transparentně označené integrace nástrojů, uvedené vedle neutrálních možností, které nikdy neovlivňují, co základní skilly doporučují. Úplná pravidla a hranice jsou v [tools/PARTNERS.md](tools/PARTNERS.md). [Partnerský program originálu →](https://marketing-skills.com/sponsorship)

<!-- PARTNERS:START -->
> ◆ **[AdPlug](https://adplug.app)** — *Paid ads management.* Hosted MCP server that connects Google Ads, Meta Ads, LinkedIn Ads, Microsoft Ads, Reddit Ads and Google Merchant Center to Claude, ChatGPT and other MCP clients. Agents read reports and make the changes a user approves from a preview. → [Integration guide](tools/integrations/adplug.md)

> ◆ **[Converly](https://converly.io)** — *Conversion tracking / attribution.* Server-side conversion tracking that fires when someone submits a form, books a meeting, or starts a chat — passing click IDs and identifiers for Enhanced Conversions (Google) and stronger match quality (Meta), across about 100 tools. CLI + MCP so your agent sets it up in minutes. → [Integration guide](tools/integrations/converly.md)

> ◆ **[Ploy](https://ploy.ai)** — *AI website & growth platform.* AI marketing platform built around a hosted website builder — an in-app agent that builds and publishes pages, PloyDB for pages at scale, routing to add pages to an existing site, built-in analytics and visitor identification, and a CLI for coding agents. → [Integration guide](tools/integrations/ploy.md)

> ◆ **[AISA](https://aisa.one)** — *SEO, search & social data.* One AISA key, pay as you go, instead of a subscription to every data platform. Agents get SEO, search, social, and market data from Similarweb, Semrush, Ahrefs, DataForSEO, Tavily, Reddit, X, and more through REST or MCP, and pay only for the calls they make. → [Integration guide](tools/integrations/aisa.md)

> ◆ **[Omnia](https://www.useomnia.com)** — *AI search visibility (AEO).* Omnia tracks how AI engines answer your customers' questions every day: visibility, citations, Share of Voice and sentiment for your brand and competitors. Connect the Omnia MCP to Claude and these skills run on real AI answers data instead of guesses. Or let your Omnia Agent turn it into prioritized work that you review and approve. → [Integration guide](tools/integrations/omnia.md)

> ◆ **[Livestorm](https://livestorm.co)** — *Webinars & virtual events.* Browser-based platform for webinars, virtual events, and online meetings, with registration pages, live engagement, recordings, and analytics. A REST API, webhooks, and an official MCP server let agents create events, manage registrants, and pull attendance data. → [Integration guide](tools/integrations/livestorm.md)

> ◆ **[Manifold MCP](https://manifoldmcp.com)** — *SEO tools.* One MCP server sign-in gives Claude, ChatGPT, or Cursor live data from Google search, AI answers, Search Console, Analytics, Google Maps, Reddit, TikTok, Instagram, YouTube, Facebook, LinkedIn, ad libraries, app stores, Amazon, Google Shopping, and company/people enrichment — without an account at each platform. Free plan includes 250 credits/month. → [Integration guide](tools/integrations/manifold-mcp.md)

> ◆ **[AXL](https://axl.tech)** — *AI-native sales & marketing OS.* Comes with a hosted MCP server. Agents can build and operate connected websites, CRM, booking, payments, email campaigns, AI chatbots, messaging, courses, live and automated webinars, video hosting and automations from one customer history. → [Integration guide](tools/integrations/axl.md)
<!-- PARTNERS:END -->

<!-- The Partners block above is generated from partners.json — run `node scripts/sync-partners.mjs` after editing it. -->

*Blok partnerů výše se generuje automaticky ze souboru `partners.json`, proto zůstává v angličtině.*

## Co jsou skilly?

Skilly jsou markdownové soubory, které AI agentům dávají specializované znalosti a postupy pro konkrétní úkoly. Když je přidáte do projektu, agent pozná, že pracujete na marketingovém úkolu, a použije správné rámce a osvědčené postupy.

## Jak skilly spolupracují

Skilly na sebe odkazují a staví na sdíleném kontextu. Základem je skill `product-marketing` – každý další skill ho nejdřív zkontroluje, aby pochopil váš produkt, cílovou skupinu a positioning, než cokoli udělá.

```mermaid
flowchart TD
    PM["<b>product-marketing</b><br/><i>(ostatní skilly ho čtou jako první)</i>"]

    PM --> SEO & CRO & CC & PAID & GR & GTM & STRAT

    SEO["<b>SEO a obsah</b><br/><br/>seo-audit<br/>ai-seo<br/>site-architecture<br/>programmatic-seo<br/>schema<br/>content-strategy<br/>aso<br/>link-building"]
    CRO["<b>CRO</b><br/><br/>cro<br/>signup<br/>onboarding<br/>popups<br/>paywalls"]
    CC["<b>Obsah a copy</b><br/><br/>copywriting<br/>copy-editing<br/>cold-email<br/>emails<br/>social<br/>video<br/>image<br/>sms"]
    PAID["<b>Placené kanály a měření</b><br/><br/>ads<br/>ad-creative<br/>ab-testing<br/>analytics"]
    GR["<b>Růst a udržení</b><br/><br/>referrals<br/>free-tools<br/>churn-prevention<br/>community-marketing<br/>lead-magnets<br/>co-marketing"]
    GTM["<b>Prodej a GTM</b><br/><br/>revops<br/>sales-enablement<br/>launch<br/>pricing<br/>competitors<br/>competitor-profiling<br/>directory-submissions<br/>prospecting"]
    STRAT["<b>Strategie</b><br/><br/>marketing-ideas<br/>marketing-psychology<br/>customer-research<br/>reverse-engineer-marketing"]

    SEO & CRO & CC & PAID & GR & GTM & STRAT --> XREF

    XREF["<b>Skilly na sebe navzájem odkazují</b><br/><br/>copywriting ↔ cro ↔ ab-testing<br/>revops ↔ sales-enablement ↔ cold-email<br/>seo-audit ↔ schema ↔ ai-seo<br/>customer-research → copywriting, cro, competitors"]
```

Úplnou mapu závislostí najdete v sekci **Související skilly** u každého skillu.

## Dostupné skilly

<!-- SKILLS:START -->
| Skill | Popis |
|-------|-------------|
| [ab-testing](skills/ab-testing/) | Když chce uživatel plánovat, spouštět nebo vyhodnocovat A/B testy, nebo potřebuje úsudek: je výsledek skutečný, můžeme... |
| [ad-creative](skills/ad-creative/) | Když chce uživatel napsat nebo posoudit reklamní kreativu, nebo se ptá, kterou reklamu, hook či úhel spustit nebo... |
| [ads](skills/ads/) | Když uživatel chce plánovat, spustit nebo opravit placenou reklamu na Googlu, Skliku, Meta či LinkedInu, nebo potřebuje... |
| [ai-seo](skills/ai-seo/) | Když chce uživatel být citován a doporučován v odpovědích AI (ChatGPT, Perplexity, AI Overviews), ptá se, proč AI... |
| [analytics](skills/analytics/) | Když chce uživatel nastavit nebo auditovat analytiku, ptá se, zda je metrika či číslo spočítané správně, co měřit nebo... |
| [aso](skills/aso/) | Když uživatel chce auditovat nebo optimalizovat stránku aplikace v App Store nebo Google Play, nebo se ptá, jaký název,... |
| [attribution](skills/attribution/) | Když chce uživatel zjistit, který marketing skutečně přináší tržby, nebo se ptá, zda kanál opravdu funguje, kterým... |
| [churn-prevention](skills/churn-prevention/) | Když uživatel chce snížit churn, nebo se ptá, proč zákazníci ruší předplatné, zda nabídnout slevu nebo pozastavení:... |
| [co-marketing](skills/co-marketing/) | Když uživatel hledá partnery pro co-marketing nebo společné kampaně, nebo se ptá, zda partner sedí, zda vadí rozdíl ve... |
| [cold-email](skills/cold-email/) | Když uživatel chce psát nebo spouštět B2B cold outbound, nebo se ptá, zda funguje úvodní věta, důvod oslovení či e-mail... |
| [community-marketing](skills/community-marketing/) | Když chce uživatel vybudovat nebo rozvíjet online komunitu, nebo se ptá, zda se komunita vyplatí, kde ji provozovat... |
| [competitor-profiling](skills/competitor-profiling/) | Když uživatel chce zpracovat konkurenty do datovaných profilů, nebo se ptá, kolik si konkurent účtuje, co tvrdí či... |
| [competitors](skills/competitors/) | Když uživatel chce vytvořit nebo auditovat srovnávací stránky a stránky s alternativami („X vs Y“, „alternativa k X“,... |
| [content-strategy](skills/content-strategy/) | Když uživatel chce plánovat obsah, nebo se ptá, které téma či kus upřednostnit, o čem psát nebo proč články nepřinášejí... |
| [conversion-tracking](skills/conversion-tracking/) | Když chce uživatel nastavit, auditovat nebo opravit měření konverzí do Google Ads, Meta, GA4, LinkedIn a TikTok, nebo... |
| [copy-editing](skills/copy-editing/) | Když uživatel chce upravit, zhustit, zkorigovat nebo aktualizovat existující copy, nebo se ptá, zda nějakou větu... |
| [copywriting](skills/copywriting/) | Když uživatel chce napsat nebo přepsat copy stránky (homepage, landing page, ceník, funkce), nebo se ptá, jakým... |
| [cro](skills/cro/) | Když uživatel chce víc konverzí ze stránky nebo formuláře, nebo se ptá, proč stránka nekonvertuje, co změnit jako... |
| [customer-research](skills/customer-research/) | Když chce uživatel provést nebo shrnout výzkum zákazníků, nebo se ptá, co citace, recenze či zpětná vazba zákazníků... |
| [directory-submissions](skills/directory-submissions/) | Když uživatel chce zalistovat produkt v katalozích startupů, SaaS, AI, MCP a recenzí, nebo se ptá, které katalogy se... |
| [emails](skills/emails/) | Když uživatel chce vytvořit nebo zlepšit automatizované e-mailové sekvence, nebo se ptá, co poslat, kdy a zda e-mail či... |
| [events](skills/events/) | Když chce uživatel plánovat, pořádat nebo sponzorovat akce či na nich vystupovat, nebo se ptá, zda se akce nebo stánek... |
| [free-tools](skills/free-tools/) | Když chce uživatel naplánovat nebo postavit bezplatný nástroj jako marketing, nebo se ptá, zda se nápad na nástroj... |
| [image](skills/image/) | Když uživatel chce vytvořit, vygenerovat, upravit nebo optimalizovat marketingové obrázky, nebo se ptá, jaký přístup... |
| [influencer-marketing](skills/influencer-marketing/) | Když uživatel chce spolupráce s tvůrci, influencery nebo ambasadory, nebo se ptá, kteří tvůrci sedí, kolik platit, jaká... |
| [launch](skills/launch/) | Když uživatel chce naplánovat uvedení produktu nebo funkce na trh, nebo se ptá, zda je připravený, kdy to oznámit či... |
| [lead-magnets](skills/lead-magnets/) | Když uživatel chce naplánovat nebo zlepšit lead magnet, nebo se ptá, co nabídnout výměnou za e-mail a kolik toho chtít... |
| [link-building](skills/link-building/) | Když uživatel chce backlinky a zmínky, které zvednou pozice i AI citace, nebo se ptá, jak získat odkazy, zda je taktika... |
| [marketing-council](skills/marketing-council/) | Když uživatel chce několik expertních pohledů na marketingové rozhodnutí nebo se ptá, co by k tomu řekl slavný... |
| [marketing-ideas](skills/marketing-ideas/) | Když uživatel chce marketingové nápady nebo růstové taktiky pro softwarový produkt, ptá se, co zkusit, aby získal... |
| [marketing-loops](skills/marketing-loops/) | Když uživatel chce opakovanou marketingovou úlohu, kterou AI agent spouští v pravidelném intervalu nebo na spouštěč,... |
| [marketing-plan](skills/marketing-plan/) | Když uživatel chce kompletní marketingový nebo go-to-market plán pro klienta, firmu, které radí, nebo vlastní produkt,... |
| [marketing-psychology](skills/marketing-psychology/) | Když chce uživatel využít psychologii v marketingu, ptá se, proč se kupující chovají nebo oceňují věci tak, jak to... |
| [offers](skills/offers/) | Když chce uživatel navrhnout nebo vylepšit samotnou nabídku, nebo se ptá, proč se neprodává či jak poctivě přidat... |
| [onboarding](skills/onboarding/) | Když uživatel chce lepší onboarding a aktivaci, nebo se ptá, proč noví uživatelé nezůstávají nebo co má udělat první... |
| [paywalls](skills/paywalls/) | Když uživatel chce vytvořit nebo zlepšit paywally a momenty upgradu v aplikaci, nebo se ptá, kdy a jak důrazně žádat... |
| [popups](skills/popups/) | Když uživatel chce vytvořit nebo zlepšit popupy, modální okna, slide-iny, sticky lišty a bannery, nebo se ptá, zda... |
| [pricing](skills/pricing/) | Když uživatel chce nastavit cenotvorbu a balíčky, nebo se ptá, kolik si účtovat, zda zdražit či jak převést stávající... |
| [product-marketing](skills/product-marketing/) | Když uživatel chce vytvořit nebo aktualizovat dokument produktového marketingového kontextu... |
| [programmatic-seo](skills/programmatic-seo/) | Když uživatel chce SEO stránky ve velkém ze šablon a dat, nebo se ptá, zda se sada stránek umístí, nebo bude působit... |
| [prospecting](skills/prospecting/) | Když chce uživatel najít a kvalifikovat prospekty pro outbound, nebo se ptá, koho oslovit první, který signál... |
| [public-relations](skills/public-relations/) | Když uživatel chce mediální pokrytí, nebo se ptá, co říct novináři, zda má příběh zpravodajskou hodnotu či jak... |
| [referrals](skills/referrals/) | Když uživatel chce doporučovací a affiliate programy nebo šíření ústním podáním, nebo se ptá, co odměňovat, kolik... |
| [reverse-engineer-marketing](skills/reverse-engineer-marketing/) | Když uživatel chce zjistit, jak jiná firma vyrostla a co od ní převzít, nebo se ptá, co a kdy udělal konkurent:... |
| [revops](skills/revops/) | Když uživatel chce navrhnout revenue operations nebo se ptá, kdy je lead připravený pro obchod či proč se obchod a... |
| [sales-enablement](skills/sales-enablement/) | Když uživatel potřebuje obchodní materiály nebo se ptá, co dát championovi či obchodníkovi, jak odpovědět na námitku... |
| [schema](skills/schema/) | Když chce uživatel přidat, opravit nebo validovat schema markup (JSON-LD), nebo se ptá, jaký typ se hodí ke stránce či... |
| [seo-audit](skills/seo-audit/) | Když chce uživatel auditovat nebo diagnostikovat SEO, ptá se, proč klesla návštěvnost, proč se stránka neumisťuje, nebo... |
| [signup](skills/signup/) | Když chce uživatel zlepšit registraci a spuštění trialu, nebo se ptá, která pole či kroky vyškrtnout nebo zda vyžadovat... |
| [site-architecture](skills/site-architecture/) | Když chce uživatel naplánovat nebo přestavět web, nebo se ptá, jaké stránky potřebuje nebo kam něco patří: hierarchie,... |
| [sms](skills/sms/) | Když uživatel chce SMS, MMS nebo WhatsApp marketing, nebo se ptá, zda se SMS vyplatí či zda je zpráva povolená: SMS na... |
| [social](skills/social/) | Když uživatel chce organický obsah na LinkedIn, X, Instagram, TikTok nebo Facebook, nebo se ptá, co postovat, jaký... |
| [video](skills/video/) | Když uživatel chce vytvořit video pomocí AI nástrojů nebo kódu, nebo se ptá, který přístup zvolit (záznam obrazovky, AI... |
<!-- SKILLS:END -->

## Instalace

### Možnost 1: Instalace přes CLI (doporučeno)

Pomocí [npx skills](https://github.com/vercel-labs/skills) nainstalujete skilly přímo:

```bash
# Install all skills
npx skills add honzamarcinek/marketingove-dovednosti --all

# Install specific skills by choosing skills from the menu
npx skills add honzamarcinek/marketingove-dovednosti

# Install specific skills from cli
npx skills add honzamarcinek/marketingove-dovednosti --skill cro copywriting

# List available skills
npx skills add honzamarcinek/marketingove-dovednosti --list
```

CLI zjistí, které agenty máte nainstalované, a zeptá se, kam instalovat. Pro Claude Code instaluje do `.claude/skills/`; univerzální agenti sdílejí `.agents/skills/`.

> [!TIP]
> Pokud příkaz spustíte **uvnitř** relace agenta (např. když Claude Code požádáte, aby skilly nainstaloval), CLI běží neinteraktivně a může instalovat jen do univerzální složky `.agents/skills/`, kterou Claude Code nečte. Agenta zadejte explicitně:
>
> ```bash
> npx skills add honzamarcinek/marketingove-dovednosti -a claude-code
> ```

Nebo je nainstalujte přes [GitHub CLI](https://cli.github.com/manual/gh_skill):

```bash
gh skill install honzamarcinek/marketingove-dovednosti --all
```

Bez `--all` se příkaz zeptá, které skilly nainstalovat. Když ho spouští agent, přidejte proto `--all`, a pro instalaci do `.claude/skills/` také `--agent claude-code`. Příkaz je zatím v režimu preview.

### Možnost 2: Plugin pro Claude Code

Instalace přes vestavěný systém pluginů v Claude Code:

```bash
# Add the marketplace
/plugin marketplace add honzamarcinek/marketingove-dovednosti

# Install all marketing skills
/plugin install marketingove-dovednosti@marketingove-dovednosti
```

> **Poznámka:** `/plugin` je dostupný jen v interaktivní relaci Claude Code CLI. **Není** dostupný v Claude Code na webu, v GitHub Actions ani v jiných neinteraktivních/vzdálených prostředích – tam uvidíte `/plugin isn't available in this environment`. Použijte místo toho **možnost 1 (`npx skills`)** nebo ekvivalentní příkazy CLI:
>
> ```bash
> claude plugin marketplace add honzamarcinek/marketingove-dovednosti
> claude plugin install marketingove-dovednosti@marketingove-dovednosti
> ```

### Možnost 3: Plugin pro OpenAI Codex

Instalace přes systém pluginů v Codexu:

```bash
# Add the marketplace
codex plugin marketplace add honzamarcinek/marketingove-dovednosti

# Then browse and install from inside a Codex session
/plugins
```

Pro instalaci všech skillů vyberte **marketingove-dovednosti**. Nové verze později získáte příkazem `codex plugin marketplace upgrade`.

### Možnost 4: Naklonovat a zkopírovat

Naklonujte celý repozitář a zkopírujte složku se skilly:

```bash
git clone https://github.com/honzamarcinek/marketingove-dovednosti.git
cp -r marketingove-dovednosti/skills/* .agents/skills/
```

### Možnost 5: Git submodul

Přidejte repozitář jako submodul pro snadné aktualizace:

```bash
git submodule add https://github.com/honzamarcinek/marketingove-dovednosti.git .agents/marketingove-dovednosti
```

Skilly pak odkazujte z `.agents/marketingove-dovednosti/skills/`.

### Možnost 6: Fork a přizpůsobení

1. Forkněte tento repozitář
2. Přizpůsobte skilly svým potřebám
3. Naklonujte svůj fork do svých projektů

### Možnost 7: SkillKit (více agentů)

Pomocí [SkillKitu](https://github.com/rohitg00/skillkit) nainstalujete skilly napříč více AI agenty (Claude Code, Cursor, Copilot apod.):

```bash
# Install all skills
npx skillkit install honzamarcinek/marketingove-dovednosti

# Install specific skills
npx skillkit install honzamarcinek/marketingove-dovednosti --skill cro copywriting

# List available skills
npx skillkit install honzamarcinek/marketingove-dovednosti --list
```

### Možnost 8: ZIP archivy skillů pro Claude web

Stáhněte požadovaný `<name>-claude-web.zip` z [Releases](https://github.com/honzamarcinek/marketingove-dovednosti/releases/latest) a v Claude použijte **Customize → Skills → + Create skill → Upload a skill**. Každý archiv obsahuje jeden skill. Oprávnění účtu a spouštění kódu musí skilly povolovat. Nenahrávejte **Source code (zip)**, který GitHub přikládá ke každému vydání: obsahuje celý repozitář, ne jeden skill, takže ho Claude odmítne.

Archiv pro web používá výslovně zkontrolovaný kratší popis; instrukce a zdroje zůstávají zachované. Přiložený webový manifest uvádí skilly, jejichž popis ještě čeká na kontrolu; nově vytvořené poznámky k releasu vynechané skilly také shrnují. Instalace ZIPu nenastaví lokální CLI, MCP servery, přihlašovací údaje ani související skilly. Obsah archivů, zdrojové varianty a neověřená omezení klientů popisuje [balení a ověřování releasů](docs/skill-release-packaging.md).

### Možnost 9: ZIP archivy skillů pro Perplexity Computer

Stáhněte požadovaný `<name>-perplexity.zip` z [Releases](https://github.com/honzamarcinek/marketingove-dovednosti/releases/latest) a v Perplexity Computer použijte **Plugins → Add custom → Skill → Upload skill**. Tyto archivy zachovávají původní soubory skillu se `SKILL.md` v kořeni, což Perplexity vyžaduje; source ZIPy a ZIPy pro Claude web mají skill vnořený ve složce a tam je nahrát nepůjde. Instalace ZIPu nenastaví lokální CLI, MCP servery ani související skilly.

## Upgrade z v1.x na v2.0

Verze v2.0 přejmenovává 17 skillů a slučuje `page-cro` + `form-cro` do jednoho skillu `cro`. Pokud jste měli nainstalované skilly v1.x, zůstanou vám po upgradu v instalační složce **zastaralé složky se starými názvy** – nové skilly se instalují vedle starých, takže uvidíte jak `skills/page-cro/`, tak `skills/cro/` atd. Ukliďte je:

```bash
# From the directory where you installed the skills (e.g., .agents/skills/ or .claude/skills/)
rm -rf page-cro form-cro \
       ab-test-setup analytics-tracking aso-audit competitor-alternatives \
       email-sequence free-tool-strategy launch-strategy onboarding-cro \
       paid-ads paywall-upgrade-cro popup-cro pricing-strategy \
       product-marketing-context referral-program schema-markup \
       signup-flow-cro social-content
```

Pak skilly v2.0 přeinstalujte obvyklým způsobem (např. `npx skills add honzamarcinek/marketingove-dovednosti`).

### Migrace souboru s produktovým marketingovým kontextem

Ve v2.0 se soubor s kontextem přesunul z `.claude/` do `.agents/` a přejmenoval z `product-marketing-context.md` na `product-marketing.md`. Přesuňte svůj stávající soubor:

```bash
mkdir -p .agents
# v2.0 file (or pre-v2.0 file with new name)
mv .claude/product-marketing.md .agents/product-marketing.md 2>/dev/null
# pre-v2.0 file with legacy name
mv .claude/product-marketing-context.md .agents/product-marketing.md 2>/dev/null
```

Skilly jako zálohu stále kontrolují `.claude/` i původní název `product-marketing-context.md`, takže pokud migraci neprovedete, nic se nerozbije.

### Složky pro jednotlivé klienty agentur

Pracovní prostory s jednou značkou zůstávají u výchozího souboru `.agents/product-marketing.md`. Agentury s více klienty mohou `product-marketing.md` každého klienta (ve stejném formátu, případně i se souborem kontrol specifických pro klienta) uložit do `.agents/brands/<slug>/` nebo `./brands/<slug>/` a při spuštění skillu složku klienta jmenovat.

### Úplná mapa přejmenování

| Původní | Nový |
|-----|-----|
| `ab-test-setup` | `ab-testing` |
| `analytics-tracking` | `analytics` |
| `aso-audit` | `aso` |
| `competitor-alternatives` | `competitors` |
| `email-sequence` | `emails` |
| `form-cro` | sloučeno do `cro` |
| `free-tool-strategy` | `free-tools` |
| `launch-strategy` | `launch` |
| `onboarding-cro` | `onboarding` |
| `page-cro` | `cro` |
| `paid-ads` | `ads` |
| `paywall-upgrade-cro` | `paywalls` |
| `popup-cro` | `popups` |
| `pricing-strategy` | `pricing` |
| `product-marketing-context` | `product-marketing` |
| `referral-program` | `referrals` |
| `schema-markup` | `schema` |
| `signup-flow-cro` | `signup` |
| `social-content` | `social` |

## Použití

Po instalaci stačí agenta požádat o pomoc s marketingovým úkolem:

```
„Pomoz mi optimalizovat tuhle landing page pro konverze“
→ Použije skill cro

„Napiš copy na úvodní stránku mého SaaS“
→ Použije skill copywriting

„Nastav měření registrací v GA4“
→ Použije skill analytics

„Vytvoř uvítací sérii z 5 e-mailů“
→ Použije skill emails
```

Skilly můžete vyvolat i přímo:

```
/cro
/emails
/seo-audit
```

## Kategorie skillů

### Optimalizace konverzí
- `cro` – Stránky a formuláře
- `signup` – Registrační procesy
- `onboarding` – Aktivace po registraci
- `popups` – Modální okna a překryvy
- `paywalls` – Momenty pro upgrade v aplikaci

### Obsah a copy
- `copywriting` – Copy marketingových stránek
- `copy-editing` – Úpravy a vylepšení existujícího copy
- `cold-email` – B2B studené e-maily a sekvence
- `emails` – Automatizované e-mailové procesy
- `social` – Obsah pro sociální sítě
- `image` – Generování obrázků pomocí AI, designové nástroje a optimalizace

### SEO a dohledatelnost
- `seo-audit` – Technické a on-page SEO
- `ai-seo` – Optimalizace pro AI vyhledávání (AEO, GEO, LLMO)
- `link-building` – Získané odkazy a zmínky na stránkách citovaných AI
- `programmatic-seo` – Generování stránek ve velkém
- `site-architecture` – Hierarchie stránek, navigace, struktura URL
- `competitors` – Srovnávací stránky a stránky s alternativami
- `schema` – Strukturovaná data

### Placené kanály a distribuce
- `ads` – Reklamní kampaně na Googlu, Metě a LinkedInu
- `events` – Webináře, konference, sponzorství, vystoupení
- `ad-creative` – Hromadné generování a iterace reklamních kreativ
- `social` – Plánování a strategie sociálních sítí

### Měření a testování
- `analytics` – Nastavení měření událostí
- `conversion-tracking` – Pixely, konverzní tagy, server-side odesílání a audity měření
- `ab-testing` – Návrh experimentů

### Udržení zákazníků
- `churn-prevention` – Procesy zrušení, záchranné nabídky, dunning, obnova plateb

### Growth engineering
- `co-marketing` – Hledání partnerů a společné kampaně
- `free-tools` – Marketingové nástroje a kalkulačky
- `referrals` – Doporučovací a affiliate programy

### Strategie a monetizace
- `marketing-ideas` – 140 marketingových nápadů pro SaaS
- `marketing-psychology` – Mentální modely a psychologie
- `launch` – Uvedení produktů na trh a oznámení
- `pricing` – Cenotvorba, balíčky a monetizace
- `reverse-engineer-marketing` – Rozbory růstu libovolné firmy s postupy k převzetí

### Obchod a RevOps
- `revops` – Životní cyklus leadů, scoring, směrování, správa pipeline
- `sales-enablement` – Obchodní prezentace, one-pagery, dokumenty k námitkám, scénáře dem

## Související knihovny

- [design-skills](https://github.com/zstvns/design-skills) od Zacha Stevense: skilly pro design značky, loga, webu, tiskovin a motion designu. Čte `.agents/product-marketing.md` kvůli cílové skupině, tónu a konkurentům a zapisuje `.agents/brand.md` a `.agents/design.md`, které skilly `image`, `ad-creative`, `video`, `social` a `sales-enablement` čtou kvůli barvám, písmu a souborům loga.
- [marketingskills-tr](https://github.com/berkantshn/marketingskills-tr) od FALCREB: turecká lokalizace stejných skillů (55 skillů, MIT) s tureckým právem, platebními poskytovateli a platformami. Instaluje se jako samostatný plugin.

## Přispívání

Našli jste způsob, jak vylepšit skill? Chcete navrhnout nový? PR i issues jsou vítány!

Pokyny k přidávání a vylepšování skillů najdete v [CONTRIBUTING.md](CONTRIBUTING.md).

## Původ a licence

Tento repozitář je odvozené dílo. Autorem originálu je **Corey Haines**.

- **Originál:** [Marketing Skills](https://github.com/coreyhaines31/marketingskills), © 2025 Corey Haines, licence MIT
- **Výchozí verze překladu:** 2.14.59 (11. 12. 2026)
- **Co se změnilo:** texty skillů, reference a dokumentace jsou přeložené do češtiny a doplněné o poznámky k českému trhu a právu. Balík se jmenuje `marketingove-dovednosti`. Překlad vznikl s pomocí AI (Claude).
- **Co zůstalo:** názvy skillů, CLI nástroje a technické návody v `tools/` jsou z originálu.

Jde o neoficiální překlad. Corey Haines ho nevydává, neschvaluje ani za něj neodpovídá. Právní poznámky jsou orientační a nenahrazují radu právníka.

Originál i překlad jsou pod licencí [MIT](LICENSE). Můžete je používat, upravovat i šířit dál, pokud zachováte text licence s uvedením autorů.

