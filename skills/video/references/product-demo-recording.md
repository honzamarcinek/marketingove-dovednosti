# Nahrávání produktového dema

Převzato z příspěvku od @klepfish (PR #345).

Jak nahrát skriptované, opakovatelné demo funkce webové aplikace (registrace, onboarding, tok nastavení, práce s dashboardem) ovládáním aplikace v headless Chromiu přes Playwright. Výstupem je MP4 s titulkovou kartou, titulky ke scénám, viditelným kurzorem a volitelným TTS komentářem.

## Kdy použít tento formát

| Situace | Formát |
|-----------|--------|
| Tok funkce, který budeš nahrávat znovu při každém vydání | **Skriptovaný záznam v aplikaci** (tento návod) |
| Komentovaný průchod, kde záleží na osobnosti | Živý záznam obrazovky (Loom, Screen Studio, Tella) |
| Hero na homepage nebo launch video s motion designem | Programový (Hyperframes/Remotion) nad záznamy obrazovky |
| Vysvětlující video s mluvící hlavou a prostřihy do UI | AI avatar plus záznam obrazovky |
| Obchodní demo na míru jednomu prospektu | Živý záznam, nebo nástroj pro interaktivní dema |

Skriptovaný záznam se vyplatí, když:
- Se UI často mění a potřebuješ video přegenerovat během minut
- Chceš pixelově identické běhy (stejná data, stejné tempo, žádné cukání myši)
- Demo musí běžet proti lokálnímu nebo staging buildu ještě před launchem
- Několik toků potřebuje stejný značkový vzhled

Vynech ho u jednorázového videa, kde by lidský záznam trval deset minut.

## Referenční implementace

Funkční skripty přispěvatele (šablona rekordéru a narrator) jsou v historii tohoto repozitáře na pevném commitu:

https://github.com/coreyhaines31/marketingskills/tree/37cb655f4017ccec2680f9fa5f3c13e6eed36a7d/skills/feature-demo/scripts

Potřebují Node 18+, Playwright a ffmpeg. Ber je jako referenční implementaci ke zkopírování a úpravě. Workflow níže je napsané tak, abys ho dokázal postavit i bez nich.

## Před nahráváním

Zjisti:
1. **Publikum a produkt** — prospekti, stávající zákazníci, vývojáři, nebo interní QA. Určuje tón titulků (pro prospekty bez žargonu, pro vývojáře s detaily implementace) a tempo.
2. **Vstupní URL a seznam scén** — jeden řádek na scénu. Seznam scén zároveň slouží jako titulky, takže každý řádek napiš jako titulek, který chceš mít na obrazovce.
3. **Stav přihlášení** — začíná demo přihlášené? Naplánuj naplněného (seeded) uživatele plus programové přihlášení nebo vložené cookies.
4. **Komentář** — výchozí je bez zvuku s titulky. Voiceover přidej, jen když o něj někdo požádá.
5. **Značka** — název aplikace, demo doména pro falešný adresní řádek, barvy pozadí a akcentu titulkové karty, volitelně SVG logo. Pokud existuje produktový marketingový kontext, vezmi je odtud.

## Workflow nahrávání

### 1. Spusť aplikaci lokálně

Spusť aplikaci na stabilní URL (např. `http://127.0.0.1:8000`). Funguje jakýkoli stack, protože rekordér potřebuje jen HTTP a stránku, která se vykreslí v headless Chromiu. Nejdřív ji otevři ve skutečném prohlížeči a jednou proklikej celý tok. Před prvním během si přečti sekci se záludnostmi níže.

### 2. Nainstaluj nástroje

```bash
npx playwright install chromium --with-deps
which ffmpeg || brew install ffmpeg   # nebo apt-get install ffmpeg
```

### 3. Nastav kontext prohlížeče

Vytvoř kontext s:
- `viewport` a `recordVideo.size` nastavenými na stejnou velikost (1280×800 je dobrý výchozí bod)
- `bypassCSP: true`, aby vložené překryvy nebyly blokované
- `ignoreHTTPSErrors: true`, pokud servíruješ self-signed certifikát
- `addInitScript`, který při každém načtení stránky vloží překryv (lištu titulků, odznak kroku, falešný kurzor)

Při startu kontextu si zaznamenej `Date.now()`. Každý titulek loguje svůj posun od tohoto okamžiku, díky čemuž se pak dá sladit komentář.

### 4. Napiš tok jako kroky

Zabal každou scénu do helperu `step(label, caption, fn, { mode })`, který:
1. Zobrazí titulek v liště a zaloguje `{ step, text, offsetMs }` do pole časování
2. Počká po dobu komentáře (viz režimy kroků)
3. Spustí akce Playwrightu ve `fn`
4. Při selhání uloží screenshot pojmenovaný podle labelu pro diagnostiku

Zásady:
- **Titulky o 50–80 znacích** se dobře čtou a pauzy zůstanou krátké
- **Zobrazuj odznak „KROK N / CELKEM“**, aby diváci věděli, jak dlouho demo trvá
- **Na začátku resetuj stav backendu**, pokud demo používá pevný účet (viz záludnosti)
- **Používej explicitní čekání** (`waitForURL`, `getByRole(...).waitFor()`) místo pevných pauz

Než přidáš kurzor nebo komentář, počkej na viditelný důkaz, že se akce dokončila. Demo nastavení může ukazovat novou volbu, zatímco uložená hodnota je pořád stará. Výsledek zkontroluj až po akci Save.

```js
await page.getByRole('combobox', { name: 'Digest schedule' }).selectOption('Weekly');
await page.getByRole('button', { name: 'Save changes' }).click();
await page.getByRole('status').filter({ hasText: /^Saved schedule: Weekly$/ }).waitFor({ state: 'visible' });
```

U trvalého nastavení stránku znovu načti a uloženou hodnotu zkontroluj ještě jednou. Ve finálním MP4 si pusť pasáž po kliknutí a ověř, že je výsledek ve velikosti, ve které video odevzdáváš, čitelný.
### 5. Zviditelni kurzor

Playwright spouští DOM události bez viditelného ukazatele, takže diváci nevidí, na co se kliklo. Vlož falešný element kurzoru a zabal kliky a vyplňování do helperů:
- `clickWithCursor(locator)` posune cíl do viditelné oblasti, animuje kurzor do jeho středu (~500 ms), přehraje vlnku kliknutí a pak klikne
- `fillWithCursor(locator, value)` udělá totéž a pak píše

Drž cíle nad lištou titulků, aby nikdy nezakryla element, na který se kliká.

### 6. Přidej titulkovou kartu a rámeček prohlížeče

- **Titulková karta** — vyrenderuj PNG přes celý snímek s logem (nebo textovou značkou) na pozadí značky s podtržením v barvě akcentu. Podrž ji na začátku videa. Zároveň poslouží jako náhledový obrázek.
- **Rámeček prohlížeče** — vyrenderuj lištu záložek a adresní řádek s `demoDomain + path` jako samostatné PNG a pak ho přes ffmpeg postav nad záznam. Skutečná localhost URL se tak do videa nedostane.

### 7. Export

Zapiš pole časování do JSON souboru vedle `.webm`. Pro verzi bez zvuku s titulky a rámečkem:

```bash
ffmpeg -y -i recording.webm -i browser-frame.png \
  -filter_complex "[1:v][0:v]vstack=inputs=2" \
  -c:v libx264 -crf 23 out.mp4
```

Ořízni prázdné snímky prvního vykreslení na začátku (začni asi 150 ms před posunem prvního titulku). Exportuj v poměru stran cílové platformy.

## Režimy kroků

Každý krok volí, kdy se přehraje komentář vzhledem k jeho akci. Díky tomu zůstane zvuk a obraz sladěný.

| Režim | Pořadí | Použij pro |
|------|-------|---------|
| **before** (výchozí) | Titulek a komentář doběhnou, pak proběhne akce | Přechody: klik, který naviguje na novou stránku |
| **during** | Komentář a akce běží paralelně; obojí musí doběhnout | Viditelné akce na místě: vyplnění formuláře, přetažení, otevření menu |
| **after** | Proběhne akce, pak titulek a komentář | Popis stavu, který akce právě vytvořila (zřídka) |

**Proč je before výchozí:** pokud navigační klik proběhne brzy, mluvčí dál popisuje starou stránku, zatímco divák už je na nové. Celé video pak působí posunuté o jednu scénu.

**Volba režimu:**

| Scéna | Režim |
|-------|------|
| Klik na tlačítko a stránka naviguje | `before` |
| Vyplnění formuláře nebo psaní do pole | `during` |
| Přeskočení nebo zavření, pak navigace | `before` |
| Najetí myší nebo otevření menu bez navigace | `during` |
| Příchod na finální stav (dashboard, obrazovka úspěchu) | `during` |
| Klik, který otevře modal, jenž chceš popsat | `before` |

Klipy komentáře obvykle trvají 3–7 sekund, zatímco akce 1,5–2 sekundy. S jedním pevným režimem pro všechny kroky se obojí během dlouhého dema rozjede.

## Záludnosti lokálních aplikací

### Cookies `Secure; SameSite=None` jsou přes HTTP odmítnuty

Prohlížeče nenastaví cookies `Secure` přes čisté HTTP na jiném hostu než localhost (např. IP v LAN nebo vlastní vývojová doména), takže session nikdy nezůstane a každá navigace přesměruje na přihlášení. `http://localhost` se obvykle považuje za zabezpečený a je v pořádku. Jinak buď pro nahrávací běh vypni příznak `Secure` (`SameSite=None` vyžaduje `Secure`, takže zároveň přepni na `SameSite=Lax`; často přes env příznak), nebo servíruj HTTPS se self-signed certifikátem a `ignoreHTTPSErrors: true`.

### Přísná CSP blokuje překryv

Politika `style-src 'self'` bez `unsafe-inline` blokuje inline styly lišty titulků a kurzoru. Nech v kontextu `bypassCSP: true`.

### Pád SPA při startu vytvoří prázdné video

Chybějící env proměnná, která vyhodí výjimku při bootstrapu (realtime klient nebo konstruktor analytiky s prázdným klíčem), nechá stránku prázdnou a rekordér ji bez stížností nahraje. Nejdřív ověř, že se stránka vykreslí ve skutečném prohlížeči. Ořezání začátku rozbitou stránku nezachrání.

### Stav se mezi běhy hromadí

Opakované běhy proti pevnému účtu po sobě nechávají řádky navíc, kvůli kterým jsou textové selektory nejednoznačné (nová volba v modalu i zbylá karta odpovídají obě). Přidej na začátek skriptu reset, který vymaže jen řádky, kterých se demo dotýká, nástrojem tvého stacku (`rails runner`, `php artisan tinker`, SQL jednořádek, volání admin API). Při volání shellu používej pole argumentů ve `spawnSync`, aby shell neexpandoval proměnné. Dema, která při každém běhu registrují nový náhodný e-mail, mohou tento krok vynechat.

### Env proměnné mířící na produkci

Některé session agentů exportují `DB_HOST` nebo `DB_PASSWORD` pro produkční databázi. Jakýkoli reset nebo seed příkaz, který zdědí prostředí shellu, zasáhne produkci. Předávej podřízeným procesům explicitní env s lokálním hostem databáze místo přeposílání `process.env`.

### Vrať konfiguraci určenou jen pro nahrávání

Příznaky cookies a přepsané env proměnné změněné kvůli nahrávání vrať před commitem zpět, aby diff obsahoval jen skript rekordéru.

## Volitelný komentář

Komentář používá titulky jako scénář.

1. **Vygeneruj jeden klip na titulek** u poskytovatele TTS. Neutrální možnosti jsou ElevenLabs (expresivní hlasy, široká knihovna hlasů) a TTS API od OpenAI (jednoduché, levné). Klipy cachuj podle kroku, aby opakované nahrávání přeskočilo API. U českého komentáře si nejdřív ověř kvalitu výslovnosti zvoleného hlasu.
2. **Používej skutečné délky klipů jako čekání kroků.** Změř každý klip přes `ffprobe` a použij to v časování `before`/`during`. Bez TTS počítej zhruba s 12 znaky za sekundu.
3. **Namluv titulkovou kartu** jednovětým úvodem stejným hlasem.
4. **Smíchej přes ffmpeg** — posuň každý klip na posun jeho titulku (`adelay`), odsuň klip, který by se překrýval s předchozím, smíchej přes `amix` a prodluž konec videa (`tpad=stop_mode=clone`), pokud zvuk běží déle než obraz.

**API klíče:** TTS klíč patří do proměnné prostředí (např. `ELEVENLABS_API_KEY`) nebo správce tajemství, odkud ho skript načte za běhu. Nikdy uživatele nežádej, aby klíč vložil do chatu, a nikdy ho nezapisuj do repozitáře ani do commitnutého souboru `.env`. Pokud klíč není nastavený, řekni uživateli, kterou proměnnou má nastavit ve svém shellu, a mezitím se vrať k nahrávce bez zvuku. Pokud uživatel klíč do chatu přesto vloží, nepoužívej ho: řekni mu, ať ho zrotuje, protože logy chatu nejsou bezpečné místo pro tajemství.

## Checklist předání

- [ ] Stránka se před nahráváním správně vykreslí ve skutečném prohlížeči
- [ ] Session přetrvá napříč navigacemi (kontrola cookies)
- [ ] Každý krok používá správný režim
- [ ] Kurzor je vidět u každého kliku a vyplnění
- [ ] Titulky jsou čitelné a nikdy nezakrývají aktivní element
- [ ] Výsledek každé důležité akce je v odevzdaném MP4 čitelný
- [ ] Falešný adresní řádek ukazuje veřejnou doménu
- [ ] Titulková karta funguje jako náhledový obrázek
- [ ] Konfigurace určená jen pro nahrávání je vrácená
- [ ] MP4 předané s jednořádkovým shrnutím toho, co ukazuje
