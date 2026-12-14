# Jak číst data Google Ads bez falešných závěrů

Načti před analýzou, auditem nebo reportingem účtu Google Ads, případně než rozhodneš, zda v něm cokoli pozastavit, nechat nebo škálovat. [audit-guardrails.md](audit-guardrails.md) pokrývá, jak to, co najdeš, *hodnotit*. Tento soubor pokrývá, jak tě data *zavádějí* dřív, než se tam dostaneš.

Reporty Google Ads jsou neúplné záměrně a věrohodné náhodou. Výchozí pohledy vynechávají data, aniž by to řekly, názvy zdrojů naznačují obsah, který nemají, a malé účty produkují čísla, která vypadají jako zjištění. Většina chybných závěrů pramení z neznalosti tohoto, ne ze špatného uvažování. Většina zásad platí obdobně i pro Sklik, který má na českém trhu ještě menší objemy dat.

Vzory dotazů a záludnosti API najdeš v [google-ads.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/google-ads.md).

## Co data skrývají

### Vyhledávací dotazy jsou vzorek, ne celek

Google zadržuje každý dotaz, který hledalo příliš málo lidí. U nízkoobjemových účtů **běžně 50–65 % kliků nemá zveřejněný vyhledávací dotaz.** Viditelné dotazy jsou nenáhodný vzorek vychýlený k častým hledáním. V češtině, kde se kvůli skloňování dotazy víc tříští, může být podíl skrytých dotazů ještě vyšší.

- Každé tvrzení o tom, „co tato kampaň nakupuje“, nese poměr: *ze 13 kliků, které Google zveřejňuje, z celkových 33.*
- Report stáhni **nejdřív bez filtrů**. Filtr `clicks > 0` vyhodí i všechny dotazy jen se zobrazeními a v kombinaci s nízkým `LIMIT` skryje většinu obrazu.
- **Zadržené dotazy nic neobnoví.** Dotaz se na web nikdy nepředává, takže GA4, PostHog nebo CRM ukážou, co každá relace *udělala* (spojeno přes gclid), nikdy co bylo *napsáno*.

```
zveřejněné kliky = SUM(kliky v reportu vyhledávacích dotazů)
celkové kliky    = kliky kampaně za stejné období
zadržené         = celkové - zveřejněné
```

### Názvy popisují záměry, ne obsah

Reklamní sestava s názvem „Konkurence - Komerční“ může obsahovat výhradně informační klíčová slova. Kampaň pojmenovaná podle jednoho tématu může cílit na jiné. Čti seznam klíčových slov a vyhledávací dotazy; každý název ber jako štítek, který někdo jednou napsal.

### „Konverze“ je několik věcí v jednom sloupci

`metrics.conversions` počítá akce označené jako primární plus jakoukoli sekundární akci, kterou zahrne vlastní cíl kampaně. `metrics.all_conversions` přidává zbytek. Kontroluj cíle kampaní i nastavení akcí. Konverze jedné kampaně mohou míchat proxy v podobě zobrazení stránky, registraci do trialu a zarezervované demo.

- Než něco nazveš leadem nebo demem, segmentuj podle konverzní akce.
- Když už tam jsi, zkontroluj u každé akce atribuční model a okno kliku.
- Atribuce na základě dat běží i při nízkém objemu, ale s málem konverzí jsou jednotlivá přiřazení zásluh měkká. Do podílu jedné kampaně moc nečti.

### Jedna reklamní sestava může posílat návštěvnost na několik stránek

Reklamy mají vlastní finální URL a staré stránky zůstávají v rotaci ještě dlouho po spuštění nové landing page. Než cokoli vyvodíš o výkonu landing page, zkontroluj, které cíle se zobrazují a jak se mezi ně dělí návštěvnost.

### Data jsou data kliků

Konverze se připisují zpět k původnímu kliku. Konverze zaznamenaná dnes se může objevit s datem o týden dřív. Když klient řekne „dnes jsme dostali konverzi“ a tvůj export říká 11., mají pravdu oba. Řekni „klik 11.“.

### Stejné názvy kampaní jsou obvykle větve experimentů

Vypršelé větve experimentů dědí název základní kampaně a mohou si ponechat stav ENABLED, i když nic nezobrazují. Než uvěříš, že existuje duplikát, zkontroluj `campaign.experiment_type` a `campaign.serving_status`.

### Historie změn je krátká: 30 dní s detailem, 90 bez

`change_event` (před a po na úrovni polí) pokrývá 30 dní. `change_status` pokrývá 90 dní, ale říká jen, který zdroj se změnil, ne co. Dál API nemá nic. Posun výkonu před čtyřmi měsíci nemusí mít dohledatelné vysvětlení, tak to řekni, místo abys hádal.

### Účet mění i jiní lidé

Zaměstnanci klienta, automatická pravidla, skripty a agenti — všichni zanechávají změny. V `change_event` říká `client_type`, který klient změnu provedl: `GOOGLE_ADS_WEB_CLIENT` (rozhraní), `GOOGLE_ADS_API`, `GOOGLE_ADS_SCRIPTS`, `GOOGLE_ADS_AUTOMATED_RULE`, `GOOGLE_ADS_BULK_UPLOAD`, `GOOGLE_ADS_RECOMMENDATIONS`, `INTERNAL_TOOL` (nástroje na straně Googlu) a další v enumu. Reportuj klienta, ne odhad, kdo nebo proč: změna přes API může být nástroj agentury nebo skript. Změny z Google Ads Editoru se nevracejí vůbec, takže chybějící úprava neznamená, že ji nikdo neudělal. Opakující se vzorec den v týdnu + čas pod jedním uživatelem je plánovaná úloha, ne člověk.

## Okno není celý obraz

30denní export kampaně, která běží od jara, je výsek delší řady. Nedávné CPA se může výrazně lišit od CPA za celou dobu.

- **Zjisti, jak dlouho něco běží**, než budeš citovat jakékoli číslo efektivity. Když se liší, uveď nedávné i celkové.
- **Nesdružuj data přes změny konfigurace.** Pokud se uprostřed okna změnily nabídky, klíčová slova, rozpočet, reklamy nebo cílení, je to období několika zprůměrovaných experimentů.
- **Změny jen nabídek jsou zvláštní případ.** Znehodnotí srovnání ceny a objemu, ale otázky záměru a publika zůstanou čitelné.
- **Strategie nabídek ve fázi učení jsou nečitelné.** `primary_status = LEARNING` znamená: výkon neposuzuj a neoptimalizuj podle něj. Oprava ověřené poruchy (měření nefunguje, špatná URL) má i tak přednost; viz [audit-guardrails.md](audit-guardrails.md).

## Malá čísla

Většina falešných zjištění v malých účtech jsou chyby velikosti vzorku, které vypadají jako vhled. Skepse platí oběma směry: jedna konverze z jednoho kliku dokazuje stejně málo, jako nula konverzí z pěti kliků vyvrací.

Nula konverzí z N kliků vylučuje jen konverzní poměry rovné nebo vyšší než (95% jistota):

| Kliky | Vylučuje konverzní poměr ≥ | Co můžeš říct |
|---|---|---|
| 5 | 45 % | Nic. Nula je očekávaný výsledek |
| 10 | 26 % | Pořád nic užitečného |
| 30 | 10 % | Můžeš začít pochybovat o silném konverzním poměru |
| 50 | 6 % | Smysluplné pro vyhledávání s vysokým záměrem |
| 100 | 3 % | Podvýkon, pokud je konverzní poměr bodu zvratu nad 3 % |

Než označíš útratu za promrhanou, spočítej, jakým poměrem by musela konvertovat, aby stála za ponechání:

```
konverzní poměr bodu zvratu = CPC ÷ cílové CPA
```

Pokud je konverzní poměr bodu zvratu pod věrohodným rozpětím pro danou návštěvnost, dotaz neselhává, je neměřený. Pak odhadni, jak dlouho při současném objemu kliků potrvá čitelný vzorek. „Nech to běžet“ je poctivá odpověď jen s datem, kdy to opravdu budeš vědět. Při pěti klicích měsíčně je poctivá odpověď někdy taková, že to nebudeš vědět nikdy.

## Dokumenty popisují jeden den; účty se hýbou

Audity, stavové dokumenty a návrhy byly pravdivé v době sepsání. Každé výkonové číslo v nich je zastaralé, dokud ho znovu nestáhneš. Tvrzení, která se nejčastěji sebevědomě opakují („nula konverzí“, „promrhaná útrata“, „špatný záměr“), jsou přesně ta, která se mění. Nes datum s tvrzením: *podle auditu z 2.*

## Formulace zjištění

U každého tvrzení věz, čím je:

- **Ověřené**: staženo živě v této relaci, bez filtrů a sladěno s celkem
- **Odvozené**: vyvozeno z ověřených dat, může být chybné
- **Zastaralé**: z dokumentu, dřívější relace nebo od klienta, s připojeným datem

Zastaralá tvrzení drž mimo věty pro klienta, pokud nejsou takto označená.

**Test, než cokoli dorazí ke klientovi: dokáže to vyvrátit za minutu vlastním přístupem do účtu?** Má stejné reporty. Limity uveď sám jako první (poměr zveřejněných kliků, velikost vzorku, změny konfigurace). Nic to nestojí, protože by je stejně našel, a právě to dělá zbytek důvěryhodným.

Pokud se tvrzení týká landing page, otevři ji. Necharakterizuj stránku podle URL, stavového dokumentu nebo toho, co na ní podle klienta je. Vložené kalendáře a chatovací widgety se načítají přes JavaScript a ve statickém stažení se neukážou, takže jejich absence tam není důkaz.

Když klient zpochybní zjištění a má pravdu, přiznej podstatu jasně a jdi dál. Navrstvená odvolání stojí víc důvěryhodnosti než původní chyba.

## Závěry, které znějí správně

| Zní jako | Obvykle |
|---|---|
| „Tato kampaň má nula konverzí“ | Pravda v den, kdy byl dokument napsán |
| „Vyhledávací dotazy jsou balast“ | Vidíš ~40 % kliků |
| „Ta sestava má špatný záměr“ | Tak se *jmenuje*; klíčová slova říkají něco jiného |
| „Na těch dotazech promrháno X Kč“ | Pod jakoukoli čitelnou velikostí vzorku |
| „Konvertovalo to, takže dotaz funguje“ | Jedna konverze z jednoho kliku je šum |
| „Výkon v srpnu klesl“ | Ten měsíc se třikrát měnily nabídky |
| „Návštěvnost přistává na nové stránce“ | Zobrazují se dvě reklamy; jedna míří na starou stránku |
| „Přineslo to demo“ | Přineslo to konverzi; zkontroluj, jakou akci |
| „Jsou tam duplicitní kampaně“ | Vypršelé větve experimentů se základním názvem |
| „Minulé čtvrtletí na to nikdo nesáhl“ | Historie změn pokrývá jen 30 dní |
