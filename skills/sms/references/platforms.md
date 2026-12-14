# Přehled SMS platforem

Detailní rozbor hlavních platforem pro SMS marketing — funkce, ceny, podpora A2P 10DLC a způsoby integrace.

> Ceny jsou orientační a pravidelně se mění. Před rozhodnutím je vždy ověř na webu dodavatele.
>
> **Poznámka pro ČR**: většina platforem níže je postavená primárně pro americký trh (A2P 10DLC, short codes). Pro české odběratele ověř cenu SMS do české sítě, podporu alfanumerického odesílatele, příjem odpovědí (kvůli odhlášení přes STOP) a zpracování diakritiky. Alternativou jsou české SMS brány napojené přes API nebo SMS funkce v e-mailingových nástrojích, které už používáš (např. SmartEmailing, Ecomail — ověř aktuální nabídku).

---

## Klaviyo SMS

**Nejlepší pro**: D2C e-shopy, které už používají Klaviyo na e-maily.

### Klíčové funkce
- Nativní integrace s e-maily a segmentací v Klaviyu
- Sdílený profil odběratele napříč e-mailem + SMS
- Vestavěná registrace A2P 10DLC
- Editor flow sdílený s e-mailovými flow
- Podpora konverzačních (obousměrných) SMS

### Ceny
- Součást plánů Klaviya, účtuje se za SMS kredity
- USA: ~0,0075–0,015 USD za SMS; MMS ~0,04 USD
- Bezplatná úroveň: 150 SMS kreditů/měsíc u nižších e-mailových plánů

### Způsoby integrace
- Přímá integrace se Shopify, WooCommerce, BigCommerce, Magento
- API pro vlastní platformy
- Dostupný MCP server

### Compliance
- Registrace A2P 10DLC přímo v platformě
- Možnost zřídit toll-free a short code (short code přidá 1 000+ USD/měs.)
- Klidové hodiny vynucované podle časového pásma příjemce (nastavitelné)

### Na co si dát pozor
- Společné účtování e-mailu + SMS může u velkých databází rychle vyletět
- Short code je reálná režie; vyplatí se jen při 100K+ aktivních SMS odběratelích

---

## Postscript

**Nejlepší pro**: D2C značky postavené na Shopify, které chtějí nástroje specifické pro SMS a podporu při rozjezdu.

### Klíčové funkce
- Hluboká integrace se Shopify (nejhlubší ze všech SMS platforem)
- Silné automatizace pro opuštěný košík a opuštěné prohlížení
- AI Reply (automatické odpovědi natrénované na tónu značky)
- Konverzační SMS / živý operátor
- Publika tažená ze zákaznických dat Shopify

### Ceny
- Odstupňované plány: Starter (zdarma, 1K zpráv/měs.), Growth (100+ USD/měs.), Professional, Enterprise
- K tomu poplatek za odeslání: ~0,015 USD za SMS, ~0,04 USD za MMS

### Způsoby integrace
- Primárně Shopify; omezená podpora jiných platforem
- K dispozici API + webhooky

### Compliance
- A2P 10DLC řešené v platformě
- Silné nástroje pro compliance přihlášení (editor popupů, přihlášení klíčovým slovem)
- Vynucované klidové hodiny

### Na co si dát pozor
- Strmý nárůst ceny nad úrovní Starter
- Méně užitečné, pokud nejsi na Shopify

---

## Attentive

**Nejlepší pro**: Středně velké a enterprise D2C značky, které chtějí SMS jako plný servis.

### Klíčové funkce
- Plný servis: dedikovaný CSM, pomoc s copy, strategie
- Konverzační SMS ve velkém
- Prodej přes SMS s osobním asistentem (concierge)
- Silná analytika a atribuce
- Rozpoznání identity (párování anonymních návštěvníků webu s telefonními čísly)

### Ceny
- Individuální smlouvy; typicky 1K–10K+ USD/měs. + poplatky za odeslání
- Standardem jsou roční smlouvy
- Cenově dává smysl jen zřídka pod 50K SMS odběratelů

### Způsoby integrace
- Shopify, BigCommerce, Salesforce Commerce Cloud, vlastní řešení
- Robustní API

### Compliance
- Plně spravované A2P 10DLC
- Špičkové nástroje pro compliance a podpora při auditu
- Zřízení short code součástí většiny plánů

### Na co si dát pozor
- Smluvní podmínky tě mohou svázat na 12+ měsíců
- Pro začínající značky zbytečně velký kalibr

---

## Twilio

**Nejlepší pro**: Vlastní řešení, transakční SMS, B2B SaaS se SMS zabudovanými do produktu, vývojáře.

### Klíčové funkce
- Čisté SMS API
- Platba za odeslání, žádné poplatky za platformu
- Obrovské globální pokrytí (200+ zemí)
- Vedle toho Programmable Voice, WhatsApp Business, RCS
- Studio (vizuální editor flow) pro automatizaci bez kódu

### Ceny
- USA 10DLC SMS: 0,0079 USD za zprávu
- USA toll-free SMS: 0,0079 USD za zprávu
- USA short code SMS: 0,0079 USD za zprávu + pronájem 1 000 USD/měs.
- MMS: ~0,02 USD
- K tomu příplatky operátorů (~0,005 USD za US 10DLC)
- Registrace A2P 10DLC: ~15 USD za značku + 10 USD/měs. za kampaň

### Způsoby integrace
- API-first (REST + SDK pro Node, Python, Ruby, Go atd.)
- Žádné nativní integrace s e-shopy — postavíš si je sám

### Compliance
- Registrace A2P 10DLC v platformě, ale práci odvedeš ty
- TwilioSendGrid (samostatný produkt) řeší compliance na straně e-mailu
- Klidové hodiny a zpracování STOP/HELP musíš implementovat sám

### Na co si dát pozor
- Za compliance odpovídáš ty — nikdo tě nevede za ruku
- Žádná nativní segmentace, přehledy doručitelnosti ani marketingové rozhraní
- Nejlépe funguje v kombinaci s Customer.io, Segmentem nebo vlastní orchestrační vrstvou

---

## Brevo (dříve Sendinblue)

**Nejlepší pro**: Značky se sídlem v EU, kombinaci e-mail + SMS, malé firmy.

### Klíčové funkce
- E-mail + SMS + WhatsApp na jedné platformě
- Sídlo v EU, GDPR od základu
- Štědrá bezplatná úroveň pro e-mail; SMS za odeslání
- Flow marketingové automatizace
- Součástí je CRM
- Rozhraní i podpora dostupné pro evropské trhy; pro české odběratele jedna z nejsnazších voleb

### Ceny
- Bezplatná úroveň: 300 e-mailů/den; SMS za odeslání
- SMS do USA: ~0,015 USD za zprávu
- SMS v EU: liší se podle země, ~0,04–0,07 EUR

### Způsoby integrace
- Přímé integrace: Shopify, WooCommerce, WordPress, Magento
- API + Zapier
- Dostupný MCP server

### Compliance
- Vestavěné GDPR + ePrivacy
- A2P 10DLC pro USA (méně vyladěné než u specializovaných amerických platforem)

### Na co si dát pozor
- SMS funkce pro USA zaostávají za Klaviyem/Postscriptem
- Nejlepší, pokud cílíš primárně na EU nebo už Brevo používáš na e-maily

---

## SimpleTexting

**Nejlepší pro**: Malé firmy, firmy poskytující služby, jednoduché hromadné kampaně, nízký objem.

### Klíčové funkce
- Snadno použitelné rozhraní
- Přihlášení klíčovým slovem pro budování databáze „zdola“
- Vestavěné landing pages pro přihlášení
- Jednoduchá automatizace

### Ceny
- Plány od ~30 USD/měs. za 500 kreditů, dál rostou
- Pouze SMS v USA

### Způsoby integrace
- Zapier, Make, nativně pro několik aplikací
- API k dispozici, ale základní

### Compliance
- A2P 10DLC řešené
- Nástroje pro TCPA

### Na co si dát pozor
- Omezená hloubka automatizace oproti Klaviyu/Postscriptu
- Nejlepší pro nenáročné případy s nízkým objemem (posilovny, salony, reality)

---

## Plivo

**Nejlepší pro**: Vlastní SMS řešení, kde záleží na ceně za odeslání; API ve stylu Twilia za nižší cenu.

### Klíčové funkce
- Přímý konkurent Twilia s podobným rozsahem
- Powerpack pro hromadné odesílání se stálým odesílatelem napříč skupinou čísel
- A2P 10DLC řešené v platformě
- Vedle SMS i WhatsApp a hlas
- SDK pro hlavní jazyky

### Ceny
- USA 10DLC SMS: ~0,0055 USD/zprávu (typicky o 20–30 % levnější než Twilio)
- USA short code SMS: podobně + měsíční pronájem
- MMS: ~0,02 USD
- Pronájem telefonního čísla: ~0,80 USD/měs. lokální, ~1 USD/měs. toll-free

### Způsoby integrace
- API-first (REST + SDK)
- Žádné nativní integrace s e-shopy — postavíš si je sám

### Compliance
- A2P 10DLC spravované v platformě
- Technické zajištění compliance (STOP/HELP, klidové hodiny) je na tobě — stejný model jako u Twilia

### Na co si dát pozor
- Menší ekosystém než Twilio (méně doplňkových produktů, integrací, komunitních zdrojů)
- Nástroje pro WhatsApp jsou méně vyzrálé

---

## AudienceTap

**Nejlepší pro**: D2C značky, které chtějí kreativní nástroje postavené na AI nebo přihlášení přes QR kód na obalu jako hlavní akviziční kanál.

> Novější platforma — před rozhodnutím ověř aktuální funkce, ceny a rozsah API.

### Klíčové funkce
- SMS + e-mail na jedné platformě (podobný kombinovaný model jako Klaviyo)
- Generování kreativy pomocí AI (SMS texty, předměty e-mailů, varianty obrázků)
- Přihlášení přes QR kód na obalu: vkládací kartičky v zásilkách, které rozšiřují SMS databázi
- Integrace se Shopify, BigCommerce a headless commerce
- A2P 10DLC spravované v platformě
- Rozpoznání identity a segmentace

### Ceny
- Odstupňované podle počtu odběratelů + objemu odeslání
- Cena za odeslání srovnatelná s jinými D2C SMS platformami

### Způsoby integrace
- Přístup k API od úrovně Growth výš
- Přímé integrace s e-shopy
- Webhooky pro události

### Compliance
- A2P 10DLC řešené v platformě
- Nástroje pro TCPA — u velkých databází si před rozhodnutím ověř, jak obstojí v enterprise měřítku

### Na co si dát pozor
- Novější hráč — méně referenčních zákazníků, méně prověřený při vysokém objemu než zavedené platformy
- Některé funkce byly spuštěny nedávno — než se na ně spolehneš, ověř, co je GA a co beta

---

## Customer.io

**Nejlepší pro**: B2B SaaS, automatizaci podle chování, orchestraci více kanálů (e-mail + SMS + push).

### Klíčové funkce
- Spouštění SMS na základě produktových událostí (registrace, milník, riziko churnu)
- Výkonná segmentace publika
- Editor workflow
- Synchronizace dat v reálném čase přes API/webhooky

### Ceny
- Plány od ~150 USD/měs., rostou s počtem profilů
- SMS přes integraci s Twiliem nebo nativně (liší se)

### Způsoby integrace
- API-first
- Přímé integrace se Segmentem, Heapem, Mixpanelem atd.

### Compliance
- A2P 10DLC přes Twilio při použití nativní integrace
- Detailní správa odběrů/souhlasů

### Na co si dát pozor
- Méně přizpůsobené e-commerce než Klaviyo/Postscript
- Nejlepší pro product-led SaaS nebo aplikace s detailním trackováním událostí

---

## Rychlá tabulka pro výběr

| Stack / cíl | Doporučení | Proč |
|--------------|------------|-----|
| E-shop na Shopify, už používá Klaviyo | **Klaviyo SMS** | Jedna platforma, jeden profil odběratele |
| E-shop na Shopify, důraz primárně na SMS | **Postscript** | Nejhlubší Shopify + funkce specifické pro SMS |
| Středně velký e-shop, chce osobní podporu | **Attentive** | Tým s plným servisem + nástroje |
| Vlastní platforma, B2B SaaS, transakční zprávy | **Twilio** | API-first, plná kontrola |
| Vlastní řešení, citlivé na cenu | **Plivo** | Za odeslání o ~20–30 % levnější než Twilio |
| D2C, které chce AI kreativu nebo přihlášení přes QR na obalu | **AudienceTap** | Zaměřené na AI; přihlášení přes vkládací kartičky je unikátní |
| Malá firma v EU | **Brevo** | GDPR od základu, ceny přátelské pro EU |
| Malá firma s lokálními službami, jednoduché kampaně | **SimpleTexting** | Snadné rozhraní, nízká režie |
| Product-led SaaS s trackováním událostí | **Customer.io** | Spouštěče podle chování |
| Český e-shop (např. Shoptet), e-maily v českém nástroji | **SMS v SmartEmailingu/Ecomailu nebo česká SMS brána** | Česká čísla, alfanumerický odesílatel, jedna databáze se souhlasy (ověř aktuální funkce) |

---

## A2P 10DLC: co by měla tvoje platforma zvládnout

Ať zvolíš cokoli, ověř, že platforma zvládá:

- [ ] Registraci značky a kampaně u TCR
- [ ] Ukázkový text zpráv sladěný s tím, co skutečně posíláš
- [ ] Dokumentaci procesu přihlášení odeslanou operátorům
- [ ] Přehled o trust score (a cestu, jak ho zlepšit)
- [ ] Propustnost odpovídající velikosti databáze a frekvenci odesílání
- [ ] Zpracování klíčových slov STOP/HELP
- [ ] Klidové hodiny podle časového pásma příjemce
- [ ] Správu seznamu potlačených kontaktů
- [ ] Uchovávání záznamů o souhlasu s časovými razítky

Všechny hlavní platformy výše to zvládají. Twilio dělá práci na nejnižší úrovni a víc odpovědnosti přenáší na tebe.

Pro ČR navíc ověř: odhlašovací odkaz nebo STOP v každé obchodní SMS, evidenci souhlasů podle GDPR a správné zpracování (nebo odstranění) diakritiky.
