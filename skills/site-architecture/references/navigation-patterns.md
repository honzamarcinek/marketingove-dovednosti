# Vzory navigace

Podrobné vzory navigace pro různé typy webů a kontexty.

---

## Navigace v hlavičce

### Jednoduchá hlavička (4–6 položek)

Nejlepší pro: malé firmy, jednoduché SaaS, portfolia.

```
[Logo]   Funkce   Ceník   Blog   O nás   [Tlačítko CTA]
```

Pravidla:
- Logo vždy odkazuje na homepage
- Tlačítko CTA je úplně vpravo a vizuálně odlišené (vyplněné tlačítko, kontrastní barva)
- Položky seřazené podle priority (nejnavštěvovanější první)
- Aktivní stránka má vizuální indikátor (podtržení, tučné písmo, barva)

### Hlavička s mega menu

Nejlepší pro: SaaS s mnoha funkcemi, e-commerce s kategoriemi, velké obsahové weby.

```
[Logo]   Produkt ▾   Řešení ▾   Zdroje ▾   Ceník   Dokumentace   [CTA]
```

Po najetí/kliknutí na „Produkt“:

```
┌─────────────────────────────────────────────────┐
│  Funkce             Platforma       Integrace    │
│  ─────────          ─────────       ──────────── │
│  Analytika           Zabezpečení    Slack         │
│  Automatizace        API            HubSpot       │
│  Reporty             Compliance     Salesforce    │
│  Dashboardy                         Zapier        │
│                                                   │
│  [Zobrazit všechny funkce →]                      │
└─────────────────────────────────────────────────┘
```

Pravidla mega menu:
- Max. 2–4 sloupce
- Seskupuj položky logicky (podle oblasti funkcí, způsobu použití nebo cílové skupiny)
- Dole přidej odkaz „Zobrazit vše“
- Nevkládej rozbalovací nabídky do mega menu
- Pokud samotné popisky nejsou jasné, přidej k položkám popis

### Rozdělená navigace

Nejlepší pro: aplikace s marketingovou i produktovou navigací.

```
[Logo]   Funkce   Ceník   Blog        [Přihlásit se]   [Registrovat]
├── Marketingová navigace (vlevo) ─┘    └── Přihlašování (vpravo) ──┤
```

Pravá strana obsluhuje přihlašovací akce. Levá strana obsluhuje navigaci mezi stránkami.

---

## Navigace v patičce

### Patička se sloupci (standard)

Nejlepší pro: většinu webů. Uspořádej odkazy do 3–5 tematických sloupců.

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  Produkt          Zdroje           Firma         Právní  │
│  ─────────        ──────────       ─────────     ─────   │
│  Funkce           Blog             O nás         Ochrana │
│  Ceník            Návody           Kariéra       os. úd. │
│  Integrace        Šablony          Kontakt       Podmínky│
│  Changelog        Případ. studie   Pro média     Cookies │
│  Zabezpečení      Webináře         Partneři              │
│                                                          │
│  [Logo]  © 2026 Název firmy, IČO 12345678                │
│  Sociální sítě: [Twitter] [LinkedIn] [GitHub]            │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

V ČR patří do patičky identifikační údaje provozovatele (název, IČO, sídlo, zápis v obchodním rejstříku nebo živnostenském rejstříku) a odkaz na nastavení cookies, kde lze souhlas změnit nebo odvolat.

### Minimální patička

Nejlepší pro: jednoduché weby, landing pages.

```
┌──────────────────────────────────────────────────────────┐
│  [Logo]                                                  │
│  © 2026 Firma · Ochrana os. údajů · Podmínky · Kontakt   │
└──────────────────────────────────────────────────────────┘
```

### Rozšířená patička

Nejlepší pro: weby, které patičku využívají pro SEO (srovnávací stránky, stránky lokalit, odkazy na zdroje).

```
┌──────────────────────────────────────────────────────────┐
│  Produkt     Zdroje       Srovnání         Použití       │
│  Funkce      Blog         vs Konkurent A   Pro startupy  │
│  Ceník       Návody       vs Konkurent B   Pro enterprise│
│  API         Šablony      vs Konkurent C   Pro agentury  │
│                                                          │
│  Integrace                Oblíbené články                │
│  Slack       Zapier       Jak udělat X                   │
│  HubSpot     Salesforce   Průvodce Y                     │
│                           Šablona: Z                     │
│                                                          │
│  [Logo]  © 2026 · Ochrana os. údajů · Podmínky · Zabezp. │
└──────────────────────────────────────────────────────────┘
```

---

## Postranní navigace

### Postranní panel dokumentace

Trvalý levý postranní panel se sbalitelnými sekcemi.

```
Začínáme
  ├── Instalace
  ├── Rychlý start
  └── Konfigurace

Návody
  ├── Autentizace
  ├── Datové modely
  └── Nasazení

API reference
  ├── REST API
  │   ├── Uživatelé
  │   ├── Projekty
  │   └── Webhooky
  └── GraphQL

Příklady
  ├── Next.js
  ├── Rails
  └── Python

Changelog
```

Pravidla:
- Aktuální stránka zvýrazněná
- Sekce sbalitelné (aktivní sekce ve výchozím stavu rozbalená)
- Vyhledávání nahoře v postranním panelu
- Navigace „Předchozí / Další“ dole v obsahové oblasti
- Při scrollování zůstává na místě (sticky)

### Postranní panel kategorií blogu

```
Kategorie
  ├── SEO (24)
  ├── CRO (18)
  ├── Obsah (15)
  ├── Placené reklamy (12)
  └── Analytika (9)

Oblíbené články
  ├── Jak zlepšit SEO
  ├── Průvodce landing pages
  └── Nastavení analytiky

Newsletter
  └── [Formulář pro přihlášení e-mailem]
```

---

## Drobečková navigace

### Standardní formát

```
Domů > Funkce > Analytika
Domů > Blog > Kategorie SEO > Jak na analýzu klíčových slov
Domů > Dokumentace > API reference > Autentizace
```

Pravidla:
- Oddělovač: `>` nebo `/` (buď konzistentní)
- Každý segment kromě aktuální stránky je odkaz
- Aktuální stránka je prostý text (bez odkazu)
- Aktuální stránku nezahrnuj, pokud je název už viditelný jako H1

### Se schema markupem

```html
<nav aria-label="Drobečková navigace">
  <ol itemscope itemtype="https://schema.org/BreadcrumbList">
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <a itemprop="item" href="/"><span itemprop="name">Domů</span></a>
      <meta itemprop="position" content="1" />
    </li>
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <a itemprop="item" href="/features"><span itemprop="name">Funkce</span></a>
      <meta itemprop="position" content="2" />
    </li>
    <li itemprop="itemListElement" itemscope itemtype="https://schema.org/ListItem">
      <span itemprop="name">Analytika</span>
      <meta itemprop="position" content="3" />
    </li>
  </ol>
</nav>
```

Nebo použij JSON-LD (doporučeno):

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Domů", "item": "https://example.com/" },
    { "@type": "ListItem", "position": 2, "name": "Funkce", "item": "https://example.com/features" },
    { "@type": "ListItem", "position": 3, "name": "Analytika" }
  ]
}
```

---

## Mobilní navigace

### Hamburger menu

Standard pro mobil. Všechny položky navigace se sbalí do ikony menu.

Pravidla:
- Ikona hamburgeru (tři čárky) vpravo nebo vlevo nahoře
- Celoobrazovkový nebo vysouvací panel
- Tlačítko CTA viditelné i bez otevření menu (sticky hlavička)
- Vyhledávání dostupné z mobilního menu
- Vzor akordeonu pro vnořené položky

### Spodní lišta se záložkami

Nejlepší pro: webové aplikace, PWA, produkty primárně pro mobil.

```
┌──────────────────────────────────────┐
│                                      │
│         [Obsah stránky]              │
│                                      │
├──────────────────────────────────────┤
│  Domů   Hledat   Vytvořit   Profil   │
│   🏠       🔍        ➕       👤    │
└──────────────────────────────────────┘
```

Pravidla:
- Max. 3–5 položek
- Ikony + popisky (ne jen ikony)
- Aktivní stav jasně vyznačený
- Nejdůležitější akce uprostřed

---

## Antivzory

### Čemu se vyhnout

- **Příliš mnoho položek v hlavičce** (8+): způsobuje rozhodovací paralýzu, na menších obrazovkách je navigace nečitelná
- **Rozbalovací inception**: rozbalovací nabídky uvnitř rozbalovacích nabídek uvnitř rozbalovacích nabídek
- **Záhadné ikony**: ikony bez popisků — uživatelé nevědí, co znamenají
- **Skrytá primární navigace**: zahrabání důležitých stránek do hamburger menu na desktopu
- **Nekonzistentní navigace mezi stránkami**: navigace má být na celém webu stejná (kromě aplikace vs. marketingu)
- **Nezohlednění mobilu**: desktopová navigace, která na mobilu nefunguje
- **Patička jako skládka mapy webu**: 50+ odkazů v patičce bez uspořádání
- **Drobečková navigace neodpovídající URL**: drobečky říkají „Produkty > Widget“, ale URL je `/shop/widget-pro`
- **Cookie lišta, která překrývá navigaci**: na mobilu nesmí lišta zakrýt menu ani CTA; uživatel musí mít možnost volbu udělat nebo lištu zavřít bez hledání

### Časté opravy

| Problém | Oprava |
|---------|-----|
| Příliš mnoho položek navigace | Seskup je do rozbalovacích nabídek nebo mega menu |
| Uživatelé nemohou najít stránky | Přidej vyhledávání, zlepši popisky |
| Vysoká míra okamžitého opuštění z navigace | Zjednoduš volby, použij jasnější popisky |
| SEO stránky nejsou prolinkované | Přidej je do patičky nebo sekcí zdrojů |
| Mobilní navigace je rozbitá | Testuj na skutečných zařízeních, použij vzor hamburgeru |

---

## Navigace pro SEO

Interní odkazy v navigaci předávají PageRank. Využívej to strategicky:

- **Odkazy v hlavičce jsou nejsilnější** — dej sem nejdůležitější stránky
- **Odkazy v patičce předávají méně hodnoty**, ale pořád mají význam — dobré pro srovnávací stránky a stránky lokalit
- **Odkazy v postranním panelu** pomáhají autoritě na úrovni sekce — dobré pro kategorie blogu a sekce dokumentace
- **Drobečková navigace** dává vyhledávačům strukturální signály — implementuj ji se schema markupem
- **Nepoužívej navigaci jen v JavaScriptu** — vyhledávače (Google i Seznam) potřebují procházitelné HTML odkazy
- **Používej popisný text odkazu** — „Analytické funkce“, ne jen „Funkce“
