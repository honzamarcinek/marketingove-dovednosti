# Produktové filmy renderované kódem

Jak vytvořit knihovnu produktových videí (hero na landing page, launch filmy, průchody funkcemi pro aplikaci a dokumentaci) celou v kódu, kde produkci dělají agenti a člověk dává zpětnou vazbu na vkus. Žádný záznam obrazovky, žádný střihový program.

*Převzato z popisu Elie Steinbocka, jak Inbox Zero vyrobil své hero video, launch filmy a asi 15 průchodů, každý hluboko pod 1 USD za volání API (říjen 2026).*

## Kdy použít tento formát

| Potřeba | Použij |
|---|---|
| Knihovna průchodů, které musí zůstat přesné i při změnách UI | Tuto metodu |
| Jeden opakovatelný záznam toku, znovu spouštěný při každém vydání | [product-demo-recording.md](product-demo-recording.md) (Playwright ovládá živou aplikaci) |
| Komentované demo postavené na osobnosti | Živý záznam obrazovky |
| Filmy pro jednotlivé účty ve velkém | Workflow Personalizované video pro každý účet v SKILL.md (stejné základy) |

Počáteční náklad je sada (zachycené UI, engine, briefy). Vrátí se od třetího nebo čtvrtého videa.

## Hlavní myšlenka: každý snímek je funkcí času

Každé video je HTML/CSS/JS stránka, kde je každý snímek čistou funkcí `t`. Headless Chrome pořídí screenshot každého snímku a ffmpeg je zakóduje.

- **Změny textu jsou nové rendery, ne nové střihy.**
- **Snímky se renderují paralelně**, protože mezi snímky se nic nepřenáší.
- **Čistota renderu je povinná**: žádné `Date.now()`, žádná náhodnost bez seedu, žádný stav přenášený mezi snímky. Workery začínají uprostřed timeline.
- Scény skrývej přes `display:none`, ne `visibility:hidden` (viditelní potomci prosáknou přes skrytého rodiče).
- Pohyby kamery, dráhy kurzoru, psaní i zvýraznění jsou CSS transformace vypočtené z `t` s pružinami a easingem.
- Náhled v prohlížeči s parametrem `?t=17` skočí na 17 s.

Stačí malý engine (pár set řádků); Hyperframes a Remotion používají stejný model, pokud ho nechceš psát sám.

## Založ soukromý repozitář pro videa

Drž videa ve vlastním soukromém repozitáři, odděleně od produktu.

```
AGENTS.md     # číst jako první: pipeline, pravidla vkusu, udělané chyby
README.md     # katalog: každé video, jeho větev, délka, stav, kde se používá
BRIEF.md      # pravdy o produktu, fiktivní postavy, API sady, pravidla závěrečné karty a vkusu
engine.js     # renderAt(t), scény, easing, titulky po slovech
render.mjs    # paralelní renderer snímků v Playwrightu → ffmpeg
mix.sh        # mix hlasu + hudby
kit/app/      # skutečné obrazovky aplikace zachycené jako DOM snímky
kit/          # překryvy (titulky, popisky, kurzor, toasty), závěrečná karta, mockupy UI třetích stran
music/        # sdílené hudební podklady
```

- **Jedna větev a jeden git worktree na video.** `main` obsahuje jen sdílené věci (sadu, briefy, nástroje). Opravy sady nalezené uprostřed videa commituj zvlášť, aby se daly cherry-picknout do `main`.
- Commituj webový encode každého videa, poster, titulky `.vtt` a `VARIANT.md` (scénář, časování, kapitoly, kontroly tvrzení, nesoulady mezi dokumentací a UI). Mastery a mezivýstupy dej do git-ignore.
- **Udržuj `AGENTS.md` živý.** Každá poznámka revizora a každá chyba agenta se stane jednořádkovým pravidlem. Díky tomu je desáté video správně napoprvé.

## Zachyť skutečné UI

1. Spusť aplikaci lokálně nad **naplněnou databází fiktivních dat**: jedno konzistentní obsazení (hlavní uživatel, 4–5 kontaktů, fiktivní firma) s realistickými falešnými záznamy. Kde to jde, použij lokální emulátory API třetích stran.
2. Playwright skript navštíví každou obrazovku a stav, které videa potřebují, a uloží **vykreslený DOM s inline CSS** jako samostatný HTML snímek plus PNG pro referenci.
3. Chybějící stavy se **odvozují** z nejbližšího snímku úpravou DOM podle zdrojového kódu skutečné komponenty. Nikdy si UI nevymýšlej.
4. **Před commitem prověř každý snímek, zda z něj nic neuniká**: skutečná jména, e-maily, avatary, API klíče a časové pásmo a locale stroje, na kterém se zachytávalo. Jakmile je to commitnuté, únik je v historii gitu.

## Napiš scénář (přesnost na prvním místě)

- Přečti si stránku dokumentace **i zdrojový kód aplikace** k dané funkci. Každý popisek, tlačítko a krok na obrazovce musí odpovídat produktu.
- **Když se dokumentace a UI rozcházejí, vyhrává UI.** Zaznamenej nesoulad do `VARIANT.md` a dokumentaci oprav potom. Z produkce videí se tak stane stálý zdroj oprav dokumentace a hlášení chyb.
- **Tvrzení ověřuj v kódu**, ne jen v dokumentaci („používá funkce X opravdu data Y?“).
- **Pravdy o produktu** drž v `BRIEF.md`: podporované platformy, podmínky trialu, co je v předběžném přístupu.
- Tvar průchodu: 1–2 s produktového výsledku hned na začátku, číslované kroky s jedním titulkem každý, jeden záběr výsledku, minimální závěrečná karta.
- Úvody hero a launch videí musí v prvním řádku říct, co produkt *je*. Napiš několik kandidátů, nech revizora vybrat a výběr zaznamenej.

## Výchozí pravidla vkusu

Přidej k nim pravidla svého revizora:

- **Úvody**: lehké a nativní pro produkt; produktového výsledku dosáhni do ~2 s. Žádné tmavé přechody, falešné ikony aplikací s odznaky ani titulky přes rozmazaný nepořádek.
- **Žádné rekapitulace** slovy ani jako závěrečná montáž.
- **Závěrečné karty**: vystředěné logo, jeden řádek, nenápadná URL. Střihy pro landing page mohou nést jedno CTA. Žádné copy spojené tečkami, žádná tlačítka nacpaná textem.
- **Čitelnost**: běžný text ≥ 20 px při 1080p; žádný celkový záběr nečitelného UI déle než ~1 s; žádná slova uříznutá na okrajích snímku; titulky ustálené ≥ 0,4 s před klikem, který popisují. České texty bývají delší než anglické — počítej s tím v layoutu.
- **Přechody**: žádné dlouhé prolínačky mezi dvěma rušnými UI. Střihni, posuň kameru, nebo použij krátký průchod rozmazáním.

## Zvuk

- **Voiceover**: TTS model se stylovými instrukcemi, jeden hlas na formát. Vygeneruj 2–3 verze na řádek a nech model schopný práce se zvukem ohodnotit tempo, špatnou výslovnost, divné přízvuky a useknuté konce, pak vyber.
- **Hudba**: jeden sdílený podklad na formát. Hudební modely ignorují požadovanou délku, takže detekuj beat grid (např. librosa) a stříhej nebo smyčkuj na hranicích frází.
- **Mix**: ztlum hudbu pod hlasem sidechainem, pak normalizuj ve dvou průchodech na −14 LUFS integrated a −1,2 dBTP true peak.
- **Agenti neslyší.** Konce hudby a body smyčky označ k poslechové kontrole člověkem.

## Render

- Rozděl snímky mezi N workerů Playwrightu; každý načte stránku, nastaví `t`, pořídí screenshot. Zakóduj kvalitní master (CRF ~12) a webovou kopii (CRF ~20).
- Přidej timeout screenshotu a opakování; dlouhé rendery narážejí na nespolehlivé snímky.
- Podporuj renderování podrozsahu nebo jednoho segmentu, aby oprava nevyžadovala plný render.
- **Na sdíleném stroji**: omez počet workerů na agenta a zastavuj jen vlastní procesy podle PID. Plošný `pkill` zabije rendery ostatních agentů.

## Revize dřív, než to kdokoli uvidí

- Navzorkuj snímky do kontaktních archů 2×2 a **podívej se na ně sám**, s přiblížením na titulky, okraje a data. To je hlavní revize.
- Model schopný práce s videem může zkontrolovat časování a pořadí titulků v celém filmu, ale **ber jeho výstup jako nápovědu**: video a audio hodnotitelé hlásí chyby, které tam nejsou. Každé tvrzení ověř proti snímkům.
- Checklist: tvrzení odpovídají kódu, jen fiktivní postavy, žádné úniky, pravidla čitelnosti, závěrečná karta.
- Předej revizorovi hotové soubory spolu se seznamem nesouladů z `VARIANT.md`.

## Paralelní produkce

Jakmile existuje sada a briefy, spusť **jednoho subagenta na video**, každého s vlastním worktree a větví, briefem, příslušnou stránkou dokumentace a pokynem přečíst nejdřív `AGENTS.md`. Každý napíše, postaví, vyrenderuje, zreviduje a nahlásí zpět cestu k souboru a nalezené nesoulady. Koordinátor sloučí opravy sady do `main`, nahraje a umístí videa.

## Publikace a měření

- **Hosting**: video hosting s čistým přehrávačem (bez doporučení) a automatickými titulky, místo embedů z YouTube. ID každého assetu zaznamenej v repozitáři; API tokeny předávej přes env proměnné. Upload skripty musí zobrazovat chyby API (potichu spolknutý limit plánu = chybějící video).
- **V aplikaci a dokumentaci**: přehrávač načítej líně (lazy-load), aby stránce nic nepřidal, dokud se neotevře.
- **Hero na landing page**: sleduj události kliknutí, spuštění, průběhu, dokončení a zavření s `video_id`. Netestuj hero video A/B testem na celkové registrace: ovlivnit lze jen návštěvníky, kteří kliknou na přehrát, takže test má nedostatečnou sílu (na malém českém trhu to platí dvojnásob). Nasaď lepší střih a porovnávej střihy podle dosledování a poměru divák → registrace podle `video_id`. Viz ab-testing.
- **YouTube**: API drží nahrávky z neauditovaných projektů jako soukromé, takže nahrávej přes Studio. Pokud agent automatizuje Studio, ať si před naplánováním přečte každé pole zpět.

## Chyby, kterým se vyhnout

| Chyba | Pravidlo |
|---|---|
| Vymyšlené UI v prvním střihu | Jen skutečné DOM snímky |
| Tvrzení, které produkt nedělá | Ověřuj tvrzení v kódu |
| Slogan, který firma nepoužívá | Nabídni možnosti, zaznamenej výběr revizora |
| Skutečné časové pásmo uniklé do commitnutého snímku | Prověř snímky před commitem |
| Agenti si navzájem zabíjeli rendery | Zastavuj procesy jen podle vlastního PID |
| Hodnotící model „našel“ chyby, které tam nebyly | Ověřuj proti snímkům |
| Upload skript spolkl chybu hostingu | Skripty zobrazují chyby API |
