# Pohostinství a cestování: balíček pro rozbor

Tento balíček načti u hotelů, prázdninových pronájmů, restaurací a řetězců, cestovních značek a cestovních kanceláří. Růst je tu boj se zprostředkovateli: online cestovní agentury (OTA), metasearch a rozvozové aplikace vlastní velkou část poptávky, takže klíčová otázka zní, jak značka získává přímé rezervace, aniž by přišla o dosah, který jí platformy přinášejí.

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

- Rezervační systém, rezervační widget nebo tlačítko „Objednat online“ jako hlavní výzva k akci.
- Rezervační nástroje ve zdrojovém kódu stránky nebo jako CNAME na subdoménách `book.`, `reservations.`, `order.`, viditelné přes `teardown.mjs stack` a `teardown.mjs dns` (hotelové rezervační systémy, platformy pro rezervace stolů a online objednávky v restauracích).
- Stránky poboček s adresami, menu, pokoji nebo termíny zájezdů; schema pro hotely, restaurace nebo akce.
- Stránky věrnostního programu a sdělení „Rezervujte napřímo“.
- `teardown.mjs detect <domain>` tyto znaky společně označí jako pohostinství nebo cestování.

## Co tu pohání růst

- **Poměr přímých rezervací a rezervací přes třetí strany.** Každá rezervace přes OTA nebo rozvozovou aplikaci stojí provizi. Posun k přímým rezervacím je často skutečný příběh růstu, i když celková poptávka stagnuje.
- **Metasearch a Google jsou důležité.** Hotelové a cestovní značky soutěží v Google Hotels, metasearch a na profilech Google Business. Pořadí, tam zobrazené ceny a recenze určují kliknutí.
- **Recenze a fotky konvertují.** Hodnocení na cestovních a recenzních platformách rozhoduje, zda na nabídku vůbec někdo klikne.
- **Sezónnost a akce.** Poptávka sleduje sezóny, svátky a místní akce. Porovnávej měsíc se stejným měsícem loni.
- **Věrnost a opakované návštěvy.** U řetězců a restaurací pohání frekvenci opakovaných návštěv věrnostní aplikace a CRM, a právě tam je marže.
- **V ČR:** v cestování hrají velkou roli Booking.com a srovnávače zájezdů (např. Invia), v rozvozu Wolt a Foodora, u restaurací profily na Firmy.cz, Mapy.com a Google.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Nabídky pro přímou rezervaci v čase | `teardown.mjs history <url>` a `teardown.mjs hero <url>` na homepage a rezervační stránce; hledej „nejlepší cena“, členskou cenu nebo výhody jen pro přímé rezervace | Kdy začali tlačit přímé rezervace; každá změna se stává tahem v moves.csv |
| ★ Namátkové kontroly cenové parity | Porovnej cenu stejného pokoje a termínu na jejich webu (bez přihlášení a po přihlášení), na hlavních OTA a v Google Hotels | Zda drží veřejnou paritu a podstřelují jen členskou cenou za přihlášením, což je obvyklá cesta, jak obejít paritní doložky |
| ★ Bezplatné rezervační odkazy Google a metasearch | Jejich ubytování v Google Hotels a Google Vacation Rentals; „Reserve with Google“ u restaurací | Zda se jejich vlastní rezervační systém na Googlu zobrazuje vedle OTA |
| ★ Přirážka v rozvozových aplikacích | Stejné položky menu na jejich vlastním objednávkovém webu vs. v rozvozových aplikacích | Zda v rozvozových aplikacích účtují vyšší ceny, aby tlačili objednávky napřímo |
| Historie poboček a otevírání | `teardown.mjs sitemap-growth <domain>` pro stránky poboček plus archivované seznamy poboček | Otevírání a zavírání podle data; každé otevření se stává tahem |
| Přítomnost na OTA a v rozvozových aplikacích | Jejich nabídky na hlavních OTA, metasearch a v rozvozových aplikacích | Na kterých zprostředkovatelích závisí a které opustili |
| Počet recenzí a hodnocení | Cestovní recenzní platformy a hodnocení Google přes oficiální API nebo ruční kontrolu, ne přes scrapery Map | Poptávka a nálada hostů podle pobočky; skoky v recenzích se stávají tahy |
| Změny věrnostního programu | Archivované stránky věrnostního programu a historie verzí v obchodech s aplikacemi | Nové úrovně, změny bodů a spuštění aplikace; datované změny se stávají tahy |
| Změny cen menu nebo balíčků | `teardown.mjs history <url>` na stránkách menu, pokojů nebo zájezdů | Cenové tahy a časově omezené nabídky |
| Placené reklamy | `teardown.mjs sc-ads`, knihovny reklam a přítomnost reklam v metasearch | Sezónní výdaje, cílení na destinace a promo nabídky |
| Obsah tvůrců a UGC | ScrapeCreators na TikToku, Instagramu a YouTube pro značku a pobočky | Poptávka tažená tvůrci, často hlavní kanál restaurací a zážitků |
| Sběr e-mailů a SMS | Popupy a registrační formuláře na webu | Nabídka, kterou budují přímý seznam kontaktů |
| ★ Kalendář akcí a sezón | Archivované bannery na homepage a stránky akcí | Jak zaplňují mimosezónu a slabé večery |
| Partnerství | Partnerství s aerolinkami, kartami a místními turistickými centrálami, s daty | Co-marketingové kanály, které přivádějí cestovatele |

## Pohled zevnitř

- **Se souhlasem se přihlas do věrnostního programu a k odběru e-mailů** pod skutečnou identitou uživatele a 30 až 60 dní zaznamenávej každou zprávu podle dne a nabídky.
- **Projdi proces rezervace nebo objednávky** až k poslednímu potvrzovacímu kroku a tam se zastav. Pořiď snímky obrazovky poplatků, doplňků, upsellů (vylepšení pokoje, doplňkové výlety, dezerty) a storno podmínek. Porovnej celkovou cenu na první obrazovce s celkovou cenou v pokladně — právě tam dopadají pravidla pro uvádění poplatků.
- **Nainstaluj věrnostní nebo objednávkovou aplikaci** a zaznamenej nabídku k první objednávce a frekvenci push notifikací.
- **Pojistky:** nikdy nedokončuj rezervaci, rezervaci stolu ani objednávku, kterou uživatel nevyužije. Nedostavení stojí malý hotel pokoj a restauraci stůl. Rezervuj jen tehdy, když uživatel opravdu plánuje ubytování nebo jídlo, a pokud se plány změní, zruš ji v bezplatné lhůtě.

## Pravidla, která omezují kopírování

- **Zobrazování cen a poplatků:** pravidlo FTC o nekalých nebo klamavých poplatcích (Rule on Unfair or Deceptive Fees), účinné od 12. května 2025, vyžaduje, aby hotely, prázdninové pronájmy a platformy, které je prodávají, ukazovaly hned celkovou cenu včetně povinných poplatků, jako jsou resort fees. Některé státy (např. Kalifornie) mají širší zákony o konečných cenách a EU a Spojené království mají vlastní pravidla pro uvádění cen. V ČR: zákon o ochraně spotřebitele vyžaduje uvádět konečnou cenu včetně všech povinných poplatků; u slev se jako referenční cena uvádí nejnižší cena za posledních 30 dní.
- **Paritní doložky:** smlouvy s OTA mohou omezovat, jak ubytování nacení přímé rezervace. V EU zakazuje Akt o digitálních trzích (DMA) paritní doložky Booking.com (od konce roku 2024) a některé země je omezily už dříve; jinde se ve smlouvách stále objevují. Než převezmeš cenovou taktiku, zkontroluj smlouvy uživatele s OTA.
- **Recenze:** pravidlo FTC o spotřebitelských recenzích zakazuje falešné recenze a pobídky vázané na vyznění recenze. Platformy jdou dál: mnohé, včetně Googlu a Tripadvisoru, zakazují jakoukoli pobídku za recenzi a review gating (žádosti o recenzi jen spokojeným). Převezmi načasování žádosti, ne pobídku. V ČR: zákon o ochraně spotřebitele zakazuje falešné recenze a vyžaduje informovat, zda a jak se ověřuje, že recenze pocházejí od skutečných zákazníků.
- **Alkohol a jídlo:** pravidla pro reklamu na alkohol a označování alergenů omezují texty menu a promo akcí.
- **Krátkodobé pronájmy:** mnoho měst vyžaduje registraci a omezuje počet nabídek.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Členská cena nebo výhoda za přímou rezervaci propagovaná na rezervační stránce | **offers**, **cro** |
| Věrnostní program postavený na opakovaných návštěvách | **referrals**, **emails** |
| Stránky poboček s lokálním obsahem, menu a schema | **programmatic-seo**, **schema** |
| Program s místními food nebo travel tvůrci | **influencer-marketing** |
| Sezónní a eventové kampaně na zaplnění slabých období | **events**, **emails** |
| Nabídka za e-mail a SMS na webu | **popups**, **sms** |
| Žádost o recenzi po každém pobytu nebo jídle | **referrals** |

## Metriky, na které se ptát

- **Podíl přímých rezervací:** rezervace nebo objednávky přes vlastní kanály vs. přes zprostředkovatele.
- **Náklady na provize na rezervaci:** poplatky placené OTA a rozvozovým aplikacím.
- **Obsazenost a RevPAR:** u hotelů obsazené pokoje a tržby na dostupný pokoj.
- **Počet hostů a průměrná útrata:** u restaurací obsloužení hosté a útrata na hosta.
- **Míra opakovaných návštěv:** hosté nebo zákazníci, kteří se v daném období vrátí.
- **Skóre a počet recenzí podle pobočky.**
- **Členové věrnostního programu a míra aktivity:** členové, kteří nedávno rezervovali nebo objednali.
