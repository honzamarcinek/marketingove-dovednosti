# Velikost seznamů a jejich doplňování

Jak určit velikost seznamu a rozdělit ho na segmenty, když outbound běží jako experimenty, a jak udržet běžící kampaň zásobenou, aniž by do ní pronikly neověřené nebo nevhodné leady.

Jak otestovat, zda signál funguje, viz [signal-testing.md](signal-testing.md). Ověřování a deduplikaci popisuje [sourcing-and-enrichment.md](sourcing-and-enrichment.md).

## Nejdřív segment, pak zdroj

Na každý segment nebo signál sestav samostatný seznam, ne jeden velký. V jednom projektu získal úzký, konkrétní segment asi 3× víc lidských odpovědí na osloveného než široký (5,9 % oproti 2,1 %). Segment je úzký, když na celý sedí jeden problém.

Než stáhneš první lead, napiš bolest segmentu jedním řádkem: „[Kdo] se potýká s [problém], protože [důvod].“ Pokud dvě části seznamu potřebují různé věty, jsou to dva segmenty.

## Velikost kohorty

| Typ prodeje | Výchozí kohorta | Proč |
|--------|----------------|-----|
| SaaS / B2B | Asi 80 leadů | Dost velká na vyhodnocení, dost malá na ukončení |
| Local SMB | Asi 100 leadů | Nižší míra odpovědí vyžaduje na jedno vyhodnocení víc odeslání |

Pod asi 25 leadů kohorta sama nic neřekne. V jedné sadě běhů vznikly pro různé signály seznamy o 1, 17, 19, 26, 37, 54 a 73 leadech; ty pod 25 šlo číst jen společně s ostatními. U takto malého seznamu:

- **Sluč ho** s jiným, který sdílí stejnou větu s bolestí a stejnou nabídku, a ponech `signal_name`, aby je vyhodnocení dokázalo rozdělit, nebo
- **Počkej**, až ho doplní další vlna.

Kampaň o 1 až 20 leadech se samostatně nevyplatí spouštět. Počet leadů v každém segmentu si zapiš před spuštěním, vedle data vyhodnocení. Výjimkou je pilot rozdělený mezi větev se signálem a kontrolní větev: ten spusť malý, abys zachytil velký efekt, a řekni to předem (viz [signal-testing.md](signal-testing.md)).

## Pořadí kroků

Ověření stojí kredity, takže nejdřív vyřazuj a pak ověřuj:

1. **Získej** kandidáty pro jeden segment.
2. **Vyřaď zjevně nevhodné**: konkurenty, špatnou personu, firmy mimo ICP a každého na seznamu „nekontaktovat“.
3. **Odstraň duplicity** v tomto pořadí: odesílací pracovní prostor, blocklist, předchozí kampaně a sesterské značky sdílející pracovní prostor. Nech jeden kontakt na firmu a kampaň.
4. **Ověř**, co zbylo (viz pravidlo pro catch-all v [sourcing-and-enrichment.md](sourcing-and-enrichment.md)).
5. **Označ a nasměruj**: persona, vlna, zdrojový nástroj, signál, datum signálu.

## Týdenní doplňování

Běžící kampaň potřebuje čerstvé leady. Doplňuj ji každý týden stejně:

1. **Stáhni** nové kandidáty ze stejných zdrojů a se stejnými filtry.
2. **Odstraň duplicity** proti pracovnímu prostoru, blocklistu, předchozím kampaním a sesterským značkám.
3. **Označ každý lead personou** podle balíčků signálů persony níže.
4. **Ověř** a znovu ověř všechno, co před nahráním leželo déle než 7 dní.
5. **Nasměruj** každý lead do kampaně pro jeho personu.
6. **Zbytek podrž.** Leady, jejichž persona zatím nemá kampaň, patří do odkládacího souboru, ne do nejbližší kampaně. Když odkládací soubor dosáhne velikosti kohorty, stane se z něj kampaň.
7. **Nastav proměnnou `wave`** (`w1`, `w2`, ...) u každého leadu, aby se doplnění uvnitř jedné kampaně dala ve vyhodnocení oddělit.

## Doplňování s kontrolou a bez ní

| | Doplňování s kontrolou | Automatické doplňování bez kontroly |
|---|---|---|
| Co to je | Týdenní postup výše | Vestavěný vyhledávač leadů v odesílacím nástroji přidává leady do kampaně |
| Ověření | Tvůj ověřovač a tvoje pravidla | Tvůj ověřovač obchází |
| Směrování podle persony | Ano | Ne |
| K čemu ho použít | Hlavní zásoba | Jen záloha pro objem |

Když rostou bouncy, **nejdřív pozastav doplňování bez kontroly** a teprve pak sahej na cokoli jiného. Právě jeho leady ověření přeskočily. Označ je vlastním `source_tool` a `wave`, aby šly číst a vyřadit samostatně.

## Balíčky signálů persony

Balíček signálů persony je sepsaná sada pravidel, podle kterých leadu přiřadíš jednu personu. Označování je díky němu rychlé a konzistentní a týdenní doplňování běží bez posuzování případ od případu.

```markdown
## Persona: [název, např. founder_agency]

**Pravidla pro pozici:** [zahrnout: Founder, Owner, Managing Director, Jednatel] [vyloučit: Intern, Assistant]
**Pravidla pro firmu:** [obor, velikost, geografie, obchodní model] [vyloučit: konkurenti, agentury, se kterými spolupracujeme]
**Pravidla pro signál:** [které signály se počítají a jak čerstvý každý musí být]
**Věta s bolestí:** [jeden řádek: kdo se s čím potýká a proč]
**Cílová kampaň:** [název kampaně, nebo „podržet“, pokud zatím žádná není]
```

Jeden balíček na personu. Lead, který neodpovídá žádnému balíčku, jde do odkládacího souboru; lead, který odpovídá dvěma, jde k tomu se silnějším signálem.

## Sloupce v tabulce leadů

U outboundu vedeného jako experimenty přidej ke standardním sloupcům ze SKILL.md do každé tabulky leadů:

```csv
persona,wave,source_tool,signal,signal_date
```

## Časté chyby

- Získat jeden široký seznam a segmentovat ho až potom.
- Spustit kampaň s 15 leady a její míru odpovědí brát jako výsledek.
- Ověřovat dřív, než vyřadíš konkurenty a duplicity, a platit za leady, které zahodíš.
- Strčit personu bez kampaně do nejbližší kampaně místo do odkládacího souboru.
- Nechat běžet doplňování bez kontroly, zatímco bouncy rostou.
- Míchat vlny doplnění bez pole `wave`, takže vyhodnocení nepozná 1. týden od 4.
