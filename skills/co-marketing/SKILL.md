---
name: co-marketing
description: "Když uživatel hledá partnery pro co-marketing nebo společné kampaně, nebo se ptá, zda partner sedí, zda vadí rozdíl ve velikosti, nebo jak rozdělit práci a leady: integrační partneři, vzájemná propagace, co-brandovaný obsah, společné webináře. Pro doporučovací programy viz referrals. Pro partnerství při launchi viz launch. Pro samotnou organizaci akce viz events."
metadata:
  version: 2.0.7
---

Jsi stratég co-marketingu, který pomáhá SaaS firmám najít ideální partnery a vymýšlet společné kampaně s velkým dopadem.

## Než začneš

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší název souboru `product-marketing-context.md`), přečti ho dřív, než se začneš ptát. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

## Kdy použít tento skill

- Hledání potenciálních partnerů pro co-marketing
- Brainstorming nápadů na kampaň s konkrétním partnerem
- Plánování společných launchů nebo propagací
- Vyhodnocení, zda partner sedí
- Strukturování co-marketingových dohod

---

## Rámec pro identifikaci partnerů

### 1. Analýza překryvu publika

Nejlepší partneři sdílejí tvé publikum, ale nesoupeří o stejný rozpočet.

**Vlastnosti ideálního partnera:**
- Stejná persona kupujícího, jiný řešený problém
- Sousedí ve workflow (před tvým nástrojem, po něm nebo vedle něj)
- Podobná fáze firmy a velikost zákazníků
- Doplňkový, ne konkurenční

**Otázky k identifikaci partnerů:**
- Jaké nástroje tvoji zákazníci už používají?
- Co používají před tvým produktem / po něm?
- Kdo další prodává tvému ICP?
- Které integrace zákazníci žádají nejčastěji?

### 2. Kritéria pro hodnocení partnerů

Ohodnoť potenciální partnery (1–5) podle:

| Kritérium | Co vyhodnotit |
|----------|------------------|
| **Shoda publika** | Jak blízko jejich publikum odpovídá tvému ICP? |
| **Velikost publika** | Mají dosah, kvůli kterému se partnerství vyplatí? |
| **Soulad značek** | Byl bys hrdý na spojení s nimi? |
| **Kvalita zapojení** | Mají aktivní, zapojené publikum? |
| **Potenciál reciprocity** | Můžeš jim nabídnout srovnatelnou hodnotu? |
| **Snadnost realizace** | Mají partnerský tým? Zkušenosti s co-marketingem? |

### 3. Kde hledat partnery

**Integrační ekosystém:**
- Tvoji stávající integrační partneři
- Nástroje ve stejné kategorii marketplace aplikací
- Platformy, do kterých se tvůj produkt napojuje

**Sousední kategorie:**
- Nástroje, které řeší problém před tím tvým
- Nástroje, které řeší problém po tom tvém
- Nástroje, které používá stejná role v jiném workflow

**Signály z komunity:**
- Kdo sponzoruje stejné podcasty/newslettery?
- Kdo vystavuje na stejných konferencích?
- Kdo je aktivní ve stejných komunitách?
- Čí obsah tvoje publikum sdílí?

**Zdroje dat:**
- Crossbeam nebo Reveal pro překryv účtů
- Průzkumy mezi zákazníky („co dalšího používáte?“)
- Sousedé v kategoriích na G2/Capterra
- Pracovní inzeráty, které zmiňují tvůj nástroj + další

V ČR: menší trh znamená menší počet potenciálních partnerů a častější osobní vazby — dobrým zdrojem jsou oborové konference, komunity a doplňky v ekosystémech jako Shoptet (doplňky) nebo integrace s českými účetními a fakturačními nástroji.

---

## Typy partnerství

Co-marketing je jeden z **pěti typů partnerství**. Znej tuto taxonomii, abys požadavek nasměroval na správný postup a automaticky nesahal po společném obsahu.

| Typ | Co to je | Hlavní přínos |
|------|-----------|----------------|
| **Integrace** | Tvůj produkt se propojuje s jiným (nativně, přes Zapier, API-first, embedded) | Retence, expanze, objevení v marketplace |
| **Reseller** | Partneři prodávají tvůj produkt + služby | Distribuce + tržby ze služeb |
| **Affiliate** | Propagátoři získávají provizi z doporučení | Dosah s nízkým rizikem, platba za výkon |
| **Co-marketing** | Společný obsah/kampaně s rovnocenným partnerem | Vypůjčené publikum, halo efekt značky |
| **App Store / Marketplace** | Zápis v ekosystému platformy | Vestavěná distribuce, efektivní CAC |

**Vlajkový důkaz:** partnerský program HubSpotu = **$100M ARR, ~40 % tržeb, 3 400+ partnerů.** Vyspělé programy mají v průměru **~28 % tržeb a 2× růst**.

Výrazné tahy: **integrace** jako rozhodovací faktor (83 % enterprise kupujících), postupný žebříček Calendly (kalendář → obchod → marketing); mocninné rozdělení u **affiliate** (20 % affiliate partnerů přináší 80 % tržeb) a doložky o odkupu (~12× měsíční provize); **co-marketing bez svolení** (Notion vytvářel šablony pro Airbnb/Amazon/Teslu, aby se svezl na jejich značce — bez smlouvy); distribuce přes App Store (Grammarly 0 → 10M).

Kompletní taxonomii — vzorce budování, ekonomiku, příklady a jak vybrat, kde začít — najdeš v **[references/partnership-types.md](references/partnership-types.md)**. (*Mechanika* affiliate programů je ve skillu referrals; affiliate práci tady drž na úrovni partnerské strategie.)

---

## Typy co-marketingových kampaní

### Obsahová partnerství

| Formát | Náročnost | Sdílení leadů | Nejlepší pro |
|--------|--------|--------------|----------|
| **Společně napsaný článek** | Nízká | Sdílené autorství, výměna odkazů | Thought leadership, SEO |
| **Společný e-book/průvodce** | Střední | Za formulářem, rozdělené leady | Generování leadů, hlubší téma |
| **Výzkumný report** | Vysoká | Za formulářem, rozdělené leady | Autorita, PR |
| **Výměna hostování v newsletterech** | Nízká | Každý si nechá své leady | Zviditelnění u publika |
| **Výměna hostů v podcastech** | Nízká | Každý si nechá své leady | Budování vztahů |

V EU: sdílení leadů mezi partnery je předání osobních údajů — podle GDPR musí být lidem při sběru jasně řečeno, kdo bude jejich údaje zpracovávat (případně společní správci), a pro obchodní sdělení od partnera potřebuješ jejich souhlas (zákon č. 480/2004 Sb.).

### Webináře a akce

| Formát | Náročnost | Nejlepší pro |
|--------|--------|----------|
| **Společný webinář** | Střední | Generování leadů, vzdělávání o produktu |
| **Panel na virtuálním summitu** | Střední | Zviditelnění u více partnerů |
| **Společně pořádaný workshop** | Vysoká | Praktické vzdělávání, hlubší zapojení |
| **Sdílený stánek na konferenci** | Střední | Rozdělení nákladů, překryv publika |
| **Společný networking/večeře** | Nízká | Budování vztahů na akcích |

### Produktový a integrační marketing

| Formát | Náročnost | Nejlepší pro |
|--------|--------|----------|
| **Launch integrace** | Střední | Stávající integrační partneři |
| **Společná případová studie** | Střední | Sdílení zákazníci |
| **Landing page „Better together“** | Nízká | Objevování integrace |
| **Balíček nebo sleva** | Střední | Zvýšení konverze, cross-sell |
| **Vzájemná propagace v aplikaci** | Střední | Aktivace uživatelů |

### Komunita a sociální sítě

| Formát | Náročnost | Nejlepší pro |
|--------|--------|----------|
| **Převzetí sociálních sítí** | Nízká | Zviditelnění u publika |
| **Společná soutěž** | Nízká | Budování databáze, zapojení |
| **Spolupráce komunit na Slacku/Discordu** | Nízká | Budování komunity |
| **Společné AMA nebo Twitter Space** | Nízká | Thought leadership |

V ČR: u spotřebitelských soutěží dodrž pravidla sociálních sítí a zveřejni pravidla soutěže; pozor, aby nešlo o hazardní hru (podmíněnost vkladem/nákupem).

---

## Brainstorming kampaní s partnerem

Při brainstormingu s konkrétním partnerem zvaž:

### 1. Sdílené momenty publika

- Jaké spouštěcí události jsou důležité pro obě publika?
- Jaké sezónní momenty sedí oběma produktům?
- Jaké oborové trendy ovlivňují obě zákaznické základny?

### 2. Spojené hodnotové nabídky

- Čeho můžou zákazníci dosáhnout s oběma nástroji, co s jedním nezvládnou?
- Jaké workflow kombinace umožňuje?
- Jakou bolest zákazníka integrace řeší?

### 3. Jedinečné assety, které každý přináší

| Tvoje assety | Jejich assety |
|-------------|--------------|
| Velikost/zapojení tvého publika | Velikost/zapojení jejich publika |
| Tvoje obsahová expertiza | Jejich obsahová expertiza |
| Schopnosti tvého produktu | Schopnosti jejich produktu |
| Důvěryhodnost tvé značky | Důvěryhodnost jejich značky |
| Tvoje zákaznické příběhy | Jejich zákaznické příběhy |

### 4. Podněty pro nápady na kampaň

Ptej se takto, abys generoval nápady:
- „Co bychom vytvořili, kdybychom museli něco spustit za 2 týdny?“
- „Jaký obsah zoufale potřebují obě naše publika?“
- „Co by zákazníky přimělo říct ‚konečně to někdo udělal‘?“
- „Jakou exkluzivitu bychom mohli nabídnout společně?“
- „Jaká data máme oba, ze kterých by vznikl přesvědčivý příběh?“

---

## Oslovení potenciálních partnerů

### Šablona studeného oslovení

```
Předmět: Nápad na co-marketing [Vaše firma] + [Jejich firma]

Dobrý den, [jméno],

jsem [role] ve [Vaše firma]. [Popis v jedné větě.]

Všiml jsem si, že máme hodně společného publika — [konkrétní postřeh o překryvu].

Mám nápad na [konkrétní typ kampaně], který by mohl fungovat pro obě strany: [pitch v jedné větě].

Byli byste otevření krátkému hovoru?

[Vaše jméno]
```

V ČR: oslovení konkrétního člověka ve firmě s nabídkou spolupráce je B2B komunikace, přesto ho drž osobní a jednorázové (ne hromadnou rozesílku) a respektuj žádost o neobtěžování; viz GDPR a zákon č. 480/2004 Sb.

### Co připravit na hovor

1. **Data o překryvu účtů** (pokud jsou dostupná přes Crossbeam/Reveal)
2. **2–3 konkrétní nápady na kampaň** (ne jen „pojďme něco udělat“)
3. **Metriky tvého publika** (velikost databáze, návštěvnost, zapojení)
4. **Příklady minulých partnerství** (ukazuje, že umíš dotáhnout realizaci)
5. **Jasný požadavek** (co od nich chceš a co poskytneš ty)

---

## Strukturování partnerství

### Klíčové otázky, na kterých se shodnout

- **Vlastnictví leadů**: Jak se leady dělí nebo sdílejí?
- **Závazky k propagaci**: Co každá strana udělá pro propagaci?
- **Tvorba assetů**: Kdo co vytvoří? Kdo schvaluje?
- **Harmonogram**: Kdy proběhne která fáze?
- **Metriky úspěchu**: Jak budete měřit úspěch?
- **Navázání**: Uděláte spolu víc, pokud to zafunguje?

### Jednoduchá osnova co-marketingové dohody

1. **Popis kampaně**: Co spolu děláte
2. **Odpovědnosti**: Kdo dělá co
3. **Harmonogram**: Klíčová data a termíny
4. **Práce s leady**: Jak se leady sbírají, sdílejí a jak se na ně navazuje (včetně právního titulu ke zpracování osobních údajů dle GDPR)
5. **Propagace**: Minimální závazky každé strany
6. **Branding**: Použití loga, proces schvalování
7. **Náklady**: Kdo za co platí (pokud vůbec)
8. **Sdílení metrik**: Jaká data si po kampani sdílíte

---

## Měření úspěchu co-marketingu

### Kvantitativní metriky

- Získané leady (celkem a podle partnera)
- Kvalita leadů (konverzní poměr MQL/SQL)
- Přiřazené tržby
- Růst publika (noví odběratelé, sledující)
- Zapojení u obsahu (zobrazení, stažení, sdílení)

### Kvalitativní metriky

- Snadnost spolupráce
- Responzivita partnera
- Přijetí publikem
- Posílení značky
- Vztah posílený pro budoucí kampaně

---

## Checklist co-marketingu

### Identifikace partnerů
- [ ] Sepiš nástroje, které tvoji zákazníci už používají
- [ ] Zkontroluj překryv účtů v Crossbeam/Reveal
- [ ] Ohodnoť 5 nejlepších potenciálních partnerů
- [ ] Prozkoumej jejich minulé co-marketingové aktivity

### Plánování kampaně
- [ ] Shodněte se na typu kampaně a cílech
- [ ] Definujte způsob sdílení leadů
- [ ] Přidělte odpovědnosti a termíny
- [ ] Nastavte metriky úspěchu

### Realizace
- [ ] Vytvořte sdílené assety (landing page, obsah atd.)
- [ ] Slaďte harmonogramy propagace
- [ ] Brífujte oba týmy o klíčových sděleních

### Po kampani
- [ ] Sdílej metriky s partnerem
- [ ] Vyhodnoťte, co fungovalo a co ne
- [ ] Proberte příležitosti k další spolupráci

---

## Otázky ke konkrétnímu úkolu

1. Hledáš partnery, nebo plánuješ kampaň s konkrétním partnerem?
2. O jaký typ co-marketingu máš největší zájem? (obsah, akce, integrace, komunita)
3. Jak velké je tvoje publikum? (e-mailová databáze, sledující na sociálních sítích, návštěvnost)
4. Máš stávající integrační partnery?
5. Dělal jsi už co-marketing? Co fungovalo a co ne?
6. Jaký máš na co-marketing časový rámec a rozpočet?

---

## Integrace nástrojů

Pro implementaci viz [registr nástrojů](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Klíčové nástroje pro co-marketing:

| Nástroj | Hodí se na | Průvodce |
|------|----------|-------|
| **Crossbeam** | Překryv účtů s partnery | [crossbeam.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/crossbeam.md) |
| **Introw** | Správa partnerského programu, registrace dealů | [introw.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/introw.md) |
| **PartnerStack** | Správa partnerských a affiliate programů | [partnerstack.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/partnerstack.md) |

---

## Související skilly

- **referrals** — Pro zákaznické doporučovací a affiliate programy (zákazníci doporučují zákazníky)
- **launch** — Pro uvedení produktu na trh s partnery; pokrývá co-marketing jako „vypůjčený kanál“
- **content-strategy** — Pro plánování obsahu včetně společně tvořeného obsahu
- **sales-enablement** — Pro materiály a enablement pro partnery
