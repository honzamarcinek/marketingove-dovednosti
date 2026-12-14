# Volatilita formátů — které formáty obsahu AI cituje (a jak rychle se to mění)

Volatilitu *zdrojů* citací (Reddit vymazaný přes noc, Gemini upřednostňující vlastní weby) pokrývá [agent-readiness.md](agent-readiness.md). Tato reference pokrývá druhou osu volatility: *formát* citací — které typy stránek AI vyhledávače načítají a citují — a důkazy ze srpna 2026, že silně zneužívané formáty jsou upozaďovány.

Přečti si to dřív, než kvůli viditelnosti v AI doporučíš srovnávací stránky, listicly nebo obsah typu „nejlepší X“. S ChatGPT 5.6 se rada podstatně změnila.

## Posun formátů v ChatGPT 5.6 (srpen 2026)

Data od Peec AI (sdílel Tomek Rudzki přes Lily Ray, srpen 2026), která porovnávají chování načítání v ChatGPT před a po uvedení verze 5.6:

**Fan-out dotazy** — modifikátory, jejichž podíl na vyhledáváních ChatGPT na pozadí klesl nejvíc:

- „vs“
- „comparison“
- „top“
- „best“
- „reviews“

Zároveň: prudký nárůst vyhledávání `site:` a modifikátorů jako **„official“**.

**Citace podle typu stránky** — podíl na všech citacích ChatGPT:

| Typ stránky | Před 5.6 | Po 5.6 | Změna |
|---|---:|---:|---:|
| Listicly („Top 10 X“, „8 nejlepších Y“) | 15,77 % | 7,80 % | **−50,5 %** |
| Srovnávací stránky („X vs Y“, alternativy) | 9,08 % | 6,17 % | **−32,1 %** |

Interpretace (od Lily Ray, a sedí k datům o fan-outech): jsou to přesně ty dva formáty, které firmy za posledních 18 měsíců škálovaly kvůli GEO, a ChatGPT upravil načítání, aby spam zmírnil. Nárůst `site:`/„official“ ukazuje stejným směrem — **k primárním zdrojům a vlastním doménám, pryč od agregačních formátů**.

## Co to mění (a co ne)

**NEZNAMENÁ to „přestaňte dělat srovnávací stránky“.** Srovnávací obsah a obsah typu best-of stále:

- Konvertuje lidské kupující (jeho původní úkol)
- Je citován v Google AI Overviews (které se řídí základním řazením, ne načítáním ChatGPT)
- Živí Gemini a Perplexity, kde se stejné upozadění neprojevilo
- Odpovídá na skutečné dotazy ze středu funnelu na vašem vlastním webu

**ZNAMENÁ to:**

1. **Přestaň ospravedlňovat masovou produkci listiclů/srovnání tím, že „vyhrává citace v AI“.** U ChatGPT — největší plochy AI odpovědí — ztratilo toto zdůvodnění v jediném vydání polovinu síly.
2. **Posun k „official“/primárním zdrojům nahrává vašim vlastním stránkám.** Produktové stránky, dokumentace, ceníky, původní výzkum — stránky, které můžete publikovat jen vy — rostou jako citovatelná třída. Umocňuje to zjištění u Gemini (weby vlastněné firmami ≈ 60 % citací).
3. **Strategie formátů je teď specifická pro platformu.** Než vybereš formáty, ověř, které vyhledávače jsou pro tvou kategorii důležité:

| Formát | ChatGPT (po 5.6) | Google AIO | Gemini | Perplexity |
|---|---|---|---|---|
| Listicly / best-of | Upozaděno | Závisí na řazení | OK | OK |
| Srovnávací / vs stránky | Upozaděno | Závisí na řazení | OK | OK |
| Původní výzkum + data | Silné | Silné | Silné | Silné |
| Produkt/dokumentace/ceník (vlastní, „official“) | **Roste** | Silné | **Dominantní** | Silné |
| Návody / průvodci | Stabilní | Silné | OK | Silné |

*(Výhrada k tabulce: upozadění bylo změřeno jen u ChatGPT. „OK“ u Gemini/Perplexity znamená, že tam žádné upozadění nebylo hlášeno — ne že byla změřena stabilita. Jakýkoli vyhledávač může přijít s vlastním posunem ve stylu 5.6.)*

4. **Každé číslo výše ber jako datovaný snímek.** Stejná doktrína jako u volatility zdrojů: jde o měření pohyblivého systému ze srpna 2026. Než vsadíš rozpočet, ověř to proti vlastnímu monitoringu citací.

## LinkedIn jako plocha citací

LinkedIn patří k nejcitovanějším doménám u profesních dotazů, ale mix jeho ploch se během roku 2026 posunul a liší se podle vyhledávače: ChatGPT přešel od článků Pulse k příspěvkům z feedu, Perplexity a Copilot stále citují články a firemní stránky a Gemini LinkedIn necituje skoro vůbec. První slova příspěvku se stále stávají jeho URL slugem, takže cílovou frázi dej na začátek.

Oprava: průvodce LinkedInu neříká, že články získávají ~60 % citací oproti ~40 % u příspěvků. Říká, že články, newslettery a příspěvky *dohromady* tvoří 60 %. Rozdělení od třetích stran řadí články celkově před příspěvky (zhruba 60–70 % vs. 25–35 %), ale u ChatGPT už ne.

Kompletní rozpad podle vyhledávače, přístup crawlerů, vlastní kontrola `noindex` a co dělá příspěvky citovatelnými: [linkedin-ai-citations.md](linkedin-ai-citations.md).

## Diagnostika svépomocí: vytáhni skutečné fan-out dotazy ChatGPT

K tomu, abys viděl, co ChatGPT ve tvé nice skutečně hledá, nepotřebuješ nástroj (postup veřejně kolující, srpen 2026):

1. Spusť v ChatGPT (s vyhledáváním) důležitý dotaz pro svou kategorii.
2. Otevři DevTools → záložku Network a obnov konverzaci (id v URL za `/c/`).
3. Najdi payload odpovědi s konverzací a vyhledej v něm `queries`.
4. Uvidíš doslovná vyhledávání na pozadí, na která se ChatGPT rozvětvil.

**Použij to na:** sestavení seznamu testovacích dotazů podle *skutečného* fan-out chování místo dohadů; ověření, zda fan-outy tvé kategorie stále používají modifikátory „best/vs“, nebo se posunuly ke vzorcům `site:`/„official“; nalezení dílčích témat, která tvůj obsah nepokrývá. U českých dotazů sleduj i to, zda se ChatGPT rozvětvuje česky, nebo anglicky — ovlivňuje to, které zdroje vůbec najde.

**Pak postupuj zpětně od domén.** Pokud fan-out spouští hledání `site:` na zdrojích třetích stran (Gartner, G2, Capterra) pro tvou kategorii, jsou tyto profily tvým prioritním seznamem, často před novými stránkami na vlastním webu. Viz [positioning-and-consensus.md](positioning-and-consensus.md).

**Nepoužívej to na:** automatické generování a hromadné publikování článku na každý fan-out dotaz. To je přesně ten vzorec obsahu ve velkém, který 5.6 upozadila (a který jmenuje zásada Googlu proti scaled content abuse). Diagnostika slouží k plánování pokrytí, ne ke spamu.

## Rigorózní měření: odpovědi AI jsou nedeterministické

Jedna odpověď ChatGPT je anekdota, ne měření — stejný prompt vrací při různých bězích různé zdroje. (Statistické rámování zpopularizoval AEO audit skill od Initial Commit, Josh Pigford, srpen 2026; praxe obstojí sama o sobě.)

Při auditu nebo monitoringu:

- **Sleduj prompty jako klíčová slova.** „Hledám nejlepší X“, „jaké je nejlepší X“ a „najdi mi nejlepší X“ obvykle vracejí stejné značky. Varianty formulace slouč do jednoho hlavního promptu na záměr a rozpočet utrať za opakované běhy.
- **Každý dotaz spusť 3–5krát na každé platformě**, pokaždé v čerstvé relaci.
- **Sleduj *míru* zmínek/citací** („citováno ve 3 z 5 běhů“), nikdy ano/ne z jednoho běhu.
- **U každého čísla uveď velikost vzorku** („míra zmínek 40 %, n=5“), aby budoucí ty věděl, jak moc mu věřit.
- **Porovnávej míry v čase, ne jednotlivé běhy.** Pokles ze 4/5 na 3/5 je šum; pokles ze 4/5 na 0/5 trvající celý měsíc je signál.
- Než začneš diagnostikovat, *proč* nejste citováni, rozděl příčiny tak, jak by to měl udělat audit: **technické** (nejde procházet/zpracovat — viz agent-readiness.md), **porozumění** (AI vás popisuje nepřesně nebo vágně), nebo **důvěra** (porozuměno, ale nevybráno — viz citations-vs-recommendations.md).

---

*Zdroje, všechny označené a datované: data Peec AI o citacích před/po 5.6 přes Tomka Rudzkiho a Lily Ray (srpen 2026); čísla z AEO průvodce LinkedInu přes Chrise Longa (září 2026, uvedeno platformou); postup extrakce fan-outů tak, jak veřejně koloval (srpen 2026); rámování rigorózního měření připsáno AEO audit skillu od Initial Commit (Josh Pigford, srpen 2026). Vše jsou snímky volatilního systému — ověř proti vlastnímu monitoringu.*
