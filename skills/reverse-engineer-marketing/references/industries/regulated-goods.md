# Regulované zboží: balíček pro rozbor

Tento balíček načti u alkoholu, konopí, konopí s nízkým obsahem THC (hemp) a CBD, tabáku a vapování a u zbraní a příslušenství. Tyto firmy nemohou používat většinu kanálů, na které spoléhají ostatní značky, takže předmětem rozboru je to, jak rostou kolem omezení. Právní status se liší podle produktu a státu a mění se, takže každé právní tvrzení opatři datem a před jednáním ho znovu ověř.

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

- Věková brána při vstupu („Je vám 21 nebo více let?“, v ČR „Je vám 18 let?“) a ověření věku v pokladně (AgeChecker.Net, Veriff, Yoti, skenování dokladů; v ČR např. přes BankID)
- Alkohol: „Kde koupit“, seznamy států, kam se zasílá, platformy vinných klubů a compliance nástroje (Commerce7, WineDirect, Vinoshipper, ShipCompliant)
- Konopí: vložená menu dispenzářů (Dutchie, Jane, Leafly, Weedmaps), čísla licencí v patičce, vyhledávače prodejen podle státu
- Tabák a vapování: povinné varování o nikotinu na produktových stránkách, registrace jen pro dospělé a omezení zasílání podle státu
- Zbraně: formulace „zasíláme vašemu FFL“, vyhledávače FFL dealerů a upozornění na státní omezení
- `teardown.mjs detect <domain>` označí věkové brány, varování o nikotinu, menu dispenzářů a formulace o FFL

## Co tu pohání růst

- **Velké reklamní platformy jsou většinou zavřené.** Google a Meta zakazují nebo přísně omezují reklamy na konopí, tabák a vapy a zbraně a reklamy na alkohol omezují podle země a věku publika. Růst přichází z vlastních kanálů, maloobchodních partnerů a komunity.
- **Příkopem je distribuce.** Alkohol jde v USA přes distributory a prodejce v třístupňovém systému; konopí přes licencované dispenzáře v každém státě; zbraně přes dealery. Většinu růstu vysvětlují noví distributoři, státy a prodejní místa.
- **Výkladní skříní jsou maloobchodní menu a vyhledávače.** U konopí a alkoholu znamená přítomnost v menu dispenzářů a v aplikacích prodejců víc než vlastní web značky.
- **E-mail a SMS jsou vlastní kanály, ale omezené.** Operátoři považují tyto kategorie za omezený obsah SMS a někteří poskytovatelé zpráv některé z nich rovnou zakazují, takže seznamy, které existují, jsou cenné.
- **Každý stát je spuštění.** Nový legální trh, nová licence nebo nový stát pro zasílání je datovaný tah.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Schválení etiket alkoholu | Veřejný registr COLA u TTB, vyhledávání podle značky nebo firmy | Každá schválená etiketa s daty: nové produkty, rozšíření řad a tempo uvádění. Každá vlna se stává tahem v moves.csv |
| ★ Licenční pokrytí ve státech | Vyhledávání licencí u státních regulátorů konopí; vyhledávání u státních úřadů pro kontrolu alkoholu; seznamy FFL u ATF pro dealery zbraní (v ČR registr subjektů s povolením pro výrobu/distribuci lihu u celní správy) | Licencované provozovny a trhy přidané v čase |
| Data o prodejích ve státech | Někteří státní regulátoři konopí zveřejňují data o prodejích nebo daních podle licence nebo měsíce | Skutečné trendy tržeb licencovaných provozovatelů v těchto státech |
| ★ Přítomnost v maloobchodních menu | Stránky značky na platformách menu dispenzářů; aplikace prodejců a rozvozové služby pro alkohol | Prodejní místa, která je nabízejí, a kde přibývají nová |
| Oznámení distributorů | Tiskové zprávy, oborový tisk, zprávy o partnerstvích se státními distributory | Nové státy a distributoři, s daty |
| Autorizace tabákových výrobků k uvedení na trh | Seznamy autorizovaných tabákových výrobků FDA a její varovné dopisy | Zda lze jejich výrobky legálně prodávat a historie vymáhání |
| Státy pro přímé zasílání (DTC) | Jejich stránka s podmínkami doručení; `teardown.mjs history <url>` na ní | Kdy se který stát otevřel nebo zavřel pro přímé zasílání |
| Vlastní kanály s věkovou bránou | Registrace k e-mailu a SMS, věrnostní programy, členské kluby | Jak budují dosah bez reklam; jaké pobídky nabízejí |
| Obsahové programy a programy s tvůrci | Tvůrci, podcasty, YouTube kanály, ambasadorské programy | Dosah budovaný tam, kde reklamy nejsou povoleny; zkontroluj označení spolupráce a věková pravidla |
| Akce a veletrhy | Oborové veletrhy, degustace, festivaly, střelecké dny, pop-upy v dispenzářích | Offline uvedení a aktivace v prodejnách |
| Reklamy, které běží | `teardown.mjs ads <name> --domain <domain>` a `teardown.mjs sc-ads <name> --domain <domain>` | Co projde pravidly platforem (obsah značky, lifestyle, příslušenství) a jak to rámují |
| Recenze a hodnocení | Recenze u prodejců a na platformách menu, recenze v obchodech s aplikacemi | Trakce produktu podle prodejního místa a trhu |

## Pohled zevnitř

- **Nakupuj jen tehdy, když je uživatel ve věku, kdy je nákup legální, nachází se tam, kde je produkt legální, a nákup schválí.** Nikdy neuváděj nepravdivý věk nebo polohu, abys prošel bránou.
- Pro účely rozboru nekupuj zbraně, střelivo, nikotin ani konopí, pokud by je uživatel nekoupil tak jako tak a nemůže je legálně koupit. Veřejné stránky, menu a vyhledávače obvykle ukážou dost.
- Přihlas se k e-mailu, SMS a věrnostním programům pod skutečnou identitou uživatele, abys zaznamenal frekvenci a nabídky.
- Pořiď snímky obrazovky věkové brány, kroku ověření a omezení v pokladně podle státu.

## Pravidla, která omezují kopírování

- **Alkohol:** TTB reguluje etiketování (etikety potřebují schválenou COLA) a obsah reklamy podle 27 CFR části 4, 5 a 7. Samoregulační kodexy oborových sdružení pro lihoviny, pivo a víno vyžadují, aby reklamy běžely jen tam, kde stanovený podíl publika, podle kodexu nad 70 %, dosáhl zákonného věku pro pití alkoholu. Přímé zasílání je povoleno u vína ve většině států a u lihovin jen v několika a státní pravidla se liší.
- **Konopí:** konopí pro rekreační užití je na federální úrovni stále kontrolovanou látkou Schedule I. Nařízení z dubna 2026 přesunulo léčiva z marihuany schválená FDA a státem licencovanou léčebnou marihuanu do Schedule III, širší přeřazení bylo stále v posuzování a nařízení čelilo soudním napadením. Licencování a reklamu upravuje státní právo, často s pravidly pro věk publika a obsah. Nezasílej přes hranice států.
- **Hemp a CBD:** federální zákon z listopadu 2025 nově definuje hemp a od 12. listopadu 2026 zakazuje většinu omamných produktů s THC odvozeným z hempu (více než 0,4 mg celkového THC na balení). FDA navíc omezuje zdravotní tvrzení a CBD v potravinách.
- **Tabák a vapování:** FDA vyžaduje autorizaci tabákových výrobků před uvedením na trh, včetně e-cigaret, a varování o návykovosti nikotinu na dotčených výrobcích a v jejich reklamách. PACT Act, rozšířený v roce 2020 na e-cigarety, vyžaduje registraci prodejců a ověření věku při doručení a zakazuje zasílat vapy přes USPS. Mnoho států zakazuje ochucené produkty.
- **Zbraně:** online prodej zbraní musí proběhnout přes licencovaného dealera (FFL). Pravidla pro střelivo a příslušenství se liší podle státu. Google a Meta zakazují reklamy na zbraně a střelivo a omezují mnoho druhů příslušenství.
- **Platformy a SMS:** pravidla Googlu a Mety se často mění a liší se podle země. U SMS je věková brána minimum, ne propustka: operátoři omezují obsah týkající se alkoholu, zbraní a tabáku a poskytovatelé zpráv jako Twilio některé kategorie (mimo jiné konopí a CBD) zakazují bez ohledu na věkovou bránu, s pravidly lišícími se podle typu čísla. Než navrhneš postup přes SMS, ověř aktuální pravidla poskytovatele pro zakázaný obsah.
- **Influenceři:** tvůrci musí podle pravidel FTC označovat placené příspěvky a kodexy pro alkohol a konopí přidávají pravidla pro věk publika.
- **V ČR/EU:** reklamu na alkohol omezuje zákon č. 40/1995 Sb., o regulaci reklamy (nesmí cílit na osoby mladší 18 let, spojovat alkohol s řízením, sportovním výkonem nebo společenským úspěchem atd.) a samoregulační Kodex reklamy RPR. Reklama na tabákové výrobky a elektronické cigarety je v EU téměř úplně zakázána (směrnice o tabákových výrobcích a zákon o regulaci reklamy). Prodej alkoholu a tabáku osobám mladším 18 let je zakázán, včetně online prodeje — ověření věku musí být skutečné. Status konopí a CBD se v ČR mění; před jakoukoli kampaní ověř aktuální právní stav. Zbraně a střelivo upravuje zákon o zbraních a střelivu. Obchodní sdělení e-mailem a SMS se řídí zákonem č. 480/2004 Sb.
- Zákony se tu rychle mění. Než převezmeš jakýkoli kanál, tvrzení nebo praxi zasílání, konzultuj s právníkem.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| E-mailový program s věkovou bránou a důvodem se přihlásit, plus SMS jen tam, kde poskytovatel kategorii povoluje | **emails**, **sms** |
| Přítomnost v maloobchodě a menu s vyhledávačem prodejen a podporou prodejců | **co-marketing**, **sales-enablement** |
| Členský klub nebo věrnostní program | **referrals**, **offers** |
| Playbooky pro spuštění ve státech s oslovením prodejců a médií | **launch**, **public-relations** |
| Vzdělávací obsah, který se umisťuje bez zdravotních tvrzení | **content-strategy**, **seo-audit** |
| Akce, degustace a pop-upy | **events** |
| Programy s tvůrci a ambasadory v souladu s pravidly | **influencer-marketing** |

## Metriky, na které se ptát

- **Prodejní místa a menu:** maloobchodní místa nebo menu dispenzářů, která produkt nabízejí
- **Depletions:** u alkoholu to, co distributoři prodají prodejcům. Leží mezi dodávkami výrobce distributorům a prodeji prodejců spotřebitelům, takže nejde o spotřebitelskou poptávku
- **Rychlost prodeje (velocity):** prodané kusy na prodejní místo za týden
- **Spuštěné trhy:** otevřené státy nebo země a doba potřebná ke spuštění nového
- **Velikost a růst vlastního seznamu:** odběratelé e-mailu a SMS s ověřeným věkem
- **Udržení v klubu nebo věrnostním programu:** členové stále aktivní po stanovené době
- **Míra opakovaných nákupů** podle kanálu
