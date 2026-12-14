# Rozpočtování podle doby návratnosti

Brána před každým rozhodnutím o kanálu: **můžu si tento kanál dovolit?** Reklama musí být **deterministická** — $1 dovnitř, víc než $1 ven, v čase, který umíš pojmenovat. Doba návratnosti (payback period) je způsob, jak ty hodiny nastavit.

## Nejdřív zabij LTV:CAC

**LTV:CAC je zbytečná, často škodlivá metrika.** Působí rigorózně a obvykle lže. Čtyři vady:

1. **Předpokládá, že odejdou všichni zákazníci.** LTV v sobě nese konečný zánik každého účtu. Nejlepší zákazníci ale neodcházejí — rostou. Metrika, která každému předem napíše nekrolog, podhodnocuje tvou skutečnou zákaznickou bázi.
2. **Předpokládá, že churn je rozložený rovnoměrně.** Není. Data Baremetrics ukazují, že **nejvíc churnu nastává v prvních 3 měsících, víc než v jakémkoli jiném okně** — je soustředěný na začátek, ne hladký. Blended LTV ten skok rozmaže do plochého průměru a skryje skutečné riziko (i skutečnou matematiku návratnosti).
3. **Skrývá rozdíly mezi tarify pod blended ARPU.** Tarif za $9 měsíčně a tarif za $999 měsíčně se zprůměrují do jednoho čísla, které nepopisuje ani jeden. Kanály, kreativa a návratnost, které fungují pro kupce za $9, jsou úplně jiné než pro kupce za $999 — ale blended LTV:CAC řekne „3:1, jsme v pohodě“ a ty škáluješ špatnou věc.
4. **Ignoruje zpoždění tržeb.** Zkušební verze zdarma, free tarify a dlouhé prodejní cykly znamenají, že peníze přicházejí týdny nebo měsíce po utracení CAC. LTV:CAC bere akvizici a tržby jako současné. Nejsou. V té mezeře startupům dochází hotovost.

„Zdravé“ LTV:CAC 3:1 může sedět na kanálu, který tě přivede k bankrotu, protože poměr se nikdy neptá, *kdy se hotovost vrátí*.

## Náhrada: doba návratnosti

**Poměr jen z tržeb = CAC / měsíční ARPU.** Pro návratnost nákladů na akvizici používej **návratnost z hrubé marže = CAC / (měsíční ARPU × hrubá marže)**, s hrubou marží jako zlomkem. Poměr jen z tržeb předpokládá 100% hrubou marži; nezahrnuje náklady na obsluhu. Viz [definici CAC payback](https://chartmogul.com/saas-metrics/cac-payback/).

Zjednodušený poměr je v **měsících** a předpokládá stálý měsíční hrubý zisk bez churnu a zpoždění inkasa. **Cíl 3–12 měsíců je plánovací orientační bod.** Cíl zvol podle runwaye, marží a návratnosti kohort; kratší nebo delší poměr sám o sobě změnu útraty neospravedlňuje.

Protože se počítá po kohortách a po tarifech (ne blended), odhaluje přesně to, co LTV:CAC skrývá.

### Vzorový příklad — stejné CAC, zcela odlišná návratnost

Řekněme, že kanál stojí **$300 za získání zákazníka** (CAC = $300). Tabulka níže je jen z tržeb, před náklady na obsluhu a churnem; je to srovnání, ne povolení škálovat:

| Tarif | ARPU (měsíčně) | Poměr jen z tržeb = CAC / ARPU | Verdikt |
|------|---------------|----------------------|---------|
| Starter | $9 | 300 / 9 = **33,3 měsíce** | Placenou akvizici pro tento tarif nefinancuj. 33,3 měsíce před náklady a churnem, a se zahrnutím marže ještě déle. |
| Pro | $99 | 300 / 99 = **3,0 měsíce** | Nejdřív ověř marži. Při 80% hrubé marži je to 3,8 měsíce; při 20 % je to 15,2 měsíce, což je na škálování příliš pomalé. |
| Enterprise | $999 | 300 / 999 = **0,3 měsíce** | Škáluj, až si ověříš, kdy se hotovost skutečně inkasuje (roční faktury, splatnost 60 dní). |

Stejné CAC neznamená stejnou dostupnost. Při 20% hrubé marži trvá tarif za $99 300 / (99 × 0,20) = **15,2 měsíce** ještě před churnem, navzdory poměru jen z tržeb 3,0 měsíce. Tarify porovnávej odděleně a před schválením útraty ověř náklady na obsluhu.

Praktický krok: počítej návratnost **po tarifech (nebo po kohortách)** vůči naměřené marži, retenci a načasování hotovosti. Cíl 3–12 měsíců používej jako plánovací předpoklad ke srovnání s runwayem, ne jako univerzální pravidlo pro schválení.

## Návratnost kohort — zohledni, kdy churn nastává

`CAC / (ARPU × roční retence)` není diskontovaná návratnost. Jedno procento retence na konci roku nedokáže určit měsíční průběh návratnosti. Diskontování časové hodnoty vyžaduje explicitní diskontní sazbu; retence popisuje přežití zákazníků.

U kohorty najdi první měsíc, kdy kumulativní hrubý zisk na původně získaného zákazníka pokryje CAC:

```
Kumulativní návratnost do měsíce n = sum(ARPU_t × gross_margin_t × retained_fraction_t)
```

Pokud máš k dispozici naměřené udržené tržby na původního zákazníka, použij je místo toho; znovu už retencí nenásob. Při posuzování návratnosti hotovosti zahrň zpoždění inkasa. Pokud pozorovaná kohorta CAC zatím nevrátila, řekni to, místo abys vymýšlel datum návratnosti.

Příklad: CAC $300, ARPU $99 a hrubá marže 80 %. Dvě kohorty mají obě v 12. měsíci retenci 70 %:
- Brzká ztráta: 70 % udržených v každém měsíci 1–12 → $55,44 měsíčního hrubého zisku na původního zákazníka; návratnost poprvé překročí $300 v **6. měsíci**.
- Pozdní ztráta: 100 % udržených v měsících 1–11, 70 % ve 12. měsíci → $79,20 v prvních jedenácti měsících; návratnost překročí $300 ve **4. měsíci**.

Starý poměr s jednou retencí dá oběma kohortám stejných 4,3 měsíce a ignoruje hrubou marži. Jejich skutečná návratnost se liší navzdory stejné retenci na konci roku.

## Použití jako brána kanálu

1. Spočítej CAC kanálu (kompletně: útrata / zákazníci, včetně kreativy a správy).
2. Spočítej návratnost z hrubé marže a zkontroluj naměřený průběh návratnosti kohorty, včetně načasování inkasa tržeb.
3. Porovnej návratnost s runwayem a zvoleným cílem (pásmo 3–12 měsíců je plánovací orientační bod). Neškáluj podle poměru jen z tržeb ani podle násobitele roční retence.
4. Přepočítávej měsíčně — CAC se při škálování posouvá nahoru; brána se posouvá s ním.

Navazuje na výpočet CPL/CPC bodu zvratu v [b2b-paid-playbook.md](b2b-paid-playbook.md): bod zvratu ti řekne, kolik *nejvýš* můžeš zaplatit za lead; návratnost ti řekne, *jak dlouho máš vázanou hotovost* — ke škálování bez vyschnutí potřebuješ obojí.

## Dvě sousední pravidla

**OOH bez zesílení na sociálních sítích jsou vyhozené peníze.** Venkovní reklama (billboardy, doprava, tisk) sama o sobě nemá klik, pixel ani deterministickou smyčku. Vrátí se jen tehdy, když je navržená tak, aby ji lidé fotili, sdíleli a zesilovali na sociálních sítích — OOH kupuje okamžik, sociální sítě kupují dosah. Spouštět OOH bez plánu pro sociální sítě znamená kupovat povědomí, které nezměříš ani nezhodnotíš.

**Narativní momentum** (copy reklam): nejvýkonnější reklamy nesou příběh dopředu, místo aby opakovaly nabídku — každý řádek si zaslouží ten další a buduje napětí směrem k CTA, místo aby na začátek nacpaly funkce. Spoj to s disciplínou **testování jedné proměnné najednou** (copy, pak kreativa, pak publikum), abys poznal, co skutečně pohnulo návratností. Hloubka k obojímu je ve skillu **ad-creative**; tento soubor je jen označuje jako páky, které mění tvoje CAC.

---

*Zdroj: Corey Haines, *Founding Marketing*, kap. 7 („Spend budget where customers spend their time“). Cíle návratnosti a zjištění Baremetrics o churnu v prvních 3 měsících jsou hlášené praktiky — překalibruj je na vlastních kohortních datech. Atribuci vstupů CAC viz skill **attribution**; nastavení ARPU a struktury tarifů viz skill **pricing**.*
