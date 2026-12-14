# Govtech a veřejný sektor: balíček pro rozbor

Tento balíček načti u firem, které prodávají státním úřadům, školám a dalším veřejným zadavatelům: software, služby a vybavení. Veřejní zadavatelé zveřejňují, co kupují, od koho a za kolik, takže rozbor může sledovat zadané zakázky místo hádání. Cykly jsou dlouhé, každý krok formují pravidla zadávání a jedna společná rámcová smlouva může otevřít tisíce zadavatelů.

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

- „Veřejná správa“, „Veřejný sektor“, „Státy a samosprávy“, „Základní a střední školy“ nebo „Vysoké školy“ v hlavní navigaci, často se samostatným webem nebo subdoménou
- Stránky nákupních nástrojů: čísla GSA schedule, názvy společných rámcových smluv a stránky „Jak u nás nakoupit“ pro úřady
- Odznaky compliance: FedRAMP, GovRAMP (dříve StateRAMP), CJIS, SOC 2, stránky Section 508 a VPAT
- Zákaznické stránky se seznamy měst, okresů, úřadů nebo školních obvodů
- Stránky akcí pro konference veřejného sektoru a webináře pro úředníky
- `teardown.mjs detect <domain>` označí jazyk veřejného sektoru, nákupní nástroje a odznaky compliance

## Co tu pohání růst

- **Nákupní nástroje jsou distribuce.** GSA schedule, celostátní smlouva nebo smlouva společného nákupu umožní zadavatelům přeskočit celé výběrové řízení. Získání takového nástroje často vysvětlí skok v růstu.
- **Uchytit se v jednom úřadu, rozšiřovat přes doporučení kolegů.** Úředníci věří jiným úředníkům. Případové studie, reference a vystoupení zákazníků na konferencích mají větší váhu než reklamy.
- **Compliance hlídá vstup na trh.** Status FedRAMP, GovRAMP a CJIS rozhoduje, kteří zadavatelé vůbec mohou cloudový produkt zvažovat.
- **Načasování určují rozpočtové kalendáře.** Fiskální roky, schvalování rozpočtů, grantové cykly a federální utrácení na konci roku formují, kdy se obchody uzavírají.
- **Mnoho nákupů financují granty.** Federální programy, které financují místní zadavatele, vytvářejí vlny poptávky a dodavatelé, kteří zadavatelům pomohou grant získat, získají i zakázku. V ČR tuto roli hrají hlavně evropské fondy a národní dotační programy.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Federální zakázky | USAspending.gov (hlavní zakázky a subdodávky) | Zakázky a granty podle úřadu, částky a data. Každá zakázka je tah v moves.csv |
| Federální příležitosti a registrace | SAM.gov (příležitosti a registrace subjektů) | Řízení, pro která jsou způsobilí, a kdy se zaregistrovali |
| ★ GSA schedule | GSA eLibrary a GSA Advantage | Zda mají smlouvu Multiple Award Schedule, datum jejího začátku a uvedené ceny |
| ★ Smlouvy společného nákupu | Seznamy dodavatelů organizací pro společný nákup (např. Sourcewell, OMNIA Partners, NASPO ValuePoint, TIPS, BuyBoard) | Které nástroje mají a kdy je získali |
| ★ Programy a zápisy z jednání | Systémy programů městských zastupitelstev, krajských rad a školských rad (Legistar, Granicus, BoardDocs a podobné), prohledané podle názvu dodavatele | Schválení smluv s částkami a daty a podkladové zprávy, které vysvětlují, proč byli vybráni |
| Státní a místní výdaje | Státní portály transparentnosti výdajů; státní a místní portály zakázek | Platby a zakázky pod federální úrovní |
| Cloudové autorizace | FedRAMP Marketplace a seznam autorizovaných produktů GovRAMP | Stav autorizace a data, která otevírají nové zadavatele |
| Data o školských zadavatelích | Data o financování E-Rate od USAC; veřejné registry dohod o ochraně dat studentů | Které školní obvody od nich nakupují a kdy byly dohody podepsány |
| Lobbing | Podání podle Lobbying Disclosure Act (federální) a státní registry lobbingu | Zda utrácejí za vztahy se státní správou a na jaká témata |
| Přítomnost na konferencích | Seznamy vystavovatelů a řečníků asociací úředníků (města, okresy, státní CIO, vzdělávací technologie) | Do kterých komunit zadavatelů investují |
| Stránky o grantovém financování | Jejich stránky „financování“ nebo „granty“ | Které federální programy pomáhají zadavatelům využít |
| Loga zákazníků v čase | Wayback stránky se zákazníky | Expanze z místní na státní a federální úroveň, s datem |

V ČR hledej zakázky ve Věstníku veřejných zakázek a v Národním elektronickém nástroji (NEN) a na profilech zadavatelů, smlouvy nad 50 000 Kč v Registru smluv a souhrny dodavatelů na Hlídači státu. Usnesení zastupitelstev a rad bývají zveřejněná na webech obcí a krajů.

## Pohled zevnitř

- **Nikdy nepodávej falešnou nabídku ani odpověď.** Nabídky se stávají veřejnými záznamy a hodnotitelům plýtvají časem.
- Žádosti o informace (v ČR podle zákona č. 106/1999 Sb.) jsou legitimní, ale používej skutečnou identitu uživatele, žádej jen o to, co potřebuješ, a počítej s tím, že úřadu to bude chvíli trvat. Nabídky a hodnocení si lze často vyžádat po zadání zakázky.
- Účastni se veřejných webinářů a ukázek pod skutečnou identitou uživatele.
- **Respektuj období klidu.** Mnoho zadávacích řízení zakazuje dodavatelům kontaktovat úředníky ohledně probíhajícího řízení mimo určenou kontaktní osobu. Nekontaktuj úředníky kvůli dotazům na konkurenta.
- Na portálech zakázek se registruj jen jako skutečná firma uživatele.

## Pravidla, která omezují kopírování

- **Dary a etická pravidla:** federální a státní etická pravidla omezují dary, jídla a cesty pro úředníky. Taktiky s akcemi a pohostinností z jiných odvětví se nedají převzít.
- **Integrita zadávání:** kontaktování hodnotitelů během řízení nebo použití nabídkových informací konkurence získaných nepatřičně může dodavatele vyřadit a porušit zákon. V ČR zadávání upravuje zákon č. 134/2016 Sb. o zadávání veřejných zakázek.
- **Doporučení:** úřady obecně dodavatele nedoporučují a mnoho smluv omezuje použití názvu nebo znaku úřadu v marketingu. Pro případové studie a loga si opatři písemné svolení.
- **Přístupnost:** Section 508 a u státních a místních samospráv pravidla přístupnosti webu podle ADA Title II formují, co mohou zadavatelé přijmout. V ČR a EU platí zákon o přístupnosti internetových stránek a mobilních aplikací a požadavky normy EN 301 549.
- **Zákony o lobbingu a pay-to-play:** na některé dodavatele se vztahují registrační pravidla a limity příspěvků na kampaně. V ČR platí od roku 2025 zákon o lobbování s registrem lobbistů.
- Než převezmeš taktiku vztahů se státní správou nebo akcí, poraď se s právníkem.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Získat smlouvu společného nákupu nebo celostátní smlouvu a pak nástroj propagovat všem oprávněným zadavatelům | **sales-enablement**, **prospecting** |
| Případové studie zákazníků vyprávěné úředníky, se svolením | **sales-enablement**, **public-relations** |
| Stránky podle typu úřadu, státu a případu užití | **programmatic-seo** |
| Webináře a panely kolegů pro úředníky | **events** |
| Průvodci grantovým financováním, kteří pomohou zadavatelům zaplatit | **lead-magnets**, **content-strategy** |
| Seznamy účtů sestavené z končících smluv v zápisech z jednání a datech o výdajích | **prospecting**, **cold-email** |
| Stránka „Jak u nás nakoupit“ pro každý nákupní nástroj | **cro**, **copywriting** |

## Metriky, na které se ptát

- **Pokrytí nákupními nástroji:** zadavatelé, kteří mohou nakoupit bez nového řízení
- **Úspěšnost** ve formálních řízeních a počet podaných nabídek za čtvrtletí
- **Délka prodejního cyklu** od prvního kontaktu po schválení radou
- **Expanze:** růst tržeb u stávajících úřadů
- **Míra obnovení** na konci trvání smlouvy
- **Pipeline podle zdroje financování:** běžný rozpočet vs granty
