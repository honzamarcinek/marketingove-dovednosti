# Citace vs. doporučení: žebříček viditelnosti v AI

Být citován AI vyhledávačem a být jím doporučen jsou **dva různé výsledky řízené dvěma různými systémy**. Citace znamená, že vaše stránka byla dost užitečná na to, aby z ní model čerpal informace. Doporučení znamená, že model zařadil vaši značku do užšího výběru kupujícího. Optimalizace na první automaticky nepřinese druhé — a u menších značek vede jejich zaměňování k obsahovým strategiím, které můžou aktivně pomáhat konkurenci.

Poznámka ke zdrojům: analýza a data v této referenci vycházejí ze studie Lily Ray (Amsive) z roku 2026 o B2B dotazech „best [category] software“, z behaviorálních studií Scrunch a SimilarWeb a z komentářů Johna-Henryho Schercka (Growth Plays). Taxonomie mixu citací a rozhodovací pravidla jsou převzaté (přeformulované a přestrukturované) ze skillu ai-citation-mix-strategist od Profound pod licencí MIT, uvedeno.

## Obsah

- [Žebříček viditelnosti](#žebříček-viditelnosti)
- [Riziko sebepropagačních listiclů](#riziko-sebepropagačních-listiclů)
- [Co získává doporučení](#co-získává-doporučení)
- [Čtení mixu citací před výběrem kanálů](#čtení-mixu-citací-před-výběrem-kanálů)
- [Jakou hodnotu má doporučení](#jakou-hodnotu-má-doporučení)
- [Jak to použít](#jak-to-použít)

---

## Žebříček viditelnosti

Viditelnost v AI je žebříček, ne binární stav. Každá příčka má jiná kritéria výběru a jiné měření:

| Příčka | Co znamená | Co ji řídí | Jak ji uvidět |
|---|---|---|---|
| **1. Načteno** | Model si váš obsah při sestavování odpovědi přečetl, ale necitoval ho | Procházitelnost, zpracovatelná struktura, relevance k dotazu | Většinou neviditelné; náznaky dávají logy botů |
| **2. Citováno** | Vaše stránka se v odpovědi objeví jako zdroj | Užitečnost obsahu: struktura, statistiky, srozumitelnost, aktuálnost | Nástroje pro sledování promptů, seznamy zdrojů v AI Overview |
| **3. Zmíněno** | Vaše značka je jmenována v textu odpovědi | Rozpoznání entity + jak o vás mluví web | Nástroje pro sledování promptů |
| **4. Doporučeno** | Váš produkt je v užším výběru, který kupující skutečně zvažuje | **Souhrnný konsenzus na webu** — recenze, fóra, analytici, tisk, video — do velké míry nezávislý na vašem vlastním obsahu | Sledování promptů + rámování kolem zmínky |

Příčky 1–3 jsou legitimní signály, že váš obsah funguje, a většina nástrojů pro sledování promptů je reportuje. Ale příčka 4 je tam, kde se mění nákupní chování, a získává se jinak: **citace je o tom, zda je váš obsah užitečný ke konzultaci; doporučení je většinou odrazem toho, co o vás říká širší web** — ať už jste k tématu publikovali průvodce, nebo ne.

Existuje i stínová příčka: **doporučeno proti**. U podrobných promptů plných požadavků modely čím dál častěji jmenují produkty, kterým by se kupující pro svůj use case měl *vyhnout*, i se zdroji. Nevýhodou slabého konsenzu třetích stran už není jen absence v užším výběru — může to být explicitní vyřazení. Součástí práce je proto monitorovat *rámování* kolem vašich zmínek (příznivé / neutrální / s výhradou / negativní), ne je jen počítat.

**Oprava slabiny, kterou modely opakují.** Řeš ji veřejně, konkrétně a ústy skutečného člověka. Klienta jednoho praktika modely „rozsekávaly“ kvůli době implementace; během 1,5–2 let změnily příspěvky zakladatele o procesu, návody s reálnými harmonogramy a konkrétní „4–8 týdnů“ na stránce o implementaci to, jak ho modely popisují (anekdota, Harpreet Singh v podcastu Edwarda Sturma, září 2026). Víc v [positioning-and-consensus.md](positioning-and-consensus.md).

---

## Riziko sebepropagačních listiclů

Běžná taktika — publikovat průvodce „nejlepší software pro [kategorii]“, zařadit se na 1. místo a nechat ho formovat organické vyhledávání i odpovědi AI — má teď návratnost závislou na fázi firmy.

**Data:** Lily Ray (Amsive) analyzovala 100 B2B dotazů „best [category] software“ ve třech termínech na jaře 2026. Napříč datasetem získaly sebepropagační listicly 323 citací v AI Overviews — a ve 224 z nich (**69 % citací**) odpověď publikující značku z doporučení vynechala a poslala kupující místo toho ke konkurentům.

**Mechanismus:** model bere vašeho průvodce jako zdroj o *kategorii*. Ochotně z něj vytáhne jména konkurentů, srovnání a hodnoticí kritéria, která jste sestavili — a doporučení pak udělá podle konsenzu napříč webem, kde dominují zavedení hráči. Pro nově vznikající značku může sebepropagační průvodce nákupem fungovat jako **hlas pro vaše konkurenty**: udělali jste výzkum, který modelu pomáhá je popsat.

**Rozdělení podle fáze:**

- **Zavedení lídři kategorie** získají oba výsledky. Jejich průvodci získávají citace *a* jejich značky jsou doporučovány — protože je už validují analytici, recenzní weby a diskuse na fórech. Pro lídry je definitivní průvodce nákupem velmi výhodný: formuje, jak je popisována celá kategorie (včetně konkurentů).
- **Nově vznikající značky** můžou získat citaci, a dokonce ovlivnit rámování kategorie, ale doporučení minou. Není to zbytečný výsledek — ovlivnit, jak LLM definuje kategorii a její hodnoticí kritéria, je skutečná práce na positioningu — ale není to umístění v užším výběru, které taktika slibuje.

**Co to mění (a co ne):** opravdu užiteční průvodci nákupem patří do B2B obsahové strategie v jakékoli fázi. Mění se očekávání a rozdělení investic. Pokud ještě nejste konsenzuální volbou, přesuň úsilí k signálům mimo web, které doporučení skutečně řídí (níže), místo publikování záplavy listiclů, kde se řadíte sami.

**Třetí možnost mezi „zařadit se na 1. místo“ a „průvodce vůbec nepsat“:** jako prvního jmenuj lídra kategorie, upřímně řekni, co dělá dobře, a pak ukaž konkrétní případy, kde váš produkt jde dál (vzorec z praxe, září 2026). Působí to jako férový zdroj, a právě podle toho teď modely začínají filtrovat.

---

## Co získává doporučení

Doporučení je signál konsenzu. Vstupy, které modely váží, žijí většinou mimo váš web:

| Kanál | Proč posouvá doporučení | Související skill |
|---|---|---|
| **Recenzní platformy** (G2, Capterra, TrustRadius, obchody s aplikacemi; v ČR u e-shopů Heureka a Zboží.cz) | Validace třetí stranou, kterou modely berou jako důkaz legitimity | customer-research (smyčky získávání recenzí) |
| **Pokrytí analytiky** (Gartner, Forrester, oborové zprávy) | Vysoce autoritativní rámování kategorie; modely opakují užší výběry analytiků | public-relations |
| **Komunity a fóra** (Reddit, HN, Slack/Discord, specializovaná fóra) | Nevyžádané diskuse praktiků se hodně načítají a těžko se falšují | community-marketing |
| **Získaná média a PR** | Nezávislé zdroje, které opakují váš positioning mimo váš web | public-relations |
| **Video a podcasty** | Čím dál víc se načítají; přepisy nesou asociace značky a kategorie | video, social |

Test, který použít před investicí do dalšího průvodce, kde se řadíte sami: *kdyby model ignoroval všechno na naší doméně, zařadil by nás zbytek webu přesto do užšího výběru?* Pokud ne, tahle mezera je priorita. Debata o AEO často končí u „jsme v odpovědi?“ — lepší otázka je „jsme dost důvěryhodní, aby nás doporučili?“

Povzbudivá druhá strana: doporučení od AI se zmanipuluje hůř, než se kdy dalo zmanipulovat první místo ve vyhledávání. Trvalá strategie je v každé fázi stejná — buďte nejlepší volbou pro jasně vymezenou skupinu kupujících a dejte jim důvody o vás mluvit veřejně, kde to modely najdou.

---

## Čtení mixu citací před výběrem kanálů

„Dělejte víc PR“ a „postujte na Reddit“ jsou dohady, dokud nevíte, které zdroje vyhledávače pro vaše prompty skutečně citují. Mix se výrazně liší podle vyhledávače a oboru. Analýza 11,84 miliardy citací napříč osmi modely a 29 obory od Profound zjistila, že celkově asi 57 % připadlo na weby provozované firmami, u ChatGPT 47 % a u Gemini 69 %; ve 24 z 29 oborů získal medián zákazníka Profound víc citací z webů značek než ze získaných nebo sociálních zdrojů (Profound, červenec 2026). Profound prodává sledování viditelnosti v AI, takže to ber jako výzkum dodavatele. Citované domény, které můžeš klasifikovat stejně, reportují i Ahrefs Brand Radar, Semrush, Peec AI a Otterly.

**Klasifikuj každý citovaný zdroj** napříč stabilním vzorkem promptů, rozděleně podle vyhledávače a clusteru promptů:

| Třída | Příklady | Souhrn |
|---|---|---|
| Váš vlastní web | Produkt, dokumentace, ceník, blog | Vlastní |
| Web konkurenta nebo příbuzné firmy | Srovnávací stránka rivala, dokumentace partnera | Vlastní (cizí) |
| Získaný redakční obsah | Oborový tisk, nezávislé recenze, newslettery | Získané |
| Institucionální nebo primární autorita | Normalizační orgány, státní správa, univerzity, analytické firmy | Získané |
| Tiskové agentury | Distribuce tiskových zpráv | Získané |
| Sociální a uživatelský obsah | Reddit, YouTube, LinkedIn, fóra | Komunita |
| Marketplace, katalog nebo recenzní platforma | G2, Capterra, obchody s aplikacemi, Amazon | Komunita |
| Jiné nebo neznámé | Cokoli, co zatím neumíš zařadit | Nezařazené |

Diagnostikuj podle podrobných tříd; vedení reportuj tři souhrny. Odděl zdroje, které citují *vás*, od zdrojů, které jen formují okolní odpověď.

**Pak se řiď mixem:**

- **Vyhledávače už citují firemní weby a tomu vašemu chybějí fakta:** nejdřív posil vlastní obsah. Konkrétní, aktuální fakta uveď na stránce, která je má vlastnit.
- **Dominují redakční nebo institucionální zdroje:** usiluj o získané pokrytí a zařazení u analytiků. Skill **link-building** promění citované stránky v seznam kontaktů.
- **Komunity přispívají podstatně:** zapoj se tam, kde to jde poctivě a pod vlastním jménem. Komunity, které vyhledávače necitují, vynech.
- **Citovány jsou stránky konkurentů:** čti je kvůli faktům a rámování, které vám chybí. Nekopíruj je.
- **Vyhledávače se neshodují:** plánuj pro každý vyhledávač zvlášť. Smíšený průměr může skrýt opačné chování.

Měř znovu na stejné kohortě promptů v čase; mixy se mění s aktualizacemi načítání (viz sekce o volatilitě v [agent-readiness.md](agent-readiness.md)).

---

## Jakou hodnotu má doporučení

Dvě behaviorální studie vyčíslily rozdíl mezi příčkami:

- **Scrunch** (opt-in panel propojující konverzace s AI s následným chováním na webu, ve srovnání s vlastní baseline každého uživatele — observační, ne kontrolovaný experiment): skutečné doporučení („skvělou volbou je X“) bylo spojeno s tím, že lidé značku vyhledávali, navštěvovali a hodnotili **zhruba dvakrát častěji** než při letmé zmínce. U uživatelů bez nedávno pozorovaného kontaktu se značkou následovalo po doporučení do týdne **+182 % brandových vyhledávání, +117 % návštěv webu a +185 % zobrazení produktů**.
- **SimilarWeb** (tisíce skutečných cest uživatelů, sedm dní po odpovědi): když ChatGPT doporučil značku, získala v následujícím týdnu **zhruba 2,5× víc nových návštěvníků** než konkurenti, kteří na seznamu nebyli.

**Slepá skvrna atribuce:** v datech SimilarWeb dorazilo jen asi **9 %** návštěv po doporučení jako viditelná doporučená návštěvnost z AI; největší podíl přišel přes brandové vyhledávání a zbytek tvořily přímé a jiné kanály — nerozlišitelné od běžných organických návštěvníků. Doporučení od AI už posílají skutečné, zapojené kupující, ale standardní atribuce dotek AI podhodnocuje.

**Trojice měření** (žádný signál není úplný; dohromady dávají spolehlivý obraz):

1. **Sledování promptů v AI** — zda a jak jste zmiňováni/doporučováni v odpovědích LLM, i když nikdy nedojde k prokliku (nástroje v sekci Monitoring v SKILL.md). Sleduj rámování kolem zmínek — doporučeno, neutrální, s výhradou, nebo doporučeno proti — ne jen počet.
2. **Atribuce uváděná zákazníky** — pole „jak jste se o nás dozvěděli?“ zachytí kupující, jejichž cesta začala v AI chatu, ale dorazili přes brandové vyhledávání nebo přímo. Přidej možnost AI s doplňující otázkou „Co jste napsali?“, takže vám kupující sami dají skutečné prompty ke sledování. UTM z doporučení ChatGPT podhodnocují a tržby z AI Overview nejdou v analytice oddělit od organických, takže toto pole je často nejjasnějším signálem, který máte.
3. **Nahrávky obchodních hovorů** — vlastní slova kupujících často prozradí, že užší výběr zformovala konverzace s AI dávno před vyplněním jakéhokoli formuláře.

Jako proxy sleduj také **objem brandového vyhledávání**: trvalé nárůsty bez odpovídající kampaně jsou čím dál častěji vlivem AI, který se ukazuje pod jiným jménem.

---

## Jak to použít

- **Audit zavedené značky:** průvodci nákupem a srovnávací obsah mají velkou páku — publikujte definitivní verzi a formujte hodnoticí kritéria kategorie.
- **Audit nově vznikající značky:** publikujte opravdu užitečné průvodce, které vaše ICP potřebuje, ale nastavte očekávání (citace a rámování, ne doporučení v krátkém horizontu) a přesuňte investice k recenzím, komunitám, analytikům a získaným médiím.
- **Reporting:** reportuj žebříček, ne jedno číslo „viditelnosti v AI“ — načteno/citováno/zmíněno/doporučeno plus rámování zmínek. Rostoucí počet citací při stagnující míře doporučení je konkrétní, diagnostikovatelná mezera: web zatím váš obsah nepotvrzuje.
- **Kontrola rizika:** u dotazů plných požadavků ve vaší kategorii ověř, zda vás modely nedoporučují *proti*, a když ano, dohledej zdroje, které citují.
