# Architektura obsahu pro stránky o konkurenci

Jak strukturovat a udržovat data o konkurentech pro škálovatelné srovnávací stránky.

## Obsah
- Centralizovaná data o konkurentech
- Šablona dat o konkurentovi
- Data o tvém produktu
- Generování stránek
- Struktura indexových stránek (index alternativ, index vs srovnání, osvědčené postupy pro indexové stránky)
- Navigace v patičce

## Centralizovaná data o konkurentech

Pro každého konkurenta vytvoř jeden zdroj pravdy:

```
competitor_data/
├── notion.md
├── airtable.md
├── monday.md
└── ...
```

---

## Šablona dat o konkurentovi

U každého konkurenta zdokumentuj:

```yaml
name: Notion
website: notion.so
tagline: "The all-in-one workspace"
founded: 2016
headquarters: San Francisco

# Positioning
primary_use_case: "dokumenty + jednoduché databáze"
target_audience: "týmy, které chtějí flexibilní pracovní prostor"
market_position: "prémiový, bohatý na funkce"

# Původ dat (před opětovným zveřejněním znovu ověř)
last_verified: 2026-03-14
sources:
  pricing: notion.so/pricing
  features: notion.so/help + vlastní vyzkoušení

# Ceny
pricing_model: per-seat
free_tier: true
free_tier_limits: "omezený počet bloků, 1 uživatel"
starter_price: $8/user/month
business_price: $15/user/month
enterprise: custom

# Funkce (hodnocení 1–5 nebo popis)
features:
  documents: 5
  databases: 4
  project_management: 3
  collaboration: 4
  integrations: 3
  mobile_app: 3
  offline_mode: 2
  api: 4

# Silné stránky (buď upřímný)
strengths:
  - Mimořádně flexibilní a přizpůsobitelný
  - Krásné, moderní rozhraní
  - Silný ekosystém šablon
  - Aktivní komunita

# Slabé stránky (buď férový)
weaknesses:
  - U velkých databází může být pomalý
  - Křivka učení u pokročilých funkcí
  - Omezené automatizace oproti specializovaným nástrojům
  - Omezený offline režim

# Nejlepší pro
best_for:
  - Týmy, které chtějí vše-v-jednom pracovní prostor
  - Workflow s velkým množstvím obsahu
  - Týmy stavějící na dokumentaci
  - Startupy a malé týmy

# Nevhodné pro
not_ideal_for:
  - Složité potřeby projektového řízení
  - Velké databáze (tisíce řádků)
  - Týmy, které potřebují robustní offline režim
  - Enterprise s přísnými požadavky na compliance

# Časté stížnosti (z recenzí)
common_complaints:
  - "Při velkém množství obsahu se zpomaluje"
  - "S růstem workspace je těžké věci najít"
  - "Mobilní aplikace je těžkopádná"

# Poznámky k migraci
migration_from:
  difficulty: medium
  data_export: "Markdown, CSV, HTML"
  what_transfers: "Stránky, databáze"
  what_doesnt: "Automatizace, nastavení integrací"
  time_estimate: "1–3 dny pro malý tým"
```

---

## Data o tvém produktu

Stejná struktura pro tebe — buď upřímný:

```yaml
name: [Váš produkt]
# ... stejná pole

strengths:
  - [Vaše skutečné silné stránky]

weaknesses:
  - [Vaše upřímné slabiny]

best_for:
  - [Vaši ideální zákazníci]

not_ideal_for:
  - [Kdo by měl použít něco jiného]
```

---

## Generování stránek

Každá stránka čerpá z centralizovaných dat:

- **Stránka Alternativa k [konkurent]**: data o konkurentovi + tvoje data
- **Stránka Alternativy k [konkurent]**: data o konkurentovi + tvoje data + další alternativy
- **Stránka Ty vs [konkurent]**: tvoje data + data o konkurentovi
- **Stránka [A] vs [B]**: data o obou konkurentech + tvoje data

**Přínosy**:
- Ceny konkurenta aktualizuješ jednou a změní se všude
- Nové srovnání funkce přidáš jednou a objeví se na všech stránkách
- Konzistentní přesnost napříč stránkami
- Snazší údržba ve velkém

---

## Struktura indexových stránek

### Index alternativ

**URL**: `/alternatives` nebo `/alternatives/index`

**Účel**: Vypisuje všechny stránky „Alternativa k [konkurent]“

**Struktura stránky**:
1. Titulek: „[Váš produkt] jako alternativa“
2. Krátký úvod, proč lidé přecházejí k tobě
3. Seznam všech stránek s alternativami, u každé:
   - Název/logo konkurenta
   - Jednověté shrnutí klíčové odlišnosti od daného konkurenta
   - Odkaz na kompletní srovnání
4. Běžné důvody přechodu (souhrnně)
5. CTA

**Příklad**:
```markdown
## Objevte [Váš produkt] jako alternativu

Zvažujete přechod? Podívejte se, jak si [Váš produkt] stojí v porovnání s nástroji, které vybíráte:

- **[Alternativa k Notionu](/alternatives/notion)** — Lepší pro týmy, které potřebují [X]
- **[Alternativa k Airtable](/alternatives/airtable)** — Lepší pro týmy, které potřebují [Y]
- **[Alternativa k Monday](/alternatives/monday)** — Lepší pro týmy, které potřebují [Z]
```

---

### Index vs srovnání

**URL**: `/vs` nebo `/compare`

**Účel**: Vypisuje všechny stránky „Ty vs [konkurent]“ a „[A] vs [B]“

**Struktura stránky**:
1. Titulek: „Srovnejte [Váš produkt]“
2. Sekce: „[Váš produkt] vs konkurence“ — seznam přímých srovnání
3. Sekce: „Srovnání tváří v tvář“ — seznam stránek [A] vs [B]
4. Krátká poznámka k metodice
5. CTA

---

### Osvědčené postupy pro indexové stránky

**Udržuj je aktuální**: Když přidáš novou srovnávací stránku, přidej ji i do příslušného indexu.

**Interní prolinkování**:
- Odkazy z indexu → na jednotlivé stránky
- Odkazy z jednotlivých stránek → zpět na index
- Prolinkování mezi souvisejícími srovnáními

**SEO hodnota**:
- Indexové stránky se můžou umístit na široké výrazy jako „srovnání nástrojů pro projektové řízení“
- Předávají link equity jednotlivým srovnávacím stránkám
- Pomáhají vyhledávačům objevit veškerý srovnávací obsah

**Možnosti řazení**:
- Podle oblíbenosti (objem hledání)
- Abecedně
- Podle kategorie/případu užití
- Podle data přidání (ukazuje aktuálnost)

**Na indexové stránky zařaď**:
- Datum poslední aktualizace kvůli důvěryhodnosti
- Počet dostupných stránek/srovnání
- Rychlé filtry, pokud máš srovnání hodně

---

## Navigace v patičce

Patička webu se zobrazuje na všech marketingových stránkách, takže je silnou příležitostí k internímu prolinkování stránek o konkurenci.

### Možnost 1: Odkazy na indexové stránky (minimum)

Minimálně přidej do patičky odkazy na indexové stránky se srovnáními:

```
Patička
├── Srovnání
│   ├── Alternativy →  /alternatives
│   └── Srovnání →  /vs
```

Tím zajistíš, že každá marketingová stránka předává link equity tvému rozcestníku srovnávacího obsahu.

### Možnost 2: Sloupce v patičce podle formátu (doporučeno pro SEO)

Pro silnější interní prolinkování vytvoř v patičce samostatné sloupce pro každý formát, který máš postavený, s přímými odkazy na hlavní konkurenty:

```
Patička
├── [Produkt] vs               ├── Alternativy k              ├── Srovnání
│   ├── vs Notion              │   ├── Alternativa k Notionu  │   ├── Notion vs Airtable
│   ├── vs Airtable            │   ├── Alternativa k Airtable │   ├── Monday vs Asana
│   ├── vs Monday              │   ├── Alternativa k Monday   │   ├── Notion vs Monday
│   ├── vs Asana               │   ├── Alternativa k Asaně    │   ├── ...
│   ├── vs Clickup             │   ├── Alternativa ke Clickup │   └── Zobrazit vše →
│   ├── ...                    │   ├── ...                    │
│   └── Zobrazit vše →         │   └── Zobrazit vše →         │
```

**Pravidla**:
- Max. 8 odkazů na sloupec (hlavní konkurenti podle objemu hledání)
- Přidej odkaz „Zobrazit vše“ na kompletní indexovou stránku
- Sloupce vytvářej jen pro formáty, pro které skutečně máš stránky
- Upřednostni konkurenty s nejvyšším objemem hledání

### Proč na odkazech v patičce záleží

1. **Distribuce po celém webu**: odkazy v patičce jsou na každé marketingové stránce a předávají link equity z celého webu srovnávacímu obsahu
2. **Efektivita procházení**: vyhledávače rychle objeví všechny srovnávací stránky
3. **Objevování uživateli**: návštěvníci, kteří tvůj produkt hodnotí, snadno najdou srovnání
4. **Konkurenční positioning**: signalizuje vyhledávačům, že jsi v oboru klíčový hráč

### Poznámky k implementaci

- Při přidání nových prioritních srovnávacích stránek aktualizuj patičku
- Drž patičku čistou — nevypisuj každé srovnání, jen ta hlavní
- Nadpisy sloupců slaď se strukturou URL (např. sloupec „vs“ → URL `/vs/`)
- Mysli na mobil: sloupce se můžou skládat pod sebe, takže je řaď podle priority
