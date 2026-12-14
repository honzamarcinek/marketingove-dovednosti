# Video reklamy s odhalením v nativním iOS prostředí (iMessage, ChatGPT, Apple Poznámky, AirDrop)

Rodina sociálně nativních video formátů 9:16, které v reálném čase napodobují známé iOS prostředí a nechávají v něm značku vyplout na povrch. Vlajkovou lodí je **odhalení v iMessage chatu** — někdo pošle screenshot výsledku nebo produktu, kamarád zareaguje a zeptá se, co to je, a konverzace odhalí značku, obvykle se slevovým kódem. Bubliny zpráv naskakují během ~15–22 sekund s autentickými zvuky odeslání/přijetí a pak CTA zakončí statická závěrečná karta značky. Stejná architektura pohání i **odhalení v ChatGPT**, **odhalení v Apple Poznámkách** a **odhalení přes AirDrop** — ty popisuje sekce [Další nativní iOS prostředí pro odhalení](#další-nativní-ios-prostředí-pro-odhalení) níže.

Formát funguje, protože si půjčuje nejčtenější UI na světě. Chatové vlákno je známá dramatizace, která přitahuje vysokou pozornost — zrcadlí, jak doporučení probíhají ve skutečnosti, takže se divák začte, místo aby odscrolloval. CTA přichází konverzačně („použij kód FREEPACK“), ne jako tvrdý prodej, takže reflex přeskočit reklamu se spustí až ve chvíli, kdy pitch už dopadl. Spouštěj ho jen jako zřetelně označenou placenou reklamu (označení „Sponzorováno“ od Mety odvede práci s přiznáním); nikdy ho organicky nešiř, jako by šlo o skutečnou uniklou konverzaci.

Uvedení zdroje: tato reference destiluje formát, který zpopularizoval Shiv Sakhuja a tým Gooseworks ([@shivsakhuja](https://x.com/shivsakhuja), [gooseworks-ai/gooseworks-ads-skills](https://github.com/gooseworks-ai/gooseworks-ads-skills)), podle nichž formát na Metě dosahuje silných výsledků.

---

## Kdy formát použít

**Hodí se:**
- Reklamy na reakci/objevení, kde je pointou zvědavost příjemce („počkej, co je to za appku?“)
- Nabídky se slevovým kódem — konverzační podání působí mnohem méně reklamně než kód na tabulce
- Produkty s výsledkem, který jde screenshotnout: číslo, dashboard, účtenka, před/po
- Úhly ve stylu UGC, když nemáš po ruce UGC tvůrce

**Nehodí se:**
- Promyšlené B2B nákupy, kde neformální výměna zpráv podkopává důvěryhodnost
- Produkty bez čehokoli vizuálního nebo číselného ke screenshotnutí (nejdřív oprav hook, ne formát)
- Značky, jejichž compliance review nedokáže schválit zdramatizované konverzace (regulované obory — ověř předem)

**Vhodné platformy:** stavěné pro umístění Meta Reels/Stories (9:16, 1080×1920) s variantou 1:1 oříznutou na střed pro feed. Funguje i na TikToku a YouTube Shorts se stejným master souborem.

---

## Compliance a ukotvení

Jde o **dramatizaci** — scénářem napsanou konverzaci, ne skutečnou. To je běžný a legitimní reklamní prostředek, ale dvě pravidla ho udrží poctivý a v souladu s pokyny FTC:

1. **Každé tvrzení ve vlákně musí o produktu platit.** Čas závodu, výpočet úspor, „5 minut denně“ — každé ukotvi ve skutečném výsledku zákazníka, recenzi nebo ověřitelném faktu o produktu, přesně jak vyžadují pravidla ukotvených vstupů v SKILL.md. Konverzace je smyšlená; fakta v ní být nesmí.
2. **Nevydávej vlákno za skutečnou referenci.** Žádná skutečná jména zákazníků, žádné rámování „tohle je skutečná zpráva od zákazníka“, žádná vymyšlená doporučení. Formát přesvědčuje rozpoznatelností, ne předstíráním, že jde o nalezený záznam.

Pokud tvrzení potřebuje právní upozornění na landing page, potřebuje ho i v této reklamě.

V ČR/EU: obdobu pokynů FTC tvoří zákon o ochraně spotřebitele (zákaz klamavých a nekalých obchodních praktik, skryté reklamy a falešných recenzí), takže reklama musí být zřetelně označená a tvrzení doložitelná.

---

## Konceptové úhly

Většina iMessage reklam spadá do jednoho ze šesti úhlů. Úhel vyber dřív, než napíšeš jakékoli copy — nejčastější selhání („scénář je v pohodě, ale reklama nesedí“) je nesoulad úhlu, ne špatné repliky. Nejsilnější hooky mají jeden ze tří rysů: konkrétní číslo, malý projev důvěry v sebe sama, nebo fyzicky neotřelou mechaniku produktu.

| Úhel | Příloha jako hook | Odhalení |
|---|---|---|
| **Výsledek jako screenshot** | Číslo, které se chlubí samo — čas závodu, souhrn z appky, statistika z dashboardu | „X minut denně. nic víc.“ |
| **Chlubení vybavením** | Fotka tvého prostoru — mini posilovna v malém bytě, koutek se závodní výbavou, pracovní stůl | „tohle je celý vybavení“ |
| **Okamžik zrušení** | Potvrzovací doklad — e-mail o zrušení posilovny, stránka „předplatné zrušeno“ | „X Kč/měs → Y Kč/měs. spočítej si to“ |
| **Funkce jako pointa** | Krátký klip mechaniky produktu v pohybu | Mechanika *je* značka |
| **Kamarád se ptá kamaráda (obráceně)** | S wow efektem začíná *kamarád* — „jak to proboha děláš 😭“ | Se značkou odpovídáš *ty* |
| **Doklad jako hook** | Všední finanční dokument — výpis, účtenka z App Storu | Malý projev důvěry v sebe sama |

---

## Anatomie reklamy

```
0:00  Dopadne příloha jako hook (screenshot, o kterém je celý chat)
      ↓ krátké reakce, 250–450 ms od sebe („vole to snad ne“ / „počkej, to je fakt?“)
0:06  Otázka — „co je to za appku??“
      ↓ indikátor psaní … pak odpověď s názvem značky
0:12  Pitch hlasem běžného psaní zpráv — max. jedna nebo dvě bubliny
0:15  Kód — „dej tam FREEPACK, první balení máš zdarma“ (kód se vykreslí podtržený jako odkaz)
0:17  Chvilka ticha, pak závěr — „jdu do toho“ / „ok stahuju“
0:18  300ms prolínačka → statická závěrečná karta značky: logo, kód, slogan (~3 s)
```

**Pravidla scénáře:**

- **Celkem 8–14 bublin.** Kratší působí chudě; delší ztratí diváka, který scrolluje dál.
- **Piš skutečným hlasem zpráv.** Malá písmena, útržky, max. jedno emoji na zprávu, žádná marketingová přídavná jména. Přečti si to nahlas jako dva kamarádi — každá bublina, která zní jako reklamní copy, letí ven.
- **Značka se objeví jednou a pozdě.** Vlákno je o *výsledku*, dokud se někdo nezeptá. Uvést značku ve druhé bublině zabije odhalení.
- **Tempo má rytmus, ne metronom.** Jednoslovné reakce padají 250–450 ms od sebe; odpovědi ve větách dostanou za sebou 600–900 ms vzduchu; před poslední reakcí nech ~600 ms ticha, aby dopadla.
- **Indikátory psaní dávej před odpovědi kamaráda o délce věty**, před krátké reakce volitelně. Objevení indikátoru je tiché (viz pravidla SFX níže).
- **Slevový kód patří do bubliny**, nastylovaný s podtržením, kterým iOS označuje rozpoznané odkazy, *a* na závěrečnou kartu. Nejdřív konverzační podání, pak posílení.

---

## Produkční cesty

Dva způsoby výroby, seřazené podle míry kontroly:

### Cesta 1: Pipeline z kódu (plná kontrola)

Architektura, která dává přesvědčivý výsledek: vyrenderuj chat jako HTML/CSS napodobující UI iMessage, animaci řiď skriptem s časovou osou, nahraj ji headless pomocí Playwrightu a zvuk + závěrečnou kartu slož přes ffmpeg.

1. **Scénář jako data.** Ulož vlákno jako JSON: účastníci (jméno kamaráda, iniciály, barva avataru), seřazené zprávy (`from`, `text`, cesty k přílohám, příznaky indikátoru psaní), téma, hlavička. Scénář se dá zrevidovat a znovu vyrenderovat bez sahání do kódu.
2. **Vyrenderuj UI chatu v HTML/CSS.** Nejnativněji působí tmavé téma. Dvě varianty: chat přes celou plochu, nebo chat uvnitř rámečku iPhonu (stavový řádek + Dynamic Island) nad fotkou pozadí relevantní pro značku — varianta v rámečku působí ve feedu nativněji a je lepší výchozí volbou.
3. **Animuj podle časové osy a nahrávej v JEDNÉ souvislé relaci.** Všechny bubliny existují v DOM, ale jsou skryté (`display: none` — ne `opacity: 0`, jinak si vlákno předem zabere místo a nikdy „neroste“). Řídicí skript prochází pole časové osy, odhaluje jednotlivé bubliny, ovládá pole pro psaní a automaticky scrolluje. Nikdy nenahrávej po scénách a nespojuj je — každé znovunačtení stránky způsobí viditelné mikroprobliknutí.
4. **U každé odeslané bubliny vypiš text do pole pro psaní.** Napsaný text se musí přesně rovnat odeslanému (nesoulad při druhém zhlédnutí působí falešně). Tempo ~12–15 znaků/s s náhodným rozptylem ±30 % na znak, aby to působilo jako palce, ne jako skript.
5. **Nahrávej v nativním výstupním rozlišení.** Nastav Playwrightu `viewport` *i* `recordVideo.size` na 1080×1920 — pokud `recordVideo.size` vynecháš, Playwright ve výchozím stavu nahraje zmenšené video. Nahrát malé a zvětšit znamená rozmazaný text v bublinách.
6. **Zvuk vrstvi přes ffmpeg.** Zvukové efekty počítej deterministicky ze stejné časové osy, která řídila nahrávání, aby zvuky dopadly přesně na naskočení bublin.
7. **Spoj: chat → 300ms prolínačka → statická závěrečná karta.** Filtr `xfade` ve ffmpeg vyžaduje, aby oba vstupy měly stejné rozlišení, pixelový formát a snímkovou frekvenci — závěrečnou kartu před prolnutím vyrenderuj do MP4 se statickým snímkem se stejnými parametry jako nahrávka chatu. Exportuj master 9:16 a výřez 1:1 na střed.

### Cesta 2: Video z kódu (šablonové škálování)

Jakmile se objeví vítězná struktura scénáře, přestav ji jako kompozici v Remotionu nebo Hyperframes (viz [generative-tools.md](generative-tools.md)) s JSON vlákna jako props. Varianty — nové hooky, nové kódy, nové persony — jsou pak změny dat, ne nová produkce. Správný krok ve fázi „testujeme 10 variant scénáře týdně“, ne pro první reklamu.

---

## Řemeslná pravidla (detaily, které iluzi prodají)

Tohle je rozdíl mezi „působí jako skutečný chat“ a „působí jako mockup“:

- **Skutečné zvuky odeslání/přijetí, nikdy obecné zvuky notifikací.** Pocit iMessage dělá hlavně zvuk. BigSoundBank hostuje nahrávky zvuků zpráv od Applu pod licencí CC0: odeslání (`bigsoundbank.com/UPLOAD/mp3/1313.mp3`, ~0,5 s) a přijetí, tritón (`bigsoundbank.com/UPLOAD/mp3/1111.mp3` — zkrať na ~1,4 s s 400ms fadeoutem). Normalizuj nahlas (≈ -9 LUFS), aby prořízly hudbu. Pozor: to, že jsou nahrávky pod CC0, neznamená, že Apple licencoval své zvukové ochranné známky nebo vzhled UI — ve formátu je to běžná praxe, ale regulované značky a opatrné právní týmy by měly napodobení iMessage posoudit jako celek; záložní varianta, která zachová mechaniku, je obecný vzhled chatovací aplikace (neutrální bubliny, zvuky mimo Apple).
- **Žádný zvuk u indikátoru psaní.** iOS je ticho, když někdo začne psát. Zvuk přijetí přehraj až ve chvíli, kdy tečky nahradí skutečná bublina. Tohle je nejčastější prozrazující chyba.
- **Hudební podkres: tichý lofi/hip-hop instrumentál.** ~30% hlasitost, horní propust kolem 60 Hz, aby uvolnila místo zvukovým efektům, a fadeout ~1,5 s před odhalením kódu, aby CTA dopadlo v relativním tichu.
- **Statická závěrečná karta — žádný zoom, žádný Ken Burns drift.** Tabule značky musí dopadnout tvrdě; driftující závěrečná karta působí jako vata.
- **Na závěrečné kartě skutečné SVG logo značky, nikdy text nastylovaný v CSS.** Logotypy napodobené písmem vypadají amatérsky, i když jsou blízko. Oficiální SVG stáhni z press kitu značky, Wikimedie nebo brandfetch.com.
- **Screenshoty pro hook: napodob UI skutečné aplikace, negeneruj ho AI.** AI generovaná UI aplikací mají zkomolené ovládací prvky, které působí jako balast. Postav malou HTML stránku, která kopíruje barvy značky, typografii a konvence rozvržení skutečné aplikace (oranžový pruh Stravy, časové razítko „Veřejné · před 2 h“), a udělej z ní screenshot. AI generování obrázků si nech pro *fotografické* hooky — fotku z pláže, lifestyle záběr, pozadí varianty v rámečku.
- **Past při míchání zvuku:** filtr `amix` ve ffmpeg ve výchozím stavu dělí hlasitost počtem vstupů — předej `normalize=0`, jinak celý mix vyjde záhadně tichý. Pak mix pošli přes limiter se stropem těsně pod plnou úrovní (např. `alimiter=limit=0.95`, ≈ -0,4 dB), aby byl hlasitý bez clippingu.

---

## Kontrolní seznam kvality

Před vydáním:

- [ ] Každé faktické tvrzení ve vlákně vychází ze skutečné recenze, výsledku nebo faktu o produktu (ukotvené vstupy)
- [ ] Scénář při čtení nahlas zní jako skutečné psaní zpráv — v bublinách žádná marketingová přídavná jména
- [ ] Název značky se objeví až poté, co se kamarád zeptá
- [ ] Žádný zvuk u indikátoru psaní; zvuk přijetí zazní, když dopadne textová bublina
- [ ] Zvukové efekty dopadají přesně na naskočení bublin (namátkově zkontroluj první a poslední)
- [ ] Každá odeslaná bublina měla kompletní vypsání do pole pro psaní; napsaný text se rovná odeslanému
- [ ] Nikde v chatu žádné mikroprobliknutí — jediný střih je chat → závěrečná karta (300ms prolínačka)
- [ ] Slevový kód je v bublině podtržený jako odkaz a zopakovaný na závěrečné kartě
- [ ] Závěrečná karta je statická se skutečným SVG logem
- [ ] Master je v nativním 1080×1920; varianta 1:1 je výřez, ne zmáčknutí
- [ ] Poslední bublina má před prolínačkou ~600–800 ms vzduchu
- [ ] Zvuk je omezený těsně pod plnou úrovní (žádný clipping); hudba nikdy nebojuje se zvukovými efekty

---

## Iterace formátu

Vlákno ber jako proměnnou a pipeline jako pevnou. Testuj v tomto pořadí — nejdřív hook, všechno ostatní potom:

1. **Příloha jako hook** — screenshot je náhled a první 2 sekundy; rozhoduje o zastavení scrollu
2. **Úhel** — chlubení výsledkem vs. zrušení vs. obrácená varianta mění, s kým se divák ztotožní
3. **Formulace odhalení kódu** — „s FREEPACK máš první balení zdarma“ vs. „FREEPACK ti dá jedno zdarma“
4. **Persona kamaráda** — jméno, avatar a styl psaní posouvají vnímané publikum
5. **Délka** — vyzkoušej verzi s 12 a s 8 bublinami ze stejného scénáře

Stejná architektura se rozšiřuje i na další prostředí — WhatsApp, Slack, vyhledávací pole — stejné nahrávání řízené časovou osou, jiný obal UI.

---

## Další nativní iOS prostředí pro odhalení

Vše výše o produkci (mockup UI → souvislé nahrávání řízené časovou osou → deterministické zvukové efekty → statická závěrečná karta), ukotvení a přiznání platí beze změny. U každého prostředí se mění *mechanika přesvědčování* a hrstka řemeslných detailů.

| Prostředí | Mechanika přesvědčování | Sáhni po něm, když |
|---|---|---|
| **iMessage** | Doporučení od kamaráda — sociální důkaz skrze dialog | Produkt se objevuje přes výsledky, které lidé sdílejí („co je to za appku?“) |
| **ChatGPT** | Autoritativní odpověď na divákovu vlastní otázku | Problém má tvar otázky — něco, co by lidé doslova napsali do ChatGPT |
| **Apple Poznámky** | Soukromé přiznání zveřejněné — první osoba, bez dialogu | Úhlem je proměna nebo uvědomění („věci, které mi nikdo neřekl o pětačtyřicítce“) |
| **AirDrop** | Spontánní sdílení od vrstevníka — „někdo poblíž usoudil, že stojí za to ti tohle poslat *právě teď*“, s vestavěným rozhodnutím přijmout/odmítnout | Produkt je něco, co si lidé posílají (akce, odkaz, objev, soubor), a ťuknutí na Přijmout může *být* odhalením |

Nejsilnější signál pro výběr: které z těchto prostředí už vyplňuje den tvého publika. Produkty šířené doporučením chtějí iMessage; problémy, na které lidé hledají radu, chtějí ChatGPT; příběhy o identitě/proměně chtějí Poznámky; a cokoli, co si lidé spontánně posílají, chce AirDrop.

### Odhalení v ChatGPT

Divák se ztotožňuje s *tazatelem*. Napsaná otázka je hook a musí to být doslovná otázka cílového zákazníka — i s neobratnou formulací („proč mám ve 47 najednou tak nafouklý břicho?“). Streamovaná odpověď pojmenuje skutečný mechanismus problému, pak kategorii řešení; značka dopadne v doporučení v odpovědi nebo v napsaném doplňujícím dotazu („a který je nejlepší?“).

**Řemeslné detaily:**
- **Odpověď streamuj po kouscích slov**, ne po znacích (to je psaní, ne generování) a ne celé odstavce najednou. Pod streamem jemné tikání a čisté zastavení, když odpověď skončí; nikde žádné tritóny z iMessage.
- **Otázku piš jako palce, odpověď streamuj jako model.** Dva odlišné rytmy — kontrast je to, co působí jako „skutečný ChatGPT“.
- **Odpověď drž přehlednou:** krátké odstavce, tučná fráze nebo krátký seznam, přesně tak, jak ChatGPT skutečně formátuje. Stěna textu rozbije iluzi a ztratí diváka.
- Rozhraní OpenAI je jejich trade dress — stejný přístup k právnímu posouzení jako u poznámky o napodobení UI Applu výše, se záložním obecným vzhledem „AI asistenta“.

**Compliance — tady přísnější než kdekoli jinde v této rodině.** „Odpověď“ je tvoje reklamní copy v laboratorním plášti: kostým autority. Každé tvrzení v ní potřebuje stejné doložení jako tvrzení tvým vlastním hlasem a vypůjčená autorita formátu laťku zvedá, nesnižuje. Nedávej do vymyšlené AI odpovědi zdravotní, lékařské ani finanční rady bez právního posouzení — to je nejrizikovější verze tohoto formátu. A nikdy výměnu nepředstavuj jako skutečný, nevyžádaný výstup ChatGPT, který doporučuje tvůj produkt; je to dramatizace, stejně jako vlákno v iMessage. V EU navíc u doplňků stravy a potravin platí jen schválená zdravotní tvrzení.

### Odhalení v Apple Poznámkách

Jiný žánr než chatové formáty: **přiznání, ne konverzace.** Divák sleduje, jak někdo píše soukromou poznámku — seznam uvědomění, zápis „co bych býval rád věděl“ — s viditelnou klávesnicí. Název poznámky je hook a dělá tu práci, kterou v karuselu dělá snímek 1 („Věci, které mi nikdo neřekl o pětačtyřicítce.“). Produkt se objeví jako jedna položka seznamu, pojmenovaná tak, jak by si ji člověk skutečně napsal sám pro sebe — ne tak, jak by to napsala značka.

**Řemeslné detaily:**
- **Zvuk tvoří jen ťukání do klávesnice.** Žádné chatové efekty, žádné tóny přijetí — poznámka nemá druhou stranu. Tichý hudební podkres pod tím stále funguje.
- **Piš skutečným tempem palců s rozptylem**, stejně jako u pravidla pro pole pro psaní v iMessage. Jeden překlep s opravou působí lidsky; několik působí naaranžovaně.
- **Trefi vzhled Poznámek:** název větší než text, lišta formátování nad klávesnicí, iOS žluté akcenty. Stejný přístup s napodobením v HTML — a stejná poznámka k posouzení trade dress Applu i záložní obecná aplikace na poznámky — jako všude jinde tady.
- **Vejdi se s poznámkou do záběru.** Piš tak krátce, aby se celá poznámka vešla bez scrollování, nebo scrolluj jednou, záměrně a pozdě.
- **První osoba, jinak to nefunguje.** Ve chvíli, kdy poznámka zní jako reklamní copy („[Značka] změnila všechno!“), zmizí intimita, díky které formát konvertuje. Zmínka o produktu má být *nejméně* nadšený řádek celé poznámky.

Pravidlo ukotvení tu dopadá jinak: přiznání je dramatizace *složeného, pravdivého* příběhu zákazníka — uvědomění vytahuj ze skutečných recenzí a rozhovorů (korpus ukotvených vstupů) a čísla či výsledky drž jen u doložených.

### Odhalení přes AirDrop

Jediný formát v rodině nativní pro interakci: hookem je **příchozí požadavek AirDrop** a **ťuknutí na Přijmout je odhalení**. Divák sleduje dění z pohledu *příjemce* — vyjede průsvitná karta AirDrop „[Odesílatel] vám chce poslat [náhled]“ se šedým tlačítkem Odmítnout a modrým Přijmout. Zvědavost je strukturální („co to je a kdo mi to posílá?“) a volba přijmout/odmítnout je vestavěný mikrokonverzní moment přímo v iOS. Ťuknutí na Přijmout položku přenese — a *právě tam* dopadne produkt, nabídka nebo výsledek.

**Řemeslné detaily:**
- **Hookem je náhledová miniatura.** Je to jediný obrázek na kartě AirDrop před Přijmout, takže si ťuknutí musí zasloužit — stejná práce jako příloha se screenshotem v iMessage. Udělej z ní výsledek, hlavní produktový záběr nebo nabídku.
- **Jméno odesílatele obsaď jako u skutečného sdílení.** „iPhone (Sára)“, „Mamka“, „MacBook (Jirka)“ působí nativně; název značky v poli odesílatele působí jako reklama — značku jako odesílatele si nech na odhalení, ne na příchozí kartu.
- **Kruhový ukazatel přenosu je podpisový pohyb — nevynechávej ho.** Příchozí karta → chvilka váhání („přijmout?“) → ťuknutí na Přijmout → kruhový ukazatel se zaplní → položka dopadne + závěrečná karta. Právě tenhle moment s ukazatelem dělá z videa skutečný AirDrop, a ne střih.
- **Zvukem je švihnutí / tón přijetí AirDropu**, ne tritóny z iMessage. Stejný zdroj zvuků Applu pod CC0 a stejná poznámka k posouzení trade dress Applu jako u zbytku rodiny, se záložním obecným vzhledem „sdílení poblíž“.
- **Drž to krátké a trefi materiál.** Rozmazání/průsvitnost karty a dvojice tlačítek šedé Odmítnout / modré Přijmout jsou rozpoznatelné signály; plochý neprůhledný panel iluzi rozbije. Celý moment je rychlejší než u chatových formátů — interakce *je* reklama.
- **Ve výchozím stavu pohled příjemce; pohled odesílatele jako chlubení.** Příjem působí jako objev („někdo mi poslal tohle“); odeslání působí jako tvoje doporučení („tohle jsem prostě musel poslat partě“) — pohled odesílatele použij, když je úhlem advokacie, ne objev.

Ukotvení se řídí stejným pravidlem rodiny: jde o dramatizaci sdílení, ne o tvrzení, že skutečný člověk tvůj produkt opravdu poslal přes AirDrop. Každé tvrzení na přenesené položce je doložené podle pravidel ukotvených vstupů a výměna se nikdy nepředstavuje jako skutečné, nevyžádané doporučení.
