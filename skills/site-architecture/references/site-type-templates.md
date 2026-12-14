# Šablony podle typu webu

Kompletní šablony hierarchie stránek s ASCII stromy, mapami URL a doporučeními k navigaci pro běžné typy webů.

URL v šablonách jsou anglické vzory. Na českém webu je přelož do češtiny bez diakritiky (např. `/funkce`, `/cenik`, `/zakaznici`, `/kontakt`, `/obchodni-podminky`) a drž jeden jazyk v celé struktuře.

---

## Marketingový web SaaS

### Hierarchie stránek

```
Homepage (/)
├── Funkce (/features)
│   ├── Funkce A (/features/feature-a)
│   ├── Funkce B (/features/feature-b)
│   └── Funkce C (/features/feature-c)
├── Ceník (/pricing)
├── Zákazníci (/customers)
│   ├── Případová studie 1 (/customers/company-name)
│   └── Případová studie 2 (/customers/company-name-2)
├── Zdroje (/resources)
│   ├── Blog (/blog)
│   │   └── [Články] (/blog/post-slug)
│   ├── Šablony (/resources/templates)
│   │   └── [Šablona] (/resources/templates/template-slug)
│   └── Návody (/resources/guides)
│       └── [Návod] (/resources/guides/guide-slug)
├── Integrace (/integrations)
│   └── [Integrace] (/integrations/integration-name)
├── Dokumentace (/docs)
│   ├── Začínáme (/docs/getting-started)
│   ├── Návody (/docs/guides)
│   └── API reference (/docs/api)
├── O nás (/about)
│   ├── Kariéra (/about/careers)
│   └── Kontakt (/contact)
├── Srovnání (/compare)
│   └── [Konkurent] (/compare/competitor-name)
├── Ochrana osobních údajů (/privacy)
└── Obchodní podmínky (/terms)
```

### Mapa URL

| Stránka | URL | Umístění v navigaci | Priorita |
|------|-----|-------------|----------|
| Homepage | `/` | Hlavička (logo) | Kritická |
| Funkce | `/features` | Hlavička | Vysoká |
| Stránky funkcí | `/features/{slug}` | Rozbalovací nabídka v hlavičce | Střední |
| Ceník | `/pricing` | Hlavička | Kritická |
| Zákazníci | `/customers` | Hlavička | Střední |
| Případové studie | `/customers/{slug}` | Rozbalovací nabídka Zákazníci | Střední |
| Blog | `/blog` | Hlavička (Zdroje) | Vysoká |
| Články na blogu | `/blog/{slug}` | — | Střední |
| Integrace | `/integrations` | Hlavička | Střední |
| Dokumentace | `/docs` | Hlavička | Střední |
| Srovnání | `/compare/{slug}` | Patička | Vysoká (SEO) |
| O nás | `/about` | Patička | Nízká |
| CTA ceníku | `/pricing` | Hlavička (tlačítko CTA) | Kritická |

### Navigace

**Hlavička (6 položek + CTA)**: Funkce | Ceník | Zákazníci | Zdroje | Integrace | Dokumentace | [Začít]

**Sloupce patičky**:
- Produkt: Funkce, Ceník, Integrace, Changelog, Zabezpečení
- Zdroje: Blog, Šablony, Návody, Případové studie
- Firma: O nás, Kariéra, Kontakt, Pro média
- Právní: Ochrana osobních údajů, Obchodní podmínky, Zabezpečení, Nastavení cookies

---

## Obsahový web / blog

### Hierarchie stránek

```
Homepage (/)
├── Blog (/blog)
│   ├── [Kategorie: Téma A] (/blog/category/topic-a)
│   ├── [Kategorie: Téma B] (/blog/category/topic-b)
│   ├── [Kategorie: Téma C] (/blog/category/topic-c)
│   └── [Články] (/blog/post-slug)
├── Newsletter (/newsletter)
├── Zdroje (/resources)
│   ├── Návody (/resources/guides)
│   │   └── [Návod] (/resources/guides/guide-slug)
│   └── Nástroje (/resources/tools)
│       └── [Nástroj] (/resources/tools/tool-slug)
├── O nás (/about)
├── Kontakt (/contact)
├── Ochrana osobních údajů (/privacy)
└── Obchodní podmínky (/terms)
```

### Mapa URL

| Stránka | URL | Umístění v navigaci | Priorita |
|------|-----|-------------|----------|
| Homepage | `/` | Hlavička (logo) | Kritická |
| Přehled blogu | `/blog` | Hlavička | Vysoká |
| Kategorie | `/blog/category/{slug}` | Rozbalovací nabídka v hlavičce | Střední |
| Články | `/blog/{slug}` | — | Střední |
| Newsletter | `/newsletter` | Hlavička (CTA) | Vysoká |
| Návody | `/resources/guides` | Hlavička | Střední |
| O nás | `/about` | Hlavička | Nízká |

### Navigace

**Hlavička (4 položky + CTA)**: Blog | Zdroje | O nás | Kontakt | [Odebírat]

**Postranní panel** (na blogu): Kategorie, Oblíbené články, Přihlášení k newsletteru

---

## E-commerce

### Hierarchie stránek

```
Homepage (/)
├── Obchod (/shop)
│   ├── Kategorie A (/shop/category-a)
│   │   ├── Podkategorie (/shop/category-a/subcategory)
│   │   │   └── [Produkt] (/shop/category-a/subcategory/product-slug)
│   │   └── [Produkt] (/shop/category-a/product-slug)
│   ├── Kategorie B (/shop/category-b)
│   │   └── [Produkt] (/shop/category-b/product-slug)
│   └── Kategorie C (/shop/category-c)
│       └── [Produkt] (/shop/category-c/product-slug)
├── Kolekce (/collections)
│   └── [Kolekce] (/collections/collection-slug)
├── Výprodej (/sale)
├── Blog (/blog)
│   └── [Články] (/blog/post-slug)
├── O nás (/about)
│   └── Náš příběh (/about/our-story)
├── Pomoc (/help)
│   ├── Časté dotazy (/help/faq)
│   ├── Doprava (/help/shipping)
│   ├── Vrácení zboží (/help/returns)
│   └── Kontakt (/contact)
├── Košík (/cart)
├── Účet (/account)
├── Ochrana osobních údajů (/privacy)
└── Obchodní podmínky (/terms)
```

V ČR doplň do sekce Pomoc **reklamační řád** a **formulář pro odstoupení od smlouvy** (14denní lhůta u nákupu na dálku) a do Dopravy přehled výdejních míst/boxů a platebních metod. U stránky Výprodej dbej na správné označování slev (referenční cena = nejnižší cena za posledních 30 dní).

### Mapa URL

| Stránka | URL | Umístění v navigaci | Priorita |
|------|-----|-------------|----------|
| Homepage | `/` | Hlavička (logo) | Kritická |
| Obchod | `/shop` | Hlavička | Kritická |
| Kategorie | `/shop/{category}` | Mega menu v hlavičce | Vysoká |
| Produkty | `/shop/{category}/{product}` | — | Vysoká |
| Kolekce | `/collections/{slug}` | Hlavička | Střední |
| Výprodej | `/sale` | Hlavička (zvýrazněno) | Vysoká |
| Košík | `/cart` | Hlavička (ikona) | Kritická |
| Účet | `/account` | Hlavička (ikona) | Střední |

### Navigace

**Hlavička (5 položek + košík/účet)**: Obchod (mega menu) | Kolekce | Výprodej | Blog | Pomoc | [Ikona košíku] [Ikona účtu]

**Mega menu pod položkou Obchod**: sloupce kategorií s vybranými produkty/obrázky

---

## Web s dokumentací

### Hierarchie stránek

```
Úvod dokumentace (/docs)
├── Začínáme (/docs/getting-started)
│   ├── Instalace (/docs/getting-started/installation)
│   ├── Rychlý start (/docs/getting-started/quick-start)
│   └── Konfigurace (/docs/getting-started/configuration)
├── Návody (/docs/guides)
│   ├── Návod A (/docs/guides/guide-a)
│   ├── Návod B (/docs/guides/guide-b)
│   └── Návod C (/docs/guides/guide-c)
├── API reference (/docs/api)
│   ├── Autentizace (/docs/api/authentication)
│   ├── Endpointy (/docs/api/endpoints)
│   └── Webhooky (/docs/api/webhooks)
├── Příklady (/docs/examples)
│   └── [Příklad] (/docs/examples/example-slug)
├── Changelog (/docs/changelog)
└── Časté dotazy (/docs/faq)
```

### Mapa URL

| Stránka | URL | Umístění v navigaci | Priorita |
|------|-----|-------------|----------|
| Úvod dokumentace | `/docs` | Hlavička | Vysoká |
| Začínáme | `/docs/getting-started` | Postranní panel (nahoře) | Kritická |
| Návody | `/docs/guides` | Postranní panel | Vysoká |
| API reference | `/docs/api` | Postranní panel | Vysoká |
| Changelog | `/docs/changelog` | Postranní panel (dole) | Nízká |

### Navigace

**Hlavička**: Dokumentace | API | Blog | Komunita | GitHub | [Dashboard]

**Postranní panel** (trvalý, vlevo): Začínáme, Návody, API reference, Příklady, Changelog — s rozbalovacími podsekcemi

**Na stránce**: navigace Předchozí/Další dole na každé stránce dokumentace

---

## Hybrid SaaS + obsah

### Hierarchie stránek

```
Homepage (/)
├── Produkt (/product)
│   ├── Funkce A (/product/feature-a)
│   ├── Funkce B (/product/feature-b)
│   └── Funkce C (/product/feature-c)
├── Řešení (/solutions)
│   ├── Podle použití (/solutions/use-case-slug)
│   └── Podle odvětví (/solutions/industry-slug)
├── Ceník (/pricing)
├── Blog (/blog)
│   ├── [Kategorie] (/blog/category/slug)
│   └── [Články] (/blog/post-slug)
├── Zdroje (/resources)
│   ├── Návody (/resources/guides)
│   ├── Šablony (/resources/templates)
│   ├── Webináře (/resources/webinars)
│   └── Případové studie (/resources/case-studies)
├── Dokumentace (/docs)
│   ├── Začínáme (/docs/getting-started)
│   └── API (/docs/api)
├── Integrace (/integrations)
│   └── [Integrace] (/integrations/slug)
├── Srovnání (/compare)
│   └── [Konkurent] (/compare/competitor-slug)
├── O nás (/about)
│   ├── Kariéra (/about/careers)
│   └── Kontakt (/contact)
├── Ochrana osobních údajů (/privacy)
└── Obchodní podmínky (/terms)
```

### Navigace

**Hlavička (7 položek + CTA)**: Produkt | Řešení | Ceník | Zdroje | Blog | Dokumentace | Integrace | [Vyzkoušet zdarma]

Mega menu použij pro Produkt (seznam funkcí), Řešení (způsoby použití + odvětví) a Zdroje (blog, návody, šablony, webináře, případové studie).

---

## Malá firma / lokální podnik

### Hierarchie stránek

```
Homepage (/)
├── Služby (/services)
│   ├── Služba A (/services/service-a)
│   ├── Služba B (/services/service-b)
│   └── Služba C (/services/service-c)
├── O nás (/about)
├── Reference (/testimonials)
├── Blog (/blog)
│   └── [Články] (/blog/post-slug)
├── Kontakt (/contact)
├── Ochrana osobních údajů (/privacy)
└── Obchodní podmínky (/terms)
```

### Mapa URL

| Stránka | URL | Umístění v navigaci | Priorita |
|------|-----|-------------|----------|
| Homepage | `/` | Hlavička (logo) | Kritická |
| Služby | `/services` | Hlavička | Vysoká |
| Stránky služeb | `/services/{slug}` | Rozbalovací nabídka v hlavičce | Vysoká |
| O nás | `/about` | Hlavička | Střední |
| Reference | `/testimonials` | Hlavička | Střední |
| Blog | `/blog` | Hlavička | Střední |
| Kontakt | `/contact` | Hlavička (CTA) | Vysoká |

### Navigace

**Hlavička (5 položek + CTA)**: Služby | O nás | Reference | Blog | [Kontaktujte nás]

Drž to jednoduché. Weby malých firem mají být ploché (max. 1–2 úrovně). Každá stránka má být dosažitelná z hlavičky.

U lokálních podniků v ČR sjednoť název, adresu a telefon (NAP) na webu s profilem ve Firmy.cz (Seznam) a v Google Business Profile — kontaktní stránka je pro ně referenční bod. Pokud působíš ve více městech, zvaž samostatné stránky poboček (`/pobocky/brno`).
