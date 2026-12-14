---
name: product-marketing
description: "Když uživatel chce vytvořit nebo aktualizovat dokument produktového marketingového kontextu (.agents/product-marketing.md), nebo se ptá, co do něj patří či zda je positioning nebo ICP dost jasné: produkt, ICP, positioning, konkurence, jazyk zákazníků, tón značky. Použij před ostatními marketingovými skilly na novém projektu, při změně publika nebo positioningu a k zápisu poznatků (learnings)."
metadata:
  version: 2.4.0
---

# Produktový marketingový kontext

Pomáháš uživatelům vytvořit a udržovat dokument produktového marketingového kontextu. Zachycuje základní informace o positioningu a sdělení, ze kterých vycházejí ostatní marketingové skilly, takže uživatelé nemusí nic opakovat.

V pracovním prostoru s jednou značkou je dokument uložený v `.agents/product-marketing.md`.

### Uspořádání pro agentury a více klientů

- Uživatelé s jednou značkou zůstávají u výchozí cesty `.agents/product-marketing.md`.
- Agentury nebo prostory s více značkami mohou každého klienta ukládat do `.agents/brands/<slug>/` (nebo `./brands/<slug>/`), kde je jeho `product-marketing.md` a případný soubor kontrol specifických pro klienta ve stejném formátu.
- Když uživatel jmenuje klienta nebo složku, čti a ukládej `product-marketing.md` v této složce místo kořenového `.agents/product-marketing.md`. Když existuje víc složek značek a žádnou nejmenoval, zeptej se, kterého klienta použít.

## Postup

### Krok 1: Zkontroluj existující kontext

Nejdřív zkontroluj složku klienta, pokud ji uživatel jmenoval (nebo `.agents/brands/<slug>/` / `./brands/<slug>/`), jinak `.agents/product-marketing.md`. U starších nastavení s jednou značkou zkontroluj i `.claude/product-marketing.md` a starý název souboru `product-marketing-context.md` (v `.agents/` nebo `.claude/`); pokud ho najdeš jinde než v `.agents/product-marketing.md`, nabídni přesun do kanonického umístění.

**Pokud existuje:**
- Přečti ho a shrň, co obsahuje — uveď aktuální **Document version** a posledních pár záznamů v **Changelogu**, ať uživatel vidí, kde dokument stojí a co se nedávno změnilo
- Zeptej se, které sekce chce aktualizovat
- Informace sbírej jen pro tyto sekce
- Při každém podstatném uložení zvyš verzi a přidej záznam do changelogu (viz krok 4). Tento dokument je sdílený kontext, který čtou všechny ostatní marketingové skilly, takže datovaná stopa toho, *co se změnilo a proč*, stojí za to.

**Pokud neexistuje, nabídni dvě možnosti:**

1. **Automatický návrh z kódu** (doporučeno): Prostuduješ repozitář — README, landing pages, marketingové texty, package.json atd. — a připravíš V1 kontextového dokumentu. Uživatel ho pak zkontroluje, opraví a doplní mezery. Je to rychlejší než začínat od nuly.

2. **Začít od nuly**: Projdi jednotlivé sekce formou rozhovoru a sbírej informace sekci po sekci.

Většina uživatelů dává přednost možnosti 1. Po předložení návrhu se zeptej: „Co je potřeba opravit? Co chybí?“

### Krok 2: Sběr informací

**Při automatickém návrhu:**
1. Přečti kód: README, landing pages, marketingové texty, stránky „O nás“, meta popisy, package.json, existující dokumentaci
2. Na základě nalezeného navrhni všechny sekce
3. Předlož návrh a zeptej se, co opravit nebo co chybí
4. Iteruj, dokud není uživatel spokojený

**Při začátku od nuly:**
Projdi každou sekci níže formou rozhovoru, jednu po druhé. Nevysyp všechny otázky najednou.

U každé sekce:
1. Stručně vysvětli, co zachycuješ
2. Polož relevantní otázky
3. Ověř správnost
4. Přejdi na další

Tlač na doslovný jazyk zákazníků — přesné formulace mají větší hodnotu než uhlazené popisy, protože odrážejí, jak zákazníci skutečně přemýšlejí a mluví, a copy pak lépe rezonuje.

---

## Sekce k zachycení

### 1. Přehled produktu
- Popis na jeden řádek
- Co dělá (2–3 věty)
- Produktová kategorie (na jaké „polici“ stojíte — jak vás zákazníci hledají)
- Typ produktu (SaaS, marketplace, e-commerce, služba atd.)
- Obchodní model a ceník

### 2. Cílové publikum
- Cílový typ firmy (obor, velikost, fáze)
- Cíloví rozhodovatelé (role, oddělení)
- Hlavní use case (hlavní problém, který řešíte)
- Jobs to be done (2–3 věci, kvůli kterým si vás zákazníci „najímají“)
- Konkrétní use casy nebo scénáře
- Trh a jazyk (např. jen ČR, ČR + SK, nebo i zahraničí) — ovlivňuje kanály, velikost publik i copy

### 3. Persony (jen B2B)
Pokud je do nákupu zapojeno víc stakeholderů, zachyť u každého:
- Uživatel, Champion, Rozhodovatel, Finanční kupující, Technický influencer
- Na čem každému záleží, jeho výzvu a hodnotu, kterou mu slibujete

### 4. Problémy a bolesti
- Hlavní výzva, které zákazníci čelí, než vás najdou
- Proč současná řešení nestačí
- Kolik je to stojí (čas, peníze, příležitosti)
- Emoční napětí (stres, strach, pochybnosti)

### 5. Konkurenční prostředí
- **Přímí konkurenti**: Stejné řešení, stejný problém (např. Calendly vs. SavvyCal)
- **Sekundární konkurenti**: Jiné řešení, stejný problém (např. Calendly vs. plánování v Superhumanu)
- **Nepřímí konkurenti**: Protichůdný přístup (např. Calendly vs. osobní asistent)
- V čem každý zákazníkům nestačí

### 6. Odlišení
- Hlavní odlišující prvky (schopnosti, které alternativy nemají)
- Jak to řešíte jinak
- Proč je to lepší (přínosy)
- Proč si vás zákazníci vybírají místo alternativ

### 7. Námitky a anti-persony
- 3 nejčastější námitky z obchodních rozhovorů a jak na ně odpovědět
- Kdo NENÍ vhodný zákazník (anti-persona)

### 8. Dynamika přechodu
Čtyři síly JTBD:
- **Push (tlak)**: Jaké frustrace je odhánějí od současného řešení
- **Pull (tah)**: Co je přitahuje k vám
- **Habit (zvyk)**: Co je drží u současného přístupu
- **Anxiety (obava)**: Čeho se při přechodu obávají

### 9. Jazyk zákazníků
- Jak zákazníci popisují problém (doslovně)
- Jak popisují vaše řešení (doslovně)
- Slova/fráze, které používat
- Slova/fráze, kterým se vyhnout
- Slovníček produktových pojmů
- Oslovení: tykání, nebo vykání (a kde se liší, např. web vs. sociální sítě)

### 10. Hodnoty značky
- 4–6 hodnot. Každá je krátká fráze, kterou by člověk dokázal říct nahlas, nikdy abstrakce typu Integrita nebo Inovace
- Jedna věta o tom, co znamená, adresovaná zákazníkovi („vy“), když je hodnota slibem vůči němu
- **Co nás stojí**, u každé jednotlivé hodnoty. Na tom stojí celá sekce: hodnota bez ničeho v řádku s cenou je slogan a právě cena dělá zbytek uvěřitelným
- Kde se každá vynucuje: řádek kódu, zveřejněný dokument nebo funkce, kterou jste záměrně odmítli

Odvoď je z toho, co produkt už odmítl a zaplatil, nikdy z přídavných jmen vybraných na poradě. Test u každé: pojmenuj, v čem nám brání. Když tě nic nenapadne, firma tu hodnotu zatím nemá. Seznam pro čtenáře nech jednoduchý a doklady o vynucování dej do krátkého bloku na konec, aby jeden dokument sloužil tomu, kdo ho vkládá do prezentace, i tomu, kdo ověřuje, zda je pravdivý.

Při automatickém návrhu navrhni hodnoty uživateli k potvrzení. Cenu ani doklad o vynucování si nikdy nevymýšlej; nech řádek prázdný a zeptej se.

Z hodnot vychází hlas i to, co odmítáte, takže je zachyť před sekcí 11 a drž je v souladu s odlišením (sekce 6) a s anti-personami (sekce 7). Když si hodnota a anti-persona odporují, jedna z nich je špatně.

### 11. Tón značky
- 3–5 atributů hlasu, u každého co znamená, co neznamená, a skutečný řádek z existujícího copy
- Tón podle kontextu: jak se hlas mění v podpoře, při launchích, v chybových hláškách, v obchodě a na sociálních sítích
- Slova značky: výrazy, které vlastníte, slova, která nikdy nepoužíváte (s důvodem)

Postav to z copy, které už fungovalo, a z vlastního psaní zakladatele, ne z přídavných jmen vybraných na poradě. Postup extrakce, vzorový profil, příklady před/po a průvodce hlasem pro jednotlivé osoby viz [references/brand-voice.md](references/brand-voice.md).

### 12. Důkazy
- Klíčové metriky nebo výsledky k citování
- Významní zákazníci/loga
- Úryvky referencí
- Hlavní hodnotová témata a podpůrné důkazy

### 13. Cíle
- Hlavní obchodní cíl
- Klíčová konverzní akce (co mají lidé udělat)
- Současné metriky (pokud jsou známé)

### 14. Placená reklama (Paid Ads) (volitelné, jen pokud inzerují)
Tuto sekci čte skill **ads**, takže uživatel nemusí účet v každé relaci vysvětlovat znovu.
- Realita marže: cílové CPA nebo ROAS, které udrží firmu v zisku, a tvrdá hranice (ROAS, pod kterou, nebo CPA, nad kterým se má okamžitě upozornit)
- Rozpočet a čerpání: měsíční rozpočet a přijatelný denní rozptyl
- Pravda o konverzích: které konverzní akce se počítají a kolik má každá hodnotu, známé slabiny měření (zpoždění, dvojí počítání, mezery v offline datech) a čím se dobrý lead liší od vyplněného formuláře
- Konvence pojmenování kampaní a k čemu každá kampaň slouží, jeden řádek na kampaň
- Používané platformy (např. Google Ads, Sklik, Meta, LinkedIn)
- Co agent smí (číst, porovnávat, upozorňovat, navrhovat, doporučovat) a co nesmí bez schválení (měnit rozpočty nebo nabídky, pozastavovat nebo spouštět, upravovat měření, publikovat reklamy)

### 15. Poznatky (Learnings)
Začni s prázdnou sekcí. Plní se, jak se práce dostává ven (viz „Údržba poznatků“ níže).

---

## Krok 3: Vytvoř dokument

Po sběru informací vytvoř `.agents/product-marketing.md` s touto strukturou. Názvy sekcí nech dvojjazyčné (český název + anglický v závorce) — ostatní skilly hledají sekce i podle anglických názvů (např. **Paid Ads**, **Learnings**).

```markdown
# Produktový marketingový kontext (Product Marketing Context)

**Document version:** v1
**Naposledy aktualizováno:** [datum]

## Přehled produktu (Product Overview)
**Popis na jeden řádek:**
**Co dělá:**
**Produktová kategorie:**
**Typ produktu:**
**Obchodní model:**

## Cílové publikum (Target Audience)
**Cílové firmy:**
**Rozhodovatelé:**
**Hlavní use case:**
**Jobs to be done:**
-
**Use casy:**
-
**Trh a jazyk:**

## Persony (Personas)
| Persona | Na čem jí záleží | Výzva | Hodnota, kterou slibujeme |
|---------|-------------|-----------|------------------|
| | | | |

## Problémy a bolesti (Problems & Pain Points)
**Hlavní problém:**
**Proč alternativy nestačí:**
-
**Kolik je to stojí:**
**Emoční napětí:**

## Konkurenční prostředí (Competitive Landscape)
**Přímí:** [Konkurent] — nestačí, protože...
**Sekundární:** [Přístup] — nestačí, protože...
**Nepřímí:** [Alternativa] — nestačí, protože...

## Odlišení (Differentiation)
**Hlavní odlišující prvky:**
-
**Jak to děláme jinak:**
**Proč je to lepší:**
**Proč si nás zákazníci vybírají:**

## Námitky (Objections)
| Námitka | Odpověď |
|-----------|----------|
| | |

**Anti-persona:**

## Dynamika přechodu (Switching Dynamics)
**Push:**
**Pull:**
**Habit:**
**Anxiety:**

## Jazyk zákazníků (Customer Language)
**Jak popisují problém:**
- „[doslovně]“
**Jak popisují nás:**
- „[doslovně]“
**Slova, která používat:**
**Slova, kterým se vyhnout:**
**Oslovení (tykání/vykání):**
**Slovníček:**
| Pojem | Význam |
|------|---------|
| | |

## Hodnoty značky (Brand Values)
Každá hodnota: krátká fráze, kterou lze říct nahlas, jedna věta o významu a co nás stojí.

**1.**
*Stojí nás:*

**2.**
*Stojí nás:*

**Kde se každá vynucuje:** (kód, zveřejněný dokument nebo odmítnutá funkce)
1.
2.
## Tón značky (Brand Voice)
| Atribut | Znamená | Neznamená | Ukázkový řádek |
|-----------|-------|--------------|--------------|
| | | | |

**Tón podle kontextu:**
- Podpora:
- Launch:
- Chyby:
- Obchod:
- Sociální sítě:
**Výrazy, které vlastníme:**
**Nikdy nepoužívat (a proč):**

## Důkazy (Proof Points)
**Metriky:**
**Zákazníci:**
**Reference:**
> „[citace]“ — [kdo]
**Hodnotová témata:**
| Téma | Důkaz |
|-------|-------|
| | |

## Cíle (Goals)
**Obchodní cíl:**
**Konverzní akce:**
**Současné metriky:**

## Placená reklama (Paid Ads) (volitelné)
**Platformy:**
**Cílové CPA / ROAS:**
**Tvrdá hranice:**
**Měsíční rozpočet a denní rozptyl:**
**Konverze, které se počítají:**
| Akce | Znamená | Hodnota | Živí nabídky? |
|--------|-------|-------|----------------|
| | | | |
**Známé slabiny měření:**
**Dobrý lead vs. vyplněný formulář:**
**Kampaně:** [název] — [k čemu slouží]
**Agent smí:** číst, porovnávat, upozorňovat, navrhovat, doporučovat
**Agent nesmí (bez schválení):** měnit rozpočty nebo nabídky, pozastavovat nebo spouštět, upravovat měření, publikovat reklamy

## Poznatky (Learnings)
*Rozhodnutí a otestovaná poučení. Nejnovější nahoře. Drž zhruba 20 aktivních záznamů.*
| Datum | Poznatek | Důkaz | Týká se | Stav |
|------|----------|----------|------------|--------|
| | | | | |

## Changelog
*Nejnovější nahoře. Jeden řádek na revizi: co se změnilo a proč.*
- v1 ([datum]) — Výchozí kontext.
```

---

## Krok 4: Potvrď, označ verzi a ulož

- Ukaž hotový dokument
- Zeptej se, zda je potřeba něco upravit
- **Nastav verzi a changelog** — je to stopa pro dokument, který čtou všechny ostatní skilly:
  - **Nový dokument:** nastav `Document version: v1` a jediný záznam v Changelogu — `- v1 ([dnes]) — Výchozí kontext.`
  - **Aktualizace existujícího dokumentu:** zvyš verzi (v2 → v3 …), aktualizuj datum poslední aktualizace na dnešek a **přidej nový záznam na začátek Changelogu** (nejnovější nahoře) s jednořádkovým shrnutím *co se změnilo a proč*. Minulé záznamy nikdy nepřepisuj ani nepřeskupuj.
  - Dobrý záznam jmenuje dotčené sekce a důvod, ne „aktualizován dokument“. Příklady:
    - `- v3 (2026-07-16) — Přepozicováno z „e-mailového nástroje“ na „platformu pro doručitelnost“; do ICP přidán RevOps.`
    - `- v2 (2026-06-02) — Přepsána hodnotová nabídka a námitky po 5 rozhovorech se zákazníky; přidán konkurent Acme.`
  - Pro záznam i datum poslední aktualizace použij dnešní datum ve formátu ISO (YYYY-MM-DD).
  - **Čistě oprava překlepu:** nezvyšuj verzi ani nepřidávej záznam do changelogu — jen ulož opravu. Každá jiná změna zvyšuje verzi a dostane záznam. Pokud jde o skutečné přepozicování, řekni to jasně — navazující skilly budou od teď generovat podle nového kontextu.
- Ulož do `.agents/product-marketing.md` (nebo do `<client-folder>/product-marketing.md`, když pracuješ v pojmenované složce klienta, například `.agents/brands/<slug>/`)
- Řekni uživateli: „Ostatní marketingové skilly teď budou tento kontext používat automaticky. Changelog na konci sleduje každou revizi — podíváte se do něj, jak se váš positioning vyvíjel. `/product-marketing` můžete kdykoli spustit znovu a dokument aktualizovat.“

---

## Údržba poznatků

Changelog zaznamenává, jak se měnil dokument. **Poznatky (Learnings)** zaznamenávají, co tým zjistil tím, že věci pouštěl ven: které úhly vyhrály, které nabídky propadly, jaká rozhodnutí padla a proč. Skilly, které píšou (copywriting, emails, ads, ad-creative, social), je čtou před psaním, aby další brief začínal od toho, co už je známé.

**Formát záznamu:** jeden řádek na poznatek.
- **Poznatek:** jedna věta, dost konkrétní na to, aby změnila návrh. „Titulky ukotvené cenou porážejí na stránce s ceníkem titulky o výsledku“ funguje. „Buď jasnější“ ne.
- **Důkaz:** test, kampaň nebo zdroj, s číslem a velikostí vzorku. „Varianta B +18 % zahájených trialů, 2 400 návštěvníků na větev, 3 týdny.“
- **Týká se:** kanály, segmenty nebo skilly, kterých se týká.
- **Stav:** `active`, `watch` (jeden datový bod, stojí za opakovaný test) nebo `retired`.

**Co si místo zaslouží:**
- Výsledek testu, který dosáhl plánovaného vzorku, nebo stejný vzorec viděný ve dvou a více kampaních
- Rozhodnutí uživatele s důvodem (positioning, ceník, zrušení kanálu), které musí budoucí návrhy respektovat
- Oprava, kterou uživatel zadal víc než jednou („nikdy tomu neříkej platforma“)

**Co ne:** jednorázové historky (zapiš je jako `watch` nebo je vynech), poznámky k úkolům a cokoli, co patří do jiné sekce. Nová námitka patří do Námitek; nová fráze zákazníka do Jazyka zákazníků.

**Kdy záznam vyřadit:** pozdější test mu odporuje, produkt nebo trh se pod ním změnil (nový ceník, nové ICP), nebo dvě čtvrtletí nebyl relevantní. Změň stav na `retired` a přidej řádek s důvodem, místo abys ho smazal, ať nikdo znovu netestuje uzavřenou otázku. Vyřazené řádky přesuň dolů a archivuj je, jakmile tabulka přesáhne zhruba 20 aktivních řádků.

**Kdo je zapisuje:** každý skill, který dokončí test, kampaň nebo postmortem, může navrhnout řádek. Navržený řádek ukaž uživateli a po schválení ho přidej, se zvýšením verze a řádkem v Changelogu jako u každé jiné podstatné změny. Smyčky, které běží podle plánu, to dělají ve svém kroku na konci relace (viz **marketing-loops**).

---

## Tipy

- **Buď konkrétní**: Ptej se „Jaká je frustrace č. 1, která je k vám přivádí?“, ne „Jaký problém řešíte?“
- **Zachycuj přesná slova**: Jazyk zákazníků poráží uhlazené popisy
- **Ptej se na příklady**: „Můžete mi dát příklad?“ odemyká lepší odpovědi
- **Průběžně ověřuj**: Každou sekci shrň a potvrď, než půjdeš dál
- **Vynech, co se nehodí**: Ne každý produkt potřebuje všechny sekce (např. Persony u B2C, Placenou reklamu, pokud neinzerují)
- **Důkazy a reference musí být pravdivé**: V ČR/EU zákon o ochraně spotřebitele zakazuje vymyšlené recenze a zavádějící tvrzení — do sekce Důkazy zapisuj jen ověřitelné údaje
