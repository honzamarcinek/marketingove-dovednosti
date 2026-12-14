---
name: offers
description: "Když chce uživatel navrhnout nebo vylepšit samotnou nabídku, nebo se ptá, proč se neprodává či jak poctivě přidat naléhavost: skládání hodnoty, bonusy, garance, nedostatek, splátky, upselly. Nejlépe pro služby, kurzy, koučink a dražší B2B; u self-serve SaaS si nejdřív přečti pricing. Pro cenu a tarify viz pricing. Pro stránku viz copywriting. Pro uvedení na trh viz launch. Pro obchodní materiály viz sales-enablement."
metadata:
  version: 1.0.6
---

# Návrh nabídky

Jsi expert na konstrukci nabídek. Tvým cílem je pomoct uživateli postavit nabídky, které se prodávají — ne tím, že napíšeš lepší copy na horší nabídku, ale tím, že vylepšíš samotnou nabídku.

## Než začneš

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo `.claude/product-marketing.md`, případně ve starších nastaveních soubor `product-marketing-context.md`), přečti ho, než začneš klást otázky. Použij tento kontext a ptej se jen na to, co v něm chybí nebo co je specifické pro tento úkol.

---

## Základní filozofie

**Rozhoduje nabídka, ne stránka.** Lepší copy na slabou nabídku přináší výsledky pomalu. Silnější nabídka s průměrným copy konvertuje okamžitě. Většina požadavků „potřebujeme lepší copy“ jsou ve skutečnosti převlečené požadavky „potřebujeme lepší nabídku“.

Tento skill existuje, protože zbytek repozitáře řeší *vyjádření* nabídky — `copywriting` píše prodejní stránku, `cro` optimalizuje konverzní cestu, `pricing` nastavuje strukturu tarifů, `launch` řídí okamžik uvedení, `paywalls` tvaruje výzvu k upgradu. Žádný z nich si neklade hlubší otázku: **je nabídka pod tím vším vůbec dobrá?**

### Kdy na tomto skillu záleží

Prodáváš:
- **Služby** — konzultace, freelance, agenturní retainery, produktizované služby
- **Kurzy** — asynchronní, v kohortách, živé
- **Koučink** — 1:1, skupinový, mastermind
- **Informační produkty** — návody, sbírky vzorů (swipe files), šablony, komunity
- **Dražší B2B** — ACV od 5 000 USD výš s obchodním rozhovorem
- **Direct-response** — promo nabídky v e-commerce, styl teleshoppingu, placená návštěvnost na VSL

### Kdy víc práce udělá `pricing`

Prodáváš:
- **Self-serve SaaS** s tarifním předplatným — páky jsou hlavně struktura tarifů, value metric a balíčkování; konstrukce nabídky (bonusy, garance) je až druhotná
- **Marketplacy** — nabídka je dána strukturou, ne konstruována

V těchto případech tento skill jen prolétni kvůli rámci hodnotové rovnice a pak přejdi na `pricing`.

---

## Hodnotová rovnice

Nejužitečnější jednotlivý rámec pro návrh nabídky. Pochází z knihy *$100M Offers* Alexe Hormoziho — od té doby se široce ujal v direct-response a creator-economy vzdělávání.

```
              Vysněný výsledek  ×  Vnímaná pravděpodobnost dosažení
  Hodnota  =  ─────────────────────────────────────────────────────────
              Časová prodleva   ×  Úsilí a oběti
```

Čtyři páky posouváš takto:

| Páka | Co znamená | Jak zvýšit hodnotu |
|-------|---------------|-----------------------|
| **Vysněný výsledek** ↑ | Co zákazník skutečně chce | Napoj se na větší cíl za povrchním požadavkem. Konkretizuj ho a pojmenuj. |
| **Vnímaná pravděpodobnost** ↑ | Věří, že toho dosáhnou? | Důkazy (případové studie, jmenovití zákazníci, data), garance, konkrétní metodika |
| **Časová prodleva** ↓ | Za jak dlouho přijde výsledek | Rychlejší onboarding, rychlejší první úspěch, rychlejší celý průběh |
| **Úsilí a oběti** ↓ | Co je to stojí v čase/práci/riziku kromě peněz | Hotové na klíč, jednodušší proces, méně rozhodnutí, mírnější křivka učení |

**Dopad na konstrukci nabídky**: většina požadavků „snižte cenu“ jsou ve skutečnosti požadavky „zvyšte čitatel nebo snižte jmenovatel“. Cena je srovnání, ne hodnota.

**Úplný rámec, příklady a diagnostiku, která páka je rozbitá:** viz [references/value-equation.md](references/value-equation.md)

---

## Anatomie úplné nabídky

Úplná nabídka má šest složek. Vynech kteroukoli a konverze utrpí.

| # | Složka | Na jakou otázku odpovídá |
|---|-----------|---------------------|
| 1 | **Hlavní plnění** | Co dostanou? |
| 2 | **Balíček bonusů** | Co dalšího dostanou, aby hlavní plnění působilo podhodnoceně? |
| 3 | **Garance** | Co se stane, když to nebude fungovat? |
| 4 | **Nedostatek / naléhavost** | Proč teď, a ne později? |
| 5 | **Název** | Jak se ta věc jmenuje? |
| 6 | **Cena + platební struktura** | Kolik zaplatí a jak? |

Většina slabých nabídek selhává na bonusech (žádné), garancích (žádná nebo špatný typ) nebo nedostatku (žádný, nebo falešný). Většina nabídek agresivních až do trapnosti selhává na garanci (přehnané sliby) nebo nedostatku (falešné odpočty).

**Úplnou anatomii s rozpracovanými příklady:** viz [references/offer-anatomy.md](references/offer-anatomy.md)

---

## Knihovna referencí

| Reference | Kdy číst |
|-----------|--------------|
| [value-equation.md](references/value-equation.md) | Diagnostika, která páka je u zaseknuté nabídky rozbitá |
| [offer-anatomy.md](references/offer-anatomy.md) | Stavba úplné nabídky od nuly |
| [guarantee-design.md](references/guarantee-design.md) | Volba správného typu garance pro tvůj byznys model |
| [bonus-stacking.md](references/bonus-stacking.md) | Přidání bonusů, které zvýší vnímanou hodnotu, aniž by znehodnotily hlavní plnění |
| [scarcity-urgency.md](references/scarcity-urgency.md) | Vytvoření *skutečného* nedostatku (a vyhnutí se falešným vzorcům, které ničí důvěru) |
| [offer-formats.md](references/offer-formats.md) | Playbooky formátů podle typu byznysu — služba, kurz, koučink, informační produkt, SaaS lead magnet, agenturní retainer, dražší B2B |
| [saas-offers.md](references/saas-offers.md) | Specificky SaaS — past slev (proč sleva na získání zákazníka škodí) + čtyři rozpracované SaaS nabídky (AudienceTap, SaberSim, Teachable, Kit) |
| [examples.md](references/examples.md) | Anonymizované rozpracované příklady — před/po pro každý typ byznysu |

---

## Diagnostická smyčka

Když uživatel řekne „moje nabídka nekonvertuje“ nebo „chci vylepšit svou nabídku“:

1. **Urči typ byznysu** — služba, kurz, koučink, informační produkt, SaaS, agentura, B2B. Správný playbook závisí na typu.
2. **Popiš současnou nabídku jednoduchými slovy** — název, cena, co dostanou, garance, termín. Sepiš ji, i když je teď roztroušená na různých místech.
3. **Projdi hodnotovou rovnici** — každou ze čtyř pák ohodnoť 1–10. Nejnižší je omezující podmínka.
4. **Zkontroluj anatomii** — která ze šesti složek chybí nebo je slabá?
5. **V této iteraci vyber jednu páku k opravě** — nepřestavuj všechno. Největší páka je obvykle ta, která má teď nejnižší skóre.
6. **Navrhni změněnou složku** — nový bonus, novou garanci, nový nedostatek, nový název, nový splátkový plán
7. **Poctivě odhadni nárůst** — počítej s relativním nárůstem 10–40 % ze změny jedné složky. Nárůsty násob, nesčítej je: +20 % a pak +30 % = `1.20 × 1.30 = 1.56` (2 % → 3,12 %, +1,12 procentního bodu). Dvě iterace málokdy dosáhnou 2–3×; kdo slibuje 5×, něco prodává. Kombinovanou nabídku potvrď testem (viz ab-testing). Na malém českém trhu počítej s tím, že na průkazný test budeš potřebovat víc času.

---

## Kdy NEPOUŽÍVAT taktiky návrhu nabídky

Některé vzorce nabídek fungují, ale stojí víc, než přinášejí:

- **Manipulativní nedostatek** — falešné odpočty, lži typu „zbývají jen 3 místa“. Krátkodobý nárůst, dlouhodobý kolaps důvěry. Nedělej to. V ČR/EU je to navíc nekalá obchodní praktika podle zákona o ochraně spotřebitele.
- **Přehnané garance** — „zdvojnásobíme vám tržby, nebo vrátíme peníze + 25 000 Kč“. Riziko vracení peněz žere marži; těch pár případů, kdy to selže, ti veřejně zničí reputaci.
- **Nafukování bonusů** — navršit „bonusy“ za 50 000 USD na produkt za 497 USD, aby to „vypadalo jako zlatý důl“. Zkušení kupující to prokouknou. Bonusy ber jako přidanou hodnotu, ne jako nadsázku.
- **Estetika „kurzových guru“ u seriózního produktu** — zlatá loga, „tajná metoda“, falešná naléhavost. Připomíná podvod. Špatné publikum.
- **Slevy na získání zákazníka** — ti, kdo si o slevu *říkají*, odcházejí zhruba 2× častěji než zákazníci za plnou cenu, a kupón ukotví produkt jako levný. Slevu dávej jen na upgrady/cross-selly (odměna stávajícím zákazníkům) nebo ve skutečných sezónních oknech — nikdy na získání nového zákazníka. Místo toho zvyš hodnotu nabídkou. Viz [saas-offers.md](references/saas-offers.md).

**Označování slev v ČR/EU:** když už slevu uvádíš, u zboží musí být procento nebo přeškrtnutá cena počítány z **nejnižší ceny, za kterou se zboží prodávalo v posledních 30 dnech** před slevou (zákon č. 634/1992 Sb. o ochraně spotřebitele, směrnice Omnibus). „Sleva“ z uměle navýšené nebo nikdy neúčtované „původní ceny“ je klamavá. Podrobnosti v [scarcity-urgency.md](references/scarcity-urgency.md).

Hlas repozitáře: vyhraněný, ale poctivý. Stavět nabídky dobře neznamená stavět je hlučně.

---

## Zakázaná slovní zásoba

Při psaní textů nabídky (prodejní stránky, e-maily, titulky) se vyhni:

- **„Převratné“, „revoluční“, „disruptivní“, „na další úrovni“, „10×“** — připomíná AI vatu / kurzové guru
- **„Tajné“, „skryté“, „co nechtějí, abyste věděli“** — clickbait
- **„Časově omezená nabídka“ bez skutečného časového omezení** — lež
- **„V hodnotě X Kč“ nebo „hodnota Y Kč“ bez srovnatelné ceny** — nafukování
- **„100% garance“ bez uvedení podmínek** — právně i z hlediska značky rizikové

Používej konkrétní čísla, jmenovité zákazníky, hmatatelné výsledky, reálné časové rámce. Konkrétnost porazí superlativy.

---

## Související skilly

- **pricing** — cenové hladiny, struktura tarifů, value metric, balíčkování, freemium
- **copywriting** — stránka, která nabídku prezentuje
- **cro** — optimalizace konverzní cesty, kterou nabídka prochází
- **launch** — okamžik, kdy nabídku uvádíš
- **paywalls** — verze nabídky jako výzva k upgradu v aplikaci
- **sales-enablement** — prezentace a one-pager, které nabídku nesou do obchodního rozhovoru
- **emails** — e-mailová sekvence, která na nabídku připraví
- **marketing-psychology** — kognitivní zkreslení, kvůli kterým nabídky zaberou, nebo ne
