# Příprava hosta do podcastu

Připrav brief dřív, než uživatel vystoupí v podcastu jako host. Cíl: přijít s vědomím, co pořad aktuálně řeší, jak se vyvíjel, kdo jsou moderátoři a které z příběhů uživatele zapadají do toho, co pořad zajímá *právě teď*.

**Proč stojí příprava za skutečné úsilí:** hostování v podcastech není jen dosah k publiku. Epizody se přepisují, poznámky k epizodám se zveřejňují a obojí procházejí a citují AI asistenti — když se někdo zeptá ChatGPT na tvou kategorii, příběhy, které jsi v podcastu vyprávěl před dvěma lety, jsou součástí toho, z čeho čerpá. Dobré vystoupení je earned media, které se v AI odpovědích kumuluje roky (viz skill `ai-seo`). Příběhy, které vyprávíš — a konkrétní čísla v nich — se stanou citovatelným záznamem o tvé značce. Podle toho se připrav.

## Kontext, který načíst nejdřív

Přečti `.agents/product-marketing.md` (nebo `.claude/product-marketing.md`) kvůli firmě, positioningu a ICP. Tento soubor obvykle neobsahuje *zásobu příběhů* hosta, takže si posbírej také — najednou, ne po kapkách:

1. Co jsi postavil předtím, na co se v rozhovorech přichází?
2. Jaké 2–3 příběhy umíš dobře vyprávět, se skutečnými čísly?
3. Jaký máš názor, se kterým většina lidí v tvém oboru nesouhlasí?

Nabídni, že odpovědi uložíš do kontextového dokumentu product-marketing, aby se budoucí běhy bez rozhovoru obešly.

Z jeho zprávy zjisti (ptej se jen na to, co chybí a na čem záleží): název nebo URL podcastu, zda už v něm vystupoval (získej odkaz na předchozí epizodu — ukotví analýzu vývoje i návaznosti) a přibližně kdy se nahrává.

## Postup průzkumu

Procházej zdroje v tomto pořadí; každý je záložní variantou toho předchozího:

1. **Nejdřív RSS feed.** Nejbohatší zdroj: úplné popisy epizod, kapitoly, odkazy na hosty, data. Odkaz na feed najdeš na webu podcastu (Buzzsprout, Transistor atd. ho zveřejňují všechny). Stahování velkých feedů se může oříznout — ověř, že se nejstarší epizody, které potřebuješ, opravdu načetly.
2. **Seznam epizod na webu podcastu** pro vše, co feed vynechal. Tyto stránky často načítají starší epizody JavaScriptem; pokud stránkování nic nevrací, poznamenej si mezeru a pokračuj, místo abys pálil čas.
3. **Stránka pořadu v Apple Podcasts** — spolehlivě zobrazí posledních ~8 epizod s úplnými popisy.
4. **Webové vyhledávání** zbloudilých epizod, moderátorů a pověsti pořadu.

Nestahuj stránku každé epizody. Popisy plus seznamy kapitol téměř vždy stačí; celý přepis stahuj, jen když je konkrétní epizoda klíčová (např. debata, ke které by host měl mít postoj). Zkontroluj, zda feed obsahuje odkazy na zveřejněné přepisy.

## Co vytáhnout

- **Nitky z posledních epizod** (posledních ~3 měsíce nebo 6–8 epizod): shrnutí témat po epizodách, pak *opakující se nitky* — otázky, ke kterým se moderátoři stále vracejí. Nitky jsou důležitější než jednotlivé epizody; předpovídají otázky, které host dostane.
- **Vývoj pořadu** (od posledního vystoupení hosta, nebo ~12–18 měsíců, pokud jde poprvé): identifikuj fáze a bod zlomu, kdy se zaměření pořadu posunulo. Poznamenej si, zda pořad zve hosty opakovaně (naznačuje, jak zapadne návrat) a zda moderátoři spustili vedlejší projekty.
- **Profily moderátorů.** Zdroje: stránky O pořadu, osobní weby moderátorů, LinkedIn a — často nejlepší zdroj — epizody, kde moderátoři hostují v *jiných* pořadech a představují se. Zachyť hlavní zaměstnání, zázemí, co sami budují (vytěž shrnutí sólových epizod) a profily na sociálních sítích. Pokud má moderátor stejné křestní jméno jako host, označ to a v celém briefu piš jednoznačně.
- **Shrnutí předchozího vystoupení** (pokud se host vrací): o čem se skutečně mluvilo, s přibližnými časy, a kolik prostoru dostala hostova současná firma. Tím se připraví vyprávění „co se od té doby změnilo“.

## Brief

Napiš markdown soubor a krátkou verzi předlož v chatu. Struktura:

1. **Celkový obraz** — jaký typ pořadu to teď je a jednoodstavcové doporučení, jak se má host pozicovat
2. **Vývoj pořadu** — fáze od posledního vystoupení hosta (nebo od začátku pořadu)
3. **Poslední epizody podrobně** — poznámky po epizodách, pak opakující se nitky
4. **Úhly pro hosta** — jeho příběhy výslovně namapované na nitky pořadu, návaznosti na předchozí vystoupení a 2–3 položky „do kapsy“: konkrétní příběhy s čísly připravené k použití
5. **Moderátoři** — profily plus háčky pro navázání vztahu (kde se svět každého moderátora překrývá s hostovým)
6. **Mezery** — cokoli, co nešlo dohledat, a nabídka to doplnit

Drž to stručné — dokument, který si před nahráváním proletí, ne report.

**Hledání úhlů:** namapuj zásobu příběhů na opakující se nitky pořadu. Tvar, který hledáš: nitka o „datových příkopech“ se mapuje na hostův vlastní dataset jako živou případovou studii; debata „AI nahrazuje specializované nástroje“ se mapuje na příběh o obhajitelnosti z historie jeho produktu. Jeden dobře zvolený názor proti proudu nejvíc vynikne v pořadech, které dospěly ke konsenzu.

**Úhel viditelnosti v AI:** protože se přepis stane záznamem, nauč hosta říkat důležité věci ve formě, kterou jde přebrat — název firmy hned vedle kategorie („stavíme X, Y pro Z“) a čísla vyslovená nahlas, ne jen naznačená gestem. Stejná logika jako textová vrstva YouTube ve skillu `ai-seo`.

> **V ČR:** pokud host mluví v českém podcastu, platí totéž pro češtinu — název firmy a kategorii vyslov jasně a celými větami; české přepisy a poznámky k epizodám jsou pro AI asistenty jedním z mála zdrojů v češtině o tvém oboru.

## Navazující kroky k nabídnutí (nespouštěj automaticky)

Přepis předchozí epizody hosta pro rozbor slovo od slova, stažení úplného přepisu jedné klíčové nedávné epizody nebo příprava pravděpodobných otázek a odpovědí.

---

*Zhuštěno a adaptováno z [ai-visibility-skills](https://github.com/Knowatoa/ai-visibility-skills) od Knowatoa (MIT), převzato s uvedením autora.*
