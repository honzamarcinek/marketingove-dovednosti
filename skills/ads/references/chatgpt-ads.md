# ChatGPT Ads

**Ověřeno 6. prosince 2026.** Ads Manager je v betě a přístup podle účtu/trhu se liší. Než doporučíš nastavení nebo formát, znovu ověř odkazované oficiální zdroje a skutečný účet. Nedostupné důkazy zapiš jako MISSING; nevymýšlej benchmarky.

## Kdy se hodí

Zvaž ohraničený test, když kupující v konverzaci zkoumají, srovnávají nebo vybírají produkty/služby a tvoje nabídka řeší konkrétní potřebu. Začni s užitečnou landing page a měřitelným kvalifikovaným výsledkem. Nové umístění neber jako důvod rozšiřovat útratu dřív, než funguje měření a nabídka. Dostupnost pro český trh si ověř v účtu — nepředpokládej ji.

Reklamy jsou oddělené od organických doporučení: placení za reklamu neovlivňuje odpovědi ChatGPT. [Přehled formátu a doručování od OpenAI](https://help.openai.com/en/articles/20001207-ads-in-chatgpt-the-basics) popisuje reklamy pod odpověďmi a z doručování vylučuje uživatele tarifů Plus, Pro, Business a identifikované účty mladších 18 let. Nepředpokládej, že jsou dosažitelní všichni uživatelé ChatGPT.

## Cílení a formáty

- **Nastavení doručování:** ověř podporované země/lokality účtu, výběr platforem a případná nastavení publika v [nastavení kampaně](https://help.openai.com/en/articles/20001210-creating-campaigns-for-chatgpt-ads). Některé nové self-serve účty mají zpočátku způsobilost jen pro domovskou zemi. Výběr dalších zemí toto omezení nepřebije. Používej explicitně zahrnuté lokality a vyloučení; nápověda (hint) je vynutit neumí.
- **Relevance:** [kontextové nápovědy](https://help.openai.com/en/articles/20001521-writing-context-hints-for-chatgpt-ads) reklamní sestavy popisují skutečné detaily produktu, potřeby a situace. Nejsou to klíčová slova v přesné shodě, zaručené cílení publika ani instrukce k umístění. Seskupuj příbuzné use casy a při změně nabídky aktualizuj fakta.
- **Standardní kreativa:** formáty s jedním a více obrázky sdílejí jeden titulek, popis a landing page. Aktuální limity jsou 50 znaků titulku a 100 znaků popisu. Vícesnímkové karusely používají 4–6 čtvercových obrázků. Reklamy z produktového feedu jsou samostatný formát řízený katalogem. Než začneš vyrábět podklady, zkontroluj [aktuálního průvodce formáty](https://help.openai.com/en/articles/20001207-ads-in-chatgpt-the-basics).
- **Sponsored Business Agents:** způsobilí inzerenti mohou připojit publikovaného agenta ke kampani s optimalizací na konverze se zapnutými chaty s agentem. Zákazníci mohou chatovat nebo navštívit web; samotné publikování agenta doručování reklam nespustí. Přístup se postupně rozšiřuje. Řiď se [průvodcem Agent builderem](https://help.openai.com/en/articles/20001651-setting-up-a-sponsored-business-agent-in-ads-manager), otestuj fakta o produktu, dostupnost, zásady a nepodporované otázky a soukromá data drž mimo obchodní informace/pokyny.

## První test

1. Potvrď správnou firmu/účet, roli, přístup k trhu, připravenost fakturace, schválený strop rozpočtu a podmínku zastavení. Před aktivací projdi celé nastavení; onboarding první kampaně může po kontrole reklamy zpřístupnit k doručování, takže nepublikuj jen proto, abys odkryl nastavení plánování.
2. Vyber jeden skutečný use case, jeden cíl a pár variant kreativy. Při testování sdělení drž geografii, nabídku a definici konverze stabilní. Na copy použij **ad-creative**.
3. Definuj obchodní výsledek, například kvalifikovaný lead nebo dokončený nákup. Než kampaň vytvoříš, ověř dostupný cíl kampaně a podporovanou optimalizační událost. Nastavení Pixel/CAPI předej skillu **conversion-tracking** a tam, kde je to možné, zachovej skutečné reference kliku `oppref` přes přesměrování; nikdy nevymýšlej identifikátory ani konverze.
4. Označené návštěvy, výsledky z backendu/CRM a výsledky přiřazené platformou sleduj odděleně. Pokud posíláš prohlížečovou i serverovou kopii jedné akce, použij stejné ID události. Řiď se požadavky na souhlas a podporovaná data v [Conversion Measurement](https://help.openai.com/en/articles/20001409-conversion-measurement); v EU navíc platí souhlas s cookies a GDPR.
5. Porovnávej dokončená pozorovací okna se schváleným cílem CPA/návratnosti. Drž doručování, kliky, kvalifikované výsledky a tržby oddělené. Při dohodnuté podmínce zastav nebo prověř; neškáluj jen podle CTR nebo počtu chatů s agentem.

## Reporting a aktuální limity

[Reporting v Ads Manageru](https://help.openai.com/en/articles/20001214-measure-results) zahrnuje metriky doručování/útraty a přiřazené konverze, pokud jsou nastavené. Order Created Sales/ROAS používají přiřazené události `order_created`; ostatní události do těchto sloupců nepřispívají. Než prohlásíš metriku za nedostupnou, zkontroluj vybrané sloupce a exporty.

- Zobrazení/kliky se obvykle obnovují zhruba po 15 minutách, útrata zhruba po 7–8 hodinách a přiřazené konverze mohou trvat 24–48 hodin. Jsou to odhady; řiď se uzávěrkou reportingu účtu a počítej s revizemi.
- Konverze se ve výchozím stavu připisují k datu interakce s reklamou, které byla přiřazena. Před srovnáním s CRM sjednoť základ data, časové pásmo, konverzní událost a okna kliku/zobrazení. Aktuální reporting podporuje okna kliku 7/14/30 dní a okna zobrazení 0/1 den. Tyto volby reportingu nemění nabídky ani optimalizaci.
- Přijatá událost není důkaz atribuce ani přírůstkových prodejů. Součty platformy se mohou lišit od tvého backendu a tam, kde je to dostupné, mohou zahrnovat modelované konverze; na sladění použij **attribution**, nikdy nesčítej konkurující si nároky platforem.

Pokud používáš [plugin Ads Manageru](https://help.openai.com/en/articles/20001558-use-the-chatgpt-ads-manager-plugin), rozlišuj jeho přístup od plného rozhraní: nedostává hodnoty konverzí a neumí reportovat tržby/ROAS. Diagnostika nedávných syrových událostí pokrývá jen posledních 50 událostí za předchozích 15 minut. Fakturace a správa identity zůstávají v Ads Manageru a vytváření reklam s business agentem plugin nepodporuje. Opakované revize jsou jen pro čtení. Každý podporovaný následný zápis ber jako samostatný návrh: před akcí potvrď přesný účet, navrhovanou změnu, útratu a veřejné podklady.
