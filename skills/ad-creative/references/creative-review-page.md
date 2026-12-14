# Stránka pro review kreativy

Sdílitelná samostatná webová stránka, která klientovi nebo stakeholderovi předkládá vygenerované reklamní koncepty k **posouzení a výběru** — vizuální upgrade `INDEX.md`. Zatímco markdownové výstupy jsou stavěné pro toho, kdo kampaně obsluhuje, stránka pro review je stavěná pro člověka, který schvaluje rozpočet: každý koncept ukazuje jako mockup ve feedu platformy, karusely rozkládá do popsaného storyboardu snímek po snímku, umožňuje přepínat varianty copy a přiznává, co je ukotveno ve skutečných podkladech.

Šablona je v [assets/creative-review-template.html](../assets/creative-review-template.html). Je to jeden soubor — inline CSS a JS, bez buildu, bez závislostí, bez sítě. Otevři ji lokálně, hostuj na jakémkoli statickém hostingu (Vercel/Netlify/GitHub Pages) nebo rovnou předej soubor `.html`.

## Kdy ji vytvořit

- **Předložení dávky ke schválení** — po generování v režimu 1 nebo 3 zabal nejlepší koncepty do stránky pro review místo `INDEX.md` (nebo vedle něj). Výběr 5 z 50 je *vizuální* rozhodnutí; klient by kvůli němu neměl muset číst markdown.
- **Pitch whitelistu / co-brandového partnerství** — formát, pro který byl zdrojový vzor postaven: ukaž partnerovi přesně, jak reklama vypadá pod každým účtem, a rozepiš mechaniku spuštění.
- **Měsíční review várky** (režim 4) — vyrenderuj koncepty z várky, aby rozhodnutí o stavu účtu i výběr proběhly z jednoho odkazu.

Nedělej ji kvůli úpravě jednoho titulku nebo rychlé interní kontrole pocitem — markdownový výstup je rychlejší. Sáhni po stránce pro review, když vybírat musí člověk, který nejsi ty.

## Jak je postavená

Šablona se celá renderuje z JSON bloku blízko začátku souboru — `<script type="application/json" id="review-data">`. Naplň ho vygenerovanými koncepty a vše ostatní se vyrenderuje samo — záložky, náhledy, storyboard, panel s copy. Renderovací kód pod datovým blokem neupravuješ. Anotovaný model níže je kvůli čitelnosti ukázaný s komentáři `//`; **samotný soubor je striktní JSON** — žádné komentáře, žádné koncové čárky (viz „Bezpečné plnění dat“).

### Datový model

```jsonc
{
  project: {
    brand: "Truvani",              // povinné
    agency: "Light Labs",          // volitelné — přidá řádek co-brandingu + výchozí záložní účet (štítek/iniciály partnera)
    date: "2026-07-12",            // volitelné
    note: "kontext na jeden řádek" // volitelné
  },
  platforms: ["instagram", "facebook"],   // nabízené náhledy; první je výchozí. Podporované: instagram, facebook
  concepts: [                              // každý koncept je jeden strategický ÚHEL (viz SKILL.md „Definuj úhly“)
    {
      name: "Důkaz o těžkých kovech",      // povinné — název úhlu
      tagline: "Lifestyle záběr, pak výsledky z laboratoře",   // jeden řádek, čím je koncept odlišný
      handles: [                            // volitelné. 1 položka = běžný příspěvek; 2 = přepínač whitelist účtu
        { name: "truvani", partner: "Placené partnerství s lightlabs", initials: "TV" },
        { name: "Light Labs", partner: "Placené partnerství s truvani", initials: "LL" }
      ],
      frames: [                             // 1 snímek = jedna reklama; více = storyboard karuselu
        {
          label: "Hook",                    // úkol snímku v narativním oblouku
          prompt: "Hlavní záběr sáčku s produktem na jemně růžové, zlatá krajková vrstva",  // popis obrázku (zobrazí se jako placeholder, pokud obrázek chybí)
          image: "images/heavy-metal-01.png",   // volitelné — lokální cesta/file URL nebo data URI; u čistě textových konceptů vynech
          headline: "Konečně rostlinný protein, který nezávislá laboratoř testuje na těžké kovy.",  // volitelný overlay pro jednotlivý snímek
          headlineTheme: "dark"             // volitelné: "dark" (výchozí, bílý text) nebo "light" (tmavý text na světlém obrazu)
        }
        // … jeden objekt na snímek
      ],
      headlines: [                          // varianty k výběru; zvolená se v náhledu překryje přes snímek 1
        "Konečně rostlinný protein, který nezávislá laboratoř testuje na těžké kovy.",
        "Nechali jsme náš protein otestovat na těžké kovy. Tohle zjistila nezávislá laboratoř.",
        "Většina proteinů se na těžké kovy nikdy netestuje. Ten náš ano."
      ],
      primaryText: "Popisek / hlavní text.",
      likes: "6,240",                       // volitelné — počet lajků na Instagramu; když chybí, počet se nezobrazí
      destination: { url: "shop.truvani.com", cta: "Nakoupit", offer: "Startovací sada proteinu se slevou 72 %" },
      rollout: {                            // volitelné — mechanika, jak to poběží (whitelist, plán spuštění)
        title: "Jak běží whitelist",
        steps: ["krok 1", "krok 2", "…"]
      },
      grounding: "Co je v tomto konceptu skutečné — povinné přiznání. Viz níže."
    }
    // … ideální jsou 2–4 koncepty; víc a záložky přestanou být rozhodnutím
  ]
}
```

### Storyboard snímků = narativní oblouk karuselu

`frames` konceptu jsou jeho storyboard. Každý snímek označ podle *úkolu, který plní*, ne podle obsahu — `Hook`, `Problém`, `Výsledky`, `Výzva`. Je to stejné uvažování v narativních obloucích jako u frameworků pro karusely: koncept postavený na důkazu je doslova Hook → Problém → Mechanismus → Výsledky → Kontext → Výzva. Pět znovupoužitelných oblouků karuselu (Value-Stack, Problem-Proof, Hack List, Rant Callout, Demo Walkthrough) najdeš v `carousel-frameworks.md` ve skillu **social**; než začneš psát snímky, vyber oblouk, který sedí k úhlu.

### Obrázky vs. placeholdery

Každý snímek se vyrenderuje jedním ze dvou způsobů:
- **`image` je zadaný** — snímek vyplní skutečná kreativa (ze složky `images/` z režimu 3 nebo data URI).
- **`image` chybí** — stylizovaný placeholder ukáže `label` + `prompt` snímku. To je zamýšlený stav pro koncepty, které mají copy + prompt pro obrázek, ale ještě nejsou vyrenderované do obrázku — stránka pro review je užitečná *ještě předtím*, než obrázky existují, a zůstává užitečná, jak se doplňují.

Vzdálené URL obrázků a URL relativní k protokolu jsou blokované, včetně zápisů URL, které prohlížeč normalizuje. Autorizované kreativní podklady stáhni do lokální složky `images/` a při hostování nebo sdílení drž cesty relativní; hostované relativní podklady se stále načítají z daného hostingu. Toto omezení platí pro dodané zdroje obrázků, není to sandbox pro libovolné úpravy HTML ani záruka ohledně hostingového serveru.

Stránky pro review klidně posílej s placeholdery; koncept sdělí. Obrázky vyměň, jak se budou generovat.

## Ukotvení — blok s přiznáním je povinný

Každý koncept musí nést řádek `grounding` a ten musí být pravdivý. Je to stejné pravidlo jako u korpusu ukotvených vstupů, jen vystavené klientovi: uveď přesně, co je skutečné (který laboratorní panel, která recenze, která produktová fotografie), a tím, co neuvedeš, i co je ilustrativní. Vzorem je řádek ze zdrojového vzoru — *„Výsledky jsou skutečný panel Light Labs pro Truvani (Vanilla, testováno 13. 11. 2025). Obrazový materiál je vlastní produktová a lifestyle fotografie Truvani.“*

Nikdy nevydávej vymyšlené statistiky, smyšlené výsledky testů ani fotky z fotobanky za vlastní materiál značky. Pokud důkaz konceptu ještě není skutečný, řádek ukotvení to řekne („Zobrazené výsledky jsou ilustrativní, dokud nebude hotový laboratorní panel“) — stránka pro review, která pere fikci na fakta, je horší než žádná.

## Bezpečné plnění dat

`DATA` žijí v bloku `<script type="application/json" id="review-data">` — jsou to inertní data (parsovaná přes `JSON.parse`), ne spustitelný kód, takže hodnota se nikdy nemůže spustit jako skript. Při psaní platí dvě pravidla:

- **Jen validní JSON** — klíče a řetězce v dvojitých uvozovkách, žádné komentáře, žádné koncové čárky. (Pokud je JSON poškozený, stránka zobrazí jasný chybový banner, takže překlep selže nahlas, ne potichu.)
- **V každé textové hodnotě escapuj `<` jako `<`.** Hodnota, která by doslova obsahovala `</script>`, by jinak datový blok předčasně uzavřela. Protože JSON píšou agenti, aplikuj toto escapování mechanicky na všechny řetězcové hodnoty. Všechny hodnoty se při renderu znovu HTML-escapují, takže jde o obranu do hloubky, ale rozhodující je escapování na úrovni zdroje — udělej ho. České uvozovky „ “ uvnitř hodnot jsou v JSON v pořádku; rovné `"` musíš escapovat jako `\"`.

## Výroba a předání

1. Zkopíruj `assets/creative-review-template.html` do výstupní složky dávky jako `review.html` (např. `outputs/YYYY-MM-DD/review.html`).
2. Nahraď objekt `DATA` skutečným projektem — koncepty, snímky, copy, ukotvení. Doplň cesty `image` pro všechny snímky, které jsi vyrenderoval (drž je relativní k html souboru, aby složka zůstala přenositelná).
3. Ověř, že se vyrenderuje: otevři ji v prohlížeči, proklikej všechny záložky konceptů, oba přepínače platformy i účtu a každý snímek ve storyboardu.
4. Předej: předej složku (html + `images/`), nebo ji hostuj. Pro odkaz klientovi poslouží `vercel deploy` nebo jakýkoli statický hosting — je to jedna stránka s lokálními podklady.

Stránku pro review drž vedle markdownových výstupů, ne místo nich: `INDEX.md` a soubory jednotlivých konceptů zůstávají záznamem pro obsluhu a auditní stopou ukotvení; `review.html` je schvalovací vrstva postavená nad nimi.

## Časté chyby

- **Příliš mnoho konceptů** — 2–4 záložky jsou rozhodnutí; 10 je menu, které nikdo nedočte. Před prezentací vybírej.
- **Neoznačené snímky nebo snímky označené podle obsahu** — označuj podle narativního úkolu (`Důkaz`), ne podle toho, co je na obrázku (`Screenshot tabulky`).
- **Chybějící nebo nepoctivé ukotvení** — každý koncept přiznává, co je skutečné; ilustrativní důkaz je označen jako ilustrativní.
- **Úpravy renderovacího kódu** — vše je řízené daty; když se něco nezobrazí, jde o pole v `DATA`, ne o JS.
- **Absolutní cesty k obrázkům** — cesty k obrázkům drž relativní, aby šlo výstupní složku zazipovat, přesunout nebo hostovat beze změn.
