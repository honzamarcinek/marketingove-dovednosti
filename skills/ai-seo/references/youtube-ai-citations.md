# Videa na YouTube, která AI cituje

YouTube patří k nejcitovanějším plochám třetích stran v odpovědích AI — Google AI Overviews a Gemini ho citují hodně a ChatGPT/Perplexity z něj čerpají u návodových dotazů. Klíčový poznatek, který mění, jak pro něj tvoříte:

**Modely vaše video nesledují. Čtou všechno kolem něj.** Citaci získává textová vrstva — titulek, přepis, titulky, kapitoly, popis a komentáře — ne záznam. Průměrně vypadající video s čistou, strukturovanou textovou vrstvou porazí krásné video, které je pro crawler neprůhledné.

## Anatomie

Postupuj v pořadí podle páky:

### 1. Přepis (skutečný obsah)

Tohle model skutečně čte. Optimalizuj *mluvené slovo*:

- **Na otázky odpovídej celými větami, které jdou vytáhnout.** „Pět kroků k vytvoření SOP je…“ se extrahuje čistě; rozvláčná odpověď rozprostřená do tří odboček ne.
- Klíčové odpovědi si před natáčením napiš nebo osnuj, aby každá hlavní otázka dostala jasnou, strukturovanou mluvenou odpověď na jednom místě.
- Důležité pojmy řekni nahlas — název produktu, kategorii, entity, se kterými chceš být spojován. Pokud jsou jen na slajdu, model je možná nikdy neuvidí.

### 2. Přesné titulky

Automatické titulky jsou chaotické — špatně slyšené názvy produktů, žádná interpunkce, rozbité věty — a pokud je neopravíš, model čte právě je. Nahraj vyčištěné titulky (nebo aspoň oprav ty automaticky generované). U češtiny je to ještě důležitější: automatické titulky v ní chybují častěji než v angličtině. Je to nejlevnější oprava na seznamu.

### 3. Titulek ve tvaru otázky

Modely porovnávají titulek s promptem uživatele. „Jak vytvořit SOP, se kterými vaše firma poroste“ pokaždé porazí chytrý titulek. Otázku nebo úkol dej na začátek; branding nech na kanál.

### 4. Kapitoly a časové značky

Kapitoly umožní modelu (i divákům) skočit přímo na odpověď. Struktura = extrahovatelnost: každý název kapitoly je další označené, vytažitelné tvrzení o tom, co video pokrývá. Názvy kapitol sjednoť s dílčími otázkami, které lidé skutečně kladou.

### 5. Strukturovaný popis bohatý na klíčová slova

Klíčové body videa zopakuj v popisu *jako text* — krátké shrnutí, pak odrážkový seznam toho, co video pokrývá, pak odkazy na zdroje. Posílí to téma a entity v prostém procházitelném textu a dá modelu druhou, čistší kopii odpovědi.

### 6. Připnutý komentář se shrnutím

Další vytažitelný textový blok: připni komentář s hlavní odpovědí v číslovaných krocích a klíčovými odkazy. Je indexovaný, strukturovaný a obstojí, i když diváci popis nikdy neotevřou.

### 7. Náhledový obrázek a zapojení

Zapojení LLM přímo nečtou, ale pohání signály sledovanosti, které zvedají řazení na YouTube — a řazení na YouTube ovlivňuje, co AI systémy zobrazují a citují. Úkolem náhledu je proklik; úkolem textové vrstvy je citace.

## Checklist před publikací

- [ ] Titulek má tvar otázky nebo úkolu a odpovídá skutečnému dotazu
- [ ] Klíčové odpovědi vysloveny jako celé, strukturované výroky
- [ ] Titulky nahrány nebo opraveny (názvy produktů napsané správně)
- [ ] Přidány kapitoly pojmenované podle dílčích otázek
- [ ] Popis zopakuje klíčové body textem s odrážkovým rozpadem
- [ ] Připnutý komentář nese shrnutí + odkazy
- [ ] Důležité entity (značka, kategorie, produkt) vysloveny *i* napsány

## Poznatky z praxe (září 2026)

- **Laťka pro citaci může být nízko.** Při živé kontrole bylo 8 dní staré video s méně než 100 zhlédnutími prvním zdrojem citovaným v Google AI Overview pro „best email marketing software“. Čerstvá, dobře označená videa na hlavní termíny stojí za otestování.
- **Dema nedávejte za registraci.** Produktová dema publikujte veřejně s titulky začínajícími klíčovým slovem („Demo softwaru pro [kategorii] – [značka]“), místo abyste je zamykali za formulář.
- **Sponzorovaná videa tvůrců se těžko přiřazují.** Praktici uvádějí 20–40 tis. USD za sponzorované video a žádný spolehlivý způsob, jak doložit návratnost. Rozpočtuj je s plánem atribuce (pole vyplňované zákazníkem v [citations-vs-recommendations.md](citations-vs-recommendations.md)), nebo vůbec. U spoluprací s tvůrci v ČR nezapomeň na jasné označení reklamy (#reklama/#spolupráce).

## Související

- Stejná logika „modely čtou textovou vrstvu“ platí pro podcasty: epizody se přepisují a poznámky k dílům se publikují, takže hostování v podcastech je získané médium, které se v odpovědích AI sčítá — viz reference k přípravě hosta v podcastu ve skillu `public-relations`.
- K samotné produkci videí viz skill `video`.

---

*Vzor anatomie od Rosse Simmondse / Foundation Inc. („The Anatomy of a YouTube Video AI Cites“, 2026), zhuštěno a rozšířeno s uvedením zdroje.*
