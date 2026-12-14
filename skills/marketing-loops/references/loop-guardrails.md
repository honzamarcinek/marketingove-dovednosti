# Mantinely a compliance smyček

Smyčky jednají podle plánu, často nad zákaznickými daty, někdy s penězi nebo veřejným hlasem značky. Tato reference shrnuje bezpečnostní pravidla, která brání autonomním smyčkám napáchat škodu. Aplikuj ji na každou smyčku, která odesílá, utrácí, publikuje nebo pracuje s osobními údaji.

## Dvouúrovňový model akcí

Zařaď každou akci, kterou smyčka může udělat:

**Úroveň 1 — Bezpečné autonomně** (smyčka je smí dělat bez dozoru):
číst data, analyzovat, porovnávat, skórovat, **připravovat koncepty** a **připravovat práci** ke kontrole.

**Úroveň 2 — Podmíněné schválením** (ve výchozím stavu vyžadují lidský checkpoint):
**utrácet** peníze, **přesouvat rozpočet**, **odesílat** zprávy, **publikovat** cokoli veřejného, **mazat/potlačovat** záznamy, **měnit** nastavení živých účtů.

Akce úrovně 2 smí proběhnout bez lidské kontroly u každé akce jen tehdy, když ji uživatel **výslovně povolil** *a* je ohraničená limity + allowlistem (viz níže). Jinak smyčka připraví koncept a schválí ho člověk.

## Mantinely pro utrácení (únava reklam, placené vyhledávání, retargeting, expanze)

- **Pevné limity**: denní/týdenní strop útraty, který smyčka nikdy nesmí překročit; při přiblížení se zastaví a upozorní.
- **Limit změny na běh**: omez, kolik rozpočtu se může v jednom běhu přesunout (např. ≤ 20 %), aby špatné vyhodnocení nemohlo přerozdělit všechno.
- **Allowlist**: pro autonomní změny jsou způsobilé jen určené účty/kampaně; vše ostatní se připraví ke schválení.
- **Směrové mantinely**: placené změny posuzuj podle tržeb/ROAS, ne jen podle CTR/CPA — nikdy neoptimalizuj zástupnou metriku tak, že skončíš ve ztrátě tržeb.

## Mantinely pro publikaci a odesílání (e-mail, sociální sítě, PR, komunita, recenze)

- **Výchozí je fronta ke schválení** + lidské schválení u všeho veřejného nebo odchozího. Automatické *připravování konceptů* je v pořádku; automatické *publikování* ne, pokud nebylo výslovně povoleno.
- **Limity objemu**: limity na běh a na příjemce, aby smyčka nemohla obeslat celý seznam nebo zahltit kanál příspěvky.
- **Nejdřív potlačení**: před odesláním vždy zkontroluj seznamy potlačených/odhlášených/nekontaktovat.
- **Žádné automatické postování tam, kde hrozí detekce/porušení ToS**: vlastní sociální sítě, pitche novinářům a odpovědi v komunitách se připravují pro člověka (detekce botů + riziko pro značku).

## Compliance

Přiřaď každé pravidlo ke smyčkám, na které se vztahuje:

- **CAN-SPAM / CASL (e-mailové/SMS smyčky — lifecycle, reaktivace, churn, trial, dunning, doporučení)**: odhlášení respektuj okamžitě a natrvalo; uveď funkční odkaz na odhlášení + fyzickou adresu; identifikuj odesílatele; nepiš e-maily/SMS bez právního základu nebo souhlasu; před každým odesláním proti seznamu potlačených kontaktů.
  - **V ČR/EU:** obchodní sdělení e-mailem/SMS upravuje zákon č. 480/2004 Sb. — potřebuješ předchozí souhlas (opt-in), výjimkou jsou stávající zákazníci u obdobných produktů/služeb; každá zpráva musí umožnit snadné odhlášení a být označená jako obchodní sdělení s identifikací odesílatele.
- **GDPR / CCPA (každá smyčka pracující s osobními údaji)**: zpracovávej na právním základě; pro marketing v EU získej souhlas; vyhov žádostem o výmaz a odhlášení; stahuj a uchovávej minimum dat; nepoužívej data k jinému účelu, než pro který byla získána.
- **FTC (sběr recenzí a UGC, doporučení, sociální sítě)**: zveřejňuj podstatné vazby a pobídky (#ad, „dostal jsem za to zaplaceno“); reference používej jen se svolením; žádná vymyšlená ani zavádějícím způsobem vybraná tvrzení.
  - **V ČR/EU:** zákon o ochraně spotřebitele zakazuje falešné recenze a vyžaduje informovat, zda a jak ověřuješ, že recenze pocházejí od skutečných zákazníků; spolupráce s influencery označuj (#spolupráce/#reklama).
- **Platform ToS (social listening, zapojení v komunitách, správa recenzních webů, smyčky založené na scrapingu)**: respektuj rate limity a pravidla automatizace; dodržuj pravidla recenzních platforem pro odpovědi; nescrapuj a neautomatizuj tam, kde je to zakázané.

Když smyčka nedokáže ověřit souhlas, svolení nebo soulad s ToS, její podmínka ukončení zní **nejednat** — místo toho věc připraví pro člověka.

## Zacházení s osobními údaji (PII)

- Neukládej surové osobní údaje do **stavu** smyčky ani do **logů běhů** — používej interní ID nebo hashe.
- Stahuj jen minimum osobních údajů potřebných pro rozhodnutí; nehromaď je ve stavu.
- Exporty a koncepty nedávej do sdílených/synchronizovaných umístění, pokud to není záměr.

## Seznam povinné eskalace

Tyto věci nikdy neběží plně autonomně — předej je člověku bez ohledu na povolení:

- Negativní nebo krizové zmínky o značce; odpovědi na stížnosti nebo na právně/zdravotně/finančně citlivé záležitosti.
- Newsjackingové úhly (viz seznam vet v katalogu) — schválení člověkem před jakýmkoli pitchem/příspěvkem.
- Klíčové nebo strategické účty (enterprise, ohrožená loga).
- Anomálie v **tržbách** nebo **útratě za reklamu** — okamžitě je označ, neopravuj je sám.
- Cokoli, co by smazalo data nebo oslovilo velké publikum najednou.

## Vypínač

Každá plánovaná smyčka potřebuje ruční vypínač a ty bys měl vědět, jak rychle zastavit **všechny** smyčky (vypnout rozvrh / cron, nebo globální příznak, který těla smyček kontrolují). Zdokumentuj to tam, kde jsou smyčky naplánované. Smyčka, kterou nejde rychle zastavit, je přítěž.

## Checklist mantinelů před spuštěním

Než naplánuješ jakoukoli smyčku, která odesílá, utrácí, publikuje nebo pracuje s osobními údaji:

- [ ] Každá akce je zařazená do úrovně 1 (automaticky) nebo úrovně 2 (podmíněno schválením).
- [ ] Akce úrovně 2 se připravují ke schválení — nebo jsou ohraničené výslovným povolením + limity + allowlistem.
- [ ] Smyčky utrácející peníze mají pevný limit a limit změny na běh.
- [ ] Odesílací smyčky kontrolují potlačení/odhlášení a mají limity objemu.
- [ ] Příslušná pravidla compliance (CAN-SPAM/GDPR/FTC/ToS, v ČR zákon č. 480/2004 Sb.) jsou splněná, s „nejednat“ jako záložní variantou.
- [ ] Ve stavu ani v lozích nejsou surové osobní údaje.
- [ ] Případy k povinné eskalaci jdou k člověku.
- [ ] Existuje zdokumentovaný vypínač.
