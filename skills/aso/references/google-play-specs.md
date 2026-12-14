# Google Play Store — oficiální specifikace a zásady

Všechna data ze support.google.com a developer.android.com k březnu 2026.

## Limity znaků

| Pole             | Limit       | Indexuje se?               | Poznámky                                 |
| ----------------- | ----------- | ---------------------- | ------------------------------------- |
| Název aplikace         | 30 znaků    | Ano (nejsilnější signál) | V září 2021 sníženo z 50          |
| Krátký popis | 80 znaků    | Ano                    | Viditelný bez rozbalení             |
| Úplný popis  | 4 000 znaků | **Ano (výrazně)**      | NLP od Googlu indexuje celý text        |
| Název vývojáře    | 64 znaků    | Částečně                | Stejná omezení emoji/velkých písmen jako u názvu |

## Zakázané v metadatech (vynucováno od září 2021)

**Název, ikona, název vývojáře:**

- Emoji, emotikony, opakované speciální znaky
- VELKÁ PÍSMENA (pokud nejde o registrovanou značku)
- Výkonnostní tvrzení: „top“, „nejlepší“, „#1“, „zdarma“, „bez reklam“
- Zavádějící údaje o výkonu v obchodě nebo doporučení
- Výzvy k akci: „aktualizujte teď“, „stáhněte teď“

**Krátký popis:**

- Stejná výkonnostní tvrzení jako u názvu
- Výzvy k akci
- Reference bez uvedení autora

**Screenshoty, hlavní obrázek, video:**

- Časově omezené slogany
- Výzvy k akci („Stáhněte teď“, „Hrajte teď“)
- Musí autenticky ukazovat funkce aplikace

## Specifikace screenshotů

| Zařízení     | Min.   | Max.   | Poměr stran | Min. rozlišení | Max. delší strana |
| ---------- | ----- | ----- | ------------ | -------------- | ------------- |
| Telefon      | **2** | **8** | 9:16 nebo 16:9 | 320 px na kterékoli straně | 3 840 px       |
| 7" tablet  | 4     | 8     | 9:16 nebo 16:9 | 1 080 px kratší strana  | 7 680 px       |
| 10" tablet | 4     | 8     | 9:16 nebo 16:9 | 1 080 px kratší strana  | 7 680 px       |
| Chromebook | 4     | 8     | 9:16 nebo 16:9 | 1 080 px kratší strana  | 7 680 px       |
| Wear OS    | 1     | 8     | **1:1**      | 384x384        | 3 840 px       |
| Android TV | 1     | 8     | **16:9**     | 1 920x1 080    | 3 840 px       |

- **Doporučená velikost pro telefon:** 1080x1920 (na výšku)
- **Formát:** JPEG nebo 24bitové PNG (bez alfa kanálu)
- **Max. velikost souboru:** 8 MB každý

**Poznámka:** Google Play má maximum 8 screenshotů na zařízení, ne 10 jako Apple.

## Hlavní obrázek (feature graphic)

- **Rozměry:** 1024 x 500 px (přesně, povinné)
- **Formát:** JPEG nebo 24bitové PNG (bez alfa kanálu)
- Zobrazuje se nahoře na stránce aplikace a v doporučených umístěních

## Ikona aplikace

- **Rozměry:** 512 x 512 px
- **Formát:** 32bitové PNG (s alfa kanálem)
- **Max. velikost souboru:** 1 024 KB
- **Tvar:** Plný čtverec (Google automaticky aplikuje zaoblení rohů 30 %)
- **Zakázáno:** Tvrzení o pozicích, počty stažení, text o akcích, emoji

## Náhledové video

- **Formát:** URL na YouTube (veřejné nebo neveřejné)
- **Délka:** Doporučeno 30 sekund až 2 minuty
- Bez reklam, bez monetizace, musí jít vložit, nesmí mít věkové omezení
- **Přehrávání:** Může se automaticky přehrávat v rámci stránky bez zvuku až 30 sekund, podle zařízení, nastavení uživatele, sítě a umístění. Když automatické přehrávání není k dispozici, zobrazí se tlačítko přehrát.
- **Kreativa:** Ukaž skutečné používání aplikace a hlavní přínos hned na začátku, s vizuály srozumitelnými i bez zvuku. Nepředpokládej, že se každému návštěvníkovi video automaticky spustí nebo že ho dokouká celé. České titulky přímo ve videu pomohou, protože většina lidí ho uvidí bez zvuku.
- **Měření:** Míra ručního spuštění nezahrnuje automatické přehrání; než rozhodneš, zda se video vyplatí, použij experimenty se stránkou a vlastní data o konverzi.

Zdroj: [Google Play preview asset guidelines](https://support.google.com/googleplay/android-developer/answer/9866151).

## Store Listing Experiments (A/B testování)

- **Varianty:** Až 3 na experiment (plus kontrolní)
- **Lze testovat:** Ikona, hlavní obrázek, screenshoty, video, krátký popis, úplný popis
- **Souběžně:** Nelze spustit víc než 1 experiment s výchozí grafikou současně
- **Publikum:** Jen přihlášení uživatelé Google Play
- **Metriky:** Noví instalující + udržení noví instalující (retence 1. den)
- **Délka:** Nech běžet aspoň 7 dní (rozdíly mezi pracovními dny a víkendem)
- **Lokalizace:** Testuj až v 5 jazycích současně
- **Český trh:** Při menší návštěvnosti počítej s delší dobou do průkazného výsledku; testuj výrazné rozdíly, ne drobnosti

## Custom Store Listings

- **Max.:** 50 na aplikaci (100 pro partnery Play)
- **Lze upravit:** Název, krátký/úplný popis, ikona, screenshoty, hlavní obrázek, video
- **Cílení:** Země/region, předregistrace, stav instalace, kampaně Google Ads, neaktivní/odešlí uživatelé (28+ dní)
- **Novinka 2025:** Gemini AI v Play Console automaticky generuje texty pro CSL (u českých textů je vždy zkontroluj ručně)

## Propagační obsah (LiveOps)

| Typ              | Popis                    | Délka             |
| ----------------- | ------------------------------ | -------------------- |
| Nabídky            | Slevy, věci zdarma, balíčky | Až 28 dní        |
| Události            | Časově omezené události v aplikaci     | Musí mít časový limit |
| Velká aktualizace      | Významné nové funkce       | Max. 1 týden           |
| Crossover (hry) | Spolupráce napříč hrami/IP    | Liší se               |

- Odešli **4+ dny** před začátkem (standardní kontrola)
- Při žádosti o zařazení mezi doporučené odešli **14+ dní** předem
- **Dopad:** „Více než dvojnásobek akvizic z procházení během zařazení mezi doporučené“ (oficiálně Google)
- V ČR: u nabídek se slevou platí pravidla zákona o ochraně spotřebitele pro uvádění slev

## Android Vitals — prahy pro pozice

Aplikace, které tyto prahy překročí, mají **sníženou viditelnost** ve vyhledávání a doporučeních.

| Metrika                       | Celkový práh | Práh na zařízení |
| ---------------------------- | ----------------- | -------------------- |
| Míra pádů vnímaných uživatelem    | **1,09 %**         | 8 %                   |
| Míra ANR vnímaných uživatelem      | **0,47 %**         | 8 %                   |
| Nadměrné částečné wake locky | 5 %                | N/A                  |

**Důsledky:** Snížená viditelnost ve vyhledávání, varovné štítky na stránce aplikace, upozornění na kvalitu pro uživatele před instalací.
**Náprava:** Google kontroluje denně pomocí klouzavého 28denního průměru.

## Pozice ve vyhledávání — oficiální faktory

Google potvrzuje, že pozice ovlivňují:

1. **Relevance metadat** — Největší váhu má název. NLP prochází název + krátký popis + úplný popis.
2. **Kvalita aplikace** — Android Vitals (míra pádů/ANR)
3. **Hodnocení a recenze** — Hvězdičkové hodnocení + text recenzí. 85 % doporučených aplikací má 4,0+
4. **Objem a rychlost instalací** — Celkové instalace + denní/týdenní frekvence
5. **Zapojení a retence** — Frekvence relací, délka, míra retence
6. **Frekvence aktualizací** — Pravidelné aktualizace signalizují aktivní údržbu
7. **Lokalizace** — Regionální přizpůsobení klíčových slov/vizuálů. 59 % amerických aplikací lokalizuje názvy.

Zdroje: support.google.com/googleplay/android-developer/answer/4448378,
support.google.com/googleplay/android-developer/answer/9898842,
developer.android.com/topic/performance/vitals
