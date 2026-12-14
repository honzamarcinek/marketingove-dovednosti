# Spotřebitelský hardware: balíček pro rozbor

Tento balíček načti, když cílová firma prodává spotřebitelům fyzická zařízení: elektroniku, chytrou domácnost, wearables, audio, kuchyňské vychytávky a další technické produkty. Růst tu přichází v launchích: špička z crowdfundingu nebo předobjednávek, recenze, které o launchi rozhodnou, a pak distribuce přes retail a Amazon, to vše omezené výrobou a zásobami.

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

- Produktové stránky s technickými parametry, „obsahem balení“, seznamy kompatibility a štítkem „předobjednávka“ nebo „odesíláme v [měsíc]“.
- Odkazy na minulou kampaň na Kickstarteru nebo Indiegogo, případně na pledge manager BackerKit.
- Loga prodejců „K dostání u“ (Best Buy, Target, Amazon; v ČR typicky Alza, Datart, CZC), stránky registrace záruky a podpory.
- Stránka ke stažení aplikace nebo firmwaru u připojených zařízení a subdoména `app.` nebo `account.`.
- `teardown.mjs detect <domain>` označí odkazy na crowdfunding (Kickstarter, Indiegogo, BackerKit), stránky s technickými parametry a obsahem balení a text o předobjednávce; pokud běží na Shopify, spusť `teardown.mjs shopify <domain>`.

## Co tu pohání růst

- **Křivku tvoří launche.** Většina tržeb přichází ve špičkách: crowdfundingová kampaň, okno předobjednávek, recenze při uvedení, vánoční sezóna a každý nový model. Čti křivku launch po launchi.
- **Recenze launch udělají, nebo pohřbí.** Techničtí recenzenti, youtubeři a dárkové průvodce určují narativ v prvních týdnech. Recenzní kusy a data embarga se plánují měsíce dopředu.
- **Zásoby omezují růst.** Vyprodání, zpoždění dodávek a nevyřízené předobjednávky mohou poptávku skrýt. Plochá křivka může znamenat vyprodáno, ne nezájem.
- **Distribuce posouvá marži:** nejdřív DTC, pak Amazon, pak velké retailové řetězce, každý s vlastním marketingem (retail media, čela regálů, Amazon Vine a Deals).
- **Příslušenství, předplatné a nové generace** generují tržby ze stávající základny zařízení po prvním prodeji.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Historie crowdfundingové kampaně | Stránka na Kickstarteru nebo Indiegogo (podporovatelé, vybraná částka, aktualizace, komentáře) a trackery denních příspěvků třetích stran, pokud existují | Velikost launche, předlaunchový seznam, který táhl první den, úrovně odměn, které se prodávaly, a zpoždění dodávek z aktualizací a komentářů |
| ★ Předlaunchový seznam | Archivované stránky „dejte mi vědět“ nebo rezervací a stránky s doporučením za dřívější přístup | Jak budovali publikum pro první den; data launche se stávají tahy |
| Data předobjednávek a odeslání | Archivované záznamy produktových stránek, ručně čtené kvůli textu „odesíláme v“ (`teardown.mjs history <url>` sleduje jen ceny) | Nevyřízené objednávky a náběh výroby; každá změna data odeslání je tah |
| ★ Vyprodání | Dostupnost na produktové stránce v čase z archivovaných záznamů a data variant ze `shopify` | Kdy poptávka předběhla nabídku, což v křivce skrývá růst |
| Recenze při launchi | Vyhledávání „[produkt] recenze“ na YouTube a technologických webech, s datem | Data embarga a které recenzenty obeslali; data recenzí se stávají tahy |
| Seeding u tvůrců | Videa tvůrců s označením daru nebo sponzorství a affiliate odkazy | Program spolupráce s tvůrci za launchem |
| Umístění v dárkových průvodcích | Vánoční dárkové průvodce velkých médií, archivované | Hnací síly poptávky ve 4. čtvrtletí |
| Přítomnost na Amazonu | Výpis na Amazonu, počet recenzí v čase, hodnocení a recenze z Vine | Podíl Amazonu na prodejích a rychlost přibývání recenzí |
| Retailová distribuce | Loga „K dostání u“, produktové stránky prodejců a tiskové zprávy | Expanze do retailu podle data |
| Generace modelů | Produktové stránky a tisk ke každé nové verzi | Tempo launchů a cyklus upgradů stávající základny |
| Příslušenství a předplatné | Katalog příslušenství a stránky předplatného | Zdroje tržeb po nákupu |
| Regulatorní záznamy | Databáze schvalování zařízení FCC pro zařízení s rádiem | Zařízení podaná před oznámením, někdy měsíce před launchem |
| Podpora a komunita | Fóra, subreddity a objem stránek podpory | Problémy s kvalitou, tlak na vratky a komunity loajálních uživatelů |

V ČR a na Slovensku sleduj i hodnocení a počty recenzí na Heurece, profily na Alze a srovnání na Zboží.cz.

## Pohled zevnitř

Se souhlasem, pod skutečnou identitou uživatele a v rámci jeho rozpočtu:
- **Přidej se na předlaunchový seznam nebo rezervaci** s vyhrazenou schránkou a zaznamenej launchovou sekvenci a nabídky pro první zájemce.
- **Kup produkt** a ponech si ho (viz funnel-hack.md). Zaznamenej upselly v pokladně (prodloužená ochrana, příslušenství), komunikaci o doručení, vložené materiály v balení, proces nastavení a aplikaci, vytvoření účtu a načasování žádosti o recenzi.
- **Podpoř kampaň** jen v rámci schváleného rozpočtu a jen pokud uživatel přijímá riziko nedodání.
- **Vratky a záruka:** přečti si podmínky. Vracej jen podle zveřejněných podmínek a ze skutečného důvodu.
- Neotvírej zařízení kvůli kopírování hardwarového designu, neporušuj softwarové podmínky a nepiš recenze produktu konkurence.

## Pravidla, která omezují kopírování

- **Schvalování zařízení FCC (USA):** zařízení s rádiem obvykle potřebují schválení dřív, než se začnou propagovat nebo prodávat. Reklama a vystavování před schválením vyžadují konkrétní upozornění a doručení spotřebitelům před schválením je zakázané. Před spuštěním předobjednávek ověř aktuální pravidlo (47 CFR 2.803).
- **Dodací lhůty:** FTC Mail, Internet, or Telephone Order Merchandise Rule vyžaduje odeslání v uvedené lhůtě (nebo do 30 dnů, pokud lhůta uvedena není) a oznámení o zpoždění s možností zrušení. Data předobjednávek musí být reálná. V ČR/EU platí, že bez dohody musí prodávající dodat do 30 dnů a spotřebitel má u online nákupu 14 dní na odstoupení od smlouvy.
- **Pravidla crowdfundingových platforem:** Kickstarter vyžaduje u hardwaru funkční prototypy a zakazuje fotorealistické vizualizace, které by šlo zaměnit za hotový produkt. Strukturu kampaně kopíruj v rámci těchto pravidel.
- **Záruka:** písemné záruky upravuje Magnuson-Moss Warranty Act, včetně zákazu rušit záruku jen kvůli použití dílů třetích stran. Několik států má zákony o právu na opravu elektroniky. V EU platí zákonná 24měsíční odpovědnost za vady a postupně se zavádí právo na opravu.
- **Tvrzení a označení:** pravidlo FTC Made in USA Labeling Rule, normy pro baterie a bezpečnost, varování podle kalifornské Proposition 65 a požadavky EU na CE a WEEE. Obsah tvůrců musí být označen podle FTC Endorsement Guides (v ČR #spolupráce/#reklama).

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Předlaunchový seznam s doporučením za dřívější přístup | **launch**, **referrals** |
| Stránka crowdfundingové kampaně a úrovně odměn | **launch**, **offers** |
| Seeding u tvůrců a program recenzí s embargem | **influencer-marketing**, **public-relations** |
| Dárkové průvodce a vánoční tlak | **public-relations**, **marketing-plan** |
| Srovnávací stránky proti předchozímu modelu a konkurenci | **competitors** |
| Proces po nákupu: nastavení, příslušenství a žádost o recenzi | **emails**, **onboarding** |
| Produktová demo videa | **video** |

## Metriky, na které se ptát

- **Velikost předlaunchového seznamu a konverze seznamu na objednávky.**
- **Prodeje v týdnu launche a počet recenzí.**
- **Sell-through:** podíl retailových zásob prodaných spotřebitelům za období.
- **Míra vratek a jejich důvody:** podle kanálu.
- **Attach rate:** příslušenství a prodloužená ochrana na zařízení.
- **Příspěvková marže podle kanálu:** DTC, Amazon a retail.
- **Míra opakovaných nákupů nebo upgradů:** majitelé, kteří koupí další model nebo příslušenství.
