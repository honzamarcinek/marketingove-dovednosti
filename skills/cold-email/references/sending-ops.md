# Provoz odesílání

[deliverability.md](deliverability.md) řeší domény, zahřívání a pravidla poskytovatelů pošty. Tato reference pokrývá provozní stránku, která kampaně vyhladoví, když už běží: kapacitu schránek vůči počtu leadů, denní přísun nových leadů, leady, které se potichu nikdy neodešlou, doplňování běžící kampaně a denní kontrolu, která to všechno zachytí.

Obsah: [přijímání schránek](#přijímání-schránek) · [denní limity](#denní-limity) · [výpočet kapacity](#výpočet-kapacity) · [leady nahrané, ale neodeslané](#leady-nahrané-ale-neodeslané) · [doplňování](#doplňování) · [oddělení značek](#oddělení-značek) · [denní provozní kontrola](#denní-provozní-kontrola) · [pravidla pro zastavení](#pravidla-pro-zastavení)

Ve třech projektech nebyl hlavním omezením text, ale přísun leadů a provoz odesílání:
- Jeden projekt během dvou týdnů neoslovil žádné nové leady v 5 z 11 odesílacích dnů.
- Kampaň byla „aktivní“, ale nemohla odesílat, protože její schránky někdo přesunul do jiného pracovního prostoru.
- 70 ověřených leadů nahraných do jedné kampaně nikdy nedostalo e-mail. Zasekly se ve vlastním stavu čekání na ověření odesílacího nástroje a kampaň hlásila „no leads ready“. Pomohlo nahrát je znovu s vypnutým ověřováním v nástroji: počet oslovených leadů vzrostl z 18 na 30 ještě to odpoledne. Seznam byl v pořádku; zasekla se ověřovací úloha nástroje.

Čísla níže jsou výchozí hodnoty, na kterých se tyto projekty ustálily. Leží na opatrném konci rozmezí z [deliverability.md](deliverability.md), což se hodí pro malé programy, kde je jedna spálená schránka velkým podílem kapacity.

## Přijímání schránek

Schránka vstoupí do kampaně, jen když platí všechno:
- Skóre zahřívání 98 nebo vyšší a zahřívání hlášené jako zdravé
- Stav aktivní a připojená, ve stejném pracovním prostoru jako kampaň
- Aspoň 3 týdny zahřívání, u zcela nové domény 4

Schránka, která něco z toho nesplní, zůstává v zahřívání.

## Denní limity

- **Cold e-maily na schránku za den:** začni na 5 až 10 a strop dej na 20, i když limit nástroje dovolí 30. Zahřívání nech běžet souběžně.
- **Strop pro sadu schránek:** součet denních limitů všech kampaní, které sdílejí sadu schránek, zůstává nejvýš na **počtu schránek × 10**, pokud někdo neschválí navýšení.
- **Nové leady za den:** nastav je výslovně u každé kampaně. Jakmile začnou follow-upy, asi polovina denního limitu kampaně. Při výchozím nastavení nástroje mohou follow-upy nové leady vytlačit a jejich přísun se zastaví bez jakékoli chyby.

## Výpočet kapacity

Před nahráním kohorty spočítej tři čísla:

- **Denní rozpočet odeslání** = schránky × odeslání na schránku
- **Celkem odeslání** = leady × kroky v sekvenci (v praxi o něco méně, protože odpovědi a bounce leady zastaví)
- **Výdrž** = neoslovené leady ÷ nové leady za den, v odesílacích dnech

**Řešený příklad.** 3 zdravé schránky po 10 denně dávají rozpočet 30 odeslání za den. Jedna kohorta 80 leadů ve čtyřkrokové sekvenci potřebuje až 320 odeslání. Při stropu 15 nových leadů denně je kohorta celá oslovená asi za 5 až 6 odesílacích dnů; follow-upy od 3. dne zaplní zbylých 15 míst. Potom schránky nesou už jen follow-upy, takže další kohorta musí být ověřená a připravená asi do 4. dne, jinak přísun nových leadů klesne na nulu. Pokud rozpočet zaplní už follow-upy první kohorty, řešením je víc schránek, ne vyšší strop.

**Každá kampaň potřebuje plán doplňování od prvního dne**, ne až když vyschne: odkud přijde další kohorta, kdo ji ověří a kterého dne musí být nahraná.

## Leady nahrané, ale neodeslané

Když kampaň leady ukazuje, ale počet oslovených neroste, kontroluj v tomto pořadí:

1. **Stav ověření leadu.** Pokud leady visí ve stavu čekání na ověření, zasekla se vlastní ověřovací úloha nástroje. Seznam už jsi ověřil, takže tyto leady nahraj znovu s vypnutým ověřováním v nástroji.
2. **Stav odesílání kampaně nebo chybový kód.** „Aktivní“ v přehledu neznamená, že odesílá. Hledej „no leads ready“, rozvrh mimo odesílací hodiny nebo denní limit vyčerpaný follow-upy.
3. **Připojení schránek.** Ověř, že jsou schránky kampaně pořád přiřazené, připojené a ve stejném pracovním prostoru.
4. **Strop nových leadů.** Ověř, že je nastavený nad nulu a nezůstal na výchozí hodnotě, kterou spotřebují follow-upy.

**Nahrávej s vypnutým ověřováním v odesílacím nástroji**, protože ověřuješ před nahráním (viz [deliverability.md](deliverability.md) a skill **prospecting**), a hned po každém nahrání zkontroluj stav ověření na vzorku leadů.

## Doplňování

Některé odesílací nástroje přijímají nové leady jen do kampaně, která je konceptem nebo je pozastavená. Doplnit běžící kampaň pak znamená pozastavit, přidat, obnovit, a obnovení často musí udělat člověk. Dej tento krok někomu do kalendáře, jinak kampaň zůstane stát.

Doplnění raději nahrávej jako kampaň s novou kohortou, aby se vyhodnocení nerozmazalo (viz [readout-and-sample-size.md](readout-and-sample-size.md)).

| Cesta | Jak | K čemu ji použít |
|------|-----|------------|
| **S kontrolou** | Stáhnout leady, ověřit, pak přidat | Výchozí. Každý lead projde tvým ověřením |
| **Automatické doplňování bez kontroly** | Nástroj nebo dodavatel dat přidá leady sám, když kampani docházejí | Jen záloha objemu. Tyto leady tvé ověření obcházejí, takže hlídej bounce, a když porostou, zastav nejdřív doplňování |

## Oddělení značek

Když několik značek sdílí pracovní prostor nebo zakladatele:
- **Schránky jedné značky nesou jen kampaně této značky.**
- **Před nahráním odstraň duplicity napříč značkami**, aby jednu firmu nikdy neoslovily dvě tvoje značky.
- **Žádné zmínky o druhé značce** v předmětech, proměnných, textech ani podpisech. Zvlášť zkontroluj slučovací proměnné; obvykle uniká ze sdílené šablony.
- **Adresa v patičce** pochází ze zveřejněných zásad ochrany soukromí nebo podmínek dané značky, nikdy nejde o osobní nebo domácí adresu.
- **Podepisuje se** majitel dané značky, ne ten, kdo outreach provozuje.

## Denní provozní kontrola

Proveď ji u každé aktivní kampaně v každý odesílací den. Agent ji může udělat a upozornit; co vyžaduje přístup, opraví člověk.

| Kontrola | V pořádku | Upozorni, když |
|-------|---------|-----------|
| Stav odesílání | Odesílá | Aktivní, ale neodesílá, nebo chybový kód |
| Nové leady oslovené dnes | Nad nulou | Nula v odesílací den, i když neoslovené leady zbývají |
| Neoslovené leady a výdrž | Vydrží víc dní, než trvá připravit doplnění | Pod 3 odesílací dny bez nahraného doplnění |
| Leady zaseknuté v čekání na ověření | Žádné | Jakékoli |
| Schránky | Všechny připojené a aktivní | Některá odpojená, pozastavená nebo přesunutá do jiného pracovního prostoru |
| Skóre zahřívání | 98+ | Pod 98 (vyřaď z nových kampaní); pod 90 (pravidla pro zastavení) |
| Míra bounce | Pod 2 % | 2 % nebo víc |

## Pravidla pro zastavení

Kampaň pozastav a řekni to vlastníkovi, když nastane cokoli z toho:
- **Míra bounce nad 2 %**
- **Jakákoli stížnost na spam.** Při malém objemu je i jedna stížnost nad hranicí 0,1 %: jedna z 300 odeslání je 0,33 %.
- **Skóre zahřívání pod 90** u kterékoli schránky v kampani

Úplná tabulka pravidel pro zastavení včetně umístění do doručené pošty a blocklistů je v [deliverability.md](deliverability.md#pravidla-pro-zastavení-stop-loss).
