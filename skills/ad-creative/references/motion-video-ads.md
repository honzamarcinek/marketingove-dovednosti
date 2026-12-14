# Motion video reklamy (bez tváře, plně generované)

> Formát zpopularizoval Borja ([@borjafat](https://x.com/borjafat)) a otevřený recept na motion koláž `super-video-maker` od [Bomx](https://github.com/Bomx/super-video-maker-skill); tento průvodce je původním převyprávěním metody, rozšířeným o knihovnu více stylů a produkční poučení z kompletní výroby a vydávání.

Vyrob 15–45s video reklamu nebo explainer bez tváře jen z konceptu: stylizovaná
plakátová statika (obrazový model) → oživená jemným pohybem (model image-to-video)
→ namluvená (TTS) → titulky časované po slovech. Žádné záběry, žádný moderátor, žádný střihač. Náklady na
hotové video jsou zhruba 3–6 USD za volání API; reálný čas ~15 minut.

Formát funguje, protože myšlenku nese *statika* (jeden doslovný, lehce surreální
vizuál na takt) a *pohyb* ji jen nechává dýchat. Odolej nutkání nechat vyprávět
video — tohle je animovaný plakátový design, ne filmová tvorba.

## Kdy použít

- Konceptové/vysvětlující reklamy: jedna myšlenka zhmotněná („váš CRM je šuplík na harampádí“)
- Sociální video pro horní část funnelu (9:16 Reels/Shorts/TikTok, 4:5 a 1:1 feed)
- Hybridy brand a výkonu, kde výrazný vlastní styl poráží UGC z fotobanky
- NE pro: demo/důkazní reklamy (vyhrávají záznamy obrazovky), formáty referencí/UGC,
  cokoli, co jako důkaz vyžaduje skutečný záběr produktu

## Pipeline (nezávislá na poskytovateli)

1. **Scénář** 3–6 taktů, 20–45 s voiceoveru. Jedna myšlenka na takt. Klid a konkrétnost poráží
   humbuk. Zakonči jedinou replikou s CTA.
2. **Plakátové statiky** — jedna na takt, podle *stylového vzorce* (níže). Vygeneruj takt 1,
   schval ho a pak ho předávej jako referenční obrázek u každého dalšího taktu, aby sada působila
   jako jedna série. Zkomolený text popisku oprav přegenerováním s kratší frází. U češtiny
   hlídej diakritiku — při chybách zkrať popisek nebo zvol slova bez háčků a čárek.
3. **Animuj** každou schválenou statiku modelem image-to-video (5–8 s na takt).
   Pohyb patří objektům v záběru; kompozice se nesmí změnit.
4. **Voiceover + titulky**: jeden souvislý TTS záznam, přepis s časovými značkami slov
   (whisper), střih taktů na hranicích vět, vypálení skupin titulků po 2–3 slovech.
5. **Sestavení**: spoj takty oříznuté na délku jejich voiceoveru (pro doplnění podrž poslední snímek),
   normalizuj hlasitost na `I=-16:TP=-1.5:LRA=11`, exportuj poměr stran pro každé umístění.

**Možnosti poskytovatelů** (funguje jakákoli kombinace; recept je nezávislý na modelu):

| Fáze | Cesta s jedním klíčem Gemini | Alternativy |
|---|---|---|
| Statiky | Nano Banana Pro (`gemini-3-pro-image`), zde použitý kvůli typografii popisků | GPT-Image, Flux, Ideogram |
| Pohyb | Veo 3.1 fast image-to-video (pozn.: 1080p vyžaduje 8s klipy) | Seedance přes fal.ai, Kling, Runway |
| Voiceover | Gemini TTS (klidné hlasy: Charon/Kore) | ElevenLabs, OpenAI TTS |
| Titulky | Časování slov z whisperu + vypálení přes PIL/ASS | CapCut, automatické titulky platforem |

U českého voiceoveru si nejdřív poslechni vzorek — ne každý TTS hlas zvládá češtinu přirozeně, a whisper má u češtiny víc chyb v časování i přepisu, takže kontrola přepisu je ještě důležitější.

## Knihovna stylů

Pět ověřených vzhledů. Každý je promptový vzorec se sloty k doplnění; drž JEDEN styl na
kampaň, aby si účet vybudoval rozpoznatelnou vizuální identitu. Všech pět se dobře animuje.
Prompty nech anglicky (obrazové modely na ně reagují spolehlivěji); česky vyplň jen text `<LABEL>`.

### A. Sítotisková koláž (editorial, energie dokumentu „In a Nutshell“)
> Flat screen-print collage poster, single saturated `<COLOR>` background, subtle newsprint grain. Centerpiece: a black-and-white halftone cutout of `<SUBJECT DOING THE LITERAL CONCEPT>`, treated as a paper sticker with a thin white die-cut outline, slightly torn edges, and a soft drop shadow. Visible halftone dot texture, vintage editorial photo feel, grayscale subject. Accent cutouts: 2–4 flat shapes (cream circle sun, black zigzag, scattered dots). A torn-paper label near the bottom with the words "`<LABEL>`" in bold condensed uppercase newspaper type. Matte printed risograph aesthetic, limited palette. No gradients, no glow, no 3D, no photorealism, no extra text.

### B. Plochý vektorový explainer (čistý, technický, nekonečně přizpůsobitelný značce)
> Flat vector explainer illustration in the style of a premium animated science channel: a friendly simplified `<SUBJECT>`, bold flat shapes with clean rounded edges, solid `<BRAND COLOR>` background, limited palette of `<2-3 ACCENTS>`, flat geometric accents, soft long shadows, completely flat 2D design. A clean rectangular banner near the bottom reads "`<LABEL>`" in bold geometric sans-serif uppercase. No outlines, no 3D, no photorealism, no texture, no extra text.

### C. Papírové dioráma (hřejivé, hmatové, prémiově řemeslné)
> Layered papercraft diorama: `<SUBJECT>`, every element hand-cut from colored construction paper with visible paper thickness and real drop shadows between layers, `<COLOR>` paper background with cut-paper accents, tactile handmade craft feel with slightly imperfect scissor cuts. A cut-paper banner near the bottom reads "`<LABEL>`" in chunky cut-out paper letters. Soft studio lighting on the paper layers. No digital gradients, no photorealistic humans, no extra text.

### D. Pop-art komiks (hlasitý, zastavuje scroll, vhodný pro promo akce)
> Vintage pop-art comic panel: `<SUBJECT>`, bold black ink outlines, Ben-Day halftone dots shading, flat process colors (`<PALETTE>`), comic starburst accents, thick panel border, aged newsprint paper texture. A comic caption box near the bottom reads "`<LABEL>`" in bold comic lettering. 1960s printed comic aesthetic, slight ink misregistration. No 3D, no photorealism, no gradients, no extra text.

### E. Plastelínová animace (okouzlující, silně přerušuje vzorec)
> Stop-motion claymation scene: a charming handmade plasticine `<SUBJECT>`, visible fingerprints and clay texture, `<COLOR>` clay backdrop and floor, chunky clay props, warm soft studio lighting like a stop-motion film set, shallow depth of field. A small clay sign near the bottom reads "`<LABEL>`" in hand-molded clay letters. Handcrafted miniature feel. No 2D illustration, no photorealistic humans, no extra text.

## Styly flexibilní pro značku (řízené tokeny)

Pět vzhledů výše je *výrazných* — vnucují vlastní paletu. Tato druhá
úroveň je *značka na prvním místě*: každý styl je definován *sloty*, takže do něj zapadnou tokeny
jakékoli firmy a výstup působí jako vlastní designový systém dané značky.

**Kontrakt slotů značky.** Před generováním je vyřeš z pravidel
značky (nebo z `.agents/product-marketing.md`):

- `FIELD` — neutrální podklad (bílá/lomená bílá značky, nebo tmavá značky)
- `INK` — barva kresby/písma (šedá/antracitová značky, téměř černá)
- `ACCENT` — JEDNA barva nebo přechod značky, používaný střídmě (linka, paprsek, čtverec)
- `TYPE FEEL` — typografický hlas značky („clean modern grotesque sans“, „geometric sans“, „mono captions“)
- Případná omezení konkrétní značky (např. „přechody jen na okrajích/hranách, nikdy výplně“)

Akcent drž opravdu vzácný — jeden prvek na snímek. Právě vzácnost způsobuje, že
působí navrženě, a ne vygenerovaně.

### F. Monoline editorial (nejuniverzálněji přizpůsobitelný značce)
> Minimal editorial monoline illustration poster: `<SUBJECT>`, drawn entirely in elegant thin single-weight `<INK>` lines on a clean `<FIELD>` background, the style of a premium tech company blog illustration. Sparse composition with generous whitespace, a few small monoline accent details, and ONE restrained `<ACCENT>` element: `<a thin accent underline sweep / a small accent arc>`. A small caption near the bottom reads "`<LABEL>`" in `<TYPE FEEL>`, `<INK>`, letterspaced uppercase, with a thin `<ACCENT>` underline. Precise, technical, refined. No fills except the single accent, no gradients, no 3D, no photorealism, no texture, no extra text.

### G. Švýcarská typografie (písmo JE vizuál — pro jakoukoli značku s fontem a barvou)
> Swiss International Typographic Style poster: the words "`<LABEL>`" set enormous in a bold `<TYPE FEEL>`, `<INK>` on a `<FIELD>` background, filling the upper two thirds with tight leading and cropped edges. A small black-and-white photographic cutout of `<SUBJECT>` sits on a thin baseline grid in the lower third, aligned to an asymmetric grid with one thin `<ACCENT>` rule line and a small `<ACCENT>` square as the only color. Visible faint grid lines, precise margins, mathematical composition. Flat, printed, matte. No gradients, no 3D, no decoration, no extra text beyond the label and one small letterspaced caption line.

### H. Wireglow (tmavá keynote — značky vývojářských nástrojů / v tmavém režimu)
> Dark minimal tech-keynote poster: `<SUBJECT>` rendered as an elegant thin light-gray wireframe line drawing on a near-black `<FIELD>` background with subtle film grain. From `<the focal object>` emanates a soft narrow beam of glowing `<ACCENT>` gradient light, the only color, feathered and atmospheric. Faint thin concentric geometric guide circles. A caption near the bottom reads "`<LABEL>`" in `<TYPE FEEL>`, light gray, letterspaced uppercase, with a hairline gradient rule beneath it. Restrained, premium, technical. No photorealism, no 3D render look, no busy elements, no extra text.

### I. Duotónový sítotisk (fotografické značky — editoriální úder ze dvou tokenů)
> Bold duotone screenprint photo poster: a dramatic photograph of `<SUBJECT>`, reproduced as a two-color screenprint — `<INK>` for the shadows and `<ACCENT>` for the highlights — on an off-white `<FIELD>` paper background with visible coarse halftone grain and slight ink misregistration. Strong diagonal composition, the figure large and cropped. A wide solid `<INK>` bar near the bottom carries the words "`<LABEL>`" reversed out in bold condensed `<TYPE FEEL>` uppercase, with a small `<ACCENT>` square bullet. Editorial poster energy, matte printed feel. No gradients beyond the duotone, no 3D, no extra text.

**Poznámky k pohybu pro tuto úroveň**: F/G se animují jako kreslení (linky se prodlužují, akcentový
tah se sám dokreslí, písmo se usadí o pár pixelů); H se animuje jako pulz paprsku + pocit pomalé
rotace drátěného modelu; I jako třpyt zrna + pomalý nájezd. Platí stejná tvrdá pravidla — pohyb
patří existujícím prvkům, kompozice se nikdy nemění.

## Vzorec pro motion prompt

Prompt nech anglicky; doplň jen sloty v `< >`.

> Subtle living-`<style>` motion of the existing elements only. `<ONE literal motion tied to the concept: the pile inflates / the arrow creeps higher / the megaphone trembles with each shout>`. `<Secondary ambient motion: accents drift, gentle push-in>`. Every element that is visible now is the only thing that ever appears; the composition stays exactly as it is. Everything stays `<style descriptor: a flat printed collage / flat 2D vector / cut paper / printed comic / handmade clay>`. No camera whip, no scene change, no morphing, no added text.

## Draze vykoupené chyby

- **Video modely rády přidávají fotorealistické „ruce tvůrce“**, které sahají do záběru, zejména
  u pohybů typu mačkání/manipulace — a *negativní prompty to zhoršují* („no hands“ je
  past na pozornost). Ruce nikdy nezmiňuj; popiš pohyb jako vlastnost objektů
  a přidej „the composition stays exactly as it is“.
- **U každého klipu vždy zkontroluj poslední 2 sekundy** — právě tam se objevují vetřelé objekty
  a drift stylu. Ořízni před nimi nebo přegeneruj; nikdy nevydávej „zreálněný“ snímek.
- **Jeden dominantní pohyb na takt.** Dva pohyby při rychlosti feedu působí jako chaos.
- **TTS a whisper se neshodnou u podobně znějících slov** („laws“ → „loss“, v češtině třeba „byt“ → „bit“). Než vypálíš
  titulky, porovnej přepis se scénářem; u CTA dávej přednost foneticky jednoznačným formulacím.
- **Titulky drž mimo pás popisku** (titulky ~60 % výšky, popisek ~80 %).
  Skupiny titulků omez tak, aby se dvě nikdy nepřekrývaly; dlouhé skupiny zmenši, aby se vešly.
- **Specifické pro reklamy**: značku/popisek dej přímo do plakátu (přežije autoplay
  bez zvuku), koncept dej na začátek do taktu 1 (3sekundový hook je plakát) a
  exportuj 9:16 + 4:5 + 1:1 ze stejných taktů tak, že statiky přegeneruješ pro každý poměr stran,
  místo abys je ořezával.

## Compliance

Plně syntetické postavy — žádné problémy s podobou osob nebo přiznáním UGC, ale ověř požadavky platforem
na označení AI obsahu (Meta a TikTok označují média generovaná AI). V EU navíc AI Act ukládá
povinnosti transparentnosti u syntetického obsahu — sleduj, jak se na reklamy aplikují.
Ve voiceoveru nevymýšlej statistiky ani reference; každé tvrzení ukotvi.
