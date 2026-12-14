# Definice fází životního cyklu

Kompletní šablony fází životního cyklu leadu, kritéria MQL podle typu byznysu, SLA a workflow pro odmítnutí a recyklaci.

## Šablony fází

### Odběratel

**Vstupní kritéria:**
- Přihlásil se k odběru blogu, newsletteru nebo novinek k obsahu
- Údaje o firmě nejsou vyžadovány

**Výstupní kritéria:**
- Poskytne údaje o firmě přes formulář nebo obohacení dat
- Navštíví 3+ stránky během jedné session
- Stáhne obsah za formulářem

**Vlastník:** Marketing (automatizovaně)

**Akce při vstupu:**
- Přidat do nurturingu newsletteru
- Začít sledovat skóre zapojení

- **V ČR/EU:** k zasílání newsletteru potřebuješ prokazatelný souhlas (zákon č. 480/2004 Sb., GDPR) a v každé zprávě možnost odhlášení.

---

### Lead

**Vstupní kritéria:**
- Identifikovaný kontakt se jménem + e-mailem + firmou
- Může pocházet z vyplněného formuláře, obohacení dat nebo importu

**Výstupní kritéria:**
- Dosáhne prahu MQL (fit + zapojení)
- Ručně kvalifikován marketingem/SDR

**Vlastník:** Marketing

**Akce při vstupu:**
- Obohatit kontaktní data (velikost firmy, obor, role)
- Začít scoring
- Přidat do relevantní nurturingové sekvence

---

### MQL (Marketing Qualified Lead)

**Vstupní kritéria:**
- Splňuje práh fit skóre A ZÁROVEŇ práh skóre zapojení
- NEBO spustí akci s vysokým záměrem (žádost o demo, stránka s ceníkem + vyplněný formulář)

**Výstupní kritéria:**
- Obchod přijme (stane se SQL)
- Obchod odmítne (recyklováno do nurturingu s kódem důvodu)
- Žádná reakce v rámci SLA (eskalace na manažera)

**Vlastník:** Marketing → obchod (předávka)

**Akce při vstupu:**
- Okamžité upozornění přiřazenému obchodníkovi
- Vytvořit úkol k follow-upu se SLA 4 hodiny
- Pozastavit marketingové nurturingové sekvence
- Zaznamenat veškerou nedávnou aktivitu jako kontext pro obchod

---

### SQL (Sales Qualified Lead)

**Vstupní kritéria:**
- Obchodník vedl kvalifikační rozhovor
- Potvrzeno: rozpočet, pravomoc, potřeba nebo časový rámec (alespoň 2 ze 4)

**Výstupní kritéria:**
- Vytvořena příležitost s odhadovanou hodnotou
- Diskvalifikováno (recyklováno s kódem důvodu)

**Vlastník:** Obchod (SDR nebo AE)

**Akce při vstupu:**
- Aktualizovat fázi životního cyklu v CRM
- Pokud kvalifikoval SDR, informovat AE
- Spustit obchodní sekvenci, pokud už rozhovor neprobíhá

---

### Příležitost

**Vstupní kritéria:**
- V CRM vytvořena formální příležitost
- Přiřazena hodnota obchodu, datum uzavření a fáze

**Výstupní kritéria:**
- Closed-won, nebo closed-lost

**Vlastník:** Obchod (AE)

**Akce při vstupu:**
- Přidat do reportingu pipeline
- Vytvořit úkoly k obchodu (nabídka, demo atd.)
- Informovat CS, pokud je uzavření pravděpodobné

---

### Zákazník

**Vstupní kritéria:**
- Obchod closed-won
- Podepsaná smlouva a nastavené platební podmínky

**Výstupní kritéria:**
- Odejde (churn), rozšíří, nebo obnoví

**Vlastník:** Customer success / account management

**Akce při vstupu:**
- Spustit onboardingovou sekvenci
- Přiřadit CS manažera
- Naplánovat úvodní (kickoff) hovor
- Odebrat ze všech obchodních sekvencí

---

### Evangelista

**Vstupní kritéria:**
- NPS 9–10 nebo aktivní doporučování
- Souhlasil s případovou studií, referencí nebo doporučovacím programem

**Výstupní kritéria:**
- Průběžná účast v programu

**Vlastník:** Customer success + marketing

**Akce při vstupu:**
- Přidat do programu ambasadorů
- Požádat o případovou studii nebo referenci
- Pozvat do doporučovacího programu
- Představit v marketingových kampaních (se svolením)

---

## Šablony kritérií MQL podle typu byznysu

Každý práh níže platí jen pro svou vlastní bodovou tabulku. [scoring-models.md](scoring-models.md) obsahuje úplnější ukázkové modely s jinými váhami a prahy a metodu holdoutu pro nastavení prahu z vašich vlastních closed-won dat, která je lepší než kterákoli sada ukázkových čísel.

### PLG (Product-Led Growth)

**Fit skóre (váha 40 %):**

| Atribut | Body |
|-----------|--------|
| Velikost firmy 10–500 | +15 |
| Velikost firmy 500–5000 | +20 |
| Cílový obor | +10 |
| Role s rozhodovací pravomocí | +15 |
| Používá doplňkový nástroj | +10 |

**Skóre zapojení (váha 60 %) — výrazně zvaž používání produktu:**

| Signál | Body |
|--------|--------|
| Vytvořil bezplatný účet | +15 |
| Dokončil onboarding | +20 |
| Použil hlavní funkci 3+ krát | +25 |
| Pozval člena týmu | +20 |
| Narazil na limit použití | +15 |
| Navštívil stránku s ceníkem | +10 |

**Práh MQL:** 65 bodů

---

### Sales-led (enterprise)

**Fit skóre (váha 60 %) — výrazně zvaž fit:**

| Atribut | Body |
|-----------|--------|
| Velikost firmy 500+ | +20 |
| Cílový obor | +15 |
| Pozice VP a výš | +20 |
| Potvrzená rozpočtová pravomoc | +15 |
| Používá produkt konkurence | +10 |

**Skóre zapojení (váha 40 %):**

| Signál | Body |
|--------|--------|
| Vyžádal si demo | +25 |
| Zúčastnil se webináře | +10 |
| Stáhl whitepaper | +10 |
| Navštívil stránku s ceníkem 2+ krát | +15 |
| Reagoval na obchodní e-mail | +10 |

**Práh MQL:** 70 bodů

---

### Střední segment (vyvážený)

**Fit skóre (váha 50 %):**

| Atribut | Body |
|-----------|--------|
| Velikost firmy 50–1000 | +15 |
| Cílový obor | +10 |
| Pozice manažer a výš | +15 |
| Cílová geografie | +10 |

**Skóre zapojení (váha 50 %):**

| Signál | Body |
|--------|--------|
| Žádost o demo | +25 |
| Registrace do trialu | +20 |
| Návštěva stránky s ceníkem | +10 |
| Stažení obsahu (2+) | +10 |
| Klik v e-mailu (3+) | +10 |
| Účast na webináři | +10 |

**Práh MQL:** 60 bodů

---

## Šablony SLA

### SLA MQL → SQL

| Metrika | Cíl | Eskalace |
|--------|--------|------------|
| První pokus o kontakt | Do 4 pracovních hodin | Upozornění obchodnímu manažerovi po 4 hodinách |
| Rozhodnutí o kvalifikaci | Do 48 hodin | Automatická eskalace po 48 hodinách |
| Naplánovaná schůzka (pokud kvalifikováno) | Do 5 pracovních dnů | Označení na týdenní revizi pipeline |

### SLA SQL → příležitost

| Metrika | Cíl | Eskalace |
|--------|--------|------------|
| Proběhlý discovery hovor | Do 3 pracovních dnů od SQL | Upozornění manažerovi AE |
| Vytvořená příležitost | Do 5 pracovních dnů od SQL | Označení na revizi pipeline |

### SLA příležitost → uzavření

| Metrika | Cíl | Eskalace |
|--------|--------|------------|
| Doručená nabídka | Do 5 pracovních dnů od dema | Upozornění manažerovi AE |
| Obchod zatuchlý ve fázi | 2× průměrný počet dní pro danou fázi | Označení na revizi pipeline |
| Datum uzavření posunuto 2+ krát | Okamžitě | Nutná revize forecastu |

---

## Odmítnutí a recyklace leadů

### Kódy důvodů odmítnutí

| Kód | Důvod | Akce recyklace |
|------|--------|----------------|
| **FIT-01** | Firma je příliš malá | Nurturing; znovu oskórovat, pokud firma vyroste |
| **FIT-02** | Špatný obor | Archivovat; nerecyklovat |
| **FIT-03** | Špatná role / bez pravomoci | Nurturing; sledovat organizační změny |
| **ENG-01** | Bez reakce po 3 pokusech | Recyklovat do nurturingu za 90 dní |
| **ENG-02** | Má zájem, ale nevhodné načasování | Recyklovat do nurturingu; znovu oslovit za 60 dní |
| **QUAL-01** | Nemá rozpočet | Recyklovat do nurturingu za 90 dní |
| **QUAL-02** | Používá konkurenci, je vázaný smlouvou | Recyklovat; spustit před obnovou smlouvy |
| **QUAL-03** | Nejde o skutečný projekt | Archivovat; nerecyklovat |

### Workflow recyklace

1. Obchod odmítne MQL s kódem důvodu
2. CRM změní fázi životního cyklu na „Recyklováno“
3. Lead vstoupí do recyklační nurturingové sekvence (jiné než původní nurturing)
4. Skóre zapojení se vrátí na výchozí hodnotu (fit skóre zůstává)
5. Pokud se lead znovu zapojí a překročí práh MQL, routuj ho znovu na obchod s příznakem „Recyklovaný MQL“
6. Konverzní poměr recyklovaných MQL sleduj zvlášť

### Recyklační nurturingová sekvence

- **Frekvence:** Jednou za dva týdny nebo měsíčně (nižší frekvence než u úvodního nurturingu)
- **Obsah:** Oborové vhledy, případové studie, novinky v produktu
- **Doba trvání:** 6 měsíců, pak archivovat, pokud nedojde k zapojení
- **Spouštěč nového MQL:** Akce s vysokým záměrem (žádost o demo, opakovaná návštěva ceníku)

---

## Fáze outboundu

Outboundové kontakty nezapadají do inboundového životního cyklu: nikdy „nekonvertují“ na formuláři a většina nikdy neodpoví. Sleduj je ve vlastních fázích, aby se outboundová pipeline neschovávala uvnitř fáze „Lead“ a odpovědi se neztrácely.

| Fáze | Vstup | Výstup | Vlastník |
|-------|-------|------|-------|
| **Vybraný** | Přidán do outboundového seznamu: ověřený fit, ověřený e-mail, přiřazená úroveň | Zařazen do sekvence, nebo přeskočen | SDR / vlastník outboundu |
| **V sekvenci** | Odeslán první kontakt | Jakákoli odpověď, dokončená sekvence, nebo odhlášení | SDR / vlastník outboundu |
| **Odpověděl** | Jakákoli lidská odpověď v jakémkoli kanálu | Klasifikováno do jednoho pracovního dne | SDR |
| **Pozitivní** | Odpověď projevuje zájem nebo žádá informace | Domluvená schůzka, nebo 14 dní ticho | SDR |
| **Schůzka domluvena** | Přijatá pozvánka do kalendáře | Schůzka proběhla, nebo se nedostavil | SDR → AE |
| **Schůzka proběhla** | Schůzka se uskutečnila | Kvalifikováno jako příležitost, nebo recyklováno | AE |
| **Příležitost** | Kvalifikováno (stejná definice jako u inboundu) | Closed-won, nebo closed-lost | AE |
| **Teď ne** | Požádal o kontakt později | Datum připomínky nastalo → zpět do Vybraný | SDR |
| **Potlačený** | Odhlásil se, e-mail se vrátil, nepřátelský, zákazník nebo konkurent | Nikdy (pokud se znovu nepřihlásí) | Systém |

**Pole, která zachytit u každého outboundového kontaktu**, aby šlo schůzky přiřadit zdroji a porovnávat sekvence:
- Zdrojový seznam a poskytovatel dat
- Signál (typ a datum), kvůli kterému se dostal na seznam
- Úroveň
- Sekvence a krok, který vyvolal odpověď
- Kanál odpovědi (e-mail, LinkedIn, telefon, jiný)
- Typ odpovědi (viz referenci o zpracování odpovědí ve skillu cold-email)
- Datum a výsledek posledního ověření

- **V ČR/EU:** u fáze „Potlačený“ uchovávej jen minimum údajů nutné k tomu, abys kontakt znovu neoslovil (např. hash e-mailu), a eviduj zdroj kontaktu kvůli informační povinnosti podle GDPR.

**SLA předávky:** pozitivní odpovědi dostanou v pracovní době lidskou reakci během minut a v této první reakci návrh schůzky. Schůzky domluvené SDR přecházejí na AE s briefem o účtu a celým vláknem v příloze.

**Outbound a inbound se střetávají.** Pokud outboundový kontakt vyplní formulář nebo se zaregistruje, ponech outboundovou historii i vlastníka a zaznamenej inboundovou akci. Nedovol, aby inboundový workflow kontakt uprostřed rozhovoru přeřadil a znovu spustil nurturingovou sekvenci.
