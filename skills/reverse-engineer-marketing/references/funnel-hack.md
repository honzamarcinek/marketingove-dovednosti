# Funnel Hack

Režim Funnel Hack v plném rozsahu: nakup od cílové firmy tak, jak by nakoupil zákazník, a zmapuj každý krok od první reklamy po poslední follow-up. Rozšiřuje [go-inside.md](go-inside.md) a platí všechna jeho pravidla: uživatel schvaluje každou akci, skutečná identita uživatele a vyhrazená schránka na doméně uživatele.

## Obsah
- Než nakoupíš
- Zmapuj cestu peněz
- Najdi jejich testy
- Přečti jejich placené vyhledávání
- Sestav swipe soubor
- Výstup: mapa funnelu

---

## Než nakoupíš

- **S uživatelem stanov rozpočet** před prvním nákupem: celkovou částku, produkty a zda brát upselly. Každý nákup potřebuje výslovné „ano“ s částkou.
- **Nakupuj, abys si to nechal.** Vracej jen podle zveřejněných podmínek prodejce a ze skutečného důvodu. Neplánuj nákupy s ohledem na vrácení. (Zákonné 14denní odstoupení u online nákupů v EU je právo spotřebitele, ne nástroj výzkumu; firma navíc obvykle nakupuje jako podnikatel, na kterého se nevztahuje.)
- **Použij platební metodu a jméno uživatele.** Žádné virtuální karty na vymyšlená jména.
- **Nezneužívej chyby.** Pokud pokladna chybně nacení položku nebo se sleva omylem sčítá, poznamenej si to a nevyužívej to.
- **Vyber vstupní bod, který by použil skutečný kupující:** aktivní reklamu (ze `sc-ads` nebo knihoven reklam), lead magnet nebo homepage. Zaznamenej který, protože funnely se podle vstupu liší.

## Zmapuj cestu peněz

Každý krok zaznamenej screenshotem a zapiš do `teardowns/<target>/funnel/steps.csv`:

`step,url,screenshot,offer,price,anchor_price,cta,timer_or_scarcity,notes`

| Krok | Co zachytit |
|---|---|
| **Reklama** | Háček, nabídka a přesná landing page s UTM parametry |
| **Landing page** | Titulek, poskládaná nabídka, důkazy, garance, CTA, rychlost stránky |
| **Opt-in** | Pole, lead magnet, text souhlasu, opt-in pro SMS |
| **Děkovací stránka** | Okamžitá další nabídka, často levný první nákup |
| **Pokladna** | Order bump, platební možnosti (Shop Pay, kup teď a zaplať později, PayPal), hranice pro dopravu zdarma, předplatné se slevou, odznaky důvěry |
| **Upselly a downselly** | Každá jednorázová nabídka po pokladně: produkt, cena a co se stane, když odmítneš |
| **Potvrzení** | Nabídky po nákupu, výzva k doporučení, vytvoření účtu |
| **Follow-up** | Každý e-mail a SMS po dobu 30 dní, zaznamenané jako v go-inside.md |

> U českých e-shopů zaznamenej i platební metody typické pro ČR (platba kartou přes Comgate/GoPay/ČSOB, bankovní převod, QR platba, dobírka, odložené platby typu Twisto/Skip Pay) a dopravu (Zásilkovna, výdejní boxy).

Pak projdi vedlejší cesty:

- **Opuštěný košík:** přidej do košíku, zadej e-mail, odejdi. Zaznamenej e-maily a SMS, jejich načasování a zda sleva s každým roste.
- **Opuštěný opt-in:** začni kvíz nebo opt-in a zastav v půlce, pokud tok zachytí e-mail brzy.
- **Popupy:** poznamenej, co každý spouští (čas, scroll, úmysl odejít), nabídku a zda se při druhé návštěvě mění (předej **popups**).
- **Webinářové funnely:** registrační stránka, potvrzení, sekvence připomínek, stránka se záznamem, minuta, kdy začíná nabídka, nabídka a termín.
- **Kvízové funnely:** každá otázka, větvení, každá stránka s výsledkem a nabídka, kterou každý výsledek dostane.

### Zkontroluj naléhavost

Každý odpočet, „zbývá jen N kusů“ a „nabídka končí dnes večer“ otevři ve dvou čistých relacích prohlížeče s odstupem několika hodin a znovu po uvedeném termínu. Přesně to, co jsi viděl, zaznamenej jako Observed: „odpočet se v nové relaci restartoval“, „počet zůstal tři dny na 7“. Zda je vzácnost inscenovaná, je Inferred: počet, který se nehýbe, může znamenat žádné prodeje, a restartující se odpočet může být přiznaná nabídka pro každého návštěvníka. Ať tak či tak, nekopíruj naléhavost, jako by to byla věc, která konvertuje, a pamatuj, že falešná vzácnost naráží na pravidla FTC o klamavých praktikách.

> V EU/ČR: falešné odpočty a nepravdivé „zbývá posledních pár kusů“ jsou nekalou obchodní praktikou podle zákona o ochraně spotřebitele a směrnice o nekalých obchodních praktikách; dozoruje ČOI.

## Najdi jejich testy

- **`teardown.mjs experiments <domain>`** vypíše nástroje pro testování na straně klienta a u Optimizely a GrowthBook čitelné názvy v jejich konfiguracích. Názvy jako `pricing_annual_default_v3` nebo `checkout_bump_socks` napovídají, co testují, i když název v konfiguraci může být pozastavený nebo dokončený.
- **Kontrola variant:** načti landing page, stránku s ceníkem a pokladnu ve třech nebo čtyřech čerstvých relacích a porovnej. Odlišné titulky, ceny nebo bumpy naznačují živý test nebo personalizaci, označené Inferred. Udělej screenshot každé varianty.
- **Dynamický text:** změň `?keyword=`, `?utm_term=` nebo `?q=` na reklamní landing page a sleduj, zda se titulek změní, aby odpovídal.
- **Ceny podle země:** pokud nástroj prohlížeče podporuje proxy podle zemí, porovnej ceny podle země.

## Přečti jejich placené vyhledávání

Výsledky vyhledávání s reklamami, z SERP API (DataForSEO, SerpApi) nebo ručně:

| Dotaz | Co ukazuje |
|---|---|
| Název jejich značky | Zda ho chrání a kdo na něj přihazuje |
| Název tvé značky | Zda přihazují na tebe a jejich reklamní text proti tobě |
| Názvy dalších konkurentů | Koho považují za soupeře |
| Kategoriální výrazy („nejlepší X“, „X software“, „X v okolí“) | Reklamní texty a landing pages, za které platí |
| „[jejich značka] alternativa“, „[jejich značka] cena“ | Jak brání vlastní funnel |

U každého zaznamenej reklamní text a landing page, s datem. Zjištění o conquestingu předej **ads** a **competitors**.

> V ČR projdi stejné dotazy i na Seznamu (reklamy Sklik), kde konkurence často přihazuje jinak než v Google Ads.

## Sestav swipe soubor

Jeden soubor, `teardowns/<target>/funnel/swipe.md`, seskupený podle typu, každá položka prolinkovaná a datovaná:

- **Háčky:** první řádky reklam, e-mailů a landing pages
- **Titulky a podtitulky**
- **Poskládané nabídky:** bonusy, garance, splátky, cenové kotvy
- **Důkazy:** formáty referencí, čísla, loga, widgety s recenzemi
- **CTA a texty tlačítek**
- **Předměty e-mailů** s dnem odeslání

Swipe soubor předej **offers**, **copywriting** a **emails**. Kopíruj strukturu, nikdy slova: jejich texty jsou chráněné autorským právem.

## Výstup: mapa funnelu

`teardowns/<target>/funnel/map.md`:

1. **Diagram:** každý krok jako box s cenou, v pořadí, s větvemi pro odmítnutí a opuštění
2. **Tabulka poskládané nabídky:** každý produkt a nabídka, jeho cena, kotva a kde se objevuje
3. **Kalendář follow-upů:** den po dni, e-mail a SMS, s nabídkami
4. **Viděné testy:** nástroje, názvy konfigurací, varianty
5. **Výsledky kontroly naléhavosti**
6. **Co kopírovat a co ne:** se skillem, který spustí každý kopírovaný prvek (**offers**, **cro**, **popups**, **emails**, **sms**, **pricing**, **paywalls**)
7. **Útrata:** co se koupilo, celková částka a případná vrácení podle zveřejněných podmínek
