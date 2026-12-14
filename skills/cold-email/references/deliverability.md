# Doručitelnost cold e-mailů

Ani nejlepší cold e-mail nic nezmůže, pokud skončí ve spamu. Doručitelnost se nastavuje před prvním odesláním a pak se hlídá každý týden. Tato reference pokrývá nastavení odesílání, pravidla poskytovatelů pošty, limity objemu, zahřívání, monitoring a to, kdy přestat.

Obsah: [pravidla poskytovatelů](#pravidla-googlu-yahoo-a-microsoftu) · [nastavení odesílání](#nastavení-odesílání) · [zahřívání](#zahřívání) · [samotný e-mail](#samotný-e-mail) · [ověření před odesláním](#ověř-před-odesláním) · [monitoring](#monitoring) · [pravidla pro zastavení](#pravidla-pro-zastavení-stop-loss) · [časté chyby](#časté-chyby) · [nástroje](#nástroje)

Každodenní provoz kampaní (přijímání schránek, denní limity, kapacita vůči počtu leadů, zaseknuté leady, doplňování a denní provozní kontrola) je v [sending-ops.md](sending-ops.md).
Čísla zde pocházejí převážně od dodavatelů odesílací infrastruktury a z vlastních pokynů poskytovatelů pošty. Poskytovatelé pošty mění vymáhání bez upozornění, takže údaje o objemech ber jako výchozí bod a rozhodovat nech vlastní testy umístění.

## Pravidla Googlu, Yahoo a Microsoftu

| Poskytovatel | Co vyžaduje | Vymáhání |
|----------|------------------|-------------|
| **Gmail** | SPF a DKIM pro všechny; pro hromadné odesílatele (zhruba 5 000+ zpráv denně na osobní Gmail) navíc DMARC, zarovnání, odhlášení jedním kliknutím u marketingové pošty a stížnosti na spam pod 0,3 % | Od listopadu 2025 dostává nevyhovující pošta trvalé odmítnutí místo dočasného odložení. Jakmile tě klasifikují jako hromadného odesílatele, status je trvalý |
| **Yahoo** | Odpovídá požadavkům Googlu | Od roku 2024 |
| **Microsoft** (Outlook.com, Hotmail, Live) | SPF, DKIM a DMARC pro odesílatele nad 5 000 zpráv denně | Od 5. května 2025 je nevyhovující pošta odmítnuta (`550 5.7.515`) |

Pravidla Googlu pro hromadné odesílatele platí pro poštu na osobní účty Gmail, ne na firemní adresy v Google Workspace. Cold program pod 5 000 zpráv denně technicky není „hromadný odesílatel“. Pravidla přesto dodržuj: popisují, co odměňuje každý filtr, a práh stížností platí pro všechny.

**Míra stížností:** drž stížnosti na spam pod 0,1 % a nikdy nedosáhni 0,3 %. Praktici uvádějí, že odesílání z Workspace se zhoršuje dávno před 0,3 %.

> V ČR: velká část firem i lidí používá Seznam.cz Email (u spotřebitelů běžně, u menších firem často). Seznam má vlastní filtry a postmaster; posílej z autentizovaných domén a testuj umístění i do schránek na seznam.cz.

## Nastavení odesílání

**Nikdy neposílej cold e-maily z primární domény.** Jedna špatná kampaň může poškodit doménu, na které závisejí tvoji zákazníci, faktury i obnovy hesel.

1. **Kup sekundární domény**, které jsou zjevně tvoje (`getacme.com`, `acmehq.com`, `tryacme.com`). Každou přesměruj na hlavní web.
2. **Autentizuj každou doménu:** SPF, DKIM a DMARC (začni na `p=none` s reportováním), zarovnané s doménou ve From. Vlastní doménu pro sledování přidej, jen pokud sleduješ kliknutí (viz Sledování níže).
3. **Vytvoř 2–3 schránky na doménu**, každou jako reálně působící osobu se jménem, fotkou a podpisem. Nikdy nepoužívej aliasy jedné schránky; Google i Microsoft to považují za zneužití svých podmínek.
4. **Kupuj schránky jen od řádně licencovaných tenantů.** Koncem roku 2025 Google údajně pozastavil velké množství přeprodávaných schránek Workspace postavených na vzdělávacích, neziskových nebo starých účtech. Levné „reseller“ schránky jsou v nejlepším případě na jedno použití.
5. **Kde to jde, slaď poskytovatele s adresáty.** Schránky hostované u Googlu pro publika na Google Workspace (většina startupů a SaaS), hostované u Microsoftu pro enterprise publika na Microsoft 365. Dodavatelé uvádějí lepší umístění do doručené pošty, když se obojí shoduje. Poštovního hostitele adresáta zjistíš z jeho MX záznamu.

### Výpočet objemu

| Nastavení | Výchozí bod |
|---------|----------------|
| Odeslání na schránku za den | 20–30 (hostované u Googlu); u Microsoftu testuj níž, provozovatelé v roce 2026 uvádějí od jednotek po desítky |
| Schránky na doménu | 2–3 |
| Denní objem | Schránky × odeslání na schránku |

Příklad: 500 odeslání denně ≈ 20 schránek po 25 ≈ 7–10 domén. Follow-upy se do denního objemu započítávají.

U malých programů platí přísnější výchozí hodnoty z [sending-ops.md](sending-ops.md): začni na 5–10 cold e-mailech na schránku, strop dej na 20 a celkový součet napříč kampaněmi drž nejvýš na počtu schránek × 10.
Plánuj rezervy. Měj 10–20 % domén navíc zahřátých a nečinných, aby šlo spálenou doménu vyměnit bez zastavení programu.

## Zahřívání

Nové schránky potřebují 3–4 týdny náběhu, než dosáhnou plného cold objemu:
- **Týdny 1–2:** jen zahřívání plus pár skutečných e-mailů lidem, kteří pravděpodobně odpovědí.
- **Týdny 3–4:** začni s cold odesíláním na 5–10 denně na schránku a postupně zvyšuj.
- **Potom:** nech na pozadí běžet lehké zahřívání.

Sítě pro zahřívání novým schránkám stále pomáhají, ale schránka, jejíž jediné zapojení tvoří zahřívací provoz, je rozpoznatelný vzorec. Skutečné odpovědi jsou nejsilnějším signálem reputace, což je další důvod psát e-maily, na které lidé odpovídají.

## Samotný e-mail

- **Prostý text.** Žádné obrázky, žádné HTML šablony, žádné přílohy.
- **Žádný odkaz v prvním e-mailu** a nejvýše jeden odkaz v dalších. Nikdy nepoužívej zkracovače odkazů.
- **Vypni sledování otevření.** Apple Mail Privacy Protection dělá z otevření nesmyslný údaj a samotný sledovací pixel je signálem spamu. Jedna velká datová sada odesílatele zjistila, že s vypnutým sledováním otevření se míra odpovědí zhruba zdvojnásobila. Měř raději odpovědi.
- **Vypni sledování kliknutí**, pokud ho nepotřebuješ, a pak jen s vlastní doménou pro sledování.
- **Pod zhruba 80 slov** v prvním e-mailu.
- **Obměňuj text.** Identická těla napříč tisíci odeslání vypadají jako hromadná pošta. Text specifický pro segment a skutečná personalizace to vyřeší přirozeně. Spintax nech jako poslední možnost.
- **Řádek pro odhlášení.** Řádek v prostém textu („Pokud to pro vás není relevantní, odpovězte ‚ne‘ a už se neozvu“) plus poštovní adresa v podpisu. CAN-SPAM vyžaduje obojí; v EU navíc Německo a Itálie vyžadují předchozí souhlas příjemce už se samotným odesláním. Viz compliance reference ve skillu prospecting.
- **V ČR:** zákon č. 480/2004 Sb. vyžaduje, aby obchodní sdělení bylo zřetelně označené, uvádělo odesílatele a obsahovalo platnou adresu pro bezplatné odmítnutí dalších sdělení. U neadresných firemních adres jde o šedou zónu, u spotřebitelů a jmenovitých osob bez souhlasu riskuješ pokutu.

## Ověř před odesláním

Bounce je nejrychlejší způsob, jak poškodit doménu. Drž ho pod 2 % na kampaň; pod 1 % je špička oboru. Jediný den s několika procenty bounce může u Googlu spustit prověrku.

- Ověř každý seznam před nahráním a znovu ověř cokoli staršího než zhruba týden.
- Pro domény typu catch-all měj stanovené pravidlo. Viz reference k získávání a obohacování dat ve skillu prospecting.
- Pozastav automaticky každou kampaň, jejíž míra bounce překročí 2 %.

## Monitoring

| Kontrola | Jak | Kdy |
|-------|-----|------|
| Umístění do doručené pošty | Seed testy (MailReach, GlockApps nebo vestavěný test tvého odesílacího nástroje) | Před každou novou kampaní a každý týden |
| Reputace domény | Google Postmaster Tools; Microsoft SNDS | Týdně |
| Míra bounce | Odesílací nástroj, podle kampaně a podle schránky | Denně |
| Stížnosti na spam | Postmaster Tools; odpovědi obsahující „spam“ nebo „stop“ | Týdně |
| Blocklisty | Kontrola blocklistů pro každou odesílací doménu | Týdně |
| Autentizace | Agregované reporty DMARC | Měsíčně |

## Pravidla pro zastavení (stop-loss)

Rozhodni o nich před spuštěním a vymáhej je automaticky, kde to nástroj umožňuje:

| Spouštěč | Akce |
|---------|--------|
| Míra bounce nad 2 % v kampani | Pozastav kampaň a znovu ověř seznam |
| Umístění do doručené pošty pod ~70 % u schránky nebo domény | Vyřaď ji z rotace, vrať do zahřívání, vyšetři příčinu |
| Stížnosti na spam se blíží 0,1 % | Pozastav, sniž objem, zreviduj cílení a text |
| Doména se objeví na velkém blocklistu | Přestaň z ní posílat; nech ji vyřadit z blocklistu nebo ji odstav |
| Míra lidských odpovědí pod ~1 % po 300+ odeslání nebo žádná pozitivní odpověď, když kohorta dokončí krok 2 | Zastav kampaň; cílení nebo nabídka je špatně a víc objemu to jen zhorší. Pravidla pro ponechání, prodloužení a ukončení viz [readout-and-sample-size.md](readout-and-sample-size.md) |
| Skóre zahřívání schránky pod 90 | Stáhni ji z kampaní a vrať do zahřívání |

## Časté chyby

- Odesílání z primární domény
- Nákup nejlevnějších reseller schránek a ztráta všech najednou
- Vynechání ověření, „protože to ověřil poskytovatel dat“
- Ponechané sledování otevření a optimalizace na číslo, které není skutečné
- Zvyšování objemu jako lék na nízkou míru odpovědí
- Spuštění zahřívání i cold odesílání v plném objemu od prvního dne

## Nástroje

| Úkol | Možnosti |
|-----|---------|
| Odesílání a rotace schránek | Instantly, Smartlead, lemlist, EmailBison, Salesforge |
| Zřízení domén a schránek | Inframail, Maildoso, Mailforge, Truelist Outbound (spravované domény, schránky a vyhrazená IP s vynuceným náběhem), Zapmail, nebo přímo Google Workspace a Microsoft 365 |
| Testy umístění | GlockApps, MailReach nebo vestavěný test tvého odesílacího nástroje (Instantly ho má) |
| Reputace | Google Postmaster Tools, Microsoft SNDS |
| Monitoring DMARC | EasyDMARC, dmarcian, Valimail |
| Ověření seznamů | Bouncer, MillionVerifier, NeverBounce, Truelist, ZeroBounce a další |

Návody k nastavení: [registr nástrojů](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md).
