# Jak jednotlivé AI platformy vybírají zdroje

Každá platforma AI vyhledávání má vlastní vyhledávací index, logiku řazení a preference obsahu. Tento průvodce popisuje, na čem záleží, abyste byli citováni na každé z nich.

Zdroje citované v celém textu: studie GEO z Princetonu (KDD 2024), doménová studie SE Ranking (listopad 2025), model faktorů řazení od Sellm.io a data o citacích od Profound (2025). Většinou jde o výzkum dodavatelů s korelačními metodami.

**Pořadí důkazů.** Tvrzení váž v tomto pořadí: (1) oficiální dokumentace vyhledávačů a pokyny pro webmastery, (2) kontrolované experimenty a primární výzkum, (3) velké observační datasety, (4) případové studie a komentáře z praxe. Když si oficiální pokyny a observační data odporují, u způsobilosti a ovládání crawlerů se řiď dokumentací a pozorování otestuj. Každé číslo níže je datovaný snímek pohyblivého systému; než ho budeš citovat klientovi, ověř ho.

## Obsah

- [Základy](#základy)
- [Google AI Overviews](#google-ai-overviews)
- [Funkce agregátorů a dodavatelů v EHP](#funkce-agregátorů-a-dodavatelů-v-ehp)
- [ChatGPT](#chatgpt)
- [Perplexity](#perplexity)
- [Microsoft Copilot](#microsoft-copilot)
- [Claude](#claude)
- [Meta AI a Muse](#meta-ai-a-muse)
- [Povolení AI botů v robots.txt](#povolení-ai-botů-v-robotstxt)
- [Kde začít](#kde-začít)

---

## Základy

Všechny AI platformy mají tři společné základní požadavky:

1. **Váš obsah musí být v jejich indexu** — Každá platforma používá jiný vyhledávací backend (Google, Bing, Brave nebo vlastní). Pokud nejste zaindexováni, nemůžete být citováni.
2. **Váš obsah musí být procházitelný pro objevování** — Povol relevantní cestu pro vyhledávací objevování v robots.txt i ve WAF; nastavení trénování modelů je samostatné.
3. **Váš obsah musí být extrahovatelný** — AI systémy vytahují pasáže, ne stránky. Vítězí jasná struktura a samostatné odstavce.

Nad tyto základy každá platforma váží jiné signály. Tady je, na čem záleží a kde.

---

## Google AI Overviews

Google AI Overviews čerpají z vlastního indexu Googlu a silně se opírají o signály E-E-A-T (Experience, Expertise, Authoritativeness, Trustworthiness — zkušenost, odbornost, autorita, důvěryhodnost). BrightEdge je v únoru 2026 naměřil asi u 48 % sledovaných dotazů, s velkými rozdíly mezi obory (většina dotazů z B2B technologií a zdravotnictví, málo nákupních dotazů).

**Čím se Google AI Overviews liší:** Už mají vaše klasické SEO signály — backlinky, autoritu stránky, tematickou relevanci. AI vrstva navíc preferuje obsah s citovanými zdroji a strukturovanými daty. Studie GEO (Aggarwal et al., 2023) zjistila, že přidání citací, citátů a statistik zvýšilo viditelnost na její vlastní metrice zhruba o 30–40 %; jednotlivé příklady v článku ukazují mnohem větší skoky, ty ale nejsou typické ani se nesčítají.

**AI Overviews nerecyklují jen klasickou Top 10.** Některé studie uvádějí překryv mezi zdroji AI Overview a běžnými organickými výsledky jen ~15 %, čísla se ale výrazně liší podle studie, data a sady dotazů. Stránky, které by se nedostaly na první stránku, můžou být s jasnými, extrahovatelnými odpověďmi citovány i tak. Praktici přesto konzistentně zjišťují, že lepší organické pozice znamenají lepší viditelnost v AI, takže statistiku o nízkém překryvu neber jako povolení vynechat SEO.

**Na co se zaměřit:**
- Podporovaný schema markup dává Vyhledávání strukturovaný kontext (například `Article`, `Product`, `Organization`). Google uvádí, že [„Strukturovaná data nejsou pro generativní AI vyhledávání vyžadována“](https://developers.google.com/search/docs/appearance/ai-features), v září 2023 zrušil HowTo rich results a 7. května 2026 přestal zobrazovat FAQ rich results (včetně dřívější výjimky pro weby vlády a zdravotnictví); než doporučíš typy schema, podívej se do skillu **schema**
- Buduj tematickou autoritu přes obsahové clustery se silným interním prolinkováním
- V obsahu uváděj jmenované citace se zdroji (ne jen tvrzení)
- Záleží na medailoncích autorů se skutečnou kvalifikací — E-E-A-T má velkou váhu
- Kde to jde, dostaň se do Knowledge Graphu Googlu (pomáhá přesné heslo na Wikipedii)
- Cil na vzorce dotazů „jak na“ a „co je“ — ty spouštějí AI Overviews nejčastěji

**Sleduj OKF.** V červnu 2026 Google představil [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) — markdownovou specifikaci pro balíčky webů čitelné agenty. Neexistuje potvrzený signál, že by s ním AI Overviews dnes počítaly, ale specifikace je zveřejněná, GitHub repozitář je pod `GoogleCloudPlatform` a je součástí Knowledge Catalogu. Jako sázka na „registrovat se brzy“ na úrovni protokolu má stejný tvar jako raná adopce schema.org před deseti lety. Jak balíček vygenerovat a servírovat, viz **Strojově čitelné soubory pro AI agenty** v hlavním `SKILL.md`.

---

## Funkce agregátorů a dodavatelů v EHP

**Ověřeno 6. prosince 2026.** Pokyny Googlu ze 4. prosince pro [agregátory](https://developers.google.com/search/docs/appearance/aggregator-feature) a [dodavatele](https://developers.google.com/search/docs/appearance/supplier-feature) rozšiřují tyto jednotky do AI Mode a AI Overviews **pro uživatele v EHP**, kde jsou tyto AI funkce dostupné. Schválení agregátoři stále musí splňovat příslušné požadavky na způsobilost/data; dodavatelé musí splňovat požadavky na účast. Umístění to nezaručuje. Standardní jednotky agregátorů/dodavatelů existují i v Jihoafrické republice, ale zdokumentované rozšíření do AI platí jen pro EHP.

**Kontrola versus viditelnost:** způsobilost pro tyto AI jednotky vyžaduje zahrnutí do funkcí generativní AI ve Vyhledávání. [Nastavení v Search Console](https://support.google.com/webmasters/answer/16908024) je celosvětově dostupné od 31. srpna 2026; prosincová změna nezavedla samostatný opt-out jen pro EHP. V Nastavení → Generativní AI ve Vyhledávání vyřazení služby odstraní její odkazy a obsah z dotčených AI funkcí, včetně AI Overviews, AI Mode a generativní AI v Discover, a zabrání tomu, aby obsah tyto odpovědi groundoval. Získáte tak kontrolu nad tímto využitím, ale přijdete o jeho zobrazení a návštěvnost. Ostatní zahrnutí/řazení ve Vyhledávání to neovlivní a nastavení neřídí trénování.

Než doporučíš změnu, zkontroluj dědění mezi nadřazenou a podřízenou službou a rozsah dotčených URL. Zaznamenej současné nastavení a baseline AI zobrazení, prokliků a navazujících konverzí. Vysvětli majiteli kompromis ve viditelnosti a před změnou se dohodněte na zamýšleném rozsahu. Volby pro trénování přes `Google-Extended` drž odděleně.

---

## ChatGPT

Webové vyhledávání ChatGPT čerpá z indexu založeného na Bingu a OpenAI provozuje vlastní vyhledávací crawler (`OAI-SearchBot`). Kombinuje to se znalostmi z tréninku, generuje odpovědi a pak cituje webové zdroje, o které se opřel.

**Čím se ChatGPT liší:** Autorita odkazů silně koreluje s citacemi. Studie SE Ranking na 129 000 doménách (listopad 2025) zjistila, že nejsilnějším jednotlivým prediktorem byly odkazující domény: weby s až 2 500 odkazujícími doménami měly v průměru 1,6–1,8 citace, weby s více než 350 000 v průměru 8,4 a nad zhruba 32 000 se citace téměř zdvojnásobily. Je to korelace a velké značky mají odkazy i všechno ostatní.

**Aktuálnost je hlavní rozlišovací faktor.** Několik studií dodavatelů uvádí, že nedávno aktualizované stránky získávají několikanásobně víc citací v ChatGPT než zastaralé. Násobky se liší podle studie a žádný není dobře zdokumentovaný, takže aktuálnost ber jako silnou tendenci a nepředpovídej podle jednoho násobku.

**Mezi signály na úrovni stránky nejvíc záleží na shodě obsahu s odpovědí.** Sellm.io natrénoval model na více než 400 000 URL napříč 10 000 dotazy (nedatovaná studie dodavatele) a zjistil, že nejsilnějším prediktorem citace bylo, jak moc podstata a struktura stránky odpovídají vlastní odpovědi ChatGPT — výrazně před autoritou domény a strukturou na stránce. Napiš přímou odpověď, jakou si otázka zaslouží, a spíš se stanete zdrojem, který bude citován.

**Kam se ChatGPT dívá mimo váš web:** V datech Profound od srpna 2024 do června 2025 (680 milionů citací) připadlo na Wikipedii 7,8 % citací ChatGPT, na Reddit 1,8 % a na Forbes 1,1 %. Tyto podíly se od té doby posunuly: změny načítání v ChatGPT ze srpna 2026 Reddit jako zdroj téměř odstranily (viz sekce o volatilitě v [agent-readiness.md](agent-readiness.md)). V pozdějším datasetu Profound získaly většinu citací firemní weby (viz [citations-vs-recommendations.md](citations-vs-recommendations.md)) a zmínky u třetích stran stále formují doporučení.

**Na co se zaměřit:**
- Investuj do získaných odkazů a autority; odkazující domény byly ve studii SE Ranking nejsilnějším korelátem
- Konkurenční obsah aktualizuj aspoň jednou měsíčně
- Strukturuj obsah tak, jak ChatGPT strukturuje své odpovědi (konverzačně, přímo, přehledně)
- Uváděj ověřitelné statistiky s jmenovanými zdroji
- Čistá hierarchie nadpisů (H1 > H2 > H3) s popisnými nadpisy

---

## Perplexity

Perplexity vždy cituje zdroje s klikacími odkazy, takže je nejtransparentnější platformou AI vyhledávání. Kombinuje vlastní index s indexem Googlu a výsledky prohání několika koly přeřazení — nejdřív načtení podle relevance, pak skórování klasickými faktory řazení, pak hodnocení kvality pomocí ML, které může zahodit celé sady výsledků, pokud nesplní prahy kvality.

**Čím se Perplexity liší:** Je to nejvíc „výzkumně orientovaný“ AI vyhledávač a jeho chování při citování tomu odpovídá. Analýzy třetích stran (2025, Perplexity je nepotvrdila) uvádějí kurátorované seznamy autoritativních domén (Amazon, GitHub, velké akademické weby), které dostávají bonus v řazení, a faktor časového úbytku, který dává čerstvému obsahu reálnou šanci na citaci.

**Perplexity má specifické preference obsahu:**
- **Viditelné sekce FAQ** — Jasné bloky otázek a odpovědí nabízejí extrahovatelné odpovědi; žádná dobře zdokumentovaná studie neizoluje nárůst ze samotného JSON-LD `FAQPage`
- **PDF dokumenty** — Veřejně dostupná PDF (whitepapery, výzkumné zprávy) mají přednost. Pokud máte autoritativní PDF obsah za formulářem, zvažte zveřejnění jedné verze.
- **Rychlost publikování** — Jak často publikujete, znamená víc než cílení na klíčová slova
- **Samostatné odstavce** — Perplexity preferuje atomické, sémanticky úplné odstavce, které může čistě vytáhnout

**Na co se zaměřit:**
- Povol PerplexityBot v robots.txt
- Přidej viditelné sekce otázek a odpovědí na časté dotazy (než přidáš strukturovaná data, zkontroluj skill **schema**)
- Hostuj PDF materiály veřejně (whitepapery, průvodce, zprávy)
- Přidej schéma Article s časovými razítky publikace a úpravy
- Piš jasné, samostatné odstavce, které fungují jako samostatné odpovědi
- Buduj hlubokou tematickou autoritu ve své konkrétní nice

---

## Microsoft Copilot

Copilot je zabudovaný napříč ekosystémem Microsoftu — Edge, Windows, Microsoft 365 a Bing Search. Spoléhá výhradně na index Bingu, takže pokud Bing váš obsah nezaindexoval, Copilot ho nemůže citovat.

**Čím se Copilot liší:** Napojení na ekosystém Microsoftu vytváří specifické příležitosti k optimalizaci. Copilot hodně cituje LinkedIn (jeho citace LinkedInu se mezi květnem a říjnem 2026 více než zdvojnásobily a jsou zhruba 6,5× vyšší než citace Redditu, podle dat Ahrefs) a přirozeně sedí i obsah z GitHubu. Copilot také dává větší váhu rychlosti stránky — načtení pod 2 sekundy je jasný práh.

**Na co se zaměřit:**
- Přihlas web do Bing Webmaster Tools (mnoho webů se přihlašuje jen do Google Search Console)
- Čti jeho přehled **AI Performance** (beta od února 2026): jak často jsou vaše stránky citovány v odpovědích AI v Copilotu a Bingu, plus **grounding dotazy**, kterými je Bing načetl. Grounding dotazy jsou interpretací požadavku ze strany Bingu, ne tím, co uživatel napsal, takže ukazují, co vyhledávač skutečně hledá. Bez dat o proklicích a bez mapování dotazu na konkrétní citaci.
- Pro rychlejší indexaci nového a aktualizovaného obsahu používej protokol IndexNow (podporuje ho i Seznam.cz)
- Optimalizuj rychlost stránky pod 2 sekundy
- Piš jasné definice entit — když obsah definuje pojem nebo koncept, udělej definici explicitní a extrahovatelnou
- Buduj přítomnost na LinkedInu (články, příspěvky a kompletní firemní stránka; viz [linkedin-ai-citations.md](linkedin-ai-citations.md)) a případně na GitHubu
- Zajisti, aby měl Bingbot plný přístup k procházení

---

## Claude

Podle zpráv byl Brave Search v březnu 2025 přidán na seznam subdodavatelů Anthropicu pro webové vyhledávání (TechCrunch, Simon Willison) a nezávislé testy spárovaly citace Clauda s výsledky Brave. Anthropic Brave nedokumentuje jako jediný zdroj a provozuje vlastní vyhledávací crawler (`Claude-SearchBot`), takže viditelnost v Brave ber jako silný signál ke kontrole, ne jako celý obraz.

**Čím se Claude liší:** Claude je při citování extrémně vybíravý. I když zpracovává obrovské množství obsahu, jeho míra citací je velmi nízká — hledá fakticky nejpřesnější a nejlépe podložený obsah k danému tématu. Obsah bohatý na data s konkrétními čísly a jasným uvedením zdroje si vede výrazně lépe než obecný obsah.

**Na co se zaměřit:**
- Ověř, že se váš obsah objevuje ve výsledcích Brave Search (hledej svou značku a klíčové pojmy na search.brave.com)
- Pokud chybí, požádej o procházení na search.brave.com/submit-url. Jen to upozorní crawler Brave: neexistuje webmasterská konzole ani odeslání sitemapy, takže zda to fungovalo, zjistíš z návštěv ze search.brave.com v analytice
- Rozhodni zvlášť, zda povolit `Claude-SearchBot` pro vyhledávací objevování, `Claude-User` pro načítání řízené uživatelem a `ClaudeBot` pro potenciální trénování modelů
- Maximalizuj hustotu faktů — konkrétní čísla, jmenované zdroje, datované statistiky
- Používej jasnou, extrahovatelnou strukturu s popisnými nadpisy
- V obsahu cituj autoritativní zdroje
- Snaž se být fakticky nejpřesnějším zdrojem ve svém tématu — Claude odměňuje přesnost
- Nespoléhej na seznamy „nejlepší X“, kde se dodavatel řadí sám. V živém testu (září 2026) Claude poznamenal, že ve výsledcích dotazu „nejlepší [kategorie]“ dominovali dodavatelé řadící sami sebe na 1. místo, a opřel se místo toho o ceny udělované porotou a reputaci mezi praktiky

---

## Meta AI a Muse

Meta AI odpovídá na otázky napříč Facebookem, Instagramem, WhatsAppem, Messengerem a brýlemi Meta. Muse, osobní agent Mety postavený na modelu Muse Spark, byl spuštěn v září 2026 a jedná za uživatele: připojuje se k aplikacím, doporučuje produkty a nakupuje je. Muse umí prohledávat celý produktový katalog Shopify a dokončit nákup přes Link by Stripe, Shop Pay a PayPal, plus přes retailové konektory jako Walmart, Best Buy, Sephora a Wayfair (TechCrunch, září 2026). Meta poskytuje Muse zdarma a počítá s poplatkem z transakcí, takže nakupování je plocha, kterou je třeba sledovat.

Meta nezdokumentovala, jaký vyhledávací index Meta AI používá ani jak vybírá zdroje. První praktické testy ukázaly, že Muse je při nákupních úkolech nespolehlivý (Tom's Guide a CNN, září 2026). Tvrzení praktiků o „řazení v Muse“ ber jako neověřená.

**Na co se zaměřit:**
- Povol `meta-webindexer`. Meta říká, že prochází weby kvůli zlepšení výsledků vyhledávání v Meta AI a aby mohla váš obsah citovat a odkazovat. O `meta-externalagent` (trénování) rozhodni zvlášť
- U fyzických produktů zajisti, aby data v katalogu Shopify byla úplná a aktuální: názvy, atributy, varianty, cena a dostupnost (viz [multilingual-and-commerce.md](multilingual-and-commerce.md))
- Uplatni základy čitelnosti pro agenty ze sekce Agentní zážitky v SKILL.md, protože Muse za uživatele stránky čte a jedná na nich
- Testuj se skutečnými prompty v aplikaci Meta AI a výsledky zaznamenávej s daty; žádný přehled citací od Mety, o který by ses mohl opřít, neexistuje

---

## Povolení AI botů v robots.txt

Nekopíruj jeden plošný allowlist. Nastavení vybírej podle zdokumentovaného účelu a pak kromě `robots.txt` zkontroluj i pravidla WAF a CDN.

```text
# Automatic search discovery
User-agent: Bingbot
User-agent: Googlebot
User-agent: OAI-SearchBot
User-agent: PerplexityBot
User-agent: Claude-SearchBot
User-agent: meta-webindexer
Allow: /

# Potential model training (publisher choice shown as disallow)
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: meta-externalagent
Disallow: /

# Gemini model training and grounding (publisher choice shown as disallow)
User-agent: Google-Extended
Disallow: /
```

Načítače vyvolané uživatelem jako `ChatGPT-User`, `Claude-User` a `Perplexity-User` jsou oddělené od automatického objevování. Chování dodavatelů se může lišit: OpenAI uvádí, že pravidla `robots.txt` se na `ChatGPT-User` nemusí vztahovat, a Perplexity říká, že `Perplexity-User` je obecně ignoruje, protože jde o načtení vyžádaná uživatelem; Meta uvádí, že `meta-externalfetcher` je může obejít. Meta také provozuje `facebookexternalhit` pro náhledy odkazů při sdílení URL v jejích aplikacích; nech ho povolený, jinak sdílené odkazy přijdou o titulek a obrázek. Zahrnutí do ChatGPT Search řiď přes `OAI-SearchBot`, ne `ChatGPT-User`. `Google-Extended` je samostatný produktový token, ne samostatný HTTP crawler; Google uvádí, že řídí určitá využití pro trénování a grounding Gemini a neovlivňuje zahrnutí ani řazení ve Vyhledávání Google.

Aktuální názvy a důsledky ověř v udržované dokumentaci dodavatelů: [OpenAI](https://developers.openai.com/api/docs/bots), [Perplexity](https://docs.perplexity.ai/docs/resources/perplexity-crawlers), [Anthropic](https://privacy.anthropic.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler), [Meta](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers) a [Google](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers).

Při implementaci nejdřív ručně prohlédni `/robots.txt`. Volitelnými pomocníky jsou dokumentace crawlerů jednotlivých dodavatelů a nástroje pro testování robots.txt. Pokud cílíš na české publikum, nezablokuj omylem ani `SeznamBot`.

---

## Kde začít

Pokud optimalizuješ pro AI vyhledávání poprvé, zaměř úsilí tam, kde skutečně je tvé publikum:

**Začni u Google AI Overviews** — Zasáhnou nejvíc uživatelů (asi 48 % dotazů sledovaných BrightEdge, únor 2026) a základy SEO pro Google už pravděpodobně máš. Přidej schema markup, uváděj v obsahu citované zdroje a posil signály E-E-A-T.

**Pak se pusť do ChatGPT** — Je to nejpoužívanější samostatný nástroj AI vyhledávání pro technologické a byznysové publikum. Zaměř se na aktuálnost (aktualizuj obsah měsíčně), autoritu domény a sladění struktury obsahu s tím, jak ChatGPT formátuje odpovědi.

**Pak rozšiř na Perplexity** — Zvlášť cenné, pokud tvé publikum tvoří výzkumníci, early adopteři nebo technologičtí profesionálové. Přidej jasné viditelné sekce otázek a odpovědí, publikuj PDF materiály a piš jasné, samostatné odstavce.

**Copilot, Claude a Meta AI mají nižší prioritu**, pokud se tvé publikum nekloní k enterprise/Microsoftu (Copilot), vývojářům/analytikům (Claude) nebo spotřebitelskému nakupování v aplikacích Mety (Meta AI a Muse). Základy — strukturovaný obsah, citované zdroje, schema markup — ale pomáhají na všech platformách.

**Kroky, které pomáhají všude:**
1. Nastav explicitní zásady pro roboty podle účelu: povol relevantní crawlery pro objevování a o trénování a načítání vyvolaném uživatelem rozhodni zvlášť
2. Implementuj podporovaný schema markup odpovídající viditelnému obsahu (`Article`, `Organization`, `Product` podle potřeby — viz skill **schema**)
3. Uváděj v obsahu statistiky s jmenovanými zdroji
4. Pravidelně aktualizuj obsah — u konkurenčních témat měsíčně
5. Používej jasnou strukturu nadpisů (H1 > H2 > H3)
6. Drž dobu načtení stránky pod 2 sekundami
7. Přidej medailonky autorů s kvalifikací
