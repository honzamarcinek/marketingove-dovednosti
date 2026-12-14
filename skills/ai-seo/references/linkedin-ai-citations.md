# Obsah na LinkedInu, který AI cituje

LinkedIn patří k nejcitovanějším doménám u profesních a B2B dotazů. Která část LinkedInu se ale cituje, silně závisí na vyhledávači a mix se během roku 2026 výrazně posunul. Každé číslo tady ber jako datovaný snímek a ověř si vlastní prompty.

## Obsah
- Která plocha, který vyhledávač
- Kdo smí co procházet
- Co dělá obsah na LinkedInu citovatelným
- Trvanlivost
- Rizika
- Checklist
- Zdroje

---

## Která plocha, který vyhledávač

| Vyhledávač | Co z LinkedInu cituje (2026) |
|---|---|
| **ChatGPT** | Přesunul se od článků Pulse k příspěvkům z feedu. Data Ahrefs ukazují mezi květnem a říjnem 2026 pokles citací `/pulse/` v ChatGPT o ~86 % a nárůst `/posts/` o ~74 %, s celkovým poklesem LinkedInu o ~36 % při změně načítání v polovině srpna, která zasáhla i Reddit |
| **Perplexity** | Největší absolutní počet citací LinkedInu ve vzorku OtterlyAI i v našem výtahu z Ahrefs, přičemž v Ahrefs mají největší podíl firemní stránky. (Semrush, který měří podíl odpovědí, jež LinkedIn vůbec citují, ho u Perplexity naměřil nižší než u ChatGPT nebo AI Mode, takže pořadí závisí na metrice) |
| **Copilot** | Cituje LinkedIn hodně a čím dál víc (citace se mezi květnem a říjnem 2026 více než zdvojnásobily, ~6,5× víc než jeho citace Redditu). Objevují se Pulse i příspěvky |
| **Google AI Overviews / AI Mode** | Citovány příspěvky i Pulse, plus firemní stránky |
| **Gemini** | LinkedIn necituje skoro nikdy (~0 ve třech samostatných datasetech). Na LinkedIn kvůli viditelnosti v Gemini nespoléhej |
| **Claude** | Jeho vyhledávací crawler má povolené články, příspěvky, profily i firemní stránky; zveřejněných dat o citacích je málo |

**Co to znamená:**
- Publikuj obojí: příspěvky ve feedu pro ChatGPT, dlouhé články pro Perplexity, Copilot a AI funkce Googlu.
- Udržuj firemní stránku i profily lidí. Perplexity cituje nejvíc firemní stránky; ChatGPT a AI Mode cituje hlavně jednotlivé členy.
- Kolaborativní články (`/advice/`) vynech. Dnes se prakticky necitují.

**Náš snímek z Ahrefs** (citace URL linkedin.com v datech AI odpovědí v Ahrefs, staženo 2. 10. 2026; sada promptů se v čase mění, takže ber jako orientační):

| Cesta | ChatGPT, 1. května | ChatGPT, nyní | Perplexity | AI Overviews | AI Mode | Copilot | Gemini |
|---|---|---|---|---|---|---|---|
| Celý linkedin.com | 239 tis. | 185 tis. | 787 tis. | 352 tis. | 292 tis. | 154 tis. (65 tis. v květnu) | ~0,7 tis. |
| Články `/pulse/` | 22,7 tis. | 3,3 tis. | 84 tis. | 43 tis. | 51 tis. | 23 tis. | ~0 |
| `/posts/` | 17,7 tis. | 30,8 tis. | 133 tis. | 62 tis. | 55 tis. | 18 tis. | 0 |
| `/company/` | — | — | 474 tis. | 51 tis. | 41 tis. | 15 tis. | — |
| Profily `/in/` | — | — | 103 tis. | 12 tis. | 13 tis. | 15 tis. | — |

---

## Kdo smí co procházet

robots.txt LinkedInu (ověřeno 2. 10. 2026):

| Crawler | Články, příspěvky, profily, firemní stránky |
|---|---|
| Googlebot, Bingbot | Povoleno |
| OAI-SearchBot (vyhledávání ChatGPT), Claude-SearchBot | Povoleno |
| GPTBot, ChatGPT-User, ClaudeBot, Claude-User, PerplexityBot, Perplexity-User, Google-Extended, CCBot | Blokováno |

ChatGPT a Claude tedy můžou LinkedIn citovat ze svých vyhledávacích indexů, ale jejich živí agenti typu „jdi si přečíst tuhle stránku“ ho načíst nemůžou. Perplexity cituje LinkedIn nejvíc, přestože jsou oba jeho boti blokovaní, pravděpodobně přes jiný index.

**Zkontroluj své články na `noindex`.** Zdá se, že LinkedIn některým článkům Pulse dává noindex, údajně u účtů s málo sledujícími nebo nízkým zapojením, a jen pro crawlery, takže přihlášený autor to nikdy neuvidí (jeden malý test, n=3). U každého crawleru, na kterém ti záleží, zkontroluj meta tag robots i hlavičku `X-Robots-Tag` ve finální odpovědi:

```bash
URL=https://www.linkedin.com/pulse/your-article-slug
for UA in Googlebot bingbot OAI-SearchBot; do
  echo "== $UA"
  curl -sIL -A "$UA" "$URL" | grep -iE '^(HTTP/|x-robots-tag)'
  curl -sL -A "$UA" "$URL" | grep -ioE '<meta[^>]+name="(robots|googlebot|bingbot)"[^>]*>'
done
```

`noindex` na kterémkoli z těch míst pro daný crawler znamená, že index toho vyhledávače článek pravděpodobně mít nebude. Chybějící tag ale není důkaz, že je zaindexovaný; potvrď to hledáním `site:`.

---

## Co dělá obsah na LinkedInu citovatelným

**Podloženo nezávislými daty:**
- **Na zapojení skoro nezáleží.** Lajky a komentáře s citacemi téměř nekorelují. Medián citovaného příspěvku má 15–25 reakcí; příspěvek se 100 reakcemi je citován zhruba stejně často jako s 10 000.
- **Na počtu sledujících záleží málo.** Citováni jsou i autoři s méně než 500 sledujícími a asi polovina citací pochází od autorů s méně než 10 tis.
- **Původní obsah před sdíleným.** Asi 95 % citovaných příspěvků je původních.
- **Něco nauč.** Většina citovaných příspěvků sdílí znalosti nebo rady.
- **Pravidelnost.** Asi 75 % autorů citovaných příspěvků publikovalo v předchozích čtyřech týdnech 5 a vícekrát.
- **Délka.** Citované články mají většinou 500–2 000 slov; citované příspěvky většinou 50–300 slov.
- **Čerstvost.** Asi polovina citovaného obsahu je mladší než tři měsíce.

**Kauzální model dodavatele (Scrunch, ~4 tis. příspěvků, ber jako orientační):** technické detaily (+77 %), jmenované entity jako nástroje, firmy a lidé (+33 %) a specializované téma (+18 %) citace zvyšovaly. Tučný nebo kurzivní text přes Unicode (−58 %) a „odkaz v komentáři“ (−31 %) snižovaly citace samotného příspěvku. Studie se týká ChatGPT a zjistila také, že odkaz v komentáři může pomoct k citaci odkazované stránky, takže pokud chceš citace pro vlastní web, jde o kompromis.

**Uvedeno platformou (průvodce LinkedInu, březen 2026):** články o 800–1 200 slovech, příspěvky o 200–300 slovech, publikovat 2–3krát týdně. Průvodce také naznačuje, že pomáhá 3 000+ sledujících a 10+ komentářů, což nezávislá data výše nepodporují.

**Mechanika:**
- První slova příspěvku se stanou jeho URL slugem, takže cílovou frázi dej na začátek. (U češtiny počítej s tím, že diakritika se ve slugu odstraní nebo zakóduje.)
- Články strukturuj jako blogový obsah: jasné nadpisy, přímá odpověď brzy, konkrétní čísla a jména.

---

## Trvanlivost

- U konkrétních promptů s nízkou konkurencí můžou být citace trvalé. Šest článků Pulse jedné B2B autorky bylo u specializovaného promptu citováno v 54–86 % z 28 sledovaných běhů během ~20 týdnů (Kaleigh Moore, září 2026, anekdota).
- Na úrovni platformy jsou volatilní. Jedna studie s pevnými prompty naměřila pokles podílu LinkedInu v odpovědích AI o ~65 % mezi únorem a červencem 2026, zatímco jiné naměřily ve stejných měsících jeho růst na Perplexity. Sleduj podle vyhledávače a nedávej veškeré úsilí o třetí strany do LinkedInu (viz sekce o volatilitě v [agent-readiness.md](agent-readiness.md)).

---

## Rizika

- **Žádná kontrola nad kanonickou URL.** LinkedIn u článků nastavuje vlastní canonical, takže úplné znovupublikování blogového článku konkuruje vaší vlastní stránce. Nejdřív publikuj na svém webu, pak zveřejni upravenou verzi (přepiš podstatnou část) nebo shrnutí s odkazem zpět.
- **Nevlastníš ho.** O indexaci rozhoduje LinkedIn, může článkům dát noindex a mění formáty. Ve výchozím stavu může být obsah členů z USA použit k trénování modelů LinkedInu a Microsoftu (pro členy z EU/EHP platí od listopadu 2025 obdobné výchozí nastavení s možností opt-outu — ověř si aktuální stav v nastavení účtu).
- **Slepá skvrna Gemini.** Viditelnost postavená na LinkedInu se do Gemini nepřenese.

---

## Checklist

- [ ] V mixu jsou příspěvky ve feedu i dlouhé články, sladěné s vyhledávači, na kterých ti záleží
- [ ] Firemní stránka je kompletní a konzistentní se stránkou O nás (viz [positioning-and-consensus.md](positioning-and-consensus.md))
- [ ] Cílová fráze v prvních slovech příspěvku
- [ ] Původní, konkrétní, technický obsah se jmenovanými entitami; žádný tučný text přes Unicode; záměrně rozhodni, kam dáš odkaz (v příspěvku pomáhá příspěvku, v komentáři může pomoct cílové stránce)
- [ ] Články zkontrolované na `noindex` pro crawlery
- [ ] Blogové články publikované nejdřív na vlastním webu; verze pro LinkedIn upravená, ne duplikovaná
- [ ] Citace sledované podle vyhledávače, kontrolované znovu každý měsíc

---

## Zdroje

Vše datované; většina jsou studie dodavatelů, kteří provozují vlastní nástroje pro sledování, takže žádná není zcela neutrální.

- Profound, LinkedIn jako nejcitovanější doména u profesních dotazů (březen 2026): https://www.tryprofound.com/blog/linkedin-is-the-most-cited-domain-for-professional-queries-in-ai-search
- Semrush, studie viditelnosti LinkedInu v AI, 325 tis. promptů (březen 2026): https://www.semrush.com/blog/linkedin-ai-visibility-study/
- OtterlyAI, studie citací LinkedInu v AI vyhledávání, 1,31 mil. citací (červen 2026): https://otterly.ai/blog/linkedin-ai-search-citations-study/
- Cloro, články vs. příspěvky na LinkedInu (srpen–září 2026): https://cloro.dev/blog/linkedin-articles-vs-posts/
- Goodie, studie citací sociálních sítí v AI (září 2026): https://higoodie.com/blog/social-media-ai-citations-study-2026/
- Scrunch, příspěvky na LinkedInu a citace v ChatGPT (květen 2026): https://scrunch.com/blog/linkedin-posts-robots-cant-resist-what-data-says-about-chatgpt-citations
- Posun zdrojů ChatGPT v polovině srpna 2026 (Josh Bernstein, Something Inc., shrnuje data Promptwatch a Petra Labs; odkaz odstraněn poté, co web označil bezpečnostní skener). Pozorování platná k danému datu, s omezeními těchto studií: ChatGPT omezil citace Redditu a LinkedInu a víc citoval vlastní produktovou dokumentaci firem, centra nápovědy, stránky integrací a zápisy v marketplacech. Ponaučení, které platí i po srpnu: zdroje citací se rychle posouvají a liší se podle vyhledávače, takže viditelnost nestav na jedné platformě třetí strany; udržuj procházitelné, konkrétní a samostatně srozumitelné odpovědi na vlastním webu (ne za přihlášením ani v UI dostupném jen přes JavaScript); a doporučení značky sleduj odděleně od podílu citací, protože vyhledávač může změnit citované URL a přitom doporučovat stejné značky.
- Data AI odpovědí z Ahrefs podle cesty URL, stažená 2. 10. 2026 (orientační; sada promptů se v čase mění)
- robots.txt LinkedInu, staženo 2. 10. 2026; AEO průvodce LinkedInu (březen 2026)
