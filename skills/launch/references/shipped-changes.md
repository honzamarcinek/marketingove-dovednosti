# Od vydaného kódu k marketingu

Většina produktových novinek se nikdy nedostane do marketingu, protože je nikdo nepřeloží. Vývojáři napsali popis PR pro sebe navzájem, a než se o tom marketing dozví, chvíle je pryč. Agent s přístupem do repozitáře může tuhle mezeru každý týden zavřít: přečíst, co vyšlo, rozhodnout, co stojí za řeč, a napsat koncept jazykem zákazníka.

## Vstupy

Pro zvolené období (obvykle poslední týden nebo od posledního release tagu):
- **Mergnuté PR** s názvy, popisy a propojenými issues. Vysvětlují *proč* lépe než commity.
- **Log commitů** pro vše, co bylo mergnuto bez PR: `git log --since="1 week ago" --no-merges --pretty=format:"%h %s (%an, %ar)"`
- **Změněné soubory**, přečti je všude, kde z názvu není jasný dopad na uživatele.
- **Poznámky k vydání nebo tagy**, pokud je tým už píše.
- **Feature flagy**: co je pro zákazníky skutečně živé a co je mergnuté za flagem.

Marketuj jen to, co zákazníci můžou používat dnes. Cokoli za flagem, v interní betě nebo dosud nenasazené počká.

## Nejdřív přelož, pak piš

Změny ve vývoji se popisují podle toho, co se změnilo v kódu. Zákazníky zajímá, co se změnilo pro ně. Ke každé změně napiš jeden řádek: **„Teď můžete ___“** nebo **„___ už nemusíte ___.“** Pokud to nedokážeš doplnit, změna je pro zákazníky neviditelná. Refaktoring, aktualizace závislostí, CI a změny testů nepatří do žádného marketingového výstupu.

Pak viditelné změny seskup podle úrovní ze sekce o průběžné strategii launchů v `SKILL.md`:

| Úroveň | Typické změny | Výstup |
|------|-----------------|--------|
| **Velká** | Nová schopnost, nový tarif, velká změna workflow | Changelog + článek na blog + e-mail + sociální sítě + v aplikaci |
| **Střední** | Nová integrace, znatelné zlepšení UX, zrychlení, které zákazník pocítí | Changelog + cílený e-mail nebo zpráva v aplikaci + jeden příspěvek na sociální sítě |
| **Malá** | Opravy, doladění, drobné doplňky | Jen changelog, v dávkách |

Několik středních změn se společným tématem („pět vylepšení reportingu“) můžeš spojit do jednoho příběhu velké úrovně.

## Každé tvrzení opři o změnu

- Řekni, co změna dělá, ne co by pro někoho mohla udělat. „Exporty nově obsahují vlastní pole“, ne „odemkněte hlubší přehledy“.
- Čísla používej jen tehdy, když pocházejí ze samotné změny (benchmark v PR, naměřené zrychlení). Nikdy si nevymýšlej výsledky zákazníků, adopci ani dopad.
- Pokud PR říká, že změna je dílčí („fáze 1“, „první krok k“), oznámení to musí říct také.
- Poděkuj uživateli, který o funkci žádal, pokud to tým dělá a uživatel s tím souhlasil.

## Hlídej marketing, který právě přestal platit

Každá vydaná změna může také zneplatnit existující tvrzení: nový limit, přejmenovaný tarif, odstraněná integrace, změna ceny. Zkontroluj web, dokumentaci, srovnávací stránky a reklamy, jestli v nich nejsou tvrzení, která změna popírá. Pravidelně to dělá smyčka claim-drift ve skillu `marketing-loops`.

Nové schopnosti také otevírají novou poptávku ve vyhledávání. Nová integrace si může zasloužit vlastní stránku („Integrace [Produkt] + [Nástroj]“) a nová funkce může odpovídat na dotazy nebo srovnání, která produkt dřív nemohl vyhrát. Přidej je do backlogu obsahu (viz `content-strategy` a `competitors`).

## Formát týdenního přehledu

```markdown
## Vydáno: [období]

### Pro zákazníky
- **[Velká]** [Teď můžete ...] (PR #123)
- **[Střední]** [Teď můžete ...] (PR #130)
- **[Malá]** [Opraveno ...] (PR #131, #134)

### Záznam do changelogu
## [verze nebo datum]
### Přidáno
- [Popis pro zákazníka]
### Změněno
- [...]
### Opraveno
- [...]

### Koncepty
- Článek na blog: [pracovní název], [úhel], [pro koho je]
- E-mail: [varianty předmětu] → [segment]
- Sociální sítě: [jeden příspěvek na každou velkou nebo střední změnu, postavený na jejím jediném nejužitečnějším detailu]
- V aplikaci: [zpráva + kde se zobrazí]

### Stránky k aktualizaci
- [Stránka]: [tvrzení, které teď neplatí nebo je neúplné]

### Nové příležitosti pro obsah
- [Dotaz nebo srovnání, které změna umožňuje vyhrát]
```

Používej nadpisy podle Keep a Changelog (Added, Changed, Deprecated, Removed, Fixed, Security; česky Přidáno, Změněno, Zastaralé, Odstraněno, Opraveno, Bezpečnost), aby changelog zůstal i časem snadno čitelný.

## Psaní konceptů

- **Changelog:** jeden řádek na změnu, psaný pro zákazníka, v minulém nebo přítomném čase. U čehokoli, co není zřejmé, odkaž na dokumentaci.
- **Článek na blog (jen u velkých změn):** problém, který zákazník měl, co se změnilo, jak to používat (se snímky obrazovky) a pro koho to je. Strukturu pokrývá skill `copywriting`; platí jeho pravidla o AI stopách.
- **E-mail:** začni změnou relevantní pro daný segment; jedna výzva k akci, která vede k funkci. Viz `emails`.
- **Sociální sítě:** jeden konkrétní detail na příspěvek, se snímkem obrazovky nebo 10sekundovým klipem funkce v akci. Viz `social`.

Koncepty jsou připravené k tomu, aby je člověk zkontroloval a odeslal. Nic v tomto workflow se nepublikuje samo.
