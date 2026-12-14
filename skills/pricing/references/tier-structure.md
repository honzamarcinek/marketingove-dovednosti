# Struktura tarifů a balíčky

## Obsah
- Kolik tarifů?
- Framework Good-Better-Best
- Strategie odlišení tarifů
- Ukázková struktura tarifů
- Balíčky pro persony (Určení cenových person, Balíčky podle person)
- Freemium vs. free trial (Kdy použít freemium, Kdy použít free trial, Hybridní přístupy)
- Enterprise ceny (Kdy přidat individuální cenu, Prvky enterprise tarifu, Strategie enterprise cen)

## Kolik tarifů?

**2 tarify:** Jednoduchá, jasná volba
- Funguje pro: Jasné rozdělení malé firmy vs. enterprise
- Riziko: Můžeš nechat peníze ležet na stole

**3 tarify:** Oborový standard
- Good = Vstupní bod
- Better = Doporučený (ukotvený vůči Best)
- Best = Zákazníci s vysokou hodnotou

**4+ tarify:** Jemnější členění
- Funguje pro: Široké spektrum velikostí zákazníků
- Riziko: Rozhodovací paralýza, složitost

---

## Framework Good-Better-Best

**Good (vstupní tarif):**
- Účel: Odstranit bariéry vstupu
- Obsahuje: Základní funkce, omezené využití
- Cena: Nízká, dostupná
- Cílová skupina: Malé týmy, vyzkoušení před nákupem

**Better (doporučený tarif):**
- Účel: Kam se dostane většina zákazníků
- Obsahuje: Plné funkce, rozumné limity
- Cena: Tvoje „kotevní“ cena
- Cílová skupina: Rostoucí týmy, seriózní uživatelé

**Best (prémiový tarif):**
- Účel: Zachytit zákazníky s vysokou hodnotou
- Obsahuje: Všechno, pokročilé funkce, vyšší limity
- Cena: Prémiová (často 2–3× „Better“)
- Cílová skupina: Větší týmy, power useři, enterprise

---

## Strategie odlišení tarifů

**Zamčení funkcí:**
- Základní funkce ve všech tarifech
- Pokročilé funkce ve vyšších tarifech
- Funguje, když mají funkce jasně odlišnou hodnotu

**Limity využití:**
- Stejné funkce, jiné limity
- Víc uživatelů, úložiště, volání API ve vyšších tarifech
- Funguje, když hodnota roste s využitím

**Úroveň podpory:**
- E-mailová podpora → Prioritní podpora → Dedikovaný customer success
- Funguje pro produkty se složitou implementací

**Přístup a přizpůsobení:**
- Přístup k API, SSO, vlastní branding
- Funguje pro odlišení enterprise

---

## Ukázková struktura tarifů

```
┌────────────────┬─────────────────┬─────────────────┬─────────────────┐
│                │ Starter         │ Pro             │ Business        │
│                │ $29/měs.        │ $79/měs.        │ $199/měs.       │
├────────────────┼─────────────────┼─────────────────┼─────────────────┤
│ Uživatelé      │ Až 5            │ Až 20           │ Neomezeně       │
│ Projekty       │ 10              │ Neomezeně       │ Neomezeně       │
│ Úložiště       │ 5 GB            │ 50 GB           │ 500 GB          │
│ Integrace      │ 3               │ 10              │ Neomezeně       │
│ Analytika      │ Základní        │ Pokročilá       │ Na míru         │
│ Podpora        │ E-mail          │ Prioritní       │ Dedikovaná      │
│ Přístup k API  │ ✗               │ ✓               │ ✓               │
│ SSO            │ ✗               │ ✗               │ ✓               │
│ Audit logy     │ ✗               │ ✗               │ ✓               │
└────────────────┴─────────────────┴─────────────────┴─────────────────┘
```

> V ČR: Pokud ceník cílí na spotřebitele, uváděj ceny včetně DPH; u B2B ceníku jasně označ „bez DPH“.

---

## Balíčky pro persony

### Určení cenových person

Různí zákazníci mají různou:
- Ochotu platit
- Potřebu funkcí
- Nákupní proces
- Vnímání hodnoty

**Segmentuj podle:**
- Velikosti firmy (živnostník → malá firma → enterprise)
- Případu užití (marketing vs. obchod vs. podpora)
- Pokročilosti (začátečník → power user)
- Odvětví (rozdílné rozpočtové zvyklosti)

### Balíčky podle person

**Krok 1: Definuj persony**

| Persona | Velikost | Potřeby | Ochota platit | Příklad |
|---------|------|-------|-----|---------|
| Freelancer | 1 osoba | Základní funkce | Nízká | $19/měs. |
| Malý tým | 2–10 | Spolupráce | Střední | $49/měs. |
| Rostoucí firma | 10–50 | Škálování, integrace | Vyšší | $149/měs. |
| Enterprise | 50+ | Bezpečnost, podpora | Vysoká | Individuálně |

**Krok 2: Přiřaď funkce personám**

| Funkce | Freelancer | Malý tým | Rostoucí | Enterprise |
|---------|------------|------------|---------|------------|
| Základní funkce | ✓ | ✓ | ✓ | ✓ |
| Spolupráce | — | ✓ | ✓ | ✓ |
| Integrace | — | Omezené | Plné | Plné |
| Přístup k API | — | — | ✓ | ✓ |
| SSO/SAML | — | — | — | ✓ |
| Audit logy | — | — | — | ✓ |
| Individuální smlouva | — | — | — | ✓ |

**Krok 3: Nastav cenu podle hodnoty pro každou personu**
- Prozkoumej ochotu platit v jednotlivých segmentech
- Nastav ceny, které zachytí hodnotu, aniž by blokovaly adopci
- Zvaž landing pages pro jednotlivé segmenty

---

## Freemium vs. free trial

### Kdy použít freemium

**Freemium funguje, když:**
- Produkt má virální/síťové efekty
- Uživatelé zdarma přinášejí hodnotu (obsah, data, doporučení)
- Velký trh, kde objem táhne procentuální konverze
- Nízké mezní náklady na obsluhu uživatelů zdarma
- Jasné limity funkcí/využití jako spouštěč upgradu

> V ČR: Na malém trhu je absolutní počet uživatelů zdarma, kteří konvertují, nižší. Freemium se tu vyplatí spíš u produktů s mezinárodní ambicí nebo se silným síťovým efektem.

**Rizika freemia:**
- Uživatelé zdarma nemusí nikdy konvertovat
- Snižuje vnímanou hodnotu produktu
- Náklady na podporu neplatících uživatelů
- Pozdější zdražení je obtížnější

### Kdy použít free trial

**Free trial funguje, když:**
- Produkt potřebuje čas, aby ukázal hodnotu
- Vyžaduje investici do onboardingu/nastavení
- B2B s nákupními komisemi
- Vyšší cenové hladiny
- Produkt je po nastavení „lepkavý“

**Osvědčené postupy pro trial:**
- 7–14 dní pro jednoduché produkty
- 14–30 dní pro složité produkty
- Plný přístup (bez omezení funkcí)
- Jasné odpočítávání a připomínky
- Kompromis mezi volitelnou a povinnou platební kartou

**Platební karta předem:**
- Vyšší konverze z trialu na placenou verzi (40–50 % vs. 15–25 %)
- Menší objem trialů
- Lépe kvalifikované leady

> V ČR/EU: Pokud se trial po skončení automaticky mění v placené předplatné, musí to být spotřebiteli jasně řečeno před zadáním karty a připomenuto před prvním stržením; zrušení musí být stejně snadné jako registrace.

### Hybridní přístupy

**Freemium + trial:**
- Bezplatný tarif s omezenými funkcemi
- Trial prémiových funkcí
- Příklad: Zoom (zdarma 40 minut, trial verze Pro)

**Obrácený trial (reverse trial):**
- Začíná se s plným přístupem
- Po trialu přechod na bezplatný tarif
- Příklad: Uživatel vidí prémiovou hodnotu a žije s omezeními, dokud není připraven

---

## Enterprise ceny

### Kdy přidat individuální cenu

„Kontaktujte obchod“ přidej, když:
- Velikost obchodů přesahuje $10k+ ARR
- Zákazníci potřebují individuální smlouvy
- Je potřeba implementace/onboarding
- Existují požadavky na bezpečnost/compliance
- Jsou zapojené nákupní procesy (procurement)

### Prvky enterprise tarifu

**Základní očekávání:**
- SSO/SAML
- Audit logy
- Administrátorské nástroje
- SLA dostupnosti
- Bezpečnostní certifikace

**Přidaná hodnota:**
- Dedikovaná podpora/customer success
- Onboarding na míru
- Školení
- Integrace na míru
- Přednostní vliv na roadmapu

### Strategie enterprise cen

**Per-seat ve velkém:**
- Množstevní slevy pro velké týmy
- Příklad: $15/uživatel (standard) → $10/uživatel (100+)

**Platformní poplatek + spotřeba:**
- Základní poplatek za přístup
- Nad prahy účtování podle spotřeby
- Příklad: $500/měs. základ + $0.01 za volání API

**Smlouvy založené na hodnotě:**
- Cena navázaná na tržby/výsledky zákazníka
- Příklad: % z transakcí, podíl na tržbách
