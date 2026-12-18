# Vzory toků zrušení

Podrobné vzory toků zrušení podle typu byznysu, poskytovatele fakturace a oboru.

---

## Tok zrušení podle typu byznysu

### B2C / samoobslužný SaaS

Vysoký objem, málo osobního kontaktu. Tok musí fungovat bez lidského zásahu.

**Struktura toku:**
```
Tlačítko zrušit → Odchodový dotazník (1 otázka) → Dynamická nabídka → Potvrzení → Po zrušení
```

**Charakteristika:**
- Plně automatizovaný, bez člověka ve smyčce
- Rychlý — maximálně 2–3 obrazovky
- Jedna nabídka + jedna záložní, ne menu možností
- Optimalizovaný pro mobil (významná část zrušení probíhá na mobilu)
- Jasné „pokračovat ve zrušení“ v každém kroku

**Typická míra záchrany:** 20–30 %

**Ukázkový tok pro produktivní aplikaci za 600 Kč měsíčně:**
1. „Jaký je hlavní důvod?“ → 6 možností
2. Vybráno „Příliš drahé“ → „Získejte slevu 25 % na 3 měsíce (ušetříte 450 Kč)“
3. Odmítnuto → „Nebo přejděte na náš plán Starter za 250 Kč měsíčně“
4. Odmítnuto → „Je nám líto, že odcházíte. Váš přístup trvá do [datum].“

---

### B2B / týmové plány

Nižší objem, vyšší sázky. Osobní kontakt se vyplatí.

**Struktura toku:**
```
Tlačítko zrušit → Odchodový dotazník → Nabídka (nebo předání CS) → Potvrzení → Po zrušení
```

**Charakteristika:**
- Účty nad prahem MRR předávej customer successu
- Ukaž dopad na tým („Vašich 8 členů týmu ztratí přístup“)
- U enterprise účtů nabídni hovor admin s adminem
- Delší rozmýšlení — nabídni „domluvit si hovor“ jako záchrannou možnost
- Ke zrušení vyžaduj roli admina/vlastníka (ne kteréhokoli člena týmu)

**Typická míra záchrany:** 30–45 % (vyšší díky osobnímu přístupu)

**Směrování podle MRR** (orientační prahy z amerického trhu; v ČR je posuň podle své cenové hladiny):

| MRR účtu | Tok zrušení |
|-------------|-------------|
| <100 USD/měs. | Automatizovaný tok s nabídkami |
| 100–500 USD/měs. | Automatizovaný + označit pro navázání CS |
| 500–2 000 USD/měs. | Předat CS před dokončením zrušení |
| 2 000+ USD/měs. | Zablokovat samoobslužné zrušení, vyžadovat hovor s CS |

U B2C spotřebitelů v EU samoobslužné zrušení neblokuj — vynucený hovor jako jediná cesta ke zrušení může být nekalou praktikou. Poslední řádek se týká B2B smluv.

---

### Freemium / z bezplatného na placený

Uživatelé ruší placený plán, aby se vrátili na bezplatný. Jiná psychologie — neodcházejí, dělají downgrade.

**Struktura toku:**
```
Tlačítko zrušit → Výzva „Přejít na Free?“ → Odchodový dotazník (pokud stále ruší) → Nabídka → Potvrzení
```

**Charakteristika:**
- Začni bezplatným tarifem jako první možností (ne záchrannou nabídkou)
- Ukaž, co si na Free ponechají vs. o co přijdou
- „Záchrana“ je udržet je na Free, ne je úplně ztratit
- Sleduj uživatele na Free pro budoucí kampaně na opětovný upgrade

---

## Tok zrušení podle fakturačního intervalu

### Měsíční předplatitelé

- Citlivější na cenu, kratší závazek
- Slevové nabídky fungují dobře (20–30 % na 2–3 měsíce)
- Pozastavení je účinné (1–2 měsíce)
- Jako alternativu navrhni roční plán se slevou

**Priorita nabídek:**
1. Sleva (pokud důvod = cena)
2. Pozastavení (pokud důvod = nepoužívám / dočasné)
3. Přechod na roční plán (pokud jsou zapojení, ale citliví na cenu)

### Roční předplatitelé

- Vyšší závazek, často ruší ze silnějších důvodů
- Záleží na očekávání poměrné refundace
- Delší okno pro záchranu (už zaplatili)
- Osobní kontakt je odůvodněnější (v sázce je vyšší LTV)

**Priorita nabídek:**
1. Pozastavení zbytku období (pokud dočasné)
2. Úprava plánu + kredit na další obnovu
3. Osobní kontakt od CS
4. Částečná refundace + downgrade (lepší než plná refundace + zrušení)

**Řešení refundací:**
- Nabídni poměrnou refundaci, pokud zbývá významná doba
- „Pozastavit do obnovy“, pokud zbývají méně než 3 měsíce
- Buď velkorysý — špatné zkušenosti s refundací vytvářejí hlasité kritiky

---

## Vzory záchranných nabídek

### Slevový žebříček

Nezačínej největší slevou. Stupňuj:

```
Klik na zrušit → sleva 15 % → stále ruší → sleva 25 % → stále ruší → nech je odejít
```

**Pravidla:**
- Maximálně 2 slevové nabídky na jednu session zrušení
- Nikdy nepřekračuj 30 % (vyšší učí chování „zrušit kvůli slevě“)
- Časově omez slevy (2–3 měsíce, pak se vrací plná cena)
- Sleduj ty, kdo slevu přijali — pokud za plnou cenu zruší znovu, nenabízej ji znovu

### Playbook pozastavení

Pozastavení je často lepší než sleva, protože nesnižuje hodnotu produktu.

**Implementace:**

| Nastavení | Doporučení |
|---------|---------------|
| Možnosti délky pozastavení | 1 měsíc, 2 měsíce, 3 měsíce |
| Výchozí volba | 1 měsíc (nejkratší) |
| Maximální pozastavení | 3 měsíce (z delších se málokdo vrátí) |
| Během pozastavení | Zachovat data, odebrat přístup |
| Reaktivace | Automatická reaktivace s e-mailem 7 dní předem |
| Opakovaná pozastavení | Povolit 1 pozastavení za 12 měsíců |

**Sekvence reaktivace po pozastavení:**
- Den −7: „Vaše pozastavení končí za 7 dní. Nezaháleli jsme — tady je, co je nového.“
- Den −1: „Zítra vás zase vítáme! Tady je, co na vás čeká.“
- Den 0: „Jste zpět! Tady je rychlá prohlídka novinek.“

### Cesta downgradu

U produktů s více plány je downgrade nejsilnější záchrana:

```
┌─────────────────────────────────────────┐
│  Než odejdete, co takhle přizpůsobit    │
│  plán vašim potřebám?                   │
│                                         │
│  Současný: Pro (1 190 Kč měsíčně)       │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │ Přejít na Starter (490 Kč/měs.) │    │
│  │                                 │    │
│  │ ✓ Zůstane: projekty, integrace  │    │
│  │ ✗ Přijdete o: pokročilou        │    │
│  │   analytiku, týmové funkce      │    │
│  │                                 │    │
│  │ [Přejít na Starter]             │    │
│  └─────────────────────────────────┘    │
│                                         │
│  [Ne, děkuji, pokračovat ve zrušení]    │
└─────────────────────────────────────────┘
```

**Osvědčené postupy pro downgrade:**
- Ukaž přesně, co si ponechají a o co přijdou
- Pro snadné přehlédnutí použij fajfky a křížky
- Zachovej jejich data i na nižším plánu
- Pokud udělají downgrade, nezobrazuj jim výzvy k upgradu alespoň 30 dní

### Řešení přechodu ke konkurenci

Když je důvodem zrušení „přecházím ke konkurenci“:

1. **Zeptej se, ke kterému konkurentovi** (volitelné, nenuť)
2. **Ukaž srovnání**, pokud ho máš (viz skill competitors)
3. **Nabídni kredit na migraci** („Na 3 měsíce dorovnáme jejich cenu“)
4. **Požádej o hovor se zpětnou vazbou** („15 minut, abychom pochopili, co nám chybí“)

Tato data jsou zlatem pro produktový i marketingový tým.

---

## Zážitek po zrušení

Co se stane po zrušení, je důležité pro:
- Potenciál win-backu
- Šíření ústním podáním
- Vyznění recenzí

### Potvrzovací stránka

```
Vaše předplatné bylo zrušeno.

Co bude dál:
• Přístup vám zůstává do [datum konce fakturačního období]
• Vaše data uchováme 90 dní
• Účet můžete kdykoli znovu aktivovat v nastavení

[Znovu aktivovat účet]

Rádi vás zase uvidíme. Budeme se dál zlepšovat podle zpětné vazby
od zákazníků, jako jste vy.
```

### Sekvence po zrušení

| Načasování | Akce |
|--------|--------|
| Okamžitě | Potvrzovací e-mail s datem konce přístupu |
| Den 1 | (Nic — nepůsob zoufale) |
| Den 7 | NPS/dotazník spokojenosti s celkovou zkušeností |
| Den 30 | E-mail „Co je nového“ s nedávnými vylepšeními |
| Den 60 | Reaguj na jejich konkrétní důvod zrušení, pokud je vyřešený |
| Den 90 | Poslední win-back se speciální nabídkou |

*V ČR/EU:* e-maily od dne 30 dál jsou obchodní sdělení. Bývalému zákazníkovi je můžeš posílat v rámci výjimky pro vlastní obdobné produkty podle zákona č. 480/2004 Sb., jen pokud dostal možnost odmítnout je už při sběru e-mailu a v každé zprávě má snadné odhlášení.

**Podrobné win-back e-mailové sekvence**: viz skill emails.

---

## Pravidla segmentace

Nejúčinnější toky zrušení používají segmentaci a ukazují různým zákazníkům různé nabídky.

### Dimenze segmentace

| Dimenze | Proč na ní záleží |
|-----------|---------------|
| Plán / MRR | Zákazníci s vyšší hodnotou dostanou osobní kontakt |
| Délka vztahu | Dlouholetí zákazníci dostanou štědřejší nabídky |
| Úroveň používání | Intenzivní uživatelé dostanou jiné sdělení než spící |
| Fakturační interval | Měsíční vs. roční potřebují jiný přístup |
| Předchozí záchrany | Opakovanému rušiteli nenabízej znovu stejnou slevu |
| Důvod zrušení | Určuje, kterou nabídku ukázat (základní mapování) |

### Toky pro jednotlivé segmenty

**Nový zákazník (< 30 dní):**
- Neaktivoval se. Záchranou je onboarding, ne slevy.
- Nabídka: bezplatný onboardingový hovor, pomoc s nastavením, prodloužený trial
- Otázka: „Čeho jste chtěli dosáhnout?“ (zjisti, co chybí)

**Zapojený zákazník, který ruší kvůli ceně:**
- Produkt má rád, ale nedokáže ospravedlnit náklady.
- Nabídka: sleva, přechod na roční plán, downgrade
- Vysoký potenciál záchrany

**Spící zákazník (30+ dní bez přihlášení):**
- Zapomněl na vás. Sleva ho nevrátí.
- Nabídka: pozastavení předplatného, rozhovor „co se změnilo?“
- Nízký potenciál záchrany — soustřeď se na zjištění proč

**Power user přecházející ke konkurenci:**
- Aktivně si vybírá něco jiného.
- Nabídka: konkurenční dorovnání, hovor se zpětnou vazbou, náhled roadmapy
- Střední potenciál záchrany — záleží na důvodu

---

## Checklist implementace

### Fáze 1: Základ (týden 1)
- [ ] Přidej tok zrušení (dotazník + 1 nabídka + potvrzení)
- [ ] Nastav odchodový dotazník s 5–7 kategoriemi důvodů
- [ ] Namapuj jednu nabídku na každý důvod (jednoduché mapování 1:1)
- [ ] Sleduj důvody zrušení a míru záchrany v analytice
- [ ] Zapni pre-dunningové e-maily o expiraci karty

### Fáze 2: Optimalizace (týdny 2–4)
- [ ] Přidej záložní nabídky (primární + sekundární na důvod)
- [ ] Implementuj možnost pozastavení předplatného
- [ ] Nastav sekvenci dunningových e-mailů (4 e-maily během 10 dní)
- [ ] Zapni chytré opakování (Stripe Smart Retries nebo ekvivalent)
- [ ] Přidej směrování podle MRR pro účty s vysokou hodnotou

### Fáze 3: Pokročilé (měsíc 2+)
- [ ] Postav health score ze signálů používání
- [ ] Nastav spouštěče proaktivních zásahů
- [ ] A/B testuj výši slev a typy nabídek
- [ ] Segmentuj toky podle plánu, délky vztahu a používání
- [ ] Win-back sekvence po zrušení (koordinuj se skillem emails)
- [ ] Kohortová analýza: churn podle kanálu, plánu, délky vztahu

---

## Poznámky ke compliance

### Zákony o rušení předplatného v USA (ROSCA a státní ARL)
- Novelu pravidla Negative Option Rule z roku 2024 (FTC Click-to-Cancel) zrušil odvolací soud osmého obvodu ve věci *Custom Communications, Inc. v. FTC*, č. 24-3137 (8. 7. 2025) a formálně byla stažena v FR Doc. 2026-02866 (91 FR 6507, 12. 2. 2026); necituj ji jako platné federální právo
- Online předplatná dál podléhají zákonu ROSCA (`15 U.S.C. § 8403`, který vyžaduje „jednoduché mechanismy“ k zastavení opakovaných plateb), § 5 zákona o FTC a státním zákonům o automatickém prodlužování (například kalifornskému ARL)
- Nevyžaduj ke zrušení online registrace telefonát a nepřidávej nadměrné kroky, které zrušení ztěžují
- Záchranné nabídky mají nechat jasně viditelnou cestu „pokračovat ve zrušení“

### GDPR / uchovávání dat (EU)
- Informuj uživatele o době uchování dat po zrušení
- Před smazáním účtu nabídni export dat
- Žádosti o výmaz vyřiď bez zbytečného odkladu, nejpozději do jednoho měsíce
- Nepoužívej data po zrušení k marketingu bez souhlasu

### Česká republika
- Ztěžování zrušení (schované tlačítko, nadbytečné kroky, vynucený telefonát u spotřebitele) může být nekalou obchodní praktikou podle zákona č. 634/1992 Sb., o ochraně spotřebitele; dozor vykonává ČOI.
- Nařízení DSA zakazuje online platformám dark patterns, které uživatele manipulují nebo jim ztěžují volbu.
- U zrušení ověř i podmínky ve svých VOP (výpovědní lhůta, refundace) — tok zrušení s nimi musí být v souladu.

### Obecné osvědčené postupy
- Vždy ukaž jasnou cestu k dokončení zrušení
- Nikdy neschovávej tlačítko pro zrušení (dark pattern)
- Zrušení zpracuj, i když záchranný tok skončí chybou
- Zrušení potvrď e-mailem
