# Vzdělávání: balíček pro rozbor

Tento balíček načti u edtech produktů, online kurzů a kohortových programů, bootcampů a vysokých a dalších škol. Vzdělávání je promyšlený nákup s vysokou mírou obav, dlouhými cykly, sezónními nábory a přísnými pravidly pro tvrzení o výsledcích, takže funnel vede přes informační setkání, poradce, financování a důkazy výsledků.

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

- Hlavní výzvy k akci jako „Přihlásit se“, „Vyžádat informace“, „Rezervovat informační setkání“ nebo „Další běh začíná“.
- Stránky programů s daty zahájení, školným a financováním; sylabus nebo osnovy ke stažení za formulářem.
- CRM pro přijímací řízení a nástroje pro přihlášky ve zdrojovém kódu stránky nebo na subdoménách (`apply.`, `admissions.`, `learn.`, `courses.`), viditelné přes `teardown.mjs stack` a `teardown.mjs subdomains`.
- Kurzové platformy za stránkami kurzů (Teachable, Thinkific, Kajabi, Podia, Maven), viditelné ve skriptech stránky nebo jako surové CNAME cíle na subdoménách jako `learn.` a `academy.` v `teardown.mjs dns`.
- U škol a univerzit: domény `.edu`, prohlášení o akreditaci a stránky s výsledky absolventů nebo informacemi pro spotřebitele.
- `teardown.mjs detect <domain>` je společně označí jako vzdělávání.

## Co tu pohání růst

- **Nábory jsou sezónní.** Zápisy prudce rostou před každým začátkem běhu nebo semestru, takže křivka návštěvnosti má pilovitý tvar. Porovnávej nábor s náborem, ne měsíc s měsícem.
- **Konverzním krokem je informační setkání.** Webináře, dny otevřených dveří a hovory s poradci posouvají většinu uchazečů. Spočítej, jak často je pořádají a co na konci nabízejí.
- **Financování odemyká cenu.** Splátkové kalendáře, půjčky, smlouvy o podílu na příjmu (ISA), příspěvky zaměstnavatelů a stipendia se s růstem často kryjí víc než reklamy. V ČR je silným tahounem i rekvalifikace hrazená Úřadem práce (program Jsem v kurzu).
- **Výsledky jsou produkt.** Zprávy o uplatnění, tvrzení o platech a příběhy studentů nesou marketing a jsou přísně regulované.
- **Partnerství přinášejí poptávku.** Partnerství se zaměstnavateli, univerzitami a platformami (tržiště kurzů, programy pro pracovní sílu) mohou dodat celé běhy.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Data zahájení běhů v čase | Záznamy stránek programů a kalendářů ve Wayback Machine, čtené ručně (`history` sleduje jen ceny) | Jak často spouštějí běhy a jak tempo rostlo; každý nový nábor se stává tahem v moves.csv |
| Historie školného a financování | `teardown.mjs history <tuition page url>` a záznamy stránek financování ve Wayback Machine | Změny cen a kdy se objevily splátky, ISA nebo partneři pro půjčky |
| ★ Zprávy o výsledcích | Zveřejněné zprávy o uplatnění nebo výsledcích a jejich archivované verze | Co tvrdí, jak to měří a zda se metodika změnila |
| Frekvence informačních setkání a webinářů | Stránky akcí, registrační stránky a jejich archivy | Jak často pořádají hlavní konverzní událost |
| Kampaně se stipendii a slevami | Archivované bannery domovské stránky přes `teardown.mjs hero` a stránky stipendií | Akce s termínem navázané na každý nábor |
| Nové programy a specializace | `teardown.mjs sitemap-growth <domain>` pro nové cesty programů | Kdy expandovali do nových oborů; první výskyt se stává tahem |
| Partneři z řad zaměstnavatelů a univerzit | Partnerské stránky a tiskové zprávy, s daty | Náborové kanály tažené partnerstvími |
| Přítomnost na tržištích kurzů | Jejich výpisy na tržištích kurzů a vzdělávacích platformách | Zda jim studenty přivádějí tržiště třetích stran |
| Placené reklamy | `teardown.mjs sc-ads` a knihovny reklam, filtrované podle termínů náborů | Sezónní vzorec výdajů a kterými výsledky začínají |
| ★ Recenze studentů a komunita | Recenzní weby kurzů a bootcampů, vlákna na Redditu, skupiny absolventů | Skutečné výsledky, stížnosti a co pohání doporučení |
| Obsah zdarma a lead magnety | Kurzy zdarma, minikurzy, výzvy a sylaby ke stažení | Vrchol náborového funnelu |
| U vysokých škol: veřejná data | Federální data jako College Scorecard a IPEDS v USA | Počty studentů, náklady a dokončení v průběhu let, jako skutečná čísla |
| ★ Státní zveřejnění u soukromých škol | Podání u státních regulátorů, např. kalifornské School Performance Fact Sheets a výroční zprávy škol schválených Bureau for Private Postsecondary Education | Míra dokončení a uplatnění podle definic regulátora, pro ověření marketingových tvrzení |

## Pohled zevnitř

- **Vyžádej si informace a zúčastni se informačního setkání** se souhlasem a pod skutečným jménem uživatele. Zaznamenej e-mailovou a SMS sekvenci po dnech, jak rychle se ozve poradce, jaké otázky klade a nabídku na konci setkání.
- **Začni přihlášku** jen se souhlasem uživatele a skonči před odesláním. Zaznamenej kroky, esej nebo test a případný poplatek za přihlášku.
- **Kurzy zdarma nebo trialy:** absolvuj je a zaznamenej upsellovou cestu k placenému programu.
- **Mantinely:** nerezervuj hovory s poradci, kterých se nezúčastníš, a neposílej přihlášky pod falešnou identitou; týmy přijímacího řízení i malí tvůrci kurzů tím ztrácejí skutečný čas.

## Pravidla, která omezují kopírování

- **Tvrzení o výsledcích a výdělcích:** FTC dohlíží na tvrzení o uplatnění a platech a v roce 2021 poslala ziskovým školám notice of penalty offenses k tvrzením o výdělcích a pracovních místech, takže porušení lze pokutovat. Mnoho států reguluje soukromé pomaturitní školy a bootcampy včetně toho, co smějí inzerovat (jedním z regulátorů je kalifornský Bureau for Private Postsecondary Education).
- **Akreditace:** akreditaci smějí uvádět jen akreditované instituce a některé pojmy („titul“, „univerzita“) jsou v mnoha jurisdikcích chráněné. V ČR jsou chráněné tituly a označení „vysoká škola“ podle zákona o vysokých školách a rekvalifikační kurzy potřebují akreditaci MŠMT.
- **Financování:** půjčky a smlouvy o podílu na příjmu spadají pod pravidla pro úvěry. Souhlasné rozhodnutí CFPB z roku 2021 považovalo ISA za soukromé studentské půjčky, což přináší povinnost zveřejnění. Před kopírováním nabídky financování se poraď s právníkem. V ČR splátky pro spotřebitele spadají pod zákon o spotřebitelském úvěru.
- **Soukromí studentů:** FERPA (USA) a podobné zákony (v EU GDPR) chrání studijní záznamy; reference vyžadují souhlas.
- **Pravidla náboru:** školy, které čerpají federální studentskou podporu (Title IV), nesmějí platit náborářům za každého zapsaného, což formuje jejich obchodní tým i dohody s dodavateli leadů.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Pravidelné informační setkání nebo živý workshop jako hlavní konverzní krok | **events** |
| Minikurz nebo výzva zdarma, které vedou k placenému programu | **lead-magnets** |
| Launch navázaný na nábor, s termínem a stipendiem | **launch**, **offers** |
| Stránka s výsledky s jasnou a poctivou metodikou | **copywriting**, **product-marketing** |
| Stránky programů pro každou profesi nebo dovednost, postavené na skutečných osnovách | **programmatic-seo** |
| Follow-up sekvence poradce přes e-mail a SMS | **emails**, **sms** |
| Doporučovací program pro absolventy | **referrals** |

## Metriky, na které se ptát

- **Poměr leadů k uchazečům:** poptávky, které vedou k zahájení přihlášky.
- **Poměr uchazečů k zapsaným:** přihlášky, ze kterých se stanou placené zápisy.
- **Účast a konverze informačních setkání:** registrovaní, kteří přijdou, a účastníci, kteří se přihlásí.
- **Náklady na zápis:** marketingové výdaje na zapsaného studenta.
- **Míra dokončení:** zapsaní studenti, kteří program dokončí.
- **Míra výsledků:** absolventi, kteří dosáhnou slíbeného výsledku, podle zveřejněné metodiky.
- **Zaplněnost běhu:** obsazená místa na nábor.
