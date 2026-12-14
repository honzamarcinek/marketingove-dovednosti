# Benchmarky, data a metody expertů

## Hlavní výkonnostní metriky

Téměř každý veřejný benchmark cold e-mailů pochází od dodavatele, který prodává odesílání, data nebo agenturní služby, a každý měří jinak (někdo počítá automatické odpovědi jako odpovědi, někdo ne). Ber je jako rozpětí a poměřuj se se svou vlastní výchozí hodnotou.

| Metrika | Průměr | Dobré | Výborné | Zdroj |
|--------|---------|------|-----------|--------|
| Míra odpovědí | ~3,4 % | 5,5 %+ (horní kvartil) | 10 %+ (horní decil) | Instantly, odeslané v 2025 (publikováno 2026) |
| Míra odpovědí (na základě signálů, malé segmenty) | — | 2–3× míra u statického seznamu | — | Odvozeno z několika datových sad dodavatelů 2025–26; tvrzení o 15–25 % nejsou ověřená |
| Podíl odpovědí na e-mail 1 | ~58 % | — | — | Instantly 2026 |
| Domluvené schůzky | 0,5–1 % kontaktů | 1–2 % | 2,5 %+ | Reachoutly, Cleverly |
| Míra bounce | — | pod 2 % | pod 1 % | Doporučení poskytovatelů pošty; viz deliverability.md |
| Stížnosti na spam | — | pod 0,1 % | — | Pokyny Googlu pro odesílatele |

**Nepoužívej míru otevření.** Apple Mail Privacy Protection sledované e-maily otevírá automaticky, mnoho filtrů považuje sledovací pixel za signál spamu a jedna velká datová sada odesílatele zjistila, že s vypnutým sledováním otevření se míra odpovědí zhruba zdvojnásobila. Měř odpovědi, pozitivní odpovědi a schůzky.

## Realistický model trychtýře

1 000 kontaktů → ~34 odpovědí (3,4 %) → ~10–15 pozitivních (30–45 % odpovědí) → ~5–8 schůzek → 1–2 zákazníci. Zhruba **100–200 kontaktů na schůzku** u statického seznamu; segmenty založené na signálech často potřebují 30–60 (odhad z rozpětí výše, ne naměřený benchmark).

> V ČR: menší trh znamená menší segmenty. Pokud máš v cílové skupině jen pár stovek firem, nepočítej s tím, že si „spálíš“ seznam a sáhneš po dalším — kvalita a relevance každého e-mailu má tím větší váhu.

## Páky výkonu (seřazené podle dopadu)

1. **Typ háčku** — Časové háčky (timeline) porážejí problémové háčky 3,4× ve schůzkách
2. **Hloubka personalizace** — Až o 250 % víc odpovědí
3. **Stručnost** — Optimum 25–75 slov, o 83 % víc odpovědí pod 75 slov
4. **Přesnost cílení** — ≤50 kontaktů na kampaň = 2,76× vyšší míra odpovědí
5. **Strategie follow-upů** — První follow-up přidá o 49 % víc odpovědí
6. **Čtenost textu** — Úroveň 3.–5. třídy = o 67 % víc odpovědí
7. **Načasování odeslání** — Čtvrtek vrcholí na míře odpovědí 6,87 %

## Trend klesající účinnosti

Míra odpovědí klesla ze 7–8 % (2020–2022) na zhruba 3,5–5,8 % (datové sady 2024–2025). Příčiny: přesycení schránek (10+ cold e-mailů týdně, 20 % lidí tvrdí, že žádný není relevantní), přísnější antispam (práh Googlu: 0,1 % stížností), záplava AI e-mailů (víc objemu, méně signálu kvality). Řemeslo psaní je důležitější, ne méně důležité — propast mezi průměrem a excelencí se rozšiřuje.

## Míra odpovědí podle seniority

- **Juniorní pozice:** Nejvyšší zapojení, 8 % odpovědí, 50 % otevření
- **Top management (C-level):** O 23 % pravděpodobněji odpoví než ostatní, když se zapojí (6,4 % vs. 5,2 %)
- **CTO/VP technologií:** 7,68 % odpovědí
- **CEO/zakladatelé:** 7,63 % odpovědí
- **Šéfové obchodu:** 6,60 % (nejčastěji oslovovaná role, největší přesycení)

## Rozdíly podle oborů

**Nejvíc odpovídají:** Neziskovky (16,5 %+), právo (10 %), EdTech (7,8 %), chemie (7,3 %), výroba (6,1 %).
**Nejméně odpovídají:** SaaS (3,5 %), finanční služby (3,4 %), IT služby (3,5 %).

## 15 nejčastějších chyb (seřazeno podle dopadu)

1. **Příliš dlouhé** — 70 % e-mailů je nad úrovní 10. třídy. Pod 75 slov = o 83 % víc odpovědí
2. **Příliš zaměřené na sebe** — „Jsme přední…“ signalizuje prodejní nabídku. Spočítej věty s Já/My
3. **Žádná jasná hodnotová nabídka** — 71 % rozhodovatelů ignoruje irelevantní e-maily
4. **Obecné šablony** — {{FirstName}} není personalizace. Příjemci to poznají okamžitě
5. **Výčty funkcí** — „Skvělí obchodníci začínají problémy“ (Lavender). Jeden důkaz porazí deset funkcí
6. **Falešná personalizace** — „Skvělý příspěvek!“ bez konkrétností je průhledné
7. **Chtít příliš mnoho příliš brzy** — 30min hovor v prvním e-mailu = „žádost o ruku na prvním rande“
8. **Vlezlý jazyk** — Hromadění „Jednejte hned“ zvyšuje označení za spam o 67 %
9. **Žádné CTA** — Bez jasného dalšího kroku momentum umírá
10. **Follow-upy „jen se připomínám“** — „Neozval jste se mi“ = o 12 % méně domluvených schůzek
11. **Špatný tón pro publikum** — Zakladatel ≠ RevOps lead ≠ šéf obchodu
12. **Žargon/módní slova** — „Využijte synergickou platformu“ → „Pomáháme vám domluvit víc schůzek“
13. **Nepodložená tvrzení** — „O 300 % víc leadů“ bez důkazu vyvolá skepsi
14. **Příliš mnoho kontaktů v jedné firmě** — 1–2 lidé = 7,8 % odpovědí; 10+ = 3,8 %
15. **Falešná naléhavost** — Falešné „Re:“ / „Fwd:“ / odpočítávadla ničí důvěru

## Kulturní kalibrace

| Faktor          | USA                 | Spojené království          | Německo/DACH          | Skandinávie              |
| --------------- | ------------------- | --------------------------- | --------------------- | ------------------------ |
| Tón             | Přímý, neformální   | Zdvořilý, profesionální     | Přesný, datový        | Faktický, rovnostářský   |
| Délka           | Kratší, bez obalu   | Delší, postavený na vhledu  | Důraz na detail       | Stručný, ale věcný       |
| Sociální důkaz  | Čísla výsledků      | Důvěryhodnost z výzkumu     | Technická přesnost    | Sdílené hodnoty          |

Severní Amerika: 4,1 % odpovědí. Evropa: 3,1 %. Asie a Tichomoří: 2,8 %. V USA fungují kratší a přímější sekvence. Spojené království potřebuje víc vhledu a osobnosti. GDPR ovlivňuje evropský tón. Legalita má přednost před tónem: Německo a Rakousko vyžadují předchozí souhlas s reklamním e-mailem, a to i v B2B (viz compliance reference ve skillu **prospecting**).

> V ČR: tón je bližší DACH — věcnost, konkrétní čísla a vykání. Přehnané americké nadšení a familiárnost působí podezřele. Právně platí zákon č. 480/2004 Sb. (souhlas s obchodním sdělením, výjimka pro stávající zákazníky, povinnost odhlášení) a GDPR.

## Rychlý přehled expertů

| Expert         | Hlavní metoda                                                    | Nejlepší pro                                      |
| -------------- | ---------------------------------------------------------------- | ------------------------------------------------- |
| Alex Berman    | 3C: Pochvala → Případová studie → CTA                            | Dražší B2B služby, agentury                       |
| Josh Braun     | „Poke the Bear“ — neutrální otázky odhalující neviditelné problémy | Empatický konzultativní prodej                  |
| Kyle Coleman   | Systematický výzkum + AI personalizace ve velkém                 | Propojení hromadného oslovení a hluboké personalizace |
| Becc Holland   | Psychografická personalizace, Premise Buckets                    | Spojení personalizace s relevancí                 |
| Will Allred    | Koučování na datech, Mouse Trap, Vanilla Ice Cream               | Jakýkoli kontext; univerzální rámce               |
| Justin Michael | Extrémní stručnost 1–3 věty, citace jejich vlastních slov        | SDR týmy s vysokým tempem ve velkém               |
| Sam Nelson     | Agoge Sequence — trojkontakt 1. den (e-mail + LinkedIn + hovor)  | Vícekanálový přístup, odstupňovaná personalizace  |
