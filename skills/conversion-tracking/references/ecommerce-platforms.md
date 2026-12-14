# E-commerce platformy: Shopify, WooCommerce a ostatní

Načti tento soubor, když je konverzí nákup a obchod běží na nějaké platformě. Pokrývá, co na každé platformě právě teď skutečně funguje, co nedávno přestalo fungovat (s daty, protože „moje měření umřelo“ má čím dál častěji vysvětlení v kalendáři), a mechaniku, která platí pro každý obchod bez ohledu na platformu.

## Mechanika společná všem obchodům

Zdrojem pravdy je záznam objednávky. Všechno níže vyplývá z toho, že ho používáš správně.

- **Deduplikace je povinná, ne volitelná.** Téměř každé e-commerce nastavení skončí se dvěma odesílateli pro stejný nákup (pixel v prohlížeči a serverová událost, nebo nativní kanál platformy a aplikace, kterou někdo nainstaloval). Oba se spustí, oba se započítají, tržby se zdvojnásobí. Každá dvojice odesílatelů musí pro každý nákup sdílet event ID (Meta deduplikuje podle `event_id` + názvu události; GA4 podle `transaction_id`), nebo se jeden z odesílatelů musí odstranit. Když audituješ nadpočítávání, udělej inventuru odesílatelů dřív, než se dotkneš jakéhokoli tagu.
- **Na správnosti hodnoty důvěra umírá potichu.** Rozhodni jednou, jestli nahlášená hodnota obsahuje daň a dopravu, použij to identicky u každého odesílatele a zkontroluj měnu. Obchody s více měnami můžou jedné platformě hlásit měnu zobrazenou nakupujícímu a jiné měnu obchodu, takže ROAS je špatně oběma směry zároveň. (U českých obchodů: DPH 21 % a doprava, plus obchody prodávající zároveň v Kč a €.)
- **ID položek musí odpovídat produktovému feedu.** Dynamický remarketing a kampaně Shopping párují data o položkách v nákupu s produktovým feedem. ID, která nesedí (posílá se ID varianty, zatímco feed nese ID nadřazeného produktu, nebo obráceně), párování potichu rozbijí; kampaně dál běží na méně datech a nic nehlásí chybu. (Totéž platí pro feedy do Heureky, Zboží.cz a Glami.)
- **Platformy optimalizují na funnel, ne jen na nákup.** Zobrazení produktu, přidání do košíku a zahájení pokladny krmí bidding a retargeting. Nastavení jen s nákupem funguje, ale algoritmy podkrmuje.
- **Vratky jsou asymetrie, ne nastavení.** Google Ads podporuje úpravy konverzí (restate při částečné vratce, retract při úplné; jen pro gclid a gbraid, do 54 dní od konverze a do 7 dní, aby je využil bidding, a stažená konverze se už nikdy nedá znovu upravit). GA4 má standardní událost `refund`. Meta žádný mechanismus pro vratky nedokumentuje. Skoro nikdo nic z toho nezapojí, takže „upravují se někde vratky?“ je legitimní auditní otázka, na kterou je obvyklá odpověď ne. Důsledky jsou v `discrepancies.md`. (V ČR/EU má spotřebitel u nákupu na dálku 14 dní na odstoupení od smlouvy, takže vratky jsou u e-shopů běžné.)

## Shopify

### Kalendář ukončení podpory (při jakémkoli auditu zkontroluj jako první)

Shopify odstranil místa, kam lidé deset let vkládali měřicí kód, k těmto datům, ověřeným podle vlastní vývojářské dokumentace Shopify:

| Datum | Co přestalo fungovat |
|---|---|
| 1. 2. 2025 | Aplikace už nemohou vytvářet script tagy s rozsahem na stránku stavu objednávky |
| 28. 8. 2025 | Script tagy a Additional Scripts přestávají fungovat na stránkách Thank you a Order status, **obchody Plus** |
| **26. 8. 2026** | Totéž ukončení pro **všechny zbývající obchody**, aplikované automatickým upgradem bez ohledu na to, jestli obchodník migroval |
| 1. 10. 2026 | Aplikace už nemohou vytvářet ani aktualizovat script tagy na storefrontu (stávající běží dál do 1. 3. 2027) |
| 1. 3. 2027 | Script tagy na storefrontu přestávají fungovat na samotném storefrontu (další vlna) |

Selhání je tiché. Pokladna funguje, děkovací stránka se vykreslí, jen tagy zmizely. **Jakýkoli obchod na Shopify, jehož měření konverzí „prostě přestalo“ koncem srpna 2026, zkontroluj na tohle dřív než na cokoli jiného.** Minutová kontrola: žil chybějící tag v Additional Scripts pokladny, nebo pocházel z aplikace, která upravovala stránky objednávky? Většina návodů na měření na internetu pořád učí mrtvou metodu, takže uživatel, který dnes postupuje podle čerstvě vypadajícího tutoriálu, si může postavit už rozbité nastavení.

### Co funguje teď

- **Nejdřív nativní kanály.** Kanál Google & YouTube nainstaluje Google tag, nakonfiguruje měření konverzí nákupu a posílá Enhanced Conversions s hashovanými daty z pokladny. Nákupy (jen „Checkout completed“) se navíc importují server-to-server přes Data Manager od Googlu, deduplikovaně proti tagu, a import se zapne automaticky s aplikací. Kanál Facebook & Instagram při nastavení sdílení dat „Enhanced“ nebo „Maximum“ posílá nákupy server-side přes CAPI. Pro obchod, jehož cíle jsou Google Ads a Meta, je to kompletní, zdarma a udržované Shopify a poctivé doporučení je začít s tím. Další možnosti a kdy si nástroj třetí strany vydělá na svůj poplatek (další cíle, hloubka funnelu, kontrola parametrů, potřeby agentur s více obchody) najdeš v `server-side.md`.
- **Web pixely pro všechno ostatní.** Vlastní pixely se přidávají v administraci v Settings, pak Customer events, a odebírají standardní události (`page_viewed`, `product_viewed`, `product_added_to_cart`, `checkout_started`, `checkout_completed`). Aplikace dodávají app pixely přes stejné API. Je to jediný podporovaný způsob, jak provozovat vlastní měřicí kód napříč pokladnou a stránkami objednávky.
- **Než začneš ladit, poznej sandbox.** Pixely běží v sandboxu (vlastní pixely v benevolentním, app pixely ve striktním), s řízeným přístupem k API prohlížeče. Skripty, které předpokládají plný přístup ke stránce, se uvnitř pixelu můžou chovat jinak než v šabloně. Když tag v pixelu zlobí, zkontroluj instalační dokumentaci platformy specifickou pro pixely, než usoudíš, že je tag špatně.
- **Události pokladny jsou důvěryhodné.** `checkout_completed` se spouští na vlastním toku objednávky platformy, takže pravidlo spouštění na potvrzený úspěch je splněné už z principu. Problém leadgenu s odvozováním úspěchu tu neexistuje.

### Audit obchodu na Shopify

1. Datuj rozbití podle kalendáře výše.
2. Udělej inventuru odesílatelů: připojené nativní kanály, nainstalované app pixely, definované vlastní pixely, jakýkoli starý kód v šabloně. Nadpočítávání na Shopify jsou skoro vždy dva z nich, které se spouštějí pro stejný nákup bez deduplikace.
3. Zkontroluj nastavení hodnoty u každého odesílatele (daň a doprava započítané, nebo ne, měna zobrazená zákazníkovi versus měna obchodu).
4. Ověř skutečnou testovací objednávkou s nízkou hodnotou, pokud to pravidla dovolí, nebo testovacími plochami platformy, a pak ji vrať (s poznámkou, že vratka se do Mety nedostane).

## WooCommerce

### Dvě pokladny, dvě chování

WooCommerce aktuálně dodává dvě architektury pokladny a rady k měření se musí rozdělit podle toho, kterou obchod provozuje. Klasická pokladna přes shortcode se vykresluje PHP šablonami a spouští hooky a jQuery události, na kterých závisí deset let pluginů. Pokladna na Blocks (výchozí pro nové instalace od WooCommerce 8.3) se vykresluje přes React a mnoho z nich nespouští, což potichu rozbíjí starší měřicí pluginy a domácí jQuery listenery. Obchod, který předělal pokladnu a přišel o měření, obvykle překročil právě tuhle hranici.

Záleží i na změnách verzí. WooCommerce 10.9 (23. června 2026) posunul vytváření konceptu objednávky ve Store API blíž k okamžiku odeslání objednávky. Poznámky WooCommerce neříkají, že by to něco rozbilo, ale integrace, která očekávala, že objednávka bude existovat už na začátku pokladny, ji může minout (odvozeno). Když měření na webu s WooCommerce přestalo fungovat, zeptej se, co se ten týden aktualizovalo; odpověď je často v changelogu.

### Co funguje teď

- **Napoj se na objednávku, ne na stránku.** Server-side hooky objednávek (`woocommerce_payment_complete` a `woocommerce_thankyou` jako protějšek na straně stránky) se spouštějí bez ohledu na to, která pokladna se vykresluje. Cokoli na nich postavené přežije obě architektury i každý redesign frontendu. Je to nejčistší forma čtení záznamu objednávky.
- **Ochraň děkovací stránku.** Děkovací URL se obnovuje, ukládá do záložek a navštěvuje znovu. Vzor pro produkci je zapsat do meta objednávky příznak „změřeno“ při prvním spuštění měření pro danou objednávku a před dalším spuštěním ho kontrolovat, aby se každá objednávka započítala přesně jednou. Jakýkoli tag založený na děkovací stránce bez takové ochrany nadpočítává.
- **Cesta přes pluginy.** Pro Google a Metu existují oficiální pluginy platforem a nezávislé pluginy (Conversion Bridge je aktuální příklad s mnoha integracemi napříč WooCommerce, Easy Digital Downloads a desítkami formulářových a členských pluginů) obstarávají detekci a odesílání napříč ekosystémem WordPressu. Server-side pokrytí se liší podle pluginu a mění se mezi verzemi, takže co konkrétní plugin skutečně posílá server-side, ověř v jeho aktuální dokumentaci, místo abys to předpokládal. Stejná pravidla pro hooky objednávek a deduplikaci platí pro cokoli, co plugin dodává.
- **Cachování je skutečný typ selhání.** Agresivní cachování stránek může servírovat zastaralý markup pokladny a děkovací stránky, který rozbije dynamické měření. Když měření funguje po přihlášení a selhává bez přihlášení, podezírej cache.
- **Easy Digital Downloads** má stejný tvar s vlastními hooky (`edd_update_payment_status` pro životní cyklus objednávky, `edd_refund_order` pro vratky).

### Audit obchodu na WooCommerce

1. Která pokladna, klasická, nebo Blocks? Závisí na tom všechno další.
2. Co se nedávno aktualizovalo (jádro WooCommerce, měřicí plugin, šablona)?
3. Odkud pochází událost nákupu, ze šablony stránky, z pluginu, nebo z hooku objednávky? Měření se zdrojem na stránce potřebuje kontroly dvojího spuštění a cache; měření se zdrojem v hooku potřebuje hlavně kontroly deduplikace a hodnoty.
4. Stejná inventura odesílatelů a kontroly hodnoty jako u Shopify.

## Ostatní platformy, stručně

- **BigCommerce, Squarespace Commerce, Wix Stores** a podobné hostované košíky se liší v tom, kolik přístupu ke skriptům a jaké nativní integrace nabízejí, a jejich detaily se mění tak často, že se je tento soubor nesnaží zmrazit. Použij společnou mechaniku výše (urči moment potvrzení objednávky, který platforma zpřístupňuje, udělej inventuru odesílatelů, deduplikuj, ohlídej správnost hodnoty), zkontroluj aktuální dokumentaci platformy k podporovaným možnostem měření a jakékoli pole „vložte ID pixelu“ ber jako browser-side se všemi obvyklými ztrátami.
- **Shoptet** (nejrozšířenější e-shopová platforma v ČR) se řídí stejnou logikou: nejdřív zjisti, které nativní integrace (GA4, Google Ads, Meta, Sklik, Heureka) jsou v administraci zapnuté a co posílají, a teprve pak přidávej vlastní kód, jinak riskuješ dvojí započítání. Konkrétní rozsah integrací ověř v aktuální dokumentaci Shoptetu.
- **Obchody na míru** jsou nejčistší případ, ne nejtěžší. Backend už o objednávce ví; posílej konverze z webhooku nebo handleru potvrzení objednávky přes API platforem nebo server-side kontejner (`server-side.md`), připoj click ID zachycená při příchodu a deduplikuj proti jakémukoli pixelu v prohlížeči, který se také spouští. Pravidlo spouštění na potvrzený úspěch se dá triviálně splnit a v cestě nestojí žádná platforma.
