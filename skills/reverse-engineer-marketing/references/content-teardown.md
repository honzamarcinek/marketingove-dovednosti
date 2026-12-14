# Rozbor obsahu, kanál po kanálu

Fáze 6 v plném rozsahu: jak zjistit, co mají nejlepší příspěvky firmy společného, a proměnit to ve vzorce, které může uživatel znovu použít. Pokrývá to, co firma publikuje. Co o ní říkají ostatní, patří do řádku sociálních sítí a tvůrců ve fázi 2.

## Obsah
- Výběr vzorku
- Rozdělení na třetiny
- Čtení obrázků
- Kontrolní seznamy podle kanálů
- Výstup
- Kontaktní archy

---

## Výběr vzorku

- **Účty:** jen účty prolinkované z webu cíle nebo účty, jejichž bio odkazuje zpět. Osobní účty zakladatelů se počítají, když na ně odkazuje web nebo tisk.
- **Období:** až 100 příspěvků z posledních 180 dní na kanál. Ulož je do `teardowns/<target>/<channel>/posts.csv` s datem stažení.
- **Doba ustálení:** vynech příspěvky mladší 10 dní. Jejich čísla se ještě hýbou.
- **Zdroj:** ScrapeCreators nebo sociální actory Apify (viz [data-sources.md](data-sources.md)). LinkedIn se čte ručně.

| Kanál | Každý příspěvek hodnoť podle |
|---|---|
| YouTube | Zhlédnutí (dlouhá videa a Shorts hodnoť zvlášť) |
| TikTok | Zhlédnutí, při shodě rozhodují uložení a sdílení |
| Instagram | Lajky + komentáře (u reels zhlédnutí, pokud jsou k dispozici) |
| X | Zobrazení |
| LinkedIn | Reakce + komentáře |
| Reddit | Skóre |

## Rozdělení na třetiny

Pomocí kódu seřaď příspěvky v rámci jednoho kanálu a rozděl je na třetiny. Porovnej horní třetinu s dolní a prostřední vynech, protože rozmazává kontrast. Nikdy neporovnávej skóre napříč kanály: slabý TikTok často překoná silný příspěvek na LinkedInu.

Méně než 24 ustálených příspěvků na kanálu → vypiš je s jejich čísly a žádný vzorec nevyhlašuj.

## Čtení obrázků

Stáhni náhled, obálku nebo první slide každého příspěvku z horní třetiny a odpovídajícího počtu příspěvků z dolní třetiny, vše v jedné dávce. Odkazy na média na TikToku a Instagramu expirují během hodin. Každý soubor otevři dřív, než ho popíšeš.

- Co obrázek ukazuje, je **Observed**. Proč by mohl fungovat, je **Inferred**.
- Soubor, který se nestáhl, je „nepřečtený“. Nikdy nepopisuj obrázek podle popisku nebo titulku.

## Kontrolní seznamy podle kanálů

### YouTube
- **Titulek:** počet slov, číslo nebo částka, první osoba, otázka, závorky nebo štítek, slib
- **Náhled:** obličej a jeho výraz, text v náhledu (počet slov), produkt nebo výsledek, rozdělení nebo před/po, dominantní barva, logo
- **Dvojice:** opakuje náhled titulek, nebo přidává druhou myšlenku?
- **Formát:** Shorts vs. dlouhé video, délka, série nebo jednorázovky

### TikTok
- **Obálka:** který snímek a jeho text
- **Úvod:** první řádek popisku a text na obrazovce v prvních vteřinách
- **Formát:** mluvící hlava, záznam obrazovky, slideshow, scénka, green screen, duet nebo stitch
- **Zvuk:** trendový, nebo originální
- Délka, počet hashtagů, rytmus publikování

### Instagram
- **Mix:** reels vs. karusely vs. jednotlivé obrázky a co vítězí
- **Obálka nebo první slide:** velikost titulku, počet slov, šablona
- **Karusely:** počet slidů a o co žádá poslední slide
- **Popisek:** řádek zobrazený před „více“
- **Mřížka profilu:** opakující se barvy, písmo, rámečky, umístění loga

### X
- **První řádek** zobrazený před „Zobrazit více“ a celková délka
- **Vlákno, nebo samostatný příspěvek**
- **Média:** žádná, screenshot produktu, graf nebo karta s metrikou, video, meme
- **Účet:** zakladatel vs. značka a který funguje lépe
- Zda nejlepší příspěvky sdílejí čísla (tržby, uživatele, růst)

### LinkedIn
- **První dva řádky** zobrazené před „zobrazit více“
- **Formát:** jen text, obrázek, dokumentový karusel, video
- Lidé vs. produkt ve vizuálech
- Firemní stránka vs. příspěvky zaměstnanců a zda příspěvky zaměstnanců odpovídají reklamám firmy na LinkedInu

### Reddit
- **Vzorec titulku:** otázka, příběh, „Postavil jsem…“
- Subreddity, textové vs. odkazové příspěvky
- Zda účet uvádí, pro koho pracuje

## Výstup

Pro každý kanál:

- **Co mají vítězové společného:** tři až pět znaků, každý spočítaný pro obě třetiny („7 z 10 nejlepších náhledů ukazuje obličej, u nejhorších 1 z 10“). Počty jsou Observed; důvod je Inferred.
- **Styl značky:** co platí napříč všemi příspěvky: pojmenované barvy s hex hodnotami odečtenými z obrázků, písmo, šablony, umístění loga, opakující se série.
- **Vzorce:** dvě nebo tři šablony k vyplnění za nejlepšími titulky, obálkami nebo úvody, každá s jedním skutečným příkladem, např. „[Počet] [publikum] používá [produkt] k [výsledek]. Takhle na to jdou.“
- **Co se změnilo:** před vs. po inflexním bodu, kde to data umožňují.

Rozbor toho, proč se rozšířil jeden konkrétní příspěvek, najdeš v rámci reverse engineeringu ve skillu **social**.

## Kontaktní archy

Pro každý kanál jeden obrázek s horní třetinou v jednom řádku a vzorkem z dolní třetiny v řádku pod ním, každý označený skóre a datem. Je to nejrychlejší způsob, jak může někdo ověřit tvrzený vzorec. Sestav ho ze stažených souborů, například filtrem `tile` v ffmpeg, a prolinkuj ho ve výstupu.
