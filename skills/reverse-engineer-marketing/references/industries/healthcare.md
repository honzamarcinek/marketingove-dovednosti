# Zdravotnictví: balíček pro rozbor

Tento balíček načti, když je cílem klinika, zubní nebo dermatologická ordinace, estetická klinika (med spa), telemedicína nebo digital health firma, případně značka zdravotnických prostředků (medtech) či farmaceutická značka. Růst tu vede přes důvěru, pojištění a regulaci. Měření je omezené, reklamní tvrzení jsou hlídaná a cesta pacienta často zahrnuje doporučujícího lékaře, plátce nebo předepisujícího lékaře.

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

- Rezervační widgety z objednávkových platforem (Zocdoc, NexHealth, Solutionreach, Jane, Healthie) a „objednat se“ jako hlavní CTA. V ČR jsou běžné objednávkové systémy typu Reservio nebo vlastní online objednávání ordinací.
- Stránky o pojištění („pojišťovny, se kterými máme smlouvu“), profily lékařů s kvalifikací a stránky jednotlivých poboček.
- Vzorce telemedicíny: vstupní dotazník před zobrazením ceny, „předepisuje licencovaný lékař“, seznamy států, kde je služba dostupná, a ceny formou předplatného.
- Vzorce farmacie a medtechu: bloky „Important Safety Information“ (důležité bezpečnostní informace), sekce „Indikace“, rozdělení webu pro odborníky (HCP) a pro pacienty (`/hcp`, subdomény `hcp.`, které najde `teardown.mjs subdomains`).
- Analytika silně podmíněná souhlasem: server-side tagování, analytické nástroje vyhovující HIPAA a málo nebo žádné reklamní pixely na stránkách po přihlášení nebo ve vstupním dotazníku. Ukáže to `teardown.mjs detect <domain>` a `teardown.mjs stack <domain>`.

## Co tu pohání růst

- **Kdo rozhoduje, se liší.** Na klinikách si vybírají pacienti. Ve specializované péči vybírají doporučující lékaři. Ve farmacii předepisující lékaři a plátci. Než začneš hodnotit kanály, zjisti, komu cíl marketing směřuje.
- **Pojištění a cena formují poptávku.** Firmy, kde pacient platí sám (estetické kliniky, telemedicína, estetická stomatologie), dělají marketing jako e-commerce. Praxe se smlouvami s pojišťovnami rostou přes adresáře plátců, doporučení a lokální vyhledávání. V ČR: většina péče jde přes veřejné zdravotní pojištění, takže marketing dávají smysl hlavně u samoplátecké péče (estetika, stomatologie nad rámec úhrady, nadstandardní programy).
- **Signály důvěry konvertují.** Kvalifikace lékařů, recenze, galerie před/po (tam, kde jsou povolené) a obsah o onemocněních napsaný nebo zkontrolovaný klinickými odborníky.
- **Měření je omezené.** Poté, co HHS vydalo pokyny k trackovacím technologiím (prosinec 2022, revize březen 2024), mnoho poskytovatelů pixely odstranilo. Federální soud část pokynů v červnu 2024 zrušil (*AHA v. Becerra*), ale HIPAA dál zakazuje posílat informace o pacientech reklamním platformám a FTC zasáhla kvůli stejnému problému i proti zdravotním aplikacím. Meta navíc u mnoha inzerentů ze zdraví a wellness omezuje konverzní události ze spodní části funnelu. Chybějící pixely nebo chybějící nákupní události tedy mohou znamenat compliance, ne absenci placených reklam. V EU: zdravotní údaje jsou zvláštní kategorií osobních údajů podle GDPR, takže sdílení dat o pacientech s reklamními platformami je obdobně riskantní.
- **Telemedicína roste jako DTC s klinickou bránou:** placené sociální sítě, influenceři, kvízy a předplatné, omezené licencováním ve státech a pravidly pro předepisování.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| Počet poboček a lékařů v čase | Záznamy stránek poboček a adresáře lékařů ve Wayback Machine | Tempo expanze a akvizice; každá vlna je tah v moves.csv |
| Knihovna stránek o onemocněních a léčbě | `teardown.mjs site` a `sitemap-growth` | Jejich SEO motor; kdy která rodina stránek vznikla |
| ★ Uvedení odborného recenzenta | Na stránkách o onemocněních hledej „odborně zkontroloval“ a kvalifikaci autorů | Jak budují důvěryhodnost pro zdravotní vyhledávání |
| Recenze podle pobočky | Oficiální Places API nebo ruční čtení; profily na Healthgrades, Zocdoc, Vitals (v ČR např. Google, Firmy.cz a zdravotnické recenzní portály) | Rychlost přibývání recenzí; skoky jsou recenzní kampaně |
| Smlouvy s plátci a záznamy v adresářích | Stránky o pojištění, Zocdoc a adresáře pojišťoven | V kterých sítích jsou a kde je pacienti nacházejí |
| ★ Odstranění pixelů nebo změny souhlasu | `teardown.mjs stack <domain>` v čase | Kdy změnili měření, což může vysvětlit pokles hlášeného výkonu placených kanálů |
| Přítomnost v knihovnách reklam a tvrzení | `teardown.mjs ads` a `sc-ads`; knihovny Meta a Google | Jakou léčbu inzerují a jak formulují tvrzení v mezích pravidel |
| Průběh vstupního dotazníku | Projdi veřejný dotazník až k bodu, kde by se zadávaly zdravotní údaje | Segmentace, kvalifikace a načasování zobrazení ceny |
| Změny dostupnosti ve státech | Wayback stránky „kde jsme dostupní“ | Rozšiřování licencí; každý nový stát je tah |
| Obsah influencerů a tvůrců | Hledej na sociálních sítích značku a #ad nebo #sponsored (v ČR #spolupráce, #reklama) | Programy s tvůrci v telemedicíně a estetice |
| Klinické studie a schválení | ClinicalTrials.gov, oznámení FDA, tiskové zprávy (v EU registr klinických hodnocení EU a rozhodnutí EMA/SÚKL) | Pipeline a načasování uvedení na trh u medtechu a farmacie |
| ★ Záznamy o poskytovatelích | NPPES NPI Registry (veřejné vyhledávání a API) podle názvu organizace a lokality (v ČR Národní registr poskytovatelů zdravotních služeb) | Poskytovatelé navázaní na organizaci a kdy byl který zaregistrován; kontrola tvrzení o počtu lékařů a náboru pro nové pobočky |
| Licence ve státech pro telemedicínu | Vyhledávání licencí na státních lékařských komorách pro lékaře cíle | Ve kterých státech mohou skutečně poskytovat služby a kdy byla která licence vydána |
| ★ Platby lékařům | Databáze CMS Open Payments | Kterým lékařům farmaceutická firma nebo výrobce prostředků platí za přednášky a konzultace; zástupný ukazatel marketingu zaměřeného na předepisující lékaře |

## Pohled zevnitř

- **Nikdy si nerezervuj termín, na který nepřijdeš.** Nedostavení stojí praxi skutečný termín a může zablokovat skutečného pacienta. Rezervuj jen tehdy, když uživatel péči opravdu chce.
- **Nikdy nezadávej skutečné ani smyšlené zdravotní údaje.** Vstupní dotazníky zastav před zdravotními otázkami, nebo použij otázky, které osobní zdravotní data nevyžadují. Nevytvářej záznam pacienta.
- Se souhlasem je v pořádku: číst veřejný ceník, zavolat na recepci pod skutečným jménem uživatele a zeptat se na ceny, pojištění a volné termíny a zaznamenat rychlost odezvy a průběh objednání.
- U telemedicíny projdi funnel až k pokladně nebo ke zdravotnímu dotazníku a zastav se. Pořiď snímky obrazovky cen, tarifů a podmínek předplatného.

## Pravidla, která omezují kopírování

- **HIPAA a pokyny HHS k měření:** subjekty, na které se HIPAA vztahuje, nesmějí přes pixely posílat chráněné zdravotní informace reklamním platformám. Kopírování nastavení měření konkurenta může vést k porušení. Konzultuj s právníkem.
- **Pravidlo FTC o oznamování úniků zdravotních dat (Health Breach Notification Rule)** se vztahuje na mnoho zdravotních aplikací, které nespadají pod HIPAA.
- **FDA a FTC si práci dělí.** FDA reguluje reklamu na léky na předpis a omezené zdravotnické prostředky: vyvážené informace, Important Safety Information a jen schválené indikace. FTC pokrývá volně prodejné léky, doplňky stravy, většinu prostředků a zdravotní tvrzení obecně. V září 2025 FDA zahájila rozsáhlou vymáhací akci proti reklamám na léky, včetně sociálních sítí a příspěvků influencerů, a varovala telemedicínské firmy před propagací individuálně připravovaných léčiv, jako by šlo o schválené přípravky.
- **Doložení tvrzení podle FTC:** zdravotní tvrzení potřebují kompetentní a spolehlivé vědecké důkazy. Tvrzení před/po potřebují kontext typických výsledků.
- **Pravidla platforem:** pravidla Googlu pro zdravotnictví a léky vyžadují u některých kategorií certifikaci (online lékárny, služby pro závislosti). Meta omezuje cílení a osobní zdravotní tvrzení („Trápí vás…?“).
- **Kontrolované látky:** jejich předepisování přes telemedicínu spadá pod pravidla DEA, jejichž dočasné výjimky byly několikrát prodlouženy. Než převezmeš telemedicínský model, ověř aktuální stav.
- **Pravidla jednotlivých států:** reklama ve zdravotnictví, zákaz provozování medicíny korporacemi (corporate practice of medicine) a licencování telemedicíny se liší podle státu. Konzultuj s právníkem.
- **V ČR/EU:** reklamu na humánní léčivé přípravky upravuje zákon č. 40/1995 Sb., o regulaci reklamy (reklama na léky na předpis jen pro odborníky; dozor vykonává SÚKL). Zdravotní tvrzení u potravin a doplňků stravy se řídí nařízením EU č. 1924/2006 a seznamem schválených tvrzení. Zdravotní údaje jsou zvláštní kategorií podle GDPR. Pro komunikaci lékařů platí i stavovské předpisy České lékařské (stomatologické) komory.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Knihovna stránek o onemocněních a léčbě s kontrolou od klinických odborníků | **content-strategy**, **programmatic-seo** |
| Stránky lékařů a poboček se schema markup | **schema**, **site-architecture** |
| Program sběru recenzí po návštěvě, v rámci pravidel platforem | **referrals** |
| Vstupní dotazník, který segmentuje a odhaluje cenu | **lead-magnets**, **cro** |
| Reklamní kreativa v souladu s pravidly a s doloženými tvrzeními | **ad-creative**, **ads** |
| Server-side měření konverzí respektující souhlas | **conversion-tracking**, **analytics** |
| Vztahy s doporučujícími lékaři, bez plateb a dárků vázaných na doporučení, pokud je neschválí právník (Anti-Kickback Statute, Stark Law) | **co-marketing**, **sales-enablement** |

## Metriky, na které se ptát

- **Náklady na objednaný termín:** výdaje dělené uskutečněnými návštěvami, ne vyplněnými formuláři.
- **Míra dostavení:** podíl objednaných termínů, na které pacient skutečně přišel.
- **Počet nových pacientů:** na pobočku a měsíc.
- **Celoživotní hodnota pacienta:** počet návštěv nebo měsíců předplatného krát marže.
- **Podíl doporučení:** pacienti od doporučujících lékařů vs. pacienti, kteří přišli sami.
- **Míra dokončení vstupního dotazníku:** u telemedicíny od začátku kvízu po placenou konzultaci.
- **Udržení:** churn předplatného u telemedicíny, míra návratu na preventivní prohlídky u praxí.
