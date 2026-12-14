# Automotive: balíček pro rozbor

Tento balíček načti u dealerů a dealerských skupin, výrobců automobilů (OEM), značek elektromobilů, autoservisů a prodejců dílů. Marketing v automotive se dělí mezi značku, která vytváří poptávku, a dealery, kteří ji lokálně zachytávají. Velká část důkazů leží ve výpisech skladových vozů a na tržištích třetích stran.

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

- Stránky skladových vozů s VIN, skladovými čísly a filtry „nové“, „ojeté“ a „certifikované ojeté“
- Dealerské webové platformy (Dealer.com, DealerOn, Dealer Inspire, Dealer eProcess) uvedené v patičce. `teardown.mjs stack` označí Dealer.com a Dealer Inspire
- Chatovací a leadové nástroje běžné u dealerů (CarNow, Gubagoo, ActivEngage) a nástroje pro výkup protiúčtem ve zdrojovém kódu stránky
- Stránky „Objednat servis“, „Ocenit můj vůz“, „Předschválení financování“ a „Konfigurátor“
- Sledování hovorů na každé stránce, často po odděleních (prodej, servis, díly); ověř pomocí `teardown.mjs phones <url>`
- `teardown.mjs detect <domain>` označí dealerské platformy a vzorce skladových výpisů

## Co tu pohání růst

- **Sklad je produktová stránka.** Počet nabízených vozů, rychlost jejich obratu a to, jak dobře se každý inzerát umisťuje a syndikuje, určují počet leadů.
- **Velká část nákupu probíhá na tržištích třetích stran.** Cars.com, Autotrader, CarGurus a Facebook Marketplace jsou místa, kde mnoho kupujících začíná. Dealeři tam platí za umístění a odznaky. V ČR tuto roli hraje hlavně Sauto.cz, dále TipCars a Autobazar.eu.
- **Dealerské reklamy formují co-op peníze.** OEM proplácejí část dealerské reklamy, pokud dodržuje pravidla značky, takže vzorce dealerských reklam často kopírují programy OEM.
- **Servis přináší zisk a loajalitu.** Servis vrací zákazníky zpět a servisní marketing (připomínky, akce, svolávací akce) je samostatný růstový motor.
- **Značky elektromobilů prodávají napřímo.** Bez dealerů spoléhají na rezervace, doporučovací programy, akce s testovacími jízdami a komunity majitelů.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Počet vozů skladem v čase | Záznamy skladových stránek ve Wayback Machine; počty inzerátů na tržištích | Velikost a skladba skladu (nové vs ojeté) po měsících. Velké změny se stávají tahy v moves.csv |
| ★ Umístění a odznaky na tržištích | Jejich inzeráty na Cars.com, Autotrader, CarGurus (v ČR Sauto.cz) | Za která tržiště platí, hodnocení nabídek a počty recenzí |
| Jazyk kolem cen | Skladové stránky a inzeráty | Ceny „bez smlouvání“, tržní ceny nebo příplatky, které ovlivňují konverzi |
| Servisní akce | `teardown.mjs history <url>` na stránce servisních akcí | Servisní nabídky po měsících a jak často se střídají |
| Recenze dealerů | Recenzní weby dealerů (DealerRater) a recenze Google přes Places API | Objem a témata recenzí podle oddělení |
| Sledování hovorů po odděleních | `teardown.mjs phones <url>` | Které kanály a oddělení sledují |
| Pokrytí skupiny | Stránka poboček dealerské skupiny v čase | Akvizice provozoven, s datem |
| ★ Doporučovací a rezervační programy (EV) | Doporučovací stránky, fóra majitelů, Wayback rezervačních stránek | Odměny a rezervační zálohy, které poháněly přímý prodej |
| Testovací jízdy a akce | Stránky akcí, místní kalendáře akcí | Generování poptávky přímo u spotřebitele |
| Svolávací a servisní kampaně | Databáze svolávacích akcí NHTSA (v EU systém Safety Gate) | Příležitosti pro servis a riziko pro značku, s datem |
| Stránky pro lokální vyhledávání | `teardown.mjs site` pro rodiny stránek podle modelu, města a služby | Programatické stránky pro každý model a lokalitu |
| ★ Reklamy na konkrétní vozy | Výsledky Google pro „[model] na prodej [město]“ (karusel reklam na vozidla) a reklamy Meta na automobilový sklad v knihovně reklam | Zda jejich aktuální sklad napájí placené inzeráty a na kterých platformách |
| Pobídky a leasingové akce | `teardown.mjs history <url>` na stránce akcí; stránky pobídek OEM | Které nabídky pocházejí od OEM a které přidává dealer, po měsících |
| Nábor | Kariérní stránky | Obsazení BDC (business development center), digitální role, nové prodejny |

## Pohled zevnitř

- **Žádné falešné leady.** Dealeři za leady platí a lidé na ně rychle reagují. Leadový formulář odešli jen tehdy, když uživatel opravdu nakupuje.
- Pokud uživatel nakupuje, zaznamenej dobu odezvy, použité kanály (hovor, SMS, e-mail) a frekvenci follow-upů.
- Pořiď snímky obrazovky procesu výkupu protiúčtem, předschválení financování a online nákupu. Žádost o úvěr může znamenat dotaz do registru dlužníků, takže si vyžádej výslovný souhlas a dej přednost nezávaznému předběžnému posouzení.
- U servisu si skutečný termín rezervuj jen tehdy, když ho uživatel potřebuje.

## Pravidla, která omezují kopírování

- **Pravidla FTC pro automobilovou reklamu:** pravidlo FTC CARS Rule zrušil pátý obvodní odvolací soud 27. ledna 2025 ještě před nabytím účinnosti, FTC ale dál vymáhá Section 5 proti zavádějícím cenám, zbytečným příplatkům a tvrzením o financování a několik států má vlastní pravidla pro inzerované a nabízené ceny. Než převezmeš jazyk kolem cen, ověř aktuální výklad.
- **Státní zákony o dealerské reklamě** často vyžadují konkrétní upozornění u inzerovaných cen, poplatků a pobídek.
- **Truth in Lending (Regulation Z) a Consumer Leasing Act (Regulation M):** reklamy na splátky a leasing spouštějí povinná upozornění. V ČR/EU platí obdobně zákon o spotřebitelském úvěru (povinné údaje včetně RPSN v reklamě) a zákon o ochraně spotřebitele (úplná cena včetně povinných poplatků).
- **Pravidla co-op programů OEM** omezují, co dealeři smějí říkat a ukazovat, pokud chtějí proplacení.
- **Zákony o přímém prodeji:** některé státy USA výrobcům omezují přímý prodej, což omezuje kopírování přímých modelů elektromobilek.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Rodiny stránek podle modelu, výbavy a města, které se umisťují na lokální nákupní dotazy | **programmatic-seo** |
| Rychlý proces reakce na leady přes hovor, SMS a e-mail | **revops**, **sms** |
| Servisní připomínky a akce, které vracejí majitele zpět | **emails**, **sms** |
| Žádosti o recenzi po prodeji a servisu | **referrals** |
| Doporučovací program pro majitele | **referrals** |
| Testovací jízdy a akce pro majitele | **events** |
| Reklamy na sklad a servis navázané na aktuální zásoby | **ads** |

## Metriky, na které se ptát

- **Leady na vůz skladem** a poměr leadů k prodeji
- **Rychlost reakce na lead:** minuty do první odpovědi
- **Doba obratu:** jak dlouho vozy stojí na skladě
- **Náklady na prodej** podle zdroje (tržiště, placené vyhledávání, sociální sítě)
- **Udržení v servisu:** podíl kupujících, kteří se vracejí do servisu
- **Zakázky placené zákazníkem:** tržby ze servisu za měsíc
