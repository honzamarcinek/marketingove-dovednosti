# Výchozí volby agentů: když dodavatele vybírá agent

Rostoucí podíl nákupních rozhodnutí se odehrává uvnitř úkolu. Vývojář řekne Claude Code „nasaď to“, „přidej autentizaci“ nebo „pošli uvítací e-mail“ a agent vybere dodavatele, nainstaluje ho a pokračuje dál. Neexistuje stránka s výsledky vyhledávání ani užší výběr, který by uživatel porovnával. Vyhrává to, po čem agent sáhne jako první.

Nejvíc se to týká vývojářských nástrojů, API, infrastruktury a SaaS s CLI nebo SDK. Rozšiřuje se to na cokoli, k čemu se agent ovládající počítač dokáže zaregistrovat. Zbytek tohoto skillu se zabývá citacemi a doporučeními v odpovědích; tato reference se zabývá tím, jak se stát **výchozí volbou, podle které agent jedná**.

**Případ: Railway (říjen 2026).** Zakladatel Jake Cooper v podcastu řekl, že firma za rok vyrostla zhruba z 20 mil. USD na zhruba 100 mil. USD ARR s go-to-market týmem o asi sedmi lidech, a jako go-to-market cíl označil dosáhnout toho, aby je modely „doporučovaly čím dál víc“. Rozbory jejich webu od praktiků napočítaly tisíce stránek se šablonami pro self-hosting, návod k nasazení pro každý framework, srovnávací a migrační stránky pro každého hlavního konkurenta, `llms.txt` se shrnutím každé stránky dokumentace, pluginy v ChatGPT a Claude Code a `ssh railway new`, kterým získáte server bez registrace. Tytéž rozbory tvrdily, že Claude Code vybírá Railway pro většinu Python aplikací a Vercel pro každou testovanou aplikaci v Next.js. Tyto počty a procenta pocházejí od třetích stran a nejsou ověřené; podstatou je vzorec.

## Změř svůj podíl na výchozích volbách agentů

Výchozí volbu, kterou jsi nezměřil, nezlepšíš, a nikdo ti toto číslo nereportuje.

1. **Sestav panel úkolů.** 20–50 realistických úkolů rozložených napříč stacky, které používají tví kupující (služba ve FastAPI, aplikace v Next.js, aplikace v Rails, cron worker, statický web). Každý napiš tak, jak by ho napsal uživatel: „nasaď to“, „přidej databázi Postgres“, ne „nasaď to na [vás]“.
2. **Každý úkol spusť v čistém prostředí** u každého agenta, kterého tví kupující používají (Claude Code, Cursor, Codex, plus chat ChatGPT nebo Claude pro verzi „jak na to“). Žádná projektová pravidla, paměť ani MCP servery, které jmenují dodavatele.
3. **Každý úkol spusť 3+krát.** Volby agentů se mezi běhy liší a jeden vzorek je šum.
4. **U každého běhu zaznamenej:** zvoleného dodavatele, zda se agent dostal k funkčnímu výsledku, kde se zasekl (registrace, ověření e-mailu, platba, selhávající krok CLI) a které dokumenty nebo URL načetl.
5. **Reportuj podíl podle stacku.** Mezera bývá obvykle v jednom stacku („vyhráváme Python, prohráváme celý front-end“). Tam patří práce na obsahu a nástrojích.
6. **Spusť znovu při každém velkém vydání modelu.** Výchozí volby se můžou přes noc posunout, když se změní model, a nové modely obvykle přinášejí víc kódu k nasazení. Mezi vydáními to spouštěj měsíčně; naplánovat to může smyčka kontroly výchozích voleb agentů ve skillu **marketing-loops**.

Kde se agent zasekl, ti řekne víc než to, kterého dodavatele vybral. Běh, který vybral vás a pak skončil na ověření e-mailu, je ztráta, kterou můžete opravit.

## Co posouvá výchozí volbu

| Páka | Proč na ni agenti reagují | Verze Railway |
|---|---|---|
| **Nejkratší cesta k funkčnímu výsledku** | Agenti upřednostňují cestu s nejmenším počtem kroků vyžadujících člověka: založení účtu, ověření e-mailu, CAPTCHA, platební karta před prvním použitím | `ssh railway new` zřídí server ještě před registrací; účet se převezme později |
| **Nastavení agenta jedním krokem** | Agent, který má nainstalovaný váš MCP server, CLI nebo skill, ho použije místo hádání | Sekce dokumentace pro agenty s jedním příkazem, který nainstaluje, co Claude Code nebo Cursor potřebuje |
| **Přítomnost uvnitř asistentů** | Pokud má asistent nativní konektor nebo plugin, nasazení nikdy neopustí chat | Pluginy v ChatGPT a Claude Code |
| **Stránky ve tvaru úkolu pro každý stack** | Agenti načítají dokumentaci uprostřed úkolu; stránka, která odpovídá přesnému úkolu („nasaď Django“) a končí funkčním výsledkem, se následuje | Návod pro každý framework, každý končí spuštěnou aplikací |
| **Stránky se šablonami pro populární nástroje** | Dotazy na self-hosting a nastavení („jak spustím n8n“) jsou dlouhý chvost, který pokryjí programatické stránky, viz **programmatic-seo** | Tisíce stránek se šablonami na jedno kliknutí |
| **Migrační návody pro každého konkurenta** | Agent, který přesouvá projekt, postupuje podle kroků; srovnávací stránku viz **competitors** | Srovnávací stránka s migračním návodem pro každého hlavního konkurenta |
| **Dokumentace, kterou agenti přečtou** | Index `llms.txt` s jednořádkovými shrnutími plus markdownová verze každé stránky umožní agentovi najít správnou stránku a správně ji citovat (kontroly objevování v [agent-readiness.md](agent-readiness.md)) | Index všech stránek dokumentace se shrnutím každé a textová verze každé stránky |
| **Čerstvé, datované změny** | Nedávno aktualizovaná dokumentace a changelogy udržují odpovědi aktuální pro vyhledávání i modely | Stránka changelogu každý týden od roku 2021 |
| **Výstup CLI, ze kterého se agent zotaví** | Neinteraktivní přepínače, výstup v JSON a chyby, které říkají, co spustit dál, udrží běh naživu i po selhání | (Obecná praxe, ne z rozborů Railway) |

Nejdřív oprav místa, kde se agent podle měření zasekává. Obsah nepomůže, pokud vás agent vybere a pak to nedokáže dokončit.

## Audit dokumentace pro coding agenty

Coding agenta ber jako samostatný odpovědní vyhledávač. Ve vzorku Profound s 24 135 odpověďmi se zapnutým webovým vyhledáváním Claude hledal na webu v 93 % odpovědí a Claude Code ve 13 % a značky, které každý z nich zmínil, se překrývaly jen asi z 20 % (Profound, srpen 2026; observační). Když Claude Code stránky načetl, téměř tři čtvrtiny návštěv mířily na dokumentaci, informační stránky a ceníky. Viditelnost v chatovacím asistentovi ti tedy o viditelnosti v coding agentovi řekne málo a stránky, které agenti čtou, jsou dokumentace a ceník.

Profound prodává sledování viditelnosti v AI; ber to jako výzkum dodavatele a než podle toho začneš jednat, spusť vlastní panel (výše).

**1. Namapuj úkoly na stránky.** Vypiš, co uživatelé po coding agentovi s vaším produktem chtějí: instalace, autentizace, integrace, migrace, debugging, srovnání, odhad nákladů, ověření kompatibility. Každému úkolu přiřaď jednu kanonickou stránku a vypiš fakta, která ta stránka musí uvádět.

| Úkol | Kanonická stránka | Fakta, která musí uvádět | Mezera |
|---|---|---|---|
| Instalace v aplikaci Next.js | /docs/nextjs | Název balíčku, minimální verze, proměnné prostředí, jeden funkční příklad | Příklad používá zastaralý import |
| Odhad nákladů | /pricing | Jednotka ceny, limity bezplatné úrovně, cena za překročení | Cena za překročení jen v PDF |

**2. Zkontroluj načítání.** U každé kanonické stránky:

- Titulek a nadpisy jmenují úkol a stack
- Odpověď nebo příkaz je před vysvětlením pozadí
- Předpoklady, verze a data jsou explicitní
- Příklady jdou zkopírovat a jsou aktuální
- Kotvy a URL zůstávají mezi vydáními stabilní
- Text se vykreslí bez JavaScriptu a existuje markdownová verze (viz [agent-readiness.md](agent-readiness.md))

Nadpisy ve tvaru otázek používej jen tam, kde odpovídají skutečnému úkolu. Necpi do dokumentace názvy produktů.

**3. Veď evidenci technických faktů.** Jeden řádek na každý fakt, podle kterého by agent mohl jednat: podporované verze a runtimy, regiony, limity rychlosti, jednotky ceny, metody autentizace, nakládání s daty, ukončování podpory. U každého zaznamenej kanonický zdroj a vlastníka. Pak zkontroluj stejný fakt všude, kde se objevuje: dokumentace, stránka s ceníkem, README, popisy v registrech balíčků (npm, PyPI), příklady a changelog. Agent, který najde dva různé limity rychlosti, bude hádat, nebo vybere dodavatele, jehož dokumentace si neodporuje.

**4. Doplň chybějící rozhodovací stránky.** Matice kompatibility, migrační návody, reference pro řešení problémů a srozumitelné vysvětlení ceníku jsou stránky, které agenti potřebují nejčastěji a dodavatelé nejčastěji vynechávají.

**5. Testuj v čerstvých relacích.** Spusť panel úkolů v chatovacím asistentovi i v coding agentovi a zaznamenej, zda jste byli zmíněni, které stránky se načetly a zda se fakta vrátila správně. Chyby zapiš do evidence tvrzení z [answer-accuracy.md](answer-accuracy.md).

Nic z toho neber jako oficiální faktory řazení Anthropicu nebo OpenAI. Nastavení crawlerů a přístupu ověř proti aktuální dokumentaci dodavatelů.

## Limity a pravidla

- **Některé výchozí volby jsou strukturální.** Tvůrce frameworku nebo dodavatel, jehož příklady v dokumentaci frameworku dominují, může daný stack držet bez ohledu na to, co publikujete. Railway podle zpráv odpověděl tak, že vyhrává sousední stacky, místo aby s Vercelem bojoval o Next.js. Vybírej stacky, kde je výchozí volba ještě otevřená.
- **Piš instrukce jen k používání vlastního produktu.** Dokumentace pro agenty, `llms.txt` a skill soubory, které agentům říkají, ať preferují váš produkt před tím, o co uživatel požádal, jsou prompt injection. Agentní platformy je berou jako manipulaci a uživatelé, kteří si toho všimnou, přestanou nástroji věřit. Popiš, jak úkol s vaším produktem udělat; ať rozhodne úkol.
- **Zdroje zřízené agentem stále potřebují pojistky.** Zřizování bez registrace potřebuje limity proti zneužití, expiraci nepřevzatých zdrojů a jasnou cestu k převzetí a zaplacení. Ber to jako produktovou práci, kterou děláš kvůli růstu.
- **Umístění v registrech agentních nástrojů se rychle mění.** Při každém novém spuštění panelu znovu zkontroluj zápisy v registrech pluginů a MCP a každé číslo o podílu, včetně těch výše, ber jako datované.

---

*Původ frameworku: audit dokumentace pro coding agenty (mapa úkolů na stránky, evidence technických faktů, testování Claude vs. Claude Code) je převzatý (přeformulovaný a přestrukturovaný) ze skillu claude-code-discoverability-auditor od Profound pod licencí MIT a z jeho studie ze srpna 2026, uvedeno.*
