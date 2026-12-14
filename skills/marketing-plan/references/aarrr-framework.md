# Rámec AARRR — úvod pro řazení kroků v plánu

AARRR („pirátské metriky“ Davea McClurea) je páteří každého plánu, který tento skill vytváří. Tento dokument je úvod + rozhodovací pravidla, kdy která fáze dostane prioritu.

## Obsah

- [Pět fází](#pět-fází)
- [Proč AARRR pro řazení plánu](#proč-aarrr-pro-řazení-plánu)
- [Značka a obsah — ne fáze, ale průřezová vrstva](#značka-a-obsah--ne-fáze-ale-průřezová-vrstva)
- [Diagnostika hlavního omezení — která fáze AARRR má největší páku?](#diagnostika-hlavního-omezení--která-fáze-aarrr-má-největší-páku)
- [Strategické vzorce fázi po fázi](#strategické-vzorce-fázi-po-fázi)
- [Jak přiřadit krok k fázi](#jak-přiřadit-krok-k-fázi)
- [Když rozdělení podle AARRR není rovnoměrné](#když-rozdělení-podle-aarrr-není-rovnoměrné)
- [Poznámka k pořadí prezentace](#poznámka-k-pořadí-prezentace)

## Pět fází

| Fáze | Otázka | Běžné metriky |
|---|---|---|
| **A**cquisition (akvizice) | Jak se o nás dozvídají cizí lidé? | Návštěvy, MQL, relace na stránce registrace, návštěvy v app storu, CAC podle kanálu |
| **A**ctivation (aktivace) | Když nás vyzkoušejí, zažijí něco, co je přesvědčí? | Míra dokončení registrace, time-to-value, % lidí, kteří dokončí první klíčovou akci, poměr trial → placený |
| **R**etention (udržení) | Zůstávají a prohlubují vztah? | DAU/WAU/MAU, retence v 1./4./12. týdnu, churn |
| **R**eferral (doporučení) | Přivádějí udržení uživatelé další? | Virální koeficient, NPS, atribuce ambasadorů |
| **R**evenue (tržby) | Kolik platí, kdo platí, jak se to zhodnocuje? | ARPU, LTV, expanzní tržby, ARR / MRR |

> **Pravidlo hranice registrace.** *Záměr* registrace (cizí člověk přijde na stránku registrace) patří do Acquisition. *Dokončení* registrace a vše po něm (první klíčová akce, trial → placený) patří do Activation. Toto pravidlo uplatňuj konzistentně ve všech dokumentech i v šabloně plánu.

## Proč AARRR pro řazení plánu

Ze tří důvodů.

**1. Označení fáze funnelu vynucuje prioritizaci.** Bez AARRR se marketingové plány organizují podle kanálů („tady je SEO plán, tady plán pro sociální sítě, tady plán pro placené kanály“). Kanály mohou řešit víc fází; označení podle fáze místo toho klade užitečnější otázku: *která fáze funnelu je teď hlavním omezením?*

**2. Nejdřív ucpi díru, pak lij vodu.** Otázka aktivace/udržení („konvertuje funnel při dané expozici v přijatelné míře?“) má obvykle větší páku než otázka akvizice („jak získat větší expozici?“). Řazení podle AARRR tohle přirozeně odhalí.

**3. Debata o tržbách / doporučeních je poctivá.** Většina marketingových plánů pohřbí monetizaci pod „růst“ a doporučení berou jako zbožné přání. AARRR vynucuje explicitní zpracování obojího.

## Značka a obsah — ne fáze, ale průřezová vrstva

Častá chyba: udělat ze „Značky“ nebo „Obsahu“ šestou škatulku. Nejsou — slouží každé fázi.

- **Brand voice** řídí každý kus copy ve všech fázích
- **Obsah** živí akvizici (SEO, sociální sítě), aktivaci (onboardingové copy), udržení (lifecycle e-maily), doporučení (podklady pro ambasadory) i tržby (stránky s ceníkem, obchodní materiály)

V plánu se značka/obsah objevuje jako strategický rámec (sekce 2) a průřezově v operačním stacku sekce 11 — nikdy jako samostatná sekce AARRR.

## Diagnostika hlavního omezení — která fáze AARRR má největší páku?

U každého klienta bude hlavním omezením jedna nebo dvě fáze AARRR. Plán tam řadí kroky jako první.

**Rozhodovací pravidla:**

### Pokud nemáš žádné uživatele → začni akvizicí
- Fáze před spuštěním / den 0 / waitlist
- Neexistují žádná data z funnelu
- Páka = získání prvních 100 uživatelů

### Pokud máš uživatele, ale odcházejí → začni aktivací
- Registrace přicházejí, ale míra aktivace je nízká
- Konverze v App Storu je slabá
- Dokončení onboardingu je rozbité
- Poměr den 1 → placený je mnohem nižší než den 30 → placený (produkt s časem konvertuje, ale onboarding k tomu nepřemostí)
- Páka = přemostit registraci k prvnímu pocítěnému přínosu

### Pokud aktivace funguje, ale uživatelé odcházejí → začni udržením
- Retence v 1. měsíci je pod normou kategorie
- Aktivovaní uživatelé přestanou produkt používat během 7–14 dní
- LTV je krátké
- Páka = lifecycle, prohlubování zapojení, prevence churnu

### Pokud je udržení silné, ale růst pomalý → začni doporučením / tržbami
- Udržení uživatelé produkt milují, ale nesdílejí ho
- Doporučení přicházejí nestrukturovaně
- Pricing nebyl pořádně otestován
- ARPU je nízké vzhledem k dodávané hodnotě
- Páka = mechaniky word-of-mouth + optimalizace pricingu (tyhle se často sejdou)

### Pokud vše funguje v malém měřítku → začni akvizicí (škálováním)
- Funnel je zdravý
- Otázka je jen „víc“
- Tohle je problém škálování „po dosažení fitu“

## Strategické vzorce fázi po fázi

### Akvizice

**Diagnostická otázka:** Kde je mezera mezi povědomím na úrovni TAM a současným objemem ve funnelu? Které kanály jsou nasycené konkurencí a které jsou otevřené?

**Běžné akviziční kroky:**
- Strategie SEO obsahu (organické zhodnocování)
- Kanály vedené zakladatelem (LinkedIn, X, Substack pro B2B; Instagram/TikTok pro D2C)
- Placená akvizice (až se odemkne rozpočet)
- Optimalizace listingu v App Storu / Play Storu / na marketplace
- PR a zesilování důvěryhodných kotev
- Eventy (živé, webináře, přednášky na konferencích)
- Partnerství (výměny v newsletterech, co-marketing integrací, resellerští / agenturní partneři)
- Hardwarová / obchodní plocha (SEO na Shopify + Amazon pro hybridní byznysy; v ČR také Heureka a Zboží.cz)
- Podpora B2B prodeje (případové studie, partnerské stránky, vertikální obsah)

**Princip řazení:** Nejdřív postav organický základ, který se zhodnocuje (SEO + kanály vedené zakladatelem + obsah + zesílení PR + ambasadoři). Placené kanály vrstvi až na fungující organický základ. Předčasné placené kanály zesilují to, co je rozbité.

### Aktivace

**Diagnostická otázka:** Kde v první relaci se uživatel rozhodne „tohle mi funguje“, nebo „tohle mi nefunguje“? Co mu brání k tomu momentu dojít?

**Běžné aktivační kroky:**
- Opravy základů (rozbité brány, rozbité kroky registrace, rozbitý paywall)
- Testy / přestavba onboardingu (často jediný krok s největší pákou)
- Přepsání listingu v App Storu (práh k trialu)
- Pořadí spouštění lifecycle flow (kdy spustit onboardingové e-maily)
- Struktura paywallu + délka trialu
- Most z free na placenou verzi (upselly v aplikaci, měkké paywally)

**Princip řazení:** Dostaň uživatele k prvnímu pocítěnému přínosu co nejrychleji. Vše, co přidává tření mezi „uživatel otevře aplikaci“ a „uživatel zažije to, co ho přesvědčí“, je kandidátem na odstranění.

### Udržení

**Diagnostická otázka:** Proč uživatelé odcházejí? Co by je udrželo? Jaký je „druhý moment hodnoty“ po tom prvním?

**Běžné kroky pro udržení:**
- Lifecycle e-mailové flow: onboarding, reaktivace neaktivních uživatelů, po nákupu, win-back
- Centra předplatného / preferencí
- Sjednocení churnu (definice metrik se často napříč systémy neshodují)
- Aktivační cesty z hardwaru na software (pro hybridní byznysy)
- Výchozí roční tarify / struktura pricingu (prolíná se s tržbami)
- Podpora jako marketing (osobní momenty, které vytvářejí příběhy)
- Komunita + sítě praktiků

**Princip řazení:** Lifecycle flow spouštěj v pořadí podle toho, jak stabilní je jejich obsah. Hardwarové flow po nákupu jdou první (neodkazují na obrazovky v aplikaci, které se mohou změnit). Onboardingové e-maily jdou poslední (odkazují na UI, které se může změnit). Win-back je čtvrtletní kampaň, ne jednorázové flow.

### Doporučení

**Diagnostická otázka:** Existuje zájem o doporučování, který se nezachytává? Jaký je přirozený moment „sdílej po zažití hodnoty“ v produktu?

**Běžné kroky pro doporučení:**
- Ambasadorský / affiliate program (začni s lidmi, kteří se sami hlásí, ne studeným náborem)
- Momenty sdílení po zažití hodnoty zabudované v produktu (výzvy k reflexi, oslavy milníků)
- Zesílení přes zakladatele (zakladatel jako doporučitel číslo nula)
- Dlouhodobé sítě expertů / průvodců (Guides) / certifikovaných hostitelů (pro byznysy, které tvoří kategorii)
- Dárkové flow (spotřebitelské / hardware)
- Oboustranná doporučení (odměna pro doporučitele i doporučeného)

**Princip řazení:** Začni s těmi, kdo už se hlásí. Pokud máš 5 ambasadorů, kteří se ozvali sami, spusť to s těmi 5 — nečekej na „kompletní program“. Iteruj podle toho, co ti řeknou.

### Tržby

**Diagnostická otázka:** Nemá firma příliš nízké ceny? Slabé balíčky? Chybějící upsell? Jaká je „správná“ cenová disciplína vzhledem k LTV a brand voice?

**Běžné kroky pro tržby:**
- Audit pricingu (co se dnes skutečně účtuje vs. co je v ceníku?)
- Výchozí roční tarify
- Formalizace bundlů hardware → software
- Optimalizace obchodu / produktových stránek
- B2B případové studie + obchodní materiály
- Označení dlouhodobých zdrojů hodnoty (data, expanze, enterprise) — označit, nerealizovat

**Princip řazení:** Před testováním změn proveď audit pricingu. Překvapivě často „implikovaný“ pricing v dashboardu neodpovídá ceně v ceníku — slevy, triály nebo mix tarifů zkreslují čtení. Nejdřív zjisti skutečný stav. (V ČR/EU navíc pozor na zákon o ochraně spotřebitele: sleva se musí vztahovat k nejnižší ceně za posledních 30 dní.)

## Jak přiřadit krok k fázi

Některé kroky jasně patří do jedné fáze. Jiné se překrývají. Pravidlo:

**Přiřaď krok do fáze, kde dopadne jeho hlavní měřitelný dopad.**

Příklady:
- „Přepsat listing v App Storu v duchu brand voice“ — zasahuje akvizici (organické objevení) i aktivaci (práh k trialu). Hlavní dopad = aktivace (konverzní poměr na trial). Přiřaď k aktivaci, zmiň přesah.
- „Přepsání stránky masky na oči na Shopify“ — zasahuje akvizici (organické hledání masky na spaní) i tržby (konverze na prodej). Hlavní dopad = tržby (transakce). Přiřaď k tržbám, zmiň přesah.
- „Alexova kadence na LinkedInu“ — akvizice (horní část funnelu pro D2C předplatitele).
- „Customer.io Flow 6 (maska na oči po nákupu)“ — udržení (prohlubuje zapojení kupujících hardwaru) s přesahem do aktivace (aktivační cesta z hardwaru k prémiové aplikaci).

V případě pochybností: kde by odstranění tohoto kroku bolelo nejvíc? Tam ho přiřaď.

## Když rozdělení podle AARRR není rovnoměrné

U většiny klientů plán nebude mít stejný objem ve všech fázích. To je v pořádku — a stojí za to to ukázat jako diagnostiku.

- **Rozsáhlá sekce akvizice** = klient má product-market fit, ale úzkým hrdlem je horní část funnelu. Časté u raných firem se silnými metrikami udržení.
- **Rozsáhlá sekce aktivace** = klient má návštěvnost, ale konverze je rozbitá. Často produkty v betě.
- **Rozsáhlá sekce udržení** = klient má problém s churnem. Často produkty ve střední fázi, které se rozrostly za PMF bez lifecycle infrastruktury.
- **Rozsáhlá sekce doporučení** = klient má loajalitu, ale žádné mechaniky word-of-mouth. Často spotřebitelské produkty s nadšenými uživateli.
- **Rozsáhlá sekce tržeb** = klient má příliš nízké ceny nebo mu chybí monetizační vrstvy. Časté u nástrojů, které přecházejí z free na placený model.

Pokud plán skončí rovnoměrně rozložený do všech pěti fází, diagnostika byla nejspíš slabá — znovu projdi vstupní informace o stavu funnelu a najdi, kde je hlavní omezení.

## Poznámka k pořadí prezentace

AARRR vždy prezentuj v pořadí (akvizice → aktivace → udržení → doporučení → tržby) bez ohledu na pořadí priorit.

Jde o mentální model čtenáře. Zakladatelé čekají, že funnel poteče shora dolů. Pokud má největší páku udržení, ale začneš udržením, čtenář musí přepínat kontext.

Prioritu signalizuj ve shrnutí pro vedení (sekce 1) — tam pojmenuj největší sázky. Rozpis podle AARRR pak prochází funnel v pořadí, přičemž sekce s největší pákou je nejdelší a nejpodrobnější.
