# Franchising: balíček pro rozbor

Tento balíček načti, když cílová firma roste prodejem franšíz: restaurace, fitness, služby pro domácnost, péče, vzdělávání a retailové značky s franšízovými pobočkami. Franšízové značky provozují dva funnely najednou. Franšízový rozvoj prodává území investorům a lokální marketing plní každou pobočku zákazníky. Franšízový zveřejňovací dokument (FDD) velkou část tohoto růstu zpřístupňuje veřejnosti.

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

- Odkaz „Vlastní franšíza“, „Franšízové příležitosti“ nebo „Staňte se franšízantem“, často na samostatný web nebo subdoménu pro franšízový rozvoj (`franchise.`, `ownafranchise.`), kterou najde `teardown.mjs subdomains <domain>`.
- Vyhledávač poboček se stránkami jednotlivých poboček (`/locations/<city>`), někdy s vlastními telefony, otevírací dobou a recenzemi.
- Věty „Nezávisle vlastněno a provozováno“ v patičce nebo na stránkách poboček.
- Stránky franšízového rozvoje s rozpětím investice, mapami „volných trhů“ a registrací na webinář nebo Discovery Day.
- Platformy pro lokální výpisy za stránkami poboček, které najde `teardown.mjs stack <domain>`. Načti i oborový balíček pro kategorii značky.

## Co tu pohání růst

- **Dva funnely, dva kupující.** Investoři kupují území; spotřebitelé kupují službu. Růst počtu poboček přichází z rozvojového funnelu. Tržby na pobočku z lokálního marketingu a provozu. Čti oboje.
- **Podepsáno neznamená otevřeno.** Značky oznamují prodané pobočky, ale rozvojová pipeline (podepsané, ale neotevřené) se může zaseknout nebo selhat. Skutečný příběh vyprávějí otevření, uzavření a převody.
- **Rozvoj pohánějí brokeři a portály.** Franšízoví brokeři a sítě konzultantů, franšízové portály a veletrhy posílají mnoho investorských leadů, obvykle za poplatek z každého prodeje.
- **Marketing platí brand fondy.** Franšízanti přispívají do brand fondu a často musí lokálně utratit stanovenou částku. Fond určuje celostátní reklamu a lokální výdaje se liší podle franšízanta.
- **Franšízy prodává ekonomika pobočky.** Údaje o finanční výkonnosti, pokud je značka zveřejňuje, jsou hlavním prodejním argumentem. Každé takové tvrzení, ať se objeví kdekoli, musí mít rozumný základ a být uvedeno v Item 19 zveřejňovacího dokumentu.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Franšízové zveřejňovací dokumenty | Bezplatné státní databáze: franšízové vyhledávání Wisconsin DFI, franšízové vyhledávání California DFPI, vyhledávání FDD v Minnesotě a vícestátní vyhledávání NASAA | Oficiální záznam: poplatky, investice, počty poboček a finanční výkonnost po letech |
| ★ Tabulky poboček v Item 20 | Item 20 v FDD každého roku | Otevření, uzavření, ukončení, převody a plánovaná otevření na tři roky: skutečná křivka růstu, každý rok přidej do moves.csv |
| ★ Finanční výkonnost v Item 19 | Item 19, pokud ho značka uvádí | Průměrné nebo mediánové tržby pobočky, kterými značka prodává franšízy; porovnej napříč roky |
| Poplatky a marketingové povinnosti | Items 5, 6, 7 a 11 | Vstupní poplatek, licenční poplatek (royalty), požadavky na brand fond a lokální reklamu a počáteční investice; změny jsou tahy |
| ★ Data o úvěrech SBA | FOIA data SBA 7(a) a 504 na data.sba.gov, která obsahují franšízové kódy | Objem úvěrů podle značky a roku, kontrola, kolik poboček skutečně získalo financování |
| Počet poboček v čase | Záznamy vyhledávače poboček ve Wayback Machine; `teardown.mjs sitemap-growth <domain>` | Veřejný růst počtu poboček mezi ročníky FDD |
| Marketing franšízového rozvoje | Rozvojový web, webináře, Discovery Days, `teardown.mjs sc-ads <name> --domain <domain>` | Jak prodávají investorům a které trhy tlačí |
| Přítomnost u brokerů a na portálech | Franšízové portály, franšízové žebříčky a výpisy v sítích brokerů | Za které rozvojové kanály platí |
| Systém lokálního marketingu | Stránky poboček, sociální účty jednotlivých poboček, lokální reklamy v knihovnách reklam | Kolik lokálního marketingu je centralizováno a kolik je ponecháno franšízantům |
| Recenze a nálada franšízantů | Fóra franšízantů, zpravodajství a soudní podání | Zdraví franšízantů, předstihový signál uzavírání poboček |
| Spotřebitelské recenze podle pobočky | Oficiální Places API nebo ruční čtení napříč pobočkami | Konzistence mezi pobočkami a které pobočky zaostávají |
| Změny vlastnictví | Tiskové zprávy, `teardown.mjs filings <company>` pro veřejně obchodované franšízory a jejich mateřské firmy | Vlastnictví private equity a víceznačkové platformy |

V ČR neexistuje obdoba FDD ani zvláštní zákon o franchisingu. Data hledej ve výročních zprávách ve Sbírce listin (justice.cz), na stránkách České asociace franchisingu a ve franšízových katalozích; počty poboček sleduj přes vyhledávač poboček a Firmy.cz.

## Pohled zevnitř

- **Informace o franšíze si vyžádej jen tehdy, když uživatel koupi franšízy skutečně zvažuje.** Rozvojová poptávka jde obchodnímu týmu a často brokerovi. Pokud uživatel není potenciální franšízant, použij veřejný FDD, rozvojové stránky a webináře, které nevyžadují obchodní hovor.
- Se souhlasem a skutečným zájmem: zaregistruj se na investorský webinář nebo Discovery Day pod skutečným jménem uživatele a pak zaznamenej follow-up sekvenci, kvalifikační otázky a jak rychle se dostanou k FDD.
- **Nekontaktuj franšízanty uvedené v Item 20 kvůli průzkumu.** Potenciální kupující jim volají v rámci due diligence; rozbor by ten seznam neměl používat pro outreach.
- Na spotřebitelské straně platí ověření z první ruky z oborového balíčku, provedená v jedné pobočce.

## Pravidla, která omezují kopírování

- **FTC Franchise Rule:** franšízor musí předat FDD alespoň 14 kalendářních dní předtím, než kupující podepíše nebo zaplatí. Tvrzení o finanční výkonnosti jsou povolena jen tehdy, pokud jsou v Item 19, takže tvrzení konkurence o výdělcích v reklamách nemusí být uživateli dovolena.
- **Státní registrace:** zhruba tucet států, včetně Kalifornie, Illinois, Marylandu, Minnesoty, New Yorku, Virginie, Washingtonu a Wisconsinu, vyžaduje registraci před nabízením franšíz a některé vyžadují, aby se reklamy na prodej franšíz před použitím podaly úřadům.
- **Výklad FTC z července 2024:** franšízoři nesmějí účtovat poplatky, které nebyly uvedeny v FDD, a ustanovení bránící franšízantům mluvit s regulátory se považují za nekalé praktiky.
- **Brokeři:** některé státy vyžadují registraci franšízových brokerů nebo prodejců. Ověř to, než začneš platit za prodeje přes brokery.
- **Spotřebitelská strana:** platí vlastní pravidla kategorie (zdravotnictví, potraviny, služby pro domácnost) a lokální reklamy franšízantů se dál řídí standardy značky a zákonem.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Systém stránek poboček s obsahem a recenzemi pro každou pobočku | **programmatic-seo**, **schema** |
| Program investorských webinářů a Discovery Days | **events**, **emails** |
| Web franšízového rozvoje postavený na ekonomice pobočky | **copywriting**, **cro** |
| Playbook a šablony lokálního marketingu pro franšízanty | **marketing-plan**, **ad-creative** |
| Kanál brokerů a portálů se sledovanými náklady na prodej | **revops**, **attribution** |
| Doporučovací program franšízantů pro nové majitele | **referrals** |
| Program konzistence recenzí napříč pobočkami | **referrals**, **social** |

## Metriky, na které se ptát

- **Čistý růst počtu poboček:** otevření minus uzavření a ukončení za rok.
- **Pipeline podepsaných, neotevřených poboček:** prodané pobočky, které ještě neotevřely, a jak dlouho čekají.
- **Průměrný obrat pobočky (AUV):** tržby na pobočku a jejich rozptyl mezi pobočkami.
- **Náklady na prodej franšízy:** marketing rozvoje a poplatky brokerům na podepsanou smlouvu.
- **Poměr leadů k podepsaným smlouvám:** u investorských leadů, podle zdroje.
- **Růst tržeb srovnatelných poboček:** růst tržeb stávajících poboček.
- **Obměna franšízantů:** převody a ukončení jako podíl poboček.
