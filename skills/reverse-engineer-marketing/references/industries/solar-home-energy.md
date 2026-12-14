# Fotovoltaika a energetika domácností: balíček pro rozbor

Tento balíček načti, když cíl prodává fotovoltaiku pro domácnosti, baterie, tepelná čerpadla nebo jiná energetická vylepšení domů — jako instalační firma, prodejní firma, dealerská síť nebo finanční platforma. Růst tu pohání politika, financování a obchodní týmy. Změny dotací přes noc hýbou poptávkou, mnoho firem prodává přes podomní týmy nebo koupené leady a instalační a prodejní firma jsou často dvě různé společnosti.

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

- „Získejte nabídku zdarma“, „zjistěte, kolik ušetříte“ a kalkulačky úspor, které chtějí adresu a fakturu za energie.
- Jazyk financování: „bez akontace“, leasing, PPA, úvěr, „žádné vstupní náklady“ a partnerští věřitelé jmenovaní v patičce.
- Produktové stránky panelů, baterií a střídačů podle značky a certifikační odznaky z instalačních programů výrobců.
- Dealerské stránky nebo stránky „staňte se partnerem“ pro prodejní organizace a náborové stránky pro podomní „energetické konzultanty“.
- Stránky obsluhovaných oblastí podle státu nebo distributora energie, často tam, kde jsou net metering nebo dotace nejsilnější. Většinu z toho odhalí `teardown.mjs detect <domain>` a `teardown.mjs site <domain>`.

## Co tu pohání růst

- **Trh určuje politika.** Pravidla net meteringu, státní pobídky a federální daňové odpočty přes noc mění návratnost. Přechod Kalifornie na net billing v dubnu 2023 tam srazil poptávku. Federální odpočet pro domácnosti (25D) skončil pro systémy instalované po 31. prosinci 2025, zatímco leasing a PPA mohou ještě nějakou dobu využívat odpočet pro firmy. Křivku růstu je nutné nejdřív číst proti těmto datům. V ČR: poptávku zásadně formuje program Nová zelená úsporám (SFŽP), ceny energií a pravidla pro přetoky a sdílení elektřiny — skoky a propady v trhu se kryjí s otevřením, změnami a vyčerpáním výzev.
- **Produktem je financování.** Většina majitelů domů kupuje měsíční splátku. Kdo financuje leasing, PPA nebo úvěr a za jakých podmínek, rozhoduje o tom, kdo může prodávat. Krachy věřitelů a fondů s sebou stáhly i prodejní firmy.
- **Obchodní modely se liší.** Podomní týmy, koupené leady od agregátorů, stánky v obchodech, partnerství s energetickými firmami a developery a online nabídky — každý vytváří jinou křivku a jiné náklady na prodej.
- **Prodejce vs. instalační firma.** Mnoho značek prodává a instalaci outsourcuje, nebo instaluje pro síť dealerů. Zjisti, na které straně tohoto dělení cíl stojí.
- **Baterie a elektrifikace jsou druhé dějství.** Jak se mění dotace na fotovoltaiku, firmy tlačí ke stávajícím zákazníkům baterie, záložní napájení po výpadcích, tepelná čerpadla a nabíječky pro elektromobily.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Časová osa politiky | Data změn net meteringu, otevření a uzavření státních pobídek a změn federálních odpočtů na jejich trzích (v ČR výzvy Nové zelené úsporám a změny pravidel pro přetoky) | Šoky poptávky, které je třeba srovnat dřív, než připíšeš zásluhu nějakému tahu; každý přidej do moves.csv jako kontext |
| ★ Data o připojení a programech | Státní datasety připojených nebo dotovaných projektů, např. kalifornské DGStats a data solárního programu NYSERDA na data.ny.gov (v datovém klíči každého datasetu ověř pole pro instalační firmu nebo dodavatele); v ČR souhrnné statistiky ERÚ a SFŽP | Instalace podle měsíce a území, někdy podle dodavatele: skutečný objem, ne odhady |
| Rozšiřování obsluhovaných oblastí | `teardown.mjs sitemap-growth <domain>` a Wayback stránky „kde působíme“ | Nové státy a distributoři energie, datované jako tahy |
| Partneři pro financování | Údaje v patičce a FAQ, `teardown.mjs history <url>` na stránkách financování | Kdo je financuje a kdy se změnily podmínky |
| Podomní prodej a nábor obchodníků | Kariérní stránky, pracovní portály a náborová videa pro podomní týmy | Zda růst stojí na terénním prodeji a sezónní vlny náboru |
| Dealerské a partnerské programy | Stránky „Staňte se dealerem“, partnerské portály na subdoménách (`teardown.mjs subdomains <domain>`) | Zda rostou přes síť prodejních firem |
| Přítomnost u agregátorů leadů | Tržiště nabídek a srovnávače v kategorii | Závislost na koupených leadech |
| Placené sociální sítě a vyhledávání | `teardown.mjs sc-ads <name> --domain <domain>` a knihovny reklam | Nabídky („bez akontace“, záloha při výpadku) a na které státy cílí |
| ★ Stížnosti a vymáhání | Zásahy státních generálních prokurátorů, stížnosti u Better Business Bureau a `teardown.mjs cfpb <company>` pro partnery financování (v ČR rozhodnutí ČOI a dTest) | Problémy s obchodními praktikami, které mohou zastavit růst |
| Licence dodavatelů | Státní vyhledávání licencí dodavatelů (v ČR živnostenský rejstřík a oprávnění k instalacím, např. osvědčení pro instalace OZE) | Ve kterých státech mají licenci a od kdy; nové licence jsou tahy |
| Data veřejně obchodovaných firem | `teardown.mjs filings <company>` u veřejně obchodovaných instalačních firem a dodavatelů | Počty zákazníků, růst předplatitelů, náklady na získání a náklady financování |
| Produktový mix | Wayback produktových stránek a historie hlavního titulku (`teardown.mjs hero <url>`) | Kdy se hlavní nabídkou staly baterie, tepelná čerpadla nebo nabíječky |

## Pohled zevnitř

- **Nabídku si vyžádej jen pro dům, který uživatel vlastní a který by opravdu zvažoval.** Nabídka může spustit návštěvu na místě, návrh a obchodní hovor a mnoho formulářů prodává údaje několika instalačním firmám. Pokud uživatel není skutečný zájemce, používej veřejné kalkulačky až do bodu, kde chtějí adresu.
- Se souhlasem a skutečnou potřebou: vyžádej si nabídku pod skutečným jménem uživatele a pak zaznamenávej každý hovor, SMS a e-mail, čas do prvního kontaktu, formát nabídky, zobrazené možnosti financování a jak silně tlačí na podpis při první schůzce.
- Během průzkumu nikdy nikomu nedovol prověřit úvěrovou historii ani nic podepsat. Zastav se před jakoukoli žádostí o úvěr.
- To, co říkají podomní obchodníci, zaznamenávej jen z veřejných zdrojů (náborová videa, školicí obsah, který zveřejňují). Nezvi podomního obchodníka dovnitř kvůli průzkumu.

## Pravidla, která omezují kopírování

- **Podomní prodej:** pravidlo FTC Cooling-Off Rule dává kupujícím tři dny na zrušení většiny podomních prodejů a mnoho měst vyžaduje povolení pro podomní prodejce. Několik států má pro fotovoltaiku specifická pravidla podomního prodeje a informování. Než převezmeš model podomního prodeje, ověř místní pravidla. V ČR: podomní prodej často zakazují nebo omezují obce tržními řády a u smluv uzavřených při nevyžádané návštěvě má spotřebitel prodlouženou lhůtu k odstoupení — ověř aktuální znění zákona o ochraně spotřebitele.
- **Povinné informace:** Kalifornie vyžaduje k smlouvám na fotovoltaiku pro domácnosti dokument Solar Energy System Disclosure Document a další státy mají vlastní povinné informace.
- **Tvrzení o úsporách:** FTC a státní generální prokurátoři zasáhli proti zavádějícím tvrzením o úsporách z fotovoltaiky, „solárech zdarma“ a daňových odpočtech. Tvrzení o úsporách potřebují reálný základ a tvrzení o odpočtech musí odpovídat platnému právu. V ČR: tvrzení o úsporách a dotacích posuzuje ČOI jako případné klamavé obchodní praktiky; nepiš „zdarma“, pokud je instalace hrazena z dotace nebo splátek.
- **Financování:** reklamy na úvěry se řídí Truth in Lending Act. Financování PACE nyní spadá pod pravidlo CFPB o schopnosti splácet (vydané v prosinci 2024). V ČR/EU: zákon o spotřebitelském úvěru (povinné údaje včetně RPSN v reklamě).
- **Hovory a SMS:** platí pravidla souhlasu TCPA a koupené leady na fotovoltaiku byly častým zdrojem žalob podle TCPA. V ČR: telemarketing a SMS podle GDPR a zákona č. 480/2004 Sb.; koupené leady bez prokazatelného souhlasu jsou riziko.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Kalkulačka úspor, která zachytí adresu a fakturu | **free-tools**, **lead-magnets** |
| Stránky podle státu a distributora energie se skutečnými údaji o pobídkách | **programmatic-seo**, **content-strategy** |
| Nabídka baterie a zálohy stávajícím zákazníkům po výpadcích | **emails**, **offers** |
| Doporučovací program pro zákazníky s instalací | **referrals** |
| Rychlý follow-up nabídky s jasným srovnáním financování | **revops**, **sales-enablement** |
| Dealerský nebo partnerský program pro prodejní firmy | **co-marketing** |
| Landing pages a kampaně ke změnám politiky | **launch**, **ads** |

## Metriky, na které se ptát

- **Náklady na instalaci:** marketingové a obchodní náklady na dokončenou instalaci, ne na lead.
- **Míra převodu leadu na podepsanou smlouvu:** podle kanálu (podomní prodej, koupené leady, online, doporučení).
- **Míra zrušení:** podepsané smlouvy zrušené před instalací.
- **Čas do instalace a do povolení k provozu:** dny od podpisu k fungujícímu systému.
- **Míra připojení doplňků (attach rate):** baterie a další vylepšení na zákazníka s fotovoltaikou.
- **Mix financování:** podíly hotovosti, úvěru, leasingu a PPA.
- **Podíl doporučení:** instalace z doporučení zákazníků.
