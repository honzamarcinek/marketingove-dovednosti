# Jak funguje AI vyhledávání

Z jakého indexu který AI vyhledávač cituje, čím se citace liší od pozic, oficiální postoj Googlu ve srovnání s ostatními vyhledávači a query fan-out. Přečti si to jednou, než začneš s AI SEO.

## Obsah
- [Prostředí AI vyhledávání](#prostředí-ai-vyhledávání)
- [Hlavní rozdíl oproti klasickému SEO](#hlavní-rozdíl-oproti-klasickému-seo)
- [Oficiální postoj Googlu vs. realita napříč platformami](#oficiální-postoj-googlu-vs-realita-napříč-platformami)
- [Query fan-out (AI vyhledávání Googlu)](#query-fan-out-ai-vyhledávání-googlu)

## Prostředí AI vyhledávání

| Platforma | Jak funguje | Výběr zdrojů | Ověř, že jsi v |
|----------|-------------|----------------|-----------------|
| **Google AI Overviews** | Shrnuje nejlépe hodnocené stránky | Silná korelace s klasickým řazením | Index Googlu (Search Console) |
| **ChatGPT (s vyhledáváním)** | Prohledává web, cituje zdroje | Čerpá z širšího okruhu, nejen z nejvýše hodnocených | Index založený na Bingu (Bing Webmaster Tools) |
| **Perplexity** | Vždy cituje zdroje s odkazy | Preferuje autoritativní, aktuální a dobře strukturovaný obsah | Vlastní index plus index Googlu |
| **Gemini** | AI asistent Googlu | Čerpá z indexu Googlu + Knowledge Graphu | Index Googlu (Search Console) |
| **Copilot** | AI vyhledávání postavené na Bingu | Index Bingu + autoritativní zdroje | Index Bingu (Bing Webmaster Tools) |
| **Claude** | Brave Search (je-li zapnuté) | Trénovací data + výsledky Brave Search | Index Brave (hledej na search.brave.com; o procházení požádej na search.brave.com/submit-url) |

**Nejdřív zkontroluj index.** Vyhledávač nemůže citovat stránku, kterou jeho index nemá, takže před jakoukoli prací na obsahu ověř, že prioritní stránky jsou v indexu za každým vyhledávačem, na kterém uživateli záleží. Weby, které se vždy registrovaly jen u Googlu, v Bingu a Brave často chybí. V ČR: Seznam.cz má vlastní index, takže pro české publikum hlídej i Seznam Webmaster. Jak jednotlivé platformy vybírají zdroje a co u každé optimalizovat, viz [references/platform-ranking-factors.md](platform-ranking-factors.md).

## Hlavní rozdíl oproti klasickému SEO

Klasické SEO vám zajistí pozice. AI SEO vám zajistí **citace**.

V klasickém vyhledávání musíte být na první stránce. V AI vyhledávání může být dobře strukturovaná stránka citována, i když je na 2. nebo 3. stránce — AI systémy vybírají zdroje podle kvality obsahu, struktury a relevance, nejen podle pozice. Silné organické pozice jsou ale pořád jedním z nejlepších prediktorů viditelnosti v AI, takže strukturu ber jako vrstvu nad SEO, ne jako jeho náhradu.

**Klíčové statistiky** (mění se; před citováním klientovi je ověř a nevěř statistikám dodavatelů bez zdroje nebo data):
- AI Overviews se objevily u ~48 % dotazů, které BrightEdge sleduje (BrightEdge, únor 2026), a CTR první pozice na desktopu klesla o ~58 %, když se zobrazily (Ahrefs, data z prosince 2025). Obojí platí pro konkrétní vzorek, takže z toho nepředpovídej ztrátu návštěvnosti konkrétního webu
- Přidání statistik a citací zvýšilo viditelnost zhruba o 30–40 % v původní studii GEO (Aggarwal et al., 2023)

## Oficiální postoj Googlu vs. realita napříč platformami

Tohle si přečti jednou, než začneš cokoli dělat.

**Postoj Googlu** ([průvodce optimalizací pro AI funkce](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)):
> „Osvědčené postupy SEO zůstávají relevantní, protože naše funkce generativní AI ve Vyhledávání Google vycházejí z našich základních systémů řazení a kvality.“

Google výslovně říká:
- **Žádný speciální markup ani soubory nejsou potřeba** pro AI Overviews ani AI Mode
- **Nedělte obsah na kousky kvůli AI** — pište pro lidi, organizujte běžnými nadpisy a odstavci
- **Nepište zvláštní obsah pro AI** — riskujete porušení zásady proti spamu „scaled content abuse“
- **Užitečný, spolehlivý obsah psaný pro lidi** vítězí — stejné standardy E-E-A-T jako v běžném Vyhledávání
- **Měřte v přehledech výkonu generativní AI v Search Console** — prokliky, zobrazení a průměrná CTR pro Vyhledávání (AI Overviews a AI Mode) a Discover

**Ostatní AI vyhledávače (ChatGPT, Claude, Perplexity, Copilot) se chovají jinak:**
- Aktivně odměňují extrahovatelnou strukturu — pasáže, FAQ, srovnávací tabulky, definiční bloky
- Pokud jsou k dispozici, zpracovávají `llms.txt`, strukturované stránky s ceníkem a strojově čitelné soubory
- Citují i mimo nejvýše hodnocené stránky, včetně Redditu, Wikipedie a recenzních webů, v mixu, který se liší podle vyhledávače

**Co to znamená pro práci:**
- Strukturální vzory v tomto skillu (bloky odpovědí o 40–60 slovech, viditelné sekce FAQ, srovnávací tabulky) výrazně pomáhají **AI vyhledávačům mimo Google**. Googlu ani neškodí — je to prostě běžná dobrá organizace obsahu.
- Konkrétně pro Google AI Overviews / AI Mode: optimalizuj pro lidi a základní Vyhledávání, tečka. Silné E-E-A-T, původní informace, sémantické HTML, čistá indexovatelnost.
- Pro ChatGPT/Claude/Perplexity: přidej extrahovatelnou strukturu + llms.txt + strojově čitelné soubory. V případě pochybností piš pro lidi a organizuj pro srozumitelnost; to uspokojí oba tábory.

## Query fan-out (AI vyhledávání Googlu)

AI funkce Googlu neodpovídají jen na jeden dotaz, který uživatel napsal — na pozadí generují **souběžné, související dotazy** a pro každý z nich načítají výsledky.

Vlastní příklad Googlu: uživatel, který se ptá „jak opravit trávník“, spustí rozvětvené dotazy na herbicidy, odstranění bez chemie, prevenci plevele atd. AI pak syntetizuje odpověď ze všech.

**Důsledky:**
- Cílení jedna stránka = jedno klíčové slovo je méně účinné. Pokryj **celý tematický cluster**, abys byl dohledatelný i pro rozvětvené varianty.
- Long-tail záměr znamená méně než tematická autorita — AI systémy Googlu rozumějí synonymům a sémantické ekvivalenci.
- Stránka, která komplexně odpovídá na nadřazené téma (včetně dílčích otázek), bude načítána častěji než úzké stránky na jednotlivé dotazy.

**Akce**: při plánování obsahu vymysli 5–10 souvisejících dotazů, na které se AI pravděpodobně rozvětví, a ověř, že je tvůj obsah (nebo web jako celek) pokrývá, s jednou vlastnickou stránkou pro každou rodinu faktů (matice v [references/content-patterns.md](content-patterns.md)).

ChatGPT se rozvětvuje také — a jeho *doslovné* dotazy na pozadí pro tvou niku můžeš vytáhnout přes DevTools (postup v [references/format-volatility.md](format-volatility.md)). Od verze 5.6 se fan-outy ChatGPT posunuly od modifikátorů „best/vs/top“ k hledání `site:` a „official“ — pomocí extrakce zjistíš, kde dnes stojí fan-outy tvé kategorie.
