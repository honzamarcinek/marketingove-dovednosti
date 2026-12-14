# Pojišťovnictví: balíček pro rozbor

Tento balíček načti, když cíl prodává pojištění: pojišťovny, managing general agents (MGA), insurtechy a nezávislé nebo vázané agentury, napříč pojištěním aut, domácností, nájemníků, životním, zdravotním, Medicare, pojištěním zvířat a podnikatelským pojištěním. Růst je tu funnel kalkulací nakupovaný přes placené vyhledávání, agregátory a zprostředkovatele, a každé jeho slovo je regulované stát od státu.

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

- „Spočítat pojištění“ (Get a quote) jako hlavní CTA, pole pro PSČ na homepage a kalkulačky na subdoméně `quote.` nebo `get.` (`teardown.mjs subdomains <domain>`).
- Licenční údaje v patičce: čísla licencí ve státech, „licencováno ve všech 50 státech“ nebo „pojistitelem je [pojišťovna]“. Řádek „underwritten by“ znamená MGA nebo insurtech, za kterým stojí pojišťovna.
- Stránky vyhledávání agentů (`/agents/<state>/<city>`), typické pro pojišťovny s vázanými agenty a agenturní sítě.
- Skripty pro leady a sledování hovorů (`teardown.mjs stack <domain>`, `teardown.mjs phones <url>`) a text souhlasu podle TCPA pod formulářem kalkulace.
- `teardown.mjs detect <domain>` označí CTA pro kalkulaci a schema typ `InsuranceAgency`.
- **Podtyp:** název jedné pojišťovny a stránka pro hlášení škod znamená pojišťovnu; „porovnejte nabídky od 20+ pojišťoven“ znamená agenturu nebo agregátor; stránky plánů Medicare a upozornění TPMO znamenají Medicare marketéra. V ČR: srovnávače pojištění typu Klik.cz nebo Srovnejto.cz a sítě zprostředkovatelů.

## Co tu pohání růst

- **Funnel kalkulací je celý byznys.** Návštěvníci → zahájené kalkulace → uzavřené smlouvy, s cenou zobrazenou brzy nebo pozdě. Malé změny v počtu otázek a jejich pořadí pohnou růstem víc než práce na značce.
- **Placené vyhledávání a agregátory nakupují většinu poptávky.** Výrazy pro pojištění aut, domácností, životní pojištění a Medicare patří k nejdražším klíčovým slovům ve vyhledávání. Mnoho pojišťoven navíc nakupuje kliknutí, leady a hovory od srovnávačů a leadových sítí.
- **O růstu rozhoduje sazba a underwriting.** Pojišťovna může rychle růst jen proto, že její sazby v nějakém státě zkonkurenceschopněly, nebo stagnovat, protože se stáhla. Marketingové výdaje následují schválené sazby.
- **Záleží na mixu distribuce:** přímý online prodej, vázaní agenti, nezávislí zprostředkovatelé, embedded partneři (pojištění nabízené při koupi auta, hypotéce, v aplikaci pro pronájem) a affinity skupiny — každý má vlastní motor.
- **Udržení se násobí:** smlouvy se obnovují každých šest nebo dvanáct měsíců, takže balíčkování (domácnost plus auto) a míra obnovy jsou páky růstu. V ČR se povinné ručení typicky prodlužuje automaticky a přechody se soustřeďují kolem výročí smlouvy.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Podání sazeb | SERFF Filing Access (veřejný portál NAIC v zapojených státech) a databáze podání státních pojišťovacích úřadů | Schválené změny sazeb podle státu a odvětví, s daty. Snížení sazby často vysvětluje skok v růstu; každé podání se stává tahem |
| ★ Licence ve státech a expanze | Vyhledávání licencí na státních pojišťovacích úřadech a nástroje NAIC pro vyhledávání společností (v ČR seznamy ČNB pro pojišťovny a zprostředkovatele) | Ve kterých státech mají licenci a kdy do kterého vstoupili |
| Finanční výkazy | Zákonné výkazy shrnuté státními regulátory a NAIC a `teardown.mjs filings <company>` u veřejně obchodovaných pojišťoven (v ČR výroční zprávy a statistiky ČAP) | Růst předepsaného pojistného podle státu a odvětví, skutečná křivka růstu |
| Přítomnost v placeném vyhledávání | Reklamy ve vyhledávání na „pojištění [odvětví]“, „kalkulace pojištění [odvětví]“ a „levné pojištění [odvětví]“ v klíčových státech | Kde a jak silně nakupují poptávku; texty reklam a landing page pro každé odvětví |
| ★ Umístění na agregátorech a srovnávačích | Srovnávače a žebříčky „nejlepší pojištění [odvětví]“ v čase, s Wayback | Placené i redakční umístění na webech, které prodávají leady a kliknutí |
| Délka kalkulace | Spočítej otázky a kroky k ceně v kalkulaci každého odvětví | Kolik tření vyměňují za data pro underwriting |
| Embedded partnerství | Partnerské stránky, tisk a nákupní procesy partnerů (autodealeři, věřitelé, platformy pro pronájem) | Distribuce přes zákazníky jiných firem; spuštění každého partnera se stává tahem |
| Velikost sítě agentů | Počty ve vyhledávači agentů v čase z archivovaných záznamů | Růst vázané nebo agenturní sítě podle regionu |
| Data o stížnostech | Poměry stížností u státních úřadů a NAIC Consumer Insurance Search (v ČR výroční zprávy ČNB a finančního arbitra) | Problémy se službami, které předcházejí churnu, podle společnosti a odvětví |
| ★ Kalendář marketingu Medicare | Starty reklam a landing pages kolem Annual Enrollment Period (15. 10. až 7. 12.) | Jak Medicare marketér koncentruje výdaje a kapacitu call centra |
| Reklamy v TV a podcastech | Vyhledávání podcastových reklam z reference hidden-signals a TV trackery, pokud je uživatel má | Výdaje na značku, které pohánějí brandové vyhledávání |
| Nábor | Pracovní inzeráty na licencované agenty a prodejní centra podle lokality | Rozšiřování call centra před kampaní, s datem |

## Pohled zevnitř

Se souhlasem a pod skutečnou identitou uživatele:
- **Projdi kalkulaci** až k obrazovce s cenou, aniž bys uzavřel smlouvu. Zaznamenej otázky, jejich pořadí, kdy chtějí kontaktní údaje a kdy se objeví cena.
- **Nejdřív znej důsledky.** Kalkulace mohou spustit kontrolu úvěrového skóre pro pojištění a hovory od licencovaných agentů. Řekni to uživateli předem a zadávej jen jeho vlastní pravdivé údaje. Nikdy nezadávej smyšlené řidiče, nemovitosti ani zdravotní údaje: nepravdivé informace v žádosti o pojištění mohou být podvod.
- **Zaznamenej follow-up:** hovory, SMS a e-maily po kalkulaci, jejich načasování a zda volá živý agent.
- **Srovnávače:** odesláním formuláře tam se údaje uživatele prodají několika firmám. Dělej to jen s výslovným souhlasem a zaznamenej, kolik firem uživatele kontaktuje.
- Nikdy neuzavírej smlouvu, nehlas škodu ani nemluv s agenty pod falešnou záminkou.

## Pravidla, která omezují kopírování

- **Státní regulace:** pojištění reguluje pojišťovací úřad každého státu. Prodej, nabízení nebo sjednávání pojištění vyžaduje v daném státě licenci zprostředkovatele a reklama se řídí státními zákony o nekalých obchodních praktikách vycházejícími z modelů NAIC.
- **Zákony proti rebatingu:** mnoho států omezuje dárky nebo pobídky za koupi pojištění, i když změny modelu NAIC v roce 2020 uvolnily pravidla pro služby s přidanou hodnotou. Odměny za doporučení a bonusy za registraci, které fungují jinde, tu mohou být nezákonné; konzultuj s právníkem.
- **Medicare:** pravidla CMS upravují marketing Medicare Advantage a Part D, včetně povinných upozornění třetích marketingových organizací (TPMO) a kontroly materiálů.
- **TCPA:** hovory a SMS leadům vyžadují předchozí výslovný souhlas a u marketingu přes automatizované systémy písemný souhlas. Pravidlo FCC o souhlasu one-to-one zrušil jedenáctý obvodní soud v lednu 2025, ale kupci leadů dál čelí žalobám podle TCPA kvůli slabému souhlasu. Kopíruj proces souhlasu, nikdy koupený seznam leadů.
- **Cenová tvrzení:** tvrzení „ušetřete až X“ potřebují doložení podle státních pravidel a práva FTC.
- **V ČR/EU:** distribuci pojištění upravuje zákon č. 170/2018 Sb. o distribuci pojištění a zajištění (směrnice IDD) — zprostředkovatel musí být registrován u ČNB a reklama i kalkulace musí poskytovat předepsané informace (např. IPID). Telefonický a e-mailový marketing se řídí GDPR a zákonem č. 480/2004 Sb. (obchodní sdělení jen se souhlasem, výjimka pro stávající zákazníky, možnost odhlášení); kupované leady bez prokazatelného souhlasu jsou riziko.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Kratší kalkulace s dříve zobrazenou cenou | **cro**, **signup** |
| Landing pages podle státu a odvětví se skutečným obsahem o sazbách a krytí | **programmatic-seo**, **seo-audit** |
| Follow-up po opuštěné kalkulaci se souhlasem v souladu s pravidly | **emails**, **sms** |
| Embedded partnerství s firmami, které už vlastní okamžik potřeby | **co-marketing** |
| Umístění ve srovnávačích a žebříčcích „nejlepší pojištění [odvětví]“ | **competitors**, **public-relations** |
| Nabídka balíčku při kalkulaci a obnově | **offers**, **pricing** |
| Kalkulačky výše krytí a nákladů | **free-tools** |

## Metriky, na které se ptát

- **Míra zahájení a dokončení kalkulace:** návštěvníci, kteří kalkulaci zahájí, a zahájené kalkulace, které dojdou k ceně.
- **Míra uzavření:** kalkulace, ze kterých se stanou smlouvy.
- **Náklady na uzavřenou smlouvu:** marketingové výdaje dělené uzavřenými smlouvami, podle kanálu.
- **Růst předepsaného pojistného:** podle státu a odvětví.
- **Udržení a míra obnovy:** smlouvy obnovené k výročí.
- **Počet smluv na domácnost:** hloubka balíčkování.
- **Škodní poměr podle kanálu:** zda kanál přináší ziskové riziko, ne jen objem.
