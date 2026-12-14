# Plánování rozpočtu — vědecké metody pro stanovení marketingového rozpočtu

Problém většiny marketingových rozpočtů v SaaS je, že jsou vytažené z klobouku — číslo, které snad příliš neomezí růst, ale zároveň není ukotvené v ekonomice získávání zákazníků. Výsledek: když se někdo zeptá „proč zrovna tohle číslo?“, nikdo neví.

Tohle řeší dvě vědecké metody. V sekci 8 (Tržby) a sekci 10 (Výhled na 12 měsíců) každého plánu použij jednu z nich (ne obě).

Výňatek a adaptace z knihy *Founding Marketing* od Coreyho Hainese. Příklady níže pracují s dolary jako v původním zdroji; pro české klienty dosaď vlastní čísla v Kč — logika výpočtu je stejná.

## Obsah

- [Metoda 1 — podle tržeb (5–40 % ročních tržeb)](#metoda-1--podle-tržeb-540--ročních-tržeb)
- [Metoda 2 — podle cíle (zpětně dopočítaná z cílových tržeb)](#metoda-2--podle-cíle-zpětně-dopočítaná-z-cílových-tržeb)
- [Růstová trajektorie podle VC (pravidlo 3-3-2-2-2)](#růstová-trajektorie-podle-vc-pravidlo-3-3-2-2-2)
- [Výpočet CAC (blended, ne jen z placených kanálů)](#výpočet-cac-blended-ne-jen-z-placených-kanálů)
- [Realita prognóz](#realita-prognóz)
- [Jak se to promítne do plánu](#jak-se-to-promítne-do-plánu)
- [Kdy zvolit kterou metodu](#kdy-zvolit-kterou-metodu)

## Metoda 1 — podle tržeb (5–40 % ročních tržeb)

**Směr:** rozpočet → cíl tržeb.

Začneš tím, kolik si firma může na marketing pohodlně dovolit, a pak odhadneš, jaké tržby takový výdaj může realisticky přinést.

### Rozpětí

| Postoj | % ARR | Kdy použít |
|---|---|---|
| **Konzervativní (zachování zisku)** | 5 % | Zavedená firma zaměřená na rozdělování zisku; bootstrapping; zákaznická báze financovaná zakladatelem |
| **Standardní růst** | 15–25 % | Většina zdravých SaaS v rozmezí seed až Series A |
| **Agresivní růst (nasazení získaného kapitálu)** | až 40 % | Nedávno uzavřené kolo, mandát rychle nasadit kapitál, board akceptuje burn |

Pro srovnání: veřejně obchodované SaaS firmy běžně vykazují výdaje na prodej a marketing mezi 20 % a 55 % tržeb (Zoom se v jednotlivých letech historicky pohyboval mezi 20 % a 55 %).

### Výpočet (konzervativní příklad)

Firma s 1 mil. $ ARR, alokace 5 %:

- Roční marketingový rozpočet: **50 000 $**
- Blended CAC: 100 $ → lze získat **500 nových zákazníků**
- ARPC: 50 $/měs. → přidá **300 tis. $** do ARR
- Předpokládej 85% udržení tržeb pro výchozí bázi i nově získané zákazníky, bez expanze/reaktivace. Jde o ilustrativní předpoklad, ne změřenou prognózu.
- Udržený výchozí ARR: 85 % × 1 mil. $ = **850 tis. $**
- Udržený ARR od nových zákazníků: 85 % × 300 tis. $ = **255 tis. $**
- Čistá změna: 255 tis. $ − 150 tis. $ ztracených z výchozí báze = **+105 tis. $ ARR**
- Cíl na konci roku za těchto předpokladů: **1,105 mil. $ ARR**

### Výpočet (agresivní příklad)

Firma s 1 mil. $ ARR, alokace 40 %:

- Roční marketingový rozpočet: **400 000 $**
- Blended CAC: 100 $ → lze získat **4 000 nových zákazníků**
- ARPC: 50 $/měs. → přidá **2,4 mil. $** do ARR
- Se stejným ilustrativním předpokladem 85% udržení tržeb: 850 tis. $ udrženého výchozího ARR + 2,04 mil. $ udrženého ARR od nových zákazníků = **2,89 mil. $ ARR na konci roku**. Hodnota 3,4 mil. $ by vyžadovala nulovou ztrátu tržeb v obou kohortách.

### Dva klíče k tomu, aby metoda fungovala

1. **Znej svoje blended CAC** (viz „Výpočet CAC“ níže)
2. **Sladit procento alokace se skutečnou ambicí.** Zakladatel, který alokuje 5 % a zároveň boardu tvrdí, že čeká ztrojnásobení tržeb, vysílá dva neslučitelné signály.

## Metoda 2 — podle cíle (zpětně dopočítaná z cílových tržeb)

**Směr:** cíl tržeb → rozpočet.

Začneš cílem tržeb a přes unit economics zpětně dopočítáš rozpočet potřebný k jeho dosažení. Nejlepší pro:

- Firmy, které teprve začínají (zatím nemají historický základ CAC, pracují z prvních principů)
- Firmy, které očekávají externí kapitál (musí obhájit, kolik žádají)
- Firmy využívající revenue-based financing (Pipe, Capchase, Founderpath)

### Vzorec

```
Required retained new-customer ARR = max(0, Target ending ARR − Retained starting-base ARR)
Retained starting-base ARR = Starting ARR × Existing-base net revenue retention
New customers = ceil(Required retained new-customer ARR / (ARPC × 12 × New-cohort retention))
Acquisition budget = New customers × CAC
```

(Česky: potřebný udržený ARR od nových zákazníků = max(0, cílový ARR − udržený ARR výchozí báze); udržený ARR výchozí báze = výchozí ARR × čisté udržení tržeb stávající báze; noví zákazníci = zaokrouhleno nahoru(potřebný udržený ARR od nových / (ARPC × 12 × udržení nové kohorty)); akviziční rozpočet = noví zákazníci × CAC.)

K přemostění ARR používej udržení tržeb, ne udržení zákazníků (logo retention), pokud výslovně nepředpokládáš stejnou hodnotu všech zákazníků. Čisté udržení tržeb stávající báze může zahrnovat expanzi/kontrakci; nepřičítej je podruhé. Udržení nové kohorty musí odrážet načasování akvizice a zbývající dobu do konce roku, ne automaticky celoroční míru. Pokud udržená báze už cíl splňuje, vzorec žádné další akvizice nevyžaduje. [Definice pohybů MRR/ARR](https://help.chartmogul.com/article/158-chart-mrr-movements) oddělují nový byznys od expanze, kontrakce a churnu.

### Propočítaný příklad: 1 mil. $ ARR → 2 mil. $ ARR

Předpokládej měsíční ARPC 50 $, CAC 100 $, 85% udržení tržeb u stávající báze a ilustrativních 85 % udržení u nových akvizic. Nepředpokládá se žádná expanze/reaktivace.

Krok 1 — Udrž výchozí bázi
1 000 000 $ × 0,85 = **850 000 $ udrženého výchozího ARR**

Krok 2 — Potřebný udržený ARR od nových zákazníků
2 000 000 $ − 850 000 $ = **1 150 000 $** — akvizice musí nahradit 150 tis. $ ztracených z báze a k tomu přinést čistý nárůst 1 mil. $.

Krok 3 — Udržený ARR na konci roku na jednoho získaného zákazníka
50 $ × 12 × 0,85 = **510 $**

Krok 4 — Zákazníci a akviziční rozpočet
zaokrouhleno nahoru(1 150 000 $ / 510 $) = **2 255 nových zákazníků**
2 255 × 100 $ = **225 500 $ akviziční rozpočet** před rezervou níže.

Kontrola: 850 000 $ + 2 255 × 510 $ = **2 000 050 $ ARR na konci roku**. Rozpočet jen na čistý nárůst 1 mil. $ by cíl minul, protože ignoruje ztráty u stávajících zákazníků.

Když se tě někdo zeptá, jak jsi k rozpočtu došel, proveď ho těmi čtyřmi kroky. Dá se to obhájit.

### Proč tenhle vzorec a ne něco jednoduššího

Čtyři kroky nejdřív porovnají cíl s přeživší bází a pak převedou zbývající mezeru v ARR na udržené nové zákazníky a akviziční náklady. Udržení stávající báze a nové kohorty drž odděleně, aby se nahrazující tržby ani nevynechaly, ani nezapočítaly dvakrát.

### Povinná rezerva

**Vždy přidej 10–20 % jako „experimentální rozpočet“** nad výsledek vzorce. CAC je hlavní závislost; pokud vyjde o 50 % výš, než se odhadovalo, kaskádovým efektem se mine cíl tržeb. Je mnohem levnější CAC nadhodnotit než podhodnotit.

Experimentální rozpočet zároveň financuje experimenty, které najdou další kanál dřív, než ten současný narazí na plató (viz `growth-patterns.md` — S-křivky kanálů).

## Růstová trajektorie podle VC (pravidlo 3-3-2-2-2)

Jakmile firma překročí 1 mil. $ ARR a vezme Series A, implicitní benchmark, který VC očekávají, je:

| Rok | Násobek ARR | Kumulativní ARR (start z 1 mil. $) |
|---|---|---|
| Rok 0 | — | 1 mil. $ |
| Rok +1 | 3× | 3 mil. $ |
| Rok +2 | 3× | 9 mil. $ |
| Rok +3 | 2× | 18 mil. $ |
| Rok +4 | 2× | 36 mil. $ |
| Rok +5 | 2× | 72 mil. $ |
| Rok +6 | 2× | 144 mil. $ |
| Rok +7 | 2× | 288 mil. $ |

To je pravidlo 3-3-2-2-2. Hodí se, když:

- Plán potřebuje navázat milníky na 12 a 36 měsíců na očekávání VC
- Zakladatel je uprostřed fundraisingu a board potřebuje vidět věrohodnou cestu k dalšímu kolu
- Sekce 10 (Výhled na 12 měsíců) potřebuje ukotvení v oborovém benchmarku, ne jen ve vnitřní ambici

Většina firem ho nesplní. To je v pořádku. Znalost benchmarku dává týmu obhajitelný důvod ho buď splnit, nebo se vědomě rozhodnout, že nebude.

## Výpočet CAC (blended, ne jen z placených kanálů)

Pokud neexistuje historické CAC, použij výchozí hodnotu: **roční tržby z nejlevnějšího placeného tarifu.** Nasaď rozpočet, zachyť skutečná data o CAC a v dalším plánovacím cyklu výchozí hodnotu nahraď naměřeným číslem.

Pro zavedený výpočet CAC **musí být CAC blended.** Zahrň:

- Marketingové platy (plné náklady na zaměstnance, ne jen základ)
- Výdaje na reklamu
- Náklady na marketingový tech stack
- Náklady na produkci obsahu (copywriteři, designéři, střihači videa)
- Retainery agentur / kontraktorů
- Platy SDR / BDR, pokud děláte outbound
- Nástroje (CRM, marketingová automatizace, analytika)

Pak vyděl počtem nových zákazníků získaných v daném období. Toto blended číslo použij v kterékoli rozpočtové metodě.

Chyba, které se vyhnout: počítat CAC jen z výdajů na reklamu. Firma, která „nedělá reklamu“, má pořád CAC — jen je schované v obsahovém týmu, čase zakladatele, SEO kontraktorovi a stánku na konferenci.

## Realita prognóz

Celý tento rámec odvozuje rozpočet a cíl tržeb — ne 12měsíční prognózu měsíc po měsíci přesnou na korunu.

**Pokud firma není veřejně obchodovaná, všechny prognózy jsou kvalifikované odhady.** Žádný startup pod 100 mil. $ ARR spolehlivě netrefuje prognózy na měsíc přesně. Poctivé podání v plánu:

- Roční cíl je obhajitelný směr cesty
- Rozpočet je závazek zdrojů, díky kterému je cíl věrohodný
- Roadmapa na 90 dní (sekce 9) je to, co jde dělat hned
- Odchylky měsíc od měsíce jsou očekávané; plán se upravuje při čtvrtletní revizi

Co jde dělat: jak nasadit rozpočet, jaké konkrétní kroky provést, co upravit, až přijdou skutečná data.

Co dělat nejde: snažit se předpovědět návštěvnost, pipeline, křivky udržení, konverzní poměry a mix kanálů na desetinná místa a čekat, že prognóza vydrží. Zakladatelé, kteří prognózu přeinženýrují, pak celé období plánu vysvětlují odchylky místo toho, aby realizovali.

**Pravidlo pro plán:** číslo rozpočtu je poctivé. Roční cíl je poctivý. Projekce měsíc po měsíci je ilustrativní.

## Jak se to promítne do plánu

| Sekce | Co zahrnout |
|---|---|
| **3 (Současný stav)** | Současné měsíční výdaje na marketing rozepsané po položkách (placené kanály, nástroje, obsah, lidé, retainery). Spočítej současnou alokaci v % ARR. |
| **8 (Tržby)** | Tabulka unit economics (CAC, ARPC, churn), která vstupuje do zvolené rozpočtové metody. |
| **10 (Výhled na 12 měsíců)** | Použij metodu 1 nebo 2 k odvození 12měsíčního rozpočtu a výsledného cíle tržeb. U firem se Series A+ financovaných VC ukotvi podle pravidla 3-3-2-2-2. |
| **11 (Operační stack)** | Ukaž alokaci rozpočtu napříč fázemi AARRR — kolik % na akvizici, aktivaci atd. Mapování operačního stacku určuje, které položky porostou, až se odemkne další úroveň financování. |
| **13 (Otevřená rozhodnutí)** | Pokud je CAC neznámé nebo sporné, označ ho jako otevřené rozhodnutí s největším dopadem — závisí na něm každé další číslo. |

## Kdy zvolit kterou metodu

- **Metoda 1 (podle tržeb)**, když má firma historická data o CAC, jasný postoj k zisku/burnu a otázka zní „jaký cíl je při našem postoji věrohodný“.
- **Metoda 2 (podle cíle)**, když má firma konkrétní cíl (mandát boardu, milník pro VC, cíl fundraisingu) a otázka zní „jaký rozpočet potřebujeme, abychom ho trefili“.

U většiny plánů v rozmezí seed až Series A je užitečnější metoda 2 — vynutí si debatu o tom, jestli je cíl vůbec financovaný.
