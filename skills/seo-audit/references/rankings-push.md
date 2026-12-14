# Posun pozic

Audity najdou, co je rozbité. Tato reference pokrývá další krok: posunout stránky, které už se umisťují, na první stránku výsledků a vydávat nové stránky tak, aby začaly silně. Obojí je levnější než získat dotaz od nuly, protože Google už rozhodl, že je web relevantní.

## Najdi kandidáty

Ze Search Console vytáhni páry dotaz + stránka za posledních 28 dní (porovnej s předchozím obdobím, abys odfiltroval špičky):

| Skupina | Filtr | Typ opravy |
|--------|--------|----------|
| **Na dosah** | Průměrná pozice 8–20, zobrazení nad prahem odpovídajícím webu (často 100+/měsíc) | Obsah a odkazy |
| **Slabý proklik** | Pozice 1–5, CTR výrazně pod jinými stránkami na podobných pozicích | Title a meta description |
| **Těsně pod vrcholem** | Pozice 4–7 u dotazu přinášejícího tržby | Obsah, odkazy a formát pro featured snippet |

Na českém trhu jsou objemy hledání menší, takže práh zobrazení nastav podle webu (u menších webů klidně desítky měsíčně) a vyhodnocuj spíš delší období.

**Upozornění k datům:** chyba logování v Search Console nesprávně vykazovala zobrazení od 13. května 2025 do 27. dubna 2026, což ovlivnilo i CTR a průměrnou pozici; prokliky ovlivněny nebyly. Neporovnávej zobrazení, CTR ani pozici přes 27. dubna 2026: porovnávej prokliky, nebo drž obě období na stejné straně tohoto data. (Stránka Googlu o anomáliích dat v Search Console, duben 2026.)

Prioritizuj podle obchodní hodnoty: dotaz na pozici 11, který přivádí poptávky dem, porazí pojem ze slovníčku na pozici 9 s trojnásobkem zobrazení.

Než na stránku sáhneš, zkontroluj **kanibalizaci**: pokud se dvě tvoje stránky umisťují na stejný dotaz, pozice mezi nimi často přeskakují a žádná nestoupá. Vyber jednoho vlastníka, sluč do něj užitečné části druhé stránky a přesměruj.

## Diagnostikuj proti první trojce

Otevři tři výsledky nad sebou a u každého si zapiš konkrétní důvod, proč vyhrává. Obvykle je to jeden z těchto:

- **Shoda se záměrem.** Odpovídají na otázku, kterou hledající klade; tvoje stránka odpovídá na sousední. Dotaz na cenu zodpovězený stránkou funkcí prohraje.
- **Chybějící sekce.** Pokrývají dílčí otázku, kterou vynecháváš. Box „Lidé se také ptají“ a podnadpisy napříč nejlepšími výsledky ukazují, co hledající očekávají.
- **Aktuálnost.** Jejich fakta, snímky obrazovky nebo rok jsou aktuální a tvoje ne.
- **Formát.** Mají tabulku, kroky nebo nástroj, který dotaz vyžaduje.
- **Odkazy.** Odkazuje na ně víc a silnějších stránek, uvnitř jejich webu i zvenku.

Pokud důvod nedokážeš pojmenovat, nehádej přepisem. Mezera je pravděpodobněji v autoritě než na stránce a řešením jsou odkazy (skill **link-building**, spouštěný týdně jako smyčka `backlink-prospecting` v `marketing-loops`), ne obsah.

## Udělej nejmenší změnu, která mezeru uzavře

- **Odpověz na dotaz v prvních dvou větách** a pak rozváděj. To je zároveň pasáž, kterou AI Overviews a asistenti obvykle citují.
- **Přidej chybějící sekci**, nepřepisuj celou stránku. Stránky, které se už umisťují, mají signály, které stojí za to zachovat.
- **Dej dotaz do titulku a H1**, pokud to zní přirozeně. Pokud je titulek už sladěný, nech ho být.
- **Přidej na stránku interní odkazy** ze svých nejsilnějších souvisejících stránek, s textem odkazu, který popisuje cíl. To bývá často největší jednotlivá páka a nejvíc opomíjená.
- **Obnov, co je zastaralé:** fakta, snímky obrazovky, rok, nefunkční odkazy.
- **Jen u slabého prokliku** změň title a meta description a nic jiného, aby šel výsledek přiřadit. Vzory jsou v [title-tags.md](title-tags.md).

Zaznamenej výchozí pozici, zobrazení a CTR a pak počkej 3–4 týdny, než stránku vyhodnotíš nebo znovu změníš. Pozice se po úpravě chvíli usazují a nakupené změny znemožní poznat, co zafungovalo.

Pokud dvě kola nic nepohnou, přestaň upravovat. Stránku pravděpodobně omezuje nesoulad se záměrem (Google chce jiný typ stránky) nebo autorita a další práce na stránce nevyřeší ani jedno.

## Vydání nové stránky

Nová stránka by měla startovat se vším, co potřebuje, aby byla nalezena, a nestrávila měsíce jako sirotek:

- [ ] Interní odkazy z alespoň tří relevantních existujících stránek, s popisnými texty odkazů
- [ ] Unikátní title a meta description odpovídající cílovému dotazu
- [ ] Jeden H1, sladěný s titulkem
- [ ] Kanonický odkaz sám na sebe
- [ ] Přidaná do XML sitemapy
- [ ] Strukturovaná data, kde je typ stránky podporuje (viz `schema`)
- [ ] Hlavní obsah přítomný v HTML vykresleném na serveru, ne až po spuštění JavaScriptu
- [ ] Indexovatelná: žádný zapomenutý `noindex`, neblokovaná v robots.txt
- [ ] Propojená se správnou konverzní cestou (viz `cro`)

Po vydání jednou požádej o indexaci v Search Console. Opakované žádosti nic neurychlí. Pokud stránka po několika týdnech není indexovaná, místo opětovného odesílání zkontroluj příčiny v sekci Indexace v auditu. Pro Seznam.cz můžeš stránku přidat přes Seznam Webmaster.

## Spouštěj to podle plánu

Smyčka pro posun stránek na dosah v `marketing-loops` to spouští týdně se stavem, ochrannými lhůtami a pravidlem pro zastavení. Recept pro SEO operátora ve stejném skillu ji kombinuje s ostatními SEO smyčkami.
