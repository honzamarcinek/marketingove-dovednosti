# Finance: balíček pro rozbor

Tento balíček načti u fintech aplikací, bank a družstevních záložen, poskytovatelů úvěrů, vydavatelů karet, pojišťoven a firem pro správu majetku nebo brokerů. Růst ve financích stojí na důvěře, regulovaných nabídkách a placené distribuci přes srovnávače a regulátoři o těchto firmách zveřejňují víc tvrdých dat než téměř o jakémkoli jiném odvětví.

Pojišťovny a pojišťovací agentury by měly načíst i [insurance.md](insurance.md).

## Obsah
- Jak segment poznat
- Co tu pohání růst
- Signály ke sběru
- Pohled zevnitř
- Pravidla, která omezují kopírování
- Postupy, které se obvykle dají převzít
- Metriky, na které se ptát

---

## Jak segment poznat

- Upozornění v patičce: „Member FDIC“, „Equal Housing Lender“, „NMLS ID“, „Securities offered through“, „Member SIPC“, „Banking services provided by [partner bank]“ (v ČR typicky „regulováno ČNB“, číslo licence, upozornění na RPSN)
- Partnerská banka uvedená v patičce znamená fintech postavený na sponzorské bance v modelu banking-as-a-service. Růst pak závisí na tom, co sponzor dovolí
- Stránky s úroky, APY, APR (RPSN), „ověřte si svou sazbu“, „získat nabídku“ a kalkulačky
- Nástroje pro identitu, ověření a propojení účtů v registračním procesu (Plaid, Socure, Persona, Alloy, Onfido). Obvykle se načítají na registrační stránce, ne na domovské, takže zkontroluj zdrojový kód té stránky; `teardown.mjs stack` je nesleduje
- Výpisy v obchodech s aplikacemi v kategorii Finance, často s webovou aplikací, která řeší jen registraci
- `teardown.mjs detect <domain>` označí jazyk upozornění (Member FDIC, NMLS, APY, SIPC)

## Co tu pohání růst

- **Křivkou hýbou nabídky.** Vyšší APY, bonus za založení, úvodní 0% APR nebo sazba cashbacku často vysvětlí skok v růstu lépe než jakákoli změna obsahu nebo reklamy. Datuj každou změnu nabídky.
- **Hlavním placeným kanálem jsou srovnávače a affiliate weby.** NerdWallet, Bankrate, Credit Karma, The Points Guy, LendingTree, Policygenius a podobné weby se umisťují na dotazy s vysokým záměrem a dostávají zaplaceno za schválený účet. Umístění se tam kupuje, vyjednává a střídá. V ČR tuto roli hrají např. Finparáda, Kurzy.cz, Banky.cz a srovnávače pojištění.
- **Vyhledávání je YMYL („your money or your life“).** Google drží finanční obsah na vyšší laťce, takže autoři a recenzenti s kvalifikací a redakční pravidla znamenají víc než objem.
- **Doporučovací programy platí hotovostí.** Programy „Dej 1 000 Kč, dostaň 1 000 Kč“ jsou běžné a u spotřebitelských fintechů často přivádějí velký podíl nových účtů.
- **Míra schválení hlídá vstup do funnelu.** U úvěrů a karet marketing funguje jen tehdy, když underwriting schválí dost žadatelů, takže krok předběžného posouzení je součástí růstového motoru.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Objem stížností po měsících | `teardown.mjs cfpb <company>` (databáze spotřebitelských stížností CFPB). Vypíše názvy, které databáze používá; pokud první shoda nesedí, spusť znovu s `--exact "Name"` | Zástupný ukazatel růstu (stížnosti rostou se zákazníky) a mapa slabin podle produktu a problému. Špičky se stávají tahy v moves.csv |
| ★ Vklady a aktiva bank po čtvrtletích | `teardown.mjs fdic <bank>` (FDIC BankFind, jen banky pojištěné u FDIC); čtvrtletní výkazy NCUA pro družstevní záložny | Skutečná čísla růstu bank a záložen, ne odhady. U fintechu zkontroluj sponzorskou banku. V ČR zveřejňují banky čtvrtletní informace na webu podle požadavků ČNB |
| ★ Výkazy pro SEC | `teardown.mjs filings <company>` | U veřejně obchodovaných firem: počty zákazníků nebo účtů, marketingové výdaje, formulace o CAC a návratnosti, účty s vkladem. Prospekty S-1 často popisují růstový playbook srozumitelně. Formuláře D datují soukromá kola |
| ★ Zveřejnění o sponzorské bance | Patička fintechu, podmínky a smlouva o vkladu, pak `teardown.mjs fdic <partner bank>` | Která banka drží vklady, kdy banku přidali nebo vyměnili a vlastní růst vkladů sponzorské banky |
| Záznamy poradců a brokerů | SEC Investment Adviser Public Disclosure (Form ADV) a FINRA BrokerCheck (v ČR seznamy regulovaných subjektů ČNB) | Spravovaná aktiva, počty klientů a data registrace poradců a obchodníků s cennými papíry |
| ★ Historie bonusů za založení a doporučení | Blogy sledující bonusy, např. Doctor of Credit, plus záznamy promo stránky ve Wayback Machine | Každé spuštění, navýšení a konec bonusu, s datem. Každá změna se stává tahem |
| Historie úroků a APY | Archivované záznamy stránky s úroky, čtené ručně (`teardown.mjs history <url>` zachytí částky v měně, ne procenta jako APY) | Kdy zvýšili nebo snížili sazby oproti konkurenci |
| Umístění na srovnávačích | Vyhledej „nejlepší [produkt]“ na hlavních srovnávačích; Wayback těchto žebříčků | Na kterých seznamech jsou, jejich pozice v čase a kdy se na ně dostali nebo z nich vypadli |
| Podmínky affiliate programu | Jejich partnerská stránka a výpisy v affiliate sítích | Model odměn a které partnery získávají |
| Obsah od kvalifikovaných autorů | Podpisy autorů a recenzentů, stránky redakčních zásad | Zda investují do signálů důvěry pro YMYL |
| Kalkulačky a nástroje | `teardown.mjs site` pro rodiny stránek `/calculator` nebo `/tools` | Nástroje zdarma, které zachytávají poptávku ve vyhledávání po sazbách a splátkách |
| Pořadí a recenze v obchodech s aplikacemi | Historie v App Store a Google Play | Adopce u spotřebitelů a témata recenzí |
| Regulatorní zásahy | Vymáhací akce CFPB, příkazy státních regulátorů, zásahy SEC a FINRA (v ČR sankční rozhodnutí ČNB) | Události, které zastavily růst, nebo praktiky, se kterými museli skončit |
| Rozsah licencí | NMLS Consumer Access pro poskytovatele úvěrů; vyhledávání u státních pojišťovacích úřadů | Ve kterých státech smějí prodávat a kdy přibyla každá licence |

## Pohled zevnitř

- **Před jakoukoli žádostí si vyžádej výslovný souhlas uživatele.** Založení vkladového účtu obvykle znamená jen měkkou kontrolu, ale žádost o kreditní kartu, úvěr nebo úvěrový rámec může znamenat tvrdý dotaz do úvěrového registru uživatele. Vysvětli důsledky a dej přednost procesům předběžného posouzení s textem „neovlivní vaše úvěrové skóre“.
- Nikdy nežádej o úvěr, pojištění nebo účet na cizí jméno. Nikdy nezadávej nepravdivé údaje o příjmu, zaměstnání nebo identitě. To je podvod, ne průzkum.
- Pořiď snímky procesu předběžného posouzení, upozornění zobrazených v každém kroku a způsobu prezentace nabídky (rozpětí sazeb, formulace „již od“, podmínky).
- Zaznamenej onboardingové e-maily a výzvu doporučovacího programu: kdy tě žádají o doporučení a jaká je odměna.
- U pojištění si vyžádej nabídku se skutečnými údaji uživatele jen tehdy, když souhlasí s jejich sdílením. Formuláře na srovnávačích a webech generujících leady často předávají údaje několika pojišťovnám a agentům, takže si nejdřív přečti text souhlasu.

## Pravidla, která omezují kopírování

- **Truth in Lending Act (Regulation Z)** a **Truth in Savings Act (Regulation DD):** spouštěcí údaje v reklamě (sazba, výše splátky) vyžadují konkrétní upozornění. Zkopírovat „již od 4,99 %“ znamená převzít i povinnost upozornění. V ČR/EU zákon o spotřebitelském úvěru vyžaduje v reklamě s údaji o ceně úvěru reprezentativní příklad včetně RPSN.
- **UDAAP:** CFPB dohlíží na nekalé, klamavé nebo zneužívající praktiky. Podmínky bonusů a tvrzení „zdarma“ bývají častým terčem.
- **FINRA Rule 2210 a marketingová pravidla SEC** upravují komunikaci obchodníků s cennými papíry a poradců, včetně referencí a tvrzení o výkonnosti. V EU platí obdobně pravidla MiFID II pro marketingová sdělení.
- **Státní pojišťovací regulace** a licence omezují, kdo smí v kterém státě nabízet a prodávat.
- **Pravidla platforem:** Google Ads v mnoha zemích vyžaduje ověření finančních služeb a omezuje některé produkty (například krátkodobé půjčky). Meta řadí reklamy na úvěry, pojištění, bankovnictví, investice a platby do zvláštní kategorie Financial Products and Services (v lednu 2025 nahradila kategorii Credit), která omezuje cílení podle věku, pohlaví a lokality a lookalike publika.
- **Pravidla férového úvěrování** (ECOA a u hypoték a úvěrů souvisejících s bydlením Fair Housing Act) omezují cílení publika u reklam na úvěry.
- Než převezmeš nabídku, tvrzení nebo strukturu reklamy u regulovaného produktu, poraď se s právníkem.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Oboustranný hotovostní doporučovací program s jasnými podmínkami | **referrals** |
| Kalkulačky sazeb, splátek a úspor, které se umisťují na dotazy se záměrem | **free-tools**, **programmatic-seo** |
| Krok předběžného posouzení, který ukáže nabídku před úplnou žádostí | **signup**, **cro** |
| Dostat se na srovnávače a žebříčky „nejlepší X“ | **link-building**, **public-relations** |
| Obsah od kvalifikovaných autorů s odbornou kontrolou pro YMYL dotazy | **content-strategy**, **seo-audit** |
| Časově omezený bonus nebo akční sazba s jasným datem konce | **offers**, **launch** |
| Lifecycle e-maily, které dovedou nový účet k prvnímu vkladu nebo prvnímu použití | **emails**, **onboarding** |

## Metriky, na které se ptát

- **Účty s vkladem:** účty, na kterých jsou peníze, ne registrace
- **Míra schválení:** podíl schválených žádostí
- **Náklady na účet s vkladem** a náklady na schválenou žádost
- **Vklady na účet** nebo zůstatky na zákazníka
- **Aktivace:** první vklad, první transakce nebo nastavené zasílání výplaty
- **Podíl doporučení:** podíl nových účtů z doporučovacího programu
- **Míra stížností:** stížnosti na tisíc zákazníků v čase
