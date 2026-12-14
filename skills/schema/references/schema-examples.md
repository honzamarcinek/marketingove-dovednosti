# Příklady schema markupu

Kompletní příklady JSON-LD pro běžné typy schema.

## Obsah
- Organization
- WebSite (identita webu)
- Article / BlogPosting
- Product
- SoftwareApplication
- FAQPage
- HowTo
- BreadcrumbList
- LocalBusiness
- Event
- Více typů schema najednou
- Příklad implementace (Next.js)

## Organization

Pro úvodní stránku firmy/značky nebo stránku O nás.

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Example Company",
  "url": "https://example.com",
  "logo": "https://example.com/logo.png",
  "sameAs": [
    "https://twitter.com/example",
    "https://linkedin.com/company/example",
    "https://facebook.com/example"
  ],
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "+1-555-555-5555",
    "contactType": "customer service"
  }
}
```

---

## WebSite (identita webu)

Pro úvodní stránku / identitu webu. Google zrušil vyhledávací pole sitelinks v listopadu 2024; přidáním `SearchAction` ho neobnovíš. Užitečný markup `WebSite` si ponech kvůli názvům webů. Viz [oznámení k vyhledávacímu poli](https://developers.google.com/search/blog/2024/10/sitelinks-search-box).

```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "Example",
  "url": "https://example.com"
}
```

---

## Article / BlogPosting

Pro blogové články a zpravodajské články.

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Jak implementovat schema markup",
  "image": "https://example.com/image.jpg",
  "datePublished": "2024-01-15T08:00:00+00:00",
  "dateModified": "2024-01-20T10:00:00+00:00",
  "author": {
    "@type": "Person",
    "name": "Jana Nováková",
    "url": "https://example.com/authors/jane"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Example Company",
    "logo": {
      "@type": "ImageObject",
      "url": "https://example.com/logo.png"
    }
  },
  "description": "Kompletní průvodce implementací schema markupu...",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://example.com/schema-guide"
  }
}
```

---

## Product

Pro produktové stránky (e-commerce nebo SaaS).

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Premium Widget",
  "image": "https://example.com/widget.jpg",
  "description": "Náš nejprodávanější widget pro profesionály",
  "sku": "WIDGET-001",
  "brand": {
    "@type": "Brand",
    "name": "Example Co"
  },
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/products/widget",
    "priceCurrency": "USD",
    "price": "99.99",
    "availability": "https://schema.org/InStock",
    "priceValidUntil": "2024-12-31"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "127"
  }
}
```

V ČR: pro ceny v korunách použij `"priceCurrency": "CZK"`. V `price` vždy používej desetinnou tečku (např. `"2490.00"`), ne českou čárku.

---

## SoftwareApplication

Pro produktové stránky SaaS a landing pages aplikací.

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Example App",
  "applicationCategory": "BusinessApplication",
  "operatingSystem": "Web, iOS, Android",
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "USD"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.6",
    "ratingCount": "1250"
  }
}
```

---

## FAQPage

Pro viditelné často kladené otázky, když nějaký konzument potřebuje sémantiku Schema.org. FAQ rich results v Googlu byly v květnu 2026 zrušeny; tento příklad rozbalovací výsledky ve vyhledávání Google nezapne. Slovník ověřuj v Schema.org Validatoru; to, že Rich Results Test markup nedetekuje, nepovažuj za chybu. Viz [aktualizace dokumentace Googlu](https://developers.google.com/search/updates).

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Co je schema markup?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Schema markup je slovník strukturovaných dat, který vyhledávačům pomáhá pochopit váš obsah..."
      }
    },
    {
      "@type": "Question",
      "name": "Jak schema implementovat?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Doporučený postup je použít formát JSON-LD a vložit skript do hlavičky stránky..."
      }
    }
  ]
}
```

---

## HowTo

Pro instruktážní obsah a návody, když nějaký konzument potřebuje sémantiku Schema.org. Google zrušil HowTo rich results v září 2023; tento příklad toto zobrazení neobnoví. Viz [oznámení o ukončení](https://developers.google.com/search/blog/2023/08/howto-faq-changes).

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "Jak přidat schema markup na web",
  "description": "Návod krok za krokem k implementaci JSON-LD schema",
  "totalTime": "PT15M",
  "step": [
    {
      "@type": "HowToStep",
      "name": "Vyberte typ schema",
      "text": "Určete vhodný typ schema pro obsah vaší stránky...",
      "url": "https://example.com/guide#step1"
    },
    {
      "@type": "HowToStep",
      "name": "Napište JSON-LD",
      "text": "Vytvořte JSON-LD markup podle specifikace schema.org...",
      "url": "https://example.com/guide#step2"
    },
    {
      "@type": "HowToStep",
      "name": "Přidejte ho na stránku",
      "text": "Vložte tag script do hlavičky stránky...",
      "url": "https://example.com/guide#step3"
    }
  ]
}
```

---

## BreadcrumbList

Pro jakoukoli stránku s drobečkovou navigací.

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Domů",
      "item": "https://example.com"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Blog",
      "item": "https://example.com/blog"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Průvodce SEO",
      "item": "https://example.com/blog/seo-guide"
    }
  ]
}
```

---

## LocalBusiness

Pro stránky poboček místních firem.

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Example Coffee Shop",
  "image": "https://example.com/shop.jpg",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 Main Street",
    "addressLocality": "San Francisco",
    "addressRegion": "CA",
    "postalCode": "94102",
    "addressCountry": "US"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "37.7749",
    "longitude": "-122.4194"
  },
  "telephone": "+1-555-555-5555",
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "08:00",
      "closes": "18:00"
    }
  ],
  "priceRange": "$$"
}
```

V ČR: `addressCountry` je `"CZ"`, telefon zapisuj mezinárodně (`+420 …`) a hodnoty `dayOfWeek` nech anglicky (jde o výčet Schema.org). Údaje sjednoť s profilem firmy na Google, Firmy.cz a Mapy.com – konzistentní NAP (název, adresa, telefon) pomáhá lokálnímu SEO.

---

## Event

Pro stránky akcí, webinářů a konferencí.

```json
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "Výroční marketingová konference",
  "startDate": "2024-06-15T09:00:00-07:00",
  "endDate": "2024-06-15T17:00:00-07:00",
  "eventAttendanceMode": "https://schema.org/OnlineEventAttendanceMode",
  "eventStatus": "https://schema.org/EventScheduled",
  "location": {
    "@type": "VirtualLocation",
    "url": "https://example.com/conference"
  },
  "image": "https://example.com/conference.jpg",
  "description": "Přidejte se k nám na výroční marketingové konferenci...",
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/conference/tickets",
    "price": "199",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock",
    "validFrom": "2024-01-01"
  },
  "performer": {
    "@type": "Organization",
    "name": "Example Company"
  },
  "organizer": {
    "@type": "Organization",
    "name": "Example Company",
    "url": "https://example.com"
  }
}
```

---

## Více typů schema najednou

Více typů schema zkombinuješ pomocí @graph.

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://example.com/#organization",
      "name": "Example Company",
      "url": "https://example.com"
    },
    {
      "@type": "WebSite",
      "@id": "https://example.com/#website",
      "url": "https://example.com",
      "name": "Example",
      "publisher": {
        "@id": "https://example.com/#organization"
      }
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [...]
    }
  ]
}
```

---

## Příklad implementace (Next.js)

```jsx
export default function ProductPage({ product }) {
  const schema = {
    "@context": "https://schema.org",
    "@type": "Product",
    name: product.name,
    // ... další vlastnosti
  };

  return (
    <>
      <Head>
        <script
          type="application/ld+json"
          dangerouslySetInnerHTML={{ __html: JSON.stringify(schema).replace(/</g, '\\u003c') }}
        />
      </Head>
      {/* Obsah stránky */}
    </>
  );
}
```

Když se JSON-LD vkládá jako surové HTML, samotné escapování JSON nezabrání tomu, aby produktový řetězec obsahující uzavírací tag script element předčasně ukončil. Každé `<` v serializovaném JSON escapuj jako `<`, jako v příkladu výše; parsováním JSON se původní text produktu obnoví. Dělej to na hranici vkládání do HTML a ze zdrojových dat nemaž legitimní znaky. Viz [průvodce JSON-LD v Next.js](https://nextjs.org/docs/app/guides/json-ld).
