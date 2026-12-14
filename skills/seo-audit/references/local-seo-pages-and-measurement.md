# Stránky poboček a měření

Tuto referenci použij, když požadavek zahrnuje lokální stránky, schema nebo reporting výkonu.

## Obsah stránky, který pomůže místnímu zákazníkovi

U skutečné pobočky pro zákazníky uveď přesné údaje o místě a kontaktech, otevírací dobu, služby dostupné na místě, odkazy na rezervaci/hovor, informace o příjezdu a parkování, pokud je znáš, důkazy o personálu nebo pobočce a užitečné informace o okolí a službách. Odkazuj na ni z rozcestníku poboček a z relevantních stránek služeb.

U pokrytí službami bez kanceláře vysvětli skutečnou dostupnost, omezení, pravidla pro dojezd nebo výjezd, relevantní ukázky místních zakázek, pokud jsou k dispozici, a jasnou cestu k poptávce. Uveď, že jde o oblast působnosti. Neukazuj falešnou adresu ani nenaznačuj pobočku s obsluhou.

Příklad rozhodnutí: instalatér má jednu provozní základnu a obsluhuje dvě blízká města. Může stačit jedna poctivá stránka pokrytí. Samostatné stránky měst jsou opodstatněné jen díky dalším užitečným informacím nebo důkazům; ani jedno město si automaticky nezaslouží další Business Profile.

Před škálováním ověř stabilní zdroj dat a smysluplné rozdíly mezi stránkami. Zkontroluj aktuální [pravidla proti doorway stránkám](https://developers.google.com/search/docs/essentials/spam-policies#doorway-abuse). Opodstatněné šablony směruj do programmatic-seo a hierarchii do site-architecture; pokud navržené varianty nepřinášejí hodnotu, stránky sluč. Na malém českém trhu má většina měst nízký objem hledání, takže stránky pro jednotlivá města se vyplatí jen tam, kde existuje skutečná poptávka a odlišný obsah.

## Lokální strukturovaná data

Použij nejkonkrétnější přesný podtyp LocalBusiness a stabilní identifikátor pro každou skutečnou pobočku. Odpovídej viditelným faktům na stránce; propoj URL pobočky, veřejný telefon, otevírací dobu a fyzické souřadnice, kde to dává smysl. Neoznačuj města v oblasti působnosti jako vymyšlené pobočky a nezveřejňuj skrytou adresu bydliště přes JSON-LD.

Důležitý rozdíl: Schema.org může podnik popsat, aniž by splnil požadavky Googlu na rich results. [Dokumentace Googlu k LocalBusiness](https://developers.google.com/search/docs/appearance/structured-data/local-business) vyžaduje pro tuto funkci vyhledávání adresu. U podniku, který ji zveřejnit nemůže, chraň soukromí a vysvětli, že požadavek na rich result splněn není; nevymýšlej adresu a neslibuj způsobilost jen na základě `areaServed`.

Markup samoobslužných recenzí v LocalBusiness nezíská hvězdičky jen proto, že podnik zobrazuje reference. Neimportuj hodnocení z profilu do markupu jako zkratku k hvězdičkám.

Pro implementaci použij schema. Validuj vykreslenou stránku a relevantní testovací nástroje a pak ověř, že nasazený markup odpovídá veřejnému obsahu. Stažení čistého textu nedokazuje, že JSON-LD vkládaný JavaScriptem chybí. Validace nezaručuje zobrazení ani změnu pozice v local packu.

## Měř výsledky u zákazníků

Veď výchozí stav podle pobočky a období:

| Metrika | Důkaz | Omezení interpretace |
|---|---|---|
| Kvalifikované hovory/rezervace/leady | CRM nebo výsledky potvrzené majitelem | Deduplikuj; atribuce může být neúplná |
| Interakce s profilem | Dostupný export výkonu Business Profile (v ČR i statistiky Firmy.cz) | Interakce není dokončený prodej |
| Organické lokální dotazy/stránky | Reporty dotazů/stránek v Search Console | Prahy ochrany soukromí a agregace omezují detail |
| Akce na webu z odkazů v profilu | Analytika s konzistentními kampaňovými tagy | Souhlas s cookies, blokátory a tagování mohou ovlivnit počty |
| Lokální viditelnost | Srovnatelná pozorování dotazů/lokalit | Záleží na vzdálenosti, personalizaci a kolísání |

Pro odkazy na web v profilech používej konzistentní konvenci tagování a kanonickou URL pobočky drž stabilní. Otestuj, že přesměrování a rezervační procesy zachovají potřebnou atribuci. U sledování hovorů ponech skutečný dosažitelný kontakt na podnik a ověř aktuální pravidla platformy pro telefony; nenahrazuj naslepo kanonická čísla v citacích.

Změny posuzuj vůči srovnatelnému období, sezónnosti, změnám otevírací doby a kapacitě služeb. Zaznamenej, co se změnilo a kdy. Nárůst viditelnosti ber jako pozorování, ne jako důkaz příčinné souvislosti nebo dodatečných tržeb. Načasování kontroly domluv s uživatelem, místo slibování univerzální lhůty pro zlepšení.
