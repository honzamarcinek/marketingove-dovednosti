# Krypto a Web3: balíček pro rozbor

Tento balíček načti u burz, peněženek, DeFi protokolů, sítí layer-1 a layer-2 a NFT nebo tokenových projektů. Krypto je jediné odvětví, kde je velká část důkazů o růstu veřejná už z podstaty: aktivita se zapisuje on-chain a motivační programy se oznamují otevřeně.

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

- Knihovny pro připojení peněženky (WalletConnect, RainbowKit, wagmi, ethers, web3.js) ve skriptech aplikace. `teardown.mjs stack` označí WalletConnect; ostatní hledej ve zdrojovém kódu stránky aplikace
- Tlačítka „Připojit peněženku“, subdomény `app.` pro rozhraní protokolu a odkazy na block explorery
- Tickery tokenů, adresy kontraktů, audity, dokumentace na GitBooku nebo Mintlify a governance fóra (často Discourse na `gov.` nebo `forum.`)
- Komunitní odkazy na Discord, Telegram a X dřív než jakákoli registrace e-mailem
- `teardown.mjs detect <domain>` označí WalletConnect a jazyk kolem peněženek a on-chain; `teardown.mjs subdomains <domain>` ukáže spuštění `app.`, `gov.`, `bridge.`, `stake.` podle data

## Co tu pohání růst

- **Většinu špiček pohánějí pobídky.** Bodové programy, airdropy, liquidity mining a vratky poplatků přivádějí uživatele rychle. Otázka je, kolik jich zůstane po skončení pobídky.
- **Tržní cykly hýbou vším.** Aktivita v celé kategorii roste a klesá s cenami. Než připíšeš úspěch nějakému tahu, porovnej cílovou firmu s konkurencí ve stejném období.
- **Komunita je hlavní vlastní kanál.** Discord, Telegram a X často znamenají víc než e-mail nebo vyhledávání a účty zakladatelů mají nadprůměrný dosah.
- **Integrace jsou distribuce.** Zařazení do peněženek, agregátorů a rozhraní jiných protokolů přináší objem bez marketingových výdajů.
- **Burzy rostou díky listingům a regionům.** Nové listingy tokenů, licence v nových zemích a fiat on-rampy mění, co uživatelé mohou dělat.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ On-chain aktivita v čase | Block explorery a veřejné analytické dashboardy (Dune, DefiLlama, Token Terminal) | Denní aktivní adresy, transakce, objem a poplatky: skutečné využití, ne odhady |
| ★ Total value locked (TVL) po dnech | DefiLlama pro DeFi protokoly | Vklady v čase podle chainu. Skoky se kryjí se spuštěním pobídek |
| ★ Oznámení bodových programů a airdropů | Blog projektu, dokumentace, X a governance fórum | Datované pobídkové tahy. Každé spuštění, sezóna a konec se stávají tahem v moves.csv |
| ★ Udržení po pobídkách | On-chain aktivita v týdnech po skončení bodové sezóny nebo airdropu | Zda pobídka koupila trvalé uživatele, nebo jen žoldnéřskou aktivitu |
| Governance návrhy | Governance fórum a hlasovací platforma (Snapshot, Tally) | Rozpočty na růst, granty, pobídky a partnerství, s částkami a daty |
| Ekosystémové granty | Stránka grantů nadace a oznámení | Které vývojáře a integrace financují, aby zvýšili využití |
| Zařazení v integracích | Adresáře aplikací v peněženkách, agregátory, partnerské stránky | Kde získávají distribuci a kdy každé zařazení začalo |
| Listingy na burzách | Stránky oznámení burz | Datované listingy, které změnily likviditu a dosah |
| Doporučovací a affiliate kódy | Jejich doporučovací stránka; odkazy tvůrců s kódy | Struktura odměn a kdo je propaguje |
| ★ Odemykání tokenů a pohyby pokladny | Vesting harmonogram tokenu v dokumentaci a adresy pokladny v explorerech | Datovaná odemknutí nabídky a výdaje pokladny; růstové kampaně se často shlukují kolem odemknutí |
| Placené programy pozornosti | Kola s tvůrci nebo KOL, žebříčky odměňující zmínky, ambasadorské programy | Zda byl dosah na X koupený; tyto příspěvky označ jako placené, ne organické |
| Velikost komunity v čase | Počty členů na Discordu a Telegramu, sledující na X (starší počty přes Wayback) | Růst komunity kolem launchů a pobídek |
| Audity a incidenty | Auditní zprávy, post-mortemy, trackery incidentů | Exploity a výpadky, které zastavily růst |
| Licence podle regionu | Jejich právní stránka nebo stránka regionů; registry regulátorů (v ČR ČNB) | Přidané nebo opuštěné země, s datem |

## Pohled zevnitř

- Používej peněženku, kterou uživatel ovládá a pro průzkum schválil. Nikdy nežádej o seed fráze ani privátní klíče a nikdy nepodepisuj transakce, které uživatel nezkontroloval.
- Bez výslovného souhlasu nepřesouvej ani neutrácej prostředky, včetně poplatků za gas.
- Pořiď snímky obrazovky onboardingu: připojení peněženky, výzvu k první akci, bodový dashboard a doporučovací výzvu.
- U burz znamená vytvoření účtu ověření identity (KYC). Proveď ho jen pod skutečnou identitou uživatele a s jeho souhlasem.
- Nikdy nefarmi airdrop ani bodový program s více peněženkami, neprovozuj wash trading a nezneužívej žádnou pobídku. Porušuje to pravidla programu a často i zákon.

## Pravidla, která omezují kopírování

- **Pravidla pro cenné papíry:** regulátoři v USA i jinde mohou některé tokeny, výnosové produkty a staking programy považovat za cenné papíry a postoj USA se mění. Kopírování tokenové pobídky nebo tvrzení o výnosu může nést právní riziko. Konzultuj s právníkem.
- **Stablecoiny:** americký GENIUS Act (podepsaný 18. července 2025) stanovil federální pravidla pro emitenty platebních stablecoinů, včetně omezení jejich propagace jako státem garantovaných nebo pojištěných.
- **Pravidla reklamních platforem:** Google Ads v mnoha zemích vyžaduje certifikaci pro reklamy krypto burz a peněženek a některé produkty zakazuje úplně. Meta u většiny krypto reklam vyžaduje předchozí písemné povolení nebo odpovídající licenci. Obojí se liší podle země.
- **Regionální pravidla:** evropský rámec MiCA, britský režim finanční propagace FCA a další omezují, jak se krypto smí propagovat retailovým uživatelům. V ČR je příslušným orgánem pro MiCA ČNB.
- **Sankce a pravidla KYC** omezují, kde burzy smějí působit a koho smějí obsluhovat.
- **Označování influencerů:** placená propagace musí být označena podle pravidel FTC v USA a podobných pravidel jinde (v ČR #spolupráce/#reklama).

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Doporučovací program s on-chain nebo účtovými odměnami | **referrals** |
| Zařazení do integrací a partnerských výpisů, které přinášejí distribuci | **co-marketing** |
| Přítomnost zakladatele na X s build-in-public aktualizacemi | **social** |
| Dokumentace a návody, které se umisťují na dotazy „jak na to“ v kategorii | **content-strategy**, **programmatic-seo** |
| Komunitní program s jasnými rolemi a uznáním | **community-marketing** |
| Launchová sekvence pro nové funkce, chainy nebo sezóny | **launch** |

## Metriky, na které se ptát

- **Denní a měsíční aktivní adresy:** unikátní peněženky, které interagují s kontrakty
- **TVL:** hodnota uložená v protokolu
- **Objem a poplatky:** obchodní nebo transakční objem a vydělané poplatky
- **Udržení po pobídkách:** podíl uživatelů stále aktivních týdny po skončení programu
- **Náklady na udrženého uživatele:** výdaje na pobídky vydělené počtem uživatelů aktivních i později
- **Ověřené účty:** u burz účty, které dokončily KYC a vložily prostředky
