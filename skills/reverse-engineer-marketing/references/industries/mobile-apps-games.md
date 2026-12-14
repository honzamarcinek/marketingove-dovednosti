# Mobilní aplikace a hry: balíček pro rozbor

Tento balíček načti u spotřebitelských mobilních aplikací a mobilních her. Většina funnelu žije uvnitř obchodů s aplikacemi a uvnitř aplikace, kam webová analytika nevidí, takže důkazy pocházejí ze stránek v obchodech v čase, z knihoven reklam a z prvního spuštění.

Pro PC a konzolové hry načti místo toho [games-pc-console.md](games-pc-console.md).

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

- Odznaky App Store a Google Play jako hlavní výzva k akci, na desktopu často s QR kódem.
- Smart App Banner (meta tag `apple-itunes-app`) ve zdrojovém kódu stránky, který zároveň uvádí ID aplikace v App Store.
- Subdomény pro deep linky (`link.`, `go.`, `open.`) z `teardown.mjs dns <domain>` a `teardown.mjs subdomains <domain>`.
- Domény atribučních odkazů v tlačítkách a reklamách: `onelink.me` (AppsFlyer), `adj.st` (Adjust), `app.link` (Branch).
- `/.well-known/apple-app-site-association` a `/.well-known/assetlinks.json` na doméně, které uvádějí ID aplikací a cesty, které se otevírají v aplikaci.
- Tenký web s press kitem, stránkami podpory a podmínkami a téměř ničím dalším.
- `teardown.mjs detect <domain>` tyto znaky společně označí jako mobilní aplikaci.

## Co tu pohání růst

- **Stránka v obchodě je landing page.** Ikona, screenshoty, název, podtitul a hodnocení rozhodují o konverzi ze všech zdrojů. Změny stránky v obchodě často souvisejí s růstem instalací víc než nové kampaně.
- **Placená akvizice uživatelů a její návratnost.** Aplikace a hry se škálují na placených instalacích, jakmile tržby na uživatele pokryjí cenu za instalaci. Pákami jsou objem kreativ a rychlost jejich obměny.
- **Featuring a žebříčky se sčítají.** Redakční vyzdvižení nebo pozice v žebříčku přinese vlnu organických instalací.
- **Monetizace formuje funnel.** Aplikace s předplatným dávají paywall brzy; hry monetizují později přes nákupy v aplikaci a reklamy. Onboarding ti řekne, jaký model provozují.
- **Hry nejdřív dělají soft launch.** Mnoho her se měsíce testuje v několika zemích před globálním spuštěním a ladí udržení, než navýší výdaje.
- **V ČR:** malý trh znamená menší objemy vyhledávání v obchodech a menší publika v reklamách; česká lokalizace stránky v obchodě a česká kreativa ale často konvertují výrazně lépe než anglická verze.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Historie stránky v obchodě | Archivované kopie stránek v App Store a Google Play: `teardown.mjs hero <url>` pro název a popis, `history` pro cenu a screenshoty ručně | Změny názvu, podtitulu a screenshotů po měsících; každá změna se stává tahem v moves.csv |
| Klíčová slova v názvu a podtitulu | Aktuální stránka v obchodě porovnaná s minulými verzemi | Na které výrazy cílí ve vyhledávání v obchodě (viz **aso**) |
| Hodnocení a počty recenzí | Stránky v obchodech v čase | Rychlost přibývání recenzí, hrubý zástupný ukazatel růstu instalací, a kdy přidali výzvy k hodnocení |
| Historie verzí | Poznámky „Co je nového“ na stránkách v obchodech | Tempo uvádění funkcí; datovaná vydání se stávají tahy |
| ★ In-app události a propagační obsah | In-app události na stránce v App Store a propagační obsah na Google Play | Sezónní a live-ops tahy zobrazené v obchodě |
| ★ Země soft launche | Dostupnost v obchodech podle země, archivované stránky v obchodech v jiných regionech a tisk k uvedení | Kde testovali před globálním spuštěním a kdy |
| Kreativa placené akvizice (UA) | `teardown.mjs sc-ads <name> --domain <domain>` a knihovny reklam Meta, Google a TikTok | Objem kreativ, formáty, hratelné reklamy nebo reklamy s gameplayem a nejdéle běžící háčky |
| Přítomnost v Apple Ads | Na zařízení vyhledej v App Store jejich kategorii a výrazy konkurentů a zkontroluj záložku Dnes a umístění „Mohlo by se vám líbit“ | Zda licitují na kategorii nebo výrazy konkurentů. Apple v dubnu 2025 přejmenoval Apple Search Ads na Apple Ads a přidal umístění mimo vyhledávání |
| ★ Vlastní produktové stránky a experimenty v obchodě | Odkazy do obchodu v jejich reklamách (odkazy do App Store s parametrem `ppid` otevírají vlastní produktovou stránku); vlastní stránky na Google Play podle země | Která publika dostávají vlastní screenshoty a sdělení a co testují na stránce v obchodě |
| ★ Mapa deep linků | `/.well-known/apple-app-site-association` a `/.well-known/assetlinks.json` | Které webové cesty předávají do aplikace: trasy web→aplikace, na kterých jim záleží |
| ★ Partneři pro monetizaci reklam (hry a bezplatné aplikace) | `/app-ads.txt` na webu vývojáře | Reklamní sítě, přes které prodávají inventář, což ukazuje, zda jsou reklamy hlavním zdrojem tržeb |
| Featuring | Příběhy „Dnes“ v App Store, redakční seznamy na Google Play a jejich tisk o vyzdvižení | Organické skoky navázané na featuring; datované vyzdvižení se stávají tahy |
| Atribuce a deep linky | Domény odkazů v jejich tlačítkách a reklamách (`onelink.me`, `adj.st`, `app.link`) a `teardown.mjs dns <domain>` pro subdomény odkazů | Kterého partnera pro mobilní měření (MMP) používají a jak provozují odkazy web→aplikace |
| Obsah influencerů a tvůrců | ScrapeCreators na TikToku a YouTube pro název aplikace | Vlny instalací tažené tvůrci |
| ★ Sítě účtů | Hledej na TikToku a Instagramu název aplikace, doménu odkazu v biu a odkaz do App Store; zkontroluj, které účty sdílejí stejný odkaz v biu nebo publikují stejné formáty. ScrapeCreators nebo Apify stáhnou příspěvky každého účtu s daty | Mnoho aplikací roste přes několik nichových účtů, které nenesou název značky. Zaznamenej datum prvního příspěvku každého účtu, počet příspěvků za den a formát, který nese jeho nejlepší příspěvky. Nový účet nebo skok ve frekvenci je tah a formát opakovaný napříč účty je obvykle ten vítězný |
| Funnely web→aplikace | Landing pages s kvízy nebo webovou pokladnou před instalací | Zda prodávají předplatné na webu, mimo obchod |

## Pohled zevnitř

- **Nainstaluj aplikaci a zaznamenej první session** na skutečném zařízení, které uživatel ovládá, se souhlasem. Pořiď snímek každé obrazovky onboardingu, žádosti o oprávnění, personalizační otázky a paywallu.
- **Paywall:** zaznamenej délku zkušebního období, pořadí tarifů, výchozí výběr a cenu. Bez souhlasu nezačínej placený trial, a pokud ho uživatel schválí, nastav si připomínku ke zrušení.
- **Výzva k hodnocení:** zaznamenej, kdy aplikace žádá o hodnocení a co se děje těsně předtím (mnohé žádají hned po okamžiku úspěchu). Na iOS se systémová výzva zobrazí nejvýš třikrát ročně, takže její načasování je záměrná volba.
- **Notifikace:** se souhlasem povol notifikace a dva týdny zaznamenávej každý push podle dne a typu, stejně jako go-inside.md zaznamenává e-maily.
- **Hry:** projdi tutoriál a první session a zaznamenej první nabídku k nákupu a kdy se objeví reklamy.
- **Pojistky:** žádné falešné recenze, výměny recenzí ani manipulace s hodnocením. Nikdy aplikaci nedekompiluj ani nezkoumej její síťový provoz nad rámec toho, co vidí kterýkoli uživatel; porušuje to podmínky obchodu a často i zákon.

## Pravidla, která omezují kopírování

- **App Store Review Guidelines od Applu a zásady Google Play:** pravidla pro uvádění předplatného, zavádějící screenshoty a recenze za odměnu. Apple vyžaduje vlastní API pro hodnocení (žádné vlastní výzvy „ohodnoťte nás“, které žádají o recenzi); Google Play nabízí In-App Review API s vlastními kvótami.
- **Odkazy na externí platby:** pravidla se liší podle obchodu a regionu. V USA otevřel soudní příkaz z roku 2025 ve sporu Epic v. Apple cestu k odkazování na webovou pokladnu; v EU stanoví vlastní podmínky Akt o digitálních trzích (DMA). Než převezmeš tok web→aplikace, ověř aktuální pravidla obchodu.
- **Soukromí a atribuce:** App Tracking Transparency od Applu vyžaduje souhlas před sledováním napříč aplikacemi, takže atribuce na iOS stojí na SKAdNetwork a AdAttributionKit. Další limity přidávají GDPR a státní zákony o soukromí v USA.
- **Hry:** Apple a Google vyžadují, aby aplikace s loot boxy uváděly pravděpodobnosti, a některé země (např. Belgie) považují placené loot boxy za hazard. Věkové klasifikace omezují, na koho smíš cílit.
- **Právo předplatného:** federální pravidlo FTC click-to-cancel zrušil federální odvolací soud v roce 2025, ale státní zákony o automatickém prodlužování (např. kalifornský) a pravidla EU dál stanoví požadavky na informování a proces zrušení. Konzultuj s právníkem. V ČR: zákon o ochraně spotřebitele a pravidla pro smlouvy uzavírané na dálku (právo odstoupit do 14 dnů, s výjimkami pro digitální obsah) a od roku 2026 povinné tlačítko pro odstoupení od smlouvy uzavřené online podle evropské směrnice — ověř aktuální stav.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Testy stránky v obchodě na ikonu, první screenshoty a podtitul | **aso** |
| Paywall umístěný po prvním personalizovaném výsledku | **paywalls** |
| Onboarding, který personalizuje dřív, než požádá o peníze | **onboarding** |
| Spuštění vedené tvůrci na TikToku a YouTube | **influencer-marketing**, **social** |
| Jejich vítězný krátký formát, předělaný na vlastních zahřátých účtech s postupně zvyšovanou frekvencí | **social** (průvodce krátkým formátem), **video** |
| Velký objem placené kreativy s rychlou obměnou | **ad-creative**, **ads** |
| Funnel web→aplikace s kvízem na webu | **cro**, **paywalls** |
| Vlastní produktové stránky sladěné s publikem každé reklamy | **aso**, **ad-creative** |
| Push notifikace a e-maily pro návrat neaktivních uživatelů | **emails**, **churn-prevention** |

## Metriky, na které se ptát

- **Konverzní poměr v obchodě:** zobrazení stránky → instalace.
- **Udržení v den 1, 7 a 30:** podíl instalujících, kteří jsou stále aktivní.
- **Zahájení trialu a převod z trialu na placenou verzi:** u aplikací s předplatným.
- **ARPU nebo LTV:** tržby na uživatele v čase.
- **CPI a doba návratnosti:** cena za instalaci a jak dlouho trvá, než se vrátí.
- **Organický podíl instalací:** instalace nepřipsané placeným kampaním.
- **Hodnocení a rychlost přibývání recenzí:** průměrné hodnocení a nové recenze za týden.
