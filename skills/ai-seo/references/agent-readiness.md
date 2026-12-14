# Připravenost na agenty — dostane se agent na váš web, zorientuje se v něm a zpracuje ho?

Práce na viditelnosti v AI se dělí na dvě vrstvy: co říká váš obsah (zbytek tohoto skillu) a zda se k němu agent *vůbec dostane*. Tato reference pokrývá druhou vrstvu — audit přístupu/objevování/zpracovatelnosti — a k tomu nově vznikající posun od webů *čitelných* pro agenty k webům, na kterých agenti můžou *jednat*.

V srpnu 2026 vyšly dva bezplatné hodnoticí nástroje, které z toho udělaly měřitelnou disciplínu:

| Nástroj | Jak spustit | Metoda |
|---|---|---|
| **Is Agentic** (Vercel + Ora) | `npx is-agentic yourdomain.com` nebo [is-agentic.com](https://is-agentic.com) | 100+ kontrol; většinu skóre nesou Essential kontroly; Recommended kontroly se aktivují jen tehdy, když důkazy ukazují, že danou plochu máte (API, MCP server, commerce); nerelevantní kontroly se vyřazují, nepočítají se jako neúspěch; obsahuje pozorovanou cestu agenta, která ukazuje, kde skutečný agent narazil na tření |
| **Frase Agent Readiness Checker** | [frase.io/tools/agent-readiness](https://www.frase.io/tools/agent-readiness) | Trojice přístup / objevování / zpracovatelnost; 80+ = agenti můžou web spolehlivě používat, 60–79 = solidní s mezerami, <60 = skutečné problémy s přístupem |

Konkrétně pro vývojářskou dokumentaci hodnotí **Agent Score** od Fernu web s dokumentací z pohledu coding agentů (nejdřív lokálně spusť `npx afdocs check <docs-url>`, nebo nech web ohodnotit na buildwithfern.com/agent-score pro veřejnou stránku s reportem).

Jeden z nich spusť před a po jakékoli práci na připravenosti na agenty — skóre je sdílitelný výstup a neúspěšné kontroly jsou tvůj seznam úkolů. (Všechno jsou to nástroje dodavatelů s produktem za zády; hodnotu mají *kontroly*, ne prodejní řeči.)

## Obsah

- [Standard AgentReady](#standard-agentready)
- [Tři otázky](#tři-otázky)
- [Nově vznikající: weby, kde agenti jednají, ne jen čtou](#nově-vznikající-weby-kde-agenti-jednají-ne-jen-čtou)
- [Volatilita zdrojů citací (proč diverzifikovat)](#volatilita-zdrojů-citací-proč-diverzifikovat)

## Standard AgentReady

[AgentReady.org](https://agentready.org) (spuštěno 21. října 2026) je otevřená specifikace toho, co má produkt implementovat, aby ho agenti mohli používat. Vede ji Ora se skupinou spolupracovníků, mezi které patří Vercel, Stripe a Google (aktuální seznam na webu). Řadí postupy tak, jak agenti na web narážejí — **najít → přečíst → jednat** — a každému dává stabilní ID a sílu:

- **MUST** — bez toho agenti ve studiích selhali. Jen tři: pustit agenty přes robots.txt a ochranu proti botům (AR-FIND-01), dát odpověď do úvodního HTML (AR-READ-01), vracet skutečné HTTP stavové kódy (AR-READ-02) — plus, *pokud má produkt dokončovat úkoly*, MCP server nebo CLI (AR-ACT-10).
- **SHOULD** — měřitelně ovlivnilo, kam agenti šli (vlastní dokumentace, sitemapa, odkazy z homepage, llms.txt, JSON-LD, ohraničený kód, ceník jako text, autentizace, OpenAPI).
- **MAY** — nově vznikající konvence (markdownová zrcadla, AI Catalog).

V zjištěních auditu cituj ID („nesplňuje AR-READ-01“), aby se opravy vázaly na veřejnou specifikaci, ne na tvůj názor. V říjnu 2026 dostalo jen asi 6 % webů, které Ora proskenovala, známku B nebo lepší, takže většina webů má skutečné mezery (aktuální čísla na webu).

**Proč na tom záleží (výzkum Ora, „AX is the New AEO“, arXiv:2609.34951, září 2026 — výzkum dodavatele s veřejným datasetem):**

- Když agent web přečíst nedokáže, stejně odpoví (~99 % slepých cest) z webového vyhledávání a stránek jiných lidí. Takové odpovědi **3,7× častěji neobsahovaly ani jeden z požadovaných faktů**.
- Firmy připravené na agenty byly **jasně doporučeny 1,9× častěji** (20 % vs. 11 %), při shodné známosti značky a citacích u třetích stran.
- **Přesnost cen byla 60 % z vlastních stránek webu vs. 37 % odjinud** — největší rozdíl ze všech typů otázek. Agenti, kteří web přečíst nemohli, častěji odkázali na „kontaktujte obchod“ (22 % vs. 15 %).
- 82 % odpovědí vedlo ke stránce, kterou agent načetl; v **47 % případů to byla stránka dokumentace** a ve 14 % llms.txt.
- Agenti používají stejné stránky jako lidé: dokumentace v 83 % běhů, homepage v 69 % (v 92 % případů jako první načtení), pak strmý pád — `.well-known/*` 23 %, `openapi.json` 21 % (kde existuje), `sitemap.xml` 4 %.

Podle pořadí důkazů v tomto skillu je ber jako observační data od strany, která prodává skener, ne jako prognózu pro konkrétní web.

## Tři otázky

### Opakovatelné kontroly napříč agenty

1. **Načti stejné klíčové stránky přes každého relevantního agenta.** Začni homepage, ceníkem, hlavní produktovou stránkou a dokumentací k nastavení. Kde to jde, použij čerstvé relace ChatGPT, Claude, Perplexity a Gemini a požádej každého, ať otevře přesné URL a vytáhne stejná fakta. Zaznamenej datum, asistenta/model, přístup k nástrojům, výslednou URL, chybějící fakta a chybovou hlášku. Odpověď ze snippetů vyhledávání nebo z paměti nedokazuje, že byla stránka načtena; nepozorovatelné načtení označ jako neověřené.
2. **Porovnej HTTP odpovědi a navigaci.** Vyžádej si ty URL s běžným browserovým user agentem a s aktuálně zdokumentovanými vyhledávacími nebo uživatelskými agenty poskytovatelů. Zaznamenej stav, přesměrování, typ obsahu, stránky s výzvou (challenge) a zda se objevují stejná zásadní fakta. Změněný řetězec user agenta je simulace, ne ověřený požadavek poskytovatele: skutečný provoz může používat jiné IP, podpisy, cache nebo nástroje. Skutečná selhání si potvrď z logů CDN nebo skutečným načtením asistentem, než změníš pravidla přístupu. Opt-outy z trénování drž odděleně.
3. **Zkontroluj prosté HTML odkazy a volitelné vyhledávací objevování.** Prohlédni úvodní HTML s vypnutým JavaScriptem. Důležité cesty musí mít skutečné odkazy ve stylu `<a href="/pricing">` s užitečným textem, ne jen click handlery, tlačítka nebo odkazy vložené po hydrataci. Projdi je a ověř, že cíle vracejí užitečný obsah.

Pro domény hostované na Cloudflare je [Search for Agents](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/) volitelná beta dostupná ve všech tarifech. Zaindexuje web, v metadatech stránky inzeruje `agent:endpoint` a na `/.well-known/search?q=...` servíruje načtený Markdown. Pokud je zapnutá, zkontroluj metadata, dotaz se známou odpovědí, zdrojové URL a aktuálnost indexu. Před zapnutím projdi ceny/limity a rozsah veřejného obsahu; stávající pravidla WAF a AI Crawl Control dál platí. Je to pomůcka pro načítání, ne zaručená citace ani bonus v řazení.

### 1. Přístup — dostane se agent na stránku a uvidí skutečný obsah?

- **Hlavní obsah v úvodní HTML odpovědi.** Většina agentů JavaScript nikdy nespustí. Pokud obsah existuje jen po vykreslení na straně klienta, neexistuje. V obou nástrojích je to zásadní kontrola č. 1.
- **Žádná výzva pro boty ani blokace firewallem** na zamýšlené cestě objevování. Blokování `OAI-SearchBot`, `PerplexityBot` nebo `Claude-SearchBot` může snížit viditelnost ve vyhledávání. Blokování crawlerů pro vývoj modelů jako `GPTBot` nebo `ClaudeBot` může být záměrný opt-out z trénování a samo o sobě selháním viditelnosti není. Audituj, co tvůj CDN/WAF s každým user agentem skutečně dělá — mnoho webů je ve výchozím stavu blokuje, aniž by o tom kdo rozhodl. Ochrana proti botům je **samostatná brána, oddělená od robots.txt**: WAF, který agentům odpoví 403 nebo stránkou s výzvou, je zablokuje bez ohledu na to, jak benevolentní je soubor. Ověřené agenty pouštěj podle zveřejněných IP rozsahů poskytovatelů nebo podpisů Web Bot Auth. Ve studiích Ora byla blokace botů jednou ze dvou změn, které agenty rozbily úplně (druhou byla odpověď jen v JS); weby nepřipravené na agenty blokovaly agenty 2,1× častěji.
- **Správné chování HTTP**: skutečné stavové kódy, stabilní kanonické URL, zotavitelné chyby. Pro chybějící cesty vracej 404 (nebo přesměrování) — single-page aplikace, která vrací 200 pro každou cestu, dělá z mrtvých URL pro agenta živé. Při omezování rychlosti posílej **429 s `Retry-After`** místo stránky s výzvou; agenti berou 429 jako „ustup a vrať se“.
- **Ceník jako text na vlastní stránce** — tarify, bezplatná úroveň a limity v HTML, ne obrázek, kalkulačka nebo prodejní formulář (viz rozdíl v přesnosti výše).

### 2. Objevování — říkají vaše soubory agentům, co tu je?

- **robots.txt se záměrným postojem k AI crawlerům.** Výchozí volbou AgentReady je jedno pravidlo se zástupným znakem (`User-agent: *`), které agenty povoluje, místo allowlistu pojmenovaných crawlerů — allowlist potichu vyřadí vyhledávací API agentů (Exa, Tavily, Brave, Parallel), která provozují vlastní crawlery. Pojmenované skupiny přidávej jen pro záměrné výjimky, například blokování trénovacích crawlerů (`GPTBot`, `ClaudeBot`) při ponechání vyhledávání (`OAI-SearchBot`, `Claude-SearchBot`) a načítačů vyvolaných uživatelem (`ChatGPT-User`, `Claude-User`) na zástupném pravidle. Dva háčky: pojmenovaná skupina jako `User-agent: GPTBot` pro daného bota *nahrazuje* vaše pravidla `*`, takže zkontroluj stávající skupiny; a načítače vyvolané uživatelem robots.txt nemusí vůbec číst. Viz pokyny k přístupu botů v SKILL.md.
- **Vlastní dokumentace, která odpovídá.** Dokumentace byla v bězích Ora nejčtenějším a nejcitovanějším typem stránky. Odpovědi k nastavení, quickstartu a cenám dej na kanonické, aktuální stránky dokumentace a odkaž na ně z homepage.
- **Sitemapa, která se čistě načte a zpracuje.** Standard pro crawlery a vyhledávače, i když ji agenti přímo načítají jen v ~4 % běhů.
- **Na každý soubor pro objevování odkaž ze stránek, které agenti už čtou.** 86–100 % návštěv llms.txt, `openapi.json`, `.well-known/*` a AGENTS.md přišlo přes odkaz, ne přes uhodnutou cestu. Dej je do patičky, sekce se zdroji nebo do tagů `<link>` v hlavičce homepage. Soubor, na který nic neukazuje, nic nenačte.
- **llms.txt v kořeni domény** (viz Strojově čitelné soubory v SKILL.md).
- **`llms-full.txt`** — novější doplněk: celý obsah webu v jednom souboru, takže agent dostane všechno jedním požadavkem místo procházení. Nově vznikající, levné na vygenerování spolu s llms.txt a oba nástroje ho hodnotí jako bonusový signál.
- **Prohlášení o využití obsahu v robots.txt** — nově vznikající konvence pro deklaraci, co AI smí s vaším obsahem dělat (trénovat / citovat / shrnovat), aby odpověď pocházela od vás a nebyla domýšlena.
- **AI Catalog** (MAY, neměřeno) — JSON manifest na `/.well-known/ai-catalog.json`, který vypisuje každý zdroj určený agentům (karta MCP serveru, OpenAPI, karta agenta A2A, dokumentace, llms.txt, skilly), s odkazem z hlavičky homepage přes `<link rel="ai-catalog" href="/.well-known/ai-catalog.json">`. Registry indexují zveřejněné katalogy, aby agenti mohli hledat napříč weby. Levné na přidání, jakmile máte víc než jednu plochu pro agenty.

### 3. Zpracovatelnost — když už tam agent je, pozná, co je stránka zač?

- **Platná, věcná strukturovaná data** (JSON-LD — viz skill `schema`). Většina agentů čte text stránky, ne její bloky `<script>`, a převodníky do Markdownu je můžou zahodit — proto **každý zásadní fakt zopakuj jako viditelný text**. Cena, která existuje jen v JSON-LD nebo v hydratačním payloadu (např. roční cena za přepínačem na stránce s ceníkem), zůstane nepovšimnuta.
- **Ohraničené bloky kódu s označením jazyka.** Když agentova odpověď obsahovala kód, v 61 % případů převzal řádky doslova ze stránky na webu.
- **Markdownová reprezentace stránky** (MAY). Agenti si Markdown vyžádali u ~65 % webových načtení, ale formát v kontrolovaném experimentu Ora úspěšnost úkolů **nezměnil** — stejně jako content negotiation nebo detekce agentů. Nejdřív zprovozni HTML; zrcadlo přidej až potom. Dvě implementace:
  - **Content negotiation**: servíruj kompaktní Markdown na *stejné kanonické URL*, když požadavek žádá `Accept: text/markdown`, s hlavičkou `Vary`, která drží záznamy cache pro HTML a Markdown odděleně. (Takhle Is Agentic servíruje vlastní reporty — agenti dostanou Markdown, prohlížeče HTML, jedna URL.)
  - **Hlavička nebo tag Link**: HTTP hlavička `Link` nebo `<link rel="alternate" type="text/markdown" href="/page.md">` v hlavičce stránky, která ukazuje na paralelní markdownovou verzi — dohledatelnou bez hádání URL.
- Jasná struktura dokumentu — jeden H1, nadpisy, které odpovídají na dílčí otázky, extrahovatelné bloky odpovědí (reference content-patterns).

## Nově vznikající: weby, kde agenti jednají, ne jen čtou

Čtení je skoro vyřešené: ve skenu Ora z dubna 2026 bylo 80 % webů dostupných pro všechny hlavní AI crawlery, ale jen 3 % nabízela MCP server odpovídající specifikaci a kontroly OAuth metadat prošly u ~1 %. Akční úroveň AgentReady platí tehdy, když má produkt úkol *dokončit*, ne jen o něm nechat číst:

- **MCP server nebo CLI** (AR-ACT-10, MUST pro jednání) — rozhraní, přes které agent jedná. MCP pro agenty v chatu a IDE, CLI pro agenty v shellu. Nabídni to, co odpovídá způsobu používání produktu; nenasazuj prázdnou plochu jen kvůli odškrtnutí.
- **Autentizace, kterou agent dokáže dokončit** (AR-ACT-01) — samoobslužné API klíče se zdokumentovanými scopy; pro přístup delegovaný uživatelem OAuth 2.0 s dohledatelnými metadaty pod `/.well-known` (RFC 8414, RFC 9728).
- **Veřejné API s OpenAPI** (AR-ACT-02) — ID operací, typované odpovědi a chyby, zdokumentované limity rychlosti.

Další závod je o tom, zda agent na vašem webu dokáže *jednat* — vyplnit formulář, zarezervovat schůzku, spustit trial. Nově vznikajícím standardem je tu **WebMCP**: stránka deklaruje své formuláře a CTA jako volatelné nástroje se schématy vstupů, takže agent nemusí vaše UI zpětně analyzovat. Jsou to začátky (označení: nově vznikající, zatím ne signál pro řazení/citace), ale směr je jasný — pokud se z agentů stávají kupující, web, který nabídne „spustit trial“ jako strukturovanou akci, vyhraje konverzi zprostředkovanou agentem, kterou hezké tlačítko prohraje.

Prakticky už dnes: zajisti, aby akce s nejvyšším záměrem (registrace, ceník, rezervace dema, kontakt) fungovaly bez toků postavených jen na JavaScriptu, měly popsaná sémantická pole formulářů a vracely strojově čitelné potvrzení.

**Jak přidat WebMCP** (vše v rané fázi; než cokoli slíbíš, ověř podporu v prohlížečích a asistentech):
- **Implementuj to sám.** Podle draftu WebMCP deklaruj každou akci jako nástroj se schématem vstupu, napojený na formulář nebo API, které stránka už používá. Seznam nástrojů drž krátký (2–4 akce s nejvyšším záměrem) a znovu použij stávající validaci, ochranu proti spamu a oprávnění, místo stavění paralelní cesty.
- **Využij podporu své platformy, pokud nějakou má.** Některé webové platformy a agentní workflow přidají WebMCP za vás. Například Ploy ◆ má Ploybook, který web prozkoumá, definuje kontrakty nástrojů, implementuje je nad stávající logikou formulářů a validuje je. Je to řízené workflow, ne hostovaný MCP server. ◆ označuje [ověřeného partnera](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) tohoto repozitáře (uvedení vztahu, ne doporučení); když ho zmíníš, uveď vedle něj i alternativu.
- **Nech to udělat coding agenta** v repozitáři webu, se stejným vymezením: pár akcí, stávající logika, test pro každou.

Ať zvolíš kteroukoli cestu, otestuj, že každý nástroj odmítne chybný vstup, že odeslání končí tam, kde u běžného formuláře (CRM, inbox, měření konverzí), a že nic neobchází souhlas ani limity rychlosti.

### Pro e-shopy: dostane se agent do košíku a přečte nabídku?

Na e-commerce webu je akcí s nejvyšším záměrem nákup a ten může selhat v krocích, které výše uvedené kontroly čtení nikdy nevyžádají:

- **Cena a dostupnost jsou na produktové stránce strojově čitelné.** `Product` s vnořeným `Offer` (`price`, `priceCurrency`, `availability`) v úvodním HTML, pro každou variantu, když se varianty liší cenou nebo skladem (viz skill `schema`).
- **`/cart` a `/checkout` odpovídají user agentovi agenta.** Pravidla CDN/WAF pro boty se můžou lišit podle cesty, takže e-shop může na homepage projít a agenta přesto odmítnout v pokladně. Vyžádej si tyto cesty s user agentem agenta řízeného uživatelem (`ChatGPT-User`, `Claude-User`, `Perplexity-User`) a hledej `200`, ne `403` nebo stránku s výzvou. `robots.txt`, který tyto cesty crawlerům zakazuje, je normální a je to samostatná otázka.
- **Podmínky vrácení a dopravy jsou strukturované** (`MerchantReturnPolicy`, `OfferShippingDetails`), takže agent odpoví na „můžu to vrátit a kdy to dorazí?“, aniž by opustil konverzaci. (V EU platí 14denní lhůta pro odstoupení od smlouvy u nákupů na dálku — uveď ji jasně.)
- **Pokud jste přijali obchodní protokol, je dostupný**: UCP například zveřejňuje manifest na `/.well-known/ucp`.

Jak to ověřit, od bezplatných po nástroje: `curl -s -o /dev/null -w "%{http_code}" -A "<agent user agent>" https://yourstore.com/checkout` plus pohled na JSON-LD produktové stránky; Is Agentic, jehož kontroly pro commerce se aktivují, když detekuje e-shop; a validátory UCP jako [UCPChecker](https://ucpchecker.com), které testují manifest a katalog.

### Nabídněte pro svůj produkt skill soubor

Lehčí akční plocha než MCP nebo WebMCP: veřejný `SKILL.md` (odkazovaný z llms.txt a dokumentace), který si uživatel načte do své vlastní relace Claude Code nebo Cursoru. `llms.txt` agentovi říká, co jste; skill soubor mu říká, jak váš produkt pro tohoto uživatele koupit nebo nastavit, a běží tam, kde už je kontext uživatele.

**Případ: LinkDR (říjen 2026).** `linkdr.com/SKILL.md` tohoto marketplace s backlinky nechá agenta prozkoumat web uživatele, navrhnout cílovou stránku a anchor text, nacenit objednávku podle zveřejněné tabulky a vrátit jeden odkaz do pokladny. Zakladatel to popsal jako prodejní funnel běžící uvnitř kupujícího agenta. Podstatou je vzorec; čísla jsou jejich.

Co do něj dát:
- **Využij kontext, který agent už má.** Onboarding se zasekne tam, kde musí kupující udělat rozhodnutí, které ještě udělat nemůže (která URL, který tarif, která integrace). Řekni agentovi, ať přečte repozitář nebo web uživatele a navrhne odpověď i se zdůvodněním, a pak nech uživatele potvrdit.
- **Ceník jako text v souboru** — celá tabulka a případná pravidla pro objem nebo roční platbu, aby agent uváděl přesná čísla místo hádání.
- **Předvyplněná URL pokladny nebo registrace.** Jakmile uživatel souhlasí, agent zabalí volby do parametrů dotazu (`/agent/checkout?plan=pro&seats=5&billing=annual`) a vrátí jeden odkaz. Žádná autentizace, API klíče ani instalace MCP. Cenu přepočítej na serveru a nikdy nevěř částce v URL; validuj každý parametr; přidej parametr zdroje, aby se objednávky vytvořené agentem objevily v měření konverzí.
- **Nabídka pro objednávky přes agenta je v pořádku, když je uvedena jako informace** („kód AGENT50 vám dá slevu 500 Kč“). Agent ji ukáže; rozhoduje uživatel.
- **Testuj s agenty, které používají tví kupující.** Spusť soubor v několika čerstvých relacích a ověř, že agent navrhuje rozumné výchozí volby, uvádí správné ceny a sestaví platnou URL.

**Nedělej ho nátlakový.** Instrukce, které každému uživateli vnutí upsell, nebo jsou vyladěné tak, aby agent vždy tlačil vaši nabídku bez ohledu na cíl uživatele, jsou manipulací, před kterou varuje [agent-defaults.md](agent-defaults.md): agentní platformy je berou jako prompt injection a uživatelé, kteří si toho všimnou, přestanou nástroji věřit. Doporuč možnost, která odpovídá uvedenému cíli a rozpočtu uživatele, větší možnost zmiň jen tehdy, když tomu cíli slouží, a nech uživatele říct ne.

U produktů, které agent nainstaluje uprostřed úkolu (vývojářské nástroje, API, infrastruktura), je dalším krokem po jednání na vašem webu stát se dodavatelem, kterého agent vybere hned napoprvé. Viz [agent-defaults.md](agent-defaults.md).

## Volatilita zdrojů citací (proč diverzifikovat)

Mix citací z třetích stran **není stabilní** — mění se přes noc s aktualizacemi modelů a načítání a srpen 2026 dodal případovou studii: **změny query fan-outu v ChatGPT během několika dní téměř vymazaly Reddit jako zdroj citací** (hlášeno praktiky z několika AEO týmů; jeden před změnou získával z Redditu citace do 24 hodin při 1M+ zobrazení měsíčně). Titíž praktici zároveň uvádějí, že **v citacích Gemini dominují weby vlastněné firmami (~60 %)**.

LinkedIn se pohnul ve stejné aktualizaci: citace LinkedInu v ChatGPT v polovině srpna 2026 klesly o ~36 % a citace článků Pulse klesly od května do října o ~86 %, zatímco citace příspěvků z feedu vzrostly. Perplexity a Copilot se pohnuly opačně. Viz [linkedin-ai-citations.md](linkedin-ai-citations.md).

Co to znamená pro strategii:

- **Nikdy nesoustřeď práci na viditelnosti v AI do jedné platformy třetí strany.** Seznam v pilíři Přítomnost (Wikipedie, Reddit, YouTube, podcasty, recenzní weby, Quora) je portfolio, ne menu, ze kterého si vybereš jedno jídlo. Platforma, která má dnes 2 % citací, může mít po jedné aktualizaci načítání 0 % — nebo naopak.
- **Základy vlastního webu volatilitu jistí.** Dohody platforem a změny načítání přeskupují zdroje třetích stran; váš vlastní web čitelný pro agenty je jediná plocha, ze které vás žádná platforma nevyřadí — a v Gemini je to už dominantní třída citací.
- **Každou statistiku podílu citací ber jako datovanou.** Statistiky typu „Reddit = 1,8 % citací ChatGPT“ (včetně těch v tomto skillu) jsou snímky — zkontroluj datum a ověř je proti vlastnímu monitoringu citací (smyčka monitoringu svépomocí v SKILL.md), než na ně vsadíš rozpočet.
- **Rychlost je skutečná**: čerstvý obsah na načítaných platformách může být citován do ~24 hodin. AI vyhledávání odměňuje aktuálnost rychleji, než to kdy dělalo klasické SEO.

---

*Taxonomie kontrol připravenosti na agenty vychází z Is Agentic od Vercel/Ora (is-agentic.com) a Agent Readiness Checkeru od Frase (oba srpen 2026, uvedeno); ID postupů AgentReady, síly a čísla ze studií z agentready.org a výzkumu Ora (říjen 2026, uvedeno — prováděno dodavatelem, dataset veřejný na github.com/ora/research); události volatility citací hlášené praktiky (Ashni z Hype Partners (@ashnichrist) a další, srpen 2026) — odpovídajícím způsobem označeno, ověř proti vlastnímu monitoringu.*
