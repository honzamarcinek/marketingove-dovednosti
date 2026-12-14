# Šablona smyčky

Šablona ke zkopírování pro psaní vlastní marketingové smyčky. Vyplň všech devět částí — smyčka bez **stavu/idempotence**, **vlastní kontroly** nebo **stopu/úniku** není systém, je to způsob, jak pravidelně dělat špatnou věc.

Než začneš, ověř si, že to vůbec *má být* smyčka (viz „Kdy smyčku NEDĚLAT“ v `SKILL.md`): opakuje se, řídí ji signál a nevyžaduje v každém běhu lidský úsudek nad strategií nebo kreativním směrem.

---

## Prázdná šablona (zkopíruj si ji)

```markdown
### Smyčka <název>
- **Interval kontroly**: <jak často se dívá — podle toho, jak rychle se signál mění, ne jak často bys chtěl novinky>
- **Jedná, když**: <podmínka akce — co musí platit, aby skutečně NĚCO UDĚLALA, místo aby jen zkontrolovala a přeskočila. Většina běhů by měla přeskočit.>
- **Účel**: <JEDINÝ výsledek, kvůli kterému smyčka existuje>
- **Použité skilly**: <které marketingové skilly smyčka v každém běhu řídí>
- **Tělo smyčky**:
  1. <krok — obvykle: stáhni data / porovnej s posledním během>
  2. <krok — zjisti, co (pokud vůbec něco) překročilo podmínku akce>
  3. <krok — připrav koncept nebo odpověď ke schválení>
- **Vlastní kontrola**: <ověření PŘED akcí — je signál skutečný, nebo jde o šum/sezónnost/chybu v měření? Je vzorek dost velký, aby byl významný?>
- **Stav / idempotence**: <co si pamatuje mezi běhy — značku posledního běhu, deduplikační klíč, cooldown okno, množinu „už vyřešeno“ — aby nejednala dvakrát a neotravovala stejné lidi>
- **Stop / únik**: <kdy přeskočí, zastaví se, eskaluje na člověka nebo se sama vypne — a co udělá při chybě. Před čímkoli, co utrácí peníze nebo publikuje, zařaď lidský checkpoint.>
- **Výstup**: <kam jdou výsledky — soubor, PR, připravený koncept, notifikace, report>
```

---

## Návodné otázky (odpověz na ně v tomto pořadí)

1. **Jaký výsledek smyčka chrání nebo zvyšuje?** (pozice, efektivita reklam, aktivace, udržení, tržby, doporučení) → *Účel*
2. **Jak rychle se tenhle signál skutečně mění?** (hodiny / dny / týdny / měsíce) → *Interval kontroly*
3. **Co musí platit, aby se vyplatilo jednat?** (překročený práh, objevila se nová položka, zhoršení oproti výchozímu stavu) → *Jedná, když*
4. **Jaká data v každém běhu čte a co vytváří?** → *Tělo smyčky* + *Výstup*
5. **Co by ji přimělo reagovat na falešný signál?** (šum, sezónnost, rozbité měření, příliš malý vzorek) → *Vlastní kontrola*
6. **Co si musí pamatovat, aby se neopakovala?** (deduplikační klíč, cooldown, značka posledního běhu) → *Stav / idempotence*
7. **Kdy má skončit, přeskočit nebo předat věc člověku?** (není co řešit, chyba, rozhodnutí o utrácení/publikaci, N neúspěšných pokusů) → *Stop / únik*

Pokud na 5, 6 a 7 neumíš konkrétně odpovědět, smyčka není připravená k běhu.

---

## Ukázka (prázdná → vyplněná)

Řekněme, že prodáváš freemium API nástroj a chceš přestat ztrácet registrované uživatele, kteří nikdy neudělají první API volání.

```markdown
### Smyčka aktivace prvního volání
- **Interval kontroly**: Denně
- **Jedná, když**: Uživatel, který se zaregistroval před 48 h, stále neudělal úspěšné API volání a ještě není v této sekvenci připomínek.
- **Účel**: Zvýšit podíl nových registrací, které dosáhnou první hodnoty (prvního úspěšného API volání).
- **Použité skilly**: `onboarding`, `emails`, `analytics`
- **Tělo smyčky**:
  1. Stáhni registrace zhruba z doby před 48 h a stav jejich prvního volání.
  2. Vyfiltruj ty s nulou úspěšných volání a bez aktivní připomínky.
  3. Připrav cílený e-mail „Rozjeďte své první volání“ (odkaz na dokumentaci, nejčastější překážka, nabídka pomoci).
- **Vlastní kontrola**: Je „žádné volání“ skutečná mezera v aktivaci, nebo mezera v měření (volání probíhají, ale nelogují se)? Před odesláním e-mailu ověř v serverových lozích.
- **Stav / idempotence**: Eviduj, kteří uživatelé vstoupili do této sekvence; vyřaď každého, kdo mezitím volání udělal; jedna připomínka na uživatele a fázi.
- **Stop / únik**: Po 2 připomínkách bez volání skonči a předej uživatele širší smyčce reaktivace — nepiš mu dál. Pokud data o událostech vypadají zastarale, celý běh přeskoč.
- **Výstup**: Připravený aktivační e-mail pro každého vyhovujícího uživatele + denní počet nových aktivací.
```

Všimni si, co ji dělá bezpečnou: **vlastní kontrola** brání tomu, aby kvůli chybě v měření dostali e-mail aktivní uživatelé, **stav** zabraňuje opakovanému otravování a **stop** omezuje počet pokusů a předává dál, místo aby se smyčka točila donekonečna.

> **V ČR/EU:** aktivační e-maily registrovaným uživatelům jsou obvykle servisní/onboardingová komunikace, ale jakmile obsahují obchodní sdělení, řídí se zákonem č. 480/2004 Sb. (možnost odhlášení, identifikace odesílatele).

---

## Checklist před spuštěním

Než novou smyčku naplánuješ, potvrď:

- [ ] Všech devět částí je vyplněných — hlavně vlastní kontrola, stav a stop.
- [ ] Interval odpovídá rychlosti signálu (nekontroluješ denně signál, který se mění týdně).
- [ ] Je navržená tak, aby **většina běhů nedělala nic** — jedná jen při skutečné podmínce.
- [ ] Cokoli, co **utrácí peníze nebo publikuje**, má lidský checkpoint (pokud nejsou výslovně povolené limity + allowlist).
- [ ] Stav brání dvojímu jednání a opakovanému otravování stejných lidí.
- [ ] Existuje cesta pro chyby (zastaralá data → nahlásit „zastaralé“, nevymýšlet pohyb) a ruční vypínač.
- [ ] Mechaniku plánování najdeš v sekci „Plánování smyčky“ v `SKILL.md`.

Až poběží, nech ji projít pár cykly a polož si otázku „není to smyčka pro parádu?“: pokud na výstup nikdo nereaguje, smaž ji.
