# Modely lead scoringu

Podrobné šablony scoringu, ukázkové modely podle typu byznysu a vodítka ke kalibraci.

## Šablona explicitního scoringu (fit)

### Atributy firmy

| Atribut | Kritérium | Body |
|-----------|----------|--------|
| **Velikost firmy** | 1–10 zaměstnanců | +5 |
| | 11–50 zaměstnanců | +10 |
| | 51–200 zaměstnanců | +15 |
| | 201–1000 zaměstnanců | +20 |
| | 1000+ zaměstnanců | +15 (pokud se nezaměřujete na enterprise, pak +25) |
| **Obor** | Primární cílový obor | +20 |
| | Sekundární cílový obor | +10 |
| | Necílový obor | 0 |
| **Tržby** | Pod 1 mil. USD | +5 |
| | 1–10 mil. USD | +10 |
| | 10–100 mil. USD | +15 |
| | 100 mil. USD+ | +20 |
| **Geografie** | Primární trh | +10 |
| | Sekundární trh | +5 |
| | Necílový trh | 0 |

- **V ČR:** firmy jsou v průměru menší než v USA — pásma velikosti a obratu posuň podle svého ICP níž a obrat uváděj v Kč; firmografii lze ověřit v ARES nebo obchodním rejstříku.

### Atributy kontaktu

| Atribut | Kritérium | Body |
|-----------|----------|--------|
| **Pozice** | C-level (CEO, CTO, CMO) | +25 |
| | Úroveň VP | +20 |
| | Úroveň ředitele | +15 |
| | Úroveň manažera | +10 |
| | Řadový specialista | +5 |
| **Oddělení** | Primární nákupní oddělení | +15 |
| | Sousední oddělení | +5 |
| | Nesouvisející oddělení | 0 |
| **Seniorita** | Rozhodovatel | +20 |
| | Ovlivňovatel | +10 |
| | Koncový uživatel | +5 |

### Technologické atributy

| Atribut | Kritérium | Body |
|-----------|----------|--------|
| **Technologický stack** | Používá doplňkový nástroj | +15 |
| | Používá konkurenci | +10 (rozumí kategorii) |
| | Používá nástroj, který nahrazujete | +20 |
| **Technologická vyspělost** | Moderní stack (cloud, orientace na SaaS) | +10 |
| | Zastaralý stack | +5 |

---

## Šablona implicitního scoringu (zapojení)

### Signály vysokého záměru

| Signál | Body | Úbytek |
|--------|--------|-------|
| **Žádost o demo** | +30 | Žádný |
| **Návštěva stránky s ceníkem** | +20 | −5 za týden |
| **Registrace do trialu** | +25 | Žádný |
| **Formulář „kontaktovat obchod“** | +30 | Žádný |
| **Stránka s případovou studií (2+)** | +15 | −5 za 2 týdny |
| **Návštěva srovnávací stránky** | +15 | −5 za týden |
| **Použitá ROI kalkulačka** | +20 | −5 za 2 týdny |

### Signály středního záměru

| Signál | Body | Úbytek |
|--------|--------|-------|
| **Registrace na webinář** | +10 | −5 za měsíc |
| **Účast na webináři** | +15 | −5 za měsíc |
| **Stažení whitepaperu** | +10 | −5 za měsíc |
| **Návštěva blogu (3+ za týden)** | +10 | −5 za 2 týdny |
| **Klik v e-mailu** | +5 za klik | −2 za měsíc |
| **Otevření e-mailu (3+)** | +5 | −2 za měsíc |
| **Zapojení na sociálních sítích** | +5 | −2 za měsíc |

### Signály nízkého záměru

| Signál | Body | Úbytek |
|--------|--------|-------|
| **Jedna návštěva blogu** | +2 | −2 za měsíc |
| **Otevření newsletteru** | +2 | −1 za měsíc |
| **Jedno otevření e-mailu** | +1 | −1 za měsíc |
| **Návštěva jen domovské stránky** | +1 | −1 za týden |

### Signály používání produktu (PLG)

| Signál | Body | Úbytek |
|--------|--------|-------|
| **Vytvořený účet** | +15 | Žádný |
| **Dokončený onboarding** | +20 | Žádný |
| **Použitá hlavní funkce (3+ krát)** | +25 | −5 za měsíc neaktivity |
| **Pozvaný člen týmu** | +25 | Žádný |
| **Dosažený limit použití** | +20 | −10 za měsíc |
| **Export dat** | +10 | −5 za měsíc |
| **Připojená integrace** | +15 | Žádný |
| **Denně aktivní 5+ dní** | +20 | −10 za 2 týdny neaktivity |

---

## Signály negativního scoringu

| Signál | Body | Poznámky |
|--------|--------|-------|
| **E-mailová doména konkurenta** | −50 | Automaticky označit ke kontrole |
| **Studentský e-mail (.edu)** | −30 | V některých případech může být platný |
| **Osobní e-mail (gmail, yahoo)** | −10 | Méně relevantní pro B2B; u SMB uprav |
| **Odhlášení z e-mailů** | −20 | Snížit skóre zapojení |
| **Tvrdý bounce** | −50 | Vyřadit ze scoringu |
| **Stížnost na spam** | −100 | Vyřadit ze všech sekvencí |
| **Pozice: student/stážista** | −25 | Nízká nákupní pravomoc |
| **Pozice: konzultant** | −10 | Může hodnotit pro klienta |
| **Žádná návštěva webu za 90 dní** | −15 | Úbytek skóre |
| **Neplatné telefonní číslo** | −10 | Signál kvality dat |
| **Navštívil jen stránku Kariéra** | −30 | Pravděpodobně uchazeč o práci |

- **V ČR:** osobní e-mail zahrnuje i seznam.cz, email.cz, centrum.cz a volny.cz; u malých českých firem a živnostníků je běžný, takže u SMB postih zmírni.

---

## Ukázkové scoringové modely

### Model 1: PLG SaaS (ACV 500–5 000 USD)

**Váha: 30 % fit / 70 % zapojení (silně upřednostni používání produktu)**

**Kritéria fitu:**
- Velikost firmy 10–500: +15
- Cílový obor: +10
- Role manažer a výš: +10
- Používá doplňkový nástroj: +10

**Kritéria zapojení:**
- Vytvořil bezplatný účet: +15
- Dokončil onboarding: +20
- Použil hlavní funkci 3+ krát: +25
- Pozval člena týmu: +25
- Narazil na limit použití: +20
- Návštěva stránky s ceníkem: +15

**Negativní:**
- Osobní e-mail: −10
- Žádné přihlášení 14 dní: −15
- Doména konkurenta: −50

**Práh MQL: 60 bodů**
**Rekalibrace: měsíčně** (rychlá zpětná vazba při vysokém objemu)

---

### Model 2: Enterprise sales-led (ACV 50 000+ USD)

**Váha: 60 % fit / 40 % zapojení (při tomto ACV je fit kritický)**

**Kritéria fitu:**
- Velikost firmy 500+: +20
- Tržby 50 mil. USD+: +15
- Cílový obor: +15
- Pozice VP a výš: +20
- Potvrzený rozhodovatel: +15
- Používá konkurenci: +10

**Kritéria zapojení:**
- Žádost o demo: +30
- Zapojeno více stakeholderů: +20
- Účast na webináři pro vedení: +15
- Stažený ROI průvodce: +10
- Návštěva stránky s ceníkem 2+: +15

**Negativní:**
- Firma je příliš malá (<100): −30
- Jen řadový specialista: −15
- Doména konkurenta: −50

**Práh MQL: 75 bodů**
**Rekalibrace: čtvrtletně** (delší obchodní cykly, menší vzorek)

---

### Model 3: Hybrid pro střední segment (ACV 5 000–25 000 USD)

**Váha: 50 % fit / 50 % zapojení (vyvážený přístup)**

**Kritéria fitu:**
- Velikost firmy 50–1000: +15
- Cílový obor: +10
- Pozice manažer až VP: +15
- Cílová geografie: +10
- Používá doplňkový nástroj: +10

**Kritéria zapojení:**
- Žádost o demo nebo registrace do trialu: +25
- Návštěva stránky s ceníkem: +15
- Stažení případové studie: +10
- Účast na webináři: +10
- Zapojení v e-mailech (3+ kliky): +10
- Návštěvy blogu (5+ stránek): +10

**Negativní:**
- Osobní e-mail: −10
- Žádné zapojení 30 dní: −10
- Doména konkurenta: −50
- Pozice student/stážista: −25

**Práh MQL: 65 bodů**
**Rekalibrace: čtvrtletně**

---

## Kalibrace prahu

### Nastavení počátečního prahu

1. **Nejdřív definuj rozhodnutí a výsledek.** Například oskóruj vhodný lead při jeho první kvalifikační revizi a predikuj výhru během následujících 90 dnů. Použij horizont odpovídající tvému obchodnímu cyklu. Vyber celou kohortu vhodných leadů, včetně těch, které nikdy nebyly povýšeny na MQL; ponech vyhrané i prohrané výsledky a nevyřešené leady drž zvlášť, dokud jejich pozorovací okno nedozraje.
2. **Rekonstruuj vlastnosti k okamžiku rozhodnutí.** Použij jen atributy a události, které byly tehdy dostupné, včetně času, kdy je CRM skutečně přijalo. Současné hodnoty v CRM a celoživotní aktivita leadu nejsou historické snímky. Vyřaď pozdější změny fází, stav uzavření, onboarding a pozvánky kolegů, pokud nastaly po hranici pro scoring. Produktové události před touto hranicí zůstávají platnými PLG signály. Pokud historie chybí, sbírej snímky do budoucna a retrospektivní vyhodnocení označ jako neúplné.
3. **Rozděl data dřív, než začneš ladit.** Dřívější kohorty použij k vývoji vah a volbě prahu a pozdější, plně pozorovanou kohortu si ponech jako nedotčený holdout. Výsledkové štítky vývojových dat musí být dozrálé a dostupné před prvním kvalifikačním rozhodnutím v holdoutu; kohorty, jejichž výsledková okna tuto trénovací hranici přesahují, vyřaď nebo odlož. Zabraň tomu, aby související kontakty/obchody ze stejného účtu prosakovaly mezi oddíly. Pravidla vlastností, váhy a práh zmraz dřív, než vyhodnotíš holdout; nikdy je nelaď na jeho výsledcích. Viz [vodítka k úniku dat](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage) a [validace s časovým uspořádáním](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html).
4. **Práh zvol podle nákladů a kapacity obchodu.** Na vývojových datech porovnej se současným pravidlem routingu precision (výhry mezi označenými leady), recall (označené výhry mezi všemi výhrami), falešně pozitivní, promeškané výhry a pracovní zátěž. Zachycení 80 % výher samo o sobě užitečný práh nezakládá: neříká nic o tom, na kolika nevítězných leadech musí obchod pracovat.
5. **Zmrazené pravidlo vyhodnoť na holdoutu.** Reportuj data kohort, hranici a výsledkový horizont, počty vhodných a vyřešených leadů, precision/recall, počty falešně pozitivních/negativních a očekávané náklady na revizi nebo příspěvek za označených předpokladů. Porovnej stejnou populaci se stávajícím pravidlem. Malé nebo neúplné kohorty jsou neprůkazné; retrospektivní skóre není důkazem přírůstkových tržeb. Před širokým nasazením spusť pilot s monitoringem a možností návratu.

- **V ČR:** při menších objemech leadů budou holdouty malé — počítej s delšími okny sběru dat nebo s jednodušším modelem a výsledky uváděj jako orientační.

**Příklad úniku dat (ilustrativní):** lead má při kvalifikaci 20 bodů, pak poté, co se stane zákazníkem, získá 20 za onboarding a 25 za pozvání kolegy. Oskórování dnešního záznamu dá 65, což zdánlivě překonává práh 60 bodů. Historické kvalifikační skóre ale bylo 20; pozdějších 45 bodů nelze použít jako důkaz, že by pravidlo tuto výhru odhalilo.

[Dokumentace scoringu HubSpotu](https://knowledge.hubspot.com/scoring/understand-the-lead-scoring-tool) popisuje scoring aktuálních vlastností záznamu a událostí s filtry časového rámce. Tyto produktové možnosti samy o sobě nerekonstruují, co bylo známo v okamžiku minulého kvalifikačního rozhodnutí.

### Frekvence kalibrace

| Typ byznysu | Frekvence rekalibrace | Proč |
|---------------|------------------------|-----|
| PLG / vysoký objem | Měsíčně | Rychlá zpětná vazba, hodně dat |
| Střední segment | Čtvrtletně | Středně dlouhý cyklus |
| Enterprise | Čtvrtletně až pololetně | Dlouhé cykly, malý vzorek |

### Kroky kalibrace

1. **Znovu sestav kohortu vhodných leadů se snímky k okamžiku rozhodnutí** a dozrálými výsledky, včetně leadů pod prahem; data jen z MQL nedokážou změřit promeškané výhry mezi vyřazenými leady.
2. **Porovnej zmrazený model se skutečnými výsledky a se současným výchozím routingem** na stejné populaci. Reportuj precision, recall, falešně pozitivní/negativní a pracovní zátěž obchodu s velikostmi vzorků.
3. **Změny vah a prahu navrhuj jen na vývojových datech.** Odděl posun trhu od chybějící historie, změněných definic a opožděných výsledkových štítků.
4. **Kandidáta před povýšením ověř na novém pozdějším holdoutu.** Holdout použitý k výběru změny se stává vývojovými daty; pro další rozhodnutí si ponech jinou nedotčenou kohortu.
5. **Verzuj model a uchovej záznam o rozhodnutí:** pravidla hranice pro vlastnosti, data kohort, váhy, práh, výsledky, vlastníka a postup návratu. Změny komunikuj obchodu a pilot monitoruj.

### Varovné signály, že model potřebuje rekalibraci

- Míra přijetí MQL → SQL klesne pod 30 %
- Obchod soustavně odmítá MQL jako „nepřipravené“
- Leady s vysokým skóre nekonvertují; leady s nízkým skóre ano
- Objem MQL vyskočí bez odpovídajících tržeb
- Od poslední kalibrace došlo ke změnám produktu/trhu
