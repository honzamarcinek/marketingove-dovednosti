# PC a konzolové hry: balíček pro rozbor

Tento balíček načti u PC a konzolových her a studií a vydavatelů, kteří za nimi stojí. Růst se soustřeďuje kolem několika datovaných momentů (spuštění stránky v obchodě, festivaly, demo, launch, aktualizace, slevy) a vlastní algoritmus obchodu zesiluje jakoukoli dynamiku, kterou hra do těchto momentů přinese. Pro mobilní hry použij [mobile-apps-games.md](mobile-apps-games.md).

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

- „Přidat do seznamu přání na Steamu“ jako hlavní výzva k akci s odznaky Steam, PlayStation, Xbox, Nintendo eShop nebo Epic Games Store.
- Stránka s press kitem, pozvánka na Discord jako druhá výzva k akci a trailer vložený nad ohybem stránky.
- Odkazy na `store.steampowered.com/app/<id>`, které ti dají Steam app ID pro všechna další vyhledávání.
- Web vydavatele nebo studia se seznamem několika her, každá s vlastními odkazy do obchodů.
- `teardown.mjs detect <domain>` označí odkazy do obchodu Steam, výzvy k přidání do seznamu přání a schema `VideoGame`. Weby s velkým podílem novinek nebo trailerů mohou vyjít i jako média; odvětví potvrď s uživatelem.

## Co tu pohání růst

- **Wishlisty před launchem rozhodují o týdnu launche.** Steam upozorní ty, kdo mají hru v seznamu přání, při vydání i při slevách a silné první prodeje napájejí vlastní funkce viditelnosti Steamu. Většina marketingu se odehraje před vydáním.
- **Festivaly a akce jsou plánované tahy.** Steam Next Fest probíhá třikrát ročně a tematické festivaly a sezónní výprodeje na Steamu dávají hrám datovaná okna viditelnosti. Kterých akcí se hra zúčastnila a co pro každou vydala, vysvětluje skoky ve wishlistech.
- **Dema a playtesty jsou akvizice.** Demo během Next Festu, veřejný playtest nebo spuštění early access mění pozornost na wishlisty a recenze.
- **Křivkou hýbou tvůrci.** Pokrytí od streamerů a youtuberů často předchází největším skokům a distribuce klíčů tvůrcům ze strany studia je záměrná kampaň.
- **Aktualizace hru znovu spouštějí.** Velké aktualizace, DLC a porty na konzole vracejí hráče a získávají novou viditelnost, takže živá hra má několik křivek, ne jednu.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Historie sledujících a hráčů | Veřejné weby se Steam daty, např. SteamDB, pro počty sledujících, souběžných hráčů a historii cen podle app ID | Skutečná křivka poptávky před launchem a po něm; počet sledujících je běžný veřejný zástupný ukazatel wishlistů, proto ho označ jako „odvozeno“ |
| ★ Historie stránky v obchodě | `teardown.mjs hero <url>` (název a krátký popis) a `history <url>` (cena) na stránce v obchodě Steam plus ručně čtené archivované záznamy kvůli capsule obrázkům, tagům a trailerům | Kdy se změnily capsule obrázky, krátký popis, tagy, trailer a cena; každá změna se stává tahem v moves.csv |
| Datum spuštění stránky „připravujeme“ | Záznamy stránky na Steamu ve Wayback Machine, historie aplikace na SteamDB | Jak dlouho stránka sbírala wishlisty před launchem |
| ★ Účast na festivalech a akcích | Stránky akcí na Steamu, vlastní oznámení hry na Steamu, výpisy dem na Next Festu | Kterých akcí se zúčastnili a co pro každou vydali (demo, trailer, slevu); datované tahy |
| Demo a playtest | Výpis dema na stránce Steamu, registrace do playtestů a jejich data | Kdy hru otevřeli hráčům a vlastní počty sledujících a recenzí dema |
| Počet a skóre recenzí v čase | Histogram recenzí na stránce Steamu | Dynamika launche, špičky recenzí po aktualizacích a review bombing |
| ★ Pokrytí od tvůrců | Data ze ScrapeCreators z YouTube a TikToku pro název hry a veřejné trackery sledovanosti na Twitchi | Kteří tvůrci hru pokryli, kdy a které video se kryje se skokem ve sledujících |
| Programy klíčů pro tvůrce | Jejich press kit, stránka „pro tvůrce“ a výpisy na platformách pro distribuci klíčů | Zda vedou organizovanou kampaň s klíči a pro jakou úroveň tvůrců |
| Komunita na Discordu | Počet členů z veřejné stránky pozvánky, vzorkovaný v čase | Růst komunity a jak získávají playtestery |
| Výkon sociálních sítí a trailerů | Data ze ScrapeCreators z jejich kanálů; zhlédnutí trailerů na YouTube a kanálech typu IGN | Který trailer nebo klip prorazil |
| Vydání na konzolích a platformách | Stránky v obchodech PlayStation, Xbox, Nintendo a Epic a data oznámení | Porty a časované exkluzivity jako samostatné růstové tahy |
| Vydavatel a financování | Tiskové zprávy, weby vydavatelů, `teardown.mjs filings <company>` u veřejně obchodovaných vydavatelů | Kdo financuje marketing a kdy převzal hru vydavatel |
| Historie výprodejů a slev | Historie cen na veřejných webech se Steam daty | Hloubka a frekvence slev a kolik hráčů každý výprodej přivedl |

## Pohled zevnitř

- Se souhlasem sleduj hru a přidej ji do seznamu přání na Steamu pod skutečným účtem uživatele, přidej se na Discord a přihlas se k newsletteru. Zaznamenávej 30 dní každou notifikaci Steamu, oznámení na Discordu a e-mail.
- Zahraj si demo nebo playtest a zaznamenej prvních 15 minut: háček, tutoriál, kde demo končí a výzvu k přidání do seznamu přání na konci.
- Bez souhlasu nekupuj plnou hru. Nežádej o klíče pro tvůrce nebo tisk, pokud uživatel skutečně není tvůrce nebo médium.
- Nikdy se nezapojuj do playtestů nebo bet s dalšími účty a nikdy nepiš recenze, které sis nezasloužil hraním.

## Pravidla, která omezují kopírování

- **Pravidla Steamworks:** dokumentace Valve upravuje podklady pro stránku v obchodě, pravidla recenzí, distribuci klíčů a účast na akcích. Steam zakazuje nabízet pobídky za recenze a klíče prodávané mimo Steam mají vlastní pravidla. Než převezmeš taktiku s klíči nebo recenzemi, přečti si aktuální dokumentaci Steamworks.
- **Certifikace konzolí:** PlayStation, Xbox i Nintendo mají každý vlastní pravidla pro schvalování, věkové hodnocení a marketingové podklady a funkce obchodu (například umístění předobjednávek) závisí na dohodách s platformou.
- **Věková hodnocení:** ESRB, PEGI (platí i v ČR) a další ratingové organizace omezují, jak a komu lze hru propagovat.
- **Označování tvůrců:** sponzorované streamy a videa se v USA řídí FTC Endorsement Guides a jinde podobnými pravidly (v ČR #spolupráce/#reklama) a i klíč zdarma může být podstatným vztahem, který je třeba označit.
- **Loot boxy a nákupy ve hře:** několik zemí reguluje placené náhodné odměny a platformy vyžadují zveřejnění pravděpodobností.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Stránka „připravujeme“ v obchodě spuštěná měsíce před launchem, s otestovanými capsule obrázky | **aso**, **ad-creative** |
| Demo pro Next Fest, které končí výzvou k přidání do seznamu přání | **launch**, **cro** |
| Kampaň s klíči pro tvůrce podle úrovně a načasování | **influencer-marketing** |
| Playtest vedený přes Discord, který při launchi přinese recenze | **community-marketing** |
| Formule pro trailer a krátké klipy pro každý kanál | **video**, **social** |
| Aktualizace nebo DLC pojaté jako nový launch | **launch**, **emails** |

## Metriky, na které se ptát

- **Wishlisty a jejich konverze:** wishlisty před launchem a podíl těch, kdo koupí v prvních týdnech.
- **Poměr sledujících k wishlistům:** jak se veřejné číslo vztahuje k neveřejnému u jejich vlastních her.
- **Souběžní hráči:** špička a průměr po týdnech po launchi a po každé aktualizaci.
- **Počet recenzí a podíl pozitivních:** počet v prvním týdnu je důležitý pro viditelnost.
- **Hráči dema a poměr dema k wishlistům.**
- **Tržby podle platformy:** Steam vs konzole vs další obchody.
- **Nárůst při slevě:** prodané kusy během výprodeje oproti předchozím týdnům.
