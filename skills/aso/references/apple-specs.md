# Apple App Store — oficiální specifikace a zásady

Všechna data z developer.apple.com k březnu 2026.

## Limity znaků

| Pole                   | Limit            | Indexuje se pro vyhledávání?      | Poznámky                                                    |
| ----------------------- | ---------------- | ------------------------ | -------------------------------------------------------- |
| Název aplikace                | 30 znaků (min. 2) | Ano                      | Musí být jedinečný; žádné ochranné známky, názvy konkurentů, ceny |
| Podtitulek                | 30 znaků         | Ano                      | Žádná neověřitelná tvrzení                                   |
| Klíčová slova                | 100 znaků        | Ano (skryté)             | Čárky, mezi výrazy bez mezer                          |
| Popis             | 4 000 znaků      | **Ne**                   | Jen prostý text, bez HTML                                 |
| Propagační text        | 170 znaků        | **Ne** (Apple potvrdil) | Lze měnit bez nové verze                            |
| Co je nového              | 4 000 znaků      | Ne                       | Povinné u všech verzí po první                    |
| Název nákupu v aplikaci                | 35 znaků         | Ano                      | Zobrazuje se ve vyhledávání                                        |
| Popis nákupu v aplikaci         | 55 znaků         | Ne                       |                                                          |
| Název události v aplikaci       | 30 znaků         | Ano                      | Povinný Title Case                                      |
| Krátký popis události v aplikaci | 50 znaků         | Ano                      | Sentence case                                            |
| Dlouhý popis události v aplikaci  | 120 znaků        | Ne                       | Sentence case                                            |

**Pole klíčových slov: počítej se 100 znaky na lokalizaci.** Stránka nápovědy
Applu uvádí „až 100 bajtů“, ale validátor App Store Connect počítá znaky:
100znakový korejský řetězec (asi 270 bajtů v UTF-8) se uloží a 102 znaků odmítne
s hláškou „Keywords for Korean cannot be longer than 100 characters“ (pozorováno
v prosinci 2026). Čínské, japonské, korejské a arabské stránky tak mají celých
100 znaků, ne třetinu. Totéž platí pro češtinu: znaky s diakritikou limit
nezkracují. Před odesláním zkontroluj zbývající počet v App Store Connect,
protože Apple může kteroukoli stranu změnit.

Pravidla Title Case / Sentence case pro události se týkají angličtiny; v češtině piš s velkým písmenem jen na začátku a u vlastních jmen.

## Specifikace screenshotů

| Zařízení           | Povinné?     | Počet | Rozměry (na výšku)      |
| ---------------- | ------------- | ----- | -------------------------- |
| 6,9" iPhone      | **Povinné**  | 1–10  | 1260 x 2736                |
| 13" iPad         | **Povinné**  | 1–10  | 2064 x 2752                |
| Mac              | Pokud se týká | 1–10  | Až 2880 x 1800 (16:10)  |
| Apple Watch      | Pokud se týká | 1–10  | Liší se podle modelu            |
| Apple TV         | Pokud se týká | 1–10  | 1920 x 1080 nebo 3840 x 2160 |
| Apple Vision Pro | Pokud se týká | 1–10  | 3840 x 2160                |

- Formáty: JPEG, PNG
- Apple automaticky zmenšuje z povinných základních velikostí pro menší zařízení

## Specifikace náhledového videa aplikace

- **Počet:** Až 3 na aplikaci
- **Délka:** 15–30 sekund
- **Max. velikost souboru:** 500 MB
- **Kodeky:** H.264 (10–12 Mbps, až 30 fps) nebo ProRes 422 HQ
- **Zvuk:** Stereo, 256 kbps AAC nebo PCM, 44,1/48 kHz
- **Formáty:** .mov, .m4v, .mp4
- **Chování:** Na stránce produktu se přehrává automaticky bez zvuku (iOS 11+)

## Custom Product Pages (CPP)

- **Max.:** 70 dalších stránek (plus 1 výchozí)
- **Lze upravit:** Screenshoty, propagační text, náhledy aplikace, deep linky (iOS 18+)
- **Klíčová slova:** Každá kombinace klíčových slov musí být jedinečná pro jednu CPP
- **Kontrola:** Odesílá se do App Review nezávisle na aktualizacích aplikace
- **Organické vyhledávání:** CPP se od července 2025 zobrazují v organických výsledcích vyhledávání
- **Výkon:** +2,5 procentního bodu u návštěv z organického vyhledávání oproti výchozí stránce; napříč veškerou návštěvností CPP je průměrný nárůst u aplikací +5,9 % (viz [benchmarks.md](benchmarks.md))

## Product Page Optimization (A/B testování)

- **Varianty:** Až 3 vs. originál
- **Lze testovat:** Ikony aplikace, screenshoty, náhledová videa
- **NELZE testovat:** Název, podtitulek, popis, klíčová slova
- **Souběžné testy:** 1 na aplikaci
- **Max. délka:** 90 dní
- **Omezení ikon:** Všechny varianty ikony musí být v publikovaném binárním souboru aplikace
- **Spolehlivost:** Apple doporučuje práh 90 % (bayesovská metoda)
- Jakmile test začne, **nelze ho upravit**

## Události v aplikaci

- **Max. schválených:** 15 v App Store Connect najednou
- **Max. publikovaných:** 10 v App Store současně
- **Max. délka:** 31 dní na událost
- **Propagace před událostí:** Až 14 dní před začátkem
- **Typy odznaků:** Challenge, Competition, Live Event, Major Update, New Season, Premiere, Special Event

**Obrázek karty události:** 16:9, min. 1920x1080, max. 3840x2160
**Obrázek detailu události:** 9:16, min. 1080x1920, max. 2160x3840

**Nevhodné:** Opakující se denní úkoly, cenové akce bez nového obsahu, obecné kampaně na povědomí.

## Hodnocení a recenze

- **SKStoreReviewController:** Max. 3 výzvy za 365 dní
- Frekvenci zobrazení řídí systém (může zobrazit méně než 3)
- K žádosti o recenzi nepoužívej vlastní tlačítka
- Vývojáři mohou v App Store Connect odpovídat na všechny recenze
- Souhrnné hodnocení je specifické pro danou zemi

## Důvody zamítnutí metadat (App Review Guidelines)

| Zásada | Důvod zamítnutí                                                         |
| --------- | ------------------------------------------------------------------------- |
| 2.3.1     | Skryté funkce, zavádějící marketing, nepravdivé ceny                      |
| 2.3.2     | Neuvedení nákupů v aplikaci v popisu/screenshotech                            |
| 2.3.3     | Screenshoty, které neukazují používání aplikace (jen úvodní obrazovka/přihlášení)                |
| 2.3.4     | Náhledová videa s obsahem, který není z aplikace                                      |
| 2.3.5     | Zvolená špatná kategorie                                                   |
| 2.3.7     | Nacpávání klíčových slov: ochranné známky, názvy konkurentů, ceny, irelevantní výrazy |
| 2.3.8     | Metadata nevhodná pro všechna publika (musí odpovídat hodnocení 4+)             |
| 2.3.10    | Názvy/obrázky jiných platforem (Android atd.) v metadatech                  |
| 2.3.12    | Obecné „Co je nového“ u významných změn                                |
| 2.3.13    | Nepřesná metadata událostí v aplikaci                                          |

Zdroje: developer.apple.com/app-store/product-page/,
developer.apple.com/app-store/search/,
developer.apple.com/app-store/review/guidelines/
