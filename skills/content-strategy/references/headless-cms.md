# Průvodce headless CMS

Reference pro výběr, modelování a implementaci headless CMS pro marketingový obsah.

## Obsah
- [Kdy použít tuto referenci](#kdy-použít-tuto-referenci)
- [Headless vs. tradiční CMS](#headless-vs-tradiční-cms)
- [Modelování obsahu pro marketing](#modelování-obsahu-pro-marketing)
- [Redakční workflow](#redakční-workflow)
- [Srovnání platforem](#srovnání-platforem)
- [Napojení na marketingové skilly](#napojení-na-marketingové-skilly)
- [Implementační checklist](#implementační-checklist)
- [Relevantní integrační průvodci](#relevantní-integrační-průvodci)
## Kdy použít tuto referenci

Použij ji při výběru CMS pro nový projekt, návrhu obsahových modelů pro marketingové weby, nastavování redakčních workflow nebo napojování obsahu z CMS na programové stránky.

---

## Headless vs. tradiční CMS

Headless CMS odděluje správu obsahu od prezentace. Obsah je uložený ve strukturovaném backendu a doručuje se přes API do libovolného frontendu.

### Kdy headless dává smysl

- Stejný obsah využívá víc frontendů (web, mobil, e-mail)
- Vývojáři chtějí plnou kontrolu nad frontendovým stackem
- Obsah je potřeba znovu používat napříč kanály
- Stavíš na moderním frameworku (Next.js, Remix, Astro)
- Marketing potřebuje strukturované, znovupoužitelné obsahové bloky

### Kdy funguje lépe tradiční CMS

- Malý tým bez vlastních vývojářů
- Jednoduchý blog nebo prezentační web
- WYSIWYG editace je nutná podmínka
- Napjatý rozpočet a WordPress/Webflow na to stačí

### Rozhodovací checklist

| Faktor | Headless | Tradiční |
|--------|----------|-------------|
| Doručování do více kanálů | Ano | Omezeně |
| Kontrola vývojářů | Plná | Omezená |
| Editace netechnickými lidmi | Vyžaduje nastavení | Vestavěná |
| Čas do spuštění | Delší | Kratší |
| Opakované použití obsahu | Nativní | Ruční |
| Flexibilita hostingu | Jakýkoli frontend | Závislá na platformě |

---

## Modelování obsahu pro marketing

### Základní principy

1. **Mysli v typech, ne ve stránkách.** „Landing page“ je typ obsahu s poli — ne HTML soubor. Díky tomu můžeš komponenty znovu používat napříč stránkami.
2. **Odděl obsah od prezentace.** Ukládej text titulku, ne nastylovaný titulek. Prezentace patří do frontendu.
3. **Navrhuj pro opakované použití.** Pokud se reference zákazníků objevují na 5 stránkách, vytvoř typ Testimonial a odkazuj na něj — neduplikuj.
4. **Drž modely ploché.** Hluboce vnořené struktury se špatně dotazují i udržují. Upřednostni reference před vnořováním.

### Běžné marketingové typy obsahu

| Typ | Klíčová pole | Poznámky |
|------|-----------|-------|
| **Landing page** | title, slug, hero, sections[], seo | Modulární sekce pro flexibilitu |
| **Článek na blogu** | title, slug, body, author, category, tags, publishedAt, seo | Tělo v rich textu nebo Portable Text |
| **Případová studie** | title, customer, challenge, solution, results, metrics[], logo | Odkaz na související produkty/funkce |
| **Reference zákazníka** | quote, author, role, company, avatar, rating | Odkazovaná z landing pages |
| **FAQ** | question, answer, category | Seskupit podle kategorie pro programové stránky |
| **Autor** | name, bio, avatar, social links | Odkazovaný z článků na blogu |
| **CTA blok** | heading, body, buttonText, buttonUrl, variant | Znovupoužitelný napříč stránkami |

### Checklist SEO polí

Každý typ obsahu na úrovni stránky potřebuje:

- `metaTitle` — 50–60 znaků
- `metaDescription` — 150–160 znaků
- `ogImage` — náhled pro sociální sítě 1200x630 px
- `slug` — segment cesty v URL (u češtiny bez diakritiky)
- `canonicalUrl` — volitelné přepsání
- `noIndex` — boolean pro vyřazení z vyhledávání
- `structuredData` — volitelné přepsání JSON-LD

V ČR: pokud web cílí na víc jazyků (typicky CZ + SK), počítej v modelu s lokalizovanými poli a hreflang už od začátku — dodatečné přidání jazyků bývá drahé.

---

## Redakční workflow

### Cyklus koncept → kontrola → publikace

1. **Koncept** — autor vytvoří nebo upraví obsah
2. **Kontrola** — editor zkontroluje přesnost, hlas značky, SEO
3. **Schválení** — odpovědná osoba dá souhlas
4. **Naplánování** — nastavení data/času publikace
5. **Publikace** — obsah jde živě přes API

### Preview API

Všechny hlavní headless CMS platformy podporují náhledy konceptů:

- **Sanity**: náhled v reálném čase pomocí `useLiveQuery` nebo nástroje Presentation
- **Contentful**: Preview API (`preview.contentful.com`) se samostatným přístupovým tokenem
- **Strapi**: systém Draft & Publish s parametrem dotazu `status=draft` (v5; nahrazuje `publicationState` z v4)

Ve frontendu nastav preview route (např. `/api/preview`), která ověří přístup a vykreslí obsah konceptu.

### Role a oprávnění

| Role | Může vytvářet | Může upravovat | Může publikovat | Může mazat |
|------|:----------:|:--------:|:-----------:|:----------:|
| Autor | Ano | Vlastní | Ne | Vlastní koncepty |
| Editor | Ano | Vše | Ano | Koncepty |
| Admin | Ano | Vše | Ano | Vše |

Přesné modely oprávnění se liší podle platformy. Sanity používá přístup podle rolí. Contentful má role na úrovni space. Strapi má granulární RBAC.

---

## Srovnání platforem

| Funkce | Sanity | Contentful | Strapi |
|---------|--------|------------|--------|
| Hosting | Cloud (spravovaný) | Cloud (spravovaný) | Self-hosted nebo Cloud |
| Dotazovací jazyk | GROQ | REST / GraphQL | REST / GraphQL |
| Bezplatný tarif | Štědrý | Omezený | Open source (zdarma) |
| Spolupráce v reálném čase | Ano (vestavěná) | Omezená | Ne |
| Nejlepší pro | Flexibilitu pro vývojáře | Enterprise s více jazyky | Nízký rozpočet / self-hosting |
| Modelování obsahu | Schema-as-code | Webové UI | Webové UI nebo kód |
| Práce s médii | Vestavěný DAM | Vestavěná | Přes pluginy |

### Sanity

**Silné stránky**: Dotazovací jazyk GROQ je výkonný a flexibilní. Schéma definované v kódu (pod verzovací kontrolou). Kolaborativní editace v reálném čase. Portable Text pro bohatý obsah. Štědrý bezplatný tarif.

**Na co myslet**: Strmější křivka učení pro nevývojáře. Přizpůsobení Studia vyžaduje znalost Reactu. Vendor lock-in u dotazů v GROQ.

**Vhodnost pro marketing**: Nejlepší, když vývojáři a marketéři úzce spolupracují. Silné pro weby s velkým množstvím obsahu a složitými modely.

### Contentful

**Silné stránky**: Vyzrálá enterprise platforma. Výborná podpora více jazykových mutací. Silný ekosystém integrací. Skládaný obsah se Studiem. Dobře zdokumentovaná API.

**Na co myslet**: Cena roste s počtem typů obsahu a jazykových mutací. Dvě samostatná API (Delivery a Management). Limity požadavků můžou být v nižších tarifech těsné.

**Vhodnost pro marketing**: Nejlepší pro enterprise s obsahem pro více trhů. Dobré, když potřebuješ spolehlivost zavedeného dodavatele.

### Strapi

**Silné stránky**: Open source, možnost self-hostingu. Plná kontrola nad daty. Žádné ceny za uživatele. Přizpůsobitelný administrační panel. Ekosystém pluginů. Výchozí REST, GraphQL přes plugin.

**Na co myslet**: Self-hosting znamená, že infrastrukturu řešíš sám. Menší ekosystém než Sanity/Contentful. Migrace z V4 na V5 může být náročná.

**Vhodnost pro marketing**: Nejlepší pro týmy s DevOps kapacitou, které chtějí plnou kontrolu a žádný vendor lock-in. Dobré pro projekty s omezeným rozpočtem. Self-hosting v EU také zjednodušuje otázky GDPR a umístění dat.

### Další, které stojí za to znát

- **Hygraph** — nativně GraphQL, silný ve federaci a obsahu z více zdrojů
- **Keystatic** — postavený na Gitu, dobrý pro hybridní workflow vývojářů a obsahu
- **Payload** — TypeScript-first, self-hosted, konfigurovaný kódem podobně jako Sanity
- **Builder.io** — vizuální editor s headless backendem, dobrý pro netechnické marketéry
- **Prismic** — modelování obsahu pomocí slices, silná integrace s Next.js

---

## Napojení na marketingové skilly

### Programmatic SEO

Použij CMS jako zdroj dat pro programové stránky. Strukturovaná data (FAQ, srovnání, stránky měst) ukládej jako typy obsahu a stránky generuj z dotazů. Viz skill **programmatic-seo**.

### Copywriting

Obsahové modely v CMS vynucují konzistentní strukturu. Definuj pole, která odpovídají tvým copywritingovým rámcům (titulek, podtitulek, sociální důkaz, CTA). Viz skill **copywriting**.

### Architektura webu

Struktura URL, hierarchie navigace i interní prolinkování závisí na tom, jak je obsah v CMS organizovaný. Obsahový model a architekturu webu plánuj společně. Viz skill **site-architecture**.

### E-mailové sekvence

Natahuj obsah z CMS do e-mailových šablon kvůli konzistentnímu sdělení na webu i v e-mailu. Případové studie, reference a články můžou plnit nurturingové e-mailové sekvence. Viz skill **emails**.

---

## Implementační checklist

- [ ] Definuj typy obsahu podle typů stránek a znovupoužitelných bloků
- [ ] Přidej SEO pole ke každému typu obsahu na úrovni stránky
- [ ] Nastav ve frontendu režim náhledu/konceptu
- [ ] Nakonfiguruj role a oprávnění pro tým
- [ ] Před stavbou frontendu vytvoř ukázkový obsah pro každý typ
- [ ] Nastav webhookové notifikace o změnách obsahu (spouštěče rebuildu)
- [ ] Zdokumentuj obsahová pravidla pro editory (popisy polí, limity znaků)
- [ ] Otestuj výkon doručování obsahu (CDN, cache, ISR)
- [ ] Naplánuj strategii migrace, pokud přecházíš ze stávajícího CMS

---

## Relevantní integrační průvodci

- [Sanity](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/sanity.md) — dotazy GROQ, mutace, CLI
- [Contentful](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/contentful.md) — Delivery/Management API, publikování
- [Strapi](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/strapi.md) — REST CRUD, filtry, document API
