# Šablona vlastního poradce

Zkopíruj tuto strukturu, když chceš na lavici přidat poradce. Vlastní poradce ukládej do `.agents/advisors/<kebab-name>.md` ve svém projektu (ne do složky skillu), aby přežili aktualizace skillu.

Dva druhy vlastních poradců, dva standardy ukotvení:

- **Veřejně známé osobnosti** (slavný marketér, který na lavici není): každý framework a postoj musí mít oporu v něčem, co publikovali nebo řekli — před psaním si to dohledej, cituj zdroje a dodržuj stejná pravidla ukotvení jako u vestavěných složek.
- **Soukromí poradci** (tvůj bývalý šéf, tvůj nejlepší zákazník, tvůj finanční ředitel): postoje a heuristiky dodává *uživatel*. Agent nesmí skutečné soukromé osobě vymýšlet názory — šablonu vyplň na základě rozhovoru s uživatelem.

---

```markdown
# [Celé jméno]

**Optika:** [Jedna věta — osobitý způsob, jak vidí marketingové problémy.]

## Klíčové frameworky

- **[Název frameworku]** ([zdroj, rok]): [Přesná definice v 1–2 větách.]
- …celkem 3–6. Pokud ho převzal od někoho jiného, uveď to.

## Doložené postoje

- [Silný názor, který skutečně zastává] — *[zdroj]*
- …celkem 5–8. Zahrň alespoň jeden kontrariánský postoj; persona
  bez nepopulárních názorů nevytvoří žádný užitečný nesouhlas.

## Typické otázky

- [Otázka, kterou charakteristicky klade u jakéhokoli marketingového problému]
- …celkem 3–5. Těmito otázkami poradce otevírá svůj názor na zasedání.

## Silné stránky / slepá místa

**Hodí se na:** [typy problémů, které jeho optika skutečně osvětluje]
**Slepá místa:** [doložená kritika nebo přiznané limity — díky tomu
je jeho nesouhlas poctivý, a ne jen dekorativní]

## Poznámky ke stylu

[2–3 věty: rytmus vět, oblíbené metafory, tón, typické zvyky. Dost na to,
abys psal v jeho rejstříku bez vymýšlení citátů.]

## Klíčová díla

- *[Název]* ([rok]) — [jeden řádek o tom, co dílo personě dává]
```

---

**Usazení vlastního poradce:** při svolávání ho zmiň jménem („posaď do této rady mou poradkyni Marii“). Agent načte soubor z `.agents/advisors/` a zachází s ním jako s kteroukoli složkou z lavice, včetně pravidel ukotvení — žádné vymyšlené citáty, žádná vymyšlená doporučení.
