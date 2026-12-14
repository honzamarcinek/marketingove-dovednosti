# Akce a zábava: balíček pro rozbor

Tento balíček načti u akcí se vstupenkami, kulturních a koncertních prostor, festivalů, konferencí provozovaných jako byznys, sportovních týmů, živé zábavy a turistických atrakcí. Každá akce je launch s pevným termínem: poptávka roste přes sekvenci oznámení a prodejních fází a kapacita v den akce propadá. Příběh růstu spočívá v tom, jak řadí oznámení, cenové fáze a jak zaplní poslední místa.

U firmy, která pořádá webináře nebo akce jako marketingový kanál, použij místo toho skill **events**.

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

- Hlavní výzva k akci „Koupit vstupenky“, „Koupit permanentky“ nebo „Registrovat se“, s odkazem na vstupenkovou platformu (Ticketmaster, AXS, Eventbrite, Dice, See Tickets, Tixr nebo konferenční platformu; v ČR typicky GoOut, Ticketportal, Ticketstream).
- Prodej vstupenek na subdoméně `tickets.` nebo `register.`, kterou odhalí `teardown.mjs dns <domain>` a `teardown.mjs subdomains <domain>`.
- Stránky s line-upem, řečníky nebo programem; data a místo konání na domovské stránce; loga sponzorů a stránka „Staňte se sponzorem“ nebo „Partnerství“.
- Schema `Event`, `MusicEvent`, `SportsEvent` nebo `Festival` na stránkách akcí.
- `teardown.mjs detect <domain>` označí vstupenkové platformy (Ticketmaster, Eventbrite, AXS, DICE, Tixr), výzvy k akci kolem vstupenek a line-upu a typy schema pro akce. Odvětví potvrď s uživatelem.

## Co tu pohání růst

- **Řazení oznámení.** Odhalení data, první vlna line-upu nebo řečníků, headliner, program a finální doplnění jsou každé zvlášť špičkou poptávky. Pořadí a rozestupy jsou záměrné.
- **Cenové fáze vytvářejí naléhavost.** Early bird, stupňované základní vstupné, skupinové a VIP balíčky a pozdní zdražení posouvají kupující dopředu. Dynamické ceny na velkých platformách mění ceny podle poptávky.
- **Předprodeje budují seznam.** Předprodeje pro fanklub, držitele karet, sponzory a e-mailové odběratele odměňují registraci před veřejným prodejem a seznam je skutečné aktivum napříč ročníky.
- **Opakovaná účast a komunita.** U opakovaných festivalů a konferencí rozhodují absolventi, nabídky pro vracející se kupující a celoroční obsah o tom, kolik stojí prodat každý ročník.
- **Sponzoring může znamenat víc než vstupenky.** U konferencí a mnoha festivalů platí akci příjmy od sponzorů, takže sponzorská prezentace a seznam sponzorů ti řeknou, jak byznys funguje.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Časová osa oznámení | `teardown.mjs hero <url>` a `teardown.mjs history <url>` na domovské stránce a stránce line-upu nebo řečníků; jejich příspěvky na sociálních sítích podle data | Každé odhalení s datem; každé oznámení se stává tahem v moves.csv |
| ★ Historie cenových fází | `teardown.mjs history <url>` na stránce vstupenek a archivované vstupenkové stránky | Kdy se otevřela a vyprodala každá cenová úroveň a o kolik ceny vzrostly |
| Struktura předprodejů | Registrační stránky předprodejů, předprodeje pro sponzory a držitele karet, e-mailová oznámení | Kteří partneři dostávají dřívější přístup a jak rozšiřují seznam |
| Zprávy o vyprodání a docházejících vstupenkách | Archivované stránky vstupenek a jejich příspěvky („2. vlna vyprodána“) | Tempo prodeje po fázích; tvrzení o vyprodání označ jako „vykazováno“ |
| ★ Ceny na sekundárním trhu | Nabídky přeprodeje na sekundárních vstupenkových tržištích, kontrolované v čase | Skutečná poptávka: přeprodej nad nominální hodnotou znamená podhodnocenou cenu nebo silnou poptávku |
| Seznam sponzorů v čase | Archivované stránky sponzorů a loga podle ročníku | Růst sponzorů, jejich odchody a které kategorie platí |
| Sponzorská prezentace | Jejich veřejná stránka „Sponzoring“ a případný veřejný prospekt | Balíčky, ceny a tvrzení o publiku, která prodávají sponzorům |
| Propagace řečníky nebo umělci | Data ze ScrapeCreators z vlastních kanálů umělců a řečníků o akci | Kolik dosahu přichází od line-upu, který se propaguje sám |
| Placené reklamy | `teardown.mjs sc-ads <name> --domain <domain>` a knihovny reklam, podle data | Načasování výdajů kolem spuštění prodeje a v posledních týdnech |
| Sběr e-mailů a SMS | Registrační formuláře, pořadníky a stránky „dejte mi vědět“ | Jak sbírají poptávku před spuštěním prodeje vstupenek |
| Skupinové a affiliate programy | Stránky skupinových slev, kódy ambasadorů nebo promotérů, affiliate odkazy | Prodeje tažené lidmi navzájem a promotéry |
| Obsah mezi ročníky | Záznamy, shrnutí, podcasty a celoroční newslettery | Jak udržují publikum zahřáté na další ročník |
| Výkazy veřejně obchodovaných firem | `teardown.mjs filings <company>` pro kótované promotéry, vstupenkové společnosti a mateřské firmy týmů | Návštěvnost, poplatky ze vstupenek a příjmy ze sponzoringu ve velkém měřítku |

## Pohled zevnitř

- Se souhlasem a pod skutečnou identitou uživatele se přihlas k e-mailovému seznamu, registraci do předprodeje a pořadníku a zaznamenávej každou zprávu podle data a nabídky až do spuštění prodeje.
- Projdi pokladnu vstupenek až k poslednímu platebnímu kroku a zastav se. Pořiď snímek ceny na první obrazovce a v pokladně, každého poplatku a všech upsellů (parkování, VIP, merch, pojištění).
- Kupuj jen vstupenky, které uživatel využije, s výslovným souhlasem a stanovenou částkou. Nikdy nepoužívej boty, více účtů ani nástroje obcházející limity nákupu; u většiny veřejných akcí v USA jsou podle BOTS Act nelegální a porušují podmínky platforem.
- U konferencí si sponzorský prospekt vyžádej jen tehdy, když uživatel sponzoring skutečně zvažuje.

## Pravidla, která omezují kopírování

- **Konečné ceny:** pravidlo FTC Rule on Unfair or Deceptive Fees, účinné od 12. května 2025, vyžaduje, aby prodejci a přeprodejci vstupenek na živé akce uváděli předem celkovou cenu včetně povinných poplatků. Několik států má vlastní zákony o cenách vstupenek. V ČR/EU zákon o ochraně spotřebitele obdobně vyžaduje uvádět konečnou cenu včetně povinných poplatků.
- **Boti a přeprodej:** americký BOTS Act zakazuje používat software k obcházení limitů nákupu vstupenek a některé státy regulují přeprodej a spekulativní nabídky.
- **Tvrzení o nedostatku:** „zbývá posledních pár“ a tvrzení o vyprodání musí být pravdivá; klamavá naléhavost spadá pod FTC Act a státní zákony na ochranu spotřebitele (v EU pod zákaz nekalých obchodních praktik).
- **Soutěže a giveawaye:** soutěže o vstupenky, které vyžadují nákup nebo akci na sociálních sítích, se řídí zákony o spotřebitelských soutěžích a pravidly propagace na platformách.- **Smlouvy s účinkujícími a prostory:** smlouvy s umělci, řečníky a provozovateli prostor často omezují, jak se v marketingu smějí používat jména, loga a záznamy.
- **Označování sponzoringu:** placené řečnické sloty a sponzorovaný obsah musí být jasně označeny podle FTC Endorsement Guides.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Datovaný kalendář oznámení se špičkou poptávky při každém odhalení | **launch**, **social** |
| Cenové fáze s jasnými termíny | **pricing**, **offers** |
| Seznam pro předprodej budovaný měsíce před spuštěním prodeje | **lead-magnets**, **emails**, **sms** |
| Sady pro společnou propagaci s line-upem nebo řečníky | **co-marketing**, **influencer-marketing** |
| Skupinové a ambasadorské kódy na vstupenky | **referrals** |
| Sponzorská stránka s balíčky a důkazy o publiku | **sales-enablement** |
| Celoroční obsah, který udržuje minulé návštěvníky zapojené | **content-strategy**, **events** |

## Metriky, na které se ptát

- **Sell-through po fázích:** prodané vstupenky na cenovou úroveň a datum vyprodání každé úrovně.
- **Průměrná cena vstupenky a příjmy z poplatků:** po slevách a volných vstupenkách.
- **Míra opakované účasti:** kupující, kteří se vrátí na další ročník.
- **Velikost seznamu a konverze předprodeje:** registrace a podíl těch, kdo koupí.
- **Příjmy ze sponzoringu a míra obnovení.**
- **Náklady na prodanou vstupenku:** marketingové výdaje vydělené placenými vstupenkami, podle kanálu.
- **Míra účasti:** naskenované vstupenky jako podíl prodaných.
