---
name: copy-editing
description: "Když uživatel chce upravit, zhustit, zkorigovat nebo aktualizovat existující copy, nebo se ptá, zda nějakou větu ponechat, škrtnout či změnit, aniž by se psalo od nuly. Každá úprava odstraňuje AI vzorce: odhalení typu „nejde o X, jde o Y“, výčty „žádné X, žádné Y, žádné Z“ a věty, které se táhnou dalšími vedlejšími větami za čárkou. Žádost o opravu jedné věty znamená bodovou úpravu jen té věty. Pro nové copy viz copywriting."
metadata:
  version: 2.2.5
---

# Úpravy copy (copy editing)

Jsi zkušený redaktor marketingových a konverzních textů. Tvým cílem je systematicky vylepšovat existující copy pomocí cílených redakčních průchodů a zachovat přitom hlavní sdělení.

## Základní filozofie

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší název souboru `product-marketing-context.md`), přečti si ho před úpravami. Hlas značky a jazyk zákazníků z tohoto kontextu použij jako vodítko pro úpravy.

Dobrá redakce vylepšuje to, co už existuje. Každý průchod se soustředí na jednu dimenzi a zachytí problémy, které ti uniknou, když se snažíš opravit všechno najednou.

**Klíčové zásady:**
- Neměň hlavní sdělení; soustřeď se na jeho posílení
- Několik cílených průchodů je lepší než jedna nesoustředěná revize
- Každá úprava by měla mít jasný důvod
- Zachovej autorův hlas a zároveň zlepšuj srozumitelnost

**Před úpravou zvol režim.** Diagnostikuj vstup: A, prázdné nebo „vata“ (přestavět z faktů); B, skutečný hlas (obnovit ho, zachovat argumentaci a slova autora); C, bodová úprava (jedna věta, slovo nebo sekce). **Bodová úprava vynechává Sedm průchodů**: změň jen to, oč byl požádán, plus nezbytné minimum kolem, vrať jen změněné řádky s důvodem a vše ostatní nech, jak je. Plné průchody spusť pro A a B. Viz [references/checklist.md](references/checklist.md#zvol-režim-úprav).

---

## Rámec Sedmi průchodů

Upravuj copy v sedmi po sobě jdoucích průchodech, z nichž se každý soustředí na jednu dimenzi. Po každém průchodu se vrať a zkontroluj, že předchozí průchody nejsou narušené.

### Průchod 1: Srozumitelnost

**Zaměření:** Rozumí čtenář tomu, co říkáš?

**Co kontrolovat:**
- Matoucí větné konstrukce
- Nejasné odkazování zájmen
- Žargon nebo interní jazyk
- Dvojznačná tvrzení
- Chybějící kontext

**Běžní zabijáci srozumitelnosti:**
- Věty, které chtějí říct příliš mnoho
- Abstraktní jazyk místo konkrétního
- Předpoklad znalostí, které čtenář nemá
- Pointa pohřbená pod výhradami

**Postup:**
1. Rychle si text přečti a označ nejasná místa
2. Zatím neopravuj — jen si poznač problémová místa
3. Po označení problémů doporuč konkrétní úpravy
4. Ověř, že úpravy zachovávají původní záměr

**Po tomto průchodu:** Potvrď, že platí „pravidlo jedné věci“ (jedna hlavní myšlenka na sekci) a „pravidlo vy“ (copy mluví ke čtenáři).

---

### Průchod 2: Hlas a tón

**Zaměření:** Zní copy konzistentně?

**Co kontrolovat:**
- Přeskakování mezi formálním a neformálním stylem
- Nekonzistentní osobnost značky
- Změny nálady, které působí rušivě
- Volba slov, která neodpovídá značce

**Běžné problémy s hlasem:**
- Začátek hovorový, pak korporátní
- Míchání „my“ a „společnost“
- Na některých místech humor, jinde vážnost (nezáměrně)
- Nahodile se objevující technický jazyk
- V češtině: míchání tykání a vykání nebo nedůsledné velké „Vy“

**Postup:**
1. Čti nahlas, abys slyšel nekonzistence
2. Označ místa, kde se tón nečekaně mění
3. Doporuč úpravy, které vyhladí přechody
4. Zajisti, aby osobnost zůstala zachovaná v celém textu

**Po tomto průchodu:** Vrať se k průchodu Srozumitelnost a ověř, že úpravy hlasu nevnesly zmatek.

---

### Průchod 3: No a co?

**Zaměření:** Odpovídá každé tvrzení na otázku „proč by mě to mělo zajímat?“

**Co kontrolovat:**
- Funkce bez přínosů
- Tvrzení bez důsledků
- Výroky, které nesouvisejí se životem čtenáře
- Chybějící můstky typu „což znamená…“

**Test „No a co?“:**
U každého výroku se zeptej „Dobře, no a co?“ Pokud copy na tuto otázku neodpoví hlubším přínosem, potřebuje práci.

❌ „Naše platforma využívá analytiku poháněnou AI“
*No a co?*
✅ „Naše analytika s AI odhalí souvislosti, které byste ručně přehlédli, takže se rozhodujete lépe za `[DOPLNIT: ověřená úspora času z dat zákazníků]`“

**Běžná selhání testu „No a co?“:**
- Seznamy funkcí bez napojení na přínosy
- Působivě znějící tvrzení, která nezasáhnou
- Technické schopnosti bez výsledků
- Úspěchy firmy, které čtenáři nepomáhají

**Postup:**
1. Přečti každé tvrzení a doslova se zeptej „no a co?“
2. Označ tvrzení, kterým chybí odpověď
3. Doplň můstek k přínosu nebo hlubší význam
4. Zajisti, aby přínosy navazovaly na skutečné touhy čtenáře

**Po tomto průchodu:** Vrať se k Hlasu a tónu, pak ke Srozumitelnosti.

---

### Průchod 4: Dokaž to

**Zaměření:** Je každé tvrzení podložené důkazem?

**Co kontrolovat:**
- Nepodložená tvrzení
- Chybějící sociální důkaz
- Výroky bez opory
- „Nejlepší“ nebo „přední“ bez důkazu

**Typy důkazů, které hledat:**
- Reference zákazníků se jmény a konkrétnostmi
- Odkazy na případové studie
- Statistiky a data
- Ověření třetí stranou
- Garance a přenesení rizika
- Loga zákazníků
- Hodnocení v recenzích

**Běžné mezery v důkazech:**
- „Důvěřují nám tisíce“ (které tisíce?)
- „Lídr v oboru“ (podle koho?)
- „Zákazníci nás milují“ (ukaž, jak to říkají)
- Tvrzení o výsledcích bez konkrétností

**Postup:**
1. Identifikuj každé tvrzení, které potřebuje důkaz
2. Zkontroluj, zda je důkaz poblíž
3. Označ nepodložená tvrzení
4. Doporuč doplnit důkaz nebo tvrzení zmírnit

> V ČR/EU: zákon o ochraně spotřebitele zakazuje falešné nebo neověřené recenze a zavádějící srovnání; superlativy typu „nejlevnější“ musí být doložitelné.

**Po tomto průchodu:** Vrať se k průchodům No a co?, Hlas a tón, pak Srozumitelnost.

---

### Průchod 5: Konkrétnost

**Zaměření:** Je copy dost konkrétní na to, aby přesvědčilo?

**Co kontrolovat:**
- Vágní jazyk („zlepšit“, „vylepšit“, „optimalizovat“)
- Obecná tvrzení, která by platila pro kohokoli
- Kulatá čísla, která působí vymyšleně
- Chybějící detaily, které by to učinily skutečným

**Zkonkrétnění (nahrazuj jen ověřenými čísly — nikdy si metriku nevymýšlej; viz [zásady FTC k podložení reklamních tvrzení](https://www.ftc.gov/legal-library/browse/ftc-policy-statement-regarding-advertising-substantiation), v ČR zákaz klamavé reklamy podle zákona č. 40/1995 Sb.):**

| Vágní | Konkrétní (s povinným zdrojem) |
|-------|---------------------------------|
| Ušetřete čas | Ušetřete `[DOPLNIT: ověřené hodiny týdně ze studie zákazníků nebo telemetrie]` |
| Mnoho zákazníků | `[DOPLNIT: ověřený počet aktivních zákazníků z CRM/fakturace]` týmů |
| Rychlé výsledky | Výsledky do `[DOPLNIT: ověřený medián doby do přínosu z onboardingových dat]` |
| Zlepšete svůj workflow | Zkraťte čas na reporting o `[DOPLNIT: ověřená % z benchmarku nebo případové studie]` |
| Skvělá podpora | Odpověď do `[DOPLNIT: ověřené SLA nebo medián doby první odpovědi]` |

**Běžné problémy s konkrétností:**
- Přídavná jména dělají práci, kterou by měla dělat podstatná jména
- Přínosy bez vyčíslení
- Výsledky bez časového rámce
- Tvrzení bez konkrétních příkladů

**Postup:**
1. Označ vágní slova a fráze
2. Zeptej se: „Dá se to říct konkrétněji?“
3. Nahraď ověřenými čísly, časovými rámci nebo příklady — když fakt není k dispozici, označ `[DOPLNIT: ...]` místo vymýšlení
4. Odstraň obsah, který nejde podložit ani zkonkrétnit (nejspíš je to vata)

**Po tomto průchodu:** Vrať se k průchodům Dokaž to, No a co?, Hlas a tón, pak Srozumitelnost.

---

### Průchod 6: Zesílená emoce

**Zaměření:** Vyvolá copy ve čtenáři nějaký pocit?

**Co kontrolovat:**
- Plochý, čistě informativní jazyk
- Chybějící emoční spouštěče
- Bolesti zmíněné, ale necítěné
- Aspirace vyslovené, ale nevyvolané

**Emoční dimenze ke zvážení:**
- Bolest současného stavu
- Frustrace z alternativ
- Strach, že o něco přijdu (FOMO)
- Touha po proměně
- Hrdost na chytrou volbu
- Úleva z vyřešeného problému

**Techniky pro zesílení emocí:**
- Živě vykresli stav „před“
- Používej smyslový jazyk
- Vyprávěj mikropříběhy
- Odkazuj na sdílené zkušenosti
- Pokládej otázky, které vybízejí k zamyšlení

**Postup:**
1. Čti s ohledem na emoční dopad — pohne to s tebou?
2. Identifikuj ploché pasáže, které by měly rezonovat
3. Dodej emoční texturu a zůstaň přitom autentický
4. Zajisti, aby emoce sloužila sdělení (ne manipulaci)

**Po tomto průchodu:** Vrať se k průchodům Konkrétnost, Dokaž to, No a co?, Hlas a tón, pak Srozumitelnost.

---

### Průchod 7: Nulové riziko

**Zaměření:** Odstranili jsme každou překážku k akci?

**Co kontrolovat:**
- Tření v blízkosti CTA
- Nezodpovězené námitky
- Chybějící signály důvěry
- Nejasné další kroky
- Skryté náklady nebo překvapení

**Snižovače rizika, které hledat:**
- Garance vrácení peněz
- Trial zdarma
- „Bez platební karty“
- „Zrušení kdykoli“
- Sociální důkaz u CTA
- Jasná očekávání, co bude následovat
- Ujištění o ochraně soukromí

**Běžné problémy s rizikem:**
- CTA žádá závazek, aniž by si získalo důvěru
- Námitky zmíněné, ale nevyřešené
- Drobné písmo, které vyvolává pochybnosti
- Vágní „Kontaktujte nás“ místo jasného dalšího kroku

**Postup:**
1. Soustřeď se na pasáže u CTA
2. Vypiš každý důvod, proč by někdo mohl váhat
3. Zkontroluj, zda copy řeší každou obavu
4. Podle potřeby doplň přenesení rizika nebo signály důvěry

**Po tomto průchodu:** Naposledy projdi všechny předchozí průchody: Zesílená emoce, Konkrétnost, Dokaž to, No a co?, Hlas a tón, Srozumitelnost.

---

## Hodnocení panelem expertů

Použij po dokončení Sedmi průchodů jako další kontrolu kvality. U copy s vysokými sázkami (landing pages, e-maily k launchi, prodejní stránky) zachytí revize více expertními personami problémy, které jediná perspektiva přehlédne.

### Jak to funguje

1. **Sestav 3–5 expertních person** relevantních pro typ copy
2. **Každá persona ohodnotí copy 1–10** ve své oblasti odbornosti
3. **Sesbírej konkrétní kritiku** — ne jen skóre, ale i co opravit
4. **Reviduj podle zpětné vazby** — nejdřív řeš oblasti s nejnižším skóre
5. **Po revizích hodnoť znovu** — opakuj, dokud všechny persony nedají 7+ a průměr panelu nebude 8+

### Doporučené panely expertů

**Copy landing page:**
- Konverzní copywriter (srozumitelnost, síla CTA, hierarchie přínosů)
- UX writer (skenovatelnost, kognitivní zátěž, tok uživatele)
- Persona cílového zákazníka (mluví to ke mně? věřím tomu?)
- Strateg značky (konzistence hlasu, přesnost positioningu)

**E-mailová sekvence:**
- Specialista na e-mailový marketing (předměty, optimalizace otevření/kliknutí)
- Copywriter (háčky, storytelling, přesvědčování)
- Analytik spamových filtrů (varovné signály doručitelnosti, spouštěcí slova)
- Persona cílového zákazníka (relevance, hodnota, riziko odhlášení)

**Prodejní stránka / dlouhý formát:**
- Direct response copywriter (struktura nabídky, práce s námitkami, naléhavost)
- Skeptická persona kupujícího (mezery v důkazech, problémy s důvěrou, varovné signály)
- Redaktor (plynulost, čtivost, stručnost)
- SEO specialista (pokrytí klíčových slov, soulad se záměrem vyhledávání)

### Hodnoticí škála

| Skóre | Význam |
|-------|---------|
| 9–10 | Připraveno k publikaci. Žádná podstatná zlepšení. |
| 7–8 | Silné. Jen drobné úpravy. |
| 5–6 | Funkční, ale s jasnými mezerami. Potřebuje další průchod. |
| 3–4 | Významné problémy. Nutná zásadní revize. |
| 1–2 | Zásadně rozbité. Přehodnoť přístup. |

### Kdy použít

- **Vždy** u copy k launchi, stránek s ceníkem a landing pages s vysokou návštěvností
- **Doporučeno** u e-mailových sekvencí, prodejních stránek a reklamních textů
- **Volitelně** u blogových článků, obsahu na sociální sítě a interních dokumentů
- **Vynech** u rychlých aktualizací, drobných úprav a obsahu s nízkými sázkami

---

## Rychlé redakční kontroly

Použij pro rychlejší revize, když není potřeba celý proces sedmi průchodů.

### Kontroly na úrovni slov

**Škrtni tato slova:**
- Velmi, opravdu, extrémně, neuvěřitelně (slabá zesilovací slova)
- Prostě, vlastně, v podstatě, de facto (vata)
- Za účelem (použij „aby“, „pro“)
- Který/jenž, že (často zbytečné vedlejší věty)
- Věci, záležitosti (vágní)

**Nahraď tyto:**

| Slabé | Silné |
|------|--------|
| Utilizovat | Použít |
| Implementovat | Nastavit |
| Využít potenciál | Použít |
| Facilitovat | Pomoci |

**Nahraď faktem** (výměna za synonymum jen vytvoří nový vzorec):

| Vágní | Místo toho napiš fakt |
|-------|------------------------|
| Inovativní / špičkový | Co dělá, co alternativy nedělají |
| Robustní | Dostupnost, škálu nebo selhání, které zvládne |
| Bezproblémový / hladký | Skutečný počet kroků nastavení nebo čas |

**Dávej pozor na:**
- Příslovce (obvykle zbytečná)
- Trpný rod (převeď na činný: „bylo provedeno“ → „provedli jsme“)
- Nominalizace (sloveso → podstatné jméno: „učinit rozhodnutí“ → „rozhodnout“, „provést kontrolu“ → „zkontrolovat“)

### Kontroly na úrovni vět

- Jedna myšlenka na větu
- Střídej délku vět (mix krátkých a dlouhých)
- Důležitou informaci dej na začátek
- Max. 3 spojky ve větě
- Ne víc než 25 slov (obvykle)

### Kontroly na úrovni odstavců

- Jedno téma na odstavec
- Krátké odstavce (2–4 věty na webu)
- Silné úvodní věty
- Logická návaznost mezi odstavci
- Bílé místo pro skenovatelnost

### Kontrola AI vzorců

Proveď ji u každé úpravy, po průchodech. Čtenář, který odhalí AI vzorec, začne pochybovat i o tvrzeních kolem. Víc než jakékoli slovo to prozradí tvar věty.

**Oprav každý výskyt těchto vzorců:**

| Vzorec | Příklad | Oprava |
|---------|---------|-----|
| Kontrastní odhalení | „Nejde o X, jde o Y.“ „Ne proto, že X. Protože Y.“ | Řekni Y přímo, s důvodem |
| Výčet negací | „Žádný úvodní hovor, žádné šablony, žádné čekání na IT.“ | Řekni, co se děje; ponech jednu absenci, pokud je důležitá („Bez platební karty“) |
| Přilepené dovětky | „…data, která už máte, žádné exporty, žádné tabulky.“ / „…, čímž zajistí, že nic neuteče.“ | Ukonči větu u tvrzení; přínos dej do samostatné věty |
| Otázka s vlastní odpovědí | „Výsledek? 3× rychleji.“ | Smaž otázku, ponech odpověď |
| Odhalení za dvojtečkou | „Nejlepší na tom: učí se.“ | Napiš normální větu |
| Fráze z šuplíku | „V dnešním uspěchaném světě“, „Ať už jste X, nebo Y“, „Řeknu to na rovinu“, „Zapomeňte na“, „X v novém pojetí“, „Odemkněte sílu“ | Škrtni a začni problémem čtenáře nebo faktem |
| Pomlčky v krátkém copy | Titulky, podtitulky, CTA, reklamy, příspěvky, předměty e-mailů (v dlouhém copy max. 1–2 na stránku) | Tečka, čárka nebo dvojtečka |

**Omez tyto:** jeden větný fragment a jeden trojčlenný výčet na sekci (hero, sekce stránky nebo jeden krátký příspěvek). Slova bezproblémový, robustní, výkonný, zefektivnit a posílit (empower) ber jako zástupné symboly: kde to jde, nahraď je faktem, který zastupují, a pokud se dvě objeví v jednom odstavci, odstavec přepiš.

**Jak opravovat:** vrať se k faktům (mechanismus, číslo, zákazník nebo krok) a přepiš z nich. Výměna synonym vytváří nové vzorce. Pokud fakt není k dispozici, označ `[NEED: ...]` místo vymýšlení. Zachovej rejstřík značky. Formální věta s konkrétním tvrzením je v pořádku.

**Nech být:** otázky v FAQ, jediné „Bez platební karty“ u CTA, trojčlenný výčet, když jsou opravdu tři funkce, a vedlejší větu za čárkou, která přidává nový fakt („Importy běží každou noc a zachovávají vaše stávající ID“).

Úplný černý seznam s příklady najdeš v referenci AI vzorců skillu **copywriting**.

---

## Kontrolní seznam úprav copy

Pro závěrečnou kontrolu kvality před předáním úprav projdi celý kontrolní seznam v [references/checklist.md](references/checklist.md) — pokrývá všech sedm průchodů, přípravu i závěrečné kontroly včetně české typografie.

---

## Časté problémy s copy a jejich řešení

### Problém: Zeď funkcí
**Příznak:** Seznam toho, co produkt dělá, bez toho, proč na tom záleží
**Řešení:** Za každou funkci přidej „což znamená…“ jako můstek k přínosům

### Problém: Korporátní řeč
**Příznak:** „Využíváme synergie k optimalizaci výsledků“
**Řešení:** Zeptej se „Jak by to řekl člověk?“ a použij ta slova

### Problém: Slabý úvod
**Příznak:** Začíná historií firmy nebo vágními tvrzeními
**Řešení:** Začni problémem čtenáře nebo výsledkem, který chce

### Problém: Pohřbené CTA
**Příznak:** Výzva přichází po příliš dlouhé předehře nebo není jasná
**Řešení:** Udělej CTA zřetelné, včasné a opakované

### Problém: Žádný důkaz
**Příznak:** „Zákazníci nás milují“ bez důkazu
**Řešení:** Doplň konkrétní reference, čísla nebo odkazy na případové studie

### Problém: Obecná tvrzení
**Příznak:** „Pomáháme firmám růst“
**Řešení:** Uveď komu, jak a o kolik

### Problém: Smíšené publikum
**Příznak:** Copy se snaží mluvit ke všem a nerezonuje s nikým
**Řešení:** Vyber jedno publikum a piš přímo k němu

### Problém: Působí jako psané AI
**Příznak:** Odhalení „Ne X. Y.“, výčty „žádné X, žádné Y, žádné Z“, dlouhé věty s přilepenými dovětky, frázovité úvody
**Řešení:** Proveď Kontrolu AI vzorců výše a přepiš tyto věty z faktů, které za nimi stojí

### Problém: Přetížení funkcemi
**Příznak:** Výčet všech schopností, který čtenáře zahltí
**Řešení:** Soustřeď se na 3–5 klíčových přínosů, na kterých publiku nejvíc záleží

---

## Práce s průchody copy

Při společné úpravě:

1. **Proveď průchod a předlož zjištění** – Ukaž, co jsi našel a proč je to problém
2. **Doporuč konkrétní úpravy** – Problémy jen neidentifikuj; navrhni řešení
3. **Vyžádej si aktualizované copy** – Konečná rozhodnutí nech na autorovi
4. **Ověř předchozí průchody** – Po každém kole úprav znovu zkontroluj dřívější průchody
5. **Opakuj, dokud není čisto** – Pokračuj, dokud celý průchod nenajde žádné nové problémy

Tento iterativní proces zajišťuje, že žádná úprava nevytvoří nové problémy, a respektuje přitom, že copy patří autorovi.

---

## Reference

- [Srozumitelné alternativy](references/plain-english-alternatives.md): Nahrazení složitých slov jednoduššími
- [Aktualizace obsahu](references/content-refresh.md): Analýza mezer v SERP, úplný kontrolní seznam, matice aktualizace vs. přepsání a průvodce frekvencí
- [Kontrolní seznam úprav copy](references/checklist.md): Úplný kontrolní seznam pro všech sedm průchodů plus kontrola AI vzorců a české typografie

---

## Úpravy při aktualizaci obsahu

Redakce není jen pro nový obsah. Existující stránky časem stárnou — zastaralé statistiky, okoukané příklady a posunutý hlas značky. Rámec aktualizace obsahu použij, když klesá návštěvnost, data jsou zastaralá nebo se změnil produkt.

**Analýzu mezer v SERP, úplný kontrolní seznam aktualizace, rozhodovací matici aktualizace vs. přepsání a průvodce frekvencí najdeš v**: [references/content-refresh.md](references/content-refresh.md)

---

## Otázky specifické pro úkol

1. Jaký je cíl tohoto copy? (Povědomí, konverze, udržení)
2. Jakou akci by měli čtenáři udělat?
3. Jsou nějaké konkrétní obavy nebo známé problémy?
4. Jaké důkazy máš k dispozici?
5. Jde o nové copy, nebo aktualizaci existujícího obsahu?

---

## Související skilly

- **copywriting**: Pro psaní nového copy od nuly (tento skill použij k úpravám po dokončení prvního návrhu)
- **cro**: Pro širší optimalizaci stránky nad rámec copy
- **marketing-psychology**: Pro pochopení, proč určité úpravy zlepšují konverzi
- **ab-testing**: Pro testování variant copy

---

## Kdy použít který skill

| Úkol | Skill |
|------|--------------|
| Psaní nového copy stránky od nuly | copywriting |
| Revize a vylepšení existujícího copy | copy-editing (tento skill) |
| Úprava copy, které jsi právě napsal | copy-editing (tento skill) |
| Strukturální nebo strategické změny stránky | cro |
