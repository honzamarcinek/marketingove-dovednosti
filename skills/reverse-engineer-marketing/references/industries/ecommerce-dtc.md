# E-commerce a DTC: balíček pro rozbor

Tento balíček načti, když cílová firma prodává fyzické produkty online přímo spotřebitelům: Shopify a další e-shopové platformy, předplatitelské značky a prodejci na Amazonu nebo TikTok Shopu. Růst je tu hra o kreativu a marži: objem kreativ pro placené sociální sítě, struktura nabídky, opakované nákupy a samotný katalog.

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

- Cesty `/products/`, `/collections/` a `/cart` v sitemapě; CNAME na `myshopify.com` nebo skripty Shopify (`cdn.shopify.com`).
- E-commerce aplikace v `teardown.mjs stack <domain>`: Klaviyo, Attentive, Postscript, Yotpo, Okendo, Recharge, Rebuy, Gorgias.
- Pixely Meta a TikTok a výrazná přítomnost v knihovně reklam Meta.
- `teardown.mjs detect <domain>` a `teardown.mjs shopify <domain>` potvrdí Shopify obchod.
- **Podtyp:** možnost „Předplaťte a ušetřete“ znamená ekonomiku předplatného; odkazy na obchod na Amazonu nebo „Koupit na Amazonu“ znamenají, že záleží na prodeji přes tržiště; odkazy na TikTok Shop znamenají obchod tažený tvůrci.
- V ČR uvidíš častěji Shoptet (nebo Upgates) místo Shopify, Ecomail či SmartEmailing místo Klaviyo a odznaky Heureka Ověřeno zákazníky.

## Co tu pohání růst

- **Objem kreativ:** na Meta a TikToku rostou značky, které týdně vypustí mnoho nových reklam a nechají si těch pár, které fungují. Počítej nové kreativy, nejen ty běžící.
- **Nabídka a marže:** balíčky, hranice pro dopravu zdarma, slevy za předplatné a dárky k nákupu zvednou hodnotu objednávky natolik, aby zaplatila reklamu. Nabídka často znamená víc než produktová stránka.
- **Opakované nákupy:** e-mailové a SMS automatizace, předplatné a načasování doplnění zásob rozhodují, zda je placená akvizice zisková.
- **Katalog:** nové dropy, barevné varianty a limitované edice dávají důvod se vrátit a materiál pro čerstvé kreativy. Tempo launchů je páka růstu.
- **Tržiště a retail:** Amazon, TikTok Shop a později kamenné prodejny přidávají dosah, ale mění příběh marže. Zjisti, kam se prodeje přesouvají. V ČR hrají roli hlavně Heureka, Zboží.cz, Glami (móda) a Allegro či Alza Marketplace.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Celý katalog s daty publikace | `teardown.mjs shopify <domain>` (veřejný `/products.json` u většiny Shopify obchodů) | Tempo launchů, změny cen, hloubka slev (compare-at ceny) a růst katalogu. Každý drop se stává tahem |
| ★ Pořadí bestsellerů | `teardown.mjs shopify <domain>` (řazení podle nejprodávanějších v kolekci všech produktů) | Které produkty nesou byznys, bez jakýchkoli odhadů |
| Nainstalované aplikace | `teardown.mjs stack <domain>` a `shopify` | Jejich stack pro retenci, recenze, upsell a předplatné, datovaný podle prvního záznamu |
| ★ Kalendář výprodejů | `teardown.mjs hero <domain>` a archivované záznamy domovské stránky | Každý výprodej, hloubka slevy a změna dopravy zdarma podle data. Stávají se tahy |
| Nové kreativy za týden | `teardown.mjs sc-ads <brand>` nebo knihovna reklam Meta, podle data spuštění | Rychlost kreativy a formáty, které si nechávají (UGC, zakladatel, statické, partnerské reklamy) |
| Nejdéle běžící reklamy | Knihovny reklam seřazené podle data spuštění | Háčky a nabídky, za které dál platí: stojí za otestování, i když jejich výkon neznáš |
| Partnerské a whitelistované reklamy | Štítky „Placené partnerství“ na Meta a profily tvůrců v reklamách | Placené sociální sítě tažené tvůrci a kterým tvůrcům platí |
| Počet recenzí na produkt | Produktové stránky a widgety recenzních aplikací, v čase | Zástupný ukazatel prodejů na produkt; špičky naznačují žádosti o recenze nebo sampling |
| Nabídka za e-mail a SMS | Popup při první návštěvě | Sleva nebo dárek, kterými získávají odběratele |
| Přítomnost na Amazonu | Obchod značky na Amazonu, počty recenzí a pořadí uvedené ve výpisech | Kolik byznysu se přesunulo na Amazon a rychlost přibývání recenzí |
| TikTok Shop | Endpointy ScrapeCreators pro TikTok Shop, stránka obchodu | Affiliate prodeje přes tvůrce a pořadí produktů na TikToku |
| Affiliate a slevové kódy tvůrců | Vyhledávání „[značka] slevový kód“, kupónové weby, link-in-bio stránky tvůrců | Kteří tvůrci a weby přivádějí prodeje a standardní sleva |
| Nákupní reklamy | Výsledky Google Shopping pro výrazy z jejich kategorie (v ČR i Zboží.cz a Heureka) | Zda soutěží na Googlu a s jakými produkty |
| ★ Hloubka slev v čase | Compare-at ceny ze `shopify` plus kalendář výprodejů | Zda se růst kupuje slevami; rostoucí podíl výprodejů často předchází problémům s marží |
| ★ Posun k velkoobchodu a retailu | Stránka `/wholesale`, výpis na Faire nebo stránka prodejců a oznámení retailerů | Přechod od čistého DTC k retailu, který mění příběh růstu (načti i balíček pro retail nebo CPG) |

## Pohled zevnitř

Se souhlasem, pod skutečnou identitou uživatele a s rozpočtem na nákup, který uživatel stanoví:
- **Sběr e-mailů a SMS:** přihlas se přes popup s vyhrazenou schránkou. Zaznamenej uvítací sérii, její slevu a načasování. K SMS se přihlas jen s vlastním číslem uživatele a s jeho souhlasem.
- **Opuštěný košík:** přidej zboží do košíku, začni objednávku s e-mailem a odejdi. Zaznamenej každou připomínku a zda sleva roste.
- **Pokladna:** pořiď snímky order bumpů, hranic pro dopravu, platebních možností (kup teď, zaplať později) a upsellové stránky po nákupu.
- **Nákup (funnel hack):** jednou nakup v rámci rozpočtu, abys viděl nabídku na děkovací stránce, proces po nákupu, vložené materiály v balíku a načasování žádosti o recenzi.
- **Vratky:** přečti si podmínky vrácení; zboží vracej jen podle zveřejněných podmínek a jen pokud to uživatel chce.
- Nezadávej objednávky, které chceš zrušit, jen abys zjistil stav zásob, a nezneužívej chyby ve sčítání kuponů.

## Pravidla, která omezují kopírování

- **FTC Endorsement Guides (USA):** obsah tvůrců a affiliate partnerů musí být jasně označen. Kopíruj program s tvůrci, ale s označením. V ČR #spolupráce/#reklama.
- **Pravidlo FTC o falešných recenzích a referencích (2024):** žádné nakupování, vymýšlení ani potlačování recenzí. Pobídky za recenze musí dodržovat pravidla platforem. V ČR/EU zákon o ochraně spotřebitele zakazuje falešné recenze a vyžaduje informovat, zda a jak e-shop ověřuje, že recenze pocházejí od skutečných zákazníků.
- **SMS:** v USA TCPA vyžaduje předchozí výslovný písemný souhlas s automatizovanými marketingovými SMS, některé státy (Florida, Oklahoma) přidávají vlastní pravidla a operátoři vymáhají standardy zpráv. Kopíruj automatizaci, ale s opt-inem v souladu s předpisy. V ČR obchodní sdělení e-mailem a SMS upravuje zákon č. 480/2004 Sb.: potřebuješ předchozí souhlas (výjimka pro vlastní zákazníky u obdobných produktů) a snadné odhlášení v každé zprávě.
- **Předplatné:** pravidlo FTC click-to-cancel z roku 2024 zrušil osmý obvodní odvolací soud v červenci 2025, ale ROSCA a státní zákony o automatickém obnovení (novelizovaný kalifornský zákon nabyl účinnosti 1. července 2025) dál vyžadují jasné podmínky, souhlas a snadné zrušení u modelu „předplaťte a ušetřete“.
- **Tvrzení o cenách:** ceny „dříve“ a „původní cena“ musí odpovídat skutečným předchozím cenám podle FTC Guides Against Deceptive Pricing (16 CFR Part 233) a státních zákonů a Kalifornie i další státy žalovaly fiktivní referenční ceny. Před kopírováním referenčních cen se poraď s právníkem. V ČR/EU musí být sleva uvedena vůči nejnižší ceně za posledních 30 dní před slevou.
- **Tvrzení o produktu:** tvrzení o zdraví, doplňcích stravy a kosmetice spadají pod pravidla FTC a FDA. Nekopíruj tvrzení konkurence bez vlastního doložení.
- **Pravidla platforem:** reklamní pravidla Meta a TikToku omezují fotky „před a po“ a některé kategorie produktů.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Testování velkého objemu kreativ s ověřenými háčky | **ad-creative**, **ads** |
| Popup pro sběr e-mailů a uvítací nabídka | **popups**, **emails** |
| Automatizace opuštěného košíku a po nákupu | **emails**, **sms** |
| Balíčky, hranice pro dopravu zdarma a „předplaťte a ušetřete“ | **offers**, **pricing** |
| Program s tvůrci a affiliate partnery | **influencer-marketing**, **referrals** |
| Kalendář dropů a výprodejů | **launch**, **marketing-plan** |
| Stránky kolekcí a kategorií pro vyhledávače | **programmatic-seo**, **seo-audit** |
| Konverze produktové stránky a pokladny | **cro** |

## Metriky, na které se ptát

- **Blended CAC a MER:** celkové marketingové výdaje vydělené počtem nových zákazníků a tržby vydělené celkovými marketingovými výdaji.
- **Příspěvková marže na objednávku:** tržby minus náklady na produkt, dopravu, platby a reklamu.
- **Průměrná hodnota objednávky:** tržby na objednávku a co ji zvyšuje.
- **Míra opakovaných nákupů:** podíl zákazníků, kteří v daném období nakoupí znovu.
- **Celoživotní hodnota zákazníka (LTV):** hrubá marže na zákazníka za dané období.
- **Churn předplatného:** měsíční zrušení a přeskočení u předplatitelských produktů.
- **Úspěšnost kreativ:** podíl nových reklam, které dosáhnou hranice útraty nebo ROAS.
