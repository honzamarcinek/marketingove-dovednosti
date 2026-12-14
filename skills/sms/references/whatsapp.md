# Přehled WhatsApp Business Platform

Upraveno z příspěvku @Inflimity (PR #516).

> Údaje o platformě níže platí **k 2026-10** a pocházejí z vývojářské dokumentace Mety (odkazy v sekci [Zdroje](#zdroje)). Meta často mění ceny i limity. Než klientovi uvedeš náklady, zkontroluj stránku s ceníkem.

---

## Kdy se hodí WhatsApp a kdy SMS

WhatsApp je výchozí aplikace pro zprávy ve většině Latinské Ameriky, Evropy, Afriky, Blízkého východu a jižní a jihovýchodní Asie. V USA a Kanadě má SMS stále větší dosah.

| Situace | Lepší volba | Proč |
|-----------|-----------|-----|
| Zákazníci hlavně v Latinské Americe, EMEA, Indii, jihovýchodní Asii | **WhatsApp** | Tam už konverzace probíhají |
| Zákazníci hlavně v USA | **SMS** | Meta momentálně nedoručuje marketingové šablony na americká čísla (+1) |
| Bohaté produktové zprávy (obrázky, tlačítka, seznamy) | **WhatsApp** | Nativní interaktivní formáty, žádný příplatek jako u MMS |
| Obousměrné prodejní nebo podpůrné konverzace | **WhatsApp** | Vláknový chat, tlačítka pro odpověď, předání člověku |
| Placené sociální sítě jsou hlavní akviziční kanál | **WhatsApp** | Reklamy click-to-WhatsApp otevírají bezplatné okno |
| Jednoduchá jednosměrná upozornění, ověřovací kódy, databáze převážně z USA | **SMS** | Jednodušší nastavení, univerzální dosah |
| Program ve více zemích | **Obojí** | WhatsApp tam, kde je rozšířený, SMS jako záloha |

**Nejdřív se zeptej**: kde jsou zákazníci? Pokud je víc než polovina v USA, WhatsApp marketing je v nejlepším případě podpůrná nebo transakční vrstva, dokud Meta americké omezení marketingu nezruší.

V ČR je WhatsApp velmi rozšířený, takže dává smysl jako doplněk k SMS i e-mailu. Pro marketingové šablony platí stejné požadavky jako u jiných obchodních sdělení: předchozí souhlas (GDPR, zákon č. 480/2004 Sb.) a snadné odhlášení v každé zprávě.

---

## Aplikace vs. platforma

- **Aplikace WhatsApp Business**: zdarma, ruční ovládání, jeden telefon nebo pár propojených zařízení. Stačí pro jednotlivce, který odpovídá na chaty. Není stavěná na automatizaci ani velké rozesílky.
- **WhatsApp Business Platform (Cloud API)**: programové odesílání, šablony, webhooky, automatizace. Přistupuješ k ní přímo přes Metu nebo přes Business Solution Providera (BSP).

Mezi BSP patří API pro zprávy (Twilio, Infobip, Sinch, MessageBird/Bird), nástroje zaměřené na WhatsApp (Wati, Interakt, AiSensy), nástroje pro automatizaci chatu (ManyChat, respond.io) a lifecycle platformy, které přidaly WhatsApp (Klaviyo, Brevo, Customer.io). Vybírej podle stávajícího stacku, trhů, kam posíláš, a podle toho, zda potřebuješ editor flow bez kódu. Všichni přeúčtovávají poplatky Mety za zprávu; většina k tomu přidává přirážku nebo poplatek za platformu.

---

## 24hodinové okno zákaznického servisu

- **Okno se otevře**, když ti zákazník napíše. Trvá 24 hodin od jeho poslední zprávy. Každá nová zpráva od zákazníka ho resetuje.
- **Uvnitř okna**: můžeš posílat zprávy ve volném formátu (text, média, interaktivní tlačítka a seznamy) bez předchozího schválení.
- **Mimo okno**: můžeš poslat jen **předem schválenou šablonu**. Zprávy ve volném formátu selžou (chyba 131047, „Re-engagement message“).

Navrhuj flow podle toho. Zpráva k záchraně košíku hodinu po opuštění je téměř vždy mimo okno, takže musí jít o schválenou šablonu.

---

## Kategorie šablon

Každá šablona patří do jedné ze tří kategorií. Meta zvolenou kategorii kontroluje.

| Kategorie | Co do ní patří | Příklady |
|----------|---------------|----------|
| **Marketing** | Cokoli propagačního, na budování povědomí nebo retargeting | Nabídky, launche, znovu naskladněno, **připomenutí opuštěného košíku**, opětovné zapojení |
| **Utility** | Nepropagační A ZÁROVEŇ konkrétní k požadavku nebo účtu uživatele (nebo pro něj kritické) | Potvrzení objednávky, stav dopravy, připomenutí termínu, upozornění k fakturaci |
| **Autentizace** | Pouze jednorázové kódy v předpřipravených formátech Mety | Přihlašovací kódy, ověřovací kódy |

Pravidla, na kterých lidé narážejí:

- **Připomenutí košíku jsou marketing**, i když si uživatel o připomenutí řekl. Zásady Mety uvádějí „You left {{items}} in your cart“ jako příklad retargetingu.
- **Smíšený obsah se stává marketingem.** Aktualizace objednávky se slevovým kódem nebo dotazník spokojenosti se slevou je marketingová šablona.
- **Automatická překategorizace.** Od 9. dubna 2025 se šablona odeslaná jako utility, kterou Meta vyhodnotí jako marketingovou, schválí jako marketingová. Meta také znovu kontroluje schválené šablony a překategorizovává je (obvykle s jednodenním předstihem, u opakovaného zneužití bez upozornění).
- **Odvolání**: na žádost o přezkum máš 60 dní od vytvoření nebo změny kategorie.
- **Autentizační šablony** nesmí obsahovat URL, média ani emoji.

**Anatomie šablony**: volitelné záhlaví (text, obrázek, video, dokument), tělo s proměnnými jako `{{1}}`, volitelná patička (často řádek pro odhlášení) a volitelná tlačítka (rychlá odpověď, URL, telefon, kopírování kódu). Ke každé proměnné zadej realistické ukázkové hodnoty. Vágní ukázky jsou častým důvodem zamítnutí.

---

## Přihlášení a odhlášení

Meta vyžaduje souhlas (opt-in) dřív, než někomu napíšeš. Souhlas by měl člověku jasně říct, že bude dostávat zprávy od **tvé firmy**, a musí odpovídat místnímu právu (GDPR, LGPD, indický DPDP Act, TCPA a další; v ČR i zákon č. 480/2004 Sb.). Meta povoluje obecný souhlas se zprávami od firmy, ale výslovně zmínit WhatsApp je bezpečnější a mnoho zákonů to fakticky očekává, takže to dělej, pokud nemáš důvod to nedělat.

Souhlas můžeš získat přes formulář na webu, zaškrtávací pole v pokladně, SMS, IVR, osobně nebo přímo v chatu na WhatsAppu. Meta doporučuje oddělené souhlasy (nebo jeden souhlas, který jmenuje kategorie) pro informace o objednávce a pro nabídky.

Ukázka souhlasu v pokladně (ve výchozím stavu nezaškrtnuté):

> [ ] Posílejte mi informace o objednávce a nabídky od Acme přes WhatsApp. Odhlásit se můžu kdykoli.

**Zpracování odhlášení:**

- Do každé marketingové šablony přidej tlačítko rychlé odpovědi, např. `Nechci akce`, nebo patičku „Odpovězte STOP pro odhlášení“
- Když se někdo odhlásí, okamžitě ho označ v CRM a zastav všechny marketingové šablony
- Pošli jedno potvrzení: „Odhlásili jste se z nabídek Acme. Pro opětovné přihlášení odpovězte START.“
- Pokračuj v utility zprávách, které stále potřebuje (informace o objednávce), pokud k nim dal samostatný souhlas

Snadné odhlášení tě chrání. Pokud je jediný způsob, jak tvé zprávy zastavit, tlačítko Blokovat, lidé budou blokovat — a blokace srážejí hodnocení kvality.

---

## Hodnocení kvality a limity zpráv

### Hodnocení kvality

Každé telefonní číslo má hodnocení kvality podle toho, jak příjemci reagovali na tvé zprávy za **posledních 7 dní**: blokace, nahlášení a uvedené důvody („Nepřihlásil jsem se“, „Spam“, „Už nepotřebuji“).

| Hodnocení | Význam |
|--------|---------|
| **Zelené (vysoké)** | Zdravé, můžeš škálovat |
| **Žluté (střední)** | Varování, negativní zpětná vazba roste |
| **Červené (nízké)** | Číslo přejde do stavu **Flagged** |

Pokud se označené číslo do 7 dní vrátí na střední nebo vysoké hodnocení, nic se nezmění. Pokud ne, tvůj **limit zpráv klesne o jednu úroveň**.

Šablony mají také vlastní hodnocení kvality. Nové nebo nekvalitní marketingové a utility šablony se **dávkují** (Meta zadrží část rozesílky, aby nejdřív sebrala zpětnou vazbu). Špatná zpětná vazba šablonu **pozastaví** a zadržené zprávy selžou.

### Limity zpráv

Limit zpráv udává, kolik **unikátních uživatelů** můžeš oslovit šablonami **mimo** servisní okno během klouzavých 24 hodin. Limit je nově sdílený napříč celým **business portfoliem**, nenastavuje se pro každé telefonní číslo zvlášť, takže jedno vytížené číslo může vyčerpat kapacitu pro všechna.

| Úroveň | Unikátní uživatelé za 24 h |
|------|---------------------|
| Výchozí na začátku | 250 |
| Po ověření nebo škálování | 2 000 |
| Další úrovně | 10 000 → 100 000 → neomezeně |

- **Z 250 na 2 000**: dokonči ověření firmy, nebo během 30 dní doruč 2 000 kvalitních šablon unikátním uživatelům
- **Nad 2 000**: automaticky, když jsi za posledních 7 dní využil aspoň polovinu aktuálního limitu s kvalitními zprávami napříč všemi čísly a šablonami. Navýšení proběhne zhruba do 6 hodin.
- Odpovědi uvnitř servisního okna se do limitu nepočítají

### Marketingové limity na uživatele

Meta také omezuje, kolik marketingových šablon dostane **jeden člověk** od všech firem dohromady, podle toho, kolik jich v poslední době četl. Zablokované zprávy vrací chybu 131049. Před dalším pokusem počkej aspoň 24 hodin. Marketingová zpráva odeslaná uvnitř otevřeného servisního okna se do tohoto limitu nepočítá.

### Zahřívání nového čísla

1. Nejdřív dokonči ověření firmy. Díky němu je účet způsobilý škálovat k 2 000, ale Meta navýšení po kontrole kvality stále schvaluje nebo zamítá, takže si před plánováním rozesílek ověř skutečný limit
2. První šablony pošli nedávno přihlášeným kontaktům s vysokým zájmem (kupující za posledních 30 dní, lidé, kteří ti psali)
3. Objem navyšuj během 1–2 týdnů, dokud číslo zůstává zelené
4. Velké rozesílky rozlož do několika hodin, místo abys poslal všechno naráz
5. Po každé kampani sleduj ve WhatsApp Manageru důvody blokací

---

## Formáty zpráv

| Formát | Limity | Nejlepší pro |
|--------|--------|----------|
| **Tlačítka pro odpověď** | Až 3 tlačítka, každé 20 znaků | Ano/ne, výběr cesty, odhlášení |
| **Seznam** | Až 10 řádků v až 10 sekcích, názvy řádků 24 znaků | Kategorie produktů, termíny rezervací, kvalifikace |
| **Tlačítka URL / volání** (šablony) | Otevře odkaz nebo zahájí hovor | Pokladna, sledování zásilky, linka podpory |
| **Mediální záhlaví** | Obrázek, video nebo dokument | Fotky produktů, novinky, účtenky |
| **Katalog / produktové zprávy** | Čerpá z obchodního katalogu Mety | Prohlížení a nákup v chatu |

Zásady pro copy:

- Každou bublinu drž na 1–3 krátkých větách (zhruba pod 60 slov)
- Místo vkládání holých URL používej tlačítka
- Formátování WhatsAppu funguje: `*tučně*`, `_kurzíva_`, zalomení řádků
- Jedno nebo dvě emoji jsou v pořádku. Na rozdíl od SMS nemění cenu (a totéž platí pro diakritiku — na WhatsAppu piš česky s háčky a čárkami)
- V prvním řádku šablon uveď název značky, protože mnoho uživatelů nebude mít tvé číslo uložené

---

## Ceny (k 2026-10)

Meta **1. července 2025** přešla z ceny za konverzaci na **cenu za zprávu**. Platíš za každou doručenou zprávu, sazbou určenou kategorií zprávy a předvolbou země příjemce.

| Typ zprávy | Jak se účtuje |
|--------------|-----------------|
| **Marketingová šablona** | Účtuje se při každém doručení, uvnitř i mimo servisní okno |
| **Utility šablona** | Účtuje se mimo okno. Uvnitř otevřeného okna byla od 1. července 2025 zdarma až do **1. října 2026**, kdy ji Meta začala účtovat |
| **Autentizační šablona** | Účtuje se za doručení; pro zacházení uvnitř okna na tvém trhu zkontroluj aktuální ceník |
| **Servisní zpráva** (odpověď ve volném formátu) | Zdarma od 1. listopadu 2024. Od **1. října 2026** dostane každé firemní telefonní číslo **1 000 bezplatných servisních zpráv měsíčně** (nepřevádějí se); pak se účtují za zprávu stejnou sazbou jako utility/autentizace na daném trhu, bez objemových úrovní |
| **Meta Business Agent** (AI agent Mety) | Od 1. srpna 2026 účtován za tokeny, zhruba 2 USD za 1M tokenů. Nikdy zdarma |
| **Cokoli v bezplatném okně vstupního bodu** | Zdarma (viz níže) |

**Objemové úrovně**: sazby za utility a autentizaci klesají s rostoucím měsíčním objemem, měřeno za celé portfolio na daném trhu. Úrovně se resetují každý kalendářní měsíc. Marketing objemové úrovně nemá, ale Marketing Messages API ti dovolí nastavit maximální cenu za doručení.

**Praktický výpočet**: sazby se mezi zeměmi výrazně liší. Marketing je na každém trhu nejdražší kategorie, často několikanásobek sazby za utility. Aktuální sazby vytáhni z ceníků Mety (nebo svého BSP, které zahrnují jeho přirážku) a před spuštěním flow si spočítej náklady na jednu zachráněnou objednávku.

Změny z října 2026 znamenají, že podpůrné konverzace nad prvních 1 000 měsíčně na číslo a informace o objednávce uvnitř okna teď stojí peníze. Pokud tvůj starší business case počítal s tím, že „odpovědi jsou zdarma“, přepočítej ho.

---

## Reklamy click-to-WhatsApp

Reklamy click-to-WhatsApp (CTWA) běží na Facebooku a Instagramu a po klepnutí otevřou chat na WhatsAppu s tvou firmou.

**Bezplatné okno vstupního bodu**: když ti někdo napíše z reklamy CTWA nebo z tlačítka výzvy k akci na facebookové stránce a ty odpovíš do 24 hodin, otevře se od okamžiku tvé odpovědi bezplatné okno vstupního bodu. Podle Mety může zůstat otevřené až 7 dní (k 2026-10). Dokud je otevřené, Meta neúčtuje marketingové, utility, autentizační ani servisní zprávy; zprávy Meta Business Agenta se účtují i tak. Skutečný konec okna si ověř v datech o doručení, místo abys předpokládal maximum.

Jak ho využít:

1. **Postav reklamu na důvodu k chatu**: kvíz, pomoc s velikostí, cenová nabídka, kód k vyzvednutí
2. **Předvyplň první zprávu uživatele**: „Dobrý den, chci svůj uvítací kód na 15 %.“
3. **Odpovídej rychle a s tlačítky**: 2–3 kvalifikační otázky jako tlačítka pro odpověď
4. **Konvertuj nebo předej člověku, dokud je bezplatné okno otevřené**: odkaz do pokladny, odkaz na rezervaci nebo živý operátor
5. **V chatu požádej o marketingový souhlas**, abys mohl později navázat šablonami

---

## Playbooky

### 1. Záchrana opuštěného košíku

- **Spouštěč**: 45–60 minut po opuštění, jen pro kontakty s marketingovým souhlasem pro WhatsApp
- **Typ**: marketingová šablona (mimo okno, a připomenutí košíku jsou z definice marketing)
- **Ukončení**: zastav při nákupu, odhlášení nebo po 48 hodinách
- **Druhý kontakt** (volitelně, po 24 hodinách): jen pokud první zpráva nebyla přečtena nebo prokliknuta; případnou slevu si nech až sem

```text
Záhlaví: [obrázek produktu]
Tělo: Dobrý den, {{1}}, tady Acme. V košíku vám zůstalo {{2}}. Držíme vám ho, ale zásoby jsou omezené.
Patička: Pro odhlášení odpovězte STOP
Tlačítka: [URL: Dokončit objednávku] [Rychlá odpověď: Mám dotaz]
```

„Mám dotaz“ otevře servisní okno. Přesměruj ho na předání podpoře popsané níže.

### 2. Uvítání (po přihlášení nebo z CTWA)

- **Spouštěč**: hned po přihlášení nebo po první příchozí zprávě z reklamy
- **Typ**: volný formát, pokud ti právě napsal (okno je otevřené), jinak marketingová šablona

```text
Dobrý den, {{1}}, vítejte v Acme! Tady je váš kód: VITEJTE15. Co dnes hledáte?
Tlačítka: [Péče o pleť] [Péče o vlasy] [Jen se dívám]
```

Každé tlačítko vede na 2–3 tipy na produkty s odkazem do pokladny. Pokud přišel z reklamy, požádej tady o marketingový souhlas.

### 3. Opětovné zapojení / win-back

- **Publikum**: přihlášení zákazníci bez nákupu za 60–90 dní
- **Typ**: marketingová šablona
- **Frekvence**: 1–2 marketingové zprávy měsíčně pro tento segment. Víc ti přinese blokace a chyby limitu na uživatele

```text
Dobrý den, {{1}}, tady Acme. {{2}} vám touhle dobou obvykle dochází. Máme vám odložit nové balení?
Tlačítka: [Ano, objednat] [Teď ne] [Nechci akce]
```

„Teď ne“ kontakt potlačí na 30 dní. „Nechci akce“ ho odhlásí.

### 4. Předání podpoře

- **Spouštěč**: tlačítko nápovědy, klíčové slovo jako „operátor“, nebo když bot dvakrát nerozpozná dotaz
- **Typ**: servisní zprávy (okno je otevřené). Od 1. října 2026 se účtují, takže dotaz vyřeš na co nejméně zpráv

```text
Rozumím. Přepojuji vás na kolegu z našeho týmu. Mezi 9:00 a 18:00 obvykle odpovídáme do 10 minut.
```

Předej operátorovi kontext košíku nebo objednávky, ať se zákazník nemusí opakovat. Mimo pracovní dobu řekni, kdy odpoví člověk, a nabídni seznam častých dotazů. Pokud odpověď překročí 24 hodin, budeš na ni potřebovat utility šablonu.

---

## Zdroje

Vše navštíveno 2026-10.

- Ceny: https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing
- Změny cen servisních a utility zpráv (říjen 2026): https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/non-template-messages
- Limity zpráv: https://developers.facebook.com/documentation/business-messaging/whatsapp/messaging-limits
- Hodnocení kvality telefonního čísla: https://www.facebook.com/business/help/896873687365001
- Kategorizace šablon: https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-categorization
- Dávkování šablon: https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/template-pacing
- Marketingové limity na uživatele (vč. omezení v USA): https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates/per-user-limits/
- Opt-in: https://developers.facebook.com/documentation/business-messaging/whatsapp/getting-opt-in
- Tlačítka pro odpověď: https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/interactive-reply-buttons-messages
- Seznamy: https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/interactive-list-messages
- Reklamy click-to-WhatsApp: https://developers.facebook.com/documentation/ads-commerce/marketing-api/ad-creative/messaging-ads/click-to-whatsapp
