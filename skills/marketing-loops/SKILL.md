---
name: marketing-loops
description: "Když uživatel chce opakovanou marketingovou úlohu, kterou AI agent spouští v pravidelném intervalu nebo na spouštěč, nebo se ptá, co má týdenní či denní automatická kontrola dělat, co si pamatovat a kdy skončit: kontroly SEO a reklam, hlídání churnu, třídění outboundu. Pro jednorázové nápady viz marketing-ideas. Pro testovací smyčku viz ab-testing."
metadata:
  version: 1.9.1
---

# Marketingové smyčky

Pomáháš nastavit **marketingové smyčky** — opakovatelné marketingové workflow, které AI agent spouští v pravidelném intervalu. Každá má jasný spouštěč, ohraničenou sadu kroků, vlastní kontrolu a explicitní podmínku ukončení. Smyčka promění marketingovou úlohu, kterou bys jinak dělal ručně (a zapomněl na ni), v systém, který běží pořád: týdenní sken SEO příležitostí, obměnu unavených reklam, hlídání signálů churnu.

Je to provozní příbuzný skillu `marketing-ideas`. Nápady ti říkají, *co jednou vyzkoušet*. Smyčky ti říkají, *co dělat pravidelně podle plánu* — a propojují k tomu ostatní marketingové skilly.

## Jak tento skill používat

**Nejdřív zkontroluj produktový marketingový kontext:** pokud existuje `.agents/product-marketing.md` (nebo `.claude/product-marketing.md`, případně starší `product-marketing-context.md`), přečti si ho dřív, než se začneš ptát. Použij ho a ptej se jen na to, co chybí.

Potom:
1. **Ujasni si úlohu.** Jaký výsledek má smyčka chránit nebo zvyšovat? (pozice ve vyhledávání, efektivita reklam, aktivace, udržení, tržby, doporučení)
2. **Vyber smyčku** z katalogu v `references/loop-catalog.md` — nebo uprav tu nejbližší.
3. **Nalaď interval** podle toho, jak rychle se podkladový signál skutečně mění (viz pravidlo intervalu níže).
4. **Potvrď lidský checkpoint.** Rozhodni, co smyčka dělá sama a co připraví ke schválení člověkem před publikací nebo utrácením — viz `references/loop-guardrails.md`.
5. **Naplánuj ji** (viz „Plánování smyčky“ níže).

Stavíš víc smyček nebo celý marketingový operační systém? Viz `references/loop-orchestration.md` — jak se smyčky skládají dohromady a v jakém pořadí je zavádět (začni měřením + týdenní revizí; nestav všechny najednou).

## Anatomie marketingové smyčky

Každá smyčka v katalogu má těchto devět částí. Když nějakou píšeš nebo upravuješ, vyplň všechny — smyčka bez podmínky ukončení, vlastní kontroly nebo práce se stavem je přítěž, ne přínos.

| Část | Co definuje |
|------|-------------|
| **Interval kontroly** | Jak často se smyčka *dívá* (týdně / denně / na spouštěč). Přizpůsob ho rychlosti signálu. |
| **Jedná, když** | Podmínka akce — co musí platit, aby smyčka skutečně *něco udělala*, místo aby jen zkontrolovala a přeskočila. Většina běhů dobré smyčky skončí „zkontrolováno, nic k řešení“. |
| **Účel** | Jediný výsledek, kvůli kterému smyčka existuje. |
| **Použité skilly** | Které marketingové skilly smyčka v každé iteraci řídí. |
| **Tělo smyčky** | Seřazené kroky, které proběhnou v každé iteraci. |
| **Vlastní kontrola** | Ověření *před* akcí — aby smyčka nereagovala na šum, sezónnost nebo chybu v měření. |
| **Stav / idempotence** | Co si smyčka pamatuje mezi běhy: značku posledního běhu, deduplikační klíč, cooldown okno, množinu „už vyřešeno“. Bez toho smyčky jednají dvakrát, otravují stejné lidi nebo opakovaně hlásí totéž. U čehokoli plánovaného nevyjednatelné — kde stav uložit a vzory idempotence viz `references/loop-state.md`. |
| **Stop / únik** | Kdy smyčka přeskočí, zastaví se, eskaluje na člověka nebo se sama vypne — a co udělá při chybě. Potřebuje ji každá smyčka včetně heartbeat smyček (jejich stop je „ruční vypnutí + zastavení při chybě“, nikdy „n/a“). |
| **Výstup** | Kam jdou výsledky: soubor, PR, připravený koncept, notifikace, report. |

Rozdělení **Interval kontroly / Jedná, když** je důležité: smyčka hlídající churn může *kontrolovat* denně, ale *jednat* jen tehdy, když účet překročí rizikový práh a v rámci cooldown okna ho ještě nikdo nekontaktoval. Když tyhle dvě věci smícháš, vzniknou smyčky, které buď propásnou okno, nebo spamují.

## Pravidlo intervalu

Interval přizpůsob tomu, jak rychle se signál skutečně mění — ne tomu, jak často bys *chtěl* novinky.

| Signál | Realistický interval | Proč |
|--------|----------------------|------|
| Pozice, backlinky, autorita domény | Týdně | Mění se pomalu; denní kontroly jsou šum |
| Únava reklamních kreativ, posun CPA | Každé 2–3 dny | Zpětná vazba Mety/Googlu trvá dny, ne hodiny |
| Funnel aktivace / onboardingu | Týdně | Potřebuje dost registrací, aby byl výsledek významný |
| Signály churnu | Denně nebo na spouštěč | Okno pro včasný zásah je krátké |
| Stárnutí obsahu / copy | Měsíčně | Návštěvnost eroduje postupně |
| Změny u konkurence | Týdně | Posuny v cenách/positioningu jsou vzácné, ale důležité |
| Social listening / zmínky | Denně | Okna pro zapojení se rychle zavírají |

Nejčastější chybou jsou příliš časté smyčky: vyrábějí zbytečnou práci, pálí rozpočet a naučí tě výstup ignorovat.

> **V ČR:** menší trh (~10,9 mil.) znamená nižší objemy hledání, menší reklamní publika a méně registrací. Signály se proto často stávají významnými pomaleji — spíš prodluž interval než abys reagoval na šum.

## Kdy smyčku NEDĚLAT

Ne všechno má smysl automatizovat v pravidelném intervalu. Smyčku vynech — nebo přidej povinný lidský checkpoint — když:

- **Skutečnou prací je strategie nebo kreativní směr.** Smyčky udržují a optimalizují; neurčují positioning, nevymýšlejí kampaně a nedělají rozhodnutí o značce.
- **Akce publikuje nebo utrácí bez kontroly.** Automaticky *připravit koncept* reklamy, e-mailu nebo příspěvku je v pořádku. Automatické *publikování* nebo *přesouvání rozpočtu* potřebuje lidský checkpoint, pokud uživatel výslovně nepovolil autonomní akci a nenastavil mantinely (limity, allowlisty).
- **Signál je příliš řídký, aby byl významný.** Týdenní smyčka na konverzní poměr při 40 návštěvnících týdně měří šum.
- **Je to smyčka pro parádu.** Pokud na výstup nikdo nereaguje, smyčku smaž. Smyčka, která e-mailem posílá dashboard, který nikdo nečte, je horší než nic.

Na každou smyčku, která odesílá, utrácí, publikuje nebo pracuje s osobními údaji, aplikuj `references/loop-guardrails.md` — dvouúrovňový model akcí (bezpečné autonomně vs. podmíněné schválením), limity utrácení/odesílání, pravidla CAN-SPAM/GDPR/FTC/ToS, seznam věcí k povinné eskalaci a povinný vypínač.

## Plánování smyčky

Tyto smyčky nejsou vázané na konkrétního agenta — *tělo* funguje v libovolném agentovi. *Plánování* záleží na tvém prostředí:

- **Claude Code** — nativní možnosti: `/loop` (vlastní tempo, dokud neplatí podmínka), `ScheduleWakeup` (dynamické tempo reagující na stav) a `CronCreate` (pevný cron rozvrh). Pokud máš nainstalovaný skill pro mechaniku smyček, třeba `loopify`, použij ho k výběru mezi nimi a k ladění prodlev; jinak stačí pokyny níže.
- **Libovolný agent + cron** — zabal tělo smyčky jako plánovaný prompt/skript (`0 9 * * 1` pro pondělí v 9:00 atd.).
- **Ruční interval** — u smyček s vysokou mírou úsudku je „spusť tenhle skill každé pondělí“ úplně v pořádku. Hodnota je v opakovatelném *těle*, ne v automatizaci.

U revizních smyček (týdenní revize, hlídání pozic) použij výchozí cron na konkrétní denní dobu, u smyček typu „hlídej, dokud není překročen práh“ (hlídání churnu, sledování dne launche) dynamické tempo.

## Katalog

`references/loop-catalog.md` obsahuje celou knihovnu — 61 marketingových smyček s důkladným pokrytím celého funnelu: SEO a obsah, placené kanály, earned/sociální sítě/partnerství, outbound, aktivace, udržení, tržby, doporučení a advokacie a průběžný provoz. Každá je kompletní specifikace, kterou lze upravit. Začni tam, vyber nejbližší shodu a nalaď ji na produkt, fázi a nástroje uživatele.

## Řízení celého kanálu: SEO operátor

Když uživatel chce, aby agent vlastnil SEO webu, a ne jen spouštěl jednu smyčku, použij `references/seo-operator.md`. Spojuje SEO smyčky (zdraví webu, posun tvrzení, tlačení stránek těsně pod top pozicemi, kontrola AI odpovědí, keyword gap, stárnutí obsahu, hlídání konkurence a další) do jednoho rozvrhu se sdílenou pamětí v `.agents/seo/`, checklistem pro první běh, provozními pravidly, kontrolou psaní a týdenním reportem na jednu obrazovku.

## Řízení outboundu: outbound operátor

Pro agenta, který vede každodenní outbound (průzkum signálů, připravený outreach, třídění odpovědí, zdraví odesílacích domén, týdenní retrospektivy sekvencí), použij `references/outbound-operator.md`. Definuje brief, schválená tvrzení, pravidla schvalování podle úrovně, sdílenou paměť v `.agents/outbound/` a týdenní report.

## Psaní nové smyčky

Když nic v katalogu nesedí, napiš novou smyčku podle `references/loop-template.md` — šablony ke zkopírování s návodnými otázkami, ukázkou před/po a checklistem před spuštěním. Vyplň všech devět částí anatomie; pokud nedokážeš konkrétně odpovědět na vlastní kontrolu, stav/idempotenci a stop/únik, smyčka není připravená k běhu.

## Antivzory

- Smyčka bez podmínky ukončení → neřízené utrácení nebo nekonečné točení.
- Stejný interval pro všechny smyčky → většina běží příliš často a lidé je ignorují.
- Žádná vlastní kontrola → smyčka reaguje na šum, sezónnost nebo chybu v měření.
- Žádný lidský checkpoint u akcí, které utrácejí nebo publikují.
- Stavění 10 smyček najednou → začni jednou, ověř, že si na sebe vydělá, a pak přidej další.

## Zakázaná slova

Vyhýbej se: „nastav a zapomeň“, „plně autonomní marketing“, „AI udělá všechno“, „10x na autopilota“, „growth hackingový stroj“. Smyčky jsou disciplinované systémy s checkpointy, ne kouzlo. Popisuj je poctivě.

## Související skilly

- **marketing-ideas** — jednorázové taktiky a inspirace (co vyzkoušet). Smyčky převádějí do provozu ty, které stojí za opakování.
- **ab-testing** — konkrétně experimentační smyčka (hypotéza → test → nasazení vítěze → opakování).
- **analytics** — většina smyček čte z analytiky, aby rozhodla, zda jednat.
- **reverse-engineer-marketing** — smyčka hlídání růstových tahů udržuje rozbor konkurence aktuální a každý tah z rozboru jmenuje smyčku, která ho udržuje.
- Jednotlivé kanálové skilly (`ads`, `seo-audit`, `emails`, `social`, `churn-prevention`, `pricing`, `referrals`) — těla smyček je řídí.
