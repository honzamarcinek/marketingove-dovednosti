# Metodika — jak vzniká marketingový plán

Třífázový postup, který vytváří komplexní marketingový plán. SKILL.md je orchestrační vrstva; tady jsou provozní detaily.

## Obsah

- [Fáze 1 — INIT (research + vstupní dotazník)](#fáze-1--init-research--vstupní-dotazník)
- [Fáze 2 — REVIEW (psaní sekci po sekci)](#fáze-2--review-psaní-sekci-po-sekci)
- [Fáze 3 — FINALIZE (sestavení + kontrola + publikace)](#fáze-3--finalize-sestavení--kontrola--publikace)
- [Obnovení plánu](#obnovení-plánu)
- [Chyby, na které si dát pozor](#chyby-na-které-si-dát-pozor)

## Fáze 1 — INIT (research + vstupní dotazník)

**Cíl:** Vstoupit do fáze 2 s dostatkem kontextu, abys mohl napsat každou sekci bez hádání.

### Krok 1.1 — Založ složku plánu

Kanonická struktura souborů pro každý plán:

```
~/marketing-plans/{client-slug}/
├── materials/         # Soubory od klienta (decky, výstupy auditů, dokument o brand voice atd.)
├── research.md        # Píše se ve fázi 1 (INIT)
├── progress.md        # Stavový automat — schéma viz krok 1.1.1
├── sections/
│   ├── 01.md          # Shrnutí pro vedení (píše se poslední, řadí se první)
│   ├── 02.md          # Strategický rámec
│   ├── ...
│   └── 13.md          # Měření, RACI, otevřená rozhodnutí, příloha
└── final_plan.md      # Sestavený výstup (výstup fáze 3)
```

### Krok 1.1.1 — Schéma stavu `progress.md`

Každý plán sleduje jediný soubor `progress.md` v kořeni plánu. Je zdrojem pravdy pro obnovení práce. Schéma:

```markdown
# {Klient} — postup marketingového plánu

phase: init | review | finalize | finalized
current_section: <číslo, smysluplné jen ve fázi review>
plan_version: v1
last_updated: YYYY-MM-DD HH:MM

## Dokončené sekce
- [ ] 2. Strategický rámec
- [ ] 3. Současný stav
- [ ] 4. Akvizice
- [ ] 5. Aktivace
- [ ] 6. Udržení
- [ ] 7. Doporučení
- [ ] 8. Tržby
- [ ] 9. Roadmapa na 90 dní
- [ ] 10. Výhled na 12 měsíců
- [ ] 11. Marketingový operační stack
- [ ] 12. Banka taktických nápadů
- [ ] 13. Měření, RACI, otevřená rozhodnutí, příloha
- [ ] 1. Shrnutí pro vedení (syntetizuje se poslední)

## Schválené artefakty
sections/02.md, sections/03.md, ... (doplňuj, jak vznikají)

## Poznámky
<otevřená rozhodnutí, blokery nebo kontext mimo research.md>
```

### Krok 1.1.2 — Rozhodovací strom pro obnovení práce

**Bezpečnost cest (platí pro všechny kroky níže).** `{client-slug}` je jméno klienta převedené výhradně na malá písmena `[a-z0-9-]` — odmítni `..`, `/` a absolutní cesty a nikdy nečti, nevytvářej ani nemaž nic mimo `~/marketing-plans/`.

Při každém spuštění zkontroluj stav v tomto pořadí:

1. **Neexistuje složka `{client-slug}/`** → nový plán. Vytvoř složku + `materials/` + prázdnou `sections/`. Začni INIT (krok 1.2).
2. **Složka existuje, chybí `research.md`** → INIT byl přerušen. Pokračuj od kroku 1.2.
3. **`research.md` existuje, chybí `progress.md`** → INIT je hotový, REVIEW nezačal. Vytvoř `progress.md` a začni REVIEW od sekce 2.
4. **`progress.md` existuje, `phase: review`** → REVIEW probíhá. Pokračuj od `current_section` (nebo od prvního nezaškrtnutého políčka).
5. **`progress.md` existuje, `phase: finalize`** → FINALIZE byl přerušen. Spusť fázi 3 znovu.
6. **`progress.md` existuje, `phase: finalized`** → plán je hotový. **Nepřepisuj ho potichu.** Zeptej se uživatele: *„Tento plán je finalizovaný (v{N}). Chceš (a) revizi jako v{N+1}, (b) nový plán v nové složce, nebo (c) znovu otevřít konkrétní sekci?“*

Při každé změně stavu aktualizuj `phase` a `last_updated`.

### Krok 1.2 — Přečti existující materiály

Pokud jsou v `materials/` soubory, přečti všechny. Časté podklady:
- Pitch deck / deck pro investory
- Dokument o positioningu / brand voice
- Výzkum zákazníků / dokument o ICP
- Metriky z App Storu / snímek analytiky
- Inventář lifecycle e-mailů
- Výstup dřívějšího auditu (jakékoli obodované hodnocení současného stavu, které tým provedl)
- SEO research (`seo/plan.md`, `seo/keyword-shortlist.md`)
- Přepis kickoff hovoru
- Slack / asynchronní poznámky zakladatele

Přečti všechno. Klíčová fakta průběžně zapisuj do `research.md`.

### Krok 1.3 — Stáhni živá data, kde je to napojené

Pokud jsou pro klienta napojené MCP/API, stáhni:

- **Ahrefs** → domain rating, organická klíčová slova, backlinky, top stránky, odkazující domény (podle skillu `/seo-audit`)
- **GA4 MCP** → návštěvnost podle kanálů, konverzní události, křivky udržení
- **Stripe MCP** → MRR, ARR, churn, mix tarifů, blended LTV podle kohort
- **App Store Connect** (ručně nebo přes `dev-browser`) → funnel instalace → trial → placený; kohortní retence
- **Customer.io MCP** → inventář flow, míry odeslání / otevření / prokliků / odhlášení
- **Shopify** → konverze produktových stránek, AOV, míra opakovaných nákupů
- **GitHub MCP** → inventář repozitářů, data posledních commitů, co je zastaralé
- **Notion** → interní znalostní adresář, pokud je zpřístupněný

U českých klientů se zeptej i na lokální nástroje (Sklik, Heureka, Shoptet, SmartEmailing / Ecomail, Comgate / GoPay) — často k nim MCP není, takže data bude potřeba exportovat ručně.

Nechtěj po uživateli kopírovat data, která jde stáhnout přímo.

### Krok 1.4 — Proveď strukturovaný vstupní dotazník

Na každou mezeru v materiálech se zeptej uživatele. Minimální dotazník pokrývá deset témat:

#### Dotazník 1 — Přehled klienta
- Co firma dělá, jednou větou (slovy zakladatele)?
- Jaký je hlavní produkt?
- Jaké další produkty / varianty / tarify existují?
- Je produkt spuštěný, v betě, nebo před spuštěním?
- Pokud v betě: omezování přístupu? Plán na GA?

#### Dotazník 2 — ICP
- Pro koho jste, jednou větou?
- Co říkají, že chtějí?
- Co skutečně chtějí?
- Jaký je jejich deklarovaný problém? A skutečný problém?
- Demografie / firmografie: kdo přesně odpovídá ICP?

#### Dotazník 3 — Dnešní stav funnelu
- Jaká jsou současná čísla funnelu? (registrace, aktivace, placení, udržení)
- Jaký je *tvar* funnelu — je úzké hrdlo nahoře, uprostřed, nebo dole?
- Kde je největší díra?

#### Dotazník 4 — Stav financování
- Současné kolo (pre-seed / seed / Series A atd.)?
- Kolik jste celkem získali?
- Současný burn / runway?
- Probíhá fundraising? Kdy se uzavírá?
- Významní investoři?
- Smí se spolupráce s fCMO zmiňovat v pitchích?

#### Dotazník 5 — Tým
- Zakladatelé a co kdo vlastní (produkt, marketing, obchod atd.)?
- Další role v týmu a jejich přesah do marketingu?
- Poradci, kteří se dotýkají marketingu?
- Agentury / kontraktoři / lidé na částečný úvazek?
- Kde jsou zjevné mezery?
- U současného vlastníka marketingu v týmu (pokud existuje): je ve tvaru π (dvě hluboké odbornosti), ve tvaru T (jedna hluboká, široký přehled), nebo čistě taktický? Rámec, který vstupuje do RACI v sekci 11 a doporučení prvního náboru v sekci 9, je v `team-and-agency-model.md`.

#### Dotazník 6 — Rozpočet
- Současné měsíční výdaje na marketing, rozepsané na: placenou akvizici, nástroje, retainery, lidi?
- Jaké úrovni to odpovídá (viz `funding-stage-unlocks.md`)?
- Jaký rozpočet se odemkne po uzavření dalšího kola?
- Blended CAC, pokud je známé (včetně platů, nákladů na obsah, nástrojů, retainerů — nejen výdajů na reklamu). Pokud není známé, označ ho jako hlavní otevřené rozhodnutí v sekci 13 — závisí na něm každá projekce tržeb.
- ARPC, roční míra udržení (nebo míra churnu), aby šlo na sekci 8 (Tržby) a sekci 10 (Výhled na 12 měsíců) uplatnit rozpočtové výpočty z `budget-planning.md`.

#### Dotazník 7 — Aktuálně aktivní kanály
- Akvizice: organické SEO, placené vyhledávání, placené sociální sítě, obsah, sociální sítě, partnerství, eventy, PR, ambasadoři atd. — u každého stav (běží / pozastaveno / nikdy nezkoušeno)
- Aktivace: stav onboardingu, registrační flow, paywall, zážitek z první relace, listing v app storu
- Udržení: stav lifecycle e-mailů, upselly v aplikaci, kohorta churnu
- Doporučení: existence programu, atribuce, zájem od lidí, kteří se sami hlásí
- Tržby: cenová struktura, mix tarifů, nedávné experimenty

#### Dotazník 8 — Už hotové
Jakou dřívější práci má plán ocenit?
- Velké launche a jejich data
- PR momenty a kdo o nich psal
- Obsahové pilíře / huby / stěžejní články
- Partnerství
- Ocenění / certifikace
- Významní zákazníci / uživatelé (pokud jde o jmenované spotřebitele)
- Dřívější poradci / lidé na částečný úvazek

#### Dotazník 9 — Rozpracované a zaseknuté
- Co je napsané, ale nevydané? Proč?
- Co je už měsíce „skoro hotové“?
- Co blokuje jednotlivé položky?
- Co je rozbité nebo aktivně škodí?

#### Dotazník 10 — Strategický postoj
- Nejdůležitější věc k opravě tohle čtvrtletí (pohled zakladatele)
- Nejdůležitější věc, kterou tohle čtvrtletí ignorovat (pohled zakladatele)
- Na co se investoři / board ptají nejvíc
- Omezení, která nejsou vidět jinde (právní, související s partnerstvími, se značkou)

### Krok 1.5 — Ohodnoť současný stav podle rubriky

Jako hodnoticí optiku použij rubriku o 17 oblastech v `references/current-state-rubric.md`. Dva režimy:

- **Z bohatých materiálů.** Když tým sdílel decky, dřívější audity obsahu, existující dokument o brand voice, nedávnou práci na positioningu nebo přepis kickoff hovoru — hodnoť z nich. Do nadpisu sekce napiš „hodnoceno z materiálů“.
- **Ze samostatně obodovaného auditu.** Pokud tým už má obodované hodnocení současného stavu (v jakémkoli formátu), převezmi ta čísla přímo. Nedělej práci znovu.

Výstupem je v obou případech obodovaná tabulka se 17 řádky, která se stane sekcí 3 plánu, a za ní 2–4větá „interpretace tvaru“, která pojmenuje, kde se shlukují silné stránky a mezery.

### Krok 1.6 — Napiš research.md

Vše sestav do `research.md` s touto strukturou:

```markdown
# {Klient} — záznam z researche pro marketingový plán

**Datum:** YYYY-MM-DD
**Autor:** (jméno fCMO / plánovače)

## Snímek firmy
- Popis jednou větou
- Fáze (pre-seed / seed / Series A atd.)
- Stav produktu (beta / GA)

## ICP
- Primární ICP
- Deklarovaný vs. skutečný problém
- Demografie / firmografie

## Dnešní stav funnelu
- Současná čísla
- Tvar funnelu
- Největší díra

## Financování
- Celkem získáno
- Stav současného kola
- Runway

## Tým
- Zakladatelé a jejich odpovědnosti
- Přesah do marketingu podle osob
- Mezery

## Současný marketingový rozpočet
- Celkem za měsíc
- Rozpis
- Přiřazení k úrovni

## Aktuálně aktivní kanály
[Podle fází AARRR]

## Už hotové (ocenit v plánu)
[Seznam]

## Rozpracované a zaseknuté
[Seznam s blokery]

## Strategický postoj
- Hlavní priorita zakladatele
- Hlavní deprioritizace zakladatele
- Body tlaku ze strany investorů
- Omezení

## Hodnocení podle rubriky současného stavu
[Body za 17 oblastí podle `references/current-state-rubric.md`. Pokud existuje dřívější obodovaný audit, vlož jeho body. Jinak označ „hodnoceno z materiálů“.]

## Přečtené materiály
[Seznam souborů v materials/ + kdy byly přečteny]
```

Ulož. Přejdi do fáze 2.

---

## Fáze 2 — REVIEW (psaní sekci po sekci)

**Cíl:** Projít všech 13 sekcí šablony plánu (`references/plan-template.md`), každou napsat, získat potvrzení od uživatele a průběžně ukládat.

### Krok 2.1 — Inicializuj progress.md

Použij schéma definované v kroku 1.1.1 výše. Nastav `phase: review`, `current_section: 2`, `plan_version: v1` a vyplň `last_updated`.

### Krok 2.2 — Projdi sekce v tomto pořadí: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, pak 1

Sekce 1 (Shrnutí pro vedení) se píše **poslední**, protože závisí na závěrech všech ostatních sekcí. Sekce 2 → 13 projdi v číselném pořadí, pak z nich syntetizuj sekci 1. Výsledný sestavený `final_plan.md` se vždy prezentuje v kanonickém pořadí 1 → 13.

Každou sekci napiš podle šablony v `references/plan-template.md`. Pak v chatu:

1. Předlož návrh (nebo klíčové body — krátké sekce celé, dlouhé nejdřív jako osnovu v odrážkách)
2. Zeptej se: *„Schválit, upravit, nebo rozšířit?“*
3. Iteruj, dokud uživatel nepotvrdí
4. Potvrzený text ulož do `sections/01.md` ... `sections/13.md` (jeden soubor na sekci, s nulami na začátku kvůli řazení). Tohle je kanonický uložený artefakt — obnova práce na něm závisí.
5. Zaškrtni políčko v `progress.md`
6. Přejdi na další sekci

### Krok 2.3 — Vodítka pro jednotlivé sekce

**Sekce 1 (Shrnutí pro vedení)** se syntetizuje ze sekcí 2–13, až jsou všechny schválené. Piš ji poslední; ve výstupním dokumentu ji předlož první.

**Sekce 3 (Současný stav)** používá vestavěnou rubriku o 17 oblastech v `references/current-state-rubric.md`. Pokud existuje dřívější obodovaný audit, vlož jeho body. Pokud ne, hodnoť z dostupných materiálů.

**Sekce 4–8 (AARRR)** mají stejnou vnitřní strukturu: současný stav, plán (číslované kroky), kroky na 90 dní, výhled na 12 měsíců, skilly + nástroje. Podsekci se skilly + nástroji nevynechávej — díky ní je plán provozně poctivý.

**Sekci 11 (Marketingový operační stack)** lze vygenerovat z `references/ops-stack-mapping.md` plus konkrétních kroků jmenovaných v sekcích 4–8.

**Sekci 12 (Banka nápadů)** lze vygenerovat z `references/idea-cross-reference.md` plus filtrů specifických pro klienta (vynech nápady v rozporu s brand voice; stav se posouvá podle načasování fáze financování).

**Sekce 13** je na konci. Otevřená rozhodnutí seřaď podle dopadu. Příloha by měla odkazovat jen na soubory, ke kterým má tým přístup (upozorni na cesty, které existují jen na lokálním počítači).

### Krok 2.4 — Konzistence brand voice

Pokud má klient zdokumentovaná pravidla brand voice (zachycená v research.md / sekci 2), každá sekce je musí respektovat. Běžná omezení hlasu:
- Pravidla slovníku (seznamy ANO / NE)
- Pravidla pro CTA (např. „nikdy netlačit“)
- Iniciační vs. vysvětlující rámování
- Tón (např. autoritativní, ale přístupný; důvěrný, ale profesionální)

Pokud návrh sekce porušuje brand voice, přepracuj ho dřív, než ho ukážeš uživateli.

Pokud plán píšeš česky pro klienta s anglickým brand voice, drž se ducha pravidel, ne doslovného překladu zakázaných a povolených slov — seznamy ANO / NE si s klientem ověř i v češtině.

---

## Fáze 3 — FINALIZE (sestavení + kontrola + publikace)

**Cíl:** Vytvořit `final_plan.md` a volitelně ho publikovat do sdíleného repozitáře.

### Krok 3.1 — Sestavení

Před začátkem nastav v `progress.md` `phase: finalize`. Spoj `sections/01.md` až `sections/13.md` do `final_plan.md` (kanonické pořadí 1 → 13 bez ohledu na pořadí psaní). Přidej:
- Hlavičku s názvem, datem a označením verze „v1“
- Úvodní blok „Připravil / Pro / Datum / Stav“
- Kotvy sekcí, které fungují po vložení do Notionu

### Krok 3.2 — Kontrolní průchod

Před výstupem:

- **Kontrola křížových odkazů** — každé číslo z marketing-ideas (např. „nápad #17“) odpovídá skutečnému nápadu v `references/idea-cross-reference.md`. Každý zmíněný související skill buď existuje v repozitáři `marketingskills`, nebo je zdokumentovaný jako externí závislost (viz poznámka v ops-stack-mapping o skillech z jiných marketplace).
- **Kontrola MCP/API** — každý nástroj zmíněný v sekci 11 v uživatelově stacku skutečně existuje (podle vstupního dotazníku v research.md), NEBO je označený jako „budoucí / zatím nenapojený“.
- **Kontrola cest** — ve výstupu nejsou cesty specifické pro konkrétní počítač (`/Users/...`, `/home/...`). Nahraď je popisnými odkazy.
- **Kontrola hlasu** — závěrečné přečtení proti pravidlům brand voice. Porušení označ a oprav.
- **Kontrola otevřených rozhodnutí** — každé „TBD“ nebo nezodpovězená otázka z dotazníku je uvedená v otevřených rozhodnutích sekce 13, ne schovaná v textu.
- **Kontrola ocenění** — každá položka z „Už hotové“ v research.md je někde v plánu oceněna.

### Krok 3.3 — Výstup

Ulož `final_plan.md` do složky plánu. Do chatu vypiš shrnutí:

> *„Marketingový plán v1 uložen do `~/marketing-plans/{client-slug}/final_plan.md`. ~X XXX slov ve 13 sekcích. Připraveno k vložení do Notionu nebo ke sdílení s týmem.“*

### Krok 3.4 — Publikace (volitelná)

Plány pro klienty obsahují důvěrné rozpočty, metriky a údaje o financování. Publikuj jen do **ověřeně soukromého repozitáře** a jen s **výslovným souhlasem klienta** se sdílením plánu se členy daného repozitáře.

Zeptej se uživatele:
> *„Mám to publikovat do soukromého GitHub repozitáře, aby k tomu měl tým přístup? Pokud ano, jaký je cílový repozitář a cesta (např. `{client-org}/{client-context}/marketing/plan.md`) a dal klient výslovný souhlas se sdílením tohoto plánu se členy repozitáře?“*

Před klonováním, kopírováním, commitem nebo pushem:
- Potvrď výslovný souhlas klienta pro tento plán a publikum repozitáře. Obecné „jo, publikuj“ nestačí.
- Ověř soukromou viditelnost pomocí metadat repozitáře jen pro čtení; neodvozuj ji z názvu repozitáře ani organizace.
- Pokud je repozitář veřejný, viditelnost nejde ověřit, nebo chybí souhlas klienta, nech `final_plan.md` lokálně, vysvětli, co brání publikaci, a požádej o soukromé umístění nebo chybějící potvrzení. Dokud kterákoli podmínka není splněná, neklonuj, nekopíruj, necommituj ani nepushuj.

Teprve když jsou splněné obě podmínky:
- Naklonuj (nebo předpokládej naklonovaný) cílový repozitář
- Přepni se na feature větev, nebo pushuj přímo do main podle preference uživatele
- Zkopíruj `final_plan.md` do cílové cesty
- Uprav přílohu tak, aby používala cesty relativní k repozitáři (ne cesty na počítači)
- Commit + push
- Potvrď s URL commitu

Pokud ne: nech plán lokálně. Hotovo.

V ČR/EU: plán může obsahovat osobní údaje (jména členů týmu, zákazníků, data z CRM) — sdílení s dalšími lidmi musí být v souladu s GDPR; před publikací zvaž anonymizaci.

### Krok 3.5 — Označ jako finalizované

Nastav v `progress.md` `phase: finalized` a vyplň `last_updated`. Je to koncový stav, který zabrání tomu, aby budoucí spuštění `/marketing-plan` plán potichu přepsalo (viz krok 1.1.2, případ 6).

---

## Obnovení plánu

Obnovení práce se řídí výhradně rozhodovacím stromem v kroku 1.1.2 výše — při každém spuštění kontroluj stav v tomto pořadí.

Pokud uživatel řekne *„začni znovu“* → zeptej se, jestli chce existující složku smazat, nebo ji nejdřív přesunout do `archive/`; nepřepisuj potichu.
Pokud uživatel řekne *„předělej sekci X“* → odškrtni to políčko v `progress.md`, smaž `sections/0X.md` a napiš sekci znovu.

## Chyby, na které si dát pozor

- **Vynechání dotazníku.** Plán napsaný bez pořádného vstupního dotazníku je obecný a nepřežije první setkání se zakladatelem. Vždy proveď celý desetibodový dotazník, pokud se ho uživatel výslovně nevzdá.
- **Předstírání, že data existují.** Pokud číslo nemůžeš potvrdit (současné MRR, míra udržení atd.), nehádej. Označ ho v plánu `[TBD — potvrdit s týmem]` a přidej do otevřených rozhodnutí.
- **Ignorování brand voice.** Pokud má klient silný hlas (většina ho má), každá sekce ho musí respektovat. Než napíšeš jakýkoli text blízký copy, přečti si pravidla hlasu.
- **Vycpávání banky nápadů.** Sekce 12 je komplexní jen tehdy, když obsahuje seznam vynechaných nápadů s důvody. Nevycpávej ji nápady, které zjevně nesedí, jen abys dosáhl 139.
- **Zamlčování nepříjemných metrik.** Pokud je churn vysoký nebo aktivace nízká, pojmenuj to v Současném stavu. Zakladatelé přes cukrování vidí.
- **Zapomenutí na logiku fází financování.** Pokud je klient uprostřed fundraisingu, plán musí vysvětlit, co se změní po uzavření kola. Bez toho se z plánu stane seznam přání.
