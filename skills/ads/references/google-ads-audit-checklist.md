# Checklist auditu Google Ads (e-commerce)

Položkový audit živého účtu Google Ads + Merchant Center zaměřený na e-commerce: 34 kontrol, postavených tak, aby našly promrhaný rozpočet, odhalily příležitosti k oslovení nových zákazníků a ukázaly přírůstkové tržby dřív, než začneš škálovat.

**Nejdřív načti [audit-guardrails.md](audit-guardrails.md) — určuje, jak se hodnotí každá položka níže.** Každá kontrola skončí právě jedním výsledkem z **prošlo / neprošlo / neznámo / nevztahuje se**. *Neznámo* (důkaz není k dispozici) snižuje pokrytí, nikdy zdraví. *Nevztahuje se* (např. kontroly Shoppingu na lead gen účtu) neovlivňuje ani jedno. Nehodnoť, co jsi neviděl, nevymýšlej vylučující klíčová slova a každou změnu nejdřív navrhni, než sáhneš na živý účet.

Postupuj shora dolů. U každé položky zapiš výsledek, důkaz, který jsi viděl (nebo chybějící zdroj), a — při neúspěchu — návrh opravy, ne provedenou opravu.

**Český e-shop:** Google Ads je obvykle jen část placeného výkonu. Pokud klient inzeruje i na Skliku (vyhledávání, produktové kampaně se Zboží.cz) nebo na srovnávačích (Heureka, Zboží.cz, Glami), zaznamenej to jako mimo rozsah tohoto checklistu, ale zohledni to při hodnocení atribuce, brandové poptávky a rozdělení rozpočtu.

---

## Měření

1. **Konfigurace měření konverzí** — Ověř jediný zdroj pravdy pro nákupy. Dva systémy počítající stejnou objednávku (import z GA4 + nativní tag, nebo duplicitní gtag) nafukují konverze a nutí systém nabídek optimalizovat na fantomový objem. *Neprošlo při dvojím počítání nebo chybějící hodnotě nákupu; prošlo při ověřené testovací konverzi se správnou hodnotou + měnou.* Hloubkově: skill **conversion-tracking**. V EU zkontroluj i Consent Mode v2 — bez něj Google v EHP omezuje remarketing a měření.

## Cílení

2. **Zákaznický seznam pro cílení publika** — Ověř, že je nahraný hashovaný seznam e-mailů zákazníků a že se *aktivně používá* — jako signál/zdroj lookalike pro oslovení nových zákazníků a jako vyloučení tam, kde má být (stávající kupující v kampaních bez upsellu). Nahraný, ale nepoužívaný = neprošlo. Hloubkově: Customer Match v [audience-targeting.md](audience-targeting.md). V EU musí mít nahrání seznamu oporu v GDPR (právní základ, informování zákazníků v zásadách ochrany osobních údajů).
3. **Seznamy vylučujících klíčových slov** *(Search, Shopping)* — Projdi sdílená a kampaňová vylučující slova kvůli nerelevantním dotazům, dotazům mimo trh nebo neziskovým dotazům, které vysávají rozpočet. **Bez reportu vyhledávacích dotazů → neznámo, ne neprošlo.** Nikdy nejmenuj kandidáty na vylučující slova z fantazie; vyžádej si report a proveď kontrolu nadměrného blokování (viz audit-guardrails).

## Struktura kampaní

4. **Oddělení brandu a non-brandu** — Izoluj brandovou návštěvnost do vlastní kampaně. Brandové výrazy schované v „obecných“ nebo univerzálních kampaních nafukují blended ROAS a skrývají neefektivitu non-brandu. Neprošlo, pokud brand a non-brand sdílejí kampaň bez možnosti je odlišit.

## Merchant Center (GMC)

5. **Nastavení dopravy** — Ověř, že nastavené rychlosti/ceny dopravy odpovídají skutečnému plnění. Podhodnocená rychlost prohrává aukci; nadhodnocená riskuje zamítnutí. Hranice pro dopravu zdarma by se měly promítnout.
6. **Akce (Promotions)** — Zkontroluj, že probíhající výprodeje, slevy a trvalé nabídky jsou nastavené jako akce v GMC, aby se v reklamách Shopping zobrazily jako odkazy na akci. Chybí = necháváš CTR na stole. V EU: uváděná sleva musí vycházet z nejnižší ceny za posledních 30 dní (směrnice Omnibus, v ČR zákon o ochraně spotřebitele).
7. **Názvy produktů ve feedu** — Prvních ~70 znaků názvu dělá hodnocení i kliky. Ověř, že klíčové slovo s nejvyšším záměrem a pak hlavní funkce/přínos stojí *před* zkrácením — názvy začínající značkou ten prostor plýtvají, pokud značka není dotazem.
8. **Obrázky produktů** — Posuď, zda obrázky v karuselu Shopping vynikají (čisté, na bílém pozadí tam, kde je to vyžadováno, ale odlišné od konkurence). Slabé obrázky zastropují CTR bez ohledu na nabídku.
9. **Přehled kvality obchodu** — Přečti diagnostiku Merchant Center: zamítnutí, chybějící/neplatné atributy (GTIN, dostupnost, nesoulad cen) a varování feedu. Zamítnuté produkty = tichý únik tržeb s nulou zobrazení.
10. **Hodnocení produktů** — Ověř, že se hodnocení jednotlivých produktů synchronizují ze zdroje recenzí a zobrazují jako hvězdičky. Nastavený feed, který hvězdičky neukazuje, je neúspěch, za kterým stojí jít.
11. **Zobrazení u způsobilých produktů** — Ověř, že se skutečně zobrazuje celý katalog, ne jen hrstka hlavních SKU, která nasaje všechna zobrazení. Způsobilé produkty s nulou zobrazení jsou neotestovaný sortiment.

## Shopping

12. **Segmentace kampaní** — Ověř, že každý segment Shopping/PMax má dost konverzí (~30–50+ měsíčně), aby se systém nabídek mohl učit. Přílišná segmentace vyhladoví každou škatulku; nejdřív konsoliduj, pak přidávej strukturu. Na menším českém trhu se tato hranice překračuje hůř — konsolidace je tu obvykle správná volba.
13. **Rozdělení rozpočtu mezi produkty** — Sleduj, zda útrata teče do SKU s pozitivním ROI. Pokud poraženci jedí rozpočet a vítězové jsou omezení, je to neúspěch v alokaci (navrhni přesun; nepřestavuj reflexivně kampaň ve fázi učení).

## Nabídky a rozpočet

14. **Strategie nabídek — brand** *(Search)* — U brandu jsou kliky s vysokým záměrem levné a téměř jisté; základní tROAS/Maximalizace hodnoty konverzí může nechat Google přeplácet za objem, který bys vyhrál tak jako tak. U brandu upřednostni ruční/portfoliovou kontrolu nebo těsný cíl.
15. **Cíle nabídek kampaní** — Ověř každou cílovou ROAS/CPA vůči typu kampaně (brand vs. non-brand, hlavní produkty vs. long-tail). Jeden plošný cíl napříč nesourodou ekonomikou = neprošlo — a podle audit-guardrails jeden poměr rozpočtu k CPA nesedí na všechny cíle.
16. **Non-brandové výrazy v brandových kampaních** — Přečti vyhledávací dotazy brandové kampaně a hledej obecné, non-brandové dotazy, které tam prosákly. Přesuň je do non-brandu, aby brandový ROAS nepodpíraly útraty za oslovení nových zákazníků.
17. **Strategie nabídek — non-brand** *(Search, PMax, Shopping, Demand Gen)* — Sladi strategii s objemem a cílem: nabídky podle hodnoty potřebují konverzní data; slabé kampaně mohou potřebovat nejdřív ruční nabídky/tCPA. Nesouladná strategie při nízkém objemu z fáze učení nikdy nevyjde.

## Search

18. **Nové vyhledávací dotazy pro rozšíření** — Vytěž z reportu vyhledávacích dotazů konvertující dotazy, na které zatím přímo necílíš; rozšiř je do klíčových slov a jejich jazyk vrať do názvů produktů a obsahu. (Stejný report podmiňuje položku 3 — stáhni jednou, použij pro obě.)
19. **Výkon textů reklam** — Zkontroluj CTR vzhledem k zobrazením, sílu reklamy a to, zda se slabé reklamy obnovují. Slabé copy zvyšuje CPC přes skóre kvality dřív, než vůbec stojí konverzi.
20. **Typy shody brandových klíčových slov** — Klíčová slova na ochranu brandu by měla běžet jen v přesné nebo frázové shodě. Volná shoda na brandu zve Google, aby utrácel brandový rozpočet za volně související dotazy s nižším záměrem.
21. **Kvalita brandových textů reklam** — Ověř, že brandové reklamy používají konzistentní formátování, začínají USP a sledují kalendář akcí. Brand je tvoje plocha s nejvyšším záměrem; obecné brandové copy nedostatečně konvertuje publikum, které už máš.
22. **Skóre kvality** — Nízké QS znamená vyšší CPC a nižší pozici při stejné nabídce. Čti ho jako diagnostiku (složky očekávaná CTR / relevance reklamy / dojem ze vstupní stránky), ne jako metriku k obcházení.

## Performance Max

23. **Signály PMax** — Ověř, že skupiny podkladů skutečně nesou signály publika — témata vyhledávání plus zákaznický seznam — místo prázdných polí signálů. Signály jsou doporučující, ne závazné, ale prázdné se vzdávají skutečné páky optimalizace.
24. **Rozpočet PMax v Shoppingu** — Shopping je obvykle hlavní zdroj peněz uvnitř PMax. Ověř, že smysluplný podíl útraty PMax tam skutečně přistává (podle reportu účtu nebo dat na úrovni produktů), místo aby odtékal do displeje/videa s nízkým záměrem.

## Landing page

25. **Funnel přes srovnávací stránku** — Hledej recenzní stránku ve stylu listicle na nezávislé doméně, která staví značku na 1. místo — ověřený funnel pro studenou návštěvnost, na který může Shopping/PMax mířit. V ČR pozor na zákon o ochraně spotřebitele a nekalou soutěž: skrytá reklama vydávaná za nezávislou recenzi je zakázaná, stránka musí být zřetelně označená jako obchodní sdělení.
26. **Přímé srovnávací stránky s konkurenty** — Stránky „my vs. oni“, které zachytí poptávku ve fázi srovnávání. Jejich absence je příležitost, ne vada. Srovnávací reklama musí být v EU objektivní a ověřitelná.
27. **Advertorialy** — Ověř, zda studenou návštěvnost z Googlu vítají advertorialové landing pages (vedené příběhem, s redakčním dojmem), ne jen holá produktová stránka.
28. **Optimalizace landing page** — Ověř, že slib reklamy (nabídka, cena, hlavní produkt) je na landing page jasně vidět nad ohybem. Nesoulad mezi reklamou a stránkou promrhá klik bez ohledu na nabídku — nejsilnější oprava po kliku.

## Demand Gen

29. **Výkon podle formátu** — Segmentuj výsledky Demand Gen podle sítě (Shorts, In-Stream, In-Feed + Discover, Gmail, Display) a najdi formát, který skutečně přináší efektivní konverze; blended číslo DG skrývá vítěze i odtok.
30. **Kvízový funnel pro studenou návštěvnost** *(Landing page)* — Kvízový funnel zahřeje a segmentuje studenou návštěvnost z Googlu/Demand Gen přes personalizovanou cestu. Jeho absence je mezera ve funnelu pro nové zákazníky, kterou stojí za to označit.
31. **Demografie Demand Gen** — Analyzuj výkon podle věku, pohlaví, rodičovského stavu a pásem příjmu domácnosti, abys zachytil špatné doručování a podložil vyloučení/úpravy nabídek.
32. **Kampaň na začátek funnelu** *(Search)* — Ověř, že něco oslovuje studená publika, která produkt ještě neznají — s konverzním cílem, ne s holým cílem povědomí. Účty jen se spodkem funnelu narazí na strop existující poptávky.

---

## Kontroly změn z prosince 2026

**Ověřeno 6. prosince 2026.** Před akcí znovu zkontroluj oficiální oznámení; zaznamenej skutečná nastavení účtu a dotčené trhy.

33. **Extrakce obrázků z landing page v PMax** — Od **4. prosince 2026** mají nově vytvořené kampaně PMax ve výchozím stavu zapnutou extrakci obrázků v rozhraní, Editoru i API, i když jsou dynamické obrázky na úrovni účtu vypnuté. Stávající kampaně si ponechávají svou konfiguraci. Zkontroluj šablony nových kampaní, skutečná nastavení kampaní, práva k obrázkům na landing pages a zastaralé nabídky. Zaznamenej zamýšlenou volbu vlastníka; zapnutá automatizace sama o sobě není chyba. Pro odhlášení použij Nastavení kampaně → Optimalizace podkladů → Obrázky → Obrázky z vstupní stránky, nebo explicitně nastav `GENERATE_IMAGE_EXTRACTION` na `OPTED_OUT` v `asset_automation_settings`. Aktualizace přes API nahrazují celé pole nastavení: načti a zachovej ostatní zamýšlené položky. Neodvozuj odhlášení z přepínače na úrovni účtu ani z nepřečteného nastavení kampaně. Zdroje: [datované oznámení pro vývojáře](https://developers.google.com/ads/blog/posts/2026/10/upcoming-changes-to-image-extraction-in), [návod pro rozhraní](https://support.google.com/google-ads/answer/16189810?hl=en).
34. **Výpadek Shoppingu v Itálii** — [Oficiální oznámení](https://support.google.com/google-ads/answer/2454022?hl=en) Googlu uvádí, že reklamy Merchant, CSS Shopping a Local Inventory ve Vyhledávání, Vyhledávání obrázků a Lens v **Itálii** budou dočasně odstraněny do rána **16. prosince 2026 italského místního času**. Identifikuj feedy cílené na Itálii, expozici Shopping/PMax, rozpočty a prognózy pro danou zemi; jakoukoli reakci v kanálech/rozpočtu navrhni ke schválení. Bezplatné záznamy a doručování Shoppingu na jiných trzích toto oznámení neovlivňuje. Feedy dál udržuj pro způsobilá použití; ve výchozím stavu nemaž italské produkty ani nezastavuj globální Shopping. Aktuální dostupnost ověřuj znovu, místo abys sliboval datum obnovení.

---

## Hloubkové rozbory pro položky 1 a 3

Tyto dvě kontroly najdou na většině účtů nejvíc peněz. Když kterákoli neprojde, spusť hlubší verzi.

### Audit konverzního signálu (položka 1)

Položka 1 se ptá, zda se konverze počítají správně. Tento rozbor se ptá, zda se systém nabídek učí ze správných akcí. Chytré nabídky optimalizují na cokoli, co je zahrnuto ve sloupci „Konverze“, takže levná akce zahrnutá tam naučí účet kupovat jí víc. Mechanika nastavení je ve [skillu conversion-tracking](../../conversion-tracking/SKILL.md); tohle je audit.

Stáhni každou aktivní konverzní akci s kategorií, nastavením počítání (jedna nebo každá), hodnotou (statická nebo dynamická), stavem primární nebo sekundární a nedávným objemem. Pak zkontroluj:

1. **Akce s nízkým záměrem, které živí nabídky.** Registrace k newsletteru, zobrazení stránek, hloubka scrollu, přidání do košíku na lead gen účtu nebo jakýkoli formulář, který by obchod nenazval leadem. Pokud je některá primární, systém nabídek na ni optimalizuje.
2. **Dvojí počítání.** Stejná událost měřená dvakrát (import z GA4 plus nativní tag, dva tagy na jedné děkovací stránce), nebo leadová akce nastavená na počítání „každé“, když člověk může odeslat formulář víckrát.
3. **Nesoulad hodnot.** Statická hodnota u akce, jejíž skutečná hodnota se liší (nákupy s různou velikostí objednávky, leady, které se uzavírají s různou velikostí obchodu), nebo hodnoty, které neodrážejí marži či míru uzavření.
4. **Primární vs. sekundární.** Primární by měly být jen akce, které měří tržby nebo kvalifikovanou pipeline. Ostatní nech jako sekundární (jen pozorování), abys o nich mohl dál reportovat.
5. **Kvalita leadů u lead gen.** Spoj vzorek nedávných konverzí s výsledky v CRM. Pokud se leady z jedné akce jen zřídka stanou příležitostmi, neměla by učit systém nabídek.

Zakonči jedinou změnou, která s největší pravděpodobností zlepší kvalitu leadů nebo tržeb, a tím, co ověřit, než ji provedeš. Změna toho, které akce jsou primární, resetuje učení ve všech kampaních, které je používají, takže ji navrhni ke schválení a naplánuj mimo špičkové období.

### Promrhaná útrata a vylučující slova (položka 3)

S reportem vyhledávacích dotazů (a reportem umístění pro Display, PMax nebo Demand Gen) za posledních 30–60 dní:

1. **Označ dotazy a umístění s útratou nad cílovým CPA a nulou konverzí.** Než označíš dotazy s nízkou útratou za promrhané, použij výpočet konverzního poměru bodu zvratu z [reading-google-ads-data.md](reading-google-ads-data.md).
2. **Seskup je podle důvodu:** nerelevantní záměr, špatná geografie, nekvalitní umístění, nechtěné výrazy konkurence, uchazeči o práci a podobně.
3. **Rozděl seznam na dva:**
   - **Bezpečné přidat hned:** zjevně nerelevantní ke všemu, co prodáváš.
   - **Ověř před vyloučením:** výrazy blízké brandu, výzkumné dotazy z horní části funnelu a cokoli, co může pomoci pozdější konverzi. Tyto vyžadují rozhodnutí člověka.
4. **Sečti útratu, kterou by každý seznam za minulé období ušetřil.** Právě toto číslo zajistí, že se seznam projde.

Vylučující slova zůstávají návrhem ke schválení. U každého kandidáta proveď kontrolu nadměrného blokování z [audit-guardrails.md](audit-guardrails.md) a ověř mechaniku typů shody (vylučující volná shoda vyžaduje přítomnost všech svých slov) v [google-search-playbook.md](google-search-playbook.md).

---

## Souhrn

- Hodnoť jen ověřené položky. Prezentuj **zdraví** (poměr prošlo/neprošlo u ověřených kontrol) a **pokrytí důkazy** (podíl použitelných kontrol, které jsi mohl ověřit) jako dvě samostatná čísla — nikdy je nemíchej.
- Pod 60% pokrytím reportuj zjištění a neznámé místo jednoho skóre zdraví (viz pásma pokrytí v audit-guardrails).
- Vypiš každé neznámo s přesným důkazem, který bys k jeho vyřešení potřeboval (obvykle: report vyhledávacích dotazů, přístup do Merchant Center, nastavení konverzních akcí nebo reporty PMax/DG na úrovni účtu).
- Neúspěchy dodej jako návrhy oprav — současný stav → navrhovaná změna → očekávaný efekt → návrat zpět — a aplikuj je jen s výslovným souhlasem.

---

*Převzato do rámce tohoto skillu z veřejného Google Ads Audit Checklistu od ECHELONN (Jackson Blackledge, ECHELONN.IO). Struktura položek s uvedením zdroje; popisy a skórování jsou přepsány do hlasu tohoto skillu a spojeny se čtyřstavovým modelem auditu v [audit-guardrails.md](audit-guardrails.md). Hloubkové rozbory pro položky 1 a 3 znovu formulují audit konverzního signálu a hledač promrhané útraty z „The Paid Ads Operator's Guide to Claude“ Marka Dąbrowského (Adlume, 2026-07-16).*
