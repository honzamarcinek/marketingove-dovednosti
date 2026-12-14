# B2B prospecting — reference

Pro situace, kdy uživatel prodává B2B mimo SaaS — služby, agentury, výrobci, střední a velké firmy, firmy poskytující odborné služby.

---

## Signály ICP, na kterých záleží (větev B2B)

### Firmografické signály

- **Obor / vertikála** — kódy NAICS nebo SIC, pokud záleží na přesnosti (v ČR/EU klasifikace CZ-NACE, kterou uvádí ARES)
- **Velikost firmy** — pásmo počtu zaměstnanců, pásmo obratu, počet poboček
- **Geografie** — relevantní kvůli časovým pásmům, regulaci, požadavkům na práci na místě
- **Byznys model** — služby vs. produkt vs. distribuce; B2B vs. B2B2C
- **Vlastnictví** — nezávislá firma, ve vlastnictví PE fondu, veřejně obchodovaná, rodinná — ovlivňuje způsob nákupu

### Nákupní signály

- **Spouštěcí události**: nový člen vrcholového vedení, nedávná akvizice nebo prodej části firmy, IPO/investice, otevření nové pobočky, nedávný rebranding, oznámení expanze
- **Signály u dodavatelů**: veřejně vypsaná výběrová řízení, náklady na změnu dodavatele v poslední čtvrtletní zprávě, období obnovy smluv
- **Provozní signály**: nedávné propouštění (tlak na náklady) nebo rychlý nábor (tlak na kapacity)
- **Zmínky v médiích**: spuštění nové iniciativy, vstup na nový trh, změna regulace, která nutí jednat
- **PR / tisk**: cokoli, co signalizuje „tahle firma se právě teď mění“

### Signály úpadku

- Opakované bankroty nebo provozy „vysáté“ PE fondem
- Negativní růst + titulky o škrtání nákladů
- Stagnace vlastnictví (malá rodinná firma bez motivace růst)
- Fluktuace na straně kupujícího (3+ marketingoví ředitelé za 2 roky)

---

## Zdroje pro hledání (větev B2B)

### Tier 1 — primární hledání

- **Apollo**: nejlepší obecná B2B firmografika + hledání kontaktů
- **ZoomInfo**: enterprise B2B + intent signály (od středních firem výš)
- **LinkedIn Sales Navigator**: hledání podle oboru + role + signálu; zlatý standard pro mapování rozhodovatelů (ručně)
- **Clay**: když potřebuješ vlastní waterfall dotazy (např. obohatit záznamy z Apolla Hunterem a pak waterfall agregátorem)

### Tier 2 — oborové katalogy

- **Crunchbase / Pitchbook**: firmy s investicemi
- **D&B Hoovers**: firmografika velkých tradičních B2B firem
- **Státní / národní obchodní registry**: pro ověřené údaje o založení firmy (v ČR ARES a obchodní rejstřík na justice.cz — statutáři, sbírka listin s účetními závěrkami)
- **Seznamy členů oborových asociací**: profesní sdružení často zveřejňují seznamy členů (v ČR např. Hospodářská komora, oborové svazy)
- **Seznamy vystavovatelů na veletrzích**: signalizují aktivní účast ve vertikále
- **Databáze veřejných zakázek a nákupu** (např. Procore pro stavebnictví): signály specifické pro vertikálu; v ČR Věstník veřejných zakázek a profily zadavatelů

### Tier 3 — sledování spouštěcích událostí

- **Google Alerts / Feedly**: klíčová slova spouštěčů („akvizice“, „nastupuje“, „expanze“, „získala investici“, „oznamuje“; anglicky „acquired“, „hires“, „expansion“, „raises“, „announces“)
- **PR Newswire / Business Wire**: oznámení řízená firmou (v ČR tiskové zprávy na webech firem a v oborových médiích)
- **Podání u SEC** (veřejně obchodované firmy): zveřejnění podstatných změn
- **Podání ve státních registrech**: vznik nové entity, zrušení (v ČR změny zapsané v obchodním rejstříku, např. nový jednatel)

---

## Kvalifikační checklist (větev B2B)

- [ ] Obor / vertikála odpovídá ICP (pokud možno použij uznávanou klasifikaci)
- [ ] Velikost firmy v rozsahu (zaměstnanci nebo obrat)
- [ ] Geografie sedí
- [ ] Alespoň jedna spouštěcí událost za posledních 90–180 dní
- [ ] Existuje role rozhodovatele (CEO, COO, VP Operations, ředitel X — odpovídá profilu kupujícího)
- [ ] E-mailový kontakt jde ověřit (pojmenovaná role > obecný info@ catch-all)
- [ ] U firmografických tvrzení jsou zaznamenané URL zdrojů
- [ ] Žádná vylučovací kritéria (zavřená, po akvizici pozastavená, opakovaně v bankrotu, mimo ICP; u českých firem v likvidaci nebo insolvenci)

---

## Výstupní sloupce (větev B2B)

Doporučené sloupce CSV:

```csv
score,company,domain,industry,naics_code,size_band,revenue_band,country,city,trigger_event,trigger_date,contact_name,contact_title,contact_email,email_status,linkedin_url,source_urls,why_prospect,confidence,verified_date,notes
```

Pro tabulku v chatu zkrať na: Skóre | Firma | Obor | Velikost | Spouštěč | Kontakt | Stav e-mailu | Jistota.

---

## Výběr top cílů pro oslovení (B2B)

U 3–5 nejlepších Hot leadů upřednostni:

1. **Čerstvost spouštěcí události** — 30 dní porazí 6 měsíců
2. **Konkrétnost spouštěcí události** — nový CMO v roli tvého kupujícího porazí „firma je ve zprávách“
3. **Dosažitelnost rozhodovatele** — jmenovitý kontakt s ověřeným e-mailem + LinkedInem porazí pouhou roli
4. **Přesnost shody s vertikálou** — přesná shoda NAICS porazí „příbuzný obor“

Zdůvodnění každého top cíle jmenuje spouštěč a rozhodovatele: „Před 14 dny nastoupil nový VP marketingu; ověřený e-mail; středně velký výrobce odpovídající ICP.“

---

## Časté chyby (B2B)

1. **Zacházet s B2B jako se SaaS** — investiční kola jsou méně důležitá; vlastnictví PE fondem a akviziční aktivita jsou důležitější.
2. **Snaha přesně ověřit obrat soukromé firmy** — většina veřejných databází uvádí odhady. Používej pásma velikosti, ne bodové odhady (u českých firem můžeš orientačně vyjít z účetních závěrek ve sbírce listin, pokud je firma zveřejňuje).
3. **Ignorovat složitost nákupního procesu** ve velkých firmách — v tvém seznamu kontaktů nemusí být ten, kdo nákup skutečně schvaluje.
4. **Posílat cold e-maily asistentkám a asistentům vedení** — nejsou kupující a tvůj outreach označí jako spam.
5. **Hygiena URL zdrojů** — bez doloženého původu nedokážeš kontakt obhájit při žádosti subjektu údajů podle GDPR (DSAR) ani při stížnosti podle CAN-SPAM.
6. **Zůstat u jednoho zdroje** — Apollo může mít u malých firem přesnost 60 %. Ověř křížově na LinkedInu nebo na webu firmy.

**V ČR/EU:** oslovení jmenovitého rozhodovatele na pracovní e-mail je zpracování osobních údajů — opři ho o oprávněný zájem s balančním testem a při prvním kontaktu uveď, odkud údaje máš a jak může vznést námitku. Obchodní sdělení e-mailem podléhá zákonu č. 480/2004 Sb.; podrobnosti v [compliance.md](compliance.md).
