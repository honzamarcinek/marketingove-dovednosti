# Výroba a průmysl: balíček pro rozbor

Tento balíček načti u výrobců, průmyslových B2B dodavatelů, výrobců komponent a distributorů. Růst tu vede přes inženýry a nákupčí, kteří díly specifikují, přes distributory a dealery a přes dlouhé prodejní cykly, takže důkazy leží spíš v katalozích, obchodních záznamech a u obchodních partnerů než v reklamách.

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

- Produktové katalogy s čísly dílů, technickými a katalogovými listy a CAD soubory ke stažení (STEP, DWG)
- Stránky „Poptat cenu“, „Najít distributora“, „Kde koupit“ a „Staňte se dealerem“
- Certifikace v patičce nebo na stránce o firmě: ISO 9001, AS9100, registrace ITAR, UL listing
- Oborové stránky (letectví, potravinářství, automotive, zdravotnictví) a stránky aplikací
- CAD a katalogové platformy (CADENAS PARTcommunity, TraceParts, výpisy na Thomasnet) odkazované z webu
- `teardown.mjs detect <domain>` označí vzorce katalogu, RFQ a vyhledávače distributorů

## Co tu pohání růst

- **Kdo je specifikován, vyhrává objednávku.** Inženýr, který zapíše číslo dílu do návrhu, vytvoří roky objednávek. CAD soubory, technické listy a konfigurátory existují proto, aby tento moment vyhrály.
- **Velkou část objemu nesou distributoři a dealeři.** Přidání distributora, teritoria nebo dealerského programu často vysvětlí růst lépe než marketing.
- **Veletrhy stále přinášejí pipeline.** Velikost stánku, výběr veletrhu a uvedení produktů načasovaná na veletrh jsou datované, viditelné tahy. V ČR např. MSV Brno, v regionu Hannover Messe.
- **Vyhledávací záměr je úzký a technický.** Čísla dílů, materiály a specifikace nesou vysoký záměr. Většinu organického provozu často přinášejí rodiny stránek podle produktu, materiálu nebo aplikace.
- **Růst omezuje kapacita.** Nové závody, linky a akvizice ukazují, kde se očekává poptávka.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Dovozní záznamy do USA | Databáze nákladních listů jako ImportYeti (zdarma) nebo Panjiva (placená) | Námořní zásilky do USA v čase, jejich zahraniční dodavatelé a u některých firem i odběratelé. Letecká přeprava, domácí nákup a odesílatelé žádající o důvěrnost se nezobrazí. Změny objemu jsou tahy v moves.csv |
| ★ Vyhledávač distributorů a dealerů v čase | Záznamy stránky vyhledávače ve Wayback; spočítej položky v každém záznamu | Kdy kanál rostl a ve kterých regionech |
| ★ Stahování CAD a technických listů | Produktové stránky, CAD platformy, zamčení stahování za formulář | Zda inženýry zachytávají jako leady a jak |
| Katalog a rodiny stránek | `teardown.mjs site` a `teardown.mjs sitemap-growth` | Spouštění stránek produktů, materiálů a aplikací po měsících |
| Přítomnost na veletrzích | Seznamy vystavovatelů na webech veletrhů, jejich stránka akcí | Které veletrhy, jak často a uvedení načasovaná na ně |
| Výpisy v průmyslových adresářích | Thomasnet, GlobalSpec, adresáře oborových asociací | Placené umístění a kategorie, ve kterých soutěží |
| ★ Přítomnost v katalozích distributorů | Jejich čísla dílů u velkých katalogových distributorů v kategorii (Grainger, McMaster-Carr, MSC pro MRO; Digi-Key, Mouser, Arrow pro elektroniku) | Kteří distributoři je mají skladem, kdy se výpisy objevily a kolik SKU kdo nese |
| ★ Státní zakázky | USAspending.gov pro udělené zakázky; SAM.gov pro registrace a otevřené příležitosti (v ČR Věstník veřejných zakázek, v EU TED) | Udělené federální zakázky s daty, částkami a zadávající institucí |
| ★ Patenty | Google Patents a USPTO (v ČR ÚPV, v EU Espacenet) | Směr vývoje produktů, datovaný podáním |
| Přidané certifikace | Wayback stránky kvality nebo certifikací | Nově otevřené trhy (letectví, zdravotnictví, obrana) |
| Pracovní inzeráty pro závody a teritoria | Kariérní stránka a pracovní portály | Nové závody, linky, obchodní teritoria a manažeři kanálů |
| Pokrytí v oborovém tisku | Oborové časopisy a jejich sponzorovaný obsah | Placené obsahové programy a PR k uvedení produktů |
| Akvizice a nové provozy | Tiskové zprávy, místní zprávy, oznámení státních agentur pro hospodářský rozvoj (v ČR CzechInvest) | Rozšiřování kapacity a trhů, s daty |

## Pohled zevnitř

- **Žádné falešné RFQ.** Poptávka stojí obchodní tým skutečné hodiny. Odešli ji jen tehdy, když uživatel díl opravdu potřebuje.
- Se souhlasem stáhni zamčený CAD soubor nebo technický list pod skutečnou identitou uživatele a zaznamenej follow-up: kdo volá, jak rychle a co posílají.
- Pořiď snímky obrazovky produktových konfigurátorů a toho, jak zachycují lead.
- Na stránky distributorských nebo dealerských programů se registruj jen kvůli přečtení veřejných podmínek. Nehlas se jako falešný dealer.

## Pravidla, která omezují kopírování

- **Exportní kontroly:** ITAR a EAR omezují, jaká technická data lze zveřejnit nebo poslat do zahraničí. U kontrolovaných položek nekopíruj postup se stahováním CAD. Konzultuj s právníkem. V EU obdobně nařízení o zboží dvojího užití (2021/821).
- **Tvrzení o produktech:** tvrzení o bezpečnosti, výkonu a certifikaci potřebují důkazy. UL, CE a další značky mají pravidla použití. Tvrzení „Made in USA“ spadají pod pravidlo FTC Made in USA Labeling Rule, které vyžaduje, aby byl v USA vyroben celý nebo prakticky celý produkt. Obdobně tvrzení „vyrobeno v ČR“ musí být pravdivé, jinak jde o klamavou obchodní praktiku.
- **Distributorské smlouvy** mohou omezovat přímý online prodej nebo ceny, takže konkurentova taktika přímého prodeje kupujícím může porušit podmínky kanálu uživatele.
- **Státní zakázky:** úřady dodavatele nedoporučují a mnoho smluv má doložky o publicitě, které omezují jmenování úřadu nebo použití jeho loga. Než převezmeš tvrzení typu „důvěřuje nám US Air Force“, přečti si doložku.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Rodiny stránek produktů, materiálů a aplikací pro technická vyhledávání | **programmatic-seo** |
| Zamčené stahování CAD a technických listů s rychlým follow-upem od obchodu | **lead-magnets**, **revops** |
| Distributorský a dealerský program s co-marketingovou podporou | **co-marketing** |
| Uvedení na veletrhu s oslovením před veletrhem a follow-upem po něm | **events**, **cold-email** |
| Výpisy v adresářích a katalogových platformách | **directory-submissions** |
| Account-based oslovení inženýrských a nákupních týmů | **prospecting**, **ads** |
| Případové studie aplikací podle oboru | **sales-enablement**, **content-strategy** |

Poznámka k ČR: cold e-mail na firemní adresy je obchodní sdělení podle zákona č. 480/2004 Sb. a GDPR — oslovení před veletrhem stav na oprávněném zájmu s jasnou možností odhlášení, nebo na souhlasu.

## Metriky, na které se ptát

- **Poptávky (RFQ)** a míra převodu poptávky na objednávku
- **Výhry ve specifikaci (spec-in):** návrhy, které díl uvádějí
- **Stažení CAD** a míra převodu stažení na příležitost
- **Prodej distributorů koncovým zákazníkům (sell-through):** co distributoři prodají, ne co mají skladem
- **Délka prodejního cyklu** a míra výher podle oboru
- **Tržby na distributora** a počet aktivních distributorů
