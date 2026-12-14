# Průvodce promptováním AI obrázků

Jak psát účinné prompty pro modely na generování obrázků (Gemini image, Flux, Ideogram, GPT Image, Midjourney).

Samotné prompty nech v angličtině — modely na ně reagují spolehlivěji. Text, který se má objevit přímo v obrázku, uveď česky v uvozovkách (např. `headline text "Jarní výprodej"`) a výsledek zkontroluj: diakritika (ě, š, č, ř, ž, ů) se často vykreslí chybně. Pokud nevyjde, přidej text až v postprodukci.

---

## Struktura promptu

Silný obrazový prompt se řídí tímto vzorcem:

```
[Subject] + [Setting/context] + [Visual style] + [Lighting] + [Composition] + [Technical specs]
```

(subjekt + prostředí/kontext + vizuální styl + osvětlení + kompozice + technické parametry)

### Ukázkové prompty podle použití

**Hero na blog — SaaS produkt:**
```
A clean workspace with a laptop displaying a colorful analytics dashboard,
minimalist desk with a coffee cup and notebook,
bright natural window lighting from the right,
shallow depth of field, commercial photography style,
1200x630, high resolution
```

**Grafika na sociální sítě — oznámení:**
```
Abstract flowing gradient in deep purple and electric blue,
geometric shapes forming a network pattern,
dramatic rim lighting on edges,
modern tech aesthetic, clean and minimal,
1080x1080, vibrant colors
```

**Lifestylový snímek produktu:**
```
A person in a modern office smiling while looking at a tablet,
showing a project management interface on screen,
warm candid photography, natural lighting,
medium shot, shallow depth of field, editorial style
```

**Profilový banner — profesionální:**
```
Wide panoramic abstract background in navy blue and teal,
subtle geometric grid pattern with soft gradient,
clean corporate aesthetic, muted lighting,
1584x396, no text, space for logo overlay on left third
```

**Zápis v katalogu — Product Hunt:**
```
Product screenshot on a clean gradient background,
soft shadow underneath, slight 3D perspective tilt,
modern SaaS product presentation style,
1270x760, bright and professional
```

**S českým textem v obrázku (Ideogram, Gemini image):**
```
Bold social media announcement graphic, flat illustration style,
large headline text "Novinka v aplikaci", clean sans-serif typography,
pastel background, centered composition, 1080x1080
```

---

## Stylová klíčová slova

### Fotorealistický
- "commercial photography"
- "shot on Canon EOS R5"
- "editorial style"
- "natural lighting"
- "shallow depth of field"

### Čistý/korporátní
- "clean modern aesthetic"
- "minimal design"
- "professional corporate style"
- "bright and airy"
- "white background"

### Ilustrativní
- "flat vector illustration"
- "isometric 3D render"
- "hand-drawn sketch style"
- "watercolor illustration"
- "line art"

### Abstraktní/brandový
- "flowing gradient"
- "geometric pattern"
- "abstract data visualization"
- "particle effects"
- "holographic iridescent"

### Tech/SaaS
- "dark mode UI aesthetic"
- "neon accent lighting"
- "glassmorphism"
- "futuristic minimal"
- "developer-focused"

---

## Klíčová slova pro osvětlení

| Výraz | Efekt | Nejlepší pro |
|------|--------|----------|
| **Natural light** | Teplý, organický dojem | Lifestyle, editorial |
| **Studio lighting** | Rovnoměrné, kontrolované | Produktové snímky |
| **Rim lighting** | Zvýrazněné okraje, dramatické | Hero obrázky, abstrakce |
| **Soft directional** | Jemné stíny, prostorovost | Hlavičky blogu |
| **Volumetric** | Paprsky světla, atmosféra | Dramatické, filmové |
| **Flat/even** | Bez stínů, čisté | Ikony, diagramy |
| **Golden hour** | Teplé oranžové tóny | Lifestyle, exteriér |
| **High key** | Světlé, minimum stínů | Čisté, korporátní |

---

## Klíčová slova pro kompozici

| Výraz | Efekt | Nejlepší pro |
|------|--------|----------|
| **Rule of thirds** | Subjekt mimo střed | Editorial, lifestyle |
| **Centered** | Subjekt uprostřed | Produktové snímky, ikony |
| **Wide/panoramic** | Široký záběr | Bannery, hlavičky |
| **Close-up/macro** | Důraz na detail | Textura, detail produktu |
| **Bird's eye/overhead** | Pohled shora | Pracovní stoly, flat lay |
| **Negative space** | Prostor pro textový překryv | Hlavičky blogu, bannery |
| **Symmetrical** | Vyvážené, formální | Korporátní, luxusní |

---

## Tipy podle modelu

### Gemini Image (Google)

- Univerzální volba pro marketingové obrázky
- Podporuje **úpravy obrázků** — nahraj existující obrázek a popiš změny
- Vykresluje text; drž ho na krátkých titulcích
- Pro nejlepší výstup uveď "high resolution"
- Dobře funguje s podrobnými, popisnými prompty
- Volá se přes Gemini API; přijme až 14 referenčních obrázků v jednom požadavku

### Flux (Black Forest Labs)

- **Multireference** je hlavní důvod, proč ho zvolit: nahraj screenshoty produktu, brandové assety nebo stylové reference (u FLUX 3 Image až deset)
- Hodí se pro **konzistenci značky** napříč sadou obrázků
- Na finální assety použij FLUX 3 Image, na koncepty úroveň Klein. FLUX.2 [dev] má otevřené váhy jen pro lokální nekomerční použití
- Úrovně Klein jsou levnější volbou pro velké dávky (ověř [ceník BFL](https://docs.bfl.ai/quick_start/pricing))
- Přenos stylu přes referenční obrázky > stylová klíčová slova v promptu
- Prompty můžou být kratší než u jiných modelů — hlavní práci odvedou reference

### Ideogram

- **Silné vykreslování textu**, jeho hlavní odlišení
- Použij, když v obrázku potřebuješ titulky, claimy nebo názvy značek
- Stylové reference (přes API až 10 obrázků) pro konzistenci značky
- Podporuje automatické vylepšení „Magic Prompt“
- Textové požadavky drž jednoduché — kvůli spolehlivosti max. 3–5 slov
- Hodí se na grafiky na sociální sítě a bannery se zapečeným textem

### GPT Image (OpenAI)

- OpenAI směruje nové integrace na `gpt-image-2.6-sunburst` nebo `gpt-image-2.6-flare` (ověřeno 19. 11. 2026). Starší ID mají harmonogram vypnutí; před zafixováním ID zkontroluj stránku OpenAI s ukončováním podpory
- Integrovaný s ChatGPT — konverzační generování obrázků
- Dobře se drží podrobných promptů
- Vykresluje text; než se na titulek spolehneš, otestuj ho
- Automatické přepisování promptů — může se odchýlit od přesného zadání
- Hodí se na rychlé jednorázovky přes rozhraní ChatGPT
- API dává víc kontroly než rozhraní ChatGPT

### Midjourney

- Známý stylizovaným, umělecky řízeným výstupem
- Bez oficiálního API — přes Discord nebo webové rozhraní
- **Pro agenty nevhodný** — používej jen na ruční kreativní průzkum
- Stylové parametry: `--style raw` pro méně stylizovaný výstup, `--ar 16:9` pro poměr stran
- Hodí se na hero obrázky, kde umělecké vedení záleží víc než přesná kontrola
- Vykreslování textu se napříč verzemi zlepšilo, ale ovládá se hůř než u modelů zaměřených na text. Ověř poznámky k aktuální verzi

---

## Časté chyby v promptech

| Chyba | Proč nefunguje | Oprava |
|---------|-------------|-----|
| „Profesionální obrázek“ | Žádný vizuální detail | Popiš subjekt, prostředí, styl, osvětlení |
| Dlouhý odstavec textu v obrázku | Modely odstavce vykreslit neumí | Max. 3–5 slov; text přidej v postprodukci |
| „Ať to vypadá dobře“ | Není to proveditelné | Uveď styl: "commercial photography, bright" |
| Prompty o 200+ slovech | Modely ztrácejí fokus | 40–80 slov, raději konkrétní než vyčerpávající |
| Bez poměru stran | Náhodná velikost výstupu | Vždy uveď rozměry nebo poměr |
| „Logo vpravo dole“ | Nespolehlivé umístění | Loga přidávej v postprodukci |
| „Ať je to virální“ | Není to vizuální instrukce | Popiš estetiku, kterou chceš |
| Požadavek na screenshoty UI | AI si rozhraní vymýšlí | Místo toho pořiď skutečné screenshoty |

---

## Postup dávkového generování

Když potřebuješ víc obrázků v konzistentním stylu (např. sérii článků na blogu nebo kampaň na sociálních sítích):

1. **Vygeneruj 3–4 testovací obrázky** s různými stylovými prompty
2. **Vyber vítězný styl** podle toho, jak sedí ke značce
3. **Ulož přesný prompt** jako svou šablonu
4. **Použij multireferenci ve Fluxu** — nahraj vítězný obrázek jako stylovou referenci
5. **Dávkově vygeneruj** varianty ve stejném stylu s různými subjekty
6. **Postprodukce** — přidej textové překryvy, loga, ořízni na velikosti pro platformy

---

## Rychlý přehled poměrů stran

| Použití | Poměr | Pixely | Poznámky |
|----------|-------|--------|-------|
| Hero na blog / OG obrázek | 1.91:1 | 1200x630 | Univerzální webový standard |
| Hero přes celou šířku | 16:9 | 1920x1080 | Hlavičky webu |
| Instagram feed | 1:1 | 1080x1080 | Čtverec |
| Instagram feed (na výšku) | 4:5 | 1080x1350 | Víc plochy na obrazovce |
| Stories / Reels | 9:16 | 1080x1920 | Svisle přes celou obrazovku |
| Cover na LinkedInu | 4:1 | 1584x396 | Osobní profil |
| Hlavička Twitter/X | 3:1 | 1500x500 | Profilový banner |
| Galerie na Product Hunt | 5:3 | 1270x760 | Stránka launche |
| Sociální náhled na GitHubu | 2:1 | 1280x640 | Karta odkazu na repozitář |

---

## Optimalizace nákladů

- **Nejdřív iteruj v nízké kvalitě** — na koncepty použij FLUX.2 [dev] nebo Gemini Flash, na finální verze přejdi výš
- **Používej reference místo dlouhých promptů** — multireference ve Fluxu dává konzistentnější výsledky s menším počtem opakování
- **Seskupuj podobné požadavky** — vygeneruj všechny hlavičky blogu v jedné relaci ve stejném stylu
- **Ukládej a znovu používej** — abstraktní pozadí, vzory a textury lze použít napříč víc obrázky
- **Raději postprodukce než nové generování** — ořez, textový překryv a úpravu barev dělej v kódu místo generování nových obrázků
