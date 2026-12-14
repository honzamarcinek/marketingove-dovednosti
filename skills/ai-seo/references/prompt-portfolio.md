# Návrh portfolia promptů

Které prompty sleduješ, rozhoduje o tom, co tvá čísla viditelnosti v AI znamenají. Portfolio nacpané slovníkovými otázkami bude hlásit zdravou viditelnost, zatímco budeš prohrávat každý užší výběr. Tato reference popisuje, jak prompty vybírat, seskupovat, verzovat a jak často je spouštět, včetně vícekrokových nákupních konverzací, které jednotlivé prompty nezachytí.

## Začni otázkou měření

Než vybereš jediný prompt, zapiš si rozhodnutí, které budou čísla řídit. „Jsme v užším výběru kupujících [kategorie] ze středního trhu v USA?“ potřebuje jiné portfolio než „Opravil přepis dokumentace to, jak Claude popisuje limity našeho API?“

## Stav na skutečné poptávce

Používej slova, která kupující skutečně píšou. Podle preference:

1. Prompty, které kupující uvádějí přímo (doplňující otázka „Na co jste se AI ptali?“ u pole „jak jste se o nás dozvěděli“, poznámky z obchodních hovorů)
2. Data o poptávce po promptech z nástroje pro sledování, pokud je máš
3. Výzkum zákazníků, tikety podpory, vlákna v komunitách a námitky z obchodu
4. Tvé vyhledávací výrazy, přepsané tak, jak by je člověk formuloval asistentovi

Neměň mechanicky seznam klíčových slov v otázky. „crm malá firma“ a „Jaké CRM má používat agentura o 5 lidech, která žije v Gmailu?“ načtou různé zdroje.

## Pokryj rodiny záměrů

| Rodina | Příklad tvaru |
|---|---|
| Objevování kategorie | „Jaké nástroje týmy používají na [úkol]?“ |
| Výzkum problému a řešení | „Jak zastavím [problém]?“ |
| Srovnání a alternativy | „[Vy] vs [konkurent]“, „alternativy k [konkurent]“ |
| Doporučení a „nejlepší pro“ | „Nejlepší [kategorie] pro [segment nebo omezení]“ |
| Důvěra, riziko a validace | „Je [vy] důvěryhodné?“ „Má [vy] SOC 2?“ |
| Cena, dostupnost, kompatibilita, limity | „[Vy] ceník“, „Funguje [vy] s [nástroj]?“ |
| Implementace a řešení problémů | „Jak nastavím [vy] s [stack]?“ |
| Lokální, nákupní nebo regulované | Jen když se na byznys vztahují |

Rodiny váž podle hodnoty pro byznys. Citace u definiční otázky málokdy něco prodá; viz filtr podle tržeb v kroku auditu v SKILL.md.

## Tři kohorty

| Kohorta | Účel | Pravidla |
|---|---|---|
| **Stabilní jádro** | Měření trendu | Mění se zřídka a jen přes verzování. Tohle je sada, o které reportuješ. |
| **Průzkumná** | Nově vznikající poptávka, nové segmenty, noví konkurenti | Volně rotuje. Prompty, které se osvědčí, povyš do jádra. |
| **Diagnostické kontroly** | Známé výsledky, které ti řeknou, zda se měření neposunulo | Zahrň prompty, kde by ses měl objevit vždy (název tvé značky), a nikdy (nesouvisející kategorie). Pokud se pohnou, změnil se nástroj nebo vyhledávač a tvá práce s tím nemá nic společného. |

Vyhledávače, trhy, jazyky a persony drž jako samostatné konfigurace. Běh v americké angličtině v ChatGPT a německý běh v Gemini jsou různá měření; viz [multilingual-and-commerce.md](multilingual-and-commerce.md). Pro český trh měř české prompty zvlášť — na malém jazykovém trhu mají modely méně českých zdrojů a výsledky se od anglických často výrazně liší.

Varianty parafrází přidávej jen tam, kde potřebuješ měřit citlivost na formulaci. Jinak varianty stejného záměru slouč do jednoho hlavního promptu.

## Jak často spouštět

Dva režimy podle velikosti portfolia:

- **Široké portfolio (stovky promptů):** obvykle stačí jednou denně. Ve srovnání 753 promptů napříč sedmi platformami za dva týdny od Profound se odhady viditelnosti při jednom běhu denně vešly zhruba do dvou procentních bodů od spouštění každého promptu desetkrát denně (Profound, červenec 2026). Další běhy pomohly víc podílu citací než viditelnosti a neodstranily denní drift platforem. Složení znamenalo víc než frekvence.
- **Malá sada (10–20 promptů z auditu svépomocí), krátké experimenty nebo přesnost podílu citací:** každý prompt spusť několikrát (3–5 na platformu) a reportuj míru s velikostí vzorku, jak popisuje sekce o monitoringu v SKILL.md. S málo prompty je jeden běh na prompt většinou šum.

Profound prodává sledování viditelnosti v AI, takže tato čísla ber jako výzkum dodavatele z jednoho nastavení. Mezi další nástroje patří Ahrefs Brand Radar, Semrush, Peec AI, Otterly a ZipTie; než porovnáš jejich čísla, ověř, co každý z nich vzorkuje.

## Verzuj portfolio

- Dej portfoliu číslo verze a každé přidání, odebrání a změnu vah zaznamenej s datem a důvodem.
- Nikdy neporovnávej dvě období, která používala podstatně odlišná portfolia. Přepočítej na promptech, které obě období sdílejí.
- Během experimentu jádro zmraz.

## Výsledky čti podle témat a před tvorbou nového opravuj

Portfolio hodnoť podle nákupního tématu, ne prompt po promptu. „Nejlepší auth API“, „poskytovatel SSO pro SaaS“ a „nástroje pro SAML autentizaci“ jsou jedno téma. U každého tématu spočítej, jak často se ty a každý konkurent objevujete napříč jeho prompty a běhy: konkurent v 18 z 25 běhů, zatímco ty ve 4, je místo, kde začít — ne jeden prompt, kde jste se oba jednou objevili.

U témat, která prohráváš:

1. **Otevři zdroje, které vyhledávač citoval, když vyhráli konkurenti.** Zaznamenej stránku, doménu, typ stránky a kterého konkurenta zmiňuje. Po 20–30 promptech se stejné stránky a domény opakují.
2. **Ověř, zda už nemáš stránku, která by měla vyhrávat.** Pokud existuje, zjisti, proč se neobjevuje (špatný záměr, zastaralá, odpověď zahrabaná, chybí důkaz nebo srovnání, které má vítězná stránka), než napíšeš novou. Dvě slabé stránky na jedno téma jsou horší než jedna opravená.
3. **Vyluč technickou vrstvu** (indexace, přístup crawlerů, interní odkazy), než cokoli přepíšeš.
4. **Rozhodni o opravě:** nová stránka, lepší stávající stránka, aktualizovaná fakta, nebo zdroje třetích stran (srovnávací stránky a diskuse, kde chybíš).
5. **Spusť znovu identické portfolio**, jakmile jsou změny prolezené, se stejnými prompty a vyhledávači, a porovnej po tématech.

*Metoda mezer podle témat převzata z AI search auditu od Jam (říjen 2026).*

## Vícekrokové nákupní cesty

Kupující u jednoho promptu nekončí. Obchodní konverzace v ChatGPT končily po jednom kroku méně často než informační a obchodní záměr vzrostl za rok ze 13,9 % na 19,2 % vzorkovaných konverzací (Profound, srpen 2026; vzorkované a modelované odhady). Dřívější výzkum Profound zjistil, že webové citace se soustřeďují v úvodních krocích výzkumné konverzace (Profound, data za Q4 2025). Úvodní prompt tedy rozhoduje, které zdroje se načtou, a pozdější kroky rozhodují, kdo v užším výběru zůstane.

Zmapuj cestu podle fází a pro každou napiš jeden úvodní prompt a dvě nebo tři realistické doplňující otázky:

| Fáze | Typická doplňující otázka |
|---|---|
| Definovat potřebu | „Na co se mám u [kategorie] zaměřit?“ |
| Sestavit užší výběr | „Které z nich fungují pro [omezení]?“ |
| Porovnat | „Jak si [A] stojí proti [B] v [kritérium]?“ |
| Ověřit | „Na co si uživatelé u [A] stěžují?“ |
| Vyřešit riziko | „Můžu přejít z [stávající řešení], aniž bych přišel o [data]?“ |
| Vybrat | „Co bys vybral pro tým, jako je můj?“ |

Konverzaci veď v jedné relaci a u každého kroku zaznamenej, zda jsi byl zmíněn, doporučen, citován nebo vypadl, a rámování kolem zmínky. Krok, ve kterém z užšího výběru vypadneš, je mezera v obsahu nebo důkazech, kterou je třeba opravit. Zmínku, zařazení do užšího výběru, rámování a citace sleduj zvlášť; viz žebříček viditelnosti v [citations-vs-recommendations.md](citations-vs-recommendations.md).

Nejdřív rozhodni, zda na nákupních konverzacích s AI pro danou kategorii vůbec záleží. Profound ve stejné studii zjistil, že podíl obchodního záměru se mezi obory lišil zhruba desetinásobně.

---

*Původ frameworku: návrh kohort, režimy frekvence a mapa cesty převzaté (přeformulované a přestrukturované) ze skillů ai-prompt-portfolio-builder a commercial-ai-journey-mapper od Profound pod licencí MIT a ze studií, které citují (červenec a srpen 2026), uvedeno.*
