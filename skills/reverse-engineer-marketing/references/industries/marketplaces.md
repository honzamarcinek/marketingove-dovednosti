# Tržiště (marketplaces): balíček pro rozbor

Tento balíček načti u dvou- nebo vícestranných tržišť a gig platforem. Tržiště má dva funnely, které se navzájem živí, takže otázka nikdy nezní jen „jak získali uživatele“, ale „kterou stranu koupili jako první, kde, a jak udrželi obě strany v rovnováze“.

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

- Dvě registrační cesty na homepage: „Najít profesionála“ a „Staňte se profesionálem“, „Rezervovat“ a „Nabídněte svůj prostor“, „Najmout“ a „Vydělávat“.
- Samostatná navigace nebo subdomény pro stranu nabídky (`pros.`, `hosts.`, `partners.`, `sellers.`, `drivers.`). `teardown.mjs subdomains <domain>` datuje, kdy každá strana dostala vlastní web.
- Rodiny URL podle nabídky, města nebo kategorie (`/s/austin`, `/plumbers/denver`, `/listing/12345`). `teardown.mjs site <domain>` je spočítá.
- Ceníky pro stranu nabídky (provize, poplatky za inzerci, kredity za leady) a žádné pro stranu poptávky.
- Platební procesory stavěné pro platformy (onboardingové stránky Stripe Connect, FAQ o výplatách).
- `teardown.mjs detect <domain>` tyto znaky společně označí jako tržiště.

## Co tu pohání růst

- **Jedna strana je úzké hrdlo.** Obvykle zpočátku nabídka, později poptávka. Zjisti, za získání které strany platili a kdy se to přepnulo; v tom bodě se vzorec výdajů obrátí.
- **Růst je lokální nebo podle kategorie.** Tržiště se spouští město po městě nebo kategorie po kategorii a každé spuštění má vlastní zlom. Čti křivku pro každý trh, ne jen celkově.
- **Nabídka vytváří SEO.** Každá nabídka, profil nebo stránka s recenzemi je landing page. Mnoho tržišť získává většinu poptávky ze stránek, které jim napsala strana nabídky.
- **Likvidita je produkt.** Výsledky vyhledávání bez shody, prázdné kalendáře a pomalé odpovědi zabíjejí konverzi. Tahy, které zvyšují míru shody (okamžitá rezervace, garantovaná doba odpovědi, dotace), často souvisejí s růstem víc než marketing.
- **Take rate ovlivňuje všechno.** Rostoucí take rate nebo nové poplatky na jedné straně často znamenají, že růst zpomaluje nebo se přesunula vyjednávací síla.
- **V ČR:** malý trh znamená méně měst, kde má smysl budovat likviditu — tržiště často začínají v Praze a Brně a pak rovnou expandují do zahraničí (Slovensko, Polsko).

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Data spuštění měst a kategorií | `teardown.mjs sitemap-growth <domain>` pro okamžik, kdy se cesta města nebo kategorie poprvé objevila | Pořadí a tempo spouštění trhů; každý první výskyt se stává tahem v moves.csv |
| Počet stránek nabídek na trh | `teardown.mjs site <domain>` seskupené podle cesty města nebo kategorie | Kde je nabídka hluboká a kde řídká |
| ★ Reklamy na straně nabídky | `teardown.mjs sc-ads` a knihovny reklam, filtrované na texty typu „vydělávejte“, „nabídněte“, „přidejte se jako profesionál“ | Kolik platí za nábor nabídky a ve kterých městech; data startu reklam se stávají tahy |
| Reklamy na straně poptávky | Stejné zdroje, filtrované na texty pro kupující | Do kterých trhů tlačí poptávku, jakmile existuje nabídka |
| Onboardingové stránky nabídky v čase | `teardown.mjs history <url>` na stránkách „staňte se hostitelem/profesionálem“ | Změny provizí, registračních bonusů a záruk |
| ★ Nábor nabídky na pracovních portálech a gig webech | Jejich vlastní inzeráty na pracovních portálech a webech s gig nabídkami | Placený nábor nabídky převlečený za nábor zaměstnanců; datované inzeráty se stávají tahy |
| Doporučovací programy na každé straně | Doporučovací stránky pro kupující a prodávající s historií v archivu | Kterou stranu dotují, aby se šířila |
| Programatické landing pages | Vzorce URL jako `/[service]/[city]` a jejich počet v indexu | SEO motor a jak rychle se škáloval |
| Počet recenzí u nabídek | Spočítej recenze na vzorku nabídek v čase | Transakce na trh, hrubý ukazatel likvidity |
| Komunita strany nabídky | Fóra, facebookové skupiny, subreddity a Discordy hostitelů, řidičů nebo prodejců | Nálada nabídky, stížnosti na poplatky, riziko odchodu |
| Změny poplatků a take rate | Archivované stránky centra nápovědy o poplatcích plus mediální pokrytí | Přesuny vyjednávací síly mezi stranami |
| ★ Chování při prázdném vyhledávání | Na živém webu vyhledej službu na řídkém trhu | Co ukazují, když likvidita selže (čekací listina, výsledky v okolí, zachycení leadu) |
| Záruky a prvky důvěry | Pojištění, prověrky, záruky vrácení peněz, s daty spuštění | Tahy budující důvěru, které odemkly konverzi |

## Pohled zevnitř

- **Strana poptávky:** se souhlasem se zaregistruj jako kupující pod skutečnou identitou uživatele. Zaznamenej vyhledávání, kolik výsledků se objeví ve dvou nebo třech trzích, dobu odpovědi nabídky, když napíšeš kvůli něčemu, co bys opravdu mohl koupit, a follow-up e-maily. Nerezervuj ani nenajímej, pokud uživatel nechce opravdu nakoupit.
- **Strana nabídky:** přečti si celý onboarding nabídky z veřejných stránek a centra nápovědy. Registraci na straně nabídky začni jen tehdy, když je uživatel ochoten být viditelný jako konkurent, a zastav se před vytvořením živé nabídky.
- **Pojistky:** žádné falešné nabídky, poptávky ani rezervace. Na tržišti stojí falešná poptávka skutečného poskytovatele čas a někdy i peníze (poplatky za leady). Nikdy neoslovuj uživatele strany nabídky uvnitř platformy, abys je přetáhl; porušuje to podmínky platformy a zneužívá její kontaktní data.

## Pravidla, která omezují kopírování

- **Klasifikace pracovníků:** gig platformy podléhají pracovnímu právu ohledně statusu dodavatel vs. zaměstnanec, které se liší podle země a státu. Kopírování modelu nabídky může nést riziko chybné klasifikace; konzultuj s právníkem. V ČR hrozí posouzení jako švarcsystém; v EU směrnice o práci prostřednictvím platforem zavádí domněnku zaměstnaneckého vztahu.
- **Licence:** mnoho lokálních služeb a pronájmů potřebuje licence a některá města omezují krátkodobé pronájmy nebo vyžadují registrační čísla v nabídkách.
- **Uvádění poplatků:** pravidlo FTC o nekalých nebo klamavých poplatcích (účinné od května 2025) vyžaduje v USA hned celkové ceny u krátkodobého ubytování a vstupenek na živé akce, kalifornský zákon SB 478 platí šířeji a EU vyžaduje celkové ceny. Strukturu poplatků kopíruj s konečnými cenami.
- **Recenze:** pravidlo FTC o falešných recenzích a referencích (účinné od října 2024) zakazuje falešné recenze a recenze kupované pod podmínkou určitého vyznění. Akt o digitálních službách (DSA) a směrnice Omnibus v EU přidávají platformám povinnosti transparentnosti u recenzí a řazení. Nové trhy nezakládej falešnými recenzemi.
- **Podmínky platforem:** scraping nabídek konkurenčního tržiště nebo kontaktování jeho uživatelů přes jeho zprávy obvykle zakazují jeho podmínky.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Programatické stránky podle služby a města se skutečnými daty o nabídce na každé | **programmatic-seo** |
| Doporučovací bonus na straně nabídky v nejřidších trzích | **referrals** |
| Sekvence spuštění pro každé město: nejdřív nabídka, pak lokální poptávka | **launch** |
| Zachycení leadu nebo čekací listina u prázdných výsledků vyhledávání | **popups**, **cro** |
| Záruka, která odstraní hlavní riziko kupujícího | **offers** |
| Náborové reklamy pro nabídku s texty postavenými na výdělku | **ads**, **ad-creative** |
| Komunita strany nabídky pro udržení a doporučení | **community-marketing** |

## Metriky, na které se ptát

- **Likvidita:** podíl vyhledávání nebo poptávek, které skončí shodou nebo transakcí.
- **Čas do první shody:** jak dlouho nový kupující čeká na odpověď nebo rezervaci.
- **Využití nabídky:** podíl nabízené kapacity, která v daném období uskuteční transakci.
- **Take rate:** tržby platformy jako podíl hrubé hodnoty transakcí.
- **GMV na trh:** hrubá hodnota transakcí podle města nebo kategorie.
- **Míra opakování na každé straně:** kupující, kteří se vracejí, prodávající, kteří zůstávají aktivní.
- **CAC nabídky a poptávky:** akviziční náklady pro každou stranu, měřené zvlášť.
