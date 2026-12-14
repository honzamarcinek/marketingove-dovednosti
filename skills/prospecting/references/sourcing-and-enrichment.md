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
- Znovu do 7 dní před odesláním u každého dříve sestaveného seznamu. B2B data průběžně stárnou (odhady dodavatelů se pohybují kolem 2 % měsíčně a 20–30 % ročně).
- Kontakty v CRM ověřuj znovu každé čtvrtletí a vše starší než 30–60 dní před použitím.

**Co dělat s jednotlivými výsledky**

| Výsledek | Akce |
|--------|--------|
| Platný | Odeslat |
| Neplatný, jednorázový nebo spamová past | Trvale potlačit |
| Role adresa (info@, sales@) | Vyřadit z osobních sekvencí. V pořádku jen u místních firem, které ji zveřejňují jako hlavní kontakt |
| **Catch-all (accept-all)** | Viz níže |
| Neznámý | Jednou zkus později znovu; pokud je stále neznámý, neodesílej |

**Catch-all domény** přijímají poštu na jakoukoli adresu, takže základní ověření nepozná, zda daná osoba existuje. Tvoří velký podíl B2B domén (odhady dodavatelů 15–28 %). Řeš je pravidlem, ne odhadem:
1. **Vyhodnoť je** ověřovačem, který jde dál než SMTP kontrola (BounceBan, Scrubby, Truelist a další kombinují dodatečné signály). Některé ověřovače catch-all adresy jen označí jako „rizikové“.
2. **Catch-all adresy vyhodnocené jako platné posílej ze samostatných schránek s menším objemem**, aby špatná dávka nepoškodila tvé hlavní odesílání.
3. **Nevyhodnocené catch-all adresy posílej jen u účtů v Tieru 1**, kde účet za to riziko stojí, a bounce na této schránce pečlivě sleduj.

**Tvrdé limity:** drž bounce pod 2 % na kampaň (pod 1 % je špička) a nad touto hranicí automaticky pozastav. Viz referenci k doručitelnosti ve skillu cold-email.

## Seznam potlačených kontaktů

Veď jeden seznam potlačených kontaktů, synchronizovaný do všech nástrojů, které odesílají (e-mailový nástroj, nástroj pro LinkedIn, dialer, CRM), a kontroluj ho před každým odesláním:
- Odhlášení a odmítnutí z jakéhokoli kanálu
- Tvrdé bounce a neplatné adresy
- Současní zákazníci a otevřené obchody (outbound na ně je věc obchodního týmu)
- Konkurenti a partneři
- Lidé, kteří odpověděli „nemám zájem“, po dobu ochranné lhůty, kterou si zvolíš
- Žádosti o nekontaktování a žádosti o výmaz dat (v EU včetně námitek podle čl. 21 GDPR)

Klíčem jsou e-mail, URL na LinkedInu a telefonní číslo, aby člověk odstraněný v jednom kanálu zmizel ze všech.

## Původ dat

Každý kontakt nese: zdroj (poskytovatel nebo URL), datum sběru, právní základ u kontaktů z EU/UK (v ČR typicky oprávněný zájem s balančním testem) a datum a výsledek posledního ověření. To odpoví na otázku „odkud máte můj e-mail?“ a umožní vyřizovat žádosti o výmaz dat.
