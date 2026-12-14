# Dunningový playbook

Kompletní průvodce vymáháním neúspěšných plateb a snižováním nedobrovolného churnu.

---

## Proč na dunningu záleží

- Neúspěšné platby způsobují 30–50 % veškerého churnu předplatného
- Většina neúspěšných plateb se dá se správnou strategií vymoct
- Předplatitelské firmy podle odhadů ztrácejí kvůli nedobrovolnému churnu 129 miliard USD ročně
- Účinný dunning vymůže 50–60 % neúspěšných plateb

---

## Časová osa dunningu

```
Den −30 až −7: Pre-dunning (prevence selhání)
Den 0:         Platba selže → chytré opakování č. 1 + e-mail č. 1
Den 1–3:       Chytré opakování č. 2 + e-mail č. 2
Den 3–5:       Chytré opakování č. 3
Den 5–7:       Chytré opakování č. 4 + e-mail č. 3
Den 7–10:      Poslední opakování + e-mail č. 4 (poslední varování)
Den 10–14:     Konec ochranné lhůty → účet pozastaven/zrušen
Den 14+:       Začíná win-back sekvence
```

---

## Pre-dunning: předcházej selháním dřív, než nastanou

### Správa expirace karet

| Načasování | Akce |
|--------|--------|
| 30 dní před expirací | E-mail: „Vaše karta končící 4242 příští měsíc expiruje“ |
| 15 dní před expirací | E-mail: „Aktualizujte platební metodu, ať nedojde k přerušení“ |
| 7 dní před expirací | E-mail: „Vaše karta expiruje za 7 dní — aktualizujte ji teď“ |
| 3 dny před expirací | Banner v aplikaci: „Platební metodě brzy končí platnost“ |

**Šablona e-mailu — expirující karta:**
```
Předmět: Vaší kartě končící 4242 brzy vyprší platnost

Dobrý den, [Jméno],

kartě uložené pro vaše předplatné [Produkt] vyprší platnost [datum].

Aktualizujte prosím platební metodu, ať nedojde k žádnému přerušení:

[Aktualizovat platební metodu →]

Zabere to méně než 30 sekund.

— Tým [Produkt]
```

### Služby aktualizace karet

Hlavní karetní sítě nabízejí programy automatické aktualizace karet:

| Služba | Síť | Co dělá |
|---------|---------|--------------|
| Visa Account Updater (VAU) | Visa | Automaticky aktualizuje uložená čísla karet a data expirace |
| Mastercard Automatic Billing Updater (ABU) | Mastercard | Totéž pro Mastercard |
| Amex Cardrefresher | American Express | Totéž pro Amex |

**Dopad:** Snižuje tvrdá zamítnutí kvůli expirovaným/vyměněným kartám o 30–50 %.

**Jak zapnout:**
- **Stripe**: automaticky — ve výchozím stavu zapnuto
- **Chargebee**: zapíná se v nastavení brány
- **Recurly**: vestavěné, ve výchozím stavu zapnuto
- **Braintree**: kontaktuj procesora kvůli zapnutí
- **České brány (GoPay, Comgate, ČSOB)**: dostupnost aktualizace karet a tokenizace pro opakované platby si ověř přímo u brány

### Záložní platební metody

Požádej o druhou platební metodu:
- Při registraci: „Přidejte záložní platební metodu“ (nízká konverze)
- Po první úspěšné platbě: „Chraňte svůj účet záložní kartou“ (lepší načasování)
- Po vymožení neúspěšné platby: „Přidejte zálohu, ať se přerušení nebude opakovat“ (nejlepší načasování — bolest právě pocítili)

### Oznámení před fakturací

U ročních plánů nebo předplatného s vysokou hodnotou:
- E-mail 7 dní před obnovou s částkou a datem
- Přidej odkaz na aktualizaci platební metody
- Ukaž, co obnova zahrnuje
- U automatických obnov to vyžadují některé předpisy (v ČR/EU se vyplatí upozornit spotřebitele předem vždy — předejdeš sporům a chargebackům)

---

## Strategie chytrého opakování

### Klasifikace typů zamítnutí

| Kód | Typ | Význam | Opakovat? |
|------|------|---------|--------|
| `insufficient_funds` | Měkké | Dočasně nízký zůstatek | Ano — zopakuj za 2–3 dny |
| `card_declined` (obecné) | Měkké | Různé dočasné důvody | Ano — zopakuj 3–4× |
| `processing_error` | Měkké | Problém brány/sítě | Ano — zopakuj do 24 h |
| `expired_card` | Tvrdé | Karta expirovala | Ne — požádej o novou kartu |
| `stolen_card` | Tvrdé | Karta nahlášena jako ukradená | Ne — požádej o novou kartu |
| `do_not_honor` | Měkké/tvrdé | Banka odmítla (nejednoznačné) | Zkus ještě jednou, pak požádej o novou kartu |
| `authentication_required` | Ověření | Je potřeba SCA/3DS | Pošli zákazníka ověřit platbu |

### Plán opakování podle poskytovatele

**Stripe (Smart Retries — doporučeno):**
- Zapni „Smart Retries“ v Stripe Dashboard → Billing → Settings
- ML model Stripe volí optimální načasování opakování na základě miliard transakcí
- Typicky 4–8 pokusů během 3–4 týdnů
- Vymůže o ~15 % víc než opakování podle pevného plánu

**Ruční plán opakování (pokud nemáš chytré opakování):**

| Opakování | Načasování | Nejlepší den/čas |
|-------|--------|--------------|
| 1 | Den 1 (24 h po selhání) | Ráno, stejný den v týdnu jako původní platba |
| 2 | Den 3 | Zkus jinou denní dobu |
| 3 | Den 5 | Po typickém výplatním termínu (1., 15.) |
| 4 | Den 7 | Ráno následujícího pracovního dne |
| 5 (poslední) | Den 10 | Poslední pokus před koncem ochranné lhůty |

**Poznatky k načasování opakování:**
- Opakuj ve stejný den v měsíci, kdy původní platba prošla
- Opakuj po běžných výplatních termínech (1. a 15. den v měsíci; v ČR se mzdy často vyplácejí kolem 10.–15. dne)
- Neopakuj o víkendech (nižší míra schválení)
- Ranní opakování (8–10 h místního času) si vedou o něco lépe

---

## Sekvence dunningových e-mailů

Tyto šablony ukazují možný harmonogram a pravidla. Než je použiješ pro koncept
určený zákazníkovi, ověř všechna data, změny přístupu a uchování dat podle
platných fakturačních pravidel. Tvrzení, která nedokážeš ověřit, vynech.
### E-mail 1: Platba neprošla (den 0)

**Tón:** Přátelský, věcný. Žádný poplach.

```
Předmět: Je potřeba vaše akce — platba neprošla

Dobrý den, [Jméno],

pokusili jsme se strhnout platbu za předplatné [Produkt]
([částka] Kč) z vaší karty [typ karty] končící [poslední 4 číslice],
ale neprošla.

Občas se to stane — obvykle to vyřeší rychlá aktualizace karty.

[Aktualizovat platební metodu →]

Váš přístup zatím omezený není. Platbu automaticky zopakujeme,
ale aktualizace karty je nejrychlejší řešení.

Potřebujete pomoct? Stačí odpovědět na tento e-mail.

— Tým [Produkt]
```

### E-mail 2: Připomínka (den 3)

**Tón:** Nápomocný, o něco naléhavější.

```
Předmět: Krátká připomínka — aktualizujte platbu za [Produkt]

Dobrý den, [Jméno],

jen pro informaci — platbu [částka] Kč za [Produkt] se nám
stále nepodařilo zpracovat.

[Aktualizovat platební metodu →]

Zabere to méně než 30 sekund. Vaše [data/projekty/přístup týmu]
jsou v bezpečí, ale abychom mohli účet udržet aktivní,
potřebujeme platnou platební metodu.

Máte otázky? Odpovězte sem a pomůžeme vám.

— Tým [Produkt]
```

### E-mail 3: Naléhavost (den 7)

**Tón:** Přímý, jasné důsledky.

```
Předmět: Váš účet [Produkt] bude za 3 dny pozastaven

Dobrý den, [Jméno],

platbu jsme se pokusili zpracovat několikrát, ale vaše karta
[typ karty] končící [poslední 4 číslice] je stále zamítána.

Pokud platbu neobdržíme do [datum], váš účet bude pozastaven
a ztratíte přístup k:

• [Klíčová funkce/data, která používají]
• [Jejich projekty/pracovní prostor]
• [Přístup týmu pro X členů]

[Aktualizovat platební metodu hned →]

Vaše data se nesmažou — účet můžete kdykoli znovu aktivovat
aktualizací platební metody.

— Tým [Produkt]
```

### E-mail 4: Poslední varování (den 10)

**Tón:** Konečný, jasný, bez vyvolávání viny.

```
Předmět: Poslední šance udržet účet [Produkt] aktivní

Dobrý den, [Jméno],

toto je naše poslední připomínka. Vaše platba [částka] Kč je
po splatnosti a účet bude zítra ([datum]) pozastaven.

[Aktualizovat platební metodu →]

Po pozastavení:
• Vaše data uchováme [90 dní]
• Účet můžete kdykoli znovu aktivovat
• Stačí aktualizovat kartu a přístup se obnoví

Pokud jste chtěli předplatné zrušit, nemusíte nic dělat —
účet se pozastaví automaticky.

— Tým [Produkt]
```

---

## Správa ochranné lhůty

### Co se děje během ochranné lhůty

| Nastavení | Doporučení |
|---------|---------------|
| Délka | 7–14 dní po posledním opakování |
| Přístup | Omezený (jen pro čtení), nebo plný přístup |
| Viditelnost | Banner v aplikaci: „Platba je po splatnosti — aktualizujte ji, abyste mohli pokračovat“ |
| Opakování | Pokračuj v opakování na pozadí i během lhůty |
| Komunikace | Dunningové e-maily pokračují |

### Možnosti omezení přístupu

**Možnost A: Plný přístup během lhůty (doporučeno pro B2B)**
- Nižší tření, zákazník se cítí respektovaný
- Vyšší míra vymožení (stále vidí hodnotu)
- Riziko: někteří zákazníci ochrannou lhůtu zneužijí

**Možnost B: Přístup jen pro čtení (doporučeno pro B2C)**
- Může prohlížet, ale ne vytvářet/upravovat
- Vytváří naléhavost bez strachu ze ztráty dat
- Jasné sdělení: „Aktualizujte platbu a obnovte plný přístup“

**Možnost C: Okamžité zablokování (nedoporučeno)**
- Agresivní, poškozuje vztah
- Nižší míra vymožení
- Vhodné jen pro velmi levné plány

### Po ochranné lhůtě

| Načasování | Akce |
|--------|--------|
| Konec ochranné lhůty | Pozastav účet (nemaž) |
| Den 1 po pozastavení | E-mail „Váš účet byl pozastaven“ |
| Den 7 po pozastavení | Připomínka „Vaše data jsou stále tady“ |
| Den 30 po pozastavení | Pokus o win-back s novou nabídkou |
| Den 60 po pozastavení | Poslední win-back |
| Den 90 po pozastavení | Upozornění na smazání dat (pokud je relevantní) |

Win-back nabídky po pozastavení jsou už obchodní sdělení — v ČR je posílej jen v souladu se zákonem č. 480/2004 Sb. (výjimka pro stávající zákazníky s možností odhlášení).

---

## Nastavení pro jednotlivé poskytovatele

### Stripe

**Zapnutí Smart Retries:**
1. Dashboard → Settings → Billing → Subscriptions and emails
2. V pravidlech opakování zapni „Smart Retries“
3. E-maily o neúspěšných platbách nastav v Dashboard → Settings → Emails

**Vlastní pravidla opakování (pokud nepoužíváš Smart Retries):**
```
Retry 1: 3 days after failure
Retry 2: 5 days after failure
Retry 3: 7 days after failure
Final:   Mark subscription as unpaid after last retry
```

(Opakování 1: 3 dny po selhání; opakování 2: 5 dní; opakování 3: 7 dní; nakonec po posledním opakování označ předplatné jako nezaplacené.)

**Webhook události k obsloužení:**
- `invoice.payment_failed` — spustí dunning
- `invoice.paid` — zruší dunning, obnoví přístup
- `customer.subscription.updated` — změny stavu
- `customer.subscription.deleted` — konečné zrušení

### Chargebee

**Vestavěný dunning:**
1. Settings → Configure Chargebee → Retry Settings
2. Nastav počet pokusů a intervaly
3. Settings → Configure Chargebee → Email Notifications → Dunning

**Možnosti dunningu:**
- Automatické opakování s nastavitelným plánem
- Vestavěné dunningové e-maily (upravitelné šablony)
- Nastavení ochranné lhůty pro každý plán

### Paddle

**Spravovaný dunning:**
- Paddle řeší opakování i dunning automaticky
- Omezené přizpůsobení (vztah spravuje Paddle)
- **Webhooky Paddle Billing** (názvy `event_type` oddělené tečkou):
  - `transaction.payment_failed` hlásí neúspěšný pokus o platbu. Podle jeho `subscription_id` ho přiřaď k obnově předplatného; neúspěšná jednorázová transakce není churn předplatného.
  - `subscription.past_due` hlásí, že je předplatné po splatnosti.
  - `subscription.canceled` hlásí účinné zrušení. Zrušení naplánované na další fakturační období nejdřív vyšle `subscription.updated`; přístup zachovej podle aktuálního stavu předplatného, dokud změna nenabude účinnosti.
- Odběr notifikací nastav přesně na tyto názvy. `subscription.payment_failed` a `subscription.cancelled` nejsou typy událostí Paddle Billing; nemíchej webhooky Billing s oddělenými názvy upozornění Paddle Classic.
- Než napojíš změny stavu účtu, ověř kontrakty pro [selhání platby](https://developer.paddle.com/webhooks/transactions/transaction-payment-failed/) a [zrušení](https://developer.paddle.com/webhooks/subscriptions/subscription-canceled/).
- Nejlepší pro přístup „nechci to řešit“

### Recurly

**Revenue Recovery:**
1. Configuration → Dunning Management
2. Nastav plán opakování pro každý plán
3. Nastav ochrannou lhůtu a konečnou akci (pozastavení vs. zrušení)

**Pokročilé funkce:**
- Optimalizace opakování pomocí strojového učení
- Dunningové plány pro jednotlivé tarify
- Vestavěný Account Updater

---

## Dunning v aplikaci

Nespoléhej jen na e-mail. Ukazuj neúspěšné platby i v aplikaci:

### Vzor banneru
```
┌──────────────────────────────────────────────────────┐
│ ⚠ Vaše platba 690 Kč neprošla. Aktualizujte kartu,   │
│ ať nepřijdete o přístup. [Aktualizovat →] [Zavřít]   │
└──────────────────────────────────────────────────────┘
```

**Pravidla:**
- Zobrazuj při každém načtení stránky během dunningového období
- Umožni zavřít (ale v další session ukaž znovu)
- Přímý odkaz na aktualizaci platby (co nejméně kliků)
- Neblokuj produkt — nech je ho dál používat

### Vzor modalu (pro poslední varování)
```
┌─────────────────────────────────────┐
│                                     │
│  Váš účet bude pozastaven           │
│  [datum]                            │
│                                     │
│  Aktualizujte platební metodu,      │
│  ať si zachováte přístup k [X]      │
│  projektům a [Y] členům týmu.       │
│                                     │
│  [Aktualizovat platební metodu]     │
│  [Připomenout později]              │
│                                     │
└─────────────────────────────────────┘
```

---

## Měření výkonu dunningu

### Klíčové metriky

| Metrika | Jak spočítat | Cíl |
|--------|-----------------|--------|
| Míra vymožení | Vymožené platby / všechny neúspěšné | 50–60 % |
| Míra vymožení podle typu zamítnutí | Vymožené / neúspěšné pro každý typ | Měkké: 70 %+, tvrdé: 40 %+ |
| Doba do vymožení | Dny od selhání do úspěšné platby | <5 dní |
| Míra prevence pre-dunningem | Zabráněná selhání / očekávaná selhání | 20–30 % |
| Míra otevření dunningových e-mailů | Otevření / odeslané na e-mail | 60 %+ |
| Míra prokliku dunningových e-mailů | Kliky / otevření na e-mail | 30 %+ |
| Vymožené tržby (měsíčně) | Součet vymožených plateb | Sleduj trend |
| Tržby ztracené nedobrovolným churnem | Součet neúspěšných + nevymožených částek | Sleduj trend |

### Benchmarky

**Podle fáze firmy:**

| Fáze | Typický nedobrovolný churn | Cíl po optimalizaci |
|-------|--------------------------|--------------------------|
| Raná (< 1 mil. USD ARR) | 3–5 % MRR měsíčně | 1–2 % |
| Růst (1–10 mil. USD ARR) | 2–4 % MRR měsíčně | 0,5–1,5 % |
| Škálování (10+ mil. USD ARR) | 1–3 % MRR měsíčně | 0,3–0,8 % |

### Výpočet ROI

```
Assumed failed invoice amount:       $10,000/month
Baseline collected amount:           30% ($3,000/month)
Scenario collected amount:           60% ($6,000/month)
Additional recovered cash:           $3,000/month
If repeated for 12 months:           $36,000/year
Assumed incremental tooling cost:    $200-500/month
Recovered-revenue / tooling ratio:   6-15x
After tooling alone / tooling cost:  5-14x (500-1,400%)
```

(Předpokládaná částka neúspěšných faktur 10 000 USD měsíčně; výchozí vybraná částka 30 % (3 000 USD); ve scénáři 60 % (6 000 USD); dodatečně vymožená hotovost 3 000 USD měsíčně, tj. 36 000 USD ročně; předpokládané náklady na nástroje navíc 200–500 USD měsíčně; poměr vymožených tržeb k nákladům na nástroje 6–15×; po odečtení samotných nástrojů 5–14× (500–1 400 %).)

Hodnota 6–15× je vymožená hotovost ÷ náklady na nástroje. Po odečtení nástrojů je to 5–14× (`(3,000 - 500) / 500 = 5`; `(3,000 - 200) / 200 = 14`), ještě před náklady na práci a platebními poplatky. Cíl vymožení 60 % ověř proti vlastní výchozí hodnotě. Viz [hrubý vs. čistý zisk](https://stripe.com/resources/more/gross-vs-net-profit-what-businesses-need-to-know).
