# Kde jsou slabí

Kopírování toho, co fungovalo, je polovina rozboru. Druhou polovinou je najít, kde cíl prohrává: na co si jeho zákazníci stěžují, s čím přestal a které kupující ignoruje. V těchto mezerách může uživatel vyhrát, aniž by ho musel přeplatit.

## Obsah
- Zdroje slabin
- Těžba stížností
- Čtení vzorce
- Proměna slabých míst v postupy
- Pravidla pro používání slabých míst

---

## Zdroje slabin

| Slabina | Kde ji najít | Příkaz nebo nástroj |
|---|---|---|
| **Co zákazníci nesnášejí** | Recenze s 1–2 hvězdičkami v obchodech s aplikacemi | `teardown.mjs reviews "<app>" --domain <domain>` |
| | G2, Capterra, Trustpilot, Google Play | Export scrapovacím nástrojem nebo přes API platformy do `date,rating,title,text`, pak `reviews --from file.csv` |
| | Vlákna na Redditu a Hacker News | `site:reddit.com "<company>" (slow OR expensive OR switched OR alternative)`; vyhledávání na Redditu přes ScrapeCreators nebo Apify |
| | Regulovaná odvětví | Stížnosti `cfpb` (finance), stížnosti u státních licenčních úřadů (místní služby), BBB |
| **Proč lidé odcházejí** | Příspěvky „přešel jsem z X“ a „alternativa k X“, průvodci migrací, importní nástroje konkurentů | Hledej `"switched from <company>"`, `"<company> alternative"`, `"migrate from <company>"` |
| **Kde selhává podpora** | Fáze 3: doba odezvy na dotaz podpoře, slepé uličky chatbota, jak dlouho trvá tok zrušení | Průzkum zevnitř, se souhlasem |
| **Bolest z ceny** | Zdražení z `history`, stížnosti na cenu v recenzích, zrušené tarify | `teardown.mjs history <url>/pricing` |
| **Vyhledávání, které vzdali** | Rodiny stránek, které se zmenšily nebo zmizely, klíčová slova, kde jejich pozice klesla | `sitemap-growth`; ztracená klíčová slova domény v SEO nástroji |
| **Trhy, které opustili nebo ignorují** | Jazykové verze vypuštěné ze sitemapy, země bez pozic nebo stránek, segmenty bez landing page | `site`, `sitemap-growth`, `jobs` |
| **Zpomalující produkt** | Klesající kadence changelogu, zmenšující se podíl náboru vývojářů | Changelog po měsících; `jobs` podle funkce, porovnané s archivovanou kariérní stránkou |
| **Slabé AI odpovědi** | Prompty, kde chybějí, jsou jmenovaní až po uživateli nebo popsaní špatně | Tracker promptů z fáze 2 |
| **Nespokojení partneři** | Zápisy integrací s nízkým hodnocením, partneři, kteří je odstranili | Zápisy na marketplacech (Zapier, Shopify, Slack, HubSpot, Salesforce) |

> U českých cílů přidej: recenze na Heurece (u e-shopů včetně hodnocení obchodu), Google recenze a Firmy.cz, diskuze na českých fórech a Facebook skupinách, Zboží.cz a srovnání cen na Heurece.

## Těžba stížností

1. Stáhni recenze aspoň ze dvou zdrojů, od nejnovějších, a poznamenej si časové rozpětí, které každý pokrývá.
2. Na každý spusť `reviews`. `complaint_terms` vypíše slova a fráze, které se objevují ve větším podílu recenzí s 1–2 hvězdičkami než s 4–5. `by_month` ukazuje, zda podíl nízkých hodnocení roste.
3. Přečti celé recenze v `recent_low`. Seskup je do témat vlastními slovy: cena, chybějící funkce, chyby po aktualizaci, podpora, fakturace, onboarding, výkon.
4. U každého tématu zaznamenej počet, podíl na nízkých recenzích, první měsíc, kdy se objevuje, a dvě krátké citace s odkazy.
5. Ověř, zda nárůst stížností odpovídá datovanému kroku (změna ceny z `history`, redesign z `hero`, velké vydání v changelogu). Skok přidej do `moves.csv` jako `kind: review-spike`.

Aby se téma počítalo, potřebuje aspoň pět nízkých recenzí z více než jednoho měsíce. Jedno hlasité vlákno je anekdota.

> Pro české recenze funguje `complaint_terms` hůř kvůli skloňování (stejné slovo v různých tvarech). Při ručním seskupování do témat s tím počítej.

## Čtení vzorce

- **Stížnosti na nedávnou změnu** (redesign, zdražení, zrušený bezplatný tarif) jsou nejpoužitelnější: nespokojení zákazníci se ještě rozhodují, zda odejít.
- **Stížnosti, které se nikdy nemění** (pomalá podpora tři roky), jsou strukturální. Cíl se rozhodl je neřešit, což z nich dělá trvalý úhel.
- **Stížnosti, které přicházejí s růstem** (výpadky, čekání na podporu), mohou znamenat, že cíl vyhrává. Než je nazveš slabinou, čti je vedle křivky návštěvnosti.
- **Chvála v nízkých hodnoceních** („produkt miluju, ale cena se zdvojnásobila“) ukazuje, na co neútočit.
- **Kdo si stěžuje,** je důležitější než kolik: stížnosti ze segmentu, kterému slouží uživatel, váží víc než zbytek.

## Proměna slabých míst v postupy

| Slabé místo | Postup | Skill |
|---|---|---|
| Téma stížností, které uživatel řeší | Stránka „Alternativa k X pro [stěžující si segment]“ s konkrétním rozdílem | **competitors** |
| Bolest z ceny po zdražení | Nabídka k přechodu nebo pomoc s migrací pro jejich úroveň tarifu | **offers**, **pricing** |
| Zákazníci odcházejí kvůli chybějící funkci | Positioning, který začíná touto funkcí | **product-marketing**, **copywriting** |
| Vyhledávání „[jejich značka] alternativa“ a „[jejich značka] [problém]“ | Reklamy ve vyhledávání a srovnávací stránky na tyto dotazy, v rámci pravidel ochranných známek | **ads**, **competitors** |
| Stížnosti na podporu nebo onboarding | Sliby o onboardingu a podpoře ve funnelu, pak důkaz v recenzích | **onboarding**, **cro** |
| Rodiny ve vyhledávání, které opustili | Postav rodinu stránek, kterou vypustili, pokud poptávka ve vyhledávání stále trvá | **programmatic-seo**, **content-strategy** |
| Trhy, které opustili | Lokalizované stránky nebo kampaně pro daný trh | **site-architecture**, **launch** |
| Slabé nebo chybné AI odpovědi o nich | Obsah, který na tyto prompty odpovídá s důkazy uživatele | **ai-seo** |
| Obchodní námitky, na které cíl neumí odpovědět | Battlecard pro obchodní tým uživatele | **sales-enablement** |
| Hlas zákazníka z jejich recenzí | Otázky do rozhovorů a dotazníků s použitím vlastních slov stěžujících si | **customer-research** |

## Pravidla pro používání slabých míst

- **Útoč na mezeru, ne na firmu.** Piš o tom, co uživatel dělá lépe, s důkazy. Nepublikuj stížnosti jejich zákazníků, jako by šlo o zjištění uživatele.
- **Každé srovnávací tvrzení musí být pravdivé, aktuální a doložitelné.** Srovnávací reklama je v USA i EU zákonná, jen když je přesná a není klamavá. Každé tvrzení datuj a uchovej zdroj. Než jmenuješ konkurenta v placených reklamách, ověř si to s právníkem.
- **V ČR:** srovnávací reklamu upravuje občanský zákoník (§ 2980 a násl.) a zákon o regulaci reklamy; musí srovnávat objektivně ověřitelné vlastnosti zboží či služeb stejného účelu a nesmí konkurenta znevažovat.
- **Ochranné známky:** přihazování na název značky konkurenta je na mnoha trzích povolené, ale použití jeho ochranné známky v textu reklamy často ne. Zkontroluj zásady ochranných známek každé reklamní platformy.
- **Žádné osobní údaje:** recenze cituj bez jména nebo přezdívky recenzenta a recenzenty nikdy nekontaktuj na základě jejich stížnosti.
- **Před publikací znovu ověř.** Slabina z loňska už může být opravená. Než jakákoli stránka nebo reklama půjde ven, znovu spusť `reviews` a zkontroluj ceny.
