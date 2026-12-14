# Reverse engineering virálního obsahu

Místo hádání, co funguje, systematicky analyzuj nejúspěšnější obsah ve své nice a vytáhni z něj ověřené vzorce.

## Obsah
- Framework v 6 krocích (Výběr niky, Sběr, Analýza, Playbook, Vlastní hlas, Konverze)
- Vzorec
- Kontrolní seznam pro reverse engineering

## Framework v 6 krocích

### 1. VÝBĚR NIKY – najdi špičkové tvůrce

Najdi 10–20 tvůrců ve svém oboru, kteří soustavně dosahují vysokého zapojení:

**Kritéria výběru:**
- Postují pravidelně (3+× týdně)
- Vysoká míra zapojení vzhledem k počtu sledujících
- Publikum se překrývá s tvým cílovým trhem
- Mix zavedených a nastupujících tvůrců

**Kde je najít:**
- LinkedIn: hledej podle klíčových slov oboru, koukni do „Lidé také zobrazili“
- Twitter/X: zjisti, koho tvá cílová skupina sleduje a s kým se zapojuje
- Použij nástroje jako SparkToro, Followerwonk nebo ruční průzkum
- Sleduj, kdo se objevuje v oborových newsletterech

V ČR: česká nika bývá malá, klidně do výběru zahrň i zahraniční tvůrce ze stejného oboru a zvlášť si označ, které vzorce fungují i na českém publiku.

### 2. SBĚR – posbírej posty ve velkém

Nasbírej 500–1000+ postů od vybraných tvůrců k analýze:

**Nástroje:**
- **Apify** – actory pro scraping LinkedInu a Twitteru
- **Phantom Buster** – automatizace napříč platformami
- **Exportní nástroje** – exportní funkce jednotlivých platforem
- **Ruční sběr** – u menších datových sad kopírování do tabulky

**Jaká data sbírat:**
- Text/obsah postu
- Metriky zapojení (lajky, komentáře, sdílení, uložení)
- Formát postu (jen text, karusel, video, obrázek)
- Čas/den publikace
- Háček/první řádek
- Použité CTA
- Téma

### 3. ANALÝZA – zjisti, co skutečně funguje

Data seřaď a analyzuj, abys našel vzorce:

**Kvantitativní analýza:**
- Seřaď posty podle míry zapojení
- Najdi top 10 % nejúspěšnějších
- Hledej vzorce ve formátech (vedou karusely?)
- Zkontroluj časové vzorce (nejlepší dny/časy)
- Porovnej výkon témat

**Kvalitativní analýza:**
- Jaké háčky používají nejlepší posty?
- Jak dlouhé jsou úspěšné posty?
- Jaké emoční spouštěče se objevují?
- Které formáty se opakují?
- Která témata fungují soustavně?

**Otázky, na které odpovědět:**
- Jaká je průměrná délka nejlepších postů?
- Které typy háčků se nejčastěji objevují v top 10 %?
- Která CTA přinášejí nejvíc komentářů?
- Která témata se nejvíc ukládají/sdílejí?

### 4. PLAYBOOK – sepiš vzorce

Zdokumentuj opakovatelné vzorce, které můžeš použít:

**Vzorce háčků k sepsání:**
```
Vzorec: „[Nečekaná akce] a [překvapivý výsledek]“
Příklad: „Přestal jsem postovat denně a zapojení se mi zdvojnásobilo“
Proč funguje: Mezera ve zvědavosti + kontrariánský postoj

Vzorec: „[Konkrétní počet] [věcí], které [výsledek]:“
Příklad: „7 chyb v cenotvorbě, které mě stály 1,2 milionu korun:“
Proč funguje: Konkrétnost + averze ke ztrátě

Vzorec: „[Kontroverzní názor]“
Příklad: „Studený outreach je mrtvý.“
Proč funguje: Přerušení vzorce + vybízí k debatě
```

**Vzorce formátů:**
- Karusel: Háčkový slide → Problém → Kroky řešení → CTA
- Vlákno: Háček → Slib → Splnění → Shrnutí → CTA
- Příběhový post: Háček → Expozice → Konflikt → Rozuzlení → Ponaučení

**Vzorce CTA:**
- Otázka: „Co byste přidali?“
- Souhlas: „Souhlasíte, nebo ne?“
- Sdílení: „Označte někoho, kdo tohle potřebuje“
- Uložení: „Uložte si to na později“

### 5. VLASTNÍ HLAS – aplikuj principy direct response

Vezmi ověřené vzorce a udělej je svými pomocí těchto principů hlasu:

**„Chytrý kamarád, který na něco přišel“**
- Piš, jako bys kamarádovi posílal radu ve zprávě
- Sdílej objevy, ne přednášky
- Piš „Zjistil jsem, že…“, ne „Měli byste…“
- Buď nápomocný, ne kazatelský

**Konkrétní > vágní**
```
❌ „Vydělal jsem slušné peníze“
✅ „Vydělal jsem 1 147 329 Kč“

❌ „Trvalo to nějakou dobu“
✅ „Trvalo to 47 dní“

❌ „Spousta lidí“
✅ „2 847 lidí“
```

**Krátce. Nadechni se. Doruč.**
- Jedna myšlenka na větu
- Zalamuj řádky velkoryse
- Nech důležité body stát samostatně
- Vytvoř rytmus: krátká, krátká, delší vysvětlení

```
❌ „Tři roky jsem budoval svůj byznys špatně, než jsem konečně pochopil, že klíčem k úspěchu je soustředit se na méně věcí a dělat je výjimečně dobře.“

✅ „3 roky jsem stavěl špatně.

Pak mi to došlo.

Soustřeď se na méně.
Dělej to výjimečně dobře.

Všechno se změnilo.“
```

**Piš z emocí**
- Začni tím, jak ses cítil, ne co jsi udělal
- Používej emoční slova: frustrovaný, nadšený, vyděšený, posedlý
- Ukaž zranitelnost, když je autentická
- Propoj pocit s ponaučením

```
❌ „Tohle jsem se naučil o cenotvorbě“

✅ „Bál jsem se zvednout ceny.

Když jsem posílal ten e-mail, třásly se mi ruce.

Tohle se stalo…“
```

### 6. KONVERZE – proměň pozornost v akci

Přemosti zapojení k byznysovým výsledkům:

**Měkké konverze:**
- Přihlášení k newsletteru v biu/komentářích
- Nabídky zdrojů zdarma v navazujících komentářích
- DM spouštěče („Napište do komentáře X a pošlu vám…“)
- Návštěvy profilu → optimalizovaný profil s jasným CTA

**Přímé konverze:**
- Odkaz v komentářích (na LinkedInu ne v těle postu)
- Kontextové zmínky o produktu v hodnotném obsahu
- Posty s case study, které přirozeně ukazují tvou práci
- „Pokud s tím chcete pomoct, napište mi DM“ (střídmě)

---

## Vzorec

```
1. Najdi, co už funguje (nehádej)
2. Vytáhni vzorce (háčky, formáty, CTA)
3. Navrstvi na ně svůj autentický hlas
4. Testuj a iteruj podle vlastních dat
```

## Kontrolní seznam pro reverse engineering

- [ ] Nalezeno 10–20 špičkových tvůrců v nice
- [ ] Nasbíráno 500+ postů k analýze
- [ ] Seřazeno podle míry zapojení
- [ ] Zdokumentováno top 10 vzorců háčků
- [ ] Zdokumentováno top 5 vzorců formátů
- [ ] Zdokumentováno top 5 vzorců CTA
- [ ] Vytvořeny zásady hlasu (konkrétnost, stručnost, emoce)
- [ ] Ze vzorců sestavena knihovna šablon
- [ ] Nastaveno sledování výkonu vlastního obsahu
