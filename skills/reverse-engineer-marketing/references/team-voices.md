# Hlasy týmu

Fáze 4 v plném rozsahu: co zakladatelé, lídři a zaměstnanci firmy veřejně říkají o tom, jak rostou. Rozhovory a přednášky bývají nejsilnějším důkazem, jaký rozbor získá, protože lidé otevřeně řeknou, co fungovalo, kdy a proč. Jejich pracovní inzeráty říkají, co plánují dál.

## Obsah
- Nalezení lidí
- Nalezení toho, co řekli
- Získání přesných slov
- Vytažení tvrzení
- Pracovní inzeráty jako strategické dokumenty

---

## Nalezení lidí

Začni lídry, jejichž práce formuje růst: zakladatelé, CEO, šéfové growth, marketingu, produktu, obchodu, partnerství, komunity a devrel. Zdroje:

- Stránky o týmu, o nás a pro tisk a autorské podpisy na blogu
- Bio na X a Bluesky, která jmenují firmu, a koho účty zakladatelů sledují a komu nejčastěji odpovídají
- Stránky hostů podcastů a seznamy řečníků konferencí
- Oznámení o investicích a tiskové zprávy, které jmenují lídry a první zaměstnance
- Firemní stránky na LinkedInu, čtené ručně (tento repozitář LinkedIn nescrapuje)

Drž se lidí, kteří veřejně mluví v pracovní roli. Neprofiluj soukromé životy a nikoho nekontaktuj.

## Nalezení toho, co řekli

| Zdroj | Jak ho najít |
|---|---|
| Podcasty | Hledej „[jméno] podcast“ a „[firma] rozhovor se zakladatelem“; vyhledávání v Apple Podcasts a Spotify; API pro vyhledávání podcastů (Listen Notes, Podscan), pokud má uživatel klíč |
| Přednášky a rozhovory na YouTube | Hledej „[jméno]“ a „[firma] [konference]“, seřazené podle zhlédnutí |
| Přednášky na konferencích | Weby akcí, slidy na Speaker Deck nebo SlideShare |
| Vlákna na X | Nejlepší příspěvky dané osoby a vyhledávání „how we grew“, „lessons“, „ARR“, „users“ z jejího účtu |
| Blogové články a newslettery | Vlastní blog a hostující články, blogy investorů, growth newslettery, které s nimi dělaly rozhovor |
| AMA zakladatelů | Reddit, Hacker News, Indie Hackers, komentáře tvůrců na Product Hunt |

> U českých firem hledej i v českých médiích a podcastech (CzechCrunch, Forbes CZ, Hospodářské noviny, oborové podcasty), na konferencích typu Marketing Festival nebo Webexpo a česky formulovanými dotazy („jak jsme vyrostli“, „první zákazníci“, „tržby“).

## Získání přesných slov

- **Videa na YouTube, TikToku a X:** přepisy přes [ScrapeCreators](../../../tools/integrations/scrapecreators.md) (`/v1/youtube/video/transcript`, `/v1/tiktok/video/transcript`, `/v1/twitter/tweet/transcript`) nebo vlastní titulky YouTube.
- **Podcasty:** mnoho feedů publikuje přepisy (tag `podcast:transcript` v RSS feedu) a mnoho pořadů dává epizody i na YouTube. Jinak stáhni audio a přepiš ho lokálně.
- Každý přepis ulož do `teardowns/<target>/voices/<date>-<person>-<show>.txt` s odkazem na zdroj.

## Vytažení tvrzení

Přečti každý přepis a tvrzení o růstu vytáhni do `voices.csv`:

`said_on,person,role,source,claim,topic,dated_to,quote,link`

- **Témata:** kanál, taktika, číslo, chyba, nábor, ceny, positioning, ICP, co dál.
- **dated_to** je doba, kdy se popisovaná věc stala („našich prvních 1 000 uživatelů přišlo z Redditu na začátku roku 2024“), která se často liší od doby, kdy to řekli.
- **Ocituj** přesná slova, krátce. Každé tvrzení označ jako „reported“: je to, co říkají, ne co se naměřilo.
- Každé tvrzení s `dated_to` se zároveň stává řádkem v `moves.csv` (důkaz: Inferred, zdroj: reported).

Pak hledej:
- **Tvrzení, která odpovídají datům** (říkají, že SEO táhly šablony, a rodina šablon rostla před inflexním bodem): silný důkaz.
- **Tvrzení, která data nepodporují**: poznamenej si je. Zakladatelé si pamatují příběh, ne vždy pořadí.
- **Věci, o kterých říkají, že nefungovaly**: ty jdou rovnou mezi postupy k přeskočení.
- **Opakující se fráze** napříč rozhovory: to je positioning, který mají nacvičený.

## Pracovní inzeráty jako strategické dokumenty

Čti celý text aktuálních i minulých pracovních inzerátů, ne jen názvy pozic. Začni s `teardown.mjs jobs <domain> --out teardowns/<target>/jobs.csv`, který najde veřejnou nástěnku Greenhouse, Lever nebo Ashby a shrne ji: pozice podle funkce, marketingové kanály, pro které se nabírá, jmenované nástroje, požadované jazyky a formulace typu „první marketingový zaměstnanec“. Minulé inzeráty jsou ve Wayback (`web.archive.org/web/*/target.com/careers*`) a na pracovních portálech. Ukládání `jobs.csv` každý měsíc umožní režimu Watch odhalit nové pozice podle id.

> České firmy často inzerují na Jobs.cz, Startup Jobs nebo LinkedInu místo Greenhouse/Lever/Ashby; tam inzeráty čti ručně.

Co z každého inzerátu vytáhnout:
- **Mandát:** „vlastnit náš PLG motion“, „naškálovat programatické SEO na 10 000 stránek“, „spustit náš partnerský program“, „postavit náš první outboundový tým“. To je plán, sepsaný černé na bílém.
- **Čísla:** velikost týmu, cíle, rozpočty („spravovat 2 mil. USD ročně v placených kanálech“).
- **Jmenované nástroje:** stack, který tým používá.
- **Podřízenost:** kam funkce spadá.
- **První výskyt:** datum, kdy se inzerát poprvé objevil, které datuje nástup.

Každý mandát přidej do `moves.csv` jako `kind: hire` s datem zveřejnění. [TheirStack](../../../tools/integrations/theirstack.md) prohledává pracovní inzeráty podle firmy, pokud ho uživatel má.
