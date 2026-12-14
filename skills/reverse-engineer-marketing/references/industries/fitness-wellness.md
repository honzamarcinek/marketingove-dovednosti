# Fitness a wellness: balíček pro rozbor

Tento balíček načti, když je cílovou firmou posilovna, boutique studio, franšízová fitness značka nebo wellness aplikace, kouč či program. Růst tu stojí na úvodní nabídce, která se mění v členství, udržovaném při životě komunitou a návykem a omezeném tím, jak snadno mohou členové zrušit.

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

- Rozvrh lekcí, CTA „Rezervovat lekci“ nebo „První lekce zdarma“ a úvodní nabídka („2 týdny za 490 Kč“, „první měsíc za 1 Kč“).
- Rezervační a členské platformy ve skriptech nebo odkazech stránky: Mindbody, Mariana Tek, Zen Planner, Glofox, ABC Fitness, Wellhub a agregátory lekcí jako ClassPass (v ČR typicky Reservanto, Bookio a karta MultiSport). Zkontroluj `teardown.mjs stack <domain>` a odchozí odkazy.
- Vyhledávač poboček se stránkou pro každé studio a stránka `/franchise` u franšízových značek.
- U aplikací a koučinku: odznaky App Store a Google Play, onboardingový funnel založený na kvízu a paywall z trialu na předplatné.
- `teardown.mjs detect <domain>` je označí pomocí typů schema jako `ExerciseGym`, `HealthClub` a `SportsActivityLocation`.

## Co tu pohání růst

- **Úvodní nabídka je funnel.** Studia žijí z objemu úvodních nabídek a podílu, který se v rámci nabídkového okna změní na členství. Cena, délka a follow-up po první lekci rozhodují o všem.
- **Nové pobočky přidávají růst ve skocích.** U franšízového fitness tvoří křivku otevírání poboček (a předprodeje před otevřením studia). Předprodejní kampaně prodávají zakládající členství měsíce před otevřením.
- **Sezónnost je extrémní.** Registrace táhnou leden, návrat do škol a období před létem. Výdaje i nabídky v těchto termínech prudce rostou.
- **Udržení je komunita.** Docházka v prvních 30 až 60 dnech předpovídá, kdo zůstane. Výzvy, žebříčky a fanoušci instruktorů jsou nástroje udržení, které zároveň přivádějí doporučení.
- **Agregátory mají dvě strany.** ClassPass a Wellhub (v ČR MultiSport) přivádějí nové návštěvníky a zaplňují volná místa, ale mohou zákazníky naučit nekupovat členství. Sleduj, jak je studio využívá.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Franšízové zveřejňovací dokumenty | FDD ze státních franšízových databází (Kalifornie, Wisconsin, Minnesota a další) | Item 19 finanční výkonnost (pokud je uvedena), otevření, uzavření a převody poboček po letech (Item 20), poplatky a povinné marketingové výdaje. Skutečná čísla, roky zpětně |
| Počet poboček a předprodeje | Záznamy vyhledávače poboček v čase, stránky „brzy otevíráme“ a předprodeje | Tempo otevírání; každé spuštění předprodeje se stává tahem |
| Historie úvodní nabídky | `teardown.mjs history <url>` na stránce ceníku nebo úvodní nabídky a archivované domovské stránky přes `teardown.mjs hero <domain>` | Změny ceny a délky nabídky podle data; každá změna se stává tahem |
| Ceny členství | Ceníky a ceny podle pobočky, pokud se liší | Cenové úrovně, permanentky vs neomezené členství a lokální testování cen |
| ★ Podmínky zrušení | Členská smlouva a FAQ, archivované | Výpovědní lhůty, poplatky a zrušení osobně nebo online, což ovlivňuje stížnosti a churn |
| Přítomnost na agregátorech | Výpisy na ClassPass a Wellhub: které pobočky, které lekce a ceny kreditů | Jak moc spoléhají na agregátory a na kterých trzích |
| Kalendář výzev | Příspěvky na sociálních sítích, stránky akcí a e-maily k šestitýdenním nebo 30denním výzvám | Jejich momenty udržení a znovuzapojení, s datem |
| Recenze v Google Business Profile podle studia | Oficiální Places API nebo ruční čtení | Rychlost přibývání recenzí podle pobočky a zmínky instruktorů; špičky se stávají tahy |
| Přítomnost instruktorů a tvůrců | Sociální účty instruktorů a návaznost lekcí | Zda růst závisí na hvězdných instruktorech |
| Firemní wellness smlouvy | Partnerské stránky a výpisy ve Wellhubu nebo programech zaměstnavatelů | Distribuce placená zaměstnavateli (v ČR přes benefitní systémy) |
| Data z obchodů s aplikacemi (aplikace) | Historie stránky v obchodě a hodnocení (viz **aso**) | Spuštění funkcí, změny paywallu a trendy hodnocení |
| Nabídky v placených sociálních sítích | `teardown.mjs sc-ads <brand> --domain <domain>` a knihovny reklam, podle sezóny | Úvodní nabídky, které inzerují, a kdy |

## Pohled zevnitř

Se souhlasem, pod skutečnou identitou uživatele a s rozpočtem, který uživatel stanoví:
- **Rezervuj skutečnou úvodní lekci** jen tehdy, když na ni uživatel nebo jeho tým půjde. Nedostavení se bere místo skutečnému zákazníkovi. Zaznamenej rezervační proces, připomínky, upsell ve studiu po lekci a follow-up během dvou týdnů.
- **Od úvodní nabídky k členství:** zaznamenej každý e-mail, SMS a hovor během úvodního okna a nabídku členství.
- **Test zrušení:** pokud uživatel koupil úvodní členství, zruš ho a zaznamenej každý krok, záchrannou nabídku a zda je dostupné zrušení online.
- **Aplikace:** projdi onboardingový kvíz, pořiď snímky paywallu a podmínek trialu a zaznamenej e-maily během trialu. Před obnovením zruš, pokud uživatel neschválí ponechání.
- Nikdy nefoť členy na lekcích a v prostorách nenaverbovávej instruktory ani členy.

## Pravidla, která omezují kopírování

- **Zákony o automatickém obnovení:** pravidlo FTC click-to-cancel z roku 2024 zrušil osmý obvodní odvolací soud v červenci 2025, ale ROSCA, dřívější pravidlo FTC o negativní opci a státní zákony dál platí. Novelizovaný kalifornský zákon o automatickém obnovení (účinný od 1. července 2025) vyžaduje výslovný souhlas a zrušení stejným kanálem, kterým se zákazník registroval. Kopíruj nabídku, ne proces, ve kterém se těžko ruší. V ČR/EU musí jít smlouvu uzavřenou online také online ukončit a od roku 2026 platí v EU povinnost „tlačítka pro odstoupení“ u online smluv.
- **Zákony o fitness centrech:** mnoho států má zákony o fitness centrech a studiích upravující délku smlouvy, lhůty na rozmyšlenou a práva na zrušení (například při stěhování nebo zdravotním postižení). Než převezmeš smluvní podmínky, ověř každý stát.
- **Zdravotní tvrzení:** tvrzení o hubnutí a zdravotních výsledcích musí být doložená podle práva FTC a fotky „před a po“ omezují reklamní pravidla Meta a TikToku.
- **Zdravotní data v aplikacích:** wellness aplikace, které sbírají zdravotní data, mohou spadat pod pravidlo FTC Health Breach Notification Rule (aktualizované v roce 2024), které omezuje sdílení dat přes reklamní pixely. V EU jsou zdravotní údaje zvláštní kategorií podle GDPR.
- **Prodej franšíz:** marketing franšíz upravuje FTC Franchise Rule a státní registrační zákony.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Test úvodní nabídky (cena, délka, formát první lekce) | **offers**, **pricing** |
| Follow-up sekvence během úvodního okna přes e-mail a SMS | **emails**, **sms** |
| Předprodejní kampaň pro novou pobočku | **launch**, **ads** |
| Výzvy, které zvyšují docházku a doporučení | **referrals**, **community-marketing** |
| Rodina stránek poboček s rozvrhy a recenzemi | **programmatic-seo**, **schema** |
| Záchranné nabídky a možnost pozastavení v procesu zrušení v souladu s předpisy | **churn-prevention** |
| Kvízový onboarding a paywall v aplikaci | **onboarding**, **paywalls** |

## Metriky, na které se ptát

- **Konverze úvodní nabídky:** podíl kupujících úvodní nabídku, kteří se v daném okně stanou členy.
- **Náklady na prodej úvodní nabídky a na člena:** podle kanálu.
- **Docházka v prvních 30 dnech:** návštěvy na nového člena, hlavní předstihový signál churnu.
- **Měsíční churn a průměrná délka členství.**
- **Podíl agregátorů:** podíl návštěv a tržeb z ClassPass, Wellhub a podobných.
- **Tržby na pobočku a počet předprodejů při otevření.**
- **Trial na placené (aplikace):** podíl trialů, které konvertují, a udržení ve druhém měsíci.
