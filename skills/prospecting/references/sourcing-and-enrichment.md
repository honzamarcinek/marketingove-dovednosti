# Získávání, obohacení a ověření kontaktů

Jak získávat kontakty legitimně, doplňovat chybějící data, aniž bys platil dvakrát nebo věřil špatným datům, a ověřit každou adresu dřív, než se dostane do sekvence.

## Získávání bez scrapingu LinkedInu

Na LinkedInu jsou lidé a jeho scraping vede k žalobám (viz [compliance.md](compliance.md)). Funkční postup:

1. **Definuj publikum v Sales Navigatoru** (nebo ve vyhledávání LinkedInu): pozice, seniorita, velikost firmy, obor, geografie, nedávné změny zaměstnání, růst. To je výzkum, a ten je v pořádku.
2. **Kontakty stáhni z licencované databáze** se stejnými filtry: Apollo, ZoomInfo, poskytovatelé v Clay, Prospeo a podobní. Mají licenci data poskytovat a nesou doložený původ.
3. **LinkedIn používej ručně** u účtů v Tieru 1: potvrď, že člověk pořád zastává danou roli, přečti si jeho nedávné příspěvky, rozhodni, zda se spojit.

Další zdroje, které s LinkedInem nesouvisejí:

| Zdroj | Hodí se na | Poznámky |
|--------|----------|-------|
| Pracovní portály přes TheirStack nebo PredictLeads | Firmy, které nabírají v tvé oblasti | Prozradí i jejich nástroje |
| Katalogy a marketplacy | Úzce zaměřené seznamy: vývojáři v obchodech s aplikacemi, katalogy agentur, seznamy partnerů, kategorie recenzí softwaru | Zkontroluj podmínky každého webu; preferuj oficiální API nebo exporty |
| Stránky se zákazníky konkurence | Loga a případové studie | Veřejné, ale používej je jako účty, ne jako argument v nabídce („vidím, že používáte X“) |
| Google Places API | Seznamy místních a malých firem | Programová cesta v souladu s pravidly; viz compliance.md |
| ARES a obchodní rejstřík | České firmy: IČO, sídlo, statutáři, obor (CZ-NACE) | Oficiální veřejné registry, ARES má API; dotazuj se po jednotlivých subjektech; údaje o statutárech jsou osobní údaje (viz compliance.md) |
| GitHub | Vývojářské nástroje | Viz referenci pro větev SaaS |
| Hosté podcastů, řečníci na konferencích | Lídři, kteří veřejně vystupují | Zároveň hotový výzkumný materiál |
| AI nástroje na tvorbu seznamů (Exa Websets, Parallel FindAll) | Úzce zaměřené seznamy podle popisu v běžném jazyce („fintechy po kole Series A, které letos přidaly stránku s ceníkem“) | Přesné, ale neúplné. V jednom hodnocení z roku 2026 nejlepší nástroj našel zhruba pětinu možných shod, s vysokou přesností. Používej je pro hloubku, ne pro pokrytí |
| Aktory Apify | Strukturovaná data z webů bez API | Vybírej aktory pro veřejné weby, jejichž podmínky to povolují; nikdy pro LinkedIn |
| Lookalike | „Víc firem jako naši nejlepší zákazníci“ | Exa `find-similar`, Ocean.io nebo hledání podle vzorových záznamů ve tvé databázi |

## Obohacení: spouštěj poskytovatele v pořadí

Žádný poskytovatel nenajde všechny a ti, kteří najdou nejvíc, zároveň vracejí víc chybných dat. Standardní přístup je **waterfall**: dotazuj poskytovatele jednoho po druhém a zastav se u prvního spolehlivého výsledku.

1. **Poskytovatele seřaď podle přesnosti pro tvé ICP, pak podle pokrytí.** Nezávislá srovnání se dramaticky rozcházejí. Různé benchmarky z let 2025–26 uvádějí u stejných nástrojů míru nalezení kdekoli od 25 % do 87 % a ti, kdo nacházeli nejvíc, měli někdy čtyřnásobnou míru falešně pozitivních výsledků. Udělej si vlastní srovnávací test (níže).
2. **Zastav se u prvního výsledku, který projde ověřením.** Platit tři poskytovatele za stejný kontakt je nejčastější plýtvání.
3. **Nastav strop nákladů na kontakt** a zaznamenávej, který poskytovatel které pole vyplnil.
4. **Mobilní čísla jen pro Tier 1.** Jsou to nejdražší pole a mnohá z nich jsou osobní telefony (viz pravidla pro telefon v compliance.md). U evropských a britských čísel bývají lepší poskytovatelé s evropskými daty ověřenými lidmi.
5. **Výsledek obohacení drž ve svých datech, ne jen v nástroji na odesílání**, abys mohl později znovu ověřovat a odpovídat na žádosti subjektů údajů.

Pravidla přijetí pro jednotlivá pole, klíče cache a rozlišení chyb od skutečných neshod popisuje [enrichment-playbook.md](enrichment-playbook.md). Clay je běžný způsob, jak orchestrovat waterfall napříč mnoha poskytovateli. FullEnrich a podobné agregátory to dělají jedním voláním API. Vlastní řešení znamená volat API jednotlivých poskytovatelů postupně.

### Srovnávací test poskytovatelů

Než se zavážeš k poskytovateli nebo pořadí, otestuj je na vlastním ICP:
1. Vezmi 200 kontaktů, o kterých už víš, že jsou správné (zákazníci, nedávné rozhovory).
2. Odstraň e-maily a telefony a pak spusť každého kandidáta.
3. U každého spočítej: **nalezeno**, **správně**, **špatně** (sebejistá odpověď, která byla chybná), **cena za správný kontakt**.
4. Waterfall seřaď nejdřív podle nejmenšího počtu špatných odpovědí, pak podle ceny za správný kontakt.

Opakuj každé čtvrtletí, protože kvalita dat poskytovatelů se mění.

## Ověření

Každou adresu ověř dřív, než se dostane do sekvence. Je to nejlevnější ochrana reputace odesílatele.

**Kdy ověřovat**
- Při obohacení kontaktu.
- Těsně před nahráním, u každého seznamu. Pokud seznam ležel, ověř ho znovu do 7 dní před odesláním. B2B data průběžně stárnou (odhady dodavatelů se pohybují kolem 2 % měsíčně a 20–30 % ročně).
- Kontakty v CRM ověřuj znovu každé čtvrtletí a vše starší než 30–60 dní před použitím.

Konkurenty, nevhodné persony, záznamy „nekontaktovat“ a duplicity vyřaď **před** ověřením, abys neplatil kredity za leady, které stejně zahodíš (viz [list-sizing-and-refill.md](list-sizing-and-refill.md)).
**Co dělat s jednotlivými výsledky**

| Výsledek | Akce |
|--------|--------|
| Platný | Odeslat |
| Neplatný, jednorázový nebo spamová past | Trvale potlačit |
| Role adresa (info@, hello@, sales@, obchod@) | V osobních sekvencích ve výchozím stavu vynech. Zařaď ji jen po výslovném souhlasu pro konkrétní kampaň. Obvyklou výjimkou jsou místní firmy, které ji zveřejňují jako hlavní kontakt |
| **Catch-all (accept-all)** | Hlubší kontrola, pak výchozí pravidlo níže |
| Neznámý | Jednou zkus později znovu; pokud je stále neznámý, neodesílej |

**Catch-all domény** přijímají poštu na jakoukoli adresu, takže základní ověření nepozná, zda daná osoba existuje. Tvoří velký podíl B2B domén (odhady dodavatelů 15–28 %) a mnohem větší u publika zakladatelů a agentur, kde převládá Google Workspace. V jednom takovém seznamu s 54 adresami jich standardní kontrola označila jako accept-all 36. Rozhodnutí o catch-all může velikost seznamu změnit víc než cokoli jiného.

**Výchozí pravidlo pro catch-all** (použij ho, pokud si uživatel nezvolí něco rizikovějšího):
1. **Nech jen nejjistější výsledky**: platné adresy a accept-all adresy, které hlubší kontrola vyhodnotí jako platné.
2. **Hlubší kontrolu pusť jen na výsledky accept-all**, ne na celý seznam. Hlubší kontrola používá ověřovač, který jde dál než SMTP kontrola (BounceBan, Scrubby, strategie Enhanced v Truelistu a další kombinují dodatečné signály). Některé ověřovače catch-all adresy jen označí jako „rizikové“. Ve výše uvedeném seznamu 54 adres hlubší kontrola vyhodnotila 26 z 36 jako platné, 7 jako neplatné a 3 zůstaly accept-all. Bez ní by dvě třetiny seznamu skončily v koši, nebo by se posílaly naslepo.
3. **Co zůstane accept-all** i po hlubší kontrole, vyřaď. Posílej to, jen když s tím uživatel výslovně souhlasí, a pak jen u účtů v Tieru 1, ze samostatných schránek s menším objemem a s pečlivým sledováním bounců.

S tímto pravidlem měla jedna sada kampaní tří značek 11 bounců na asi 3 700 odeslání (0,29 %).

**Odhad kreditů na ověření.** Hlubší kontrola stojí víc než standardní (v jednom nastavení 3 kredity za adresu; ceník svého ověřovače si ověř). Odhad udělej, než ji spustíš:

```text
kredity = velikost seznamu × 1 (standardní kontrola) + počet accept-all × cena hlubší kontroly
kredity na odeslatelný lead = kredity ÷ (platné + vyhodnocené jako platné)
```

U seznamu s 54 adresami při 1 kreditu za standardní kontrolu: 54 + 36 × 3 = 162 kreditů, z toho 108 šlo na hlubší kontrolu a koupilo 26 odeslatelných leadů, asi 4 kredity za každý. Cenu určuje podíl výsledků accept-all, takže ho před ověřením celého seznamu odhadni z malého vzorku publika. Pokud hlubší kontrola stojí na jeden vyhodnocený lead víc než získání nového, získej raději další.

**Tvrdé limity:** drž bounce pod 2 % na kampaň (pod 1 % je špička) a nad touto hranicí automaticky pozastav. Viz referenci k doručitelnosti ve skillu cold-email.

### Po nahrání: past zaseknutého ověření

I ověřený seznam se může v odesílacím nástroji zaseknout. Nahrání 70 ověřených leadů do nástroje se zapnutým vlastním ověřováním je převedlo do stavu čekání, který se nikdy nevyřešil, a nic se neodeslalo.

- Když už je seznam ověřený, **nahrávej s vypnutým vlastním ověřováním odesílacího nástroje**.
- **Po nahrání zkontroluj v odesílacím nástroji vzorek**: otevři pár leadů a ověř, že mají stav aktivní (ne čekající nebo ověřovaný) a že jsou v kampani naplánované.
- Když leady uvíznou v čekání, místo čekání je odstraň a nahraj znovu s vypnutým ověřováním v nástroji.
## Seznam potlačených kontaktů

Veď jeden seznam potlačených kontaktů, synchronizovaný do všech nástrojů, které odesílají (e-mailový nástroj, nástroj pro LinkedIn, dialer, CRM), a kontroluj ho před každým odesláním:
- Odhlášení a odmítnutí z jakéhokoli kanálu
- Tvrdé bounce a neplatné adresy
- Současní zákazníci a otevřené obchody (outbound na ně je věc obchodního týmu)
- Konkurenti a partneři
- Lidé, kteří odpověděli „nemám zájem“, po dobu ochranné lhůty, kterou si zvolíš
- Žádosti o nekontaktování a žádosti o výmaz dat (v EU včetně námitek podle čl. 21 GDPR)

Klíčem jsou e-mail, URL na LinkedInu a telefonní číslo, aby člověk odstraněný v jednom kanálu zmizel ze všech.

**Seznam „nekontaktovat“.** Konkurenti, agentury a každý, kdo řekl ne, patří na seznam „nekontaktovat“, který kontroluješ před každým nahráním, nejen před odesláním. Odhlášení z odesílacího nástroje do něj pravidelně exportuj (aspoň před každým nahráním), aby se odhlášení z jedné kampaně nebo značky promítlo do dalšího seznamu.

**Před každým nahráním odstraň duplicity** v tomto pořadí:
1. Odesílací pracovní prostor (všichni, kdo už v něm v nějaké kampani jsou)
2. Blocklist a seznam „nekontaktovat“
3. Předchozí kampaně včetně ukončených
4. Každá sesterská značka, která sdílí pracovní prostor nebo stejné publikum

Pak nech **jeden kontakt na firmu a kampaň**, aby dva lidé z jedné firmy nedostávali tutéž sekvenci ve stejné dny.

## Původ dat

Každý kontakt nese: zdroj (poskytovatel nebo URL), datum sběru, právní základ u kontaktů z EU/UK (v ČR typicky oprávněný zájem s balančním testem) a datum a výsledek posledního ověření. To odpoví na otázku „odkud máte můj e-mail?“ a umožní vyřizovat žádosti o výmaz dat.
