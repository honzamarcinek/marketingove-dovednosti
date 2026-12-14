# Automatizační playbooky

Recepty workflow pro HubSpot, Salesforce, plánovací nástroje a automatizaci napříč nástroji.

## Recepty workflow v HubSpotu

### 1. Upozornění na MQL a přiřazení

**Název:** MQL Notification and Task Creation
**Spouštěč:** Vlastnost kontaktu „Lifecycle Stage“ se změní na „Marketing Qualified Lead“
**Akce:**
1. Rotace vlastníka kontaktu v obchodním týmu (round-robin)
2. Interní e-mailová notifikace vlastníkovi kontaktu s kontextem leadu
3. Vytvořit úkol: „Follow-up s [jméno kontaktu]“ — termín za 4 hodiny
4. Slack notifikace do kanálu #sales-alerts
5. Zařadit do sekvence „MQL Follow-Up“ (pokud používáte HubSpot Sequences)
**Výsledek:** Každý MQL je okamžitě přiřazen s jasným SLA
**Poznámky:** Nastav kritéria zařazení tak, aby vyloučila leady, které už obchodník vlastní

---

### 2. Eskalace SLA u MQL

**Název:** MQL SLA Breach Alert
**Spouštěč:** Vlastnost kontaktu „Lifecycle Stage“ se rovná „MQL“ A „Days since last contacted“ je větší než 0,5 (12 hodin)
**Akce:**
1. Interní e-mail vlastníkovi kontaktu: „Varování SLA: [jméno kontaktu] nebyl kontaktován“
2. Pokud ani po 24 hodinách není aktivita → upozornění obchodnímu manažerovi
3. Pokud ani po 48 hodinách není aktivita → přeřaď vlastníka kontaktu rotací, pokud se tým dohodl na pravidle přeřazení; jinak upozorni manažera a vlastníka ponech (viz [inbound-routing.md](inbound-routing.md))
4. Vytvořit úkol pro nového vlastníka: „Urgentní: Kontaktovat [jméno kontaktu] — přeřazeno kvůli porušení SLA“
**Výsledek:** Žádný MQL nezůstane bez práce déle než 48 hodin
**Poznámky:** Vyluč kontakty, u nichž je typ poslední aktivity „Call“ nebo „Meeting“ (už probíhá kontakt)

---

### 3. Aktualizace lead scoringu a povýšení na MQL

**Název:** Auto-MQL on Score Threshold
**Spouštěč:** Vlastnost kontaktu „HubSpot Score“ je větší nebo rovna 65
**Akce:**
1. Nastavit fázi životního cyklu na „Marketing Qualified Lead“
2. Nastavit „MQL Date“ na aktuální datum
3. Vyřadit z marketingových nurturingových workflow
4. Spustit workflow upozornění na MQL (recept č. 1)
**Výsledek:** Leady se automaticky povýší na MQL, když dosáhnou prahu skóre
**Poznámky:** Přidej seznam pro vyloučení stávajících zákazníků a konkurentů

---

### 4. Notifikace o domluvené schůzce

**Název:** Meeting Booked Alert to AE
**Spouštěč:** U kontaktu je zalogovaná aktivita schůzky (přes Calendly/HubSpot meetings)
**Akce:**
1. Interní e-mail vlastníkovi kontaktu s detaily schůzky
2. Aktualizovat vlastnost kontaktu „Last Meeting Booked“ na aktuální datum
3. Pokud je fáze životního cyklu „Lead“ → změnit na „MQL“
4. Vytvořit úkol: „Příprava na schůzku s [jméno kontaktu]“ — termín 1 hodinu před schůzkou
5. Slack notifikace do kanálu #meetings
**Výsledek:** AE jsou na každou schůzku připravení s plným kontextem
**Poznámky:** Do notifikačního e-mailu zahrň nedávno zobrazené stránky a stažený obsah

---

### 5. Předávka do CS po closed-won

**Název:** Customer Onboarding Trigger
**Spouštěč:** Fáze obchodu se změní na „Closed Won“
**Akce:**
1. Změnit fázi životního cyklu přidruženého kontaktu na „Customer“
2. Nastavit datum „Customer Since“ na aktuální datum
3. Přiřadit vlastníka kontaktu členovi CS týmu (podle segmentu/teritoria)
4. Vytvořit úkol pro CS: „Naplánovat kickoff hovor s [název firmy]“ — termín za 2 pracovní dny
5. Zařadit kontakt do e-mailové sekvence „Customer Onboarding“
6. Interní notifikace CS manažerovi
7. Odebrat ze všech obchodních sekvencí
**Výsledek:** Plynulá předávka z obchodu do customer success
**Poznámky:** Do notifikace pro CS zahrň poznámky k obchodu, hodnotu smlouvy a klíčové stakeholdery

---

### 6. Upozornění na zatuchlý obchod

**Název:** Pipeline Hygiene — Stale Deal Detection
**Spouštěč:** Vlastnost obchodu „Days in current stage“ je větší než [2× průměr pro danou fázi]
**Akce:**
1. Interní e-mail vlastníkovi obchodu: „Upozornění na zatuchlý obchod: [název obchodu] je ve fázi [fáze] už [X] dní“
2. Vytvořit úkol: „Aktualizovat nebo uzavřít [název obchodu]“ — termín za 3 pracovní dny
3. Pokud ani po 7 dnech není aktualizace → upozornit obchodního manažera
4. Přidat do seznamu na dashboardu „Stale Deals“
**Výsledek:** Pipeline zůstává čistá a forecast přesný
**Poznámky:** Prahy přizpůsob jednotlivým fázím (Discovery: 14 dní, Nabídka: 10 dní, Vyjednávání: 21 dní)

---

### 7. Návrat recyklovaného leadu do nurturingu

**Název:** MQL Recycling to Nurture
**Spouštěč:** Vlastnost kontaktu „Sales Rejection Reason“ je vyplněná (jakákoli hodnota)
**Akce:**
1. Změnit fázi životního cyklu na „Recycled“
2. Vrátit skóre zapojení na výchozí hodnotu (fit skóre zůstává)
3. Zařadit do sekvence „Recycled Lead Nurture“ (nižší frekvence)
4. Nastavit „Recycle Date“ na aktuální datum
5. Nastavit spouštěč opětovného zařazení: pokud HubSpot Score znovu překročí práh, znovu spustit MQL workflow
**Výsledek:** Odmítnuté leady dostanou druhou šanci, aniž by ucpávaly pipeline
**Poznámky:** Konverzní poměr recyklovaných leadů na MQL sleduj jako samostatnou metriku

---

### 8. Přehled aktivit leadů

**Název:** Daily Lead Activity Summary
**Spouštěč:** Plánovaně — denně v 8:00 místního času
**Akce:**
1. Filtrovat kontakty: fáze životního cyklu je „SQL“ nebo „Opportunity“ A měly za posledních 24 hodin aktivitu na webu
2. Poslat každému vlastníkovi kontaktu souhrnný e-mail s aktivitou jeho leadů
3. Zahrnout: navštívené stránky, stažený obsah, otevřené/prokliknuté e-maily
**Výsledek:** Obchodníci začínají každý den s vědomím, které leady jsou aktivní
**Poznámky:** Zahrň jen leady se smysluplnou aktivitou (vyluč jednotlivé návštěvy domovské stránky)

---

## Ekvivalenty ve Salesforce Flow

### 1. Upozornění na MQL a přiřazení (Salesforce Flow)

**Typ:** Record-Triggered Flow
**Objekt:** Lead
**Spouštěč:** Pole leadu „Status“ se změní na „MQL“
**Kroky flow:**
1. Get Records: dotaz na vlastní objekt „Rep Assignment“ pro dalšího dostupného obchodníka
2. Update Records: nastavit Lead Owner na přiřazeného obchodníka
3. Create Records: vytvořit Task — „Contact MQL: {Lead.Name}“ s termínem = NOW + 4 hodiny
4. Action: poslat e-mailové upozornění novému vlastníkovi leadu
5. Update Records: aktualizovat časové razítko posledního přiřazení v „Rep Assignment“
**Poznámky:** Ke správě stavu round-robinu použij vlastní objekt „Rep Assignment“

### 2. Eskalace SLA (Salesforce Flow)

**Typ:** Scheduled-Triggered Flow
**Plán:** Každé 4 hodiny v pracovní době
**Kroky flow:**
1. Get Records: leady, kde Status = „MQL“ A LastActivityDate < TODAY - 1
2. Decision: Je lead starší než 48 hodin bez aktivity?
   - ANO → upozornit manažera a vytvořit urgentní úkol; dalšímu obchodníkovi přeřadit jen podle dohodnutého pravidla přeřazení
   - NE → poslat připomínací e-mail současnému vlastníkovi
**Poznámky:** Pro upozornění v reálném čase při prvním přiřazení zkombinuj s Process Builderem

### 3. Automatizace fází pipeline (Salesforce Flow)

**Typ:** Record-Triggered Flow
**Objekt:** Opportunity
**Spouštěč:** Aktualizace pole Stage
**Kroky flow:**
1. Decision: Na jakou fázi se změnilo?
2. Pro každou fázi:
   - **Discovery:** vytvořit úkol „Vyplnit discovery dotazník“
   - **Demo:** vytvořit úkol „Připravit demo prostředí“
   - **Proposal:** vytvořit úkol „Odeslat nabídku“ + upozornit deal desk, pokud ACV > 25 000 USD
   - **Closed Won:** spustit předávku do CS (vytvořit Case, přiřadit vlastníka v CS, poslat uvítací e-mail)
   - **Closed Lost:** vytvořit úkol „Zaznamenat důvod prohry“ + přidat do reportu win/loss analýzy

### 4. Detekce zatuchlých obchodů (Salesforce Flow)

**Typ:** Scheduled-Triggered Flow
**Plán:** Denně v 7:00
**Kroky flow:**
1. Get Records: otevřené Opportunities, kde Days_In_Stage > Stage_SLA_Threshold
2. Smyčka přes výsledky:
   - Create Task: „Aktualizovat zatuchlý obchod: {Opportunity.Name}“
   - Poslat e-mail vlastníkovi příležitosti
   - Pokud Days_In_Stage > 2× práh → poslat e-mail manažerovi vlastníka
3. Aktualizovat vlastní pole „Stale Flag“ = true kvůli viditelnosti na dashboardu

---

## Vzory integrace Calendly / SavvyCal

### Round-robin plánování schůzek

**Nastavení Calendly:**
1. Vytvoř týmový typ události se všemi způsobilými obchodníky
2. Rozdělení: „Optimize for equal distribution“
3. Dostupnost: každý obchodník si spravuje vlastní kalendář
4. Rezerva: 15 min před schůzkou a po ní
5. Minimální předstih: 4 hodiny (vyhneš se rezervacím na poslední chvíli)

**Integrace s CRM:**
1. Při rezervaci se spustí webhook Calendly
2. Spáruj e-mail pozvaného s kontaktem v CRM
3. Pokud kontakt existuje → přiřaď schůzku vlastníkovi kontaktu (pokud má vlastníka, přepiš round-robin)
4. Pokud jde o nový kontakt → vytvoř lead, přiřaď podle pravidel routingu, zaloguj schůzku
5. Nastav fázi životního cyklu na MQL (schůzka = vysoký záměr)

### Nastavení SavvyCal

**Výhody oproti Calendly:**
- Plánování podle priorit (upřednostnění určitých časových slotů)
- Překryvné kalendáře (dostupnost týmu v jednom pohledu)
- Personalizované rezervační odkazy pro každého obchodníka

**Vzor integrace:**
1. Vytvoř týmový plánovací odkaz s pravidly priorit
2. Webhook při rezervaci → Zapier/Make → CRM
3. Spáruj nebo vytvoř kontakt, přiřaď vlastníka, vytvoř úkol
4. Pošli potvrzení s podklady k přípravě na schůzku

### Routing schůzek podle kritérií

```
Odeslán rezervační formulář
├─ Velikost firmy > 500? (pole formuláře)
│  ├─ ANO → Routuj do kalendáře enterprise AE
│  └─ NE ↓
├─ Stávající zákazník? (vyhledání v CRM)
│  ├─ ANO → Routuj do kalendáře vlastníka účtu
│  └─ NE ↓
└─ Round-robin v SDR týmu
```

### Workflow při nedostavení se

**Spouštěč:** Čas schůzky uplyne + do 30 minut nejsou zalogované poznámky ze schůzky
**Akce:**
1. Počkat 30 minut po plánovaném čase schůzky
2. Kontrola: Byl zalogovaný hovor nebo schůzka?
   - ANO → žádná akce
   - NE → poslat potenciálnímu zákazníkovi e-mail „Je nám líto, že jsme se minuli“
3. Vytvořit úkol: „Domluvit nový termín s [jméno kontaktu]“ — termín další pracovní den
4. Při druhém nedostavení se → označit kontakt a upozornit manažera

---

## Vzory napříč nástroji v Zapieru

### 1. Nový lead → CRM + Slack + úkol

**Spouštěč:** Nové odeslání formuláře (Typeform, HubSpot, Webflow)
**Akce:**
1. Vytvořit/aktualizovat kontakt v CRM
2. Obohatit přes svého poskytovatele dat (HubSpot Breeze, Clay, Apollo nebo podobný)
3. Poslat do Slacku #new-leads s obohacenými daty
4. Vytvořit úkol v nástroji pro řízení projektů (Asana, Linear)

### 2. Domluvená schůzka → CRM + přípravný e-mail

**Spouštěč:** Nová rezervace v Calendly/SavvyCal
**Akce:**
1. Najít nebo vytvořit kontakt v CRM
2. Změnit fázi životního cyklu na MQL
3. Poslat přiřazenému obchodníkovi přípravný e-mail (odkaz do CRM, profil na LinkedInu, nedávná aktivita)
4. Vytvořit úkol před schůzkou

### 3. Uzavřený obchod → onboardingový stack

**Spouštěč:** Fáze obchodu v CRM se změní na „Closed Won“
**Akce:**
1. Vytvořit záznam zákazníka v CS nástroji (Vitally, Gainsight, ChurnZero)
2. Přidat do šablony onboardingového projektu
3. Poslat uvítací e-mail přes e-mailový nástroj
4. Vytvořit Slack kanál: #customer-[company-name]
5. Informovat CS tým ve Slacku

### 4. Lead scoring → synchronizace napříč nástroji

**Spouštěč:** Skóre leadu v CRM překročí práh MQL
**Akce:**
1. Aktualizovat stav v platformě marketingové automatizace
2. Přidat do retargetingového publika (Facebook, Google Ads)
3. Spustit outreachovou sekvenci SDR
4. Zalogovat událost v analytice (Mixpanel, Amplitude)

- **V EU:** nahrání kontaktů do reklamních publik (Custom Audiences, Customer Match) vyžaduje právní základ a informování podle GDPR; webový retargeting navíc souhlas s cookies. Pro český trh lze stejný princip použít i v Skliku.

### 5. Porušení SLA → vícekanálové upozornění

**Spouštěč:** Úkol v CRM je po termínu (úkol k follow-upu MQL)
**Akce:**
1. Poslat obchodníkovi DM ve Slacku
2. Poslat obchodníkovi e-mail
3. Pokud je po termínu 2+ hodiny → DM ve Slacku manažerovi
4. Pokud je po termínu 4+ hodiny → přeřadit v CRM (přes webhook zpět do CRM), jen podle dohodnutého pravidla přeřazení; jinak eskalovat na manažera

### 6. Týdenní přehled pipeline

**Spouštěč:** Plán — každé pondělí v 8:00
**Akce:**
1. Dotaz do CRM na souhrn pipeline (celková hodnota, nové obchody, zatuchlé obchody, očekávaná uzavření)
2. Naformátovat jako souhrn
3. Poslat do Slacku #sales-team
4. Poslat souhrnný e-mail vedení obchodu
