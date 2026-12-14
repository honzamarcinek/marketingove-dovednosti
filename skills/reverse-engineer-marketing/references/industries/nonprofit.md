# Neziskové organizace: balíček pro rozbor

Tento balíček načti u charit, advokačních skupin, nadací a členských neziskovek. Neziskovky rostou díky dárcům, ne zákazníkům, a americké neziskovky každý rok zveřejňují své finance, takže rozbor může postavit fundraisingové tahy vedle skutečných příjmů.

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

- Stránky „Darovat“, „Darovat měsíčně“, „Uspořádat sbírku“ a „Jak pomoci“, často na subdoméně `donate.` nebo `give.`
- Dárcovské platformy na stránce pro dary (Classy, Givebutter, Donorbox, Blackbaud, Fundraise Up, Bloomerang, Funraise, Every.org; v ČR typicky Darujme.cz, Donio nebo Givt). `teardown.mjs stack` označí Classy, Givebutter, Donorbox a Fundraise Up; ostatní hledej na stránce pro dary a její subdoméně
- Řádek 501(c)(3) nebo EIN v patičce a formulace o daňové odečitatelnosti (v ČR IČO a informace o potvrzení o daru pro odečet ze základu daně)
- Stránky peer-to-peer fundraisingu (`/fundraise`, osobní stránky v rámci kampaně)
- `teardown.mjs detect <domain>` označí tyto dárcovské platformy a neziskový jazyk

## Co tu pohání růst

- **Základem jsou pravidelní dárci.** Pravidelné dárcovství je stabilnější a hodnotnější než jednorázové dary, takže záleží na výzvě k měsíčnímu daru a jejím umístění.
- **Skoky vytvářejí kampaňové momenty.** Giving Tuesday, konec roku, katastrofy, kampaně s navýšením darů (matching) a výročí přinášejí většinu jednorázových příjmů. V ČR k tomu patří i Tříkrálová sbírka a vánoční období.
- **Peer-to-peer mění podporovatele ve fundraisery.** Akce, výzvy a narozeninové sbírky zasáhnou sítě, na které organizace přímo nedosáhne.
- **Mnoha rozpočtům dominují velké dary a granty.** Viditelný marketing může tvořit malý podíl příjmů. Než připíšeš zásluhu marketingu, přečti si finance.
- **Bezplatné reklamní kredity mění počty.** Google Ad Grants dává způsobilým neziskovkám až 10 000 USD měsíčně na reklamy ve vyhledávání, s podmínkami (mimo jiné míra prokliku za celý účet alespoň 5 %).

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Příjmy z formuláře IRS 990 podle let | ProPublica Nonprofit Explorer a IRS Tax Exempt Organization Search (v ČR výroční zprávy a účetní závěrky ve veřejném rejstříku na justice.cz) | Dary, příjmy z programů, náklady na fundraising a platy podle let: skutečná čísla, ne odhady. Malé organizace podávají 990-EZ nebo 990-N s menším detailem a soukromé nadace 990-PF. Podání se za fiskálním rokem zpožďují o měsíce |
| ★ Mix příjmů | Formulář 990 část VIII (výkaz příjmů), Schedule A (veřejná podpora) a výroční zprávy | Kolik přichází z darů, státních grantů, akcí a programových služeb. Jména dárců ve Schedule B nejsou u většiny charit veřejná |
| ★ Placení fundraiseři a výsledky akcí | Formulář 990 Schedule G | Profesionální fundraisingové firmy, kterým platí, a kolik která akce vynesla hrubě a čistě |
| ★ Kalendář kampaní | Záznamy homepage a stránky pro dary ve Wayback; `teardown.mjs hero <domain>` | Giving Tuesday, konec roku a matching kampaně, s daty. Každá se stává tahem v moves.csv |
| Stránka pro dary a výchozí částky | `teardown.mjs history <url>` na stránce pro dary | Změny navrhovaných částek, výchozího měsíčního daru a výzvy |
| Změny dárcovské platformy | `teardown.mjs stack <domain>` | Kdy změnili platformu, což často mění konverzi |
| Peer-to-peer programy | Fundraisingové stránky, stránky akcí, weby výzev | Kampaně vedené podporovateli a jejich dosah |
| Nástroje pro navýšení darů zaměstnavatelem | Widgety pro matching zaměstnavatelů (Double the Donation a podobné) | Zda zachytávají firemní navýšení |
| Možnosti darů přes DAF a v akciích | Tlačítka „Darujte ze svého DAF“ (např. DAFpay), stránky pro dary v akciích a kryptoměnách | Zda online usilují o větší, plánované dary |
| Úhrada poplatků a dary na počest | Dárcovský formulář | Zda žádají dárce o úhradu poplatků a nabízejí dary na počest nebo na památku |
| Využití Google Ad Grants | Reklamy ve vyhledávání na výrazy související s jejich tématem | Zda používají bezplatné reklamy ve vyhledávání a na jaká témata |
| E-mailové a SMS výzvy | Přihlas se k odběru pod skutečnou identitou uživatele; zaznamenávej výzvy | Frekvence výzev, předměty e-mailů a rámování naléhavosti |
| Hodnocení charit | Profily na Charity Navigator, Candid (GuideStar) (v ČR značka spolehlivosti od Asociace veřejně prospěšných organizací) | Signály důvěry, které dárci vidí, a změny hodnocení |
| Firemní partneři | Partnerské stránky a kampaně cause marketingu | Zdroje příjmů ze sponzorství a cause marketingu |
| Nábor | Kariérní stránky | Obsazení fundraisingu, digitální role, specialisté na velké dary |

## Pohled zevnitř

- Dar poskytni jen s výslovným souhlasem uživatele a v rámci jeho rozpočtu, pod jeho skutečnou identitou. Pak zaznamenej děkovnou sekvenci, potvrzení o daru a další výzvu.
- Přihlas se k odběru e-mailů a SMS, abys zaznamenal frekvenci výzev, zejména kolem konce roku a Giving Tuesday.
- Peer-to-peer fundraisingovou stránku zakládej jen tehdy, když uživatel bude opravdu sbírat. Nezakládej falešné kampaně.

## Pravidla, která omezují kopírování

- **Registrace pro získávání darů:** mnoho států USA vyžaduje registraci, než organizace požádá jejich obyvatele o dary. Před spuštěním celostátní kampaně konzultuj s právníkem. V ČR: veřejné sbírky upravuje zákon č. 117/2001 Sb. o veřejných sbírkách (oznámení krajskému úřadu); běžné online výzvy k darům na vlastní účet organizace obvykle nejsou veřejnou sbírkou, ale ověř si to.
- **Pravidla IRS** upravují potvrzení o daru, informování o protiplnění (quid pro quo) a limity politické činnosti pro organizace 501(c)(3).
- **Pravidla Google Ad Grants** stanoví způsobilost (vyloučeny jsou státní subjekty, nemocnice a školy), strukturu účtu a požadavky na kvalitu. Převzetí struktury placeného vyhledávání do Grants účtu je může porušit.
- **Zákony o cause marketingu:** některé státy regulují komerční co-ventures, kde firma propaguje, že nákup pomáhá charitě.
- **Pravidla souhlasu pro e-mail a SMS** (CAN-SPAM, TCPA) platí i pro neziskovky. V ČR/EU: GDPR a zákon č. 480/2004 Sb. — fundraisingové e-maily a SMS posílej dárcům se souhlasem nebo na základě předchozího daru, vždy s možností odhlášení.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Výzva k měsíčnímu daru jako výchozí volba na stránce pro dary | **cro**, **offers** |
| Kampaňová sekvence na konec roku a Giving Tuesday | **emails**, **launch** |
| Peer-to-peer fundraising pro akce a narozeniny | **referrals**, **events** |
| Matching kampaně s termínem | **offers** |
| Obsah, který se umisťuje na vyhledávání k tématu a problému | **content-strategy**, **seo-audit** |
| Děkovné a udržovací sekvence pro dárce | **emails**, **churn-prevention** |

## Metriky, na které se ptát

- **Míra udržení dárců:** podíl loňských dárců, kteří darovali znovu
- **Pravidelní dárci** a měsíční opakované příjmy
- **Průměrný dar** a počet darů na dárce
- **Konverzní poměr stránky pro dary**
- **Náklady na získání koruny:** náklady na fundraising dělené dary
- **Dosah peer-to-peer:** dárci na jednoho fundraisera
