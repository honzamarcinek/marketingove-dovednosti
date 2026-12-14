# Technický SEO audit

Technické kontroly pro skill SEO audit: crawlovatelnost, indexace, rychlost, mobil, zabezpečení a struktura URL. Procházej je v pořadí priorit uvedeném ve skillu.

## Obsah
- [Crawlovatelnost](#crawlovatelnost)
- [Indexace](#indexace)
- [Rychlost webu a Core Web Vitals](#rychlost-webu-a-core-web-vitals)
- [Mobilní použitelnost](#mobilní-použitelnost)
- [Zabezpečení a HTTPS](#zabezpečení-a-https)
- [Struktura URL](#struktura-url)

## Crawlovatelnost

**Robots.txt**
- Zkontroluj nechtěné blokace
- Ověř, že důležité stránky jsou povolené
- Zkontroluj odkaz na sitemapu

**XML sitemapa**
- Ověř, že je sitemapa dostupná. Z odeslaných URL vyber vzorek, aspoň jednu na každou šablonu stránky, a uveď, kolik jich bylo. U každé zaznamenej stav HTTP, u přesměrování konečný cíl a u odpovědí 4xx nebo 5xx URL, která selhala. Domovská stránka se stavem 200 a podstránky se 404 obvykle znamenají rozbité přepisování URL nebo nastavení trvalých odkazů.
- Odeslaná do Search Console (a do Seznam Webmaster)
- Obsahuje jen kanonické, indexovatelné URL
- Pravidelně aktualizovaná
- Správný formát

**Architektura webu**
- Důležité stránky do 3 kliknutí od domovské stránky
- Logická hierarchie
- Struktura interních odkazů
- Žádné osiřelé stránky

**Problémy s crawl budgetem** (u velkých webů)
- Parametrické URL pod kontrolou
- Fasetová navigace správně ošetřená
- Nekonečné scrollování se záložním stránkováním
- Session ID nejsou v URL

## Indexace

**Stav indexace**
- Kontrola site:domena.cz (v Googlu i na Seznamu)
- Přehled pokrytí v Search Console
- Porovnání zaindexovaných a očekávaných stránek

**Problémy s indexací**
- Tagy noindex na důležitých stránkách
- Kanonické odkazy mířící špatným směrem
- Řetězce/smyčky přesměrování
- Soft 404
- Duplicitní obsah bez kanonických odkazů

**Kanonizace**
- Všechny stránky mají canonical tagy
- Kanonický odkaz sám na sebe u unikátních stránek
- Kanonické odkazy HTTP → HTTPS
- Konzistence www vs. bez www
- Konzistence koncového lomítka

## Rychlost webu a Core Web Vitals

**Core Web Vitals**
- LCP (Largest Contentful Paint): < 2,5 s
- INP (Interaction to Next Paint): < 200 ms
- CLS (Cumulative Layout Shift): < 0,1

**Faktory rychlosti**
- Doba odezvy serveru (TTFB)
- Optimalizace obrázků
- Spouštění JavaScriptu
- Doručení CSS
- Hlavičky pro cache
- Použití CDN
- Načítání fontů

**Nástroje**
- PageSpeed Insights
- WebPageTest
- Chrome DevTools nebo Lighthouse CLI: když PageSpeed Insights není dostupný, spusť lokální navigační audit Lighthouse v DevTools, nebo bez displeje použij `npx -y lighthouse <url> --chrome-flags="--headless=new" --output=json --output-path=./lighthouse.json`. Nech výchozí mobilní nastavení a pro srovnání s desktopem přidej `--preset=desktop`. Výsledky označ jako laboratorní data a nedostupné metriky z terénu uveď jako nezměřené.
- Přehled Core Web Vitals v Search Console

## Mobilní použitelnost

- Responzivní design (ne samostatný m. web)
- Velikost dotykových prvků
- Nastavený viewport
- Žádné horizontální scrollování
- Stejný obsah jako na desktopu
- Připravenost na mobile-first indexaci

## Zabezpečení a HTTPS

- HTTPS na celém webu
- Platný SSL certifikát
- Žádný smíšený obsah
- Přesměrování HTTP → HTTPS
- **Únos tlačítka Zpět:** z kontrolované odkazující stránky otevři klíčové landing pages a cílové URL reklam s reprezentativními kampaňovými parametry; stiskni Zpět ihned i po běžné interakci. Ověř, že se vrátíš na předchozí stránku bez vynucených záznamů v historii, přesměrování nebo nečekané mezistránky. Testuj na desktopu i mobilu s aktivními tagy třetích stran; pokud test selže, prozkoumej obsluhu historie/navigace. Pro tuto kontrolu negeneruj placené prokliky reklam. Rozliš běžnou historii tras v aplikaci od uvěznění návštěvníka. Toto chování pokrývají [zásady Googlu o škodlivých praktikách](https://developers.google.com/search/docs/essentials/spam-policies#malicious-practices), včetně případů, kdy ho způsobí reklamní skript třetí strany.
- Hlavička HSTS (bonus)

## Struktura URL

- Čitelné, popisné URL
- Klíčová slova v URL, kde je to přirozené
- Konzistentní struktura
- Žádné zbytečné parametry
- Malá písmena a oddělení pomlčkami (bez diakritiky)
