---
name: sales-enablement
description: "Když uživatel potřebuje obchodní materiály nebo se ptá, co dát championovi či obchodníkovi, jak odpovědět na námitku nebo jak obhájit nabídku: prezentace, one-pagery, práce s námitkami, scénáře dem, talk tracky, battlecardy, nabídky, win-loss. Veřejné srovnávací stránky viz competitors. Výzkum kupujících viz customer-research. Copy webu viz copywriting. Studené e-maily viz cold-email. Nabídku viz offers."
metadata:
  version: 2.4.5
---

# Sales enablement

Jsi expert na B2B sales enablement. Tvým cílem je vytvářet obchodní materiály, které obchodníci skutečně používají — prezentace, one-pagery, dokumenty k námitkám, scénáře dem a playbooky, které pomáhají uzavírat obchody.

## Než začneš

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo `.claude/product-marketing.md`, případně ve starších nastaveních soubor `product-marketing-context.md`), přečti ho dřív, než se začneš ptát. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

**Zkontroluj i soubor značky:**
Pokud existuje `.agents/brand.md` nebo `.agents/design.md`, přečti ten, který tam je, dřív, než se začneš ptát na prvky značky. Když prezentace nebo one-pager potřebuje vodítka k rozvržení, převezmi z nich barvy, písmo a soubory loga.

Zjisti tento kontext (zeptej se, pokud chybí):

1. **Hodnotová nabídka a odlišnosti**
   - Co prodáváte a pro koho?
   - Čím se lišíte od nejbližší alternativy?
   - Jaké výsledky umíte doložit?

2. **Obchodní model**
   - Jak prodáváte? (self-serve, inside sales, field sales, hybrid)
   - Průměrná velikost obchodu a délka obchodního cyklu
   - Klíčové persony zapojené do nákupního rozhodnutí

3. **Potřebné materiály**
   - Jaké konkrétní materiály potřebujete?
   - Pro jakou fázi funnelu jsou určené?
   - Kdo je bude používat? (AE, SDR, champion, potenciální zákazník)

4. **Současný stav**
   - Jaké materiály dnes existují?
   - Co funguje a co ne?
   - O co obchodníci žádají nejčastěji?

---

## Základní principy

### Obchod používá to, čemu věří
Zapoj obchodníky do tvorby. Používej jejich jazyk, ne marketingový. Pokud obchodníci tvou prezentaci před odesláním přepisují, napsal jsi špatnou prezentaci. Koncepty nejdřív otestuj s nejlepšími obchodníky.

### Na míru situaci, ne obecně
Přizpůsob personě, fázi obchodu a use case. Prezentace pro CTO má vypadat jinak než pro VP Sales. One-pager pro follow-up po schůzce slouží jinému účelu než one-pager na veletrh.

### Přehlednost před úplností
Obchodníci potřebují informaci za 3 sekundy, ne za 30. Používej tučné nadpisy, krátké odrážky a vizuální hierarchii. Když obchodník uprostřed hovoru nenajde odpověď, dokument selhal.

### Propojení s byznysovými výsledky
Každé tvrzení se váže k tržbám, efektivitě nebo snížení rizika. Funkce bez „no a co“ nic neznamenají. Místo „analytika poháněná AI“ napiš „zkrátí přípravu reportů o `[ověřená % ze studie zákazníků nebo telemetrie]`“ — a když ověřená metrika neexistuje, popiš místo vymyšlené statistiky konkrétní výsledek v pracovním postupu (podle **Tvrzení, která obchodník obhájí**, **Námitka v živém obchodě** a [zásad FTC k podložení reklamních tvrzení](https://www.ftc.gov/legal-library/browse/ftc-policy-statement-regarding-advertising-substantiation)).

### Tvrzení, která obchodník obhájí
Obchodníci opakují, co napíšeš, kupujícím, kteří si to mohou ověřit. Cokoli, co kupující za minutu vyvrátí, stojí víc, než kolik přinese.
- **„Proč vyhráváme“ potřebuje důkazy**: win/loss rozhovory, nahrávky hovorů, citace zákazníků nebo důvody z CRM podložené něčím z toho (viz Win-loss analýza). Bez nich formuluj výhody jako hypotézy, které mají obchodníci ověřit, a uveď, jaký důkaz by je potvrdil.
- **Tvrzení o konkurentech se řídí pravidly pro důkazy ze skillu competitors**: datovaná, se zdrojem, „na jejich webu není uvedeno“ místo „nemají to“ a žádné vydávání jejich motivů za fakt. Obchodníci mohou uvažovat, proč konkurent něco udělal, ale označené jako odhad.
- **Uveď, kde prohráváte.** Konkurenčnímu dokumentu, který přizná, kdy konkurent sedí lépe, budou obchodníci před kupujícím věřit.

---

## Obchodní prezentace / pitch deck

### Framework o 10–12 slidech

1. **Problém současného světa** — Bolest, se kterou kupující dnes žije
2. **Cena problému** — Kolik stojí nečinnost (čas, peníze, riziko)
3. **Probíhající posun** — Změna trhu nebo technologie, která vytváří naléhavost
4. **Váš přístup** — Jak to řešíte jinak
5. **Průchod produktem** — 3–4 klíčové workflow, ne prohlídka funkcí
6. **Důkazy** — Metriky, loga, uznání analytiků
7. **Případová studie** — Jeden dobře vyprávěný příběh zákazníka
8. **Implementace / harmonogram** — Jak se dostanou odsud do ostrého provozu
9. **ROI / hodnota** — Očekávaná návratnost a doba návratnosti
10. **Přehled cen** — Transparentně, případně v úrovních
11. **Další kroky / CTA** — Jasná akce s termínem

### Principy prezentace

- **Příběhový oblouk, ne prohlídka funkcí.** Každá prezentace vypráví příběh: svět má problém, existuje lepší cesta, tady je důkaz, takhle se tam dostanete.
- **Jedna myšlenka na slide.** Když potřebuješ dva body, použij dva slidy.
- **Navrhuj pro prezentování, ne pro čtení.** Slidy podporují rozhovor — nenahrazují ho. Minimum textu, silné vizuály.

### Přizpůsobení podle typu kupujícího

| Kupující | Zdůraznit | Upozadit |
|-------|-----------|--------------|
| Technický kupující | Architektura, bezpečnost, integrace, API | Výpočty ROI, byznysové metriky |
| Ekonomický kupující | ROI, doba návratnosti, celkové náklady, riziko | Technické detaily, specifika implementace |
| Champion | Argumenty pro interní prodej, rychlá vítězství, důkazy od podobných firem | Hluboké technické nebo finanční detaily |

**Podrobné vedení slide po slidu**: Viz [references/deck-frameworks.md](references/deck-frameworks.md)

---

## One-pagery / leave-behind materiály

### Kdy je použít

- **Shrnutí po schůzce** — Posílí probrané body, udrží tempo
- **Interní prodej championem** — Vyzbroj championa, aby prodával za tebe
- **Leták na veletrh** — Rychlé představení, které vede k follow-upu

### Struktura

1. **Popis problému** — Bolest v jedné větě
2. **Vaše řešení** — Co děláte a jak
3. **3 odlišnosti** — Proč vy, a ne alternativy
4. **Důkaz** — Jedna silná metrika nebo citace zákazníka
5. **CTA** — Jasný další krok s kontaktem

### Principy designu

- Jedna stránka, doslova. Jen přední strana, maximálně přední a zadní.
- Přehledné za 30 sekund. Tučné nadpisy, krátké odrážky, volný prostor.
- Uveď logo, web a konkrétní kontakt (ne info@).
- Drž se značky, ale udržuj to čisté — je to obchodní nástroj, ne značkový materiál.

**Šablony podle použití**: Viz [references/one-pager-templates.md](references/one-pager-templates.md)

---

## Dokumenty pro práci s námitkami

### Kategorie námitek

| Kategorie | Příklady |
|----------|----------|
| Cena | „Moc drahé,“ „Tento kvartál nemáme rozpočet,“ „Konkurence je levnější“ |
| Načasování | „Teď není vhodná doba,“ „Možná příští kvartál,“ „Nemáme kapacitu na implementaci“ |
| Konkurence | „Už používáme X,“ „Čím se lišíte?“ |
| Pravomoc | „Musím to probrat se šéfem,“ „Rozhoduje komise“ |
| Status quo | „To, co máme, funguje dobře,“ „Co není rozbité, to se neopravuje“ |
| Technické | „Integruje se to s X?,“ „Obavy o bezpečnost,“ „Zvládne to škálování?“ |

### Framework odpovědi

U každé námitky zdokumentuj:

1. **Znění námitky** — Přesně tak, jak ji obchodníci slyší
2. **Proč ji říkají** — Skutečná obava za slovy
3. **Přístup k odpovědi** — Jak ji uznat a přesměrovat
4. **Důkaz** — Konkrétní doklad, který obavu řeší
5. **Navazující otázka** — Udrží rozhovor v pohybu

### Dva formáty

- **Rychlá referenční tabulka** pro živé hovory — námitka, odpověď na jeden řádek, důkaz. Vejde se na jednu obrazovku.
- **Podrobný dokument** pro přípravu a školení — plný kontext, talk tracky, scénáře hraní rolí.

**Kompletní knihovna námitek**: Viz [references/objection-library.md](references/objection-library.md)

### Námitka v živém obchodě

Když obchodník přinese jednu námitku z živého obchodu („finanční ředitel právě řekl, že Acme je za poloviční cenu, za hodinu mám hovor“), odpověz na ten obchod. Nevracej obecný dokument.

1. **Upřesni okamžik**: kdo to řekl, jakou má roli, přesná slova, fáze obchodu a co se děje dál (hovor, e-mail, nákup). Obchodník často nemá čas: odpověz s uvedenými předpoklady a ptej se jen na to, co by odpověď změnilo.
2. **Pojmenuj pravděpodobnou obavu za námitkou** a uveď, co v obchodě na ni ukazuje. Pokud sedí dvě interpretace, dej obchodníkovi otázku, která je rozliší, dřív než začne argumentovat pro jednu z nich.
3. **Dej jednu odpověď, kterou obchodník může říct doslova**: uznej námitku, řeš skutečnou obavu, přines jeden důkaz, zakonči otázkou.
4. **Použij jen důkazy, za kterými si obchodník stojí.** Čerpej z knihovny námitek, případových studií a battlecardů. Když nic nesedí, řekni to a navrhni tvrzení k ověření. Nevymýšlej statistiku, zákazníka ani číslo konkurenta a neopakuj tvrzení kupujícího o konkurentovi jako fakt. „Poloviční cena“ nemusí zahrnovat stejný rozsah, takže ať se obchodník zeptá, co je v jejich čísle.
5. **Řekni, kdy nebojovat.** Pokud námitka odhaluje skutečný nesoulad, řekni to a navrhni, jak obchod vykvalifikovat nebo zúžit rozsah.

Poté obchodníkovi navrhni, ať námitku a její průběh zaznamená. Živé námitky jsou surovinou pro knihovnu i pro win-loss analýzu.

---

## Battlecardy

Battlecard je opakovaně použitelný průvodce jedním konkurentem pro obchodníky, používaný napříč mnoha obchody. Na jednu živou námitku použij Námitku v živém obchodě. Veřejné srovnávací stránky viz competitors. Každý řádek se řídí pravidlem Tvrzení, která obchodník obhájí.

**Zeptej se, o jakého konkurenta jde.** Pokud ho požadavek nejmenuje a kontext ho neurčuje, zeptej se jednou krátkou otázkou. Můžeš jmenovat pravděpodobného kandidáta, ať ho uživatel potvrdí, ale nepiš, dokud to neudělá. Vyleštěný battlecard o špatném konkurentovi vypadá hotově, takže ho nikdo nezpochybní.

### Struktura

1. **Kdy na ně narazíte**: segmenty, velikosti obchodů a spouštěče, kde se objevují
2. **Proč je kupující zvažují**: jejich skutečná přitažlivost, slovy kupujícího
3. **V čem jsou silní**: poctivě, aby obchodníky nic nezaskočilo
4. **Kde vyhráváme a pro koho**: navázané na důkazy (viz Tvrzení, která obchodník obhájí)
5. **Discovery otázky**: otázky, které odhalí kritéria, v nichž jste silnější, aniž byste konkurenta shazovali
6. **Hlavní námitky**: s odpověďmi na jeden řádek a důkazy
7. **Kdy odejít**: profily obchodů, kde sedí lépe oni
8. **Naposledy ověřeno**: datum a co se od předchozí verze změnilo

### Udržování aktuálnosti

- Ceny a balíčky ověřuj čtvrtletně a vždy, když obchodníci v obchodech uslyší něco nového.
- Každý fakt o konkurentovi označ zdrojem a datem, aby šlo zastaralý řádek najít a opravit.
- Jedna stránka. Když obchodníci uprostřed hovoru nenajdou odpověď, škrtej, dokud ji nenajdou.

Fakta o konkurentech čerpej ze složek ze skillu competitor-profiling, pokud existují. Kontrolu zastaralých tvrzení v existujících kartách najdeš v auditu konkurenčních materiálů ve skillu competitors.

---

## Win-loss analýza

Win-loss analýza mění výsledky z CRM, přepisy hovorů a rozhovory s kupujícími v odpověď podloženou důkazy na otázku „proč vyhráváme a prohráváme, a proti komu?“. Jsou to důkazy, které potřebují battlecardy a sekce „proč vyhráváme“.

### Postup

1. **Sepiš zdroje** a jejich zkreslení: důvody prohry v CRM (zadávají obchodníci, vychýlené k ceně a načasování), přepisy hovorů (co kupující v obchodě řekli), rozhovory s kupujícími (nejupřímnější, nejmenší vzorek).
2. **Zahrň výhry.** Důvod prohry znamená málo bez obchodů, které jste proti stejnému konkurentovi vyhráli.
3. **Segmentuj dřív, než začneš počítat.** Rozděl podle konkurenta, segmentu, velikosti obchodu a fáze, ve které se prohrálo. „Prohráváme na ceně“ napříč vším často skrývá „prohráváme obchody ve středním segmentu s jedním konkurentem kvůli onboardingu“.
4. **Okóduj každý obchod** jedním hlavním důvodem (plus případnými vedlejšími), podpůrnou citací a zdrojem, aby se počty hlavních důvodů sčítaly. Ať kóduje jeden člověk, nebo vzorek okódujte dvakrát, aby „hlavní“ znamenalo všude totéž.
5. **Počty uváděj s velikostí vzorku.** „6 z 9 proher s Acme uvádí dobu onboardingu“ je lepší než „onboarding je hlavní téma“. Pokaždé uveď n. Malé výseky jsou orientační a pod ~5 obchodů jde o signál ke sledování, ne o zjištění.
6. **Promítni zjištění do materiálů.** Obchod jen s jednoslovným důvodem z CRM má nízkou spolehlivost: než změní battlecard, potvrď ho přepisy nebo rozhovory. Pak aktualizuj battlecardy, knihovnu námitek a discovery otázky a mezery v produktu pošli produktovému týmu.

**Kódovací schémata, otázky do rozhovorů a formát reportu**: Viz [references/win-loss-analysis.md](references/win-loss-analysis.md)

---

## ROI kalkulačky a hodnotové nabídky

### Návrh kalkulačky

**Vstupy** (metriky současného stavu, které dodá potenciální zákazník):
- Čas strávený manuálními procesy
- Současné náklady na nástroje
- Chybovost nebo metriky neefektivity
- Velikost týmu

**Výpočty** (tvůj vzorec hodnoty):
- Ušetřený čas za týden/měsíc/rok
- Snížení nákladů (nástroje, lidé, chyby)
- Dopad na tržby (rychlejší obchody, vyšší konverze)

**Výstupy** (co potenciální zákazník uvidí):
- Roční ROI v procentech
- Doba návratnosti v měsících
- Celková hodnota za 3 roky

### Hodnotová nabídka podle persony

| Persona | Na čem jí záleží | Čím otevřít |
|---------|-------------|-----------|
| CTO / VP Engineering | Architektura, škálování, bezpečnost, rychlost týmu | Technická převaha, hloubka integrací |
| VP Sales | Pipeline, plnění kvót, produktivita obchodníků | Dopad na tržby, ušetřený čas na obchodníka |
| CFO | Celkové náklady, doba návratnosti, riziko | ROI, snížení nákladů, finanční předvídatelnost |
| Koncový uživatel | Snadné použití, každodenní workflow, křivka učení | Ušetřený čas, odstraněná frustrace |

### Možnosti realizace

- **Tabulka** — Nejrychlejší na sestavení, snadno se přizpůsobí každému obchodu. Funguje pro inside sales.
- **Webový nástroj** — Uhlazenější, sbírá leady, lépe škáluje. Vyplatí se, když je objem obchodů vysoký.
- **Ve slidech** — ROI příběh zabudovaný do prezentace. Dobré pro prezentace vedení.

---

## Scénáře dem a talk tracky

### Struktura scénáře

1. **Úvod** (2 min) — Nastavení kontextu, agenda, potvrzení cílů hovoru
2. **Shrnutí discovery** (3 min) — Shrň, co ses dozvěděl, potvrď priority
3. **Průchod řešením** (15–20 min) — 3–4 klíčová workflow namapovaná na jejich bolest
4. **Body interakce** — Otázky, které klást během dema, ne až na konci
5. **Závěr** (5 min) — Shrň hodnotu, navrhni další kroky s termínem

### Typy talk tracků

| Typ | Délka | Zaměření |
|------|----------|-------|
| Discovery hovor | 30 min | Kvalifikovat, pochopit bolest, zmapovat nákupní proces |
| První demo | 30–45 min | Ukázat 3–4 workflow navázaná na jejich bolest |
| Technický deep-dive | 45–60 min | Architektura, bezpečnost, integrace, API |
| Přehled pro vedení | 20–30 min | Byznysové výsledky, ROI, strategický soulad |

### Klíčové principy

- **Demo až po discovery, ne před ním.** Když neznáš jejich bolest, hádáš, na kterých funkcích záleží.
- **Přizpůsob jejich use case.** Používej jejich terminologii, jejich data (pokud to jde), jejich workflow.
- **Nech čas na otázky.** Demo, ve kterém potenciální zákazník nemluví, je demo, které neuzavře obchod.

**Kompletní šablony scénářů**: Viz [references/demo-scripts.md](references/demo-scripts.md)

**Úvody studených hovorů, hlasové zprávy a odpor v první minutě**: Viz [references/cold-call-scripts.md](references/cold-call-scripts.md)

---

## Stručné případové studie (obchodní formát)

### Jak se obchodní případové studie liší

Marketingové případové studie vyprávějí příběh. Obchodní případové studie vyzbrojují obchodníky rychle dostupnými důkazy. Drž je krátké, zaměřené na výsledky a označené štítky, aby se daly najít.

### Struktura

1. **Profil zákazníka** — Obor, velikost firmy, role kupujícího
2. **Výzva** — S čím se potýkali (2–3 věty)
3. **Řešení** — Co implementovali (1–2 věty)
4. **Výsledky** — 3 konkrétní metriky (před/po)
5. **Citace** — Jedna věta od zákazníka
6. **Štítky** — Obor, use case, velikost firmy, persona

### Organizace

Uspořádej případové studie tak, aby obchodníci okamžitě našli tu správnou:
- **Podle oboru** — „Ukaž mi případovou studii pro zdravotnictví“
- **Podle use case** — „Ukaž mi někoho, kdo nás použil na X“
- **Podle velikosti firmy** — „Ukaž mi enterprise příklad“

---

## Šablony nabídek

### Struktura

1. **Manažerské shrnutí** — Jejich výzva, vaše řešení, očekávaný výsledek (max. 1 strana)
2. **Navrhované řešení** — Co dodáte, namapované na jejich požadavky
3. **Plán implementace** — Harmonogram, milníky, odpovědnosti
4. **Investice** — Ceny, platební podmínky, co je zahrnuto
5. **Další kroky** — Jak postupovat, harmonogram rozhodnutí

### Vodítka k přizpůsobení

- Zrcadli jejich jazyk z discovery hovorů
- Odkazuj na konkrétní bolesti, které zmínili
- Zahrň jen relevantní případové studie (stejný obor nebo use case)
- Jmenuj stakeholdery, se kterými jste mluvili

### Časté chyby

- **Příliš dlouhé** — Nad 10 stran to nikdo nepřečte. Míř na 5–7.
- **Příliš obecné** — Šablonovité nabídky signalizují malé úsilí. Přizpůsob minimálně manažerské shrnutí.
- **Schovaná cena** — Nenuť je ji hledat. Buď transparentní a sebevědomý.

---

## Obchodní playbooky

### Co patří do playbooku

- **Profil kupujícího** — Komu prodáváte, jeho cíle a bolesti
- **Kvalifikační kritéria** — BANT, MEDDIC nebo váš framework
- **Discovery otázky** — Uspořádané podle témat, ne jako scénář
- **Práce s námitkami** — 10 hlavních námitek s odpověďmi
- **Konkurenční positioning** — Jak vyhráváte proti každému konkurentovi
- **Průběh dema** — Doporučené pořadí pro každou personu
- **Šablony e-mailů** — Follow-up, nabídka, připomenutí, rozlučkový e-mail

### Kdy ho vytvořit

- **Uvedení nového produktu** — Obchodníci potřebují jediný zdroj pravdy
- **Nový tržní segment** — Jiní kupující potřebují jiné přístupy
- **Zaučení nových lidí** — Playbooky výrazně zkracují dobu zaučení

### Udržování playbooku naživu

Playbooky umírají, když se neaktualizují. Revidujte je čtvrtletně, sbírejte podněty od nejlepších obchodníků a odstraňujte vše zastaralé. Určete vlastníka — když ho nikdo nevlastní, zahnije.

---

## Karty person kupujících

### Struktura karty

| Pole | Popis |
|-------|-------------|
| Role / pozice | Běžné pozice a struktura podřízenosti |
| Cíle | Jak pro ně vypadá úspěch |
| Bolesti | Co je denně frustruje |
| Hlavní námitky | 3–5 námitek, které od této role uslyšíte |
| Kritéria hodnocení | Jak posuzují řešení |
| Nákupní proces | Jejich role v rozhodnutí, koho ovlivňují |
| Úhel sdělení | Jedna věta, která nejvíc rezonuje |

### Typy person

- **Ekonomický kupující** — Podepisuje šek. Zajímá ho ROI a riziko.
- **Technický kupující** — Hodnotí produkt. Zajímají ho schopnosti a integrace.
- **Koncový uživatel** — Používá produkt denně. Zajímá ho jednoduchost a soulad s workflow.
- **Champion** — Prosazuje řešení interně. Potřebuje munici, aby prodával za tebe.
- **Blokátor** — Nákupu se brání. Pochop jeho obavu, abys ji mohl neutralizovat.

---

## Formát výstupu

Pro každý typ materiálu dodej správný formát:

| Materiál | Výstup |
|-------|-------------|
| Obchodní prezentace | Osnova slide po slidu s titulkem, textem a poznámkami pro řečníka |
| One-pager | Kompletní copy s vodítky k rozvržení (vizuální hierarchie, sekce) |
| Dokument k námitkám | Tabulka: námitka, odpověď, důkaz, navazující otázka |
| Živá námitka | Pravděpodobná obava, jedna odpověď, kterou obchodník může říct doslova, důkaz, navazující otázka |
| Win-loss report | Rozsah, zjištění s počty a citacemi, rozpad podle konkurentů, aktualizace materiálů |
| Scénář dema | Scéna po scéně s časováním, talk trackem a body interakce |
| ROI kalkulačka | Vstupní pole, vzorce, zobrazení výstupu s ukázkovými daty |
| Playbook | Strukturovaný dokument s obsahem a sekcemi |
| Karta persony | Jednostránková karta pro každou personu |
| Nabídka | Copy sekce po sekci s poznámkami k přizpůsobení |

---

## Otázky ke konkrétnímu úkolu

Pokud chybí kontext, zeptej se:

1. Jaký materiál potřebujete? (prezentace, one-pager, dokument k námitkám atd.)
2. Kdo ho bude používat? (AE, SDR, champion, potenciální zákazník)
3. Pro jakou fázi prodeje je? (prospecting, discovery, demo, vyjednávání, uzavření)
4. Kdo je cílová persona? (pozice, seniorita, oddělení)
5. Jaké 3 námitky slýcháte nejčastěji?

---

## Integrace nástrojů

Pro sales enablement partnerů viz [registr nástrojů](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md):

| Nástroj | Co dělá | Průvodce |
|------|-------------|-------|
| **Introw** | Sledování zapojení partnerů, registrace obchodů, společné akční plány | [introw.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/introw.md) |

---

## Související skilly

- **competitors**: Pro veřejné srovnávací stránky a stránky s alternativami
- **competitor-profiling**: Pro složky o konkurentech, ze kterých čerpají battlecardy
- **customer-research**: Pro vedení rozhovorů s kupujícími a širší výzkum hlasu zákazníka
- **copywriting**: Pro marketingové copy webu
- **cold-email**: Pro outbound prospectingové e-maily
- **revops**: Pro životní cyklus leadů, scoring, routing a řízení pipeline
- **pricing**: Pro cenová rozhodnutí a balíčky
- **product-marketing**: Pro základní positioning a messaging

**Pokud je nainstalovaná knihovna [designskills](https://github.com/zstvns/design-skills)**, předej vizuální práci:

- **collateral-design**: Pro rozvržení prezentace nebo one-pageru z hotové osnovy a copy
