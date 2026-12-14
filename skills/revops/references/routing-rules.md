# Pravidla routingu leadů

Rozhodovací stromy, konfigurace pro konkrétní platformy, routing podle teritorií, ABM routing a benchmarky speed-to-lead.

## Rozhodovací strom routingu

Pomocí této šablony zmapuj logiku routingu:

```
Přijde nový lead
│
├─ Jde o jmenovaný/cílový účet?
│  ├─ ANO → Routuj na přiřazeného vlastníka účtu
│  └─ NE ↓
│
├─ Je ACV pravděpodobně > 50 000 USD? (podle velikosti firmy + oboru)
│  ├─ ANO → Routuj na tým enterprise AE
│  └─ NE ↓
│
├─ Jde o PLG registraci s týmovým používáním?
│  ├─ ANO → Routuj na PLG obchodního specialistu
│  └─ NE ↓
│
├─ Odpovídá lead nějakému teritoriu?
│  ├─ ANO → Routuj na vlastníka teritoria
│  └─ NE ↓
│
└─ Výchozí: Round-robin mezi dostupnými obchodníky
   └─ Pokud není dostupný žádný obchodník: Přiřaď do týmové fronty se SLA 1 hodina
```

Strom si přizpůsob svému byznysu. Klíčový princip: **nejdřív routuj na nejkonkrétnější shodu, pak padni zpět na obecnou.**

---

## Konfigurace round-robinu

### Základní pravidla round-robinu

1. Rozděluj leady rovnoměrně mezi způsobilé obchodníky
2. Přeskakuj obchodníky na dovolené, s plnou kapacitou nebo s plnou pipeline
3. Važ podle plnění kvóty (obchodníci pod kvótou dostávají mírnou přednost)
4. Počítadlo rozdělení resetuj týdně nebo měsíčně
5. Každé přiřazení loguj kvůli auditu

### Nastavení round-robinu v HubSpotu

**Pomocí nástroje pro rotaci v HubSpotu:**
- Přejdi do Automation → Workflows
- Spouštěč: vlastnost kontaktu „Lifecycle Stage“ se rovná „MQL“
- Akce: Rotate contact owner mezi vybranými uživateli
- Možnosti: rovnoměrné rozdělení, přeskakování nedostupných vlastníků
- Po přiřazení přidej zpoždění + vytvoření úkolu

**Vlastní rotace pomocí workflow:**
1. Vytvoř vlastní vlastnost „Rotation Counter“ (číslo)
2. Spouštěč workflow: vytvořen nový MQL
3. Větvení podle hodnoty počítadla (0, 1, 2… pro každého obchodníka)
4. Nastav vlastníka kontaktu na odpovídajícího obchodníka
5. Zvyš počítadlo (při maximu resetuj)
6. Vytvoř úkol k follow-upu s termínem podle SLA

### Nastavení round-robinu v Salesforce

**Pomocí Lead Assignment Rules:**
1. Setup → Feature Settings → Marketing → Lead Assignment Rules
2. Vytvoř položky pravidel v pořadí priority (nejkonkrétnější první)
3. Pro round-robin: použij pravidlo přiřazení + vlastní logiku

**Pomocí Flow pro pokročilý routing:**
1. Vytvoř Record-Triggered Flow při vytvoření leadu
2. Get Records: dotaz na vlastní objekt „Rep Queue“ pro dalšího dostupného obchodníka
3. Prvek Decision: kontrola dostupnosti, kapacity a teritoria obchodníka
4. Update Records: přiřazení vlastníka leadu
5. Create Task: úkol k follow-upu se SLA
6. Aktualizuj „Rep Queue“ kvůli sledování posledního přiřazení

---

## Routing podle teritorií

### Podle geografie

| Teritorium | Regiony | Přiřazený tým |
|-----------|---------|---------------|
| Západ | CA, WA, OR, NV, AZ, UT, CO, HI | Tým Západ |
| Střed | TX, IL, MN, MO, OH, MI, WI, IN | Tým Střed |
| Východ | NY, MA, PA, NJ, CT, VA, FL, GA | Tým Východ |
| Mezinárodní | Vše mimo USA | Mezinárodní tým |

- **V ČR/CEE:** typické dělení bývá např. Čechy / Morava a Slezsko / Slovensko / DACH a zbytek EU; u malého trhu často stačí routing podle segmentu nebo jazyka místo geografie.

### Podle velikosti firmy

| Segment | Velikost firmy | Tým |
|---------|-------------|------|
| SMB | 1–50 zaměstnanců | Inside sales |
| Střední segment | 51–500 zaměstnanců | AE pro střední segment |
| Enterprise | 501–5000 zaměstnanců | Enterprise AE |
| Strategický | 5000+ zaměstnanců | Tým strategických účtů |

### Podle oboru

| Vertikála | Obory | Specialista |
|----------|-----------|------------|
| Tech | SaaS, IT služby, hardware | Obchodník pro tech vertikálu |
| Finance | Bankovnictví, pojišťovnictví, fintech | Obchodník pro finanční vertikálu |
| Zdravotnictví | Nemocnice, farmacie, healthtech | Obchodník pro zdravotnictví |
| Obecné | Všechny ostatní | Obecný pool (round-robin) |

### Hybridní model teritorií

Pro přesnost zkombinuj více dimenzí:

```
Přijde lead
├─ Velikost firmy > 1000?
│  ├─ ANO → Enterprise tým
│  │  └─ Dále routuj podle geografie
│  └─ NE ↓
├─ Obor = zdravotnictví nebo finance?
│  ├─ ANO → Specialista na vertikálu
│  └─ NE ↓
└─ Round-robin v obecném poolu
   └─ Vážený podle geografické preference
```

---

## Routing jmenovaných účtů / ABM

### Nastavení

1. **Definuj seznam cílových účtů** (typicky 50–500 účtů)
2. **Přiřaď v CRM vlastníky účtů** (1 obchodník na účet)
3. **Logika shody:** Jakýkoli lead z domény cílového účtu jde na vlastníka účtu
4. **Pravidla párování:**
   - Shoda e-mailové domény (primární)
   - Přibližná shoda názvu firmy (sekundární, vyžaduje ruční kontrolu)
   - Převod IP adresy na firmu (terciární, pro anonymní návštěvníky)

### Pravidla ABM routingu

| Úroveň | Typ účtu | Routing | SLA reakce |
|------|-------------|---------|--------------|
| Úroveň 1 | Top 20 strategických účtů | Jmenovaný vlastník, okamžité upozornění | 1 hodina |
| Úroveň 2 | Top 100 cílových účtů | Jmenovaný vlastník, standardní upozornění | 4 hodiny |
| Úroveň 3 | Shoda s cílovým oborem / velikostí | Teritorium nebo round-robin | Tentýž pracovní den |

### Práce s více kontakty

Když se zapojí více kontaktů ze stejného účtu:
- Routuj všechny kontakty na **stejného vlastníka účtu**
- Informuj vlastníka o nově příchozích kontaktech
- Sleduj skóre zapojení na úrovni účtu (součet všech kontaktů)
- Spusť upozornění na „nákupní komisi“, když se zapojí 3+ kontakty z jednoho účtu

---

## Data o speed-to-lead

### Vliv reakční doby na konverzi

| Reakční doba | Relativní míra kvalifikace | Poznámky |
|---------------|---------------------------|-------|
| Do 5 minut | **21×** vyšší pravděpodobnost kvalifikace | Zlatý standard |
| 5–10 minut | 10× vyšší pravděpodobnost | Stále silné |
| 10–30 minut | 4× vyšší pravděpodobnost | Pro většinu přijatelné |
| 30 min – 1 hodina | 2× vyšší pravděpodobnost | Pod úrovní best practice |
| 1–24 hodin | Výchozí úroveň | Oborový průměr |
| 24+ hodin | O 60 % nižší než výchozí úroveň | Lead je fakticky vychladlý |

Zdroj: Lead Connect, InsideSales.com

### Zavedení speed-to-lead

1. **Okamžitá notifikace** — Push notifikace + e-mail obchodníkovi při vytvoření MQL
2. **Automatický úkol s časovačem** — Úkol s odpočtem SLA 5 minut
3. **Eskalační řetězec:**
   - 5 min: upozornění původního obchodníka
   - 15 min: upozornění záložního obchodníka
   - 30 min: upozornění manažera
   - 1 hodina: lead přeřazen dalšímu dostupnému obchodníkovi
4. **Měř a reportuj** — Skutečné reakční doby sleduj týdně; oceňuj rychlé reagující

### Automatizace speed-to-lead

**Spouštěč:** vytvořen nový MQL
**Akce:**
1. Přiřaď obchodníkovi podle pravidel routingu (okamžitě)
2. Pošli obchodníkovi push notifikaci + e-mail
3. Vytvoř úkol: „Kontaktovat [jméno leadu] — SLA 5 min“
4. Spusť časovač SLA
5. Pokud do 15 min není zalogovaná aktivita → upozorni záložního obchodníka
6. Pokud do 30 min není aktivita → upozorni manažera
7. Pokud do 60 min není aktivita → přeřaď přes round-robin

### Měření speed-to-lead

Tyto metriky sleduj týdně:
- **Průměrný čas do prvního kontaktu** (od vytvoření MQL po první hovor/e-mail)
- **Medián času do prvního kontaktu** (méně zkreslený odlehlými hodnotami)
- **% leadů kontaktovaných v rámci SLA** (cíl: 90 %+)
- **Míra kontaktu podle denní doby** (odhal mezery v pokrytí)
- **Konverzní poměr podle reakční doby** (dokaž ROI rychlosti)
