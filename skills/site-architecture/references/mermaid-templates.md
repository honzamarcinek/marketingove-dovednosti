# Šablony diagramů Mermaid

Diagramy Mermaid připravené ke zkopírování pro vizuální mapy webu. Popisky uzlů a propojení si přizpůsob svému webu.

---

## Základní hierarchie

Jednoduchá hierarchie stránek shora dolů.

```mermaid
graph TD
    HOME["Homepage<br/>/"] --> FEAT["Funkce<br/>/features"]
    HOME --> PRICE["Ceník<br/>/pricing"]
    HOME --> BLOG["Blog<br/>/blog"]
    HOME --> ABOUT["O nás<br/>/about"]

    FEAT --> F1["Analytika<br/>/features/analytics"]
    FEAT --> F2["Automatizace<br/>/features/automation"]
    FEAT --> F3["Integrace<br/>/features/integrations"]

    BLOG --> B1["Článek: Průvodce SEO<br/>/blog/seo-guide"]
    BLOG --> B2["Článek: Tipy na CRO<br/>/blog/cro-tips"]
```

---

## Hierarchie s navigačními zónami

Pomocí subgrafů ukazuje, které stránky se zobrazují ve které navigační oblasti.

```mermaid
graph TD
    subgraph "Navigace v hlavičce"
        HOME["Homepage"]
        FEAT["Funkce"]
        PRICE["Ceník"]
        BLOG["Blog"]
        CTA["Začít ★"]
    end

    subgraph "Stránky funkcí"
        F1["Analytika"]
        F2["Automatizace"]
        F3["Integrace"]
    end

    subgraph "Navigace v patičce"
        ABOUT["O nás"]
        CAREERS["Kariéra"]
        CONTACT["Kontakt"]
        PRIVACY["Ochrana osobních údajů"]
        TERMS["Obchodní podmínky"]
    end

    HOME --> FEAT
    HOME --> PRICE
    HOME --> BLOG
    FEAT --> F1
    FEAT --> F2
    FEAT --> F3
    HOME --> ABOUT
    ABOUT --> CAREERS
    HOME --> CONTACT
```

---

## Hierarchie s popisky URL

Každý uzel zobrazuje název stránky a cestu URL.

```mermaid
graph TD
    HOME["Homepage<br/><small>/</small>"] --> PROD["Produkt<br/><small>/product</small>"]
    HOME --> PRICE["Ceník<br/><small>/pricing</small>"]
    HOME --> BLOG["Blog<br/><small>/blog</small>"]
    HOME --> DOCS["Dokumentace<br/><small>/docs</small>"]
    HOME --> ABOUT["O nás<br/><small>/about</small>"]

    PROD --> P1["Analytika<br/><small>/product/analytics</small>"]
    PROD --> P2["Reporty<br/><small>/product/reports</small>"]

    DOCS --> D1["Začínáme<br/><small>/docs/getting-started</small>"]
    DOCS --> D2["API reference<br/><small>/docs/api</small>"]
```

---

## Obsahový model hub-and-spoke

Ukazuje hubovou stránku propojenou se spoke články, které na sebe navzájem odkazují.

```mermaid
graph TD
    HUB["Průvodce SEO<br/>(hubová stránka)"]

    HUB --> S1["Analýza klíčových slov"]
    HUB --> S2["On-page SEO"]
    HUB --> S3["Technické SEO"]
    HUB --> S4["Link building"]

    S1 -.-> S2
    S2 -.-> S3
    S3 -.-> S4

    style HUB fill:#f9f,stroke:#333,stroke-width:2px
```

Legenda:
- Plné čáry = primární odkazy hub–spoke
- Přerušované čáry = křížové odkazy mezi spoky

---

## Tok interního prolinkování

Ukazuje, jak na sebe odkazují různé sekce webu.

```mermaid
graph LR
    subgraph "Marketing"
        HOME["Homepage"]
        FEAT["Funkce"]
        PRICE["Ceník"]
    end

    subgraph "Obsah"
        BLOG["Blog"]
        GUIDE["Návody"]
        CASE["Případové studie"]
    end

    subgraph "Produkt"
        DOCS["Dokumentace"]
        API["API reference"]
        CHANGE["Changelog"]
    end

    BLOG --> FEAT
    BLOG --> CASE
    CASE --> FEAT
    CASE --> PRICE
    FEAT --> DOCS
    GUIDE --> BLOG
    GUIDE --> DOCS
    HOME --> FEAT
    HOME --> BLOG
    HOME --> CASE
```

---

## Před/po přestavbě

Porovnání současné a navrhované struktury webu vedle sebe.

```mermaid
graph TD
    subgraph "Před"
        B_HOME["Homepage"] --> B_P1["Stránka 1"]
        B_HOME --> B_P2["Stránka 2"]
        B_HOME --> B_P3["Stránka 3"]
        B_HOME --> B_P4["Stránka 4"]
        B_HOME --> B_P5["Stránka 5"]
        B_HOME --> B_P6["Stránka 6"]
        B_HOME --> B_P7["Stránka 7"]
        B_HOME --> B_P8["Stránka 8"]
    end

    subgraph "Po"
        A_HOME["Homepage"] --> A_S1["Funkce"]
        A_HOME --> A_S2["Zdroje"]
        A_HOME --> A_S3["Firma"]
        A_S1 --> A_P1["Funkce A"]
        A_S1 --> A_P2["Funkce B"]
        A_S2 --> A_P3["Blog"]
        A_S2 --> A_P4["Návody"]
        A_S3 --> A_P5["O nás"]
        A_S3 --> A_P6["Kontakt"]
    end
```

---

## Barevné značení

Pomocí stylů zvýrazni stav, prioritu nebo typ stránky.

```mermaid
graph TD
    HOME["Homepage"] --> FEAT["Funkce"]
    HOME --> PRICE["Ceník"]
    HOME --> BLOG["Blog"]
    HOME --> NEW["Nová sekce"]
    HOME --> REMOVE["Zastaralá stránka"]

    FEAT --> F1["Stávající funkce"]
    FEAT --> F2["Nová funkce"]

    style HOME fill:#4CAF50,color:#fff
    style PRICE fill:#4CAF50,color:#fff
    style FEAT fill:#4CAF50,color:#fff
    style BLOG fill:#4CAF50,color:#fff
    style F1 fill:#4CAF50,color:#fff
    style NEW fill:#2196F3,color:#fff
    style F2 fill:#2196F3,color:#fff
    style REMOVE fill:#f44336,color:#fff
```

Klíč barev:
- **Zelená** (`#4CAF50`): Stávající stránky (beze změn)
- **Modrá** (`#2196F3`): Nové stránky k vytvoření
- **Červená** (`#f44336`): Stránky k odstranění nebo přesměrování
- **Žlutá** (`#FFC107`): Stránky k přestavbě nebo přesunu
- **Fialová** (`#9C27B0`): Stránky s vysokou prioritou / CTA
