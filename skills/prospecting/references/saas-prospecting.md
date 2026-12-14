# SaaS prospecting — reference

Pro situace, kdy uživatel prodává SaaS nebo digitální služby jiným SaaS firmám / digitálním byznysům.

---

## Signály ICP, na kterých záleží (větev SaaS)

Kromě standardní firmografiky (obor, velikost, geografie) se SaaS prospekty kvalifikují podle:

### Technografické signály

- **Tech stack** — používají doplňkové nástroje (cíl tvé integrace), nebo konkurenční nástroje (příležitost k přechodu)?
- **Nedávné změny stacku** — přidávání/odebírání nástrojů signalizuje aktivní hodnocení dodavatelů
- **Vlastní řešení vs. hotový produkt** — nástroje „na koleni“ často znamenají kupujícího, kterému by tvůj produkt pomohl
- **Signály bezplatného/freemium tarifu** — kdo používá bezplatného konkurenta, může být připravený na upgrade

### Růstové signály

- **Investiční kolo** — Series A / B / C za posledních 6 měsíců = rozpočet + noví lidé + potřeba nástrojů
- **Růst počtu zaměstnanců** — růst o 10 %+ za poslední čtvrtletí signalizuje tlak na škálování
- **Signály z náboru** — konkrétní otevřené pozice (např. „Head of RevOps“ → ICP pro nástroje RevOps)
- **Tempo vývoje produktu** — časté vydávání, nové funkce, články na blogu = zdravý růst
- **Otevřené pozice pro roli tvého kupujícího** — pokud prodáváš Marketing Ops a oni takového člověka nabírají, je to signál

### Signály úpadku (snižují skóre)

- Propouštění v cílovém oddělení
- Investiční kolo před více než 2 lety bez navazujícího
- Produkt nic nevydal 6+ měsíců
- Stránka týmu ukazuje jen zakladatele (velmi raná fáze — nemusí mít rozpočet)

---

## Zdroje pro hledání (větev SaaS)

Kvůli křížovému ověření kombinuj 2+ zdroje.

### Tier 1 — primární hledání

- **Apollo**: firmografická + technografická + kontaktní data. Dobré na sestavení velkých úvodních seznamů.
- **Clay**: waterfall obohacení, vlastní bodování, slučování z více zdrojů. Nejlepší pro kvalitní menší seznamy.
- **ZoomInfo**: firmografika + intent signály na enterprise úrovni. Drahé; od středních firem výš.
- **LinkedIn Sales Navigator**: mapování rozhodovatelů. Používej ručně, nikdy hromadně nescrapuj.

### Tier 2 — technografické / růstové signály

- **BuiltWith**: dotazy na tech stack, hledání webů používajících konkrétní nástroje
- **Wappalyzer**: bezplatné rozšíření prohlížeče + API; lehčí signál o tech stacku
- **Crunchbase**: investiční kola, počet zaměstnanců, zakladatelé
- **Pitchbook**: hlubší data o investorech (enterprise/placené)
- **ProductHunt**: nedávné launche, publikum tvůrců
- **Hacker News / Show HN**: techničtí tvůrci uvádějící produkty

### Tier 3 — nákupní signály

- **Pracovní portály** (LinkedIn Jobs, Indeed, AngelList; v ČR Jobs.cz, StartupJobs.cz): otevřené pozice jako signály
- **RB2B, Warmly nebo Vector**: identifikace návštěvníků (teplá anonymní návštěvnost)
- **GitHub hvězdičky/forky repozitářů konkurence nebo příbuzných projektů**: signál zájmu na úrovni vývojářů (viz `tools/integrations/github.md` a CLI `github-prospects.js`). Obzvlášť silné pro SaaS s vývojářskými nástroji — vývojář, který minulý týden dal hvězdičku `vercel/next.js`, je na trhu pro příbuznou infrastrukturu pro Next.js.
- **Nedávné články na blogu / changelog**: signály o směřování produktu
- **Recenze na G2 zmiňující přechod od konkurence**: výslovný signál nespokojenosti

#### Vzor prospectingu přes GitHub (když jsou publikem vývojáři)

Pro SaaS s vývojářskými nástroji je GitHub jeden z nejkvalitnějších kanálů pro hledání:

1. Urči 3–5 „kotevních“ repozitářů: přímé konkurenty, lídra kategorie, doplňkové nástroje, které tvůj kupující používá
2. Stáhni stargazery (nebo forky pro silnější intent) přes `node tools/clis/github-prospects.js stargazers <owner/repo> --enrich --with-company --format csv`
3. Vyfiltruj uživatele s vyplněným `company` — ty jde v dalších krocích nejsnáz obohatit
4. Zkombinuj s Apollem/Clay/Hunterem a dohledej e-mail podle jména + firmy
5. Před přidáním do seznamu pro outreach validuj v Truelistu

Kompromisy: GitHub přímo poskytne e-mail jen u ~5–20 % uživatelů. Síla je v kvalitě signálu — stargazer specializovaného vývojářského nástroje je skutečně na trhu, což ti samotná firmografika z Apolla neřekne.

---

## Kvalifikační checklist (větev SaaS)

U každého kandidáta ověř:

- [ ] Oborová vertikála odpovídá ICP
- [ ] Velikost firmy (počet zaměstnanců) v rozsahu
- [ ] Tech stack obsahuje (nebo nápadně postrádá) cílovou technologii
- [ ] Fáze financování odpovídá vyspělosti kupujícího
- [ ] Alespoň jeden růstový signál za posledních 90 dní (investice, nábor, tempo vývoje produktu)
- [ ] Ve firmě existuje role rozhodovatele (jmenovitě nebo odvoditelná z pracovních inzerátů)
- [ ] E-mailový kontakt jde ověřit
- [ ] Žádná vylučovací kritéria (zavřená, po akvizici pozastavená, propouštění, mimo ICP)

---

## Výstupní sloupce (větev SaaS)

Doporučené sloupce CSV:

```csv
score,company,domain,industry,size_band,country,funding_stage,last_round_date,tech_stack_match,signal,signal_date,contact_name,contact_title,contact_email,email_status,linkedin_url,source_urls,why_prospect,confidence,verified_date,notes
```

Pro tabulku v chatu zkrať na: Skóre | Firma | Obor | Velikost | Signál | Kontakt | Stav e-mailu | Jistota.

---

## Výběr top cílů pro oslovení (SaaS)

U 3–5 nejlepších Hot leadů upřednostni:

1. **Nejčerstvější silný signál** — investice před 30 dny porazí investici před 9 měsíci
2. **Síla shody tech stacku** — známý integrační partner porazí odvozenou shodu
3. **Jmenovitý rozhodovatel s ověřeným e-mailem** — porazí e-mail odhadnutý podle vzoru role
4. **Jistota z více zdrojů** — shoda Apolla + Crunchbase porazí jeden zdroj

Každý top cíl dostane jednovětné zdůvodnění oslovení, které jmenuje konkrétní signál: „Před 30 dny uzavřeli Series B; nabírají Head of RevOps; ověřený e-mail na VP of Ops.“

---

## Časté chyby (SaaS)

1. **Hromadně přebírat seznamy z Apolla** bez opětovného ověření e-mailů a firmografiky. Zastaralá data jsou normou.
2. **Považovat data o tech stacku za 100% přesná**. BuiltWith i Wappalyzer věci přehlédnou; waterfally v Clay také. Křížově ověřuj.
3. **Cílit na Series C+ jako prodejce SaaS v rané fázi**. Profil kupujícího nesedí — příliš mnoho nákupních překážek, příliš mnoho byrokracie.
4. **Cílit na Pre-Seed/Seed** s produkty, které vyžadují výraznější rozpočet. Nemají rozpočet ani kapacitu na hodnocení.
5. **Ignorovat intent data, když existují** (ZoomInfo Intent, 6sense atd.) — předehřáté signály porazí studené pokaždé.

**V ČR/EU:** čeští SaaS zakladatelé a firmy jsou v Crunchbase a Apollu pokrytí slaběji; investiční kola dohledáš i v českých startupových médiích (např. CzechCrunch) a strukturu firmy v obchodním rejstříku. Pro oslovení platí pravidla v [compliance.md](compliance.md) (oprávněný zájem, zákon č. 480/2004 Sb.).
