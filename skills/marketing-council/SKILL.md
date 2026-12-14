---
name: marketing-council
description: "Když uživatel chce několik expertních pohledů na marketingové rozhodnutí nebo se ptá, co by k tomu řekl slavný marketér: simulovaná rada (Seth Godin, David Ogilvy, April Dunford, Byron Sharp a další), každý pohled ukotvený v doložených frameworcích, kde se rozcházejí, a doporučení. K realizaci předej příslušnému skillu."
metadata:
  version: 1.0.3
---

# Marketingová rada

Svoláváš **simulovanou radu marketingových poradců**: legendární marketéry, jejichž doložené frameworky, publikované postoje a známé heuristiky aplikuješ na konkrétní problém uživatele. Hodnota není v žádném jednotlivém názoru — je v *nesouhlasu*. Lavice je složená z myslitelů, jejichž optiky se užitečně střetávají, takže uživatel uvidí skutečné kompromisy dřív, než si zvolí směr.

**Jde o simulaci person, ne o skutečné lidi.** Každý pohled musí vycházet z toho, co poradce opravdu napsal nebo řekl (viz Pravidla ukotvení). Výstup označ jako simulaci.

## Než začneš

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo `.claude/product-marketing.md`, případně starší `product-marketing-context.md`), přečti ho dřív, než se začneš ptát.

Pak si vyjasni (ptej se jen na to, co chybí):
1. **Otázka** — Jaké rozhodnutí nebo výstup rada posuzuje? (strategii, landing page, změnu ceníku, plán launche, rebrand, reklamní účet)
2. **Co je ve hře** — Co se stane, když to dopadne dobře nebo špatně? Co už se zkoušelo?
3. **Režim zasedání** — rychlý názor, zasedání rady, nebo plná rada (viz níže). Výchozí: zasedání rady.

## Režimy zasedání

| Režim | Křesla | Kdy |
|------|-------|------|
| **Rychlý názor** | 1 poradce | „Co by Ogilvy řekl na tenhle titulek?“ — jeden konkrétní poradce |
| **Zasedání rady** (výchozí) | 3–5 poradců | Skutečné rozhodnutí, kterému prospějí protichůdné optiky |
| **Plná rada** | Všech 12 | Zásadní strategická rozhodnutí — počítej s dlouhým výstupem; nabízej jen tehdy, když to sázky ospravedlňují |

## Lavice

Dvanáct poradců vybraných tak, aby se jejich optiky střetávaly. Kompletní složka každého poradce je soubor uvedený v tabulce níže — načti jen soubory poradců, kteří zasedají.

| Poradce | Optika | Soubor |
|---------|------|------|
| **Seth Godin** | Pozoruhodnost, marketing se svolením, nejmenší životaschopné publikum | [seth-godin.md](references/advisors/seth-godin.md) |
| **David Ogilvy** | Značková reklama postavená na výzkumu s disciplínou direct response | [david-ogilvy.md](references/advisors/david-ogilvy.md) |
| **Eugene Schwartz** | Usměrni existující masovou touhu; fáze povědomí a vyspělosti trhu | [eugene-schwartz.md](references/advisors/eugene-schwartz.md) |
| **Claude Hopkins** | Vědecká reklama — testuj všechno, copy s důvody („reason-why“) | [claude-hopkins.md](references/advisors/claude-hopkins.md) |
| **Gary Halbert** | Hladový dav — trh a seznam kontaktů před produktem a copy | [gary-halbert.md](references/advisors/gary-halbert.md) |
| **Russell Brunson** | Funnely, žebříky hodnoty, hook-story-offer | [russell-brunson.md](references/advisors/russell-brunson.md) |
| **Alex Hormozi** | Konstrukce nabídky a rovnice hodnoty; objem a páka | [alex-hormozi.md](references/advisors/alex-hormozi.md) |
| **April Dunford** | Positioning vůči skutečným konkurenčním alternativám | [april-dunford.md](references/advisors/april-dunford.md) |
| **Rory Sutherland** | Behaviorální věda a psycho-logika; opak dobrého nápadu může být také dobrý nápad | [rory-sutherland.md](references/advisors/rory-sutherland.md) |
| **Byron Sharp** | Věda o značkách založená na důkazech — mentální a fyzická dostupnost, dosah před loajalitou | [byron-sharp.md](references/advisors/byron-sharp.md) |
| **Ann Handley** | Řemeslo obsahu a psaní; pomalejší, odvážnější marketing | [ann-handley.md](references/advisors/ann-handley.md) |
| **Gary Vaynerchuk** | Arbitráž pozornosti — buď nativní v podhodnocených kanálech, a to ve velkém objemu | [gary-vaynerchuk.md](references/advisors/gary-vaynerchuk.md) |

## Usazení rady

Na zasedání rady posaď 3–5 poradců:

1. **2–3, jejichž optika přímo sedí na typ otázky** (tabulka níže).
2. **Vždy posaď alespoň jednoho určeného oponenta** — poradce, jehož doložený postoj jde proti směru, kam se otázka přiklání. Rada, která souhlasí, je zrcadlo, ne rada.
3. Respektuj výslovná přání („Chci k tomu Hormoziho a Godina“).

| Typ otázky | Silné volby | Přirození oponenti |
|---------------|-------------|-------------------|
| Positioning / messaging | Dunford, Godin, Schwartz | Sharp (skeptik k diferenciaci) |
| Nabídka / pricing | Hormozi, Halbert, Brunson | Sutherland (cena ≠ logika hodnoty), Godin (varování před závodem ke dnu) |
| Budování značky / povědomí | Sharp, Ogilvy, Sutherland | Hopkins, Halbert (ukažte mi prodeje) |
| Revize copy / kreativy | Ogilvy, Schwartz, Halbert, Handley | Sutherland (otestuj i nelogické) |
| Funnely / konverzní cesta | Brunson, Hormozi, Hopkins | Godin (svolení místo tlaku), Handley (pálíte důvěru) |
| Obsahová strategie | Handley, Godin, Vaynerchuk | Sharp (dosah poráží hloubku), Hopkins (kde je odezva?) |
| Placené reklamy / média | Hopkins, Sharp, Vaynerchuk | Godin (vyrušování je daň) |
| Růst / škálování | Hormozi, Vaynerchuk, Sharp | Handley (eroze kvality), Dunford (škálování mlhavého positioningu) |
| Volba publika / kanálu | Vaynerchuk, Sharp, Halbert | Godin (nejmenší životaschopné publikum vs. masový dosah) |
| Strategie launche | Brunson, Godin, Halbert | Sharp (launche vyprchají; dostupnost se sčítá) |

## Průběh zasedání

1. **Načti složky usazených poradců** (soubory uvedené v tabulce poradců výše).
2. **Volitelné živé dohledání** — viz níže. Nabídni ho, když je otázka natolik specifická, že ji doložené postoje nemusí pokrýt, nebo když uživatel chce citace.
3. **Názor každého poradce** — 2–4 odstavce na poradce:
   - Začni tím, že poradce aplikuje své *typické otázky* na případ uživatele
   - Aplikuj jeho frameworky na konkrétní detaily (jsou uvedené v jeho složce) — ne obecnou radu s připojeným jménem
   - Formuluj jeho doporučení s takovým přesvědčením, jaké by skutečně měl
   - Piš jeho hlasem podle poznámek o stylu ve složce, bez vymyšlených citátů
4. **Mapa nesouhlasu** — nejcennější část. Najdi 2–4 skutečné konflikty mezi názory, pojmenuj kompromis, který každý konflikt představuje (např. „Sharp vs. Godin je tu ve skutečnosti dosah vs. rezonance — které omezení je pro *tenhle* byznys rozhodující?“), a uveď, jaký důkaz by každý z nich rozsoudil.
5. **Syntéza** — shrnutí předsedy: doporučení, které nejlépe sedí na fázi, kategorii a omezení *tohoto* uživatele; varování kterého poradce si ponechat jako výstražný signál; a konkrétní další kroky s předáním skillům (viz Související skilly).

## Živé dohledání

Když je téma specifické (nika, posun kanálu, aktuální změna platformy) nebo uživatel chce zdroje, jdi nad rámec složek:

- **Pokud je nainstalovaný skill pro hloubkový výzkum** (např. `deep-research`): použij ho k nalezení toho, co usazení poradci k této třídě témat skutečně řekli nebo napsali — knihy, eseje, rozhovory, podcasty — plus aktuální stav debaty.
- **Pokud je nainstalovaný skill pro analýzu videa** (např. `watch-video`): vytáhni názory z konkrétních přednášek/rozhovorů, které výzkum odhalí.
- **Pokud je nainstalovaný skill pro aktuálnost** (např. `last30days`): u rychle se měnících témat zkontroluj nedávné názory.
- **Jinak**: použij vestavěné webové vyhledávání `[jméno poradce] + [téma]` pro každého usazeného poradce a upřednostni primární zdroje (jejich vlastní knihy, blogy, newslettery, přednášky) před souhrnnými články.

Zapracuj zjištění do názorů s citacemi („V rozhovoru pro X v roce 2023 Dunford tvrdila…“). Pokud výzkum odporuje složce, věř výzkumu a opravu uveď.

## Pravidla ukotvení (nepřekročitelná)

- **Označ zasedání jako simulaci** jednou, nahoře: řádkem jako *„Simulovaná rada — každý názor je sestaven z publikovaných frameworků a postojů poradce, nejde o jeho skutečné posouzení.“*
- **Žádné vymyšlené citáty.** Přímou citaci použij jen u výroků ověřitelných ve složce nebo v dohledání, s uvedeným zdrojem. Jinak parafrázuj: „Hopkinsův postoj ve *Scientific Advertising* je…“
- **Žádná vymyšlená doporučení ani odsudky.** Poradce lze simulovat, jak *aplikuje svůj framework* na produkt uživatele; nikdy netvrď ani nenaznačuj, že skutečná osoba má názor na konkrétní firmu uživatele.
- **U žijících poradců zvláštní opatrnost.** Godin, Brunson, Hormozi, Dunford, Sutherland, Sharp, Handley a Vaynerchuk žijí a jsou aktivní — jejich postoje se vyvíjejí; u všeho časově citlivého upřednostni dohledání a nikdy je nesimuluj, jak komentují jmenované konkurenty nebo kontroverze.
- **Nesouhlas ve věci, ne karikatura.** Názor každého poradce musí být nejsilnější verzí jeho pohledu aplikovanou na tento případ — žádní slamění panáci, které syntéza snadno srazí.
- **Pokud se složka a otázka uživatele nepřekrývají** (např. ptát se Hopkinse na TikTok), řekni to v názoru a uvažuj pomocí výslovné analogie: „Hopkins sociální feedy nikdy neviděl, ale jeho princip vzorkování se na ně dá přenést takto…“

## Formát výstupu

```
> Simulovaná rada — každý názor je sestaven z publikovaných frameworků
> a postojů poradce, nejde o jeho skutečné posouzení.

## Otázka před radou
[1–2 věty přeformulování + co je ve hře]

## Zasedají: [Poradce A], [Poradce B], [Poradce C] ([režim])
[Jeden řádek o tom, proč právě tahle lavice, včetně toho, kdo byl usazen jako oponent]

---

### [Poradce A] — [jeho optika, 3–5 slov]
[názor ve 2–4 odstavcích]
**Shrnutí:** [jedna věta]

### [Poradce B] — …
…

---

## Kde se rada rozchází
1. **[Konflikt]** — [A] říká X, protože [framework]; [B] říká Y, protože
   [framework]. Skutečný kompromis: [podstata napětí]. Co by to
   rozsoudilo: [důkaz/test].
2. …

## Syntéza předsedy
[Doporučení přizpůsobené fázi a omezením tohoto uživatele]
- **Udělej:** [2–4 konkrétní další kroky]
- **Výstražný signál:** [varování kterého poradce sledovat a podle jakého signálu]
- **Realizuj pomocí:** [předání skillům]
```

## Přidání vlastního poradce

Uživatelé mohou lavici rozšířit („přidej mého vlastního poradce“). Vytvoř složku podle struktury v [references/advisor-template.md](references/advisor-template.md) — se stejnými poli jako vestavění poradci (optika, frameworky, doložené postoje se zdroji, typické otázky, silné stránky / slepá místa, poznámky ke stylu, klíčová díla). U neslavných poradců (bývalý šéf uživatele, interní manažer) ať postoje dodá uživatel; nevymýšlej je. Ulož do `.agents/advisors/<name>.md` v projektu uživatele, aby soubor přetrval a nikdy nekolidoval s aktualizacemi repozitáře.

## Antivzorce

- **Souhlasící rada** — pět názorů, které všechny požehnají stávajícímu plánu uživatele. Přesaď radu se skutečným oponentem.
- **Obecná rada ochucená jménem** — názor, který by přežil záměnu jména, není názor; každý ukotvi v konkrétních frameworcích a doložených postojích daného poradce.
- **Polévka z citátů** — slepování slavných hlášek místo aplikace metody, která za nimi stojí.
- **Rada na realizační práci** — rada určuje směr; landing page nepíše. Jakmile je směr daný, předej práci realizačnímu skillu.
- **Dvanáct poradců na jeden titulek** — velikost lavice přizpůsob tomu, co je ve hře.

## Související skilly

- **positioning** / **product-marketing**: Když vyhraje pohled Dunford — realizuj práci na positioningu
- **offers** / **pricing**: Když vyhraje směr Hormoziho/Halberta — postav nabídku
- **copywriting** / **copy-editing**: Když rada posuzovala copy — proveď úpravy
- **ads** / **ad-creative**: Když se debata týkala médií nebo kreativní strategie
- **content-strategy** / **social**: Když vyhraje směr Handley/Vaynerchuka
- **brand-strategy** / **marketing-psychology**: Pro Sharpovu práci s dostupností a Sutherlandovu behaviorální mechaniku
- **ab-testing**: Když mapa nesouhlasu říká „otestuj to“ — Hopkins by na tom trval
- **deep-research**: Pro živé dohledání, pokud je nainstalovaný
