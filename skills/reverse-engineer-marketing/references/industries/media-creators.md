# Média a tvůrci: balíček pro rozbor

Tento balíček načti u vydavatelů, newsletterů, podcastů, YouTube kanálů a byznysů tvůrců. Produktem je pozornost, takže růst znamená růst publika plus to, jak se toto publikum monetizuje, a velká část přichází od jiných tvůrců přes křížovou propagaci, doporučení a hostování.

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

- Formulář k odběru jako hlavní výzva k akci, s archivem minulých vydání nebo epizod.
- Newsletterové platformy jako CNAME nebo hosting v `teardown.mjs dns <domain>` (beehiiv, Substack, Ghost, Kit a další; v ČR i Ecomail nebo SmartEmailing) a podcastové hostingy v URL feedů.
- Stránka „Sponzorství“ nebo „Inzerce“, často s media kitem.
- Stránky členství, placeného předplatného, kurzů nebo merche navázané na stejné publikum.
- `teardown.mjs detect <domain>` tyto znaky společně označí jako média nebo tvůrce.

## Co tu pohání růst

- **Hlavním kanálem jsou jiní tvůrci.** Křížové propagace, doporučení uvnitř newsletterových platforem, hostování a spolupráce pohánějí u mnoha tvůrců většinu růstu publika.
- **Placená akvizice odběratelů.** Mnoho newsletterů nakupuje odběratele přes reklamy, placené doporučovací sítě a doporučovací programy a pak to získá zpět přes sponzorství.
- **Formát a frekvence.** Konzistentní formát, vzorec titulků a harmonogram se sčítají; změny ve frekvenci často souvisejí s růstem.
- **Mix monetizace.** Sponzorství, placené předplatné, produkty a affiliate příjmy tlačí tvůrce k odlišným růstovým taktikám.
- **Algoritmy platforem.** Na YouTube, TikToku a v podcastech může jeden průlomový kus obsahu posunout celou křivku o stupeň výš.
- **V ČR:** menší jazykový trh znamená stropy publika — čeští tvůrci proto častěji kombinují více formátů (podcast + newsletter + YouTube) a monetizují přes členství (např. Patreon, Pickey, Forendors) nebo vlastní produkty.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Tvrzení o počtu odběratelů nebo publiku v čase | `teardown.mjs history <url>` a `teardown.mjs hero <url>` na homepage, sponzorské stránce a media kitu | Deklarovaná velikost publika podle data; označ ji jako deklarovanou a každý skok se stává tahem v moves.csv |
| ★ Ceník sponzorství | Stránka „Inzerce“ a media kit plus archivované verze | Ceny, deklarovaná míra otevření a jak ceny rostly s publikem |
| Sponzoři v čase | Archivy vydání a poznámky k epizodám, se seznamem všech sponzorů a dat | Kdo jim platí a jak plný je reklamní inventář |
| ★ Křížové propagace a doporučení | Seznamy doporučení na jejich registrační stránce a profilu (doporučení na Substacku, recommendations v beehiiv), sekce „Čtu také“ a zmínky v jiných newsletterech | Kteří tvůrci si s nimi vyměňují publikum; datované výměny se stávají tahy |
| ★ Placené doporučovací sítě | Obrazovka „mohlo by se vám líbit“ po registraci v jejich formuláři i formulářích jiných (beehiiv Boosts, SparkLoop, Kit Creator Network) | Zda kupují odběratele po kusech přes doporučení, nebo doporučení prodávají jiným |
| Tržiště sponzorství | Jejich nabídky na tržištích sponzorství tvůrců a v reklamních sítích newsletterů | Veřejné ceny a tvrzení o publiku, často podrobnější než media kit |
| Doporučovací program | Doporučovací stránky s úrovněmi odměn plus archivy | Kolik růstu přichází z toho, že čtenáři získávají čtenáře |
| Placený růst | `teardown.mjs sc-ads` a knihovny reklam pro reklamy zaměřené na odběr | Zda odběratele kupují a jaký lead magnet používají |
| Frekvence a formát obsahu | Archivy vydání nebo epizod, s daty | Rytmus publikování a změny formátu |
| Průlomový obsah | ScrapeCreators na YouTube, TikToku, X a Instagramu, seřazené v rámci každého kanálu | Kusy obsahu, které posunuly křivku |
| Hostování | Seznamy hostů podcastů a spolupráce na YouTube, z přepisů a poznámek k epizodám | Vypůjčená publika a kdy začala |
| Uvedení produktů a členství | `teardown.mjs sitemap-growth <domain>` a archivované ceníky | Kdy přidali placené úrovně, kurzy nebo komunity |
| Historie sledujících na sociálních sítích | Archivované profilové stránky a veřejné trackery jako Social Blade pro YouTube | Růst publika na každé platformě, s daty |
| ★ Žebříčky a recenze podcastů | Pozice v podcastových žebříčcích a počty recenzí v čase | Pohyby v žebříčcích a zástupné ukazatele růstu posluchačů |

## Pohled zevnitř

- **Přihlas se k odběru** se souhlasem, pod skutečnou identitou uživatele, a 30 dní zaznamenávej uvítací sekvenci, každé vydání, každého sponzora a každý upsell.
- **Projdi registraci do placené úrovně** až k poslednímu kroku a zastav se; zaznamenej cenu, zkušební období a co je za paywallem.
- **O media kit požádej** jen tehdy, když uživatel opravdu zvažuje sponzorství; jinak použij veřejnou sponzorskou stránku.
- **Pojistky:** neregistruj spoustu falešných adres, abys testoval odměny za doporučení; nafukuje to jejich čísla a porušuje to podmínky většiny doporučovacích programů. Nenabízej křížovou propagaci, kterou nemáš v úmyslu uskutečnit.

## Pravidla, která omezují kopírování

- **Označení sponzorství:** Endorsement Guides od FTC (USA, revize 2023), britský CAP Code a pravidla platforem (označení placené propagace na YouTube, označení placeného partnerství na Instagramu) vyžadují jasné označení placených sponzorství a affiliate odkazů. V ČR: obchodní sdělení musí být zřetelně rozpoznatelné (zákon o regulaci reklamy, zákon o ochraně spotřebitele) — u tvůrců typicky #spolupráce nebo #reklama a označení přímo v obsahu.
- **E-mailové právo:** CAN-SPAM (USA), GDPR a ePrivacy (EU; v ČR zákon č. 480/2004 Sb.) a CASL (Kanada) upravují souhlas, zejména u co-registrace a placené akvizice odběratelů.
- **Pravidla platforem:** pravidla podcastových platforem a pravidla newsletterových platforem proti koupeným nebo pronajatým seznamům a importu kontaktů bez souhlasu.
- **Autorské právo:** opakované použití klipů, hudby nebo doslovné převzetí formátu jiného tvůrce může porušovat práva; z formátů se učit můžeš, obsah si brát nemůžeš.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Doporučovací program pro čtenáře s odměnami za milníky | **referrals** |
| Výměny křížové propagace s tvůrci podobné velikosti | **co-marketing** |
| Lead magnet, který rozšiřuje seznam | **lead-magnets** |
| Konzistentní vzorec titulků a náhledů pro každý kanál | **social**, **video** |
| Sponzorská stránka s jasným ceníkem a profilem publika | **sales-enablement**, **copywriting** |
| Hostování v pořadech s cílovým publikem | **public-relations** |
| Uvítací sekvence, která nastaví očekávání a získá odpovědi | **emails** |

## Metriky, na které se ptát

- **Tempo růstu odběratelů:** čistý přírůstek odběratelů za období po odečtení odhlášení.
- **Míra otevření a prokliku:** u newsletterů měřená v čase stejně. Apple Mail Privacy Protection nafukuje otevření, takže se ptej i na prokliky a odpovědi a deklarovanou míru otevření v media kitech ber jako deklarovanou.
- **Náklady na akvizici odběratele:** u placeného růstu náklady na nového odběratele.
- **Tržby na odběratele:** tržby ze sponzorství, předplatného a produktů dělené publikem.
- **Vyprodanost sponzorských míst:** podíl prodaných reklamních slotů.
- **Konverzní poměr na placenou verzi:** neplatící odběratelé, kteří přejdou na placenou úroveň.
- **Stažení nebo zhlédnutí na epizodu či vydání:** u podcastů a videa.
