# QA při spuštění webu

Kontroly, které provést před spuštěním webu a hned po něm: u nového webu, redesignu, migrace platformy nebo velké nové sekce. Launche produktů tiše selhávají, když se pod nimi rozbije web, a většina těchto chyb není z homepage vidět.

Proveď je ve třech kolech: před přepnutím, při přepnutí a v prvních dvou týdnech po něm.

## Před přepnutím

**Obsah a odkazy**
- [ ] Každá stránka z plánu existuje a má finální text (žádné lorem ipsum, „doplnit“ ani testovací ceny)
- [ ] Projdi testovací web crawlerem a najdi nefunkční interní odkazy a chybějící obrázky
- [ ] Právní stránky (ochrana osobních údajů, obchodní podmínky, zásady cookies) existují a jsou aktuální
- [ ] Kontaktní údaje, ceny a názvy tarifů odpovídají tomu, co říká obchod a podpora
- [ ] U e-shopu v ČR: obchodní podmínky, poučení o odstoupení od smlouvy, reklamační řád a identifikace provozovatele (IČO, sídlo) jsou na webu dohledatelné

**Formuláře a konverze**
- [ ] Odešli každý formulář s testovacím záznamem a ověř, že dorazí do schránky, CRM nebo nástroje, kam má
- [ ] Potvrzovací zprávy a přesměrování fungují a ochrana proti spamu neblokuje skutečná odeslání
- [ ] Měření konverzí se spouští při potvrzeném odeslání, ne při kliknutí na tlačítko (nastavení a test pokrývá skill `conversion-tracking`)
- [ ] Analytika je nainstalovaná jednou, na každé stránce, s odfiltrovanou interní návštěvností
- [ ] Cookie lišta funguje a tagy ji respektují (v ČR/EU se analytické a marketingové cookies nesmí spustit před udělením souhlasu — zákon č. 127/2005 Sb., ePrivacy)

**SEO**
- [ ] Každá stránka má unikátní title, meta description a jeden H1
- [ ] Kanonické tagy míří na produkční doménu, ne na testovací
- [ ] Testovací web je `noindex` nebo chráněný heslem a produkční **není** (nejčastější SEO chyba v den spuštění je přenesení `noindex` z testovacího prostředí)
- [ ] `robots.txt` povoluje stránky, které chceš indexovat; XML sitemapa obsahuje produkční URL
- [ ] Strukturovaná data jsou validní (Rich Results Test pro funkce Googlu, Schema Markup Validator pro vše ostatní)
- [ ] U migrace: mapa přesměrování je nahraná a otestovaná na vzorku starých URL (viz reference k platformám a migracím ve skillu `site-architecture`)

**Výkon a přístupnost**
- [ ] Core Web Vitals jsou na klíčových šablonách na mobilu přijatelné
- [ ] Stránky fungují na mobilu, v Safari a v prohlížečích uvnitř aplikací (LinkedIn, Instagram, Facebook)
- [ ] Obrázky mají alt text; formuláře mají popisky; funguje ovládání klávesnicí
- [ ] Open Graph obrázky a titulky se při sdílení URL zobrazují správně

**Rollback**
- [ ] Víš, jak na této platformě udělat rollback, a někdo si to už jednou vyzkoušel. Příklady: Vercel a Netlify povýší předchozí deployment; Webflow obnoví zálohu webu; WordPress obnoví zálohu z pluginu nebo snapshot u hostingu; Ploy ◆ povýší předchozí deploy na obrazovce Deploys (jeho CLI vždy publikuje do produkce, bez testovacího cíle, takže si před publikováním udělej náhled). U Shoptetu ověř, jak obnovit šablonu a nastavení, protože tam klasický rollback deploymentu není.
- [ ] Pokud přepnutí zahrnuje změny DNS, sniž TTL den předem

◆ označuje [ověřeného partnera](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md#verified-partners) tohoto repozitáře: jde o zveřejnění vztahu, ne o doporučení.

## Při přepnutí

- [ ] Nasaď přesměrování ve stejnou chvíli jako nový web
- [ ] Ověř, že HTTPS funguje na každém hostname (`www` i holá doména) a jeden přesměrovává na druhý
- [ ] Načti 10 nejnavštěvovanějších stránek a zkontroluj obsah, title, canonical a stav 200
- [ ] Odešli jeden skutečný formulář a ověř, že dorazí všude, kam má
- [ ] Odešli sitemapu do Search Console a Bing Webmaster Tools (pro český trh i do Seznam Webmaster)
- [ ] Znovu zkontroluj, že produkce není `noindex`

## První dva týdny

- [ ] Search Console: první týden denně sleduj pokrytí a chyby 404, pak týdně; chybějící přesměrování opravuj, jak se objeví
- [ ] Porovnej návštěvnost a konverze se stejným obdobím předtím, stránku po stránce, ne jen v součtu
- [ ] Ověř, že konverze přicházejí do každé reklamní platformy (včetně Skliku, pokud ho používáš) v očekávaném objemu
- [ ] Oprav interní odkazy, které stále míří na přesměrované URL
- [ ] Sesbírej chyby, které hlásí tým a zákazníci, a rozhodni, co je naléhavé
