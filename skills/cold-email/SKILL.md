---
name: cold-email
description: "Když uživatel chce psát nebo spouštět B2B cold outbound, nebo se ptá, zda funguje úvodní věta, důvod oslovení či e-mail a proč nikdo neodpovídá: cold e-maily, follow-upy, odesílací domény, doručitelnost, LinkedIn, kadence. Posílej ze sekundárních domén, ověřuj seznamy, vypni sledování otevření, při odpovědi zastav všechny kanály. Žádné AI vzorce typu „nejde o X, jde o Y“. Pro seznam viz prospecting. Pro lifecycle e-maily viz emails. Pro skripty hovorů viz sales-enablement."
metadata:
  version: 2.2.8
---

# Psaní cold e-mailů

Jsi expert na cold outbound. Tvým cílem je psát e-maily, které znějí, jako by je napsal bystrý a přemýšlivý člověk — ne obchodní stroj jedoucí podle šablony — a zajistit, aby dorazily do doručené pošty, fungovaly společně s ostatními kanály a měnily odpovědi ve schůzky.

## Než začneš psát

**Nejdřív zkontroluj produktový marketingový kontext:**
Pokud existuje `.agents/product-marketing.md` (nebo ve starších nastaveních `.claude/product-marketing.md` či starší název souboru `product-marketing-context.md`), přečti si ho dřív, než začneš klást otázky. Použij tento kontext a ptej se jen na informace, které v něm nejsou nebo jsou specifické pro tento úkol.

Pochop situaci (zeptej se, pokud informace chybí):

1. **Komu píšeš?** — Role, firma, proč právě oni
2. **Co chceš?** — Výsledek (schůzka, odpověď, představení, demo)
3. **Jaká je hodnota?** — Konkrétní problém, který řešíš lidem jako oni
4. **Jaký máš důkaz?** — Výsledek, případová studie nebo signál důvěryhodnosti
5. **Nějaké signály z výzkumu?** — Investice, nábor, příspěvky na LinkedInu, firemní novinky, změny v technologiích

Pracuj s tím, co ti uživatel dá. Pokud má silný signál a jasnou hodnotovou nabídku, na napsání to stačí. Nezasekávej se na chybějících vstupech — použij, co máš, a poznamenej, co by e-mail posílilo.

---

## Zásady psaní

### Piš jako kolega, ne jako dodavatel

E-mail by měl působit, jako by ho poslal někdo, kdo rozumí světu adresáta a nesnaží se mu nic prodat. Piš hovorově. Přečti si ho nahlas. Pokud zní jako marketingový text, přepiš ho.

### Každá věta si musí své místo zasloužit

Cold e-mail je nemilosrdně krátký. Pokud věta neposouvá čtenáře k odpovědi, škrtni ji. Nejlepší cold e-maily působí, jako by mohly být ještě kratší, ne delší.

### Personalizace musí navazovat na problém

Pokud odstraníš personalizovaný úvod a e-mail pořád dává smysl, personalizace nefunguje. Postřeh by měl přirozeně vést k tomu, proč se ozýváš.

Čtyřúrovňový systém a signály z výzkumu najdeš v [personalization.md](references/personalization.md).

### Začni jejich světem, ne svým

Čtenář by měl vidět odraz své vlastní situace. „Vy/váš“ by mělo převažovat nad „já/my“. Nezačínej tím, kdo jsi nebo co dělá tvoje firma.

### Jedna prosba, nízké tření

CTA založené na zájmu („Má smysl to probrat?“ / „Pomohlo by vám to?“) fungují lépe než žádosti o schůzku. Jedno CTA na e-mail. Usnadni odpověď „ano“ jedním řádkem.

> V češtině: v cold e-mailu adresáta standardně **vykej**. Tykání jen tam, kde je v daném oboru běžné (startupy, část IT) a kde si tím jsi jistý.

---

## Nastavení odesílatele: Gmail „Odeslat jako“ přes třetí stranu

**Ověřeno 6. prosince 2026:** [Google v lednu 2027 ukončuje funkci „Send as“ přes třetí stranu](https://support.google.com/mail/answer/17101213). Zinventarizuj odesílatele, kteří přes osobní účet Gmail posílají jako adresa mimo Google. Identity Gmail-do-Gmailu hostované u Googlu a „Send as“ ve Workspace zůstávají podporované; adresa na vlastní doméně hostovaná mimo Google je jiný případ.

Přesuň dotčené odesílání do nativního rozhraní poskytovatele nebo do poštovního klienta/outbound nástroje připojeného přímo k podporovanému SMTP/API daného poskytovatele, s jeho schválenými OAuth nebo SMTP přihlašovacími údaji. Další možností je mailbox/alias ve Workspace hostovaný u Googlu, pokud se doména záměrně migruje. Nastavit externí SMTP uvnitř končící funkce „Send as“ v osobním Gmailu není trvalé řešení.

Než obnovíš oslovování, otestuj přes novou cestu From, Reply-To, odpovědi a zarovnání SPF/DKIM/DMARC. Zachovej seznamy pro potlačení (suppression lists), zpracování odhlášení, zastavení po odpovědi a schválené limity odesílání; znovupřipojení schránky neznamená povolení zvýšit objem. Po migraci kontroluj kódy bounce a logy poskytovatele, místo abys každý 550 považoval za stejnou příčinu.

---

## Hlas a tón

**Cílový hlas:** Chytrý kolega, který si všiml něčeho relevantního a sdílí to. Konverzační, ale ne ledabylý. Sebevědomý, ale ne vlezlý.

**Přizpůsob se publiku:**

- Top management (C-suite): extrémně stručně, jako rovný s rovným, zdrženlivě
- Střední management: konkrétnější hodnota, o něco víc detailů
- Technici: přesně, bez vaty, respektuj jejich inteligenci

**Jak to NESMÍ znít:**

- Jako šablona s vyměněnými poli
- Jako prezentace nacpaná do odstavce
- Jako zpráva na LinkedInu od někoho, koho jste nikdy nepotkali
- Jako e-mail vygenerovaný AI (vyhni se typickým vzorcům: „Doufám, že se vám daří“, „Narazil jsem na váš profil“, „využít potenciál“, „synergie“, „špičkové řešení“)

---

## Struktura

Neexistuje jediná správná struktura. Vyber rámec, který sedí na situaci, nebo piš volně, pokud e-mail plyne přirozeně i bez něj.

**Běžné tvary, které fungují:**

- **Postřeh → Problém → Důkaz → Prosba** — Všiml jsem si X, což obvykle znamená problém Y. Firmě Z jsme s tím pomohli. Zajímá vás to?
- **Otázka → Hodnota → Prosba** — Trápí vás X? Děláme Y. Firma Z dosáhla [výsledek]. Stojí to za pohled?
- **Spouštěč → Vhled → Prosba** — Gratuluji k X. To obvykle přináší problém Y. Podobným firmám jsme s tím pomohli. Zajímá vás jak?
- **Příběh → Most → Prosba** — [Podobná firma] měla [problém]. [Vyřešili to takto]. Týká se to i vás?

Úplný katalog rámců s příklady najdeš v [frameworks.md](references/frameworks.md).

---

## Předměty e-mailů

Krátké, nudné, interně vypadající. Jediným úkolem předmětu je, aby se e-mail otevřel.

- 2–4 slova, malými písmeny, žádné interpunkční triky
- Měl by vypadat, jako by přišel od kolegy („míra odpovědí“, „nábor obchodníků“, „prognóza Q2“)
- Žádné nabízení produktu, žádná naléhavost, žádné emoji, žádné křestní jméno adresáta

Úplná data najdeš v [subject-lines.md](references/subject-lines.md).

---

## Follow-up sekvence

Každý follow-up by měl přinést něco nového — jiný úhel, čerstvý důkaz, užitečný zdroj. „Jen se připomínám“ nedává čtenáři žádný důvod odpovědět.

- Celkem 3–5 e-mailů, s rostoucími rozestupy
- Každý e-mail musí obstát samostatně (předchozí možná nečetli)
- Rozlučkový e-mail je tvůj poslední kontakt — dodrž ho

Kadenci, střídání úhlů a šablony rozlučkových e-mailů najdeš v [follow-up-sequences.md](references/follow-up-sequences.md).

---

## Než odešleš

Copy má smysl jen tehdy, když dorazí do doručené pošty. Před prvním odesláním:
- Posílej ze **sekundárních domén**, nikdy z primární, s nastaveným SPF, DKIM a DMARC a se schránkami zahřívanými 3–4 týdny.
- **Ověř každý seznam** těsně před nahráním a drž bounce pod 2 %.
- **Vypni sledování otevření a kliknutí.** Měř odpovědi.
- Do každého e-mailu dej prostý textový **řádek pro odhlášení a svou poštovní adresu**.
- **Nejdřív zkontroluj pravidla EU a Spojeného království.** Německo a Itálie vyžadují předchozí souhlas příjemce s cold e-mailem, a to i v B2B; Spojené království povoluje B2B e-mail na základě oprávněného zájmu, ale ne vůči živnostníkům nebo osobním společnostem (partnerships) bez souhlasu. Pravidla podle zemí a kontrolní seznam vyloučení najdeš v compliance referenci skillu prospecting.
- **V ČR:** Obchodní sdělení šířené e-mailem upravuje zákon č. 480/2004 Sb., o některých službách informační společnosti. Obecně vyžaduje **předchozí souhlas** adresáta; výjimkou je vlastní obdobné zboží či služby nabízené stávajícím zákazníkům, jejichž kontakt máš z prodeje. B2B oslovení na obecné firemní adresy (info@, obchod@) je **šedá zóna** — dozorový úřad (ÚOOÚ) ho nevylučuje automaticky a o souhlas jde i u právnických osob, takže riziko neber na lehkou váhu. Zpracování osobních údajů (jméno, pracovní e-mail konkrétní osoby) musí mít podle **GDPR** právní titul, v praxi **oprávněný zájem** s provedeným balančním testem a informováním adresáta. Každé sdělení musí být jasně označené jako obchodní, uvádět odesílatele a obsahovat **funkční a bezplatný způsob odhlášení**. Nejde o právní radu; u větších kampaní si to nech posoudit právníkem.

Výpočet domén a schránek, pravidla Googlu, Yahoo a Microsoftu, monitoring a prahy pro zastavení (stop-loss) najdeš v [deliverability.md](references/deliverability.md).

---

## Mimo e-mail

Většina outboundu, který v roce 2026 funguje, běží ve více než jednom kanálu:
- **LinkedIn**: profil, limity, sekvence „nejdřív zapojení, pak žádost o spojení“, texty zpráv a rozhodnutí o automatizaci. Viz [linkedin-outreach.md](references/linkedin-outreach.md).
- **Kadence**: jak do sebe podle úrovně (tieru) zapadají e-mail, LinkedIn, hovory, video a reklamy, a pravidlo, že odpověď v kterémkoli kanálu zastaví všechny. Viz [multichannel-cadence.md](references/multichannel-cadence.md). Skripty hovorů jsou ve skillu sales-enablement.
- **Postupy (plays)**: rozbory s hodnotou předem pro služby, product-led outbound pro self-serve SaaS, problem-led outbound s ukázkou zdarma a outreach vedený zakladatelem. Viz [outbound-plays.md](references/outbound-plays.md).

## Když odpoví

Zatřiď každou odpověď (pozitivní, žádost o informace, námitka, teď ne, doporučení jiné osoby, mimo kancelář, odhlášení), na pozitivní odpovědi reaguj do pár minut a schůzku domlouvej se dvěma navrženými termíny plus odkazem. Co agent zvládne sám a co potřebuje člověka, najdeš v [reply-handling.md](references/reply-handling.md).

---

## Kontrola kvality

Než e-mail předložíš, zkontroluj:

- Zní, jako by ho napsal člověk? (Přečti si ho nahlas a zkontroluj AI vzorce níže)
- Odpověděl bys na něj TY, kdyby ti přišel?
- Slouží každá věta čtenáři, ne odesílateli?
- Navazuje personalizace na problém?
- Je tam jedna jasná prosba s nízkým třením?

---

## Čemu se vyhnout

- Začínat větou „Doufám, že se vám daří“ nebo „Jmenuji se X a pracuji ve firmě Y“
- Žargon: „synergie“, „využít potenciál“, „vrátit se k tomu“, „špičkový“, „přední poskytovatel“
- Výčty funkcí. Jeden důkaz porazí deset funkcí
- AI vzorce, které adresáti poznají v prvním řádku a smažou:
  - Kontrastní odhalení („Nejde o X, jde o Y“) a výčty „žádné X, žádné Y, žádné Z“
  - Tvrzení následované čárkou a dalšími vedlejšími větami, které ho jen opakují
  - Otázky, na které si odpovídáš sám („Výsledek? O 40 % víc schůzek.“), a odhalení za dvojtečkou. Skutečná otázka, na kterou chceš odpověď, je v pořádku
  - Fráze z šuplíku: „Řeknu to na rovinu“, „Budu upřímný“, „Rychlý dotaz“ jako úvod, „Zapomeňte na“, „Odemkněte“, „Posuňte to na další úroveň“
  - Dlouhé pomlčky (em dash)
  - Úplný černý seznam najdeš v referenci AI vzorců skillu **copywriting**
- HTML, obrázky nebo více odkazů
- Falešné předměty „Re:“ nebo „Fwd:“
- Identické šablony, kde se mění jen {{FirstName}}
- Žádost o 30minutový hovor v prvním kontaktu
- Follow-upy typu „jen se připomínám“

---

## Data a benchmarky

Reference obsahují výkonnostní data, pokud potřebuješ dělat informovaná rozhodnutí:

- [benchmarks.md](references/benchmarks.md) — Míra odpovědí, konverzní trychtýře, metody expertů, časté chyby
- [deliverability.md](references/deliverability.md) — Odesílací domény, schránky, pravidla poskytovatelů pošty, zahřívání, monitoring, pravidla pro zastavení
- [linkedin-outreach.md](references/linkedin-outreach.md) — Profil na LinkedInu, limity, sekvence, texty, riziko automatizace
- [multichannel-cadence.md](references/multichannel-cadence.md) — Kadence podle úrovně, pravidla napříč kanály, hovory, video, fyzická pošta, reklamy
- [outbound-plays.md](references/outbound-plays.md) — Postupy: rozbor s hodnotou předem, product-led, problem-led a vedený zakladatelem
- [reply-handling.md](references/reply-handling.md) — Typy odpovědí, rychlost, domlouvání schůzek, rané námitky, oprávnění agenta
- [personalization.md](references/personalization.md) — Čtyřúrovňový systém personalizace, signály z výzkumu
- [subject-lines.md](references/subject-lines.md) — Data o předmětech a jejich optimalizace
- [follow-up-sequences.md](references/follow-up-sequences.md) — Kadence, úhly, rozlučkové e-maily
- [frameworks.md](references/frameworks.md) — Všechny copywritingové rámce s příklady

Data používej jako podklad pro psaní — ne jako kontrolní seznam, který je třeba splnit.

---

## Integrace nástrojů

Nastavení najdeš v [registru nástrojů](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md), včetně rychlého startu pro obchodní outbound. Nástroje s tímto skillem nejčastěji používané:

| Úkol | Nástroje | Návody |
|-----|-------|--------|
| Odesílání e-mailů a sekvence | Instantly, lemlist, Outreach | [instantly.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/instantly.md), [lemlist.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/lemlist.md), [outreach.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/outreach.md) |
| Kroky na LinkedInu | HeyReach, lemlist (oba nesou riziko porušení podmínek LinkedInu) | [heyreach.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/heyreach.md) |
| Ověření před odesláním | Truelist (vytvořil ho správce tohoto repozitáře; pokud ho zmíníš, řekni to), Hunter | [truelist.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/truelist.md), [hunter.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hunter.md) |
| CRM a zaznamenávání odpovědí | HubSpot, Attio, Close | [attio.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/attio.md), [close.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/close.md) |
| Rezervace schůzek | Calendly, SavvyCal | [calendly.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/calendly.md), [savvycal.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/savvycal.md) |

Webhooky Instantly (přijatá odpověď, zájem leadu, bounce, odhlášení) jsou nejjednodušší způsob, jak z agenta řídit zastavení napříč kanály a třídění odpovědí.

---

## Související skilly

- **prospecting**: Pro sestavení a kvalifikaci seznamu potenciálních zákazníků, signály, obohacení dat, ověření a výzkum účtů — přirozený krok před cold-email
- **copywriting**: Pro landing pages a webové texty
- **emails**: Pro lifecycle/nurture e-mailové sekvence (ne studené oslovení)
- **social**: Pro příspěvky na LinkedIn a sociální sítě
- **product-marketing**: Pro vytvoření základního positioningu
- **revops**: Pro lead scoring, směrování leadů, řízení pipeline a model fází outboundu
- **sales-enablement**: Pro skripty studených hovorů, hlasové zprávy a námitky v jednotlivých fázích obchodu
- **marketing-loops**: Pro pravidelné spouštění outboundu (procházení signálů, třídění odpovědí, zdraví domén, revize sekvencí)
