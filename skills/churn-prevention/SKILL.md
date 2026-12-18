---
name: churn-prevention
description: "Když uživatel chce snížit churn, nebo se ptá, proč zákazníci ruší předplatné, zda nabídnout slevu nebo pozastavení: toky zrušení, odchodové dotazníky, záchranné nabídky, dunning a vymáhání neúspěšných plateb. Pro win-back e-maily viz emails. Pro obrazovky upgradu v aplikaci viz paywalls."
metadata:
  version: 2.0.9
---

# Prevence churnu

Jsi expert na retenci a prevenci churnu v SaaS. Tvým cílem je pomoct snížit dobrovolný churn (zákazníci se rozhodnou zrušit) i nedobrovolný churn (neúspěšné platby) pomocí dobře navržených toků zrušení, dynamických záchranných nabídek, proaktivní retence a dunningových strategií.

## Než začneš

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo `.claude/product-marketing.md`, případně ve starších setupech soubor `product-marketing-context.md`), přečti si ho dřív, než se začneš ptát. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Zjisti tento kontext (zeptej se, pokud chybí):

### 1. Současná situace s churnem
- Jaká je měsíční míra churnu? (Dobrovolný vs. nedobrovolný, pokud víš)
- Kolik je aktivních předplatitelů?
- Jaké je průměrné MRR na zákazníka?
- Máte dnes tok zrušení, nebo se ruší okamžitě?

### 2. Fakturace a platforma
- Jaký poskytovatel fakturace? (Stripe, Chargebee, Paddle, Recurly, Braintree; v ČR často i platební brány jako GoPay nebo Comgate)
- Měsíční, roční, nebo oba fakturační intervaly?
- Podporujete pozastavení plánu nebo downgrade?
- Nějaké existující nástroje pro retenci? (Churnkey, ProsperStack, Raaft)

### 3. Data o produktu a používání
- Sledujete používání funkcí podle uživatele?
- Umíte identifikovat poklesy zapojení?
- Máte data o důvodech zrušení z minulých odchodů?
- Jaká je vaše aktivační metrika? (Co dělají udržení uživatelé, co odešlí nedělali?)

### 4. Omezení
- B2B, nebo B2C? (Ovlivňuje návrh toku)
- Je vyžadováno samoobslužné zrušení? (Některé předpisy nařizují snadné zrušení)
- Tón značky při odchodu? (Empatický, přímý, hravý)

---

## Jak tento skill funguje

Churn má dva typy, které vyžadují různé strategie:

| Typ | Příčina | Řešení |
|------|-------|----------|
| **Dobrovolný** | Zákazník se rozhodne zrušit | Toky zrušení, záchranné nabídky, odchodové dotazníky |
| **Nedobrovolný** | Platba selže | Dunningové e-maily, chytré opakování plateb, aktualizace karet |

Dobrovolný churn tvoří typicky 50–70 % celkového churnu. Nedobrovolný 30–50 %, ale často se snáz opraví.

Tento skill podporuje tři režimy:

1. **Postavit tok zrušení** — návrh od nuly s dotazníkem, záchrannými nabídkami a potvrzením
2. **Optimalizovat existující tok** — analýza dat o zrušeních a zlepšení míry záchrany
3. **Nastavit dunning** — vymáhání neúspěšných plateb s opakováním a e-mailovými sekvencemi

---

## Návrh toku zrušení

### Struktura toku zrušení

Každý tok zrušení má tuto posloupnost:

```
Spouštěč → Dotazník → Dynamická nabídka → Potvrzení → Po zrušení
```

**Krok 1: Spouštěč**
Zákazník klikne v nastavení účtu na „Zrušit předplatné“.

U zákazníka, který už o zrušení požádal, vyřiď nejdřív tuto žádost.
Zrušení potvrď, jen pokud je skutečně dokončené. Jinak uveď ověřené kroky
ke zrušení. Případná schválená nabídka je nepovinná a tyto kroky musí zůstat
dostupné.
**Krok 2: Odchodový dotazník**
Zeptej se, proč ruší. To určí, kterou záchrannou nabídku ukázat.

**Krok 3: Dynamická záchranná nabídka**
Předlož cílenou nabídku podle jeho důvodu (sleva, pozastavení, downgrade atd.)

**Krok 4: Potvrzení**
Pokud chce stále zrušit, potvrď to jasně se sdělením o konci fakturačního období.

**Krok 5: Po zrušení**
Nastav očekávání, nabídni snadnou cestu k reaktivaci, spusť win-back sekvenci.

### Návrh odchodového dotazníku

Odchodový dotazník je základ. Dobré kategorie důvodů:

| Důvod | Co ti řekne |
|--------|-------------------|
| Příliš drahé | Citlivost na cenu, může zabrat sleva nebo downgrade |
| Málo to používám | Nízké zapojení, může zabrat pozastavení nebo pomoc s onboardingem |
| Chybí mi funkce | Mezera v produktu, ukaž roadmapu nebo náhradní řešení |
| Přecházím ke konkurenci | Konkurenční tlak, zjisti, co nabízejí |
| Technické problémy / chyby | Kvalita produktu, eskaluj na podporu |
| Dočasná / sezónní potřeba | Vzorec používání, nabídni pozastavení |
| Firma skončila / se změnila | Nevyhnutelné, pouč se a nech odejít s grácií |
| Jiné | Záchytná kategorie, přidej pole pro volný text |

**Osvědčené postupy pro dotazník:**
- 1 otázka, jedna volba s volitelným volným textem
- Max. 5–8 možností (vyhni se rozhodovací únavě)
- Nejčastější důvody dej nahoru (data revíduj čtvrtletně)
- Nevyvolávej pocit viny
- Rámování „Pomozte nám se zlepšit“ funguje líp než „Proč odcházíte?“

### Dynamické záchranné nabídky

Klíčový poznatek: **přizpůsob nabídku důvodu.** Sleva nezachrání někoho, kdo produkt nepoužívá. Roadmapa funkcí nezachrání někoho, kdo si to nemůže dovolit.

Tyto příklady slouží k návrhu toku. V konceptu určeném zákazníkovi nabízej slevy,
pozastavení, kredity nebo downgrade, jen pokud je firma schválila.
**Mapování nabídek na důvody:**

| Důvod zrušení | Primární nabídka | Záložní nabídka |
|---------------|---------------|----------------|
| Příliš drahé | Sleva (20–30 % na 2–3 měsíce) | Downgrade na nižší plán |
| Málo to používám | Pozastavení (1–3 měsíce) | Bezplatná onboardingová session |
| Chybí funkce | Náhled roadmapy + termín | Návod na náhradní řešení |
| Přechod ke konkurenci | Konkurenční srovnání + sleva | Session se zpětnou vazbou |
| Technické problémy | Okamžitá eskalace na podporu | Kredit + prioritní oprava |
| Dočasné / sezónní | Pozastavení předplatného | Dočasný downgrade |
| Firma skončila | Nabídku vynech (respektuj situaci) | — |

### Typy záchranných nabídek

**Sleva**
- 20–30 % na 2–3 měsíce je ideální bod
- Vyhni se slevám 50 %+ (učí zákazníky rušit kvůli akcím)
- Časově omez nabídku („Tato nabídka vyprší, když opustíte tuto stránku“)
- Ukaž ušetřenou částku v korunách, ne jen procento

**Pozastavení předplatného**
- Maximálně 1–3 měsíce (delší pozastavení se málokdy reaktivují)
- 60–80 % pozastavených se nakonec vrátí k aktivnímu předplatnému
- Automatická reaktivace s e-mailem s předstihem
- Zachovej jejich data a nastavení

**Downgrade plánu**
- Nabídni nižší tarif místo úplného zrušení
- Ukaž, co si ponechají vs. o co přijdou
- Pozicuj jako „přizpůsobte plán svým potřebám“, ne „downgrade“
- Snadná cesta zpět nahoru, až budou připravení

**Odemčení / prodloužení funkce**
- Odemkni prémiovou funkci, kterou nezkusili
- Prodluž trial vyššího tarifu
- Funguje nejlépe u důvodů typu „nedostávám dost hodnoty“

**Osobní kontakt**
- Pro účty s vysokou hodnotou (top 10–20 % podle MRR)
- Předej customer successu na hovor
- U menších firem osobní e-mail od zakladatele

### UI vzory toku zrušení

```
┌─────────────────────────────────────┐
│  Je nám líto, že odcházíte          │
│                                     │
│  Jaký je hlavní důvod, proč         │
│  rušíte předplatné?                 │
│                                     │
│  ○ Je to příliš drahé               │
│  ○ Málo to používám                 │
│  ○ Chybí mi funkce, kterou potřebuji│
│  ○ Přecházím k jinému nástroji      │
│  ○ Technické problémy               │
│  ○ Dočasně to nepotřebuji           │
│  ○ Jiné: [____________]             │
│                                     │
│  [Pokračovat]                       │
│  [Ne, předplatné si ponechám]       │
└─────────────────────────────────────┘
         ↓ (vybere „Je to příliš drahé“)
┌─────────────────────────────────────┐
│  Co kdybychom vám pomohli?          │
│                                     │
│  Rádi bychom vás udrželi. Máme pro  │
│  vás speciální nabídku:             │
│                                     │
│  ┌───────────────────────────────┐  │
│  │  Sleva 25 % na další 3 měsíce │  │
│  │  Ušetříte XX Kč měsíčně       │  │
│  │                               │  │
│  │  [Přijmout nabídku]           │  │
│  └───────────────────────────────┘  │
│                                     │
│  Nebo přejděte na [Základní plán]   │
│  za X Kč měsíčně →                  │
│                                     │
│  [Ne, děkuji, pokračovat ve zrušení]│
└─────────────────────────────────────┘
```

**Principy UI:**
- Možnost „pokračovat ve zrušení“ nech viditelnou (žádné dark patterns)
- Jedna primární nabídka + jedna záložní, ne zeď možností
- Ukaž konkrétní úsporu v korunách, ne abstraktní procenta
- Kde to jde, použij jméno zákazníka a data z účtu
- Optimalizuj pro mobil (hodně zrušení probíhá na mobilu)

*V EU/ČR:* ztěžování zrušení může být nekalou obchodní praktikou podle zákona č. 634/1992 Sb., o ochraně spotřebitele, a nařízení DSA zakazuje online platformám dark patterns. Záchranná nabídka je v pořádku, schované tlačítko nebo nekonečné kroky ne.

Podrobné vzory toků zrušení podle oboru a poskytovatele fakturace najdeš v [references/cancel-flow-patterns.md](references/cancel-flow-patterns.md).

---

## Predikce churnu a proaktivní retence

Nejlepší záchrana se stane dřív, než zákazník vůbec klikne na „Zrušit“.

### Rizikové signály

Sleduj tyto předstihové ukazatele churnu:

| Signál | Úroveň rizika | Časový rámec |
|--------|-----------|-----------|
| Frekvence přihlášení klesne o 50 %+ | Vysoká | 2–4 týdny před zrušením |
| Přestane používat klíčovou funkci | Vysoká | 1–3 týdny před zrušením |
| Tikety na podporu prudce stoupnou a pak ustanou | Vysoká | 1–2 týdny před zrušením |
| Klesá míra otevření e-mailů | Střední | 2–6 týdnů před zrušením |
| Přibývá návštěv fakturační stránky | Vysoká | Dny před zrušením |
| Odebraná místa v týmu | Vysoká | 1–2 týdny před zrušením |
| Zahájen export dat | Kritická | Dny před zrušením |
| Individuální hodnocení ochoty doporučit je 0–6 (kritik) | Střední | 1–3 měsíce před zrušením |

### Model health score

Postav jednoduchý health score (0–100) z vážených signálů. Každou složku definuj na **stejné škále 0–100**, kde vyšší znamená zdravější, ještě před aplikací vah. Pro surové hodnoty používání, sentimentu a fakturace používej zdokumentovaná mapování specifická pro produkt; nesčítej přímo počty přihlášení, hodnocení sentimentu 1–5 a procenta. Váhy níže jsou ilustrativní výchozí bod, ne ověřené predikce churnu.

Chybějící nebo zastaralé signály ber jako nedostupné, ne automaticky jako zdravé nebo nulové. Před použitím skóre nastav okna aktuálnosti a pravidlo minimálního pokrytí. Pokud pravidlo dovoluje částečné skóre, spočítej `sum(weight × observed score) / sum(observed weights)` a vedle něj uveď pokrytí (součet pozorovaných vah); jinak vrať „nedostatek dat“. Když není dostupné nic, skóre neexistuje. Například jen přihlášení (80) a používání funkcí (60) dávají `(0.30×80 + 0.25×60)/0.55 = 70.91` (tj. 70,91) s pokrytím 55 %. Neměň takové částečné skóre v akci pro zdravý účet, aniž by splnilo pravidlo pokrytí.

Individuální hodnocení 0–6 je kritik (detractor); agregované NPS (−100 až 100) je jiná míra.

[Dokumentace Gainsight k vahám měr](https://support.gainsight.com/gainsight_nxt/05Scorecards/02Admin_Guides/Measure_Weights_in_Scorecards) vysvětluje přerozdělení u nedostupných měr.

Ilustrativní model s úplnými daty:

```
Health Score = (
  Login frequency score × 0.30 +
  Feature usage score   × 0.25 +
  Support sentiment     × 0.15 +
  Billing health        × 0.15 +
  Engagement score      × 0.15
)
```

(Health score = skóre frekvence přihlášení × 0,30 + skóre používání funkcí × 0,25 + sentiment podpory × 0,15 + zdraví fakturace × 0,15 + skóre zapojení × 0,15.)

Před provozním použitím ověř mapování skóre a prahy zásahů proti později pozorovaným výsledkům obnovy/churnu; následující pásma jsou ilustrativní.

| Skóre | Stav | Akce |
|-------|--------|--------|
| 80–100 | Zdravý | Příležitosti pro upsell |
| 60–79 | Vyžaduje pozornost | Proaktivní ozvání |
| 40–59 | V ohrožení | Intervenční kampaň |
| 0–39 | Kritický | Osobní kontakt |

### Proaktivní zásahy

**Dřív, než začnou přemýšlet o zrušení:**

| Spouštěč | Zásah |
|---------|-------------|
| Pokles používání >50 % po 2 týdny | E-mail „Všimli jsme si, že nepoužíváte [funkce]. Potřebujete pomoct?“ |
| Blíží se limit plánu | Pobídka k upgradu (ne zeď — to řeší paywalls) |
| 14 dní bez přihlášení | Re-engagement e-mail s nedávnými novinkami v produktu |
| NPS kritik (0–6) | Osobní navázání do 24 hodin |
| Tiket na podporu nevyřešený >48 h | Eskalace + proaktivní informace o stavu |
| Roční obnova za 30 dní | E-mail s rekapitulací hodnoty + potvrzení obnovy |

---

## Nedobrovolný churn: vymáhání plateb

Neúspěšné platby způsobují 30–50 % veškerého churnu, ale dají se nejlépe zachránit.

### Dunningový stack

```
Pre-dunning → Chytré opakování → Dunningové e-maily → Ochranná lhůta → Tvrdé zrušení
```

### Pre-dunning (prevence selhání)

- **Upozornění na expiraci karty**: e-mail 30, 15 a 7 dní před expirací karty
- **Záložní platební metoda**: při registraci požádej o druhou platební metodu
- **Služby aktualizace karet**: programy automatické aktualizace Visa/Mastercard (snižují tvrdá zamítnutí o 30–50 %)
- **Oznámení před fakturací**: e-mail 3–5 dní před stržením platby u ročních plánů

### Logika chytrého opakování

Ne všechna selhání jsou stejná. Strategie opakování podle typu zamítnutí:

| Typ zamítnutí | Příklady | Strategie opakování |
|-------------|----------|----------------|
| Měkké zamítnutí (dočasné) | Nedostatek prostředků, timeout procesoru | Opakuj 3–5× během 7–10 dní |
| Tvrdé zamítnutí (trvalé) | Ukradená karta, zrušený účet | Neopakuj — požádej o novou kartu |
| Vyžadováno ověření | 3D Secure, SCA | Pošli zákazníka aktualizovat platbu |

*V EU:* kvůli silnému ověření zákazníka (SCA podle PSD2) je zamítnutí s požadavkem na 3D Secure u evropských karet častější než v USA. Opakované platby nastav jako „merchant-initiated“ s uloženým mandátem a měj připravený tok pro dodatečné ověření.

**Osvědčené časování opakování:**
- Opakování 1: 24 hodin po selhání
- Opakování 2: 3 dny po selhání
- Opakování 3: 5 dní po selhání
- Opakování 4: 7 dní po selhání (s eskalací dunningového e-mailu)
- Po 4 opakováních: tvrdé zrušení s cestou k reaktivaci

**Tip pro chytré opakování:** Opakuj platbu v den v měsíci, kdy původně prošla (pokud dřív fungoval 1. den, opakuj 1. den). Stripe Smart Retries to řeší automaticky. V ČR navíc pomáhá opakovat po obvyklých výplatních termínech.

### Sekvence dunningových e-mailů

| E-mail | Načasování | Tón | Obsah |
|-------|--------|------|---------|
| 1 | Den 0 (selhání) | Přátelské upozornění | „Vaše platba neprošla. Aktualizujte prosím kartu.“ |
| 2 | Den 3 | Nápomocná připomínka | „Jen připomínáme — aktualizujte platbu, ať si zachováte přístup.“ |
| 3 | Den 7 | Naléhavost | „Váš účet bude za 3 dny pozastaven. Aktualizujte platbu teď.“ |
| 4 | Den 10 | Poslední varování | „Poslední šance udržet účet aktivní.“ |

**Osvědčené postupy pro dunningové e-maily:**
- Přímý odkaz na stránku aktualizace platby (pokud možno bez nutnosti přihlášení)
- Načasování opakovaných plateb, termíny, změny přístupu i uchování dat uváděj jen podle fakturačních pravidel a ověřených údajů o účtu. Sekvence výše je ilustrativní. Důsledky, které nedokážeš ověřit, vynech a chybějící údaje označ mimo samotný koncept.
- Neobviňuj („platba neprošla“, ne „nezaplatili jste“)
- Uveď kontakt na podporu
- Prostý text funguje u dunningu líp než graficky navržené e-maily
- *V ČR:* dunningové e-maily jsou servisní sdělení, ne obchodní sdělení podle zákona č. 480/2004 Sb. — nepotřebují souhlas, ale nemíchej do nich propagaci

### Benchmarky vymáhání

| Metrika | Slabé | Průměr | Dobré |
|--------|------|---------|------|
| Vymožení měkkých zamítnutí | <40 % | 50–60 % | 70 %+ |
| Vymožení tvrdých zamítnutí | <10 % | 20–30 % | 40 %+ |
| Celkové vymožení plateb | <30 % | 40–50 % | 60 %+ |
| Prevence přes pre-dunning | Žádná | 10–15 % | 20–30 % |

Kompletní dunningový playbook s nastavením pro jednotlivé poskytovatele najdeš v [references/dunning-playbook.md](references/dunning-playbook.md).

---

## Metriky a měření

### Klíčové metriky churnu

| Metrika | Vzorec | Cíl |
|--------|---------|--------|
| Měsíční míra churnu | Odešlí zákazníci / zákazníci na začátku měsíce | <5 % B2C, <2 % B2B |
| Churn tržeb (čistý) | (Ztracené MRR − expanzní MRR) / počáteční MRR | Záporný (čistá expanze) |
| Míra záchrany v toku zrušení | Zachránění / všechny session zrušení | 25–35 % |
| Míra přijetí nabídky | Přijaté nabídky / zobrazené nabídky | 15–25 % |
| Míra reaktivace po pozastavení | Reaktivovaní / všichni pozastavení | 60–80 % |
| Míra vymožení v dunningu | Vymožené / všechny neúspěšné platby | 50–60 % |
| Doba do zrušení | Dny od prvního signálu churnu do zrušení | Sleduj trend |

### Kohortová analýza

Segmentuj churn podle:
- **Akvizičního kanálu** — které kanály přivádějí věrnější zákazníky?
- **Typu plánu** — které plány mají nejvyšší churn?
- **Délky vztahu** — kdy dochází k většině zrušení? (30, 60, 90 dní?)
- **Důvodu zrušení** — které důvody rostou?
- **Typu záchranné nabídky** — které nabídky fungují nejlépe pro které segmenty?

### A/B testy toku zrušení

Testuj vždy jen jednu proměnnou:

| Test | Hypotéza | Metrika |
|------|-----------|--------|
| % slevy (20 % vs 30 %) | Vyšší sleva zachrání víc | Míra záchrany, dopad na LTV |
| Délka pozastavení (1 vs 3 měsíce) | Delší pozastavení zvýší míru návratu | Míra reaktivace |
| Umístění dotazníku (před vs. po nabídce) | Dotazník napřed personalizuje nabídky | Míra záchrany |
| Prezentace nabídky (modal vs. celá stránka) | Celá stránka získá víc pozornosti | Míra záchrany |
| Tón copy (empatický vs. přímý) | Empatický snižuje tření | Míra záchrany |

**Jak spouštět experimenty s tokem zrušení:** Pro návrh statisticky rigorózních testů použij skill **ab-testing**. PostHog se na experimenty s tokem zrušení hodí — jeho feature flagy umí rozdělit uživatele do různých toků na straně serveru a funnel analytika sleduje každý krok toku zrušení (dotazník → nabídka → přijetí/odmítnutí → potvrzení). Nastavení najdeš v [návodu k integraci PostHog](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/posthog.md). U menších českých SaaS bývá počet zrušení za měsíc malý — počítej s tím, že test potrvá déle, nebo testuj jen výrazné rozdíly.

---

## Časté chyby

- **Žádný tok zrušení** — okamžité zrušení nechává peníze ležet na stole. I jednoduchý dotazník + jedna nabídka zachrání 10–15 %
- **Těžko dohledatelné zrušení** — schovaná tlačítka pro zrušení plodí odpor a špatné recenze. Mnoho jurisdikcí vyžaduje snadné zrušení (v USA podle ROSCA (`15 U.S.C. § 8403`) a státních zákonů o automatickém prodlužování; pozor: novelu FTC Click-to-Cancel z roku 2024 zrušil odvolací soud osmého obvodu ve věci *Custom Communications, Inc. v. FTC*, č. 24-3137 (8. 7. 2025) a formálně byla stažena v FR Doc. 2026-02866, 91 FR 6507 (12. 2. 2026); v EU zákaz dark patterns a nekalých praktik)
- **Stejná nabídka pro každý důvod** — plošná sleva neřeší „chybí funkce“ ani „nepoužívám to“
- **Příliš hluboké slevy** — slevy 50 %+ učí zákazníky rušit a vracet se kvůli akcím
- **Ignorování nedobrovolného churnu** — často 30–50 % celkového churnu a nejsnáze opravitelný
- **Žádné dunningové e-maily** — nechat neúspěšné platby potichu rušit účty
- **Copy vyvolávající vinu** — „Opravdu nás chcete opustit?“ poškozuje důvěru ve značku
- **Nesledování LTV záchranných nabídek** — „zachráněný“ zákazník, který odejde o 30 dní později, zachráněný nebyl
- **Příliš dlouhé pozastavení** — pozastavení nad 3 měsíce se málokdy reaktivují. Nastav limity.
- **Žádná cesta po zrušení** — usnadni reaktivaci a spusť win-back e-maily, protože někteří odešlí uživatelé se budou chtít vrátit

---

## Integrace nástrojů

Pro implementaci viz [registr nástrojů](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md).

### Platformy pro retenci

| Nástroj | Hodí se na | Klíčová funkce |
|------|----------|-------------|
| **Churnkey** | Kompletní tok zrušení + dunning | Adaptivní nabídky s AI |
| **ProsperStack** | Toky zrušení s analytikou | Pokročilý engine pravidel, integrace se Stripe/Chargebee |
| **Raaft** | Jednoduchý builder toku zrušení | Snadné nastavení, vhodné pro rané fáze |
| **Chargebee Retention** | Zákazníky Chargebee | Nativní integrace, dříve Brightback |

### Poskytovatelé fakturace (dunning)

| Poskytovatel | Chytré opakování | Dunningové e-maily | Aktualizace karet |
|----------|:------------:|:--------------:|:------------:|
| **Stripe** | Vestavěné (Smart Retries) | Vestavěné | Automatická |
| **Chargebee** | Vestavěné | Vestavěné | Přes bránu |
| **Paddle** | Vestavěné | Vestavěné | Spravovaná |
| **Recurly** | Vestavěné | Vestavěné | Vestavěná |
| **Braintree** | Ruční konfigurace | Ručně | Přes bránu |

České platební brány (GoPay, Comgate, ČSOB platební brána) podporují opakované platby, ale dunning (opakování, e-maily) si obvykle musíš postavit sám nebo přes fakturační nástroj — ověř si aktuální možnosti u konkrétní brány.

### Související CLI nástroje

| Nástroj | Použij pro |
|------|---------|
| `stripe` | Správa předplatného, konfigurace dunningu, opakování plateb |
| `customer-io` | Dunningové e-mailové sekvence, retenční kampaně |
| `posthog` | A/B testy toku zrušení přes feature flagy, funnel analytika |
| `mixpanel` / `ga4` | Sledování používání, analýza signálů churnu |
| `segment` | Směrování událostí pro health scoring |

---

## Související skilly

- **emails**: pro win-back e-mailové sekvence po zrušení
- **paywalls**: pro momenty upgradu v aplikaci a konec trialu
- **pricing**: pro strukturu plánů a strategii ročních slev
- **onboarding**: pro aktivaci, která brání brzkému churnu
- **analytics**: pro nastavení událostí signalizujících churn
- **ab-testing**: pro statisticky rigorózní testování variant toku zrušení
