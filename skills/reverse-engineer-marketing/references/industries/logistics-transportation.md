# Logistika a doprava: balíček pro rozbor

Tento balíček načti u spedic (freight brokers), 3PL a fulfillment poskytovatelů, kamionových dopravců, last-mile a kurýrních firem, mezinárodních speditérů a freight tech. Logistické firmy provozují dva funnely najednou: jeden pro odesílatele, kteří kupují kapacitu, a druhý pro dopravce nebo řidiče, kteří ji dodávají. Díky federálním registračním datům je velká část jejich růstu veřejná.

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

- „Získat nabídku“, „Přepravte s námi“ a „Sledovat zásilku“ vedle „Dopravci“, „Jezděte s námi“ nebo „Staňte se řidičem“
- Čísla USDOT a MC v patičce nebo na stránce pro dopravce
- Náborové stránky pro řidiče s výdělkem, časem doma, náborovými bonusy a formuláři „Přihláška za pár minut“
- Portály pro onboarding dopravců (vstupní dokumenty, nahrání pojištění, podmínky rychlé platby) a odkazy na burzy nákladů (v Evropě např. Timocom, Trans.eu)
- Mapy skladů, stránky integrací pro Shopify a marketplaces a ceny za objednávku u fulfillmentu
- `teardown.mjs detect <domain>` označí čísla USDOT a MC a CTA pro odesílatele, dopravce a řidiče

## Co tu pohání růst

- **Přepravní cyklus hýbe všemi.** Spotové sazby, smluvní sazby a kapacita se houpou ve víceletých cyklech. Spedice, která rychle rostla na napjatém trhu, se na uvolněném může zmenšovat. Než připíšeš zásluhu nějakému tahu, porovnej cíl s cyklem.
- **Kapacita je polovina funnelu.** Spedice vyhrávají na vztazích s dopravci; dopravci na řidičích. Výdaje na nábor řidičů a rychlost onboardingu dopravců často rozhodují, kolik nákladu mohou vzít.
- **Růst u odesílatelů stojí na tendrech (RFP) a routing guides.** U středních a velkých zákazníků znamenají roční tendrové sezóny a zařazení do routing guide odesílatele víc než příchozí leady.
- **Fulfillment 3PL rostou přes e-commerce platformy.** Integrace, výpisy v obchodech s aplikacemi a partnerství s agenturami přivádějí značky; počet skladů omezuje, kolik jich zvládnou. V ČR typicky integrace se Shoptetem.
- **U spedic je motorem počet obchodníků.** Mnoho spedic roste náborem a zaučováním dispečerů a account manažerů, často s agentskými programy, které dělí tržby.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Data provozních oprávnění | Firemní přehled FMCSA SAFER a záznamy Licensing and Insurance; dataset FMCSA Authority History na data.transportation.gov | Kdy bylo každé číslo MC uděleno, odebráno nebo obnoveno. Nová oprávnění nových subjektů datují expanze; každé se stává tahem v moves.csv |
| ★ Velikost flotily v čase | Přehledy SAFER (tahače, řidiči, najeté kilometry z dvouleté aktualizace MCS-150), se staršími záznamy ve Wayback | Skutečný růst flotily u dopravců, ne odhady |
| Bezpečnostní záznamy | Data FMCSA SMS a CSA, kontroly a nehody | Zda růst přinesl bezpečnostní problémy, které omezují odesílatele ochotné s nimi pracovat |
| ★ Intenzita náboru řidičů | Jejich stránky pro řidiče, pracovní portály pro řidiče a pracovní weby; `teardown.mjs history <url>` na stránce s výdělkem | Náborové bonusy, změny výdělku a na kolik tras nabírají. Skoky v bonusech signalizují tlak na kapacitu |
| Přítomnost na burzách nákladů | Veřejné profily a hodnocení spedic na burzách nákladů a v hodnoticích službách | Jak je dopravci hodnotí z hlediska rychlosti plateb a poctivosti, což ovlivňuje kapacitu |
| Podmínky onboardingu dopravců | Stránka pro dopravce a vstupní dokumenty | Poplatky za rychlou platbu, platební podmínky a nástroje nabízené dopravcům |
| Licence námořních zprostředkovatelů | Seznam licencovaných zprostředkovatelů námořní dopravy u Federal Maritime Commission | Status licencovaného NVOCC a speditéra, s daty |
| Partnerství EPA SmartWay | Veřejný seznam partnerů SmartWay u EPA | Doklady o udržitelnosti, které odesílatelé v tendrech požadují |
| Síť skladů | Záznamy stránky lokalit ve Wayback; místní zprávy o nových objektech | Fulfillment kapacita přidaná po měsících |
| E-commerce integrace | Shopify App Store a výpisy partnerů marketplaces (v ČR doplňky Shoptetu) | Kdy byla která integrace spuštěna a její recenze |
| ★ Případové studie a loga odesílatelů | Wayback stránky zákazníků | Vertikály a velikosti odesílatelů, které v čase získávají |
| Agentské programy | Stránky „Staňte se agentem“ a pracovní inzeráty na agenty | Modely sdílení tržeb použité k navýšení prodejní kapacity |
| Financování a akvizice | `teardown.mjs filings <company>` (Form D pro soukromé investice) a tisk | Získaný kapitál a koupené spedice, s daty |

## Pohled zevnitř

- **Žádné falešné náklady ani poptávky.** Poptávka nebo zveřejněný náklad stojí spedici nebo dopravce skutečný čas. Nabídku si vyžádej jen tehdy, když uživatel opravdu přepravuje zboží, a se souhlasem.
- Pokud je uživatel skutečný odesílatel, zaznamenej rychlost nabídky, jak je cena prezentovaná (celkem vs. položkově), aktualizace sledování a follow-up od obchodu.
- Přečti veřejnou stránku a dokumenty pro dopravce. Nezačínej onboarding dopravce jako falešný dopravce a nikdy nezadávej cizí číslo USDOT nebo MC.
- U fulfillment 3PL použij veřejnou cenovou kalkulačku a dokumentaci integrací. Schůzku s obchodem si domluv jen pod skutečnou identitou uživatele.

## Pravidla, která omezují kopírování

- **Registrace u FMCSA:** spedice potřebují vlastní provozní oprávnění a kauci 75 000 USD nebo svěřenský fond (BMC-84 nebo BMC-85). Kopírovat model spedice bez oprávnění je nezákonné.
- **Double brokering a podvody:** přeprodej nákladu bez oprávnění a používání identity jiné firmy jsou nezákonné a stále víc v hledáčku vymáhání. Nekopíruj žádný „kapacitní hack“, který na tom stojí.
- **Náborové reklamy pro řidiče:** tvrzení o výdělku musí být přesná a prověrky spadají pod Fair Credit Reporting Act. SMS řidičům vyžadují souhlas podle TCPA.
- **Tvrzení pro odesílatele:** tvrzení o včasnosti a míře poškození v tendrech a reklamách potřebují důkazy.
- **Bezpečnost:** marketing nesmí slibovat úroveň služeb, která by vyžadovala porušení pravidel o době řízení a odpočinku.
- Než převezmeš agentský model sdílení tržeb nebo model spedice, konzultuj s právníkem.
- **V ČR/EU:** silniční nákladní doprava vyžaduje koncesi a licenci Společenství; pro řidiče platí nařízení (ES) č. 561/2006 o době řízení a odpočinku a balíček mobility. Náborové a obchodní SMS a e-maily se řídí GDPR a zákonem č. 480/2004 Sb.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Náborový funnel pro řidiče s jasným výdělkem, rychlou přihláškou a follow-upem přes SMS | **signup**, **sms** |
| Stránky tras a měst pro vyhledávání odesílatelů („doprava [město] – [město]“) | **programmatic-seo** |
| Nástroje pro okamžitou nabídku pro odesílatele | **free-tools**, **cro** |
| Seznamy cílových odesílatelů pro tendry a routing guides | **prospecting**, **sales-enablement** |
| Integrace s e-commerce platformami a výpisy aplikací pro fulfillment | **co-marketing**, **directory-submissions** |
| Doporučovací a věrnostní programy pro dopravce | **referrals** |
| Případové studie odesílatelů podle vertikály | **sales-enablement** |

## Metriky, na které se ptát

- **Počet nákladů za den** nebo zásilek za měsíc a tržby na náklad
- **Hrubá marže na náklad:** u spedic sazba odesílatele minus sazba dopravce
- **Základna dopravců:** aktivní dopravci a noví dopravci za měsíc
- **Fluktuace řidičů** a náklady na přijatého řidiče
- **Přijetí zakázek (tender acceptance):** podíl přijatých smluvních nákladů
- **Včasné vyzvednutí a doručení**
- **Fulfillment:** objednávky za měsíc, náklady na objednávku a churn klientů
