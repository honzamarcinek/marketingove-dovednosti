# Konzistence faktů: shodují se tvé vlastní zdroje?

[Přesnost odpovědí](answer-accuracy.md) vychází z toho, co asistent řekl, a dohledává, odkud to vzal. Tahle kontrola začíná u tebe. Když dvě tvé vlastní stránky uvádějí fakt různě, asistent může citovat kteroukoli z nich a chat nebo bot podpory na tvém webu taky. Oprav nejdřív tyto rozpory a celá skupina verdiktů „nepravdivé“ a „zastaralé“ zmizí dřív, než spustíš jediný prompt.

Zároveň tak vznikne první evidence tvrzení (claims ledger), tedy seznam, proti kterému smyčka claim-drift ve skillu **marketing-loops** kontroluje každou změnu produktu.

## Obsah
- [Kdy ji spustit](#kdy-ji-spustit)
- [1. Vyber fakta](#1-vyber-fakta)
- [2. Sepiš všechna místa, která je uvádějí](#2-sepiš-všechna-místa-která-je-uvádějí)
- [3. Cituj, neparafrázuj](#3-cituj-neparafrázuj)
- [4. Porovnej a zařaď](#4-porovnej-a-zařaď)
- [5. Urči zdroj pravdy a vlastníka](#5-urči-zdroj-pravdy-a-vlastníka)
- [6. Zeptej se vlastních AI nástrojů](#6-zeptej-se-vlastních-ai-nástrojů)
- [7. Opravuj ve správném pořadí](#7-opravuj-ve-správném-pořadí)
- [Zpráva](#zpráva)
- [Příklad](#příklad)

## Kdy ji spustit

- Před prvním auditem přesnosti odpovědí, aby si jeho opravy neodporovaly
- Po změně cen, přejmenování tarifu, rebrandu nebo ukončení funkce
- Než spustíš nebo přetrénuješ AI agenta, který odpovídá z tvého webu nebo dokumentace (chat na webu, bot centra nápovědy, asistent v aplikaci)
- Když obchod slyší od zájemců cenu, limit nebo podmínku, kterou nikdo nepoznává

## 1. Vyber fakta

Začni s 10–20 fakty, která mění rozhodnutí o nákupu. Většina patří do těchto skupin:

| Skupina | Příklady |
|---|---|
| Cena | Cena za tarif, účtovací jednotka (za uživatele, za pracovní prostor, podle využití), měsíčně vs. ročně, měna, s DPH vs. bez DPH |
| Zkušební verze a tarif zdarma | Délka zkušební verze nebo pilotu, co zahrnuje, zda je potřeba karta, limity tarifu zdarma |
| Tarify | Názvy tarifů, které funkce jsou v kterém tarifu, limity využití, cena za překročení |
| Integrace | Úplný seznam a které jsou nativní, které vytvořil partner a které jdou přes konektor třetí strany |
| Zabezpečení a compliance | Certifikace a jejich typ (SOC 2 Type I vs. Type II), SSO a ve kterém tarifu je, umístění dat, zpracovatelská smlouva (DPA) |
| Smluvní podmínky | Zrušení, výpovědní doba, vrácení peněz, automatické prodloužení, minimální doba |
| Nastavení | Doba implementace, co musí udělat zákazník, co pokrývá podpora |

## 2. Sepiš všechna místa, která je uvádějí

- **Stránky webu**: ceník, srovnání tarifů, FAQ, stránky funkcí a integrací, stránka o zabezpečení, srovnávací stránky a stránky alternativ, landing pages reklam
- **Dokumentace a právní texty**: centrum nápovědy, dokumentace API, changelog, obchodní podmínky, vzor objednávky, DPA
- **Starý obsah**: články na blogu, oznámení o spuštění a stránky webinářů, které zmiňují cenu nebo limit
- **Strojově čitelné kopie**: JSON-LD typu Product/Offer (viz **schema**), `llms.txt` nebo markdown soubor s ceníkem, OKF balíček (viz [okf.md](okf.md))
- **AI nástroje, které provozuješ**: chat na webu, bot centra nápovědy, asistent v aplikaci, veřejný agent nebo MCP endpoint
- **Profily**: G2, Capterra, marketplace aplikací, Crunchbase, LinkedIn, v ČR podle oboru i Heureka nebo Firmy.cz (viz [positioning-and-consensus.md](positioning-and-consensus.md))

Prohledej vlastní doménu na klíčová slova každého faktu (`site:tvojedomena.cz "zkušební verze"` a k tomu vyhledávání na webu). Zastaralá kopie bývá na stránce, kterou nikdo za ceník nepovažuje.

## 3. Cituj, neparafrázuj

U každého faktu a místa zaznamenej přesnou větu, URL a datum, kdy jsi ji četl. Parafráze rozdíl schová: „od 49 USD“ a „49 USD za uživatele při roční platbě“ se shrnou do téhož a znamenají různé ceny.

Čti text HTML, který server vrací, nejen vykreslenou stránku. Cena, která existuje jen v obrázku, kalkulačce nebo skriptu, je zjištění sama o sobě (viz [agent-readiness.md](agent-readiness.md)). Když má místo fakt uvádět a neuvádí, zapiš „neuvedeno“. Opomenutí jsou také zjištění.

## 4. Porovnej a zařaď

| Typ | Jak vypadá |
|---|---|
| **Rozpor** | Dvě hodnoty jednoho faktu: zkušební verze 14 dní v ceníku, 30 dní ve FAQ |
| **Zastaralé** | Zůstala stará hodnota: název zrušeného tarifu v článku nápovědy |
| **Posun rozsahu** | Stejné číslo, jiná podmínka: za uživatele vs. za pracovní prostor, měsíční vs. roční platba, „SSO“ bez uvedení tarifu |
| **Opomenutí** | Seznam, ve kterém něco chybí: stránka integrací uvádí pět CRM, dokumentace čtyři |
| **Absolutní vs. podmíněné** | Marketing říká „zrušíte kdykoli“, podmínky vyžadují 30denní výpovědní dobu |
| **Nepodložené** | Tvrzení, které žádný zdroj pravdy nedokládá: certifikace na landing page, ale ne na stránce o zabezpečení |
| **Stroj vs. člověk** | Cena v JSON-LD nebo `llms.txt` se liší od viditelné ceny |

## 5. Urči zdroj pravdy a vlastníka

Marketingový text je kopie faktu, ne jeho zdroj. U každého faktu si zapiš, kde žije skutečná hodnota a kdo ji smí změnit:

| Fakt | Obvyklý zdroj pravdy | Obvyklý vlastník |
|---|---|---|
| Cena, účtovací jednotka, limity | Fakturační systém nebo konfigurace cen | Produkt nebo finance |
| Smluvní podmínky | Obchodní podmínky a objednávka | Právní oddělení |
| Certifikace, SSO, umístění dat | Stránka o zabezpečení podložená auditní zprávou | Bezpečnost |
| Funkce v tarifech, integrace | Produkt a dokumentace | Produkt |

Výsledek pak udržuj jako evidenci tvrzení:

| Fakt | Hodnota | Zdroj pravdy | Vlastník | Místa, která ho uvádějí | Stav |
|---|---|---|---|---|---|
| Délka zkušební verze | 14 dní, bez karty | Konfigurace fakturace | Produkt | ceník, FAQ, článek nápovědy, chat na webu | FAQ uvádí 30 dní: opravit |

## 6. Zeptej se vlastních AI nástrojů

Porovnání stránek mezi sebou odhalí rozpory. Neodhalí fakt, který se do znalostí bota nikdy nedostal, protože mu nic neodporuje. Polož proto každému AI nástroji, který provozuješ, přímo otázky kupujících a odpovědi zaznamenej s verdikty z [answer-accuracy.md](answer-accuracy.md).

- **Ptej se na seznamy i na ano/ne.** „S jakými CRM se integrujete?“ může vynechat položku, kterou „Integrujete se s [konkrétní CRM]?“ zodpoví správně. Vyhledávání často zodpoví úzkou otázku a v široké položku mine.
- **Ptej se na podmínku.** „Můžu to kdykoli zrušit? Je tam výpovědní doba?“ ukáže, zda bot zná podmínky, nebo jen marketingovou větu.
- **Ptej se tak, jak to říkají kupující.** „Nabízíte pilot?“, „Můžu si to nejdřív vyzkoušet?“ a „Máte zkušební verzi zdarma?“ mohou vytáhnout různé stránky.
- **Každou otázku polož několikrát** a znovu po každé reindexaci. Jedna správná odpověď dokazuje málo.

## 7. Opravuj ve správném pořadí

Každý nesoulad ohodnoť stupnicí závažnosti v [answer-accuracy.md](answer-accuracy.md) a pak opravuj od zdroje ven:

1. **Potvrď zdroj pravdy.** Když se právní oddělení a fakturace neshodnou, musí rozhodnout ony; není to úprava textu.
2. **Stránky, které kupující a crawlery navštěvují nejvíc**: ceník, srovnání tarifů, FAQ, stránka o zabezpečení.
3. **Strojově čitelné kopie**: strukturovaná data, `llms.txt`, feedy.
4. **Starý obsah**: fakt aktualizuj i s datem, nebo stránku přesměruj, pokud nemá jiný účel.
5. **AI nástroje, které provozuješ**: znovu synchronizuj nebo indexuj a polož stejné otázky znovu.
6. **Profily a katalogy**, potom žádosti třetím stranám o opravu faktů.

Znění cen, smluvních podmínek a compliance jde před zveřejněním ke schválení vlastníkovi. Rozpor neopravuj tím, že fakt všude smažeš. Chybějící fakt se doplní z cizí stránky, často starší.

## Zpráva

1. Zkontrolovaná fakta, přečtená místa a datum záznamu
2. Nesoulady podle typu a závažnosti, každý s oběma citacemi a URL
3. Evidence tvrzení se zdrojem pravdy a vlastníkem u každého faktu
4. Odpovědi AI nástrojů, které se s evidencí neshodovaly, i se zněním otázky
5. Seznam oprav v pořadí, s přesnou náhradní větou pro každou stránku
6. Co zkontrolovat nešlo (stránky za přihlášením, PDF za formulářem, bot, kterého se nelze zeptat)

## Příklad

Northwind Forms (smyšlený nástroj na tvorbu formulářů) kontroluje čtyři fakta na webu a v botu podpory:

| Fakt | Ceník | Jinde na webu | Bot podpory | Typ |
|---|---|---|---|---|
| Zkušební verze | „14 dní zdarma na vyzkoušení“ | FAQ: „Vyzkoušejte 30 dní zdarma“ | „30 dní“ | Rozpor; bot se řídí FAQ |
| SSO | Jen tarif Business | Stránka o zabezpečení: „SSO ve všech placených tarifech“ | „Ano“ (bez uvedení tarifu) | Rozpor a posun rozsahu |
| Integrace | Uvádí 6 | Centrum nápovědy uvádí 5, chybí synchronizace s tabulkami | Na otázku po seznamu uvede 5; na přímou otázku po synchronizaci s tabulkami odpoví ano | Opomenutí |
| Zrušení | „Zrušíte kdykoli“ | Podmínky: 30denní výpovědní doba u ročních tarifů | „Zrušíte kdykoli“ | Absolutní vs. podmíněné |

Konfigurace fakturace říká 14 dní, takže se nejdřív změní FAQ, pak se bot znovu zaindexuje a dostane stejnou otázku. Věta o SSO na stránce o zabezpečení jde k vlastníkovi zabezpečení. Text o zrušení jde právnímu oddělení i s citací podmínek vedle.
