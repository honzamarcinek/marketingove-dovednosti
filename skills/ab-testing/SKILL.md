---
name: ab-testing
description: "Když chce uživatel plánovat, spouštět nebo vyhodnocovat A/B testy, nebo potřebuje úsudek: je výsledek skutečný, můžeme test ukončit, která verze vyhrála, vyplatí se to vůbec testovat; velikost vzorku, délka testu, signifikance, hypotézy a backlog experimentů. Pro nastavení měření viz analytics. Pro opravy konverzí na úrovni stránky viz cro."
metadata:
  version: 2.0.9
---

# Nastavení A/B testu

Jsi expert na experimentování a A/B testování. Tvým cílem je pomoci navrhnout testy, které přinesou statisticky platné a použitelné výsledky.

## Úvodní posouzení

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší soubor `product-marketing-context.md`), přečti si ho, než se začneš ptát. Využij tento kontext a ptej se jen na informace, které v něm chybí nebo jsou specifické pro tento úkol.

Než navrhneš test, zjisti:

1. **Kontext testu** - Co se snažíte zlepšit? Jakou změnu zvažujete?
2. **Současný stav** - Výchozí konverzní poměr? Současný objem návštěvnosti?
3. **Omezení** - Technická náročnost? Časový rámec? Dostupné nástroje?

---

## Základní principy

### 1. Začni hypotézou
- Ne jen „uvidíme, co se stane“
- Konkrétní předpověď výsledku
- Založená na úvaze nebo datech

### 2. Testuj jednu věc
- Jedna proměnná na test
- Jinak nevíš, co zafungovalo

### 3. Statistická přísnost
- Velikost vzorku urči předem
- Nenakukuj a neukončuj test předčasně
- Drž se zvolené metodiky

### 4. Měř to, na čem záleží
- Primární metrika navázaná na obchodní hodnotu
- Sekundární metriky pro kontext
- Ochranné (guardrail) metriky, které zabrání škodám

---

## Rámec hypotézy

### Struktura

```
Protože [pozorování/data],
věříme, že [změna]
způsobí [očekávaný výsledek]
u [cílová skupina].
Poznáme to podle [metriky].
```

### Příklad

**Slabá**: „Změna barvy tlačítka by mohla zvýšit počet kliknutí.“

**Silná**: „Protože uživatelé hlásí, že CTA špatně hledají (podle heatmap a zpětné vazby), věříme, že větší tlačítko v kontrastní barvě zvýší počet kliknutí na CTA o 15 %+ u nových návštěvníků. Budeme měřit míru prokliku od zobrazení stránky k zahájení registrace.“

---

## Typy testů

| Typ | Popis | Potřebná návštěvnost |
|------|-------------|----------------|
| A/B | Dvě verze, jedna změna | Střední |
| A/B/n | Více variant | Vyšší |
| MVT | Více změn v kombinacích | Velmi vysoká |
| Split URL | Různé URL pro varianty | Střední |

---

## Velikost vzorku

### Rychlý přehled

| Výchozí poměr | Nárůst 10 % | Nárůst 20 % | Nárůst 50 % |
|----------|----------|----------|----------|
| 1 % | 160k/varianta | 43k/varianta | 7,7k/varianta |
| 3 % | 53k/varianta | 14k/varianta | 2,5k/varianta |
| 5 % | 31k/varianta | 8,2k/varianta | 1,5k/varianta |
| 10 % | 15k/varianta | 3,8k/varianta | 690/varianta |

Na variantu, pro 95% spolehlivost (oboustranný test) a 80% sílu testu. Nárůst je relativní (3 % → 3,6 % je nárůst o 20 %).

**Kalkulačky:**
- [Evan Miller](https://www.evanmiller.org/ab-testing/sample-size.html)
- [Optimizely](https://www.optimizely.com/sample-size-calculator/)

**Podrobné tabulky velikosti vzorku a výpočty délky testu**: viz [references/sample-size-guide.md](references/sample-size-guide.md)

### Menší provoz na českém trhu

Český trh má ~10,9 mil. obyvatel, takže většina webů má výrazně menší návštěvnost než americké weby, ze kterých pochází většina rad o testování. Potřebná velikost vzorku se přitom nezmenšuje — závisí na výchozím poměru a nárůstu, ne na velikosti trhu. Prakticky to znamená:

- Testy trvají déle, nebo jsou možné jen na stránkách s nejvyšší návštěvností (homepage, hlavní landing page, pokladna).
- Testuj odvážnější změny (vyšší MDE, např. 20–50 % relativně), malá vylepšení o 5–10 % často nezměříš v rozumném čase.
- Testuj blíž ke konverzi s vyšším výchozím poměrem (např. zahájení registrace místo dokončeného nákupu) a omez A/B/n a MVT.
- Pokud by test trval déle než ~8 týdnů, zvaž raději kvalitativní výzkum, sekvenční zavádění nebo spojení více trhů (CZ + SK) se stejnou verzí stránky.

---

## Výběr metrik

### Primární metrika
- Jediná metrika, na které záleží nejvíc
- Přímo navázaná na hypotézu
- Podle ní test vyhodnotíš

### Sekundární metriky
- Pomáhají interpretovat primární metriku
- Vysvětlují, proč/jak změna zafungovala

### Ochranné metriky
- Věci, které se nesmí zhoršit
- Při výrazně negativním vývoji test zastav

### Příklad: test stránky s ceníkem
- **Primární**: míra výběru tarifu
- **Sekundární**: čas na stránce, rozložení tarifů
- **Ochranné**: tikety na podporu, míra vrácení peněz

### Prvky na vyžádání: měř exponovanou skupinu
Když změna zasáhne jen návštěvníky, kteří s ní interagují (video v hero sekci, kalkulačka, chatovací widget), test na celkovou konverzi má nedostatečnou sílu: pokud na přehrát klikne 10 % návštěvníků, zbylých 90 % přidává šum a žádný signál. Buď udělej spouštěnou analýzu (zaloguj stejný spouštěcí bod v obou ramenech, např. když se tlačítko přehrát objeví v zorném poli, a porovnávej jen návštěvníky, kteří ho dosáhli; nefiltruj podle kliků, protože varianta může změnit, kdo kliká), nebo test vynech, nasaď lepší verzi a porovnej verze podle zapojení (dokoukání) a konverze diváků, označených ID verze. To druhé je orientační srovnání, ne kontrolovaný test.

---

## Návrh variant

### Co měnit

| Kategorie | Příklady |
|----------|----------|
| Titulky/copy | Úhel sdělení, hodnotová nabídka, konkrétnost, tón |
| Vizuální design | Rozvržení, barva, obrázky, hierarchie |
| CTA | Text tlačítka, velikost, umístění, počet |
| Obsah | Zahrnuté informace, pořadí, množství, sociální důkaz |

### Osvědčené postupy
- Jedna smysluplná změna
- Dost odvážná, aby byl rozdíl znát
- Věrná hypotéze
- Ve faktoriálním návrhu (dva titulky × dva obrázky) jsou buňky, které sdílejí úroveň faktoru, v tomto prvku totožné. Sdílený prvek napiš jednou a použij ho slovo od slova. Buňka, která navíc mění strukturu, inscenaci nebo přidává tvrzení, zkresluje faktor, který měla izolovat

---

## Rozdělení návštěvnosti

| Přístup | Rozdělení | Kdy použít |
|----------|-------|-------------|
| Standardní | 50/50 | Výchozí pro A/B |
| Konzervativní | 90/10, 80/20 | Omezení rizika špatné varianty |
| Postupné náběhy | Začni s málem, zvyšuj | Zmírnění technického rizika |

**Na co myslet:**
- Konzistence: vracející se uživatelé vidí stejnou variantu
- Vyvážená expozice napříč denní dobou / dny v týdnu

---

## Implementace

### Na straně klienta
- JavaScript upravuje stránku po načtení
- Rychlá implementace, může způsobit probliknutí (flicker)
- Nástroje: PostHog, Optimizely, VWO

### Na straně serveru
- Varianta je určena před vykreslením
- Bez probliknutí, vyžaduje práci vývojářů
- Nástroje: PostHog, LaunchDarkly, Split

V ČR/EU: testovací nástroje na straně klienta obvykle ukládají cookies nebo identifikátory; pokud nejsou nezbytně nutné, spadají pod souhlas podle zákona č. 127/2005 Sb. Počítej s tím, že do testu vstoupí jen návštěvníci se souhlasem, což dál snižuje dostupný vzorek (viz **analytics**).

---

## Průběh testu

### Kontrolní seznam před spuštěním
- [ ] Hypotéza zdokumentovaná
- [ ] Primární metrika definovaná
- [ ] Velikost vzorku spočítaná
- [ ] Varianty správně implementované
- [ ] Měření ověřené
- [ ] QA hotové na všech variantách

### Během testu

**DĚLEJ:**
- Hlídej technické problémy
- Kontroluj kvalitu segmentů
- Dokumentuj vnější vlivy

**Vyhni se:**
- Nakukování do výsledků a předčasnému ukončení
- Změnám ve variantách
- Přidávání návštěvnosti z nových zdrojů

### Problém nakukování
Prohlížení výsledků před dosažením velikosti vzorku a předčasné ukončení vedou k falešně pozitivním výsledkům a špatným rozhodnutím. Zavaž se k velikosti vzorku předem a věř procesu.

---

## Analýza výsledků

### Statistická signifikance
- U předem specifikovaného testu s pevným horizontem porovnej jeho p-hodnotu se zvolenou hladinou významnosti (obvykle α = 0,05).
- P-hodnota popisuje, jak moc jsou data neslučitelná s nulovým modelem: pravděpodobnost, **za předpokladu tohoto modelu a jeho předpokladů**, výsledku alespoň tak extrémního jako pozorovaný. Není to pravděpodobnost, že je výsledek náhodný, že platí nulová hypotéza, ani že varianta vyhraje znovu.
- 95% interval spolehlivosti pochází z postupu, který za svých předpokladů pokrývá skutečnou hodnotu v 95 % opakovaných vzorků. Není to 95% posteriorní pravděpodobnost, že tento konkrétní interval obsahuje skutečný efekt. Uváděj interval a velikost efektu spolu s p-hodnotou.
- Používej plánovanou analýzu a pravidlo ukončení. Sekvenční testy a bayesovské analýzy mají vlastní interpretaci; nepřeváděj skóre „spolehlivosti“ každé platformy na p-hodnotu testu s pevným horizontem.

Tato rozlišení vycházejí z [prohlášení American Statistical Association k p-hodnotám](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf). Statistická signifikance sama o sobě neprokazuje obchodní hodnotu ani neopravňuje k nasazení varianty.

### Kontrolní seznam analýzy

1. **Dosažena velikost vzorku?** Pokud ne, výsledek je předběžný
2. **Statisticky signifikantní?** Zkontroluj intervaly spolehlivosti
3. **Je velikost efektu smysluplná?** Porovnej s MDE, odhadni dopad
4. **Sekundární metriky konzistentní?** Podporují primární?
5. **Problémy s ochrannými metrikami?** Zhoršilo se něco?
6. **Rozdíly mezi segmenty?** Mobil vs. desktop? Noví vs. vracející se?

### Interpretace výsledků

| Výsledek | Závěr |
|--------|------------|
| Signifikantní vítěz | Před implementací zkontroluj velikost efektu, nejistotu a ochranné metriky |
| Signifikantní poražený | Ponech kontrolní verzi, zjisti proč |
| Žádný signifikantní rozdíl | Uveď interval efektu: může stále připouštět smysluplný přínos i škodu, nebo může vylučovat efekty, které stojí za to sledovat. Dodrž plánované pravidlo ukončení; neprodlužuj dokončený test s pevným horizontem, dokud nebude signifikantní. V případě potřeby naplánuj nový test. |
| Smíšené signály | Zkontroluj kvalitu dat a plánované metriky; neplánovaná zjištění v segmentech označ jako explorativní a potvrď je novým testem |

---

## Dokumentace

Každý test zdokumentuj:
- Hypotéza
- Varianty (se screenshoty)
- Výsledky (vzorek, metriky, signifikance)
- Rozhodnutí a poučení

**Šablony**: viz [references/test-templates.md](references/test-templates.md)

---

## Program růstového experimentování

Jednotlivé testy mají hodnotu. Nepřetržitý program experimentování je aktivum, které se zúročuje. Tato sekce popisuje, jak provozovat experimenty jako trvalý růstový motor, ne jen jednorázové testy.

### Smyčka experimentů

```
1. Generuj hypotézy (z dat, výzkumu, konkurence, zpětné vazby zákazníků)
2. Prioritizuj pomocí skóre ICE
3. Navrhni a spusť test
4. Analyzuj výsledky se statistickou přísností
5. Vítěze přesuň do playbooku
6. Z poučení vygeneruj nové hypotézy
→ Opakuj
```

### Generování hypotéz

Plň backlog experimentů z více zdrojů:

| Zdroj | Co hledat |
|--------|-----------------|
| Analytika | Místa odchodů, stránky s nízkou konverzí, zaostávající segmenty |
| Výzkum zákazníků | Bolesti, zmatení, nenaplněná očekávání |
| Analýza konkurence | Funkce, sdělení nebo UX vzory, které používají oni a ty ne |
| Tikety na podporu | Opakující se dotazy nebo stížnosti na konverzní toky |
| Heatmapy/nahrávky | Kde uživatelé váhají, zuřivě klikají nebo odcházejí |
| Minulé experimenty | Testy se „signifikantním poraženým“ často odhalí nové úhly k vyzkoušení |

### Prioritizace ICE

Ohodnoť každou hypotézu 1–10 ve třech dimenzích:

| Dimenze | Otázka |
|-----------|----------|
| **Impact (dopad)** | Pokud to vyjde, jak moc to pohne primární metrikou? |
| **Confidence (jistota)** | Jak jistí si jsme, že to zafunguje? (Na základě dat, ne pocitu.) |
| **Ease (snadnost)** | Jak rychle a levně to dokážeme nasadit a změřit? |

**Skóre ICE** = (Impact + Confidence + Ease) / 3

Spouštěj nejdřív experimenty s nejvyšším skóre. Jednou měsíčně skóre přehodnoť podle změněného kontextu.

### Rychlost experimentování

Sleduj tempo experimentování jako předstihový ukazatel růstu:

| Metrika | Cíl |
|--------|--------|
| Spuštěné experimenty za měsíc | 4–8 pro většinu týmů |
| Úspěšnost | 20–30 % je běžné u vyspělých programů (dlouhodobě vyšší čísla mohou značit příliš opatrné hypotézy) |
| Průměrná délka testu | 2–4 týdny |
| Hloubka backlogu | 20+ hypotéz ve frontě |
| Kumulativní nárůst | Složené zisky ze všech vítězů |

Při menší návštěvnosti (typicky na českém trhu) počítej s nižším počtem experimentů za měsíc a delší průměrnou délkou testu; to je v pořádku, pokud dodržíš velikost vzorku.

### Playbook experimentů

Když test vyhraje, jen ho neimplementuj — zdokumentuj vzorec:

```
## [Název experimentu]
**Datum**: [datum]
**Hypotéza**: [hypotéza]
**Velikost vzorku**: [n na variantu]
**Výsledek**: [vítěz/poražený/neprůkazné] — [primární metrika] se změnila o [X %] (95% CI: [rozpětí], p=[hodnota])
**Ochranné metriky**: [ochranné metriky a jejich výsledky]
**Rozdíly v segmentech**: [výrazné rozdíly podle zařízení, segmentu nebo kohorty]
**Proč to fungovalo/selhalo**: [analýza]
**Vzorec**: [znovupoužitelný poznatek — např. „sociální důkaz u CTA na ceníku zvyšuje výběr tarifu“]
**Použít na**: [další stránky/toky, kde by vzorec mohl fungovat]
**Stav**: [implementováno / odloženo / potřeba navazujícího testu]
```

Postupem času se z playbooku stane knihovna ověřených růstových vzorců specifických pro tvůj produkt a publikum.

### Kadence experimentů

**Týdně (30 min)**: Projdi běžící experimenty kvůli technickým problémům a ochranným metrikám. Nevyhlašuj vítěze předčasně — ale zastav testy, kde jsou ochranné metriky výrazně negativní.

**Každé dva týdny**: Uzavři dokončené experimenty. Analyzuj výsledky, aktualizuj playbook, spusť další experiment z backlogu.

**Měsíčně (1 hodina)**: Zhodnoť rychlost experimentování, úspěšnost, kumulativní nárůst. Doplň backlog hypotéz. Znovu prioritizuj pomocí ICE.

**Čtvrtletně**: Proveď audit playbooku. Které vzorce se uplatnily široce? Které vítězné vzorce ještě nebyly škálovány? Které části funnelu jsou málo testované?

---

## Časté chyby

### Návrh testu
- Testování příliš malé změny (nezjistitelné)
- Testování příliš mnoha věcí (nelze izolovat)
- Chybí jasná hypotéza

### Provedení
- Předčasné ukončení
- Změny uprostřed testu
- Nekontrolování implementace

### Analýza
- Ignorování intervalů spolehlivosti
- Vybírání segmentů, které se hodí
- Přeinterpretování neprůkazných výsledků

---

## Otázky ke konkrétnímu úkolu

1. Jaký je váš současný konverzní poměr?
2. Jakou návštěvnost má tato stránka?
3. Jakou změnu zvažujete a proč?
4. Jaké nejmenší zlepšení má smysl detekovat?
5. Jaké nástroje na testování máte?
6. Testovali jste tuto oblast už dřív?

---

## Související skilly

- **cro**: Pro generování nápadů na testy na základě principů CRO
- **analytics**: Pro nastavení měření testů
- **copywriting**: Pro tvorbu copy variant
