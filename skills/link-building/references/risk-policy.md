# Zásady rizika

Co Google považuje za link spam, jak zkontrolovat web před zaplacením umístění, jak posoudit dodavatele odkazů a co dělat, pokud už profil problémy má. Zásady ověřeny podle zásad proti spamu Google Search Central, naposledy aktualizovaných 2026-08-28. Před radou v hraničním případě je ověř znovu.

## Co říká Google

Google definuje link spam jako vytváření odkazů „primárně za účelem manipulace s pozicemi ve vyhledávání“. Uvedené příklady zahrnují:

- Nákup nebo prodej odkazů, které předávají hodnocení, včetně výměny zboží nebo služeb za odkazy a zaslání produktu výměnou za příspěvek s odkazem
- Nadměrné výměny odkazů a partnerské stránky vytvořené jen pro křížové odkazování
- Automatizované programy nebo služby, které vytvářejí odkazy
- Textové reklamy nebo textové odkazy, které neblokují předávání hodnocení
- Advertorialy nebo nativní reklamy s placenými odkazy, které předávají hodnocení
- Odkazy s optimalizovaným anchor textem v článcích, guest postech nebo tiskových zprávách distribuovaných na jiných webech

Google zároveň uvádí, že nákup a prodej odkazů je běžnou součástí reklamy a sponzoringu a že nejde o porušení, pokud odkazy nesou `rel="sponsored"` nebo `rel="nofollow"`. Pro obsah vytvářený uživateli, jako jsou komentáře a příspěvky ve fórech, použij `rel="ugc"`.

Zvlášť pak zásada o **zneužívání reputace webu** (site reputation abuse) pokrývá obsah třetích stran umístěný na silném webu hlavně proto, aby si vypůjčil jeho signály pro hodnocení. Sem spadá zaplacení článku v sekci „partnerský obsah“ velkého vydavatele s cílem umístit komerční stránku.

## Placená umístění

Platit za viditelnost je legitimní. Pravidlo se týká předávání hodnocení a označení.

| Umístění | V souladu se zásadami Googlu? | Co říct uživateli |
|---|---|---|
| Sponzorovaný zápis v katalogu nebo seznamu „nejlepší X“ | Ano | Potřebuje odkaz `sponsored` nebo `nofollow` a viditelné označení |
| Sponzoring newsletteru nebo podcastu | Ano | Označ jako sponzorované; odkazy v e-mailu hodnocení stejně nepředávají |
| Produkt zaslaný zdarma k recenzi | Ano | Recenzent odkaz opatří atributem a vztah přizná (v USA platí pravidla FTC pro doporučení; v ČR povinnost označit obchodní sdělení, např. #spolupráce/#reklama) |
| Placený guest post s followed odkazem | Ne | Google ho uvádí jako link spam. Rozhodne uživatel; proveď kontroly webu níže |
| Placené vložení do existujícího článku („niche edit“, kontextový odkaz) | Ne | Totéž. Zkontroluj také, že věta zní přirozeně a stránka je k tématu |
| Pronajatý odkaz s měsíční platbou | Ne | Totéž. Odkaz zmizí, jakmile platba skončí, takže jakýkoli efekt je dočasný |
| Balíček odkazů na celém webu nebo v patičce | Ne | Nejsnáze odhalitelný placený vzorec. Vyšší riziko než jednotlivá umístění |
| Odkazy z privátních sítí blogů | Ne | Nepoužívat |

Sponzorované umístění se může vyplatit kvůli referral návštěvnosti a viditelnosti v AI. AI enginy stránku čtou bez ohledu na to, zda odkaz předává hodnocení. Posuzuj ho podle publika a hodnoty citací a nikdy uživateli neslibuj, že z něj bude SEO přínos.

> V ČR: Placený článek musí být bez ohledu na atribut odkazu zřetelně označen jako reklama/obchodní sdělení. Skrytá reklama je v rozporu se zákonem o regulaci reklamy a zákonem o ochraně spotřebitele.

## Pokud se uživatel rozhodne kupovat followed odkazy

Jednou uveď pravidlo a riziko: placený followed odkaz je mimo zásady Googlu, Google ho může ignorovat a velký nebo zjevný vzorec může vést k ručnímu opatření. Pak uživateli pomoz nakupovat opatrně. Na tržišti je každý vydavatel samostatný web, takže tyto kontroly prováděj u každého webu zvlášť, ne u tržiště jako celku.

1. **Tematická shoda.** Web i stránka se věnují tématu uživatele. Odkaz mimo téma je nejjasnějším znakem nákupu.
2. **Skutečná návštěvnost.** Organická návštěvnost, která je podle odhadu třetí strany stabilní nebo roste. Stagnující nebo klesající návštěvnost u webu, který publikuje denně, naznačuje, že produktem jsou samotné články.
3. **Odchozí odkazy.** Přečti si pár nedávných článků. Odkazy na nesouvisející kasina, půjčky nebo doplňky stravy znamenají, že web prodává každému.
4. **Samotná stránka.** U vložení: stránka je zaindexovaná, má návštěvy a nová věta zapadá do stávajícího textu.
5. **Anchor text.** Značkové nebo neutrální anchory. Anchory s přesnou shodou klíčového slova jsou vzorec, který Google jmenuje.
6. **Objem a tempo.** Pár relevantních umístění v průběhu času. Desítky za týden z podobných webů tvoří vzorec.
7. **Záznam.** U každého umístění zaznamenej URL, cenu, datum a atribut odkazu, aby šly odkazy později opatřit atributem nebo odstranit.

Výsledek měř na pozicích a návštěvnosti cílové stránky, ne na počtu koupených odkazů.

## Prověření dodavatele odkazů

Když se uživatel ptá, zda je link buildingová agentura nebo tržiště bezpečné, zkontroluj:

1. **Prodávají „do-follow“ odkazy za cenu za odkaz nebo podle domain ratingu?** To je prodej hodnocení. Řekni to: odkazy jsou mimo zásady Googlu a uživatel rozhoduje, zda to přijme.
2. **Umí umístění ukázat?** Skutečný outreach vytváří stránky na webech s vlastním publikem a podepsanými autory. Seznam webů, které za poplatek publikují cokoli, je síť.
3. **Prodávají weby každému?** Hledej stránku „pište pro nás“ na jakékoli téma, odchozí odkazy na nesouvisející kasina, půjčky nebo doplňky stravy a stagnující či klesající návštěvnost.
4. **Volíš si anchor text ty?** Dodavatelé, kteří ti v guest postech nechají vybrat anchory s přesnou shodou, nabízejí vzorec, který Google jmenuje.
5. **Co reportují?** Samotné počty odkazů a domain rating, bez pozic a návštěvnosti, znamenají, že produktem jsou odkazy.

Agentury, které prodávají práci (obsah, digitální PR, outreach tvým jménem a umístění, která nemůžou zaručit), zůstávají v souladu se zásadami.

## Pokud už profil problémy má

- **Ruční opatření v Search Console:** přečti si oznámení v sekci Zabezpečení a ruční opatření. Odstraň nebo opatři atributem odkazy, které máš pod kontrolou nebo za které jsi zaplatil, zdokumentuj, co se odstranit nepodařilo, a pak podej žádost o opětovné posouzení, která vysvětlí, co se stalo a co se změnilo.
- **Bez ručního opatření, ale s historií nakupovaných odkazů:** přestaň kupovat, tam, kde máš kontakt, požádej o odstranění nebo atribut `sponsored` a soustřeď se na získávání odkazů. Google uvádí, že většinu spamových odkazů algoritmicky ignoruje.
- **Disavow:** Google doporučuje nástroj pro odmítnutí odkazů jen tehdy, když existuje ruční opatření nebo velké množství placených či spamových odkazů, které jsi vytvořil a které ho pravděpodobně vyvolají. Neodmítej odkazy jen proto, že je nějaký nástroj označí jako „toxické“. Odmítnutí dobrých odkazů může uškodit.
- **Obavy z negativního SEO:** náhodné spamové odkazy mířící na web jsou běžné a obvykle ignorované. Hlídej ruční opatření, místo abys reagoval na každý z nich.

## Transparentnost v doporučeních tohoto repozitáře

Když doporučení zahrnuje platbu webu, tvůrci nebo dodavateli, řekni to otevřeně a pojmenuj požadavek (atribut odkazu a označení pro publikum). Doporuč víc než jednu možnost a řekni, když má dodavatel obchodní vztah s tím, kdo ho doporučuje.
