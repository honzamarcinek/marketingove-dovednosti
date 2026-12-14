# Positioning a konsenzus v odpovědích AI

LLM nejen načítají stránky. Drží si asociaci mezi vaší značkou a kategorií, segmentem a sadou silných a slabých stránek, poskládanou ze všeho, co se o vás napsalo. Tato reference popisuje, jak tuto asociaci formovat a proč se mění pomalu.

Většina z toho pochází ze zkušeností praktiků, ne z kontrolovaných studií, hlavně od Harpreeta Singha v podcastu Edwarda Sturma (E1182, „AEO Companies Are Selling You 2016 SEO“, září 2026). Tvrzení jsou označena jako anekdota nebo názor tam, kde ničím víc nejsou.

## Obsah
- Staré SEO pod novým jménem
- Positioning se mění pomalu
- Ať každý profil říká totéž
- Postupuj zpětně od fan-outu
- Segmentové a oborové stránky
- Jak zacházet s „nevýhodami“, které píšou jiní
- Hlavní termíny, kde jsou zavedení hráči už vybraní
- Co nekopírovat

---

## Staré SEO pod novým jménem

Velká část toho, co se prodává jako AEO, je klasické SEO: klíčová slova v URL, FAQ, meta popisky, stránky řešení, listicly, tiskové zprávy. Stále to funguje, protože silné organické pozice zůstávají jedním z nejlepších prediktorů viditelnosti v AI, zejména v AI funkcích Googlu.

Riziko je v tom, uplatňovat je bez znalosti historie. Taktiky, které se roky ladily (kolik FAQ, jak moc nacpaná klíčovými slovy URL, kolik téměř duplicitních stránek), se nadužívají, když je někdo prezentuje jako novinku, a výsledkem může být krátkodobý nárůst následovaný ztrátou organické návštěvnosti (názor praktika; bez citovaných dat).

**Jak to uplatnit:** než doporučíš taktiku jako „pro AI“, zeptej se, zda nejde o SEO taktiku se známým způsobem selhání, a drž ji v běžných mezích SEO. Ke statistikám dodavatelů bez zdroje nebo data buď skeptický.

---

## Positioning se mění pomalu

Značka, kterou roky znají v jednom segmentu, se nestane známou v jiném jen proto, že se změnily její stránky.

- **Repositioning:** značka ze středního trhu, která přepíše web pro enterprise, může přijít o odpovědi ve středním trhu dřív, než získá ty enterprise, a „na chvíli z LLM zmizet“. Enterprise prompty jsou už spojené se zavedenými hráči (anekdota, jeden klient).
- **Fúze a rebrandy:** převzatá značka se často přestane objevovat u promptů, které dřív vlastnila, jakmile se její stránky začlení do mateřské (pozorování praktika).
- **I lokální a specializované trhy:** v mnoha kategoriích už modely „mají vybrané vítěze“ a noví hráči startují ze ztráty (názor).

**Jak postupovat před repositioningem, rebrandem nebo fúzí** (postup praktika, ne otestovaný playbook):
1. Zaznamenej baseline pro prompty starého segmentu *i* prompty cílového segmentu.
2. Hlídej propad a upozorni stakeholdery, že může nastat. Opírá se to o zprávy praktiků, ne o kontrolovaná data.
3. Nejdřív posuň signály mimo web (profily, recenze, tisk, zápisy u analytiků, partnerské stránky), pak etapově přepisuj web, místo abys přepnul všechno najednou.
4. Stránky, které stále vyhrávají prompty starého segmentu, si nech, dokud se nová asociace neukáže ve sledování.

---

## Ať každý profil říká totéž

Modely hledají konsenzus. Vaše profily na G2, Capterra, Gartneru, Crunchbase, LinkedInu a v katalozích partnerů by vás měly popisovat se stejným segmentem, kategorií a odlišovacími znaky jako stránka O nás. Pokud cílíte na enterprise, mají ty profily říkat enterprise.

- Bezplatné profily vyplň úplně (co děláte, pro koho, pro které obory), i na platformách, za které neplatíte. V ČR k nim patří i Firmy.cz a případně Heureka.
- Text recenzí je stejně důležitý jako text profilu. Modely čtou, co na těch stránkách říkají zákazníci.
- Je to jedna z nejlevnějších dostupných změn: odpoledne úprav v profilech, které už máte.

Kombinuj s playbookem pro získávání recenzí ve skillu directory-submissions.

---

## Postupuj zpětně od fan-outu

Vytáhni skutečné dotazy na pozadí pro své klíčové prompty (metoda přes DevTools v [format-volatility.md](format-volatility.md)) a podívej se, které domény jmenují.

- Pokud první kolo fan-outu ChatGPT spouští hledání `site:` na Gartneru, G2 nebo Capterra pro tvou kategorii, jsou tyto profily tvou prioritou, často před publikováním další stránky na vlastním webu.
- Mix se liší podle kategorie a mění se v čase, takže kontroluj vlastní prompty, místo kopírování cizího seznamu. Jeden praktik viděl, jak Gartner roste ve fan-outech pro finanční software, a přesunul úsilí o recenze z G2 ke Gartneru (anekdota).

---

## Segmentové a oborové stránky

Odpovědi AI jsou čím dál personalizovanější a vnímavější k segmentům: modely řadí značky do enterprise, středního trhu nebo SMB a přiřazují je k oborům.

- Vytvoř stránky pro klíčové obory nebo segmenty, které skutečně obsluhujete („e-mail marketing pro e-commerce“, „software pro výběrová řízení pro státní správu“), s reálnými specifiky pro každý.
- Začni klíčovými segmenty. Rozsah sám o sobě problém není; téměř duplicitní stránky, které mění název oboru bez skutečné přidané hodnoty, jsou to, na co míří zásada Googlu proti obsahu ve velkém. Viz [content-types.md](content-types.md).

---

## Jak zacházet s „nevýhodami“, které píšou jiní

Affiliate weby a agregátory recenzí uvádějí u každého produktu nějakou nevýhodu, aby působily vyváženě. Zjisti, co říkají o vás.

- Pokud uvedená nevýhoda posiluje známou slabinu, kterou modely už opakují (například dlouhou implementaci), požádej vydavatele, aby použil jinou nevýhodu, která je také pravdivá a méně zásadní.
- Nikdy nežádej o odstranění negativ ani o nepravdivá tvrzení. Cílem je přesnost, ne čistý štít.

Chceš-li opravit slabinu, kterou modely opakují, řeš ji veřejně a konkrétně: klient jednoho praktika za 1,5–2 roky otočil „implementace trvá věčnost“ díky příspěvkům zakladatele o procesu, návodům s reálnými harmonogramy a konkrétnímu „4–8 týdnů“ na stránce o implementaci (anekdota). Viz také sekce „doporučeno proti“ v [citations-vs-recommendations.md](citations-vs-recommendations.md).

---

## Hlavní termíny, kde jsou zavedení hráči už vybraní

U promptů jako „nejlepší software pro e-mail marketing“ jsou zavedení hráči v trénovacích datech a na každém seznamu. Playbooky praktiků (názor, neotestováno):

- **Provozuj oba formáty.** Stránku řešení pro daný termín i listicle ve formě průvodce nákupem, protože vyhledávače je momentálně váží různě (viz [format-volatility.md](format-volatility.md)).
- **Zesiluj získané důkazy od třetích stran.** Umístění v gridech G2 a zmínky analytiků publikuj a propaguj; nesbírej je jen.
- **Obsaď několik míst na stránce výsledků.** Své YouTube video, pokrytí od tvůrců, recenzní profily a tisk, nejen vlastní stránku. Porovnej výsledky Googlu a Bingu, protože různé vyhledávače čerpají z různých backendů.
- **Ohodnoť lídra poctivě.** V průvodci „nejlepší X pro Y“ může fungovat lépe jmenovat lídra kategorie jako prvního a ukázat, kde jdete dál, než se zařadit na 1. místo (viz riziko sebepropagačních listiclů v [citations-vs-recommendations.md](citations-vs-recommendations.md)).

---

## Co nekopírovat

Stejný díl podcastu zmiňuje taktiky, které tento skill nedoporučuje:

- **Vymyšlená ocenění nebo „recenzní“ weby provozované značkou** prezentované jako nezávislé. Jde o neautentické zmínky a falešné recenze nebo recenze se zavádějícím původem můžou porušit pravidlo FTC z roku 2024 o spotřebitelských recenzích a referencích (16 CFR Part 465). V ČR/EU je zakazuje zákon o ochraně spotřebitele (nekalé obchodní praktiky).
- **Rychle stárnoucí triky s tiskovými zprávami** (které levné agentury syndikují do kterých médií). Pokud tiskové zprávy používáš, ověř před zaplacením, že cílové stránky jsou zaindexované; média to mění bez upozornění.
