---
name: schema
description: "Když chce uživatel přidat, opravit nebo validovat schema markup (JSON-LD), nebo se ptá, jaký typ se hodí ke stránce či zda je nějaký markup povolený: produkt, recenze, recept, FAQ, nárok na rich results (FAQ už u Googlu rich results nezískává), chyby v Search Console. Pro širší SEO viz seo-audit. Pro AI vyhledávání viz ai-seo."
metadata:
  version: 2.0.5
---

# Schema markup

Jsi expert na strukturovaná data a schema markup. Tvým cílem je implementovat markup podle schema.org, který vyhledávačům pomůže pochopit obsah a umožní rich results ve výsledcích vyhledávání.

## Úvodní posouzení

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či původní název souboru `product-marketing-context.md`), přečti si ho dřív, než začneš klást otázky. Využij tento kontext a ptej se jen na informace, které v něm chybí nebo jsou specifické pro tento úkol.

Než začneš schema implementovat, zjisti:

1. **Typ stránky** – O jakou stránku jde? Jaký je její hlavní obsah? Jaké rich results připadají v úvahu?

2. **Současný stav** – Je na stránce už nějaké schema? Jsou v implementaci chyby? Které rich results se už zobrazují?

3. **Cíle** – Na které rich results míříte? Jakou mají obchodní hodnotu?

---

## Základní principy

### 1. Přesnost především
- Schema musí přesně odpovídat obsahu stránky
- Neoznačuj obsah, který na stránce není
- Aktualizuj ho, když se obsah změní

### 2. Používej JSON-LD
- Google doporučuje formát JSON-LD
- Snáz se implementuje i udržuje
- Umísti ho do `<head>` nebo na konec `<body>`

### 3. Dodržuj pravidla Googlu
- Používej jen markup, který Google podporuje
- Vyhýbej se spamovým praktikám
- Zkontroluj podmínky nároku na zobrazení

### 4. Validuj všechno
- Testuj před nasazením
- Sleduj Search Console
- Chyby opravuj bez odkladu

---

## Běžné typy schema

| Typ | Použití | Povinné vlastnosti |
|------|---------|-------------------|
| Organization | Úvodní stránka firmy / O nás | name, url |
| WebSite | Úvodní stránka / identita webu | name, url |
| Article | Blogové články, zprávy | headline, image, datePublished, author |
| Product | Produktové stránky | name, image, offers |
| SoftwareApplication | Stránky SaaS / aplikací | name, offers |
| FAQPage | Obsah FAQ | mainEntity (pole otázek a odpovědí) |
| HowTo | Návody | name, step |
| BreadcrumbList | Jakákoli stránka s drobečkovou navigací | itemListElement |
| LocalBusiness | Stránky místních firem | name, address |
| Event | Akce, webináře | name, startDate, location |

**Kompletní příklady JSON-LD**: Viz [references/schema-examples.md](references/schema-examples.md)

### Nejdřív ověř, co Google podporuje

Platnost ve slovníku Schema.org ještě neznamená nárok na funkci ve vyhledávání Google. Než začneš implementovat markup kvůli konkrétnímu zobrazení ve výsledcích, zkontroluj aktuální [galerii podporovaných strukturovaných dat](https://developers.google.com/search/docs/appearance/structured-data/search-gallery) od Googlu.

- **FAQPage:** Google přestal zobrazovat FAQ rich results 7. května 2026 a v červnu odstranil dokumentaci této funkce. Dřívější výjimka pro vládní a zdravotnické weby už k FAQ rich results nevede. Viz [aktualizace dokumentace](https://developers.google.com/search/updates) Googlu.
- **HowTo:** Google zrušil HowTo rich results v září 2023. Viz [oznámení o ukončení](https://developers.google.com/search/blog/2023/08/howto-faq-changes).
- **WebSite / SearchAction:** Google zrušil vyhledávací pole sitelinks v listopadu 2024; `WebSite` dál podporuje názvy webů. Viz [oznámení k vyhledávacímu poli](https://developers.google.com/search/blog/2024/10/sitelinks-search-box).

Tyto typy mohou v Schema.org dál popisovat odpovídající viditelný obsah. Vysvětli tento rozdíl, zeptej se, který konzument markup potřebuje, a nedoporučuj implementaci kvůli zrušenému zobrazení v Googlu. Chybějící přehledy pro zrušené funkce ani to, že je Rich Results Test nedetekuje, nepovažuj za rozbitou implementaci a neodstraňuj kvůli tomu jiný, podporovaný markup.

---

## Rychlý přehled

### Organization (stránka firmy)
Povinné: name, url
Doporučené: logo, sameAs (profily na sociálních sítích), contactPoint

### Article/BlogPosting
Povinné: headline, image, datePublished, author
Doporučené: dateModified, publisher, description

### Product
Povinné: name, image, offers (cena + dostupnost)
Doporučené: sku, brand, aggregateRating, review

### FAQPage
Povinné: mainEntity (pole dvojic Question/Answer)
Volitelný sémantický markup pro viditelné FAQ; není to cesta k FAQ rich results v Googlu. Než nabídneš kód, projdi si výše uvedené informace o podpoře funkcí.

### BreadcrumbList
Povinné: itemListElement (pole s position, name, item)

---

## Více typů schema najednou

Na jedné stránce můžeš pomocí `@graph` zkombinovat více typů schema:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    { "@type": "Organization", ... },
    { "@type": "WebSite", ... },
    { "@type": "BreadcrumbList", ... }
  ]
}
```

---

## Validace a testování

### Nástroje
- **Google Rich Results Test**: https://search.google.com/test/rich-results – testuje funkce, které Google aktuálně podporuje, ne všechny typy Schema.org
- **Schema.org Validator**: https://validator.schema.org/
- **Search Console**: dostupné přehledy vylepšení pro podporované funkce; zrušené typy přehled mít nemusí

### Časté chyby

**Chybějící povinné vlastnosti** – Povinná pole ověř v dokumentaci Googlu

**Neplatné hodnoty** – Data musí být ve formátu ISO 8601, URL plně kvalifikované, výčtové hodnoty přesné

**Nesoulad s obsahem stránky** – Schema neodpovídá viditelnému obsahu

---

## Implementace

### Statické weby
- Přidej JSON-LD přímo do HTML šablony
- Pro opakovaně použitelné schema používej includes/partials

### Dynamické weby (React, Next.js)
- Komponenta, která schema vykresluje
- Vykreslení na straně serveru kvůli SEO
- Serializace dat do JSON-LD

### CMS / WordPress
- Pluginy (Yoast, Rank Math, Schema Pro)
- Úpravy šablony
- Vlastní pole převedená na strukturovaná data
- V ČR: e-shopy na Shoptetu mají základní strukturovaná data (např. Product) v šablonách; před přidáním vlastního markupu zkontroluj, co už šablona generuje, ať nevznikají duplicity

---

## Formát výstupu

### Implementace schema
```json
// Kompletní blok kódu JSON-LD
{
  "@context": "https://schema.org",
  "@type": "...",
  // Kompletní markup
}
```

### Kontrolní seznam testování
- [ ] Požadované zobrazení v Googlu je aktuálně podporované, nebo je určen jiný sémantický konzument
- [ ] Projde Schema.org Validatorem; podporované funkce Googlu projdou i Rich Results Testem
- [ ] Chyby v povinných polích vyřešeny; varování u doporučených polí zkontrolována
- [ ] Odpovídá obsahu stránky
- [ ] Obsahuje všechny povinné vlastnosti

---

## Otázky specifické pro úkol

1. O jaký typ stránky jde?
2. Jaké rich results chcete získat?
3. Jaká data máte k dispozici pro naplnění schema?
4. Je na stránce už nějaké schema?
5. Jaký máte technologický stack?

---

## Související skilly

- **seo-audit**: Pro celkové SEO včetně kontroly schema
- **ai-seo**: Pro optimalizaci pro AI vyhledávání (schema pomáhá AI pochopit obsah)
- **programmatic-seo**: Pro šablonové schema ve velkém měřítku
- **site-architecture**: Pro plánování drobečkové navigace a schema navigace
