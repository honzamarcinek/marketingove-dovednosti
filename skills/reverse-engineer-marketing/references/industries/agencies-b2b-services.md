# Agentury a B2B služby: balíček pro rozbor

Tento balíček načti u marketingových, designových a vývojářských agentur, IT služeb a poskytovatelů spravovaných služeb (MSP), personálních agentur a poradenských firem, které prodávají firmám. Firmy poskytující služby rostou díky reputaci, doporučením a partnerským ekosystémům, takže důkazy najdeš spíš v případových studiích, partnerských adresářích a veřejném vystupování zakladatelů než v reklamách.

## Obsah
- Jak segment poznat
- Co tu pohání růst
- Signály ke sběru
- Pohled zevnitř
- Pravidla, která omezují kopírování
- Postupy, které se obvykle dají převzít
- Metriky, na které se ptát

---

## Jak segment poznat

- Stránky „Práce“, „Případové studie“, „Služby“, „Odvětví“ a „Domluvit schůzku“, bez ceníku nebo jen s cenou „od“
- Partnerské odznaky v patičce (partnerské úrovně HubSpot, Shopify, Webflow, Salesforce, Google, Microsoft, AWS)
- Nástroje na rezervaci schůzek u hlavního CTA (Calendly, SavvyCal, Chili Piper, HubSpot meetings), viditelné v odkazech tlačítek
- Stránky produktizovaných služeb s pevným rozsahem a cenou („Web za 30 dní“, „X Kč měsíčně“)
- U MSP: stránky s oblastí působnosti, zákaznické portály podpory a jmenované nástroje pro vzdálený monitoring
- `teardown.mjs detect <domain>` označí jazyk typický pro služby (our work, case studies, clients, partnerské odznaky)

## Co tu pohání růst

- **Většinu firem nesou doporučení a opakovaní klienti.** Viditelný růst často pochází od několika velkých klientů, z partnerského ekosystému nebo z publika zakladatele.
- **Partnerské ekosystémy jsou distribuční kanál.** Partnerské adresáře platforem posílají leady a vyšší úrovně získávají lepší umístění.
- **Obsah vedený zakladatelem plní pipeline.** Rychle rostoucí agentury mají často zakladatele, který publikuje, přednáší nebo vydává newsletter.
- **Produktizace mění funnel.** Nabídky s pevným rozsahem a cenou se dají prodávat přes stránku a pokladnu, nejen přes obchodní hovory.
- **Specializace zvedá ceny.** Přechod od „děláme všechno“ k jednomu odvětví nebo jedné platformě se často kryje s obdobím růstu.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Historie partnerských úrovní | Partnerské adresáře platforem (konzultanti HubSpot, Shopify, Webflow, Salesforce AppExchange) a záznamy ve Wayback Machine | Povýšení úrovně v čase. Každé povýšení je tah v moves.csv |
| ★ Posuny v positioningu | `teardown.mjs hero <domain>` | Přechod od generalisty ke specializaci, s datem |
| Tempo a skladba případových studií | Wayback stránky s referencemi; `teardown.mjs sitemap-growth` | Jaká odvětví a velikosti klientů v čase získávají |
| Loga klientů v čase | Záznamy domovské stránky ve Wayback Machine | Posun k větším klientům a velké zakázky |
| Produktizované nabídky | Stránky služeb a ceníku; `teardown.mjs history <url>` | Balíčky s pevnou cenou a změny cen |
| Recenzní platformy | Clutch, kategorie služeb na G2 a recenze v partnerských adresářích | Rychlost přibývání recenzí a témata, která klienti zmiňují. Žebříčky Clutch zohledňují počet a čerstvost recenzí, takže nával recenzí bývá často cílená kampaň a tah |
| ★ Profily na freelance tržištích | Profily agentur na Upwork, Contra a podobných platformách | Počet zakázek, odznaky výdělků a sazby v čase; některé agentury přes ně rozjíždějí první pipeline |
| White-label a doporučovací partnerství | Stránky „Partneři“, partnerské seznamy jiných agentur, společné marketingové příspěvky platforem | Zakázky, které jim posílají jiné agentury nebo dodavatelé softwaru a které se v marketingu nikdy neukážou |
| Obsah zakladatele | X, YouTube, podcast a newsletter zakladatele | Pipeline tažená publikem a témata, která přivádějí klienty |
| Ocenění a žebříčky | Partnerská ocenění, oborové žebříčky, seznamy Inc. 5000 | Vykazovaný růst tržeb u uvedených firem, označ jako „vykazováno“ |
| Signály outboundu | Studené e-maily, které od nich uživatel dostal; odesílací nástroje z `teardown.mjs dns` | Zda je outbound součástí jejich růstového motoru |
| Nábor | Kariérní stránka a pracovní portály | Které služby škálují a nové pobočky |
| Doporučovací a affiliate programy | Partnerské nebo doporučovací stránky | Odměny za doporučení od klientů a partnerů |
| Přednášky a akce | Seznamy řečníků na konferencích, vlastní webináře | Thought leadership jako zdroj leadů |

V ČR doplň Firmy.cz (hodnocení a profil firmy) a lokální oborové žebříčky a soutěže, pokud v nich firma figuruje.

## Pohled zevnitř

- Úvodní schůzku si rezervuj jen pod skutečnou identitou uživatele a jen pokud mu nevadí, že druhá strana pozná konkurenta nebo skutečného zájemce. Nikdy se nevydávej za zájemce s vymyšleným projektem.
- Zaznamenej otázky v rezervačním formuláři, dobu do první odpovědi, nabídku nebo materiály před schůzkou a follow-up.
- Stáhni si lead magnety a přihlas se k jejich newsletteru pod skutečnou identitou uživatele, abys zmapoval jejich nurturing sekvenci.

## Pravidla, která omezují kopírování

- **Důvěrnost klientů:** případové studie potřebují souhlas klienta. Nekopíruj formát konkurenční případové studie s údaji vlastního klienta, pokud nemáš souhlas.
- **Pravidla partnerských programů:** partnerské programy platforem určují, jak se smějí zobrazovat odznaky a úrovně.
- **Pravidla pro reference:** Endorsement Guides od FTC a její pravidlo o falešných recenzích a referencích platí i pro firmy poskytující služby. V ČR/EU platí zákaz falešných recenzí podle zákona o ochraně spotřebitele.
- **Personální agentury a nábor:** inzeráty musí dodržovat antidiskriminační zákony (v USA je vymáhá EEOC) a několik států vyžaduje v inzerátech platové rozpětí. Data kandidátů spadají pod zákony o ochraně soukromí, jako jsou GDPR a CCPA. V EU navíc směrnice o transparentnosti odměňování zavádí povinnost uvádět mzdové údaje uchazečům.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Specializovaný positioning na jedno odvětví nebo platformu | **product-marketing**, **copywriting** |
| Produktizované nabídky s pevnou cenou a jasným rozsahem | **offers**, **pricing** |
| Obsah vedený zakladatelem na jednom kanálu | **social**, **content-strategy** |
| Zápisy do partnerských adresářů a povýšení úrovně | **co-marketing**, **directory-submissions** |
| Program případových studií podle odvětví | **sales-enablement** |
| Doporučovací program pro klienty a partnery | **referrals** |
| Cílený outbound na definovaný seznam firem | **prospecting**, **cold-email** |

## Metriky, na které se ptát

- **Pipeline podle zdroje:** doporučení, partneři, obsah, outbound
- **Úspěšnost uzavření obchodů** a délka prodejního cyklu
- **Průměrná hodnota zakázky** a podíl paušálů (retainerů) na tržbách
- **Udržení klientů** a koncentrace tržeb u největších klientů
- **Vytížení:** fakturovatelné hodiny jako podíl dostupných hodin
- **Tržby na zaměstnance**
