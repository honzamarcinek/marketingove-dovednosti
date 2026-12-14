# Spotřební zboží (CPG), potraviny a nápoje: balíček pro rozbor

Tento balíček načti, když cílová firma vyrábí balené spotřební zboží prodávané hlavně přes retailery: supermarkety, večerky, drogerie, velkoobchody a hypermarkety a jejich online verze. Růst tu začíná distribucí: získat místo v regálu, udržet si ho rychlostí prodeje a zaplatit obojí přes trade spend a retail media.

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

- Vyhledávač prodejen nebo stránka „Kde koupit“, často postavená na widgetu třetí strany, a loga retailerů na domovské stránce.
- Produktové stránky s nutričními hodnotami, složením a EAN/UPC kódy, ale bez pokladny nebo jen s malým DTC e-shopem vedle retailu.
- Odkazy na produktové stránky retailerů (Target, Walmart, Kroger, Whole Foods, Instacart, Amazon; v ČR typicky Rohlik.cz, Košík.cz, Tesco, Albert, Kaufland, dm, Rossmann).
- Pracovní inzeráty na pozice „category manager“, „key account manager“, „broker“ nebo „trade marketing“.
- `teardown.mjs detect <domain>` označí vyhledávače prodejen a odkazy na retailery.

## Co tu pohání růst

- **Distribuce:** růst přichází ve skocích, jak značka získává nové retailery, regiony a umístění v regálech. Počet míst „kde koupit“ je křivka, na které záleží víc než na návštěvnosti webu.
- **Rychlost prodeje (velocity):** retaileři si nechávají produkty, které se prodávají na prodejnu za týden. Promoakce, ochutnávky a retail media existují proto, aby rychlost zvedly a místo přežilo další přestavbu regálu.
- **Trade spend:** slevy, zalistovací poplatky a promo příspěvky placené retailerům bývají největší marketingovou položkou. Časté cenové akce ukazují, kam peníze jdou.
- **Retail media:** reklamy uvnitř webů a aplikací retailerů (Walmart Connect, Amazon Ads, Instacart, Kroger, Target Roundel) pohánějí digitální regál.
- **Poptávka po značce:** sociální sítě, tvůrci, sampling a PR vytvářejí tah, díky kterému zákazníci produkt v obchodě hledají. Vyhledávání značky a buzz na sociálních sítích předcházejí novým zalistováním.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Počet prodejen v čase | Vyhledávač prodejen a jeho archivované záznamy | Růst distribuce; každý skok se stává tahem datovaným podle záznamu |
| ★ Oznámení o retailerech | Tiskové zprávy, příspěvky zakladatelů na LinkedInu a X („nově ve 2 000 prodejnách Target“), oborový tisk | Datovaná zalistování, skutečné body zlomu. Tvrzení zakladatelů označ jako „vykazováno“ |
| Seznam retailerů na webu | Loga na domovské stránce a seznam „Kde koupit“ v čase | Které kanály získali a v jakém pořadí |
| Retail media reklamy | Sponzorované výpisy na webech retailerů a Instacartu pro výrazy z jejich kategorie | Kde platí za digitální regál |
| ★ Přestavby regálů a revize sortimentu | Načasování revizí kategorií u retailerů v oborovém tisku a nové SKU na webech retailerů | Zalistování obvykle připadají na kalendář přestaveb, takže skoky v distribuci se shlukují kolem jejich termínů |
| Novinky a příchutě | Produktové stránky a `teardown.mjs sitemap-growth <domain>` | Rozšíření řady, o která retaileři při přestavbách často žádají; datované tahy |
| ★ Recenze a hodnocení u retailerů | Hodnocení na produktových stránkách Walmart, Target a Amazon v čase | Zástupný ukazatel rychlosti prodeje u každého retailera a programy recenzního samplingu |
| Cena a frekvence akcí | Produktové stránky a letáky retailerů, kontrolované v čase | Kolik trade spendu jde do cenových akcí |
| Sampling a ochutnávky | Stránky akcí, příspěvky o ochutnávkách v prodejnách, samplingové platformy | Aktivace v prodejnách, za které platí |
| Programy s tvůrci a UGC | Sociální sítě, TikTok a link-in-bio stránky tvůrců | Motor poptávky za rychlostí prodeje v retailu |
| Veletrhy | Seznamy vystavovatelů na Expo West, Expo East a Fancy Food Show (v Evropě např. SIAL, Anuga, BIOFACH) | Kdy tlačili na distribuci a na které nákupčí |
| DTC e-shop | `teardown.mjs shopify <domain>`, pokud běží na Shopify | Zda je DTC skutečný kanál, nebo ochutnávka a zdroj dat |
| Nábor do kategorií a brokerů | Pracovní inzeráty, s datem | Expanze do nových kanálů nebo regionů |

## Pohled zevnitř

Se souhlasem, pod skutečnou identitou uživatele:
- **Kup produkt** u retailera i v jejich DTC e-shopu (v rámci rozpočtu). Zaznamenej obal, nabídky na obalu, QR kódy a vložené materiály. QR kódy na obalu často odhalí věrnostní program nebo sběr dat.
- **Sběr e-mailů:** přihlas se k odběru a zaznamenej uvítací sérii a kupony.
- **Cashback a kupony:** zkontroluj cashbackové aplikace a digitální kupony v aplikacích retailerů pro danou značku.
- Nekontaktuj nákupčí retailerů ani brokery značky pod záminkou, že jsi nákupčí, a nekupuj ani nepřesouvej zboží tak, aby to zkreslilo prodejní data prodejny.

## Pravidla, která omezují kopírování

- **Pravidla FDA pro označování (USA):** nutriční hodnoty, složení, označení alergenů a tvrzení jsou regulované. FDA v prosinci 2024 aktualizovala konečným pravidlem nutriční tvrzení „healthy“ a tvrzení o struktuře a funkci u doplňků stravy vyžadují upozornění. Žádné tvrzení nekopíruj bez ověření aktuálních pravidel. V EU platí nařízení 1169/2011 o informacích o potravinách a nařízení 1924/2006 o výživových a zdravotních tvrzeních (jen schválená tvrzení).
- **Doložení tvrzení podle FTC:** tvrzení o chuti, udržitelnosti a „přírodnosti“ potřebují důkazy. „Zelená“ tvrzení spadají pod FTC Green Guides. V EU navíc směrnice proti greenwashingu zpřísňuje obecná environmentální tvrzení.
- **Alkohol:** v USA upravují etikety a reklamu pravidla TTB, třístupňový systém omezuje přímý prodej a státní pravidla se liší. Pravidla reklamních platforem také omezují cílení alkoholu podle věku a země. Konzultuj s právníkem. V ČR omezuje reklamu na alkohol zákon o regulaci reklamy.
- **Smlouvy s retailery:** zalistovací a promo podmínky jsou soukromé smlouvy. Vidíš výsledek (cenu, umístění), ne podmínky.
- **Označování tvůrců:** FTC Endorsement Guides platí pro placené i darované příspěvky tvůrců. V ČR označuj #spolupráce/#reklama.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Program s tvůrci a samplingem pro budování tahu | **influencer-marketing**, **events** |
| Oznámení o vstupu k retailerům a PR | **public-relations**, **launch** |
| Vyhledávač prodejen a stránky „kde koupit“ pro vyhledávače | **programmatic-seo**, **seo-audit** |
| Sběr e-mailů s kupony a recepty | **emails**, **lead-magnets** |
| Formáty obsahu na sociálních sítích, které vedou k návštěvě prodejny | **social**, **video** |
| DTC balíčky a předplatné jako ochutnávka | **offers**, **pricing** |

## Metriky, na které se ptát

- **ACV nebo body distribuce:** kolik prodejen a jaká část trhu produkt nabízí.
- **Rychlost prodeje:** kusy na prodejnu za týden, podle retailera.
- **Míra trade spendu:** trade spend jako podíl hrubých tržeb.
- **ROAS retail media:** tržby z retail media reklam vydělené jejich náklady.
- **Promo lift:** kusy prodané navíc během akce oproti základu.
- **Míra opakovaných nákupů:** podíl kupujících, kteří koupí znovu, z panelových nebo věrnostních dat.
- **Vyhledávání značky a share of voice na sociálních sítích:** signály poptávky, které předcházejí novým zalistováním.
