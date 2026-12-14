# Atribuce podle typu byznysu

Výchozí nastavení atribuce se podle obchodního modelu zásadně liší. Stejná otázka „který kanál přináší tržby?“ vyžaduje jiný zdroj pravdy, model i přístup k měření podle toho, jak dlouhý je tvůj cyklus, kolik lidí je zapojeno a kam jde rozpočet. Dva playbooky: B2B SaaS a e-commerce/DTC. Přiřaď produkt uživatele k jednomu z nich (nebo je zkombinuj u PLG s obchodníky).

---

## B2B SaaS (dlouhý cyklus, s obchodníky)

**Podoba problému:** cesty trvají týdny až měsíce, zahrnují více lidí (champion, ekonomický kupující, uživatelé) a obsahují kontakty, které se ve webové analytice nikdy neobjeví — rozhovor na konferenci, obchodní hovor, zmínka v Slack komunitě, doporučení od kolegy. Hodnoty obchodů jsou vysoké a objem nízký, takže záleží na každém obchodu a průměry jsou zašuměné.

**Proč tu modely s jedním kontaktem hodně klamou:** při 15 kontaktech za 3 měsíce napříč 4 lidmi jsou „last-touch = direct“ i „first-touch = jedna reklama na LinkedInu“ skoro k ničemu. Obchod se ve skutečnosti vyhrál uprostřed — a offline.

### B2B playbook

1. **Zdroj pravdy = CRM**, ne žádný analytický nástroj. Tržby jsou skutečné v CRM (closed-won, ARR); všechno ostatní vysvětluje, odkud ty obchody přišly. Atribuce pipeline a tržeb patří do **revops** — atribuce jí dodává dimenzi „zdroj“.
2. **Modely: first-touch + position-based, zobrazené společně.** First-touch oceňuje tvorbu poptávky (který kanál *nastartoval* účty, ze kterých se stala pipeline). Position-based oceňuje krajní body vytvoření a uzavření — dvě rozhodnutí, která skutečně děláš. Samotný last-touch připraví horní část funnelu o rozpočet — nezačínej s ním.
3. **Self-reported atribuce je tvůj nejsilnější signál, ne bonus navíc.** Zeptej se „Jak jste se o nás poprvé dozvěděli?“ ve **formuláři žádosti o demo / registrace** a znovu kvalitativně při obchodních hovorech. U B2B s velkým podílem doporučení a dark social to zachytí, co tracking ze své podstaty nevidí (podcasty, komunity, „můj bývalý kolega vás používal“). Dej tomu velkou váhu.
4. **Atribuuj k fázím pipeline, ne jen ke konverzi.** Užitečná B2B otázka nezní „co vedlo k vyplnění formuláře“ — ale „co vedlo ke *kvalifikované pipeline* a *uzavřeným tržbám*“. Rozpadni MQL→SQL→closed-won podle first-touch kanálu; kanál, který plní formuláře, ale nikdy neuzavře obchod, je past. (Mechanika fází → revops.)
5. **MTA je tu nejslabší; inkrementalita je nepohodlná, ale cenná.** Nízký objem dělá data-driven atribuci nespolehlivou a geo testy obtížnými. U drahých programů použij **testy zapnout/vypnout** (vypni kanál na kvartál a sleduj pipeline) a pro zbytek se opři o self-reported + first-touch.
6. **Na úrovni účtu, ne jen leadu.** Atribuce by měla agregovat kontakty na úroveň *účtu* (všichni lidé v nakupující firmě), jinak připíšeš zásluhu tomu, kdo zrovna vyplnil formulář. V praxi je jedna organizace několik lidí, kteří se registrují se **smíšenými pracovními *i* osobními e-maily**, takže atribuce na úrovni osoby rozptýlí příběh napříč záznamy — přiřaď kontakty k účtu (doména e-mailu, obohacení dat nebo vazba kontakt→účet v CRM) a atribuuj na úrovni **účtu**. Tam musí signál dopadnout, aby byl užitečný obchodníkovi, který pracuje s celým nákupním týmem. Freemailové domény (gmail/yahoo/outlook) z párování podle domény vyřaď — firmu neidentifikují; u registrací s osobním e-mailem se vrať k obohacení dat nebo ručnímu párování. V ČR k freemailům přidej i seznam.cz, email.cz, centrum.cz a volny.cz. *(Produkční důraz od Tessy Kriesel; mechanika synchronizace do CRM je v `first-party-tracking.md`, Krok 5.)*

**Nástroje:** CRM (HubSpot/Salesforce) jako pravda; nástroj produktové analytiky identifikující přes UUID uživatele/účtu pro first-party first-touch (viz `first-party-tracking.md`); self-reported pole zapisovaná do CRM; deanonymizace ve stylu RB2B k zachycení návštěv účtů, které nevyplnily formulář (v EU pozor na GDPR a souhlas s cookies).

**B2B past, kterou uživateli pojmenuj:** brandové vyhledávání a direct budou vypadat jako tvoje nejlepší „kanály“, protože tam konvertují kupující, kteří už mají průzkum za sebou. Nejsou to kanály — je to místo, kde se proměňuje poptávka *vytvořená jinde*. Odděl brandové a nebrandové vyhledávání a velký podíl direct ber jako důkaz, že horní část funnelu funguje, ne jako kanál, do kterého investovat.

---

## E-commerce / DTC (krátký cyklus, samoobsluha)

**Podoba problému:** cesty jsou rychlé (minuty až pár dní), objemné a téměř výhradně digitální a samoobslužné. Rozpočet se soustředí do placených sociálních sítí + placeného vyhledávání + e-mailu/SMS. Konverze je nákup, který plně ovládáš (tvoje pokladna nebo hostovaná). Dominantní lží je **nadhodnocená atribuce platforem** — Meta i Google si nárokují tytéž prodeje.

### DTC playbook

1. **Zdroj pravdy = tvůj e-shop/backend** (Shopify, Shoptet, tvůj platební systém) — počet skutečných objednávek. Konverze hlášené platformami se deduplikují *proti* tomuto součtu; nikdy ho nedefinují a nikdy se nesčítají.
2. **Platformnímu ROAS ve výchozím stavu nevěř.** Po iOS ATT platformy konverze modelují a odhadují, počítají view-through a používají štědrá okna — hlášený ROAS je výrazně nad inkrementálním ROAS. Používej ho pro optimalizaci uvnitř platformy (pro algoritmus je v pořádku), ale ne jako pravdu pro rozdělení rozpočtu mezi kanály.
3. **Last-touch je obhajitelný u rychloobrátkových impulzních produktů** — u impulzního nákupu za 30 USD je závěrečné kliknutí opravdu většinou příběhu. Nebezpečným se stává s prodlužujícím se rozhodováním (vyšší AOV, promyšlené nákupy), kde přeceňuje retargeting a brandové vyhledávání.
4. **MMM, jakmile jsou výdaje podstatné.** Když utrácíš skutečné peníze napříč placenými sociálními sítěmi, vyhledáváním a offline (podcasty, TV, influenceři, OOH), MMM je způsob, jak rozpočet rozdělit — je to jediný přístup, který vidí neměřitelné kanály a křivky saturace. Pod zhruba šesticifernými měsíčními výdaji (v USD) celkem je MMM zbytečný; dobré UTM + dotazník udělají víc.
5. **Inkrementalita na největších kanálech — hlavně těch „vždy oceněných“.** Geo-holdouty a testy zapnout/vypnout se vyplatí u retargetingu, brandového vyhledávání a prospectingu na Metě, kterým reporting platforem lichotí nejvíc. Číslo, které by mělo hýbat rozpočtem, je inkrementální CPA (výdaje ÷ *inkrementální* objednávky). (Viz `measurement-paradigms.md`.)
6. **Dotazník po nákupu k zachycení dark social + brandové poptávky.** Jedna otázka „Jak jste se o nás dozvěděli?“ na stránce s potvrzením objednávky soustavně ukazuje, že podcasty, organický TikTok a doporučení přinášejí mnohem víc, než jim připisují pixely — protože tyto kontakty konvertují později jako „direct“ nebo brandové vyhledávání. DTC značky z éry Kickstarteru to mají jako standard právě z tohoto důvodu.

**Nástroje:** e-shop/backend jako pravda; pixely platforem + CAPI pro optimalizaci (nastavení → conversion-tracking); Supermetrics/Coupler ke stažení čísel z platforem na jedno místo pro deduplikaci; aplikace pro dotazník po nákupu; nástroje pro MMM (Robyn/Meridian nebo dodavatel), jakmile to výdaje ospravedlní. V ČR do deduplikace zahrň i konverze hlášené srovnávači (Heureka, Zboží.cz) a Sklikem.

**DTC past, kterou uživateli pojmenuj:** sčítání konverzí hlášených platformami. Pokud si Meta nárokuje 100 a Google 80, ale ty jsi měl 120 objednávek, **nemáš** 180 konverzí — máš 120 s překrývajícími se nároky. Opři se o 120 a překryv rozděl pomocí inkrementality, ne podle toho, která platforma křičí nejhlasitěji.

---

## Kombinace / PLG s obchodníky

Mnoho moderních SaaS firem je obojí: samoobslužné registrace *a* prodej s obchodníky pro větší účty. Zkombinuj playbooky:

- Pro **samoobslužný funnel použij přístup DTC** (rychlý, objemný, first-party first-touch → konverze, obhajitelný last non-direct + dotazník).
- Pro **funnel s obchodníky použij přístup B2B** (CRM jako pravda, position-based, atribuce k fázím pipeline, self-reported u dema).
- **Propoj identity mezi oběma** (alias), aby samoobslužný uživatel, ze kterého se později stane rozšíření přes obchodníka, měl jednu cestu (alias e-mail↔UUID při registraci — viz `first-party-tracking.md`).
- Reportuj je **odděleně.** Smícháním samoobslužné registrace za 50 USD a enterprise obchodu za 50 000 USD do jednoho „atribučního“ čísla skryješ oba příběhy.
