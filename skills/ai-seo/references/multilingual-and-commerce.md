# Vícejazyčné AEO a nákupní plochy AI

Dvě rozšíření základního postupu, která selhávají předvídatelným způsobem: překlad anglického AEO plánu na jiné trhy a investice do nákupních ploch AI pro produkty, které tyto plochy zobrazují jen zřídka.

## Vícejazyčné AEO a AEO pro více trhů

Jazyk dotazu mění, které zdroje se citují. Analýza 3,25 miliardy citací napříč sedmi modely a 14 zeměmi od Profound, s prompty v rodném jazyce, zjistila, že mix citací a podíl sociálních zdrojů se s jazykem dotazu podstatně měnil (Profound, duben 2026). Španělsky mluvící trhy vypadaly napříč zeměmi podobně, takže jazyk někdy znamenal víc než geografie. Lišily se i platformy: Google AI Overviews čerpaly z pestré sady lokálních sociálních zdrojů, zatímco sociální citace ChatGPT zůstávaly soustředěné na Reddit. Profound prodává sledování viditelnosti v AI; ber to jako výzkum dodavatele a ověř ve vlastní kategorii.

### Checklist

1. **Jazyk a zemi ber jako samostatné dimenze.** Španělština v Mexiku, španělština ve Španělsku a angličtina v Mexiku jsou tři konfigurace. (Obdobně čeština v ČR a slovenština na Slovensku jsou dva trhy, i když se publikum částečně překrývá.)
2. **Prompty stav na poptávce v rodném jazyce.** Používej lokální výzkum zákazníků, lokální vyhledávací výrazy a rodilé mluvčí. Anglický seznam promptů nepřekládej slovo od slova; názvy kategorií, jednotky a rozhodovací kritéria se liší.
3. **Každý prompt spusť v každém cílovém vyhledávači** a citované zdroje klasifikuj: vlastní, konkurent, získaný redakční obsah, institucionální, sociální, marketplace nebo katalog (taxonomie v [citations-vs-recommendations.md](citations-vs-recommendations.md)).
4. **Najdi lokální trh zdrojů.** Zaznamenej, kteří lokální vydavatelé, katalogy, recenzní weby, komunity a autority se v jednotlivých vyhledávačích opakují. Nepředpokládej, že Reddit, YouTube, LinkedIn nebo globální vydavatel znamenají všude totéž. (V ČR to bývají např. Heureka, Firmy.cz, oborová média a česká diskusní fóra; na malém trhu s ~10,9 mil. lidmi je jich méně, takže každý zdroj váží víc.)
5. **Audituj lokální fakta.** Ceny a měna, dostupnost, zásady, právní tvrzení, provozní doba podpory a lokální entity. Špatná lokální cena je kritická chyba (viz [answer-accuracy.md](answer-accuracy.md)).
6. **Rozliš tři typy mezer.** Mezera v překladu znamená, že stránka existuje, ale ne v tomto jazyce. Informační mezera znamená, že fakt lokálně nikde neexistuje. Mezera v entitě znamená, že vás lokální profily popisují nekonzistentně.
7. **Lokální kanály doporučuj jen tam, kde je lokální mix citací podporuje.**
8. **Pro každou lokalizovanou stránku urči kontrolu rodilým mluvčím a vlastníka aktuálnosti.**
9. **Každý jazyk, zemi a vyhledávač reportuj zvlášť**, než cokoli sloučíš.

## Nákupní plochy AI

Do nákupních funkcí AI (ChatGPT Shopping, produktové výsledky v Google AI Mode, agent Muse od Mety a podobné) se vyplatí investovat jen u kategorií, které skutečně zobrazují. V testech Profound byla kategorie produktu silnějším spouštěčem ChatGPT Shopping než formulace s nákupním záměrem: fyzické spotřební produkty ho aktivovaly mnohem častěji než software, služby, cestování nebo finanční produkty (Profound, březen 2026; observační, OpenAI pravidla spouštění nezveřejnila). Aktuální požadavky na obchodníky a feedy ověř v dokumentaci každé platformy, včetně toho, zda je funkce v ČR vůbec dostupná.

### Nejdřív ověř vhodnost

Před jakýmkoli auditem nabídku klasifikuj:

| Nabídka | Typická vhodnost |
|---|---|
| Spotřební produkt, který jde odeslat, spotřební zboží | Vysoká; audituj kompletně |
| Velké vybavení nebo vozidla | Testuj úzce |
| Software, digitální produkty, služby, cestování, finanční produkty | Obvykle nízká; úsilí věnuj raději běžným doporučením v AI |
| Čistě lokální nabídky | Zaměř se na lokální plochy a Firemní profil |

Pak testuj opakovanými reprezentativními prompty. Karty a nabídky se mezi běhy liší, takže jeden karusel není žebříček.

### Audit dat (když vhodnost je skutečná)

- Kanonický název a popis, značka a identifikátory (GTIN, MPN)
- Kategorie, atributy, varianty, velikosti, barvy a kompatibilita
- Obrázky
- Cena, měna, stav slevy a dostupnost, včetně toho, jak rychle se změny propisují (v EU musí sleva uvádět nejnižší cenu za posledních 30 dní)
- Doprava, vrácení a zásady obchodníka
- Recenze a hodnocení od skutečných zákazníků

Agenti, kteří nakupují, můžou čerpat i přímo z obchodních katalogů. Muse například prohledává produktový katalog Shopify, takže data katalogu obchodníka na Shopify jsou součástí auditu.

Porovnej feed, produktovou stránku, strukturovaná data, záznamy obchodníka a nabídky na marketplacech a hledej rozpory (v ČR i XML feedy pro Heureku a Zboží.cz). Chybná data oprav dřív než jakoukoli redakční práci. Tři výsledky sleduj zvlášť: zda je produkt zahrnut, zda jste hlavním obchodníkem nebo nabídkou a zda se objevujete mezi všemi nabídkami.

Nikdy nevymýšlej recenze, hodnocení, dostupnost ani slevy. Protokoly na straně agentů (Merchant Center, UCP) viz sekce Agentní zážitky v SKILL.md.

---

*Původ frameworku: checklist pro trhy a ověření vhodnosti pro commerce převzaté (přeformulované a přestrukturované) ze skillů international-aeo-strategist a ai-commerce-readiness-auditor od Profound pod licencí MIT a z jejich studií (březen a duben 2026), uvedeno.*
