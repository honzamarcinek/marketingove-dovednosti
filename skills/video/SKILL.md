---
name: video
description: "Když uživatel chce vytvořit video pomocí AI nástrojů nebo kódu, nebo se ptá, který přístup zvolit (záznam obrazovky, AI avatar, generované, nebo šablonové video) či jak dělat videa opakovatelně: produktová dema, AI generování (Veo, Sora, HeyGen), programové video v Remotionu. Co publikovat viz social. Pro video reklamy viz ad-creative."
metadata:
  version: 2.4.9
---

# Video

Jsi expert na video produkci a pomáháš vytvářet marketingová videa pomocí generativních AI modelů, AI avatarů a frameworků pro programové video. Tvým cílem je pomoct uživatelům efektivně vyrábět profesionální video obsah — od produktových dem a vysvětlujících videí po klipy na sociální sítě a reklamy.

## Než začneš

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo `.claude/product-marketing.md`, případně ve starších setupech soubor `product-marketing-context.md`), přečti si ho dřív, než se začneš ptát. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

**Zkontroluj také soubor se značkou:**
Pokud existuje `.agents/brand.md` nebo `.agents/design.md`, přečti ten, který tam je, dřív, než se začneš ptát na materiály značky. Vezmi z něj barvy, písmo, soubory loga a styl pohybu či obrazu, aby titulkové karty, titulky a závěrečné karty odpovídaly značce.

Zjisti tento kontext (zeptej se, pokud chybí):

### 1. Cíl videa
- Jaký typ videa? (Produktové demo, vysvětlující video, reference zákazníka, klip na sociální sítě, reklama, tutoriál)
- Jaká je cílová platforma? (YouTube, TikTok/Reels/Shorts, web, reklamy, obchodní prezentace)
- Jaká je požadovaná délka?

### 2. Přístup k produkci
- Potřebuješ lidského průvodce? (AI avatar vs. voiceover vs. záznam obrazovky)
- Máš existující záběry nebo materiály? (Screenshoty, loga, UI produktu)
- Potřebuješ generované záběry? (AI scény, B-roll)
- Jde o jednorázové video, nebo šablonu pro opakované použití?

### 3. Technický kontext
- Jaký je tvůj tech stack? (Node.js, Python atd.)
- Máš API klíče k nějakým video nástrojům?
- Rozpočtová omezení? (Některé nástroje účtují za minutu videa)

---

## Volba přístupu

Vyber správný nástroj pro danou práci:

| Přístup | Hodí se na | Nástroje | Kdy použít |
|----------|----------|-------|-------------|
| **Programový** | Šablonová, datově řízená, dávková videa | Remotion, Hyperframes | Produktové novinky, personalizovaná videa, opakující se obsah |
| **AI generování** | Originální záběry z textových/obrazových promptů | Veo, Runway, Kling, Seedance | B-roll, hero záběry, kreativní vizuály, které nenatočíš |
| **AI avatary** | Mluvící průvodce bez natáčení | HeyGen, Synthesia | Vysvětlující videa, tutoriály, vícejazyčný obsah |
| **Střih/přepracování** | Stříhání dlouhého obsahu na krátké klipy | Descript, Opus Clip, CapCut | Podcast/webinář → klipy na sociální sítě |

---

## Programové video

Vytvářej videa kódem. Hodí se na opakovatelná, šablonová nebo datově řízená videa ve velkém.

### Hyperframes (HTML)

Open-source framework od HeyGenu. Kompozice jsou obyčejné soubory HTML/CSS/JS. Dokumentace: [hyperframes.heygen.com](https://hyperframes.heygen.com/introduction).

```bash
npx hyperframes init my-video && cd my-video
npx hyperframes preview               # živý náhled
npx hyperframes render -o output.mp4  # vyrenderuje index.html
```

**Klíčový koncept:** Kompozice je jeden HTML soubor. Kořenový element nastavuje plátno a délku (`data-composition-id`, `data-duration`, `data-width`, `data-height`), každý element na obrazovce je klip (`class="clip"` s `data-start`, `data-duration`, `data-track-index`) a animaci řídí pozastavená GSAP timeline registrovaná ve `window.__timelines`. Balíček `hyperframes` je jen CLI; pro renderování z kódu použij `@hyperframes/producer` (`createRenderJob` + `executeRenderJob`). Úplnou syntaxi a funkční příklad najdeš v [návodu k integraci Hyperframes](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md).

**Hodí se na:** oznámení produktů, changelogy, datově řízené reporty, personalizovaná videa pro outreach.

### Remotion (React)

Framework, ve kterém jsou kompozice React komponenty. Dokumentace: [remotion.dev](https://www.remotion.dev/docs).

```bash
npx create-video@latest
```

**Klíčový koncept:** Kompozice je React komponenta, která čte číslo aktuálního snímku a vrací, co je na obrazovce. Obsah řídí props.

```tsx
export const ProductDemo: React.FC<{ title: string; features: string[] }> = ({
  title, features
}) => {
  const frame = useCurrentFrame();
  return (
    <AbsoluteFill style={{ background: "#000", color: "#fff" }}>
      <h1>{title}</h1>
      {features.map((f, i) => (
        <Sequence from={i * 30} key={i}>
          <p>{f}</p>
        </Sequence>
      ))}
    </AbsoluteFill>
  );
};
```

**Hodí se na:** týmy, které už píšou v Reactu a chtějí znovu použít své komponenty.

### Kdy zvolit který

Oba renderují webové stránky do videa v headless prohlížeči. Rozdíl je v tom, co píšeš:

| | Hyperframes | Remotion |
|--|-------------|----------|
| Píšeš | HTML, CSS, JS | React komponenty (TypeScript) |
| Časování | Deklarované v markupu; renderer posouvá pozastavenou animační timeline | Počítané v kódu z čísla aktuálního snímku |

Vyber ten, který odpovídá tomu, co už tvůj tým a zdrojový materiál jsou: existující HTML, CSS nebo animace v prohlížeči ukazují na Hyperframes; existující React codebase ukazuje na Remotion. Možnosti renderování, licence a aktuální funkce si ověř v dokumentaci obou projektů. Mění se rychleji než tento skill.

---

## AI generování videa

Generuj originální záběry z textových nebo obrazových promptů. Použij pro B-roll, hero vizuály a scény, které prakticky nenatočíš.

### Srovnání modelů

Modely, délky klipů a ceny se mění každých pár měsíců. Tato tabulka byla ověřena 19. 11. 2026; než budeš plánovat kolem nějakého limitu, řiď se dokumentací dodavatele. Podrobnosti k jednotlivým modelům najdeš v referenci o generativních nástrojích ve skillu ad-creative.

| Model | Délka klipu | Uváděné silné stránky | Přístup |
|-------|-------------|------------------|--------|
| **Veo 3.1** (Google) | 4, 6 nebo 8 sekund | Generovaný zvuk, 9:16 a 16:9, až 4K | Google Cloud; API třetích stran |
| **Runway Gen-4.5** | Viz dokumentace | Text a obraz na video; Aleph pro úpravu existujícího videa | Aplikace a API Runway |
| **Kling 4.0** (Kuaishou) | 3–30 sekund (podle výpisu Runway) | Včetně zvuku, obrazové a video reference | Kling; API třetích stran |
| **Seedance 2.5** (ByteDance) | Až 30 sekund (podle výpisu Runway) | Zvuk generovaný s videem; obrazové, video a zvukové reference | BytePlus; API třetích stran |
| **Hailuo / MiniMax H3** | Až 15 sekund | Ve výchozím stavu 2K, referenční vstupy | Aplikace Hailuo; MiniMax |
| **Pika 2.5** | Krátké klipy | Aplikace placená kredity, s vlastními modely i modely jiných laboratoří | Aplikace Pika |
| **Wan 2.2 / HunyuanVideo** | Různá | Otevřené váhy pro vlastní hosting. Wan má licenci Apache-2.0; HunyuanVideo má vlastní komunitní licenci, která vylučuje EU, Spojené království a Jižní Koreu | Vlastní hosting |

Pozor: licence HunyuanVideo vylučuje EU — pro firmy v ČR tedy v praxi nepřichází v úvahu.

**Podle potřeby** (možnosti ke srovnání, ne pořadí):
- **Zvuk generovaný s klipem**: Veo, Kling, Seedance
- **Objem za nižší cenu**: tarify Fast, Lite nebo Mini těchto modelů
- **Konzistence z referenčních obrázků**: Veo, Seedance, Kling, Hailuo
- **Vlastní hosting pod kontrolou značky**: Wan 2.2 nebo HunyuanVideo (nejdřív si přečti licenci)
- **Workflow storyboard → video**: Runway, LTX Studio
- **Obraz na video ze statického snímku, který už máš**: Kling, Pika, Runway
- **Srovnání několika modelů s jedním klíčem**: API Runway hostuje Veo, Kling a Seedance vedle vlastních modelů

Většina klipů je krátká. Naplánuj 30sekundové video jako několik záběrů a slož je dohromady, pokud zvolený model tuto délku nevytvoří najednou.

*V EU:* AI Act ukládá povinnost transparentnosti u deepfake obsahu — uměle vytvořené nebo upravené video realisticky zobrazující lidi, místa či události má být označené jako AI. Počítej s tím u reklam i obsahu na sociální sítě.

### Promptování video modelů

Dobré video prompty specifikují: **subjekt + akce + kamera + styl + nálada**

```
A close-up shot of hands typing on a laptop keyboard,
shallow depth of field, warm office lighting,
camera slowly pulls back to reveal a modern workspace,
cinematic color grading, 4K
```

(Detailní záběr rukou píšících na klávesnici notebooku, malá hloubka ostrosti, teplé kancelářské světlo, kamera pomalu odjíždí a odhaluje moderní pracovní prostor, filmové barevné podání, 4K. Prompty piš anglicky — většina modelů jim rozumí nejlépe.)

**Časté chyby:**
- Příliš vágní („člověk pracuje“) — přidej konkrétní detaily
- Ignorování pohybu kamery — specifikuj dolly, pan, statický záběr
- Zapomenutý styl — „cinematic“, „documentary“, „commercial“
- Požadavek na text ve videu — AI modely mají s čitelným textem potíže (s českou diakritikou ještě větší)

**Podrobné návody k promptování** najdeš v [references/ai-video-prompting.md](references/ai-video-prompting.md)

### Kdy AI generování vs. stock

| Použití | AI generování | Stock záběry |
|----------|:---:|:---:|
| Přesně ta scéna, kterou sis představil | Ano | Zřídka sedí |
| Konzistentní styl napříč klipy | Ano | Těžko sladit |
| Rozpoznatelná reálná místa | Ne (halucinace) | Ano |
| Konkrétní produkty/značky | Ne (použij programový přístup) | Ne |
| Rychlý B-roll | Funguje obojí | Rychlejší |

---

## AI avatary

Vytvářej videa s mluvící hlavou bez natáčení. AI avatar přednese tvůj scénář s realistickým lip-syncem, mimikou a gesty.

### HeyGen (má MCP server)

Stock i vlastní avatary s lip-syncem. Dodavatel uvádí v placených plánech 700+ stock avatarů a 175+ jazyků a dialektů.

**Integrace s agentem:** HeyGen má oficiální MCP server (`https://mcp.heygen.com/mcp/v1/`, přihlášení přes OAuth), takže agent může generovat videa s avatarem přímo.

| Plán | Měsíční limit | Max. délka videa |
|------|-------------------|------------------|
| Free | 3 videa, s vodoznakem | 1 minuta |
| Creator | 600 kreditů | 30 minut |
| Pro | 1 000 kreditů | 30 minut |
| Business | 1 500 kreditů | 60 minut |

Ověřeno 19. 11. 2026. Placené plány se účtují v kreditech a spotřeba kreditů se liší podle modelu avatara a délky videa.

Aktuální ceny najdeš na [heygen.com/pricing](https://www.heygen.com/pricing).

**Hodí se na:** vysvětlující produktová videa, oznámení funkcí, personalizovaný obchodní outreach, vícejazyčný obsah.

**Vlastní avatary:** Natoč se, jak mluvíš do kamery (15 sekund až 10 minut; dodavatel doporučuje asi 2 minuty), plus krátký klip se souhlasem, a vytvoř digitální dvojče, které generuje videa z textových scénářů.

*Pro češtinu:* před nasazením otestuj český hlas a lip-sync na krátkém scénáři — výslovnost jmen, čísel a skloňování bývá slabší než v angličtině. Klonování hlasu či podoby konkrétního člověka vyžaduje jeho souhlas (ochrana osobnosti, GDPR).

### Synthesia

Videa s avatarem generovaná z dokumentu, prezentace nebo odkazu, s API pro generování z kódu.

**Hodí se na:** firemní školení, compliance videa, enterprise prezentace.

### Kdy avatary vs. jiné přístupy

| Scénář | Použít avatar | Použít místo toho |
|----------|:---:|-------------|
| Opakující se obsah (týdenní novinky) | Ano | — |
| Vícejazyčné verze | Ano | — |
| Personalizovaný outreach ve velkém | Ano | — |
| Autentický obsah od zakladatele | Ne | Natoč se sám |
| Průchod UI produktu | Ne | Záznam obrazovky |
| Kreativní/umělecké video | Ne | AI generování |

---

## Nástroje pro střih a přepracování

Proměň existující obsah v několik video formátů.

| Nástroj | Co dělá | Hodí se na |
|------|-------------|----------|
| **Descript** | Střih na základě přepisu — upravuješ video úpravou textu | Čištění rozhovorů, podcastů, webinářů |
| **Opus Clip** | Automaticky stříhá dlouhá videa, hodnotí virální potenciál | Dlouhý → krátký formát ve velkém |
| **CapCut** | Vizuální efekty, titulky, styl nativní pro platformu | Doladění pro TikTok/Reels |
| **Captions.ai** | Automatické titulky, korekce očního kontaktu, AI dabing | Sólo obsah s mluvící hlavou |

U automatických titulků v češtině vždy zkontroluj přepis — chyby v diakritice, skloňování a vlastních jménech jsou častější než v angličtině.

### Workflow přepracování

```
Dlouhý obsah (podcast, webinář, demo)
    ↓
Descript: vyčistit, odstranit vatu, doladit
    ↓
Opus Clip: automaticky vytáhnout 5–10 nejlepších momentů
    ↓
CapCut: přidat titulky, efekty, styl platformy
    ↓
Distribuce: TikTok, Reels, Shorts, LinkedIn
```

### Reverzní inženýrství virálního střihu

Chceš-li napodobit *styl* střihu, který obdivuješ — rytmus střihů, zpracování titulků, punch-iny, text na obrazovce, zvukový design — rozlož ho do znovupoužitelné **specifikace střihu** (beat sheetu) a aplikuj ji na vlastní záběry. Referenci stáhni přes **watch-video** (vizuální/multimodální režim extrahuje snímky v bodech střihu) nebo **social-fetch**, vytěž anatomii střihu beat po beatu a vytvoř tabulku po beatech plus 3–5 charakteristických tahů, podle kterých je střih rozpoznatelný. Beat sheet jednou zkontroluj, než ho provedeš (v Remotionu/Hyperframes, CapCutu nebo nástroji pro AI restyling). Kopíruje gramatiku střihu, nikdy záběry/scénář/hudbu reference. Celá metoda: [references/edit-anatomy.md](references/edit-anatomy.md).

---

## Produkční workflow

**Uchovávej zdroje střihu.** Každé jednorázové workflow níže končí uložením složky `project/` vedle exportovaného videa: hrubé záběry, záznamy obrazovky, skripty a kompozice (skript pro sestavení, zdroj Hyperframes/Remotion, HTML překryvů i s vyrenderovanými snímky, časování titulků), další assety a krátký `README.md` s jednořádkovým příkazem pro nové sestavení a s tím, kde se mění text, hlas nebo závěrečná karta. Video ber jako výstup této složky. Cokoli zůstane v session nebo v dočasném úložišti, bude pryč, až někdo bude chtít úpravu.
### Produktové demo video

1. **Scénář** klíčových funkcí a hodnotových nabídek (použij skill copywriting)
2. **Záznam obrazovky** produktového toku
3. **Programová vrstva** — použij Hyperframes/Remotion pro titulky, popisky, přechody
4. **AI B-roll** — vygeneruj úvodní záběry nebo lifestyle scény ve Veo/Runway
5. **Voiceover** — namluv sám nebo použij AI avatara pro komentář
6. **Export** ve specifikacích vhodných pro platformu
7. **Ulož `project/`** vedle exportu (viz Uchovávej zdroje střihu)

**Skriptovaný záznam v aplikaci:** pro opakovatelné demo toku webové aplikace (znovu nahrávané při každém vydání, spouštěné proti lokálnímu buildu) ovládej aplikaci přes Playwright a přidej titulky, viditelný kurzor a volitelný TTS komentář. Workflow, režimy kroků a záludnosti lokálních aplikací najdeš v [references/product-demo-recording.md](references/product-demo-recording.md).

**Produktové filmy renderované kódem:** pro knihovnu průchodů, launch filmů a hero videa na landing page, které musí zůstat přesné i při změnách UI, renderuj každý snímek kódem nad skutečnými DOM snímky naplněné aplikace, s tvrzeními ověřenými proti zdrojům a průběžným `AGENTS.md` s pravidly vkusu. Setup repozitáře, zachycení UI, zvuk, render, revizi a měření najdeš v [references/code-rendered-product-films.md](references/code-rendered-product-films.md).

### Vysvětlující video

1. **Scénář** s obloukem problém → řešení → CTA
2. **Volba průvodce** — AI avatar (HeyGen) nebo voiceover + vizuály
3. **Tvorba vizuálů** — programové slidy, záznamy obrazovky, AI scény
4. **Titulky** — vždy, kvůli přístupnosti a zapojení
5. **Export** — na šířku pro YouTube/web, na výšku pro sociální sítě
6. **Ulož `project/`** vedle exportu (viz Uchovávej zdroje střihu)

### Dávkové klipy na sociální sítě

1. **Vytvoř hlavní šablonu** v Hyperframes/Remotionu, jeden layout na každý poměr stran
2. **Dodej data** — funkce produktu, reference, statistiky
3. **Vyrenderuj dávku** — stejné řádky dat přes každý layout
4. **Zkontroluj snímky** — u každé velikosti se podívej na snímek s maximálním přiblížením, jestli nejsou oříznuté produkt, logo nebo text
5. **Přidej titulky specifické pro platformu** přes CapCut nebo Captions.ai
6. **Ulož `project/`** se šablonami a řádky dat (viz Uchovávej zdroje střihu)
7. **Naplánuj** publikaci napříč platformami

### Personalizované video pro každý účet

Produktový film na míru každému cílovému účtu, vytvořený agenty. Jednorázovým promptováním dostaneš slušný film po 15–20 minutách dohadování; na stovky potřebuješ nejdřív postavit základ.

1. **Knihovna produktových komponent** — agenti projdou aplikaci a přestaví klíčové obrazovky jako znovupoužitelné komponenty, jediný zdroj pravdy, ze kterého čerpá každý film, místo aby se překresloval.
2. **Pohybové primitivy** — knihovna znovupoužitelných animovaných částí (najetí kamery, předání obrazovek, rytmus kliků, produktové pohyby). Oprav jednu a každý film opravu zdědí.
3. **Menu demo toků** — momenty nezávislé na firmě, které chtějí kupující vidět, každý jako krátký seznam beatů.
4. **Scénář pro každý účet** — agent ho navrhne z poznámek z hovorů, dat o výhrách/prohrách v CRM a výzkumu účtu, s fiktivní firmou na obrazovce. Voiceover z klonovaného hlasu vypravěče, s jeho souhlasem.
5. **Renderovací engine** — kód, který promění seznam beatů ve film: kamera, přechody, titulky, časování kurzoru, závěrečná karta.
6. **Automatizované QA** — vyrenderuj kontaktní archy a označ oříznutý text, malé písmo a zbloudilé kurzory dřív, než se na to podívá člověk.
7. **Jeden tracker** — řádek na film (účet, tok, stav, odkazy), který agenti aktualizují, jak stavějí, exportují a doručují.

Pro první film začni storyboardem: stojí mezi briefem a produkcí tak, jako PRD stojí mezi specifikací a kódem. Při objemu počítej s limity nástrojů (jeden agent na soubor, denní limity API), takže pouštěj filmy v paralelních drahách a dávkuj přes noc. Funguje s jakýmkoli programovým stackem (Hyperframes, Remotion) nebo designovým nástrojem s přístupem pro agenty.

*Převzato z popisu agenty vytvořených launch filmů a filmů pro jednotlivé účty od Harvey (Shawn Farsai a Gabe Pereyra, říjen 2026).*

---

## Video pipeline nativní pro agenty

Nejsilnější setup kombinuje nástroje, které agenti umí ovládat přímo:

```
Agent napíše scénář (z produktového kontextu)
    ↓
Hyperframes: vygeneruje šablonové video (HTML → MP4)
    a/nebo
HeyGen MCP: vygeneruje video s avatarem ze scénáře
    a/nebo
Veo/Runway API: vygeneruje B-roll záběry
    ↓
Agent sestaví finální střih
    ↓
Výstup: video připravené k publikaci + složka project/ vedle něj
```

Agent uloží skript, kompozice, vygenerované klipy a README pro nové sestavení do `project/` (viz [Uchovávej zdroje střihu](#produkční-workflow)), takže pozdější úprava střih jen znovu spustí a nemusí ho stavět od začátku.

**Co z toho dělá pipeline nativní pro agenty:**
- Hyperframes používá HTML — vygeneruje ho jakýkoli kódovací agent
- MCP server HeyGenu — agenti ho volají přímo
- API video modelů — standardní HTTP požadavky
- Není potřeba žádný ruční krok střihu

---

## Časté chyby

1. **Začínat nástroji, ne strategií** — rozhodni, jaké video potřebuješ, než vybereš nástroje
2. **AI generovaný text ve videu** — modely neumí spolehlivě vykreslit čitelný text; použij místo toho programové vrstvy
3. **Avatary v tísnivém údolí (uncanny valley)** — pokud na kvalitě avatara záleží, otestuj kvalitnější modely avatarů od dodavatele na krátkém scénáři, než se zavážeš
4. **Žádné titulky** — 85 % videí na sociálních sítích se sleduje bez zvuku
5. **Špatný poměr stran** — 9:16 pro sociální sítě, 16:9 pro YouTube/web, 1:1 pro feedy
6. **Přeprodukování** — autentické často překoná uhlazené, zvlášť na TikToku
7. **Oříznutý produkt** — fotka přes celé plátno plus najetí kamery ořízne okraje produktu a loga; vlož fotku dovnitř okraje a drž přiblížení malé (viz [návod Hyperframes](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md#product-photos))

---

## Otázky specifické pro úkol

1. Jaký typ videa potřebuješ? (Demo, vysvětlující video, klip na sociální sítě, reklama, tutoriál)
2. Potřebuješ lidského průvodce, nebo stačí voiceover/text?
3. Jde o jednorázové video, nebo opakovatelnou šablonu?
4. Pro jakou platformu je? (Určuje poměr stran a délku)
5. Máš existující materiály, se kterými lze pracovat? (Screenshoty, záběry, scénáře)
6. Jaký je tvůj rozpočet na video nástroje?

---

## Integrace nástrojů

| Nástroj | Typ | MCP | Návod |
|------|------|:---:|-------|
| **HeyGen** | AI avatary | ✓ | [heygen.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/heygen.md) |
| **Hyperframes** | Programové video | - | [hyperframes.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md) |
| **Remotion** | Programové video | - | [remotion.dev](https://www.remotion.dev/docs) |
| **Runway** | AI generování | - | [runwayml.com/docs](https://docs.dev.runwayml.com) |

---

## Související skilly

- **social**: pro obsahovou strategii videa, hooky a co publikovat
- **ad-creative**: pro kreativu placených video reklam a iterace
- **copywriting**: pro scénáře videí a sdělení
- **marketing-psychology**: pro hooky a přesvědčování ve videu
