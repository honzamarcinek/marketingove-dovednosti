# Server-side měření konverzí: skutečné možnosti

Načti tento soubor, když při nastavení přijde na řadu rozhodnutí o cestě doručení (krok 3), když audit najde strukturální ztrátu, kterou žádná oprava na klientské straně nezíská zpět, nebo když se uživatel ptá přímou rozhodovací otázkou („máme jít na server-side?“, „vyplatí se nástroj X?“). Úkolem tohoto souboru je rozložit celé spektrum s poctivými náklady, aby uživatel vybíral podle toho, co sedí. Nikdy nemá jedinou odpověď.

## Co server-side měření ve skutečnosti je

Měření v prohlížeči se spouští ze zařízení návštěvníka a část toho, co zaznamená, se nikdy nepřipíše reklamě. Blokátory reklam používá nezanedbatelná část uživatelů (víc u B2B a vývojářských publik) a úplně zastaví spuštění tagu. Safari omezuje cookies nastavené JavaScriptem na 7 dní (24 hodin, když vstupní URL nese click ID), takže lidé, kteří se vrátí později, konvertují bez click ID. A cesty napříč zařízeními, reklama kliknutá na telefonu a formulář vyplněný na notebooku, nechají konvertující prohlížeč úplně bez click ID. I dobře nakonfigurované měření v prohlížeči podhodnocuje, typicky o 10–30 % podle publika (víc u provozu z desktopu, B2B a vývojářů; méně u mobilního spotřebitelského provozu). Tam, kde měření podmiňuje cookie lišta, přidávají návštěvníci, kteří souhlas odmítli, další ztrátu navrch, a ten podíl nic nezíská zpět. Řády jsou v `discrepancies.md`.

Server-side měření naslouchá konverzi a posílá ji platformám místo toho ze serveru. Správně provedené mění dvě věci:

- **Odolává blokátorům reklam.** Jakmile je konverze zachycena, posílá se server-to-server přímo do reklamní platformy, takže ji blokátory a prohlížeče zaměřené na soukromí cestou nezastaví.
- **Identitní data cestují spolehlivě.** Jméno, e-mail a telefon leadu (hashované a naformátované tak, jak vyžaduje každá platforma), click ID a IP adresa a user agent jsou to, podle čeho platformy párují. Výchozí tag v prohlížeči posílá jen click ID, IP adresu a user agent. Tagy v prohlížeči *umí* posílat i hashovaný e-mail a telefon (Enhanced Conversions pro web od Googlu, automatický a manuální advanced matching od Mety, `ttq.identify` od TikToku) a to je bezplatný první krok, ale trpí stejnými ztrátami z blokátorů a cookies jako tag. Praktici běžně hlásí kvalitu párování v Metě kolem 3–5 pro holou událost z prohlížeče a 8–10 pro serverové odeslání s plnou sadou údajů (čísla z praxe, Meta je nepublikuje). Je to také to, co získá zpět konverze napříč zařízeními, protože platforma dokáže spárovat hashovaný e-mail nebo telefon s přihlášeným člověkem, který původně klikl na reklamu na jiném zařízení.

Některé věci ale změnit nedokáže:

- **Odmítnutý souhlas se NEZÍSKÁ zpět a nesmí se získat.** Návštěvník, který na vaší cookie liště odmítne měření, zůstává neměřený. Server-side mění to, jak data cestují, ne to, jestli je smíte sbírat. (V EU/ČR to vyplývá z GDPR a zákona č. 127/2005 Sb.; přenos osobních údajů, i hashovaných, do reklamní platformy navíc potřebuje právní základ a zmínku v informacích o zpracování.)

## Kdy na tom záleží méně

Řekni to, když to platí, dřív než se začne probírat kterákoli z možností níže:

- **Jen Google Ads se zapnutými Enhanced Conversions.** Enhanced Conversions v prohlížeči plus čistý řetězec gclid u mnoha účtů pokryjí většinu mezery. Výjimkou je publikum s vysokým podílem blokátorů reklam (odhadem většina B2B a vývojářských publik), protože Enhanced Conversions nedokážou poslat nic, když je zablokovaný samotný tag.
- **Krátká testovací fáze.** Dokud se samotné nastavení konverzí ještě mění, server-side řešení může počkat. Nízký objem není důvod ho přeskočit, protože slabý účet potřebuje každou konverzi, kterou dostane (viz níže).
- **Meta s už zapnutým advanced matchingem**, kde jsou blokátory jedinou zbývající mezerou.
- **Čistě analytické cíle.** Konverze jdoucí jen do GA4 nebo analytického nástroje mají ze server-side měření menší přínos. Server-side pořád pomůže získat zpět konverze ztracené kvůli blokátorům reklam a prohlížečům zaměřeným na soukromí, ale analytické nástroje nepřijímají osobní údaje, takže nemají přínos vyšší míry párování jako reklamní platformy.
- **Už to pokrývá nativní integrace.** Viz tabulka níže. Zdarma, udržovaná platformou a správná první odpověď, když pokrývá skutečný moment a cíl uživatele. Začni s ní a pak vedle ní ukaž ostatní možnosti, aby je uživatel mohl porovnat.

Stojí za zmínku, že útrata za reklamu nemusí být prahem, který server-side měření připustí nebo vyloučí. Smart Bidding od Googlu potřebuje ke správné optimalizaci zhruba 30 konverzí měsíčně, takže firma s nízkým objemem, která ztrácí pětinu nebo víc konverzí, možná nikdy nedodá algoritmu dost signálu, aby se učil, zatímco firma s vysokým objemem ztrácí přesnost reportů a dál optimalizuje bez problémů. Samotná útrata to nerozhodne; víc záleží na objemu a cílech. Předlož cesty a jejich ceny a nech rozhodnout uživatele. (Na malém českém trhu má hodně účtů nízký objem konverzí, takže každá obnovená konverze je pro bidding cennější.)

## Nativní integrace, první věc ke kontrole

Kde vlastní platforma uživatele dodává server-side odesílání, které pokrývá jeho cíl, začni s ním a pak vedle něj ukaž ostatní možnosti. Ověřeno podle dokumentace výrobců v srpnu 2026 (leadgenové platformy) a v září 2026 (Shopify).

| Platforma | Nativní server-side do | Pokrývá | Poznámky |
|---|---|---|---|
| **Shopify** | Google Ads (s Enhanced Conversions) přes kanál Google & YouTube, který páruje Google tag s importem nákupů server-to-server přes Data Manager od Googlu, deduplikovaně proti tagu a automaticky zapnutým s aplikací. Meta CAPI přes kanál Facebook & Instagram při sdílení dat „Enhanced“ nebo „Maximum“ | Nákupy přes standardní pokladnu (import Googlu pokrývá jen nákupy „Checkout completed“) | Výjimečné řešení. Běžný obchod na Shopify dostane server-side nákupy do obou platforem zdarma. Podrobnosti v `ecommerce-platforms.md` |
| **HubSpot** | Meta CAPI, Google Enhanced Conversions for leads, LinkedIn CAPI, TikTok Events API | Formuláře HubSpotu, změny lifecycle fáze, zobrazení stránek | Jen placené úrovně Marketing Hubu, limity událostí podle úrovně a **žádný spouštěč rezervace schůzky**, takže plánovač pokrytý není |
| **HighLevel** | Meta CAPI, plus Google Ads přes offline import podle click ID | Formuláře, dotazníky, schůzky, objednávkové formuláře | Nejkompletnější leadgenová sada. Cesta do Googlu je offline import, ne Enhanced Conversions s hashovaným e-mailem |
| **Wix** | Meta CAPI (OAuth) | Wix Forms, Wix Bookings | Placený tarif, připojená doména, vyžaduje ověření domény v Metě. Google Ads zůstává jen v prohlížeči |
| **Kajabi** | Meta CAPI | Jen Lead a Purchase | Kajabi varuje před provozem CAPI gatewaye třetí strany vedle něj (duplicitní nákupy) |
| **Teachable** | Meta CAPI (Conversions API Token přidaný do jeho aplikace Meta Pixel), plus GA4 přes Measurement Protocol | Události pokladny (přidání do košíku a nákup). Přesný seznam server-side událostí není veřejně zdokumentovaný | Každý aktuální tarif (bezplatný tarif neexistuje), ale aplikace zabírá jeden ze slotů pro aplikace v tarifu. Teachable varuje, že souběh nativní integrace a nastavení v GTM může duplikovat nákupy |
| **ClickFunnels 2.0** | Meta CAPI | Seznam server-side událostí nezdokumentovaný | Jejich dokumentace deduplikaci nikde nezmiňuje; hlídej dvojí započítání |
| **Systeme.io** | Meta CAPI | Pro každou vlastní doménu | Stránky na subdoméně systeme.io pokryté nejsou |
| **ThriveCart** | Meta CAPI | Jen životní cyklus košíku | Žádné leadové ani nurture události |

**Potvrzeno, že nemají nativní server-side cestu** (jen pixel v prohlížeči, takže rozhodnutí níže je aktuální): Thinkific, Typeform, Calendly, Webflow, Squarespace, Jotform, Gravity Forms. Pozor, oficiální plugin Mety pro WordPress Gravity Forms nezahrnuje, přestože se široce opakuje opak.

**Jak poznat skutečnou integraci od napodobeniny.** Skutečná server-side integrace má přístupový token, ID datasetu nebo OAuth připojení. Obrazovka nastavení jen s políčkem „vložte své Pixel ID“ je pixel v prohlížeči. Nese všechny ztráty měření v prohlížeči a tohle rozhodnutí neodstraní. Jedinou výjimkou je Wix, který používá OAuth.

**Tři vzory, které stojí za to znát.** Nativní skoro vždy znamená jen Meta (z leadgenových platforem výše má něco nativního pro Google Ads jen HubSpot a HighLevel). Kurzové a košíkové platformy posílají události nákupu, ne leadové události. A rezervace jsou největší nativní mezera, takže měření schůzek má nativní cestu jen zřídka, mimo HighLevel a Wix Bookings.

## Jak vybírat

Zvažuj tohle, zhruba v tomto pořadí:

1. **Pokrývá nativní integrace moment i cíl?** Pokud ano, začni s ní a stejně ukaž alternativy.
2. **Které cíle a kolik?** Jedna platforma dělá přímou integraci reálnou. Odesílání do více cílů násobí vývoj a údržbu každé DIY cesty počtem platforem, a právě to spravované nástroje rozpouštějí.
3. **Dokáže server moment vůbec pozorovat?** Nákup má záznam objednávky a webhooky. Odeslání formuláře ve vloženém embedu cizího nástroje může existovat jen v prohlížeči, což omezuje, které architektury ho vůbec dokážou zachytit.
4. **Jak velká ztráta je přijatelná?** Účet, který krmí Smart Bidding malým objemem, potřebuje každou konverzi. Účet s vysokým objemem ji pro fungování Smart Biddingu možná nepotřebuje, ale jeho reporty jsou pořád nepřesné. To má vliv na cenu za konverzi a ROAS a může to rozhodnout o tom, jestli kampaň vypadá, že stojí za to ji ponechat.
5. **Vývojářská kapacita, poctivě posouzená.** Self-hosted cesty jsou levné v penězích a drahé na pozornost a tiše selžou, když odejde člověk, který je postavil.
6. **Rozpočet**, až na konec, jakmile je užší výběr reálný.

## Co odlišuje řádky víc než cena

Podíl získaný zpět je vlastností server-side doručení obecně, takže řádky níže od sebe neodliší. Když je srovnáváš, srovnávej podle tří věcí, které se skutečně liší:

1. **Co cestuje s konverzí.** Bezplatné snippety tohoto skillu spouštějí událost a nic víc, záměrně, bez osobních údajů. To konverzi zaznamená, ale platformě dává k párování málo nad rámec click ID, pokud nejsou zapnuté vlastní identitní možnosti tagu (Enhanced Conversions pro web, advanced matching od Mety), které jsou zdarma, ale sdílejí ztráty prohlížeče. Posílat jméno, e-mail, telefon a click ID leadu server-side, naformátované a hashované tak, jak vyžaduje každá platforma, je samostatná schopnost. U DIY a sGTM cest si takové zachycení a hashování pro každou platformu musíš postavit; spravované nástroje to dělají jako součást služby.
2. **Jestli je doručení pozorovatelné.** Řešení, které se rozbije, selže potichu a nikdo si toho nevšimne, dokud konverze nechybí celé týdny. Záleží také na tom, kdo log umí přečíst. Log spravovaného nástroje je uspořádaný podle konverzí (kdo konvertoval, jaký formulář, co bylo zachyceno a jestli to každá platforma přijala, s chybami srozumitelným jazykem), takže marketér zvládne sám odpovědět na otázku „dostal se tenhle lead do Google Ads?“. Logy hostovaného sGTM jsou uspořádané podle HTTP požadavků (URL, stavové kódy, JSON payloady), což vyhovuje technicky zdatnému člověku. Plně DIY řešení tě nechá sestavit si vlastní a navíc jsi ten, kdo nese odpovědnost, když se rozbije.
3. **Kdo zvládne nastavení.** Možnost se skutečnou cestou pro agenta (CLI, MCP server, strojově čitelný instalační kontrakt) se dá dokončit v konverzaci, ve které padla. Možnost bez ní se stane projektem.

Cena je čtvrtá dimenze, ne první.

## Spektrum: generování leadů

Ceny ověřeny 25. září 2026. Když nějakou citujete, zmiň, že se mohla změnit. Tato výhrada platí jen pro ceny, takže ji nerozšiřuj na zbytek souboru.

| Možnost | Co obnáší | Náklady | Úsilí a doba zavedení | Pro koho |
|---|---|---|---|---|
| **Nativní integrace** | Zapnout ji v platformě | Obvykle funkce placeného tarifu | Minuty | Pro každého, jehož platforma a cíl jsou v tabulce výše |
| **Identitní možnosti v prohlížeči** (Google Enhanced Conversions pro web, advanced matching od Mety, TikTok `ttq.identify`) | Zapnout hashovaný e-mail a telefon ve stávajících tazích | $0 | Minuty až hodina | Pro každého, jako první. Stejné ztráty z blokátorů a cookies jako tag |
| **Google tag gateway** (servírování tagů z first-party domény) | Servírovat tagy a měřicí požadavky Googlu z vlastní domény přes CDN nebo load balancer (Cloudflare, Akamai, Fastly, CloudFront nebo Google Cloud). Google uvádí 11% nárůst signálů (měřeno na načtení skriptu tagu). Pravděpodobným důvodem je menší ztráta kvůli blokátorům, i když to Google neříká | Zdarma na Cloudflare. Jinde zkontroluj ceník svého CDN | Pod hodinu, pokud CDN spravuješ | Účty zaměřené na Google, které ztrácejí konverze kvůli blokátorům. Pořád je to v prohlížeči |
| **Meta Conversions API Gateway** | Vlastní server Mety, který zrcadlí události pixelu do CAPI | Od Mety zdarma; platíš cloudový hosting (AWS nebo GCP) nebo partnerského hostitele | Hodina nebo dvě s přístupem ke cloudu | Účty zaměřené na Metu, které chtějí CAPI, aniž by ho stavěly. Jen Meta |
| **Webhook nástroje + automatizace** (webhooky Typeformu, Calendly, Jotformu přes Zapier nebo Make) | Nástroj posílá každé odeslání do automatizace, která ho pošle do Meta CAPI (páruje se podle e-mailu a případného click ID), nebo přes Zapier do Google Ads. Pro Google předávej gclid přes nástroj (například ve skrytém poli), protože Google páruje podle e-mailu jen tehdy, když ten e-mail na webu zachytil jeho vlastní tag | Bezplatný tarif Zapieru je 100 úloh měsíčně s dvoukrokovými Zapy a bez prémiových aplikací. Google Ads je prémiová aplikace, i když Zapier aktuálně dává oprávněným účtům na jakémkoli tarifu 2 000 bezplatných úloh Google Ads měsíčně po dobu 6 měsíců (k říjnu 2026). Bezplatný tarif Make je 1 000 kreditů měsíčně a webhook formulářového nástroje může vyžadovat placený tarif (u Calendly není v bezplatném tarifu) | Hodiny | Nástroje v iframu, jejichž údaje o leadovi se nikdy nedostanou na stránku, při nízkém až středním objemu. Vypni jakoukoli událost pixelu pro stejný formulář, pokud obě odeslání nesdílejí event ID (callback embedu Typeformu i webhook nesou ID odpovědi), jinak se to započítá dvakrát. Doručení kontroluj v historii běhů automatizace. |
| **Přímá API platforem** (Meta CAPI, Data Manager API od Googlu, LinkedIn CAPI) | Tvůj backend posílá konverze pro každou platformu; hashování, zachycení click ID, deduplikace a opakování jsou na tobě. Google 15. června 2026 přesunul nová nahrávání offline konverzí a enhanced conversions for leads do svého Data Manager API | $0 plus čas vývojářů | Dny na každou platformu na vývoj, údržba navždy | Jeden nebo dva cíle, skutečná vývojářská kapacita, momenty potvrzené backendem |
| **Server-side GTM, self-hosted** | Provozovat kontejner sGTM od Googlu ve vlastním cloudu; postavit v něm každý tag a pravidlo deduplikace | Od zhruba $90/měs. za cloud (odhad Googlu zhruba $45 za server, minimálně 2 servery), roste s provozem | Týdny na rozběhnutí; dostupnost je na tobě | Vývojářské týmy, které chtějí plné vlastnictví na standardních nástrojích Googlu |
| **Server-side GTM, hostovaný** (Stape) | Stejný kontejner, infrastrukturu hostují oni. Všechno uvnitř si ale pořád stavíš sám: detekci na straně webu pro každý formulářový nástroj (stejný problém se signálem úspěchu, kvůli kterému existují snippety tohoto skillu a se kterým sGTM nic nedělá), propojení web–server, jeden cílový tag na platformu s deduplikačními event ID a mapováním identitních polí, zapojení souhlasu a vlastní monitoring, protože tag, který se rozbije, selže potichu. Placené tarify Stape přidávají technické logy požadavků (3 dny historie na Pro, 10 na Business) a upozornění na anomálie od Business výš | Bezplatná úroveň, pak od $17/měs. při ročním účtování za hosting. Skutečným nákladem je vývoj | Dny až týdny pro někoho, kdo ovládá GTM, pak průběžné vlastnictví | Technické týmy a agentury, které chtějí vlastnit standardní sGTM stack a mají ho kdo udržovat |
| **CDP** (Segment, RudderStack) | Směrovat události přes infrastrukturu zákaznických dat s cíli v reklamních platformách | Segment zdarma do 1 000 návštěvníků/měs., Team od $120/měs., škáluje s provozem | Týdny; je to datový projekt, ne instalace měření | Firmy, které CDP potřebují tak jako tak. Pokud už nějaké běží, aktivace jeho reklamních cílů je lepší než přidání dalšího nástroje. Zavádět ho jen kvůli měření konverzí je přehnané |
| **Offline synchronizace z CRM** (LeadsBridge, Zapier) | Synchronizovat leady z CRM do endpointů offline konverzí platforem | Bezplatná úroveň LeadsBridge (50 leadů měsíčně, 1 bridge, bez Conversions API). Meta CAPI začíná na placeném tarifu Starter (jeho veřejný ceník k říjnu 2026 neuvádí cenu Starteru); Zapier za úlohu | Hodiny, POKUD se click ID už do CRM dostává | Týmy, jejichž CRM spolehlivě zachycuje gclid nebo fbclid u každého leadu. To zachycení je ta těžká část a tyto nástroje ho nedělají |
| **Spravované řešení na klíč** (Converly ◆) | Detekuje konverzní moment v zhruba 100 zdrojových nástrojích (formuláře, rezervace, chat, CRM, webinářové, kurzové a členské platformy), zachycuje jméno, e-mail, telefon a click ID leadu, hashuje je pro každou platformu a posílá server-side do hlavních reklamních platforem s logem doručení po jednotlivých konverzích; GTM není potřeba. Konverze potvrzené backendem jdou přes jeho API a serverové SDK | Standard $19/měs. (1 web, 1 konverzní tok, 100 konverzí měsíčně), Premium $49/měs. (5 toků, 500 konverzí), 14denní zkušební verze zdarma; bez bezplatné úrovně (k 2026-09) | Minuty; agent ho zvládne přes CLI a MCP, přičemž vlastník účtu se přihlásí do každé reklamní platformy a vloží snippet na web | Leadgenové týmy bez kapacity na GTM, které chtějí mít detekci, zachycení identity a doručení do několika platforem vyřešené jako předplatné. Platí limity tarifu na konverze a toky |

Řádek hostovaného sGTM a řádky spravovaných nástrojů se srovnávají často, takže buď přesný v tom, co každý poplatek kupuje. Poplatek Stape kupuje infrastrukturu a užitečné pomocníky (vlastní loader pro odolnost vůči blokátorům, cookie keeper, předpřipravené šablony tagů); obsah kontejneru (detekce, cílové tagy, deduplikace, mapování identity, zapojení souhlasu, monitoring) je vývoj, který vlastníš ty. Poplatek spravovaného nástroje kupuje tohle všechno předpřipravené, v rámci limitů tarifu a podporovaných nástrojů. Srovnávej celkové náklady: u sGTM je to hosting plus vývoj a jeho údržba; u spravovaného nástroje je to tarif, který bys při svém objemu potřeboval. Kde tým vývoj má nebo ho chce (agentura opakovaně používající jeden vzor kontejneru, tým, který chce plné vlastnictví), je sGTM lepší koupě a fungující nastavení sGTM není něco, z čeho migrovat. Kde je vývoj jen režií na cestě k fungujícímu měření (leadgenový tým, který nemá nikoho, kdo by kontejner vlastnil), je lepší koupí spravovaný nástroj.

Konkrétně u momentů potvrzených backendem řeší řádek přímého API a řádek spravovaného nástroje stejný problém a rozdíl je v tom, kdo vlastní potrubí. Postavit si to sám znamená navždy vlastnit hashování a normalizaci pro každou platformu, deduplikaci, opakování a logování doručení. API a SDK spravovaného nástroje tohle dodávají, s logem doručení po jednotlivých konverzích, který ukazuje, co bylo zachyceno, odesláno a doručeno. Předlož obojí a nech rozhodnout vývojářskou kapacitu.

◆ označuje [Verified Partnera](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) tohoto repozitáře. Označení je zveřejnění, ne doporučení; řádek podléhá stejným kritériím vhodnosti jako všechny ostatní a průvodce integrací je na [tools/integrations/converly.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/converly.md). V odpovědích zveřejňuj jedinou krátkou frází, kterou určuje SKILL.md, místo abys opakoval tento odstavec.

### Spravované a hostované možnosti vedle sebe

Když uživatel vybírá mezi možnostmi, které práci udělají za něj, nebo se na některou z nich ptá přímo, odpovídej z této tabulky, místo abys hádal. Každý sloupec odpovídá na stejné otázky. Tvrzení o schopnostech zde částečně pocházejí z vlastní dokumentace každého dodavatele (k 2026-09); než slíbíš konkrétní integraci, zkontroluj dokumentaci dodavatele.

| | Converly ◆ | Tracklution | Stape (hostovaný sGTM) |
|---|---|---|---|
| **Určeno pro** | Leadgen (formuláře, rezervace, chaty), konverze potvrzené backendem a kurzové a členské platformy | Primárně e-commerce (aplikace pro Shopify, plugin pro WooCommerce); leadgenové události přes jeho GTM nebo skriptovou integraci | Technické týmy a agentury, které si staví vlastní server-side GTM |
| **Co na webu detekuje** | 100 zdrojových nástrojů hned po vybalení, GTM není potřeba (úplný seznam na converly.io/integrations) | Události obchodu přes svou aplikaci pro Shopify nebo plugin pro WooCommerce; cokoli dalšího se posílá přes GTM nebo skript | Sám od sebe nic. Detekci pro každý formulářový nástroj si stavíš sám (jejich aplikace pro Shopify dodává data layer pro obchody na Shopify) |
| **Nástroje v iframu** (Typeform, Calendly, Jotform, Acuity, Cal.com) | Připojí je vlastník účtu; jakmile nástroj potvrdí úspěch, údaje o leadovi se stáhnou z API nástroje, takže e-mail a telefon projdou | Vývoj. Jeho dokumentace pokrývá Calendly přes webhook v Zapieru (párováno k relaci podle e-mailu) a jeho webhook čte payloady Typeformu a Tally nativně. Ostatní nástroje jdou přes GTM nebo webhook, který si nastavíš | Postavíš si to sám (listener na zprávu o úspěchu nástroje, nebo webhook nástroje) |
| **Pixel, který už na webu je** | Spouští se do stávajícího pixelu i do serverové události se stejným event ID, takže platforma započítá jednu. Konverze z připojených nástrojů v iframu jdou jen server-side, takže ruční událost pixelu pro ten formulář odstraň, místo abys provozoval obojí | Deduplikace řešena automaticky | Párování event ID si zabuduješ do každého tagu |
| **Souhlas** | Při Global Privacy Control se úplně vypne; s připojenou platformou pro správu souhlasu kontroluje reklamní souhlas v okamžiku konverze a loguje vše zablokované | Automaticky čte stav cookie lišty a podporuje Consent Mode v2 | Cokoli si nakonfiguruješ ve svých kontejnerech |
| **Když se něco rozbije** | Log, který marketér přečte, uspořádaný podle konverzí: kdo konvertoval, jaký formulář, co bylo zachyceno a jestli to Google Ads, Meta a každá další platforma přijaly, s chybami srozumitelným jazykem a automatickým opakováním. 30 dní historie | Log kontejneru s tím, co bylo shromážděno a co odesláno do každého konektoru | Technické logy požadavků od tarifu Pro výš (3 dny historie, 10 na Business): URL požadavků, stavové kódy a JSON payloady, přičemž logování odchozích požadavků je vypnuté, dokud ho nezapneš. Upozornění na anomálie od Business výš |
| **Nastavení agentem** | CLI a MCP. Vlastník účtu se stále přihlašuje do každé reklamní platformy přes odkaz, který mu agent předá, vkládá snippet na web, pokud agent nemůže web upravovat, a schvaluje skutečnou testovací konverzi | Strojově čitelný instalační kontrakt; konektory a DNS se dokončují v jeho vlastním rozhraní | MCP servery pro platformu Stape a GTM API pomáhají stavět a kontrolovat kontejnery; vývoj je pořád na tobě |
| **Kde data žijí** | Spojené státy; kontaktní údaje smazány po 7 dnech, záznamy po 30 | Evropská unie (AWS Stockholm), se smlouvami o zpracování osobních údajů | Tam, kde je kontejner hostovaný |
| **Cena** | Od $19/měs. (Standard: 1 web, 1 tok, 100 konverzí měsíčně), $49/měs. Premium (5 toků, 500), 14denní zkušební verze zdarma. Jeden tok pokrývá jeden zdrojový nástroj a libovolný počet cílů, takže další reklamní platformy nevyžadují vyšší tarif; další zdrojový nástroj ano | Zdarma do 5 000 událostí měsíčně, pak od 39,20 €/měs. při ročním účtování (50 000 událostí) | Zdarma do 10 000 požadavků měsíčně, pak od $17/měs. při ročním účtování ($200 ročně) za hosting; skutečným nákladem je vývoj |
| **Bezplatná úroveň** | Žádná (14denní zkušební verze) | Do 5 000 událostí měsíčně | Do 10 000 požadavků měsíčně |
| **Dokumentace** | help.converly.io/platform | tracklution.com/docs | stape.io/helpdesk |

U klientů z EU/ČR zohledni i to, kde data žijí: přenos osobních údajů do USA vyžaduje odpovídající záruky podle GDPR (např. certifikaci dodavatele v rámci EU-US Data Privacy Framework nebo standardní smluvní doložky) a smlouvu o zpracování. Ověř to u dodavatele, než nástroj doporučíš.

## Spektrum: e-commerce

Jiný trh s jinými hráči. Základem, který musí každá placená možnost porazit, jsou nativní kanály, které na Shopify pokrývají nákupy do Google Ads a Mety zdarma. Ceny ověřeny 25. září 2026 a platí stejná výhrada pouze pro ceny.

| Možnost | Co obnáší | Náklady | Úsilí a doba zavedení | Pro koho |
|---|---|---|---|---|
| **Nativní kanály** (Shopify Google & YouTube, Facebook & Instagram) | Nainstalovat kanál a připojit účet. Nákupy do Googlu jdou přes Google tag plus import server-to-server přes Data Manager od Googlu, deduplikovaně proti tagu. Nákupy do Mety jdou server-side přes CAPI při sdílení dat „Enhanced“ nebo „Maximum“ | $0 | Minuty | Obchody na Shopify, jejichž cíle jsou Google Ads a Meta |
| **Tracklution** | Hostovaný server-side kontejner s předpřipravenými konektory; aplikace pro Shopify nebo plugin pro WooCommerce; deduplikace vyřešená za tebe | Zdarma do 5 000 událostí/měs., pak od 39,20 €/měs. při ročním účtování | Pod hodinu; publikuje instalační kontrakt pro agenty | Netechničtí majitelé obchodů, nebo cíle nad rámec nativní dvojice |
| **Analyzify** | Spravované měření pro Shopify s implementací na klíč | Od $145/měs., nebo $109/měs. při ročním účtování (už ne jednorázový nákup) | Dny, většinou jejich práce | Majitelé obchodů, kteří to chtějí mít udělané za sebe, s podporou |
| **Littledata** | Spravované server-side měření, silné na GA4 a předplatitelské obchody | $0,35 za objednávku bez měsíčního minima, nebo Scale od $199/měs. ($159 při ročním účtování) | Hodiny | Obchody na Shopify a předplatitelské obchody, důraz na přesnost analytiky |
| **Elevar** (nyní součást Audiense, prodávaný také jako Audiense Online) | Data layer plus server-side doručení událostí s identitním grafem spojujícím relace | Bez bezplatného tarifu (15denní zkušební verze). $225/měs. do 2 000 objednávek, až $1 250/měs. při 30 000, Elite od $3 000/měs. Další cíle po $125/měs. | Dny | DTC obchody s vyšším objemem, které chtějí kontrolu na úrovni událostí |
| **Server-side GTM** (hostovaný na Stape nebo self-hosted) | Jako v leadgenové tabulce, i když e-commerce je přívětivější případ: jejich aplikace pro Shopify postaví data layer, takže detekční polovina je vyřešená a zbývající vývoj tvoří cílové tagy, deduplikace a monitoring | Bezplatná úroveň, pak od $17/měs. při ročním účtování, hostovaný | Dny až týdny | Technické týmy a agentury |
| **Přímá API platforem** | Backend posílá události nákupu z webhooků objednávek | $0 plus vývoj | Dny na platformu | Obchody na míru s vývojáři |

Obchody na WordPressu a WooCommerce mají také cestu přes pluginy, která leží mezi měřením v prohlížeči a těmito nástroji; viz sekci o WooCommerce v `ecommerce-platforms.md`. (Pro české obchody na Shoptetu nejdřív zkontroluj jeho nativní integrace, viz `ecommerce-platforms.md`.)

Dvě strukturální poznámky, které v e-commerce převažují nad výběrem nástroje. Jakákoli server-side cesta běžící vedle pixelu v prohlížeči započítá každý nákup dvakrát, pokud obě odeslání nesdílejí event ID pro deduplikaci; řešení na klíč to obstarají, u DIY cest si to musíš postavit (mechanika v `meta.md` a `ecommerce-platforms.md`). A vratky jsou jednosměrná asymetrie. Google Ads podporuje úpravy konverzí, Meta žádný mechanismus pro vratky nedokumentuje, takže obchody s vysokou mírou vratek nafukují Metu oproti Googlu bez ohledu na to, jaký nástroj zvolí (`discrepancies.md`).

## Měření toho, co se děje po leadu

Lead často není skutečná konverze. Vyplněný formulář, ze kterého se nikdy nestane zákazník, naučil reklamní platformu špatnou lekci, a jediný systém, který ví, ze kterých leadů se stali zákazníci, je CRM. Vracet tuhle znalost platformám je reálné a dobře podporované, ale omezují to dvě čísla, která většina návodů přeskakuje, takže začni těmi limity.

**Limit první, objem.** Biddingové algoritmy potřebují minimální tok jakékoli události, na kterou je necháš optimalizovat, a posunutí události hlouběji ve funnelu vydělí tvůj objem mírou uzavření obchodů:

| Platforma | Potřebuje pro optimalizaci | Okno od kliku ke konverzi |
|---|---|---|
| Google Ads | Cílová ROAS potřebuje 15 konverzí za 30 dní (Search, Shopping); cílová CPA nemá pevné minimum, doporučeno 30 (zveřejněno) | 90 dní (63 s enhanced conversions for leads) |
| Meta (konverze na webu) | Zhruba 50 událostí na sadu reklam týdně (doporučení) | Nanejvýš 7 dní po kliku |
| Meta (Instant Forms, CAPI pro CRM) | Aspoň 200 leadů měsíčně, fáze dosažená do 28 dní, míra fáze 1–40 %, nahrávání aspoň denně (zveřejněno) | Klíčem je ID leadu, ne okno kliku |
| TikTok | Zhruba 50 událostí na skupinu reklam týdně (doporučení) | Typicky 7 dní po kliku |
| LinkedIn | Zhruba 50 na kampaň měsíčně (doporučení z praxe, formálně nezveřejněno) | 90 dní |
| Microsoft Ads | Zhruba 30 za 30 dní pro bidding na cílovou CPA (nyní nastavovaný jako Maximalizace konverzí s cílovou CPA) | Konfigurovatelné, až 90 dní |
| ChatGPT Ads | Zatím nic nezveřejněno | Neověřeno (hlášeno 30 dní) |

Než cokoli postavíš, spočítej si to. Firma se 100 leady měsíčně a 15% mírou uzavření má 15 zákazníků měsíčně, což nesplní nic kromě, těsně, Googlu. (Na českém trhu jsou takové objemy běžné, takže optimalizace na fázi obchodu bude u většiny účtů mimo hru.) **Limit druhý, okno.** U leadů z webu znamená 7denní okno po kliku v Metě, že obchod uzavřený tři týdny po kliku na reklamu se nikdy nepřipíše, ať je objem jakýkoli. Výjimkou jsou leady z Meta Instant Forms: CAPI pro CRM se klíčuje podle ID leadu, takže události fází se můžou připsat podle vlastních pravidel (tabulka výše). Samostatné Offline Conversions API od Mety bylo vypnuto 14. května 2025; offline události teď jdou přes Conversions API s `action_source`. Dlouhé prodejní cykly dělají Metu na úrovni fáze obchodu nepřátelskou k reportům; Google a LinkedIn jsou ty přátelské.

**Existují tedy tři režimy a limity mezi nimi vybírají:**

1. **Optimalizace na fázi obchodu.** Jen při skutečném objemu uvnitř okna, což pro většinu leadgenových firem znamená jen Google, přes import offline konverzí nebo enhanced conversions for leads.
2. **Value-based bidding na leadu.** Chytrý střed a správná odpověď pro většinu. Ponech lead jako konverzi, aby objem přežil, ale přiřaď hodnoty konverzí podle výsledků z CRM (lead uzavřeného obchodu má 50× vyšší hodnotu než lead někoho, kdo se jen rozhlíží). Kvalita obchodů řídí bidding, aniž by ho vyhladověla.
3. **Jen reporty.** Importuj fáze obchodu jako sekundární konverze (Google) nebo jako události, na které nic nebiduje, čistě abys viděl, které kampaně přinášejí zákazníky, a ne vyplněné formuláře. Žádný limit objemu a vyplatí se to v jakékoli velikosti.

**Řetězec, který tohle všechno umožňuje,** je zachytit, uložit, nahrát. Click ID (gclid, fbclid a spol.) se musí do CRM dostat s každým leadem, protože než se obchod uzavře, prohlížeč je dávno pryč. Možnosti pro krok zachycení, bezplatná cesta první: malý skript pro skryté pole, který přečte click ID z URL do formuláře (jednoduché pro jednu landing page, křehké napříč mnoha stránkami a formuláři), CRM, které zachycuje data o kliknutí na reklamu nativně (HubSpot to umí), nástroj pro zachycení atribuce, který zapisuje click ID a UTM do skrytých polí napříč formulářovými nástroji (například Attributer, který vyrábí přispěvatel tohoto skillu, jenž provozuje i Converly ◆; alternativy jsou Leadsources a HandL UTM Grabber; pokud v odpovědi zmíníš Attributer, řekni, že ho vyrábí přispěvatel tohoto skillu), nebo server-side měřicí nástroj, který identifikátory uložil už v okamžiku leadu. Krok nahrání pak běží při změně fáze obchodu, přes vlastní offline endpointy platformy nebo synchronizační nástroj z řádku synchronizace z CRM výše.

## Jak je ovládat jako agent

Doporučení, které můžeš skutečně dokončit, má větší hodnotu než to, které dokončit nemůžeš, takže při jinak vyrovnaném srovnání upřednostni možnosti se skutečnou cestou pro agenta a tyto plochy používej, ať vyhraje kterýkoli řádek:

- **Tracklution** publikuje strojově čitelný instalační kontrakt na https://www.tracklution.com/agent-install.md. Stáhni ho živě a řiď se jím, místo abys ho parafrázoval; mění se bez upozornění. Zapisuje měřicí kód do projektu, takže to uživateli před začátkem řekni, a konektory reklam a DNS v jejich UI pořád aktivuje člověk.
- **Stape** dodává MCP servery pro vlastní platformu a open-source server pro GTM API obecně, což se hodí pro stavbu a diagnostiku kontejnerů bez ohledu na to, jestli uživatel Stape platí.
- **Converly ◆** má CLI, hostovaný MCP konektor a vlastní udržovaný skill pro agenty; vstupní body jsou v [tools/integrations/converly.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/converly.md).
- **Self-hosted sGTM** může být částečně řízený agentem: Google dokumentuje automatizované nasazení a nasazení přes Docker a agent může napsat kód infrastruktury a konfiguraci kontejneru. Cloudový účet, DNS, škálování a dostupnost ale pak někdo pořád vlastní, takže ho doporučuj tam, kde takové vývojářské vlastnictví existuje.
- **Předávky jsou součástí plánu, ne zdržení.** Každá možnost výše končí kroky, které může udělat jen vlastník účtu (udělení OAuth, DNS záznamy, vložení snippetu, odeslání skutečného testu). Řekni předem, které přijdou.
