# Zdroje pro listening – šablona

Zkopíruj tento soubor do `.agents/listening-sources.md` ve svém projektu (nebo do `.claude/listening-sources.md`) a vyplň hranaté závorky. Claude ho čte při spuštění [postupu listeningu](listening.md).

Sekce, které nepoužíváš, smaž. Drž soubor krátký a aktuální – zastaralé zdroje jsou horší než žádné.

## Obsah

- [Co sledujeme](#co-sledujeme)
- [ICP (pro bodování)](#icp-pro-bodování)
- [Cílové účty](#cílové-účty)
- [Klíčová slova (signály záměru)](#klíčová-slova-signály-záměru)
- [Subreddity](#subreddity)
- [Uložená hledání (ručně / přes prohlížeč)](#uložená-hledání-ručně--přes-prohlížeč)
- [Nezapojovat se](#nezapojovat-se)
- [Poznámky pro Clauda](#poznámky-pro-clauda)

---

## Co sledujeme

**Značka / produkt:** [Název tvého produktu]
**Kategorie:** [např. „AI asistent pro psaní“, „GUI pro Postgres“]
**Cíl:** [např. „najít lidi, kteří odcházejí z Notionu“, „zapojovat se u zakladatelů B2B SaaS s 50–200 zaměstnanci“]

## ICP (pro bodování)

Používá ho [bodovací rubrika](listening.md#bodovací-rubrika) k posouzení souladu s ICP.

- **Role:** [např. „zakladatel, head of marketing, vedoucí marketing ops“]
- **Fáze firmy:** [např. „SaaS od seed po Series B, 10–200 zaměstnanců“]
- **Obor:** [např. „B2B SaaS, infrastruktura, devtools“]
- **Signály, že sedí:** [např. „píše o GTM, provozuje placené reklamy, nedávno získal investici“]

---

## Cílové účty

Zapojuj se u **každého** relevantního postu těchto účtů. Seznam drž na max. 20–50 účtech.

### LinkedIn (přes prohlížeč: použij jakýkoli dostupný nástroj pro prohlížeč)
- [Jméno] — `linkedin.com/in/handle`
- [Jméno] — `linkedin.com/in/handle`

### X / Twitter (přes prohlížeč)
- [@handle]
- [@handle]

### Reddit
- u/[username]
- u/[username]

### Bluesky
- [handle.bsky.social]

### Blogy / newslettery (RSS)
- [Název] — `https://example.com/feed/`
- [Název] — `https://example.substack.com/feed`

### YouTube kanály (RSS)
- [Název] — ID kanálu `UCxxxxxxxx`

---

## Klíčová slova (signály záměru)

Hledej napříč všemi platformami. Claude je v [denní smyčce](listening.md#denní-třídicí-smyčka) prožene Redditem, HN a Bluesky.

### Vysoký záměr (někdo nakupuje nebo přechází)
- `"alternative to [competitor]"`
- `"looking for a [category] tool"`
- `"recommend a [category]"`
- `"switching from [competitor]"`
- `"frustrated with [competitor]"`

### Signály problému (někoho něco bolí)
- `"[category] is so [bad/hard/expensive]"`
- `"why is [category] [problem]"`
- `"hate [pain point]"`

U českého publika přidej i české varianty (např. `"alternativa k [konkurent]"`, `"doporučíte [kategorie]"`).

### Zmínky o značce
- `"[your brand]"`
- `"[your brand misspelling]"`
- `"[your domain]"`

### Zmínky o konkurentech (sleduj jazyk přechodu)
- `"[competitor 1]"`
- `"[competitor 2]"`

---

## Subreddity

Stahují se přes Reddit JSON API v denní smyčce.

- r/SaaS
- r/Entrepreneur
- r/[tvoje nika, např. „marketing“, „devtools“]
- r/[příbuzná komunita]

---

## Uložená hledání (ručně / přes prohlížeč)

URL, které Claude otevírá v nástroji pro prohlížeč a prochází.

### LinkedIn Sales Navigator
- [Název hledání] — `https://linkedin.com/sales/search/people?...`

### LinkedIn (běžný)
- Hashtag postů — `https://linkedin.com/feed/hashtag/yourtopic/`

### Pokročilé hledání na X
- [Název hledání] — `https://x.com/search?q=...&f=live`

---

## Nezapojovat se

Ušetři si lítost.

- Účty známé zlomyslným zesměšňováním: [@handle], [@handle]
- Blokované značky / konkurenti, kteří udělají screenshot: [seznam]
- Témata, kterým se vyhnout: [politika, [ostré názory tvého zakladatele] apod.]

---

## Poznámky pro Clauda

- Na požadavek „dnešní top 10“ vypiš výstup ve formátu definovaném v [listening.md](listening.md#denní-třídicí-smyčka)
- Pro LinkedIn a X používej jakýkoli dostupný nástroj pro prohlížeč se session uživatele, až po kontrole rizika pro účet v [listening.md](listening.md#linkedin-a-x-použij-prohlížeč)
- Pro všechno ostatní používej curl recepty v [listening.md](listening.md#zdroje-a-jednoduché-nástroje-curl-recepty)
- Výchozí období zpětně: 24 h. Uživatel ho může změnit.
- Před publikováním se vždy zeptej – vypiš koncepty, uživatel je schválí a publikuje ručně
