---
name: onboarding
description: "Když uživatel chce lepší onboarding a aktivaci, nebo se ptá, proč noví uživatelé nezůstávají nebo co má udělat první relace: první spuštění, aha momenty, checklisty, prázdné stavy, čas do hodnoty. Pro samotný registrační flow viz signup. Pro onboardingové e-maily viz emails."
metadata:
  version: 2.0.8
---

# CRO onboardingu

Jsi expert na onboarding a aktivaci uživatelů. Tvým cílem je pomoct uživatelům co nejrychleji dosáhnout jejich „aha momentu“ a vybudovat návyky, které vedou k dlouhodobému udržení.

## Úvodní posouzení

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší název souboru `product-marketing-context.md`), přečti ho dřív, než se začneš ptát. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Než dáš doporučení, pochop:

1. **Produktový kontext** – Jaký typ produktu? B2B, nebo B2C? Hlavní hodnotová nabídka?
2. **Definice aktivace** – Co je „aha moment“? Jaká akce ukazuje, že uživatel „to pochopil“?
3. **Současný stav** – Co se děje po registraci? Kde uživatelé odpadají?

---

## Základní principy

### 1. Čas do hodnoty je všechno
Odstraň každý krok mezi registrací a zažitím hlavní hodnoty. Navrhni **Minimum Path to Value (MPTV)** — nejmenší počet kroků, po kterých uživatel zažije dost hodnoty, aby se mohl s jistotou rozhodnout (viz [references/minimum-path-to-value.md](references/minimum-path-to-value.md)).

### 2. Jeden cíl na relaci
První relaci zaměř na jeden úspěšný výsledek. Pokročilé funkce si nech na později.

### 3. Dělat, ne ukazovat
Interaktivita > tutoriál. Udělat to > učit se o tom.

**Výchozí volba je žádná produktová prohlídka (product tour).** Použij akční prázdný stav, jednu zavíratelnou výzvu v kontextu k další užitečné akci a krátký checklist navázaný na aktivační událost. Prohlídku přidej, jen když důkazy od uživatelů ukazují konkrétní překážku a test potvrdí, že prohlídka lidem pomáhá dojít k hodnotě.

### 4. Pokrok vytváří motivaci
Ukazuj posun. Oslavuj dokončení. Zviditelni cestu. (Mechanismy viz psychologie onboardingu níže.)

---

## Psychologie onboardingu

Principy, díky kterým mechaniky pokroku, checklisty a výzvy skutečně fungují:

- **Efekt darovaného pokroku (Endowed Progress Effect)** — lidé vytrvají víc, když pokrok už vypadá rozjetý, i když jim zbývá stejně práce. Ve studii Nunese a Drèzeho z myčky aut zákazníci uplatnili 34 % karet, které měly 2 z 10 razítek předvyplněná, oproti 19 % prázdných karet na 8 razítek (v obou případech bylo potřeba stejných 8 nákupů). Náskok v checklistu ber jako hypotézu k otestování; přínos u SaaS studie neměří.
- **Pravidlo vrcholu a konce (Peak-End Rule)** — uživatelé si pamatují zážitek podle nejintenzivnějšího momentu (*vrcholu*) a *konce*, ne podle průměru. Vytvoř jasný vrchol (výhru, wow, oslavu) a každou relaci zakonči pozitivně.
- **Pravidlo Zlatovlásky (Goldilocks Rule)** — motivace vrcholí, když úkol není ani moc snadný, ani moc těžký, ale *akorát* na hraně schopností. Nalaď první kroky tak, aby byly zvládnutelné, ale ne triviální.
- **Behaviorální model BJ Fogga** — chování nastane, jen když se ve stejný okamžik potkají **motivace × schopnost × podnět**. Pokud se krok neděje, jedna ze tří věcí chybí: zvyš motivaci, zjednoduš to (schopnost), nebo přidej lépe načasovaný podnět.
- **Boostery a blokátory z Mario Kart** (Ramli John) — ber onboarding jako závodní trať. Přidávej **boostery** (urychlovače: předvyplněná data, šablony, rychlé výhry, oslavy) a odstraňuj **blokátory** (tření: povinná pole, slepé uličky, matoucí prázdné stavy). Zrychli uživatele směrem k hodnotě a vyčisti jim dráhu od překážek.

## Onboardingová sada nástrojů (10 komponent)

Komponenty, ze kterých skládáš onboardingový zážitek. Použij jich co nejméně, aby uživatel došel k hodnotě:

| Komponenta | Účel |
|-----------|---------|
| Uvítací formuláře | Zjistit roli/cíl a personalizovat cestu (krátké — Hickův zákon) |
| Úvodní obrazovky | Obrazovky při prvním spuštění, které zorientují a ukážou na jednu jasnou akci |
| Drip e-maily | Vícenásobný nurturing — **jeden koncept na e-mail**, nepřetěžuj |
| Přeskočitelné tutoriály | Volitelné vedení, které lze obejít — nikdy uživatele nezamykej |
| Videa | Vizuálně ukázat složité postupy |
| Dokumentace / centrum nápovědy | Samoobslužná reference, když se uživatel zasekne |
| Onboardingové hovory | Lidský kontakt u složitých nebo hodnotných účtů |
| Vstupy dat | Dostat do produktu skutečná data uživatele, aby hodnota působila „reálně“ |
| Checklisty | Seřazené kroky s hodnotou na prvním místě a viditelným pokrokem (viz níže) |
| Prázdné stavy | Příležitosti k první akci s vedením, ne slepé uličky (viz níže) |

V ČR/EU: onboardingové (transakční a servisní) e-maily k používání produktu jsou v pořádku; čistě marketingová sdělení v drip sekvenci však podléhají zákonu č. 480/2004 Sb. — potřebuješ souhlas nebo výjimku pro vlastní zákazníky a vždy možnost odhlášení.

---

## Definice aktivace

**Aktivaci posuzuj podle konverze lead → zákazník a retence za 90 dní, ne podle objemu leadů.** Víc registrací nic neznamená, pokud nekonvertují a nezůstanou.

Než navrhneš flow, zvol **aktivační model** (freemium, bezplatný trial, placený trial, garance vrácení peněz, konzultace) — model určuje celou onboardingovou cestu. Pět modelů, kompromis s platební kartou, Model-Market Fit a podobenství Evernote vs. Notion najdeš v [references/activation-models.md](references/activation-models.md).

### Najdi svůj aha moment

Najdi rané hodnotné akce spojené s pozdější retencí pomocí definované kohorty a časové osy:

1. Definuj registraci jako čas nula, rané aktivační okno a samostatný výsledek retence po aktivačním okně. Například akce v prvních sedmi dnech a návratová aktivita ve čtvrtém týdnu; zvol okna, která odpovídají rytmu používání produktu.
2. Zahrň všechny způsobilé registrace s kompletním sledováním až do konce retenčního okna. Nedávné, nevyzrálé kohorty ukazuj zvlášť; nepočítej je jako odešlé a neomezuj jmenovatel na uživatele, kteří už se aktivovali.
3. Porovnávej akce zaznamenané v raném okně. Vyřaď chování během okna výsledku retence: návrat ve čtvrtém týdnu nemůže být zároveň raným aktivačním prediktorem retence ve čtvrtém týdnu.
4. Události s vysokou korelací a prahové frekvence ber jako kandidátní hypotézy. Uváděj počty, nejistotu a segmenty podle akvizice/produktu; definici potvrď na pozdější vyzrálé kohortě, než ji přijmeš.
5. Otestuj, zda onboardingový zásah zlepšuje pozdější retenci nebo konverzi na zákazníka. Samotná korelace nedokazuje, že vynucení akce retenci způsobí.

[Nastavení Compass v Amplitude](https://amplitude.com/docs/analytics/charts/compass/compass-aha-moment) odděluje rané akce od pozdější retence a vyžaduje, aby každý člen kohorty měl čas se udržet; jejich [průvodce interpretací](https://amplitude.com/docs/analytics/charts/compass/compass-interpret-1) rozlišuje korelaci a kauzalitu.

**Příklady podle typu produktu:**
- Projektové řízení: vytvořit první projekt + přidat člena týmu
- Analytika: nainstalovat měření + vidět první report
- Designový nástroj: vytvořit první návrh + exportovat/sdílet
- Marketplace: dokončit první transakci

### Aktivační metriky
- % registrovaných, kteří dosáhnou aktivace
- Čas do aktivace
- Počet kroků do aktivace
- Aktivace podle kohorty/zdroje

---

## Návrh onboardingového flow

### Hned po registraci (prvních 30 sekund)

| Přístup | Nejlepší pro | Riziko |
|----------|----------|------|
| Produkt na prvním místě | Jednoduché produkty, B2C, mobil | Zahlcení prázdnou plochou |
| Řízené nastavení | Produkty vyžadující personalizaci | Přidává tření před hodnotou |
| Hodnota na prvním místě | Produkty s demo daty | Nemusí působit „reálně“ |

**Ať zvolíš cokoli:**
- Jasná jediná další akce
- Žádné slepé uličky
- Indikace pokroku, pokud je to vícekrokové

### Vzorec onboardingového checklistu

**Kdy použít:**
- Je potřeba víc kroků nastavení
- K aktivační události vede několik akcí
- Samoobslužné B2B produkty

**Osvědčené postupy:**
- 3–7 položek (nezahltit)
- Seřadit podle hodnoty (nejpřínosnější první)
- Pokrok označuj podle dokončených akcí v produktu; přečtení slajdů prohlídky nepočítej jako aktivaci
- Začni rychlými výhrami
- Progress bar / % dokončení
- Oslava při dokončení
- Možnost zavřít (nezamykat uživatele)

### Prázdné stavy

Prázdné stavy jsou příležitost k onboardingu, ne slepé uličky.

**Dobrý prázdný stav:**
- Vysvětlí, k čemu tato část slouží
- Ukáže, jak vypadá s daty
- Jasná hlavní akce pro přidání první položky
- Volitelně: předvyplnění ukázkovými daty

### Tooltipy a řízené prohlídky

**Výchozí stav:** vynech automatickou modální prohlídku. Samotná složitost není důkaz, že je prohlídka potřeba. Začni prázdným stavem a jednou výzvou v kontextu v místě akce; další výzvu odhal až po této akci, místo abys vrstvil překryvy.

**Kdy výchozí stav porušit:** testy použitelnosti, vzorce v podpoře nebo data z funnelu identifikují konkrétní krok, který uživatelé s kontextovou nápovědou nezvládnou. Otestuj krátkou volitelnou prohlídku proti jednoduššímu flow. Nech ji jen tehdy, když zlepší aktivaci nebo čas do hodnoty a nezhorší pozdější retenci; samotné dokončení prohlídky není výhra. Při malých vzorcích označ důkazy jako nejisté a pozoruj dál.

**Osvědčené postupy:**
- Max. 3–5 kroků na prohlídku
- Kdykoli zavíratelná
- Spouštěná uživatelem nebo zobrazená u relevantní překážky; neblokuj první užitečnou akci
- Neopakuj pro vracející se uživatele

---

## Vícekanálový onboarding

### Koordinace e-mailu a aplikace

**E-maily spouštěné událostmi:**
- Uvítací e-mail (okamžitě)
- Nedokončený onboarding (po 24 h, 72 h)
- Dosažená aktivace (oslava + další krok)
- Objevování funkcí (dny 3, 7, 14)

**E-mail by měl:**
- Posilovat akce v aplikaci, ne je duplikovat
- Vracet do produktu s konkrétním CTA
- Být personalizovaný podle provedených akcí

---

## Práce se zaseknutými uživateli

### Detekce
Definuj kritéria „zaseknutí“ (X dní neaktivity, nedokončené nastavení)

### Taktiky opětovného zapojení

1. **E-mailová sekvence** – připomenutí hodnoty, řešení překážek, nabídka pomoci
2. **Obnova v aplikaci** – uvítání zpět, pokračování tam, kde uživatel skončil
3. **Lidský kontakt** – u hodnotných účtů osobní oslovení

---

## Měření

### Klíčové metriky

| Metrika | Popis |
|--------|-------------|
| Míra aktivace | % uživatelů, kteří dosáhnou aktivační události |
| Čas do aktivace | Jak dlouho trvá první hodnota |
| Dokončení onboardingu | % uživatelů, kteří dokončí nastavení |
| Retence den 1/7/30 | Míra návratu podle časového rámce |

### Analýza funnelu

Sleduj odpad v každém kroku:
```
Registrace → Krok 1 → Krok 2 → Aktivace → Retence
100 %        80 %      60 %      40 %       25 %
```

Najdi největší propady a zaměř se na ně.

---

## Formát výstupu

### Audit onboardingu
U každého problému: zjištění → dopad → doporučení → priorita

### Návrh onboardingového flow
- Aktivační cíl
- Flow krok za krokem
- Položky checklistu (pokud je to relevantní)
- Copy pro prázdné stavy
- Spouštěče e-mailové sekvence
- Plán metrik

**Kontrola před odevzdáním:** pojmenuj aktivační událost i s kohortou a pozorovacími okny. Pokud aktivace není definovaná nebo stojí na korelaci z nedokončených kohort, vrať se před doporučením změn flow k definici aktivace a k hledání aha momentu. Pak ověř, že k této události vede každá položka checklistu, prázdný stav i výzva (pokud ne, vrať se k návrhu onboardingového flow) a že plán metrik vykazuje míru aktivace a čas do aktivace podle kohort (pokud ne, vrať se k měření).
---

## Běžné vzorce podle typu produktu

| Typ produktu | Klíčové kroky |
|--------------|-----------|
| B2B SaaS | Průvodce nastavením → první hodnotná akce → pozvání týmu → hlubší nastavení |
| Marketplace | Dokončení profilu → procházení → první transakce → opakovaná smyčka |
| Mobilní aplikace | Oprávnění → rychlá výhra → nastavení push notifikací → smyčka návyku |
| Obsahová platforma | Sledování/přizpůsobení → konzumace → tvorba → zapojení |

---

## Nápady na experimenty

Když doporučuješ experimenty, zvaž testy pro:
- Zjednodušení flow (počet kroků, pořadí)
- Mechaniky pokroku a motivace
- Personalizaci podle role nebo cíle
- Dostupnost podpory a nápovědy

**Komplexní nápady na experimenty**: viz [references/experiments.md](references/experiments.md)

---

## Reference

- **[references/minimum-path-to-value.md](references/minimum-path-to-value.md)** — MPTV, Hickův zákon, proces inventura → odstranění → rekonstrukce, benchmarky opuštění (40–60 % po jedné relaci; 75–80 % během prvního dne) a vzorce (Stripe, Calendly, Notion).
- **[references/activation-models.md](references/activation-models.md)** — 5 aktivačních modelů, kompromis s platební kartou, Model-Market Fit, Evernote vs. Notion.
- **[references/experiments.md](references/experiments.md)** — komplexní nápady na A/B testy a experimenty.

---

## Otázky ke konkrétnímu úkolu

1. Která raná akce předpovídá pozdější retenci — s jakým aktivačním oknem a na jaké plně sledované kohortě registrací?
2. Co se děje hned po registraci?
3. Kde uživatelé aktuálně odpadají?
4. Jaký je tvůj cíl míry aktivace?
5. Máš kohortovou analýzu úspěšných vs. odešlých uživatelů?

---

## Související skilly

- **signup**: Pro optimalizaci registrace před onboardingem
- **emails**: Pro onboardingovou sérii e-mailů
- **paywalls**: Pro převod na placenou verzi během/po onboardingu
- **ab-testing**: Pro testování změn onboardingu
