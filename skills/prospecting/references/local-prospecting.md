# Prospecting místních malých firem — reference

Pro situace, kdy uživatel prodává místním malým firmám — obchodům, posilovnám, restauracím, salonům, ordinacím, firmám s odbornými službami, řemeslníkům, realitním kancelářím, fitness studiím, zubním ordinacím.

Převzato a zobecněno ze vzoru local-client-prospector (hledání s pomocí prohlížeče + klasifikace stavu webu + bodování podle vzdálenosti).

---

## Signály ICP, na kterých záleží (větev Local SMB)

### Provozní signály

- **Aktivní provoz** — aktualizovaný profil Google Business Profile, nedávné recenze, nedávné změny otevírací doby
- **Nedávná aktivita** — právě otevřeno, zveřejněná pravidelná otevírací doba, nedávné fotky nahrané majitelem
- **Zapojení zákazníků** — majitel odpovídá na recenze, publikuje na sociálních sítích, aktivní rezervační kalendář (u služeb)

### Signály online přítomnosti (hlavní osa kvalifikace malých firem)

Referenční skill local-client-prospector používá jako primární kvalifikaci **stav webu** — převezmi to přímo. Čtyři kategorie:

| Stav | Definice | Typický výsledek |
|--------|-----------|-----------------|
| **Web nenalezen** | Po křížově ověřeném hledání neexistuje žádný věrohodný samostatný web | **Hot prospekt** pro služby webu/marketingu |
| **Jen sociální sítě** | Jen Facebook, Instagram, WhatsApp, Linktree, rezervační portál nebo stránka na marketplace — žádný samostatný web | **Hot prospekt** pro služby webu/marketingu |
| **Slabý web** | Samostatný web existuje, ale je zastaralý, rozbitý, velmi chudý, nefunguje na mobilu nebo nemá jasný kontakt/konverzní cestu | **Warm prospekt** pro službu obnovy / přestavby |
| **Má web** | Existuje věrohodný moderní samostatný web | **Slabý prospekt**, pokud neplatí jiné signály (např. slabé SEO, slabý konverzní design) |

### Signály vzdálenosti

- **Vzdálenost** od místa uživatele nebo oblasti, kde poskytuje služby
- **Hustota** — shluky podobných firem v jedné oblasti = příležitost cílit na čtvrť
- **Doba dojezdu** — užitečné, když je potřeba osobní návštěva, instalace nebo poskytnutí služby na místě

### Signály úpadku

- Trvale zavřeno (banner v Google Maps)
- Recenze ustaly nebo byl záznam firmy nahlášen jako zavřený
- Poslední aktivita (recenze, příspěvek) před více než 12 měsíci

---

## Zdroje pro hledání (větev Local SMB)

### Primární

- **Google Maps** (prohlížeč, ručně) — vyhledej „kategorie poblíž [místo]“ a projdi viditelné výsledky. Údaje křížově ověř. Nic hromadně neextrahuj.
- **Yelp** — sekundární ověření; doplňkové kategorie (v ČR má Yelp slabé pokrytí)
- **Bing Local / Apple Maps** — jiné pokrytí u menších firem
- **Hledání stránek na Facebooku** — mnoho malých firem má jen Facebook
- **V ČR: Firmy.cz a Mapy.com** — katalog Seznamu s kategoriemi, recenzemi a otevírací dobou; u řady místních firem lepší pokrytí než Google Maps. Platí stejné pravidlo: ručně, bez hromadné extrakce.

### Křížové ověření

- **Vlastní web firmy** (pokud existuje)
- **Oborové katalogy** (např. Healthgrades pro zdravotnictví, OpenTable pro restaurace, Avvo pro právníky; v ČR třeba Zubari, Restu nebo Seznam advokátů ČAK — podle oboru)
- **Seznamy místní hospodářské komory**
- **Státní obchodní registry** pro stav registrace firmy (v ČR ARES, obchodní a živnostenský rejstřík — IČO, sídlo, zda subjekt není v likvidaci)
- **Výsledky hledání „[název firmy] [město]“** pro zjištění přítomnosti mimo mapy

---

## Postup výzkumu v prohlížeči

1. Otevři prohlížeč a v Google Maps (v ČR i v Mapy.com / Firmy.cz) vyhledej kategorii poblíž `base_location`
2. Sestav seznam kandidátů z viditelných místních výsledků, výsledků vyhledávání a veřejných katalogů
3. U každého kandidáta projdi veřejné zdroje a vyplň povinná pole
4. Vyhledej přesný název firmy plus město/obec a zjisti, zda existuje samostatný web
5. Zařaď stav webu podle tabulky výše
6. Označ jistotu: Vysoká (2+ zdroje), Střední (1 zdroj + konzistentní doklady), Nízká (neúplné/nejednoznačné)

Když uživatel výslovně požádá o subagenty A subagenti jsou k dispozici, rozděl kandidáty do nepřekrývajících se dávek a každého subagenta požádej jen o ověření stavu webu/sociálních sítí/kontaktu. Na primární hledání subagenty nepoužívej, pokud by práci zpomalili.

### Volitelně: programové ověření pomocí Firecrawl nebo Browserbase

Jakmile máš URL webu kandidáta (nalezenou ručním hledáním v mapách/na Yelpu), můžeš klasifikaci stavu webu zrychlit programovým načtením URL:

- **Firecrawl** pro jednoduché čtení „je web živý, moderní, funguje na mobilu, má konverzní cestu“ — vrací čistý markdown, který můžeš prohlédnout
- **Browserbase**, když web kandidáta vyžaduje vykreslení JS, má dialog souhlasu s cookies nebo potřebuješ stav relace

**Striktní hranice**: používej je na URL jednotlivé firmy. **Nemiř** jimi na Google Maps, Yelp ani žádnou platformu, jejíž podmínky zakazují hromadnou extrakci — hledání zůstává ruční.

Podrobnosti nastavení viz [data-sources.md](data-sources.md).

---

## Kvalifikační checklist (větev Local SMB)

- [ ] Firma je aktivní (nedávné recenze nebo aktivita za posledních 6 měsíců)
- [ ] Kategorie odpovídá službě, kterou uživatel nabízí
- [ ] Vzdálenost v cílovém okruhu
- [ ] Stav webu zařazen
- [ ] Ověřený telefon nebo jiný kontaktní kanál
- [ ] Alespoň jeden další zdroj potvrzuje, že firma na uvedené adrese funguje
- [ ] Nejde o duplicitu / pobočku řetězce / kategorii mimo rozsah
- [ ] Není trvale zavřeno

---

## Bodování leadů (Local SMB)

Použij tuto jednoduchou škálu (odpovídá vzoru local-client-prospector):

| Skóre | Kritéria |
|-------|----------|
| **Hot** | Web nenalezen NEBO jen sociální sítě + uvedený telefon + aktivní provoz + v cílovém okruhu |
| **Warm** | Slabý web, slabá online prezentace nebo jen stránka na marketplace/rezervačním portálu |
| **Cold** | Už má dobrý web NEBO nízká jistota |
| **Skip** | Zavřeno, duplicita, mimo okruh, irelevantní kategorie nebo nejde o obchodní prospekt |

---

## Výstupní sloupce (větev Local SMB)

Tabulka v chatu (≤15 řádků):

```
| Skóre | Provozovna | Kategorie | Oblast | Vzdálenost | Stav webu | Web/sociální sítě | Telefon | Proč jde o prospekt | Jistota |
```

CSV:

```csv
score,business,category,area,distance_km,website_status,website_url,social_urls,phone,email,source_urls,why_prospect,confidence,verified_date,notes
```

Pravidla:
- „Proč jde o prospekt“ drž krátké a akční
- Místo prázdných polí použij `Nenalezeno`
- Odkazy na zdroje uváděj střídmě, ne všechny
- Za tabulku přidej **Nejlepší cíle pro první oslovení** se 3 top leady a jedním praktickým důvodem u každého
- Pokud je jistota nízká, uveď přesně, co zůstává nejisté

---

## Výběr top cílů pro oslovení (Local SMB)

U 3 nejlepších Hot leadů upřednostni:

1. **Bez webu / jen sociální sítě + uvedený telefon** = nejjasnější příležitost pro službu
2. **Vysoký počet recenzí** = aktivní, zavedená firma se skutečnými zákazníky
3. **Recenze s odpověďmi majitele** = angažovaný majitel = vyšší šance, že bude zvažovat dodavatele
4. **Shoda oboru s tvou specializací** porazí obecnou shodu kategorie

Zdůvodnění každého top cíle má být jedna věta, která jmenuje mezeru a signál: „Nemá samostatný web (křížově ověřeno); 80+ recenzí na Googlu s odpověďmi majitele; 2 km od cílové oblasti.“

---

## Poznámky k právu a podmínkám (specifické pro Local SMB)

Místní větev je ze všech tří režimů nejcitlivější na scraping. Konkrétně:

- **Podmínky služby Google Maps** zakazují hromadnou extrakci. Návštěvy v prohlížeči ber jako výzkum, ne jako získávání dat.
- **Neukládej do CRM úplná Place ID z Google Maps** — podmínky omezují ukládání dat z Map.
- **Jen veřejné firemní kontaktní kanály**: zveřejněný telefon, kontaktní formulář, e-mail info@. Neoslovuj jednotlivé zaměstnance přes jejich osobní kanály.
- **Jméno majitele/provozovatele zveřejněné na vlastním webu firmy** je v pořádku použít. Pokud ho máš jen z LinkedInu, označ zdroj.
- **V ČR/EU:** řada místních firem jsou OSVČ — jejich jméno, telefon a e-mail jsou osobní údaje podle GDPR, i když podnikají. Pro zpracování potřebuješ právní základ (typicky oprávněný zájem s balančním testem). E-mail nebo SMS s nabídkou je obchodní sdělení podle zákona č. 480/2004 Sb. — bez předchozího souhlasu je rizikové; bezpečnější je telefonát na zveřejněné firemní číslo (v souladu se zákonem č. 127/2005 Sb.), osobní návštěva nebo kontaktní formulář. Viz [compliance.md](compliance.md).

---

## Časté chyby (Local SMB)

1. **Hromadný scraping Google Maps** — nejrychlejší cesta, jak porušit podmínky a přijít o výzkumný kanál.
2. **Brát data z Google Maps jako pravdu** — záznamy zastarávají. Křížově ověř otevírací dobu, stav a recenze.
3. **Vynechat křížovou kontrolu stavu webu** — to, že v mapách „není web“, neznamená, že web neexistuje; před zařazením vyhledej přesný název na webu.
4. **Cílit jen na největší firmy** — ty už obsluhují jiní dodavatelé. Nedostatečně obsloužená příležitost jsou malé firmy se 2–5 zaměstnanci.
5. **Obecný outreach na všechny Hot leady** — místní malé firmy reagují lépe na oslovení, které jmenuje jejich konkrétní mezeru („Všiml jsem si, že se vám na mobilu nezobrazuje jídelní lístek“), než na obecné nabídky.
6. **Automaticky přeskakovat řetězce a franšízy** — někdy je kupujícím franšízant, který má pravomoc nad místním marketingem. Před přeskočením ověř.
