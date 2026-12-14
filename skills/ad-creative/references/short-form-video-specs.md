# Krátké vertikální video — produkční specifikace a formáty tvůrců

Řemeslná vrstva platforem pod každým videem 9:16 pro TikTok, Reels nebo Shorts — omezení, která rozhodují, jestli dobrý nápad přežije střet s feedem — plus knihovna formátů od tvůrců/UGC a zakladatelů rozdělená podle úrovní, které konzistentně fungují pro růst i placenou reklamu.

Část 1 (specifikace) platí pro **každé** vertikální video, které tento skill vytvoří — odhalení v iMessage v [imessage-video-ads.md](imessage-video-ads.md), motion reklamy v [motion-video-ads.md](motion-video-ads.md) i formáty tvůrců níže. Část 2 je knihovna formátů.

---

## Část 1 — Specifikace vertikálního videa

### Plátno
- **1080×1920 (9:16), 30 fps, MP4.** Záběry v jakémkoli rozlišení/orientaci se oříznou na střed, aby vyplnily plochu (`object-fit: cover`) — smíšená zdrojová rozlišení nevadí.

### Bezpečné zóny (nejčastěji přehlížené omezení)
UI platformy zakrývá okraje záběru — lišta akcí, popisek, tlačítko hudby i řádek s účtem leží *nad* tvým videem. Text nebo klíčové vizuály v těchto pásech budou zakryté. Všechno drž uvnitř **bezpečného pásu napříč platformami** — nejhoršího případu okrajů TikToku a IG Reels na plátně 1080×1920:

| Okraj | Nech volné | Proč |
|---|---|---|
| **Nahoře** | 220 px | Záložky TikToku + řádek účtu na IG |
| **Dole** | 500 px | Popisek / hudba / CTA (obě platformy) |
| **Vlevo** | 180 px | Symetrie s pravou stranou |
| **Vpravo** | 180 px | Lišta akcí (lajk/komentář/sdílení/hudba) |

**Výsledek: vycentrovaný textový pás 720×1200, od y=220 do y=1420.** Všechny titulky a nosné vizuály komponuj uvnitř něj. Před velkým nasazením si udělej náhled s overlayem bezpečné zóny. (Tato čísla se s aktualizacemi aplikací posouvají — občas je znovu ověř; jsou to dobře podložené nejhorší hodnoty, ne věčný zákon.)

### Styl titulků (klasický TikTok)
Bílá výplň, černý obrys, **bez podkladového „pilulkového“ pozadí** — nativní vzhled, který působí organicky, ne jako reklama:

```css
color: #fff;
font-family: "TikTok Sans", sans-serif;  /* nebo podobné variabilní bezpatkové písmo; vlož ho, nepředpokládej, že je nainstalované */
font-weight: 700;
paint-order: stroke fill;                  /* obrys za výplní — glyfy zůstanou ostré */
-webkit-text-stroke: 8px #000;
text-shadow: 0 2px 10px rgba(0, 0, 0, 0.35);
```

- **Titulky jsou statické** — žádné přechody při objevení/zmizení. Titulek je plně viditelný od prvního snímku svého okna a jeho okno přesně odpovídá jeho video segmentu (stejný začátek, stejný konec). Animované titulky působí jako „udělala to značka“.
- **Automatická velikost podle pásu.** Začni na ~58 px a zmenšuj po ~2 px, dokud se text nevejde do bezpečného pásu (rámeček ~1150 px na výšku), minimum ~26 px. Nikdy nepřetékej z pásu, nikdy neořezávej uprostřed glyfu. Dlouhé hooky ve stylu stěny textu jsou *podporovaný* vstup, ne chyba — jen se zmenší. Přeměř po skutečném načtení písma (`document.fonts.ready`), aby velikost počítala se skutečným fontem, ne s náhradním. Ověř, že vložené písmo obsahuje české znaky (ě, š, č, ř, ž, ů) — jinak se diakritika vykreslí náhradním fontem.

### Výchozí nastavení zvuku (a rozhodnutí organické vs. vložené)
- **Zvuk klipů ve výchozím stavu ztlum; zvuk ať nese jedna hudební stopa.** Zvuk jednotlivých klipů je volitelný (např. hlas tvůrce nech naplno, B-roll ztlum).
- **Hudbu stáhni fadeoutem během posledních ~0,8 s** — tvrdý střih do ticha působí jako chyba.
- **Organické rozhodnutí:** u organických TikToků/Reels často publikuj **bez vložené hudby** a trendy zvuk připoj *v aplikaci* — algoritmus platformy odměňuje nativní/trendy zvuk a zvuk z aplikace mohou ostatní objevit a použít. **Hudbu vlož napevno** u placených reklam a všude, kde nativní zvuk připojit nejde (některé crossposty, některé platformy). Toto jediné rozhodnutí výrazně ovlivňuje organický dosah. Pozor: knihovna hudby v aplikaci často není licencovaná pro komerční/firemní použití — u firemních účtů a reklam používej komerční knihovnu.

### Determinismus (pokud generuješ programově)
Rendery musí být reprodukovatelné: žádné hodiny (`Date.now()`), žádné `Math.random()`, žádné síťové požadavky při renderu. Stejné vstupy → pokaždé stejné MP4. (Platí, ať používáš Remotion, HyperFrames, nebo pipeline ve ffmpeg — volbu frameworku popisuje skill `video`.)

---

## Část 2 — Knihovna formátů tvůrců

Krátké formáty řízené UGC a tvůrci, které spolehlivě fungují pro růst i placenou reklamu. Každý je *struktura*, ne scénář — nakrm ho vlastními záběry a hookem. Všechny se řídí částí 1.

**Úrovně** hodnotí formát na jedné ose: dokáže *škálovat studenou reklamu do zcela nového publika* (formát „unicorn scaling“), nebo jen *konvertuje lidi, kteří už jsou ve střední/spodní části funnelu* (formát „podpůrného herce“)? **S** = vzácné formáty, které škálují do studeného publika a zároveň unesou hodně vzdělávání. **A** = dobře škáluje. **B** = solidní podpůrný herec za správných podmínek. **C** = situační nebo provozně složité (práva, konkrétní talent nebo lepší zinscenovat než natočit). Stav *portfolio* napříč úrovněmi — nečekej, že bude škálovat každý formát. Doručování Mety založené na personách je důvodem, proč formáty s tváří tvůrce (Yapper, Vyšetřování, Autorita, VSL) stojí tak vysoko: personu zasáhnou nativně přes tvůrce, které ta persona už sleduje. Kompletní taxonomii 51 formátů a zařazení každého z nich najdeš v [meta-creative-formats.md](meta-creative-formats.md) (doprovodná reference) a logiku úrovní/portfolia v [ads/references/meta-decision-system.md](../../ads/references/meta-decision-system.md).

### Formát 1 — Reakce + demo (tvrdý střih) · A
**Tvar:** klip s reakcí tvůrce a hookovým titulkem → **tvrdý střih** na záznam obrazovky s demem aplikace/produktu. Celkem ~9–12 s.

```
[ reakce · ~3 s · hookový titulek ] → [ demo · celá délka · volitelný titulek s pointou ]
```

- **Kdy:** máš (nebo můžeš získat) reakci tvůrce, která působí opravdově, a ostré demo. Tahoun mezi UGC formáty pro aplikace/nástroje.
- **Hookový titulek** jede přes segment s reakcí a dělá veškerý prodej — on je reklama. Napiš ho jako vnitřní monolog reakce („už jsem to chtěla dát a tahle appka mi to rozmluvila“), ne jako tvrzení o produktu.
- **Tvrdý střih je mechanika** — žádný přechod. Reakce si vyslouží pozornost, střih doručí pointu. Volitelný druhý titulek na demu dopoví výsledek („12/12 chutí ustáno“).
- Zdroje: skutečné UGC reakce jsou úzkým hrdlem vstupů; formát je jen tak dobrý, jak autentická je reakce.

### Formát 2 — Split-screen tutoriál „bez kecání“ · B
**Tvar:** tichý, rychlý tutoriál. Úvod přes celou plochu → **rozdělení 50/50** (psaní/akce na jedné polovině, živý výsledek na druhé), titulky kroků ve spoji. Slib „…ale bez kecání“ = čistá hodnota, žádné mluvení.

```
[ úvod · celá plocha · hook ] → [ rozdělení: vstup | výstup · seřazené titulky kroků ve spoji ]
```

- **Kdy:** návod, kde *ukázat* poráží *vyprávět* — průchody nastavením, ukázky promptů, tutoriály nástrojů. Ticho je prodejní argument (lidé koukají bez zvuku; „bez kecání“ vyfiltruje vysoký záměr).
- **Kroky nesou titulky** — seřazené, statické, jeden na takt, umístěné ve spoji rozdělení, aby obě poloviny zůstaly vidět. Automatická velikost podle části 1.
- Žádný voiceover; jen hudba (viz poznámka o organickém zvuku). Drž svižné tempo — hluchá místa zabíjejí retenci.

### Formát 3 — Reakce na greenscreenu · A
**Tvar:** přes celou plochu běží jedno video; tvůrce je **vyříznutý z pozadí** (greenscreen/segmentace) a vložený navrch — reaguje na podkladový obsah nebo ho komentuje. Volitelně začni uprostřed a pak tvůrce zmenši/přetáhni do rohu, aby převzalo vládu podkladové video.

```
[ video přes celou plochu (např. záznam obrazovky / cizí příspěvek) + overlay vyříznutého tvůrce · volitelný text hooku ]
```

- **Kdy:** reakce na příspěvek konkurenta, trend, záznam obrazovky nebo vlastní produkt — TikTokově nativní formát „hele, na tohle musím zareagovat“. Působí jako komentář, který algoritmus i publikum berou jako organický.
- **Obě zvukové stopy mohou běžet současně** (podkladové video + tvůrce), na rozdíl od pravidla ztlumit ve výchozím stavu — hlas reakce je tady pointa.
- Podpisovým momentem je přesun do rohu (tvůrce začne velký, aby se etabloval, pak se zmenší a nechá obsah dýchat).

### Formát 4 — Yapper · A
**Tvar:** jeden tvůrce mluví přímo do kamery a vypráví osobní příběh, který dopadne na tvůj produkt. Bez nutnosti střihů — příběh *je* reklama. ~20–60 s.

```
[ tvůrce mluví do kamery · nejdřív hooková replika · osobní příběh → produkt jako rozuzlení ]
```

- **Kdy:** máš *správného* tvůrce (člověka, který působí o úroveň výš než divák, nadšeně a konkrétně) a příběh *napsaný scénářem* se skutečným narativním obloukem. Těžko se trefuje — potřebuje, aby fungoval tvůrce + scénář + prostředí — ale když sedne, škáluje do studeného publika.
- **Mechanika:** začni silným názorem nebo příběhovým hookem („tuhle appku jsem málem třikrát zrušil“), ne tvrzením o produktu. Struktura hook → příběh → produkt vstupuje jako zlom, nikdy jako výčet funkcí. Titulky zapnuté (styl z části 1); low-fi prostředí (auto, procházka, jedno místo) působí nativně. Plochá energie ho zabije — formát nese podání.
- Úzkým hrdlem je casting: formát mnohem častěji selže na špatném tvůrci než na špatném scénáři.

### Formát 5 — Amatérské vyšetřování · A
**Tvar:** tvůrce „vyšetřuje“ tvůj produkt, obor nebo otázku za diváka — navštěvuje místa, srovnává možnosti, testuje tvrzení. Motorem retence je oblouk objevování.

```
[ tvůrce nastaví otázku · jde a vyšetřuje (skutečné záběry) · dojde k tvému produktu jako ke zjištění ]
```

- **Kdy:** tvůj produkt vyhrává ve srovnání nebo obstojí při zkoumání — vyšetřování si doporučení vyslouží, místo aby ho tvrdilo. Škáluje do studeného publika, protože působí jako obsah, ne reklama.
- **Mechanika:** nastav skutečnou otázku („vyplatí se vůbec prodloužené záruky od dealera?“), nech tvůrce odvést práci před kamerou a nech produkt vyplout jako *závěr, ke kterému vyšetřování dospělo* — ne jako sponzorský slot. Důvěryhodnost dávají záběry ze skutečného světa (místa, srovnání). U placené spolupráce musí být reklama stále zřetelně označená (#spolupráce/#reklama).

### Formát 6 — David a Goliáš · A
**Tvar:** postav značku do role outsidera (David) proti velkému oboru, zavedenému hráči nebo nefunkčnímu status quo (Goliáš). Vyprávění, při kterém ti lidé fandí.

```
[ pojmenuj Goliáše (padoucha / nefunkční normu) · boj značky proti němu · proč vyhráváš / v čem jsi jiný ]
```

- **Kdy:** máš skutečného protivníka — nafouklého zavedeného hráče, oborovou praxi, která lidi okrádá, výchozí stav kategorie, který je horší než tvůj. Příběh způsobí, že divák *chce*, abys vyhrál.
- **Mechanika:** udělej Goliáše konkrétním a sázky emocionálními; pohání to příběh vzniku značky („postavili jsme to, protože X nefungovalo“). Přirozeně se páruje s podáním zakladatelem. Nevyráběj padoucha, který není skutečný — formát stojí a padá se skutečným protivníkem. Při jmenování konkrétního konkurenta dodrž pravidla srovnávací reklamy.

### Formát 7 — Autorita · A
**Tvar:** expert s kvalifikací — lékař, dermatolog, inženýr, praktik — produkt představí nebo doporučí na základě své odbornosti.

```
[ expert před kamerou (kvalifikace jasná) · problém v jeho oboru · proč je tento produkt správná odpověď ]
```

- **Kdy:** hyperkonkurenční obory, kde rozhoduje důvěra (doplňky stravy, péče o pleť, zdraví, cokoli regulovaného), kde kvalifikace přesvědčí tam, kde UGC nestačí. Přidává validaci a kreativní rozmanitost nad rámec UGC od tvůrců.
- **Mechanika:** expert musí být skutečný a tvrzení pravdivá a doložená — tento formát má nejblíže k regulatornímu riziku. Zdravotní/lékařská/finanční tvrzení pošli přes právní posouzení; nikdy si nevymýšlej kvalifikaci a nevkládej expertovi slova do úst. Striktně se řídí pravidly ukotvených vstupů ve skillu. V ČR/EU navíc platí omezení reklamy na léčivé přípravky a schválená zdravotní tvrzení u doplňků stravy.

### Formát 8 — VSL (video sales letter) · S
**Tvar:** dlouhé (60 s až několik minut) video s přímou odezvou, které vzdělává dřív, než prodává — problém → mechanismus → důkaz → nabídka.

```
[ hook + problém · proč se to děje (mechanismus) · řešení + důkaz · nabídka + CTA ]
```

- **Kdy:** prodej vyžaduje *vzdělávání předem* — zdraví, wellness, fitness, finance, cokoli, kde kupující musí pochopit mechanismus, než konvertuje. Jeden z mála formátů, který škáluje do studeného publika a zároveň unese hodně výuky, proto úroveň S.
- **Mechanika:** řemeslo je ve scénáři — úderný hook s problémem, uvěřitelný mechanismus, nahromaděné důkazy a jasná nabídka. Retence se staví takt po taktu (otevřené smyčky, zlomy uprostřed scénáře, které přidají nový fakt). Titulky po celou dobu; funguje skutečný člověk i voiceover přes B-roll. Je to především disciplína psaní — investuj do scénáře.

### Formát 9 — Komentář na green screenu · A
**Tvar:** tvůrce mluví *přes* obraz přes celou plochu — screenshoty, produktové záběry, grafy, stránku konkurenta — a spojuje vzdělávací pohled s vizuálem, na který odkazuje. (Liší se od reakce ve formátu 3: tohle je *výukový* overlay, ne reakce na příspěvek.)

```
[ vyříznutý tvůrce + referenční obraz přes celou plochu za ním · vzdělávací komentář navázaný na to, co je na obrazovce ]
```

- **Kdy:** móda a cokoli se vzdělávacím úhlem, kde *ukazovat věc během vysvětlování* poráží samotné mluvení. Působí jako komentář/výuka, kterou doručování bere jako organickou.
- **Mechanika:** obraz v pozadí měň tak, aby odpovídal každému taktu komentáře (vizuál má vždy ilustrovat aktuální bod). Nese to hlas tvůrce; drž obsah opravdu užitečný, ne skrytý pitch.

### Formát 10 — Konverzace · B
**Tvar:** dva lidé ve skutečné výměně — rozhovor, dialog, pinkání — kde produkt přirozeně vyplyne z konverzace.

```
[ dva lidé mluví · skutečná výměna otázka/odpověď · produkt vstupuje jako součást dialogu ]
```

- **Kdy:** dokážeš zinscenovat dynamiku dvou lidí, která působí opravdově, a produkt zapadá do přirozeného momentu konverzace. Solidní podpůrný herec; víc konvertuje, než škáluje do studeného publika.
- **Mechanika:** těžké na provedení — chemie a přirozenost jsou všechno; dialog, který zní jako scénář, ho zabije. Nejlepší, když výměna otevře skutečnou námitku a vyřeší ji v plynutí rozhovoru.

### Formát 11 — Duet / reakce · C (potřebná práva)
**Tvar:** reaguj na video jiného tvůrce, udělej s ním duet nebo stitch — tvůj komentář vedle jeho klipu nebo po něm.

```
[ klip původního tvůrce · tvoje reakce / duet / stitch, která na něj odpovídá ]
```

- **Kdy:** existuje konkrétní příspěvek, na který stojí za to odpovědět, a zasáhne nové kapsy publika. Situační.
- **Mechanika:** k použití jeho záběrů v placené reklamě **potřebuješ práva** od původního tvůrce — tohle je provozní brána, ne kreativní. Bez vyřešených práv to jako reklamu nespouštěj.

### Formát 12 — ASMR · C
**Tvar:** smyslové video vedené zvukem — ťukání, unboxing, aplikace, textura — s produktem jako smyslovým objektem.

```
[ smyslová akce v detailu · produkt v popředí · nese to ASMR zvuk (bez voiceoveru) ]
```

- **Kdy:** produkty pro mazlíčky, kosmetika, jídlo nebo hmatové produkty, kde smyslový zážitek *je* lákadlem. Situační a potřebuje správného tvůrce, pro kterého je ASMR nativní.
- **Mechanika:** porušuje pravidlo ztlumení ve výchozím stavu — pointou je zvuk; nahraj ho čistě. Vyžaduje talent, který ASMR opravdu natáčí; univerzální tvůrce smyslové řemeslo nenahraje.

### Formát 13 — Anketa na ulici · C („často lepší zinscenovat“)
**Tvar:** otázky lidem na ulici — skutečné nebo zrekonstruované — které zachytí spontánní reakce na tvůj produkt nebo otázku z kategorie.

```
[ situace na ulici · otázka kolemjdoucím · spontánní odpovědi → tvůj úhel ]
```

- **Kdy:** chceš důvěryhodnost nenaskriptované veřejné reakce. Situační a provozně náročné natočit poctivě.
- **Mechanika:** poctivé natáčení je bolestivé (souhlasy, nepoužitelné záběry, počasí, štěstí), takže tento formát je **často lepší zinscenovat/zrekonstruovat** se stejným vizuálním jazykem — zrekonstruovaná verze je rychlejší, kontrolovatelná a působí stejně. Pokud ho inscenuješ, drž tvrzení pravdivá (ukotvené vstupy stále platí). U skutečných kolemjdoucích potřebuješ souhlas s použitím jejich podoby (v ČR občanský zákoník, GDPR).

### Struktury pro zakladatele / organické vlogy

Pro **video reklamy vedené zakladatelem** a organicky nativní obsah značky dávají čtyři narativní struktury (Oren John) zakladateli, co *říct*, a systém natáčení + střihu zrychlí výrobu. Nejsou samostatnou úrovní — jsou příběhovým obloukem *uvnitř* Yappera, Vyšetřování nebo vlogu. Obsah zakladatele bývá *prvním* nejvýkonnějším formátem značky: vyprávění o tom, *proč* jsi značku postavil, automaticky propojí s kupujícími se stejným problémem.

**Čtyři struktury (vyber oblouk, pak natáčej podle něj):**
- **Cesta hrdiny** — cokoli, co se ve firmě děje, prožeň přes: problém → pozadí → pokus → neúspěch → prozření → průlom → cliffhanger. Na přerámování záleží víc než na událostech. Umožní ti publikovat *méně* — jeden skvělý příběhový vlog týdně může porazit denní obsah, protože lidé sledují cestu. (U tohoto oblouku je v pořádku nechat surovou situaci projít LLM *jen kvůli osnově* — předej kontext značky/persony, požádej o osnovu cesty hrdiny na 60–90 s — a slova pak napiš sám.)
- **Matematika** — peníze jako páka: rozpis nákladů nebo výzva s pevným rozpočtem („Utratil jsem 5 000 Kč za reklamy na Metě. Tady je rozpis.“). *Nečekaně levné* překonává drahé; otázka dostupnosti vytváří vnitřní zvědavost. Luxus jako hook nepoužívej — neškáluje a působí jako chlubení.
- **Lesklý objekt** — ukotvi video v něčem vizuálně neotřelém, co divák ještě neviděl a k čemu máš *přístup* (tvoje továrna, stroj, řemeslný proces, veletrh). Nikdy ne peníze/luxus jako lesklý objekt.
- **Oborový průvodce s odborností** — popisuj skutečný svět optikou své profese („čemu bych se jako interiérová designérka vyhnula“, natočeno v obchodě). Funguje i POV *učně* — jen buď upřímný, kým jsi. Vyrazit ven do světa je cheat code, zatímco všichni ostatní kecají v autě.

**Systém natáčení ze tří záběrů** (zrychlí kteroukoli z výše uvedených):
- Každý moment natoč **třemi způsoby — detail / polocelek / celek (0,5x)** — abys z každého momentu dostal co nejvíc použitelného materiálu.
- **Jen 2–3sekundové klipy** — spousta malých klipů, nikdy dlouhé toulavé záběry (snadné skládání na časové ose).
- **Pravidlo pohybu:** když se objekt hýbe, drž telefon nehybně; když se nic nehýbe, přidej pomalý nájezd nebo boční posun.
- Nejdřív aktivitu udělej, pak na konci (~5 min) projdi vše znovu a natoč tři úhly 10–12 věcí — méně to vyrušuje.
- Jedna složka v telefonu na výpravu; **označ si jako oblíbený jediný nejlepší „hook záběr“**, aby byl úvod předem vybraný. Natoč **≥5 záběrů sebe** — ty jsi linka, která vše spojuje.

**Vzorec střihu 0,5–1 s** (střih): každý záběr má **0,5–1 sekundu** — 45sekundový voiceover se stane ~45 jednosekundovými záběry. Nejdřív nahraj voiceover/mluvenou stopu, pod ni polož klipy, přeuspořádej, ořízni. Stříhej v CapCutu nebo v aplikaci Edits od Instagramu — po Premiere/DaVinci nesahej. Tato kadence střihu je vlogovým bratrancem tvrdého střihu z formátu 1 a právě díky ní záběry působí energicky, ne pomalu.

---

*Specifikace vertikálního videa (bezpečný pás, recept na titulky, automatická velikost, organický vs. vložený zvuk) a první tři formáty tvůrců jsou destilované z `reelclaw-templates` Daniela Hangana (postavené na HyperFrames od HeyGenu; TikTok Sans redistribuováno pod SIL OFL 1.1) — vzorce s uvedením zdroje, žádný převzatý kód. Knihovna formátů podle úrovní (Yapper, Vyšetřování, David a Goliáš, Autorita, VSL a logika úrovní) je adaptována z tier listu kreativních typů pro Metu od Dary Denney; struktury pro zakladatele / organické vlogy, systém natáčení ze tří záběrů a vzorec střihu 0,5–1 s jsou adaptovány z vlogových a yappingových playbooků Orena Johna — zdroje uvedeny, vyjádřeno původně. Čísla bezpečných zón jsou nejhorší případ napříč platformami; ověř je proti aktuálnímu UI aplikací. Volbu frameworku/nástrojů pro skutečné renderování popisuje skill `video`.*
