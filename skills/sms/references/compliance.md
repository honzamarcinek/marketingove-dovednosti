# Přehled compliance pro SMS

Komplexní přehled compliance pro SMS marketing v hlavních jurisdikcích, šablony textů přihlášení a šablony odpovědí na STOP/HELP.

> Jde o provozní doporučení, ne o právní radu. U velkoobjemových programů (50K+ odběratelů) nebo u programů s netriviálními tržbami nech nastavení compliance zkontrolovat advokátem se zkušenostmi s TCPA (v ČR advokátem se zkušenostmi s GDPR a zákonem č. 480/2004 Sb.).

---

## Spojené státy — TCPA

### Co to je

Telephone Consumer Protection Act (1991, s novelami) reguluje marketingové hovory a textové zprávy. Vymáhá ho FCC; soukromí žalobci podle něj žalují. Zákonná náhrada škody: 500–1 500 USD **za každou zprávu**. Hromadné žaloby snadno dosáhnou 7–8místných částek.

### Úrovně souhlasu

| Typ | Na co se vztahuje | Jak ho získat |
|------|---------------|----------------|
| **Výslovný písemný souhlas** | Marketingové SMS (prodej, akce, nabídky) | Zaškrtávací pole + jasný informační text, zaznamenané elektronicky s časovým razítkem |
| **Výslovný souhlas (nepísemný)** | Informační/transakční (doručení, upozornění k účtu) | Telefonní číslo zadané při transakci s vědomím, že na něj budou chodit SMS |
| **Existující obchodní vztah** | NESTAČÍ pro marketingové SMS | Neuplatní se |

### Požadavky na výslovný písemný souhlas

Proces přihlášení musí zachytit všechno z tohoto:

1. Příjemce souhlasil s přijímáním marketingových SMS od tvé značky
2. Příjemce chápe, že souhlas není podmínkou nákupu
3. Informační text uváděl očekávanou frekvenci, upozornění na poplatky za zprávy a data, instrukce STOP/HELP a odkaz na podmínky
4. Souhlas byl elektronicky zaznamenán s časovým razítkem

### Šablona informačního textu u přihlášení (v souladu s TCPA)

Text pro americké publikum nech v angličtině:

```
By signing up via text, you agree to receive recurring automated promotional and
personalized marketing text messages (e.g., cart reminders) from [Brand] at the
cell number used when signing up. Consent is not a condition of any purchase.
Reply HELP for help and STOP to cancel. Msg frequency varies. Msg & data rates
may apply. View [Terms](link) and [Privacy](link).
```

Umísti ho **přímo vedle** pole pro telefonní číslo a tlačítka pro odeslání. Neschovávej ho do patičky.

### Klidové hodiny

- **Federální**: 8:00–21:00 v časovém pásmu příjemce
- **Přísnější státy**: Florida (8:00–20:00), Oklahoma (8:00–20:00), Washington (8:00–20:00)
- **Doporučení operátorů**: 9:00–20:00 místního času příjemce
- **Praktické výchozí nastavení**: z bezpečnostních důvodů 9:00–20:00 místního času příjemce

Časové pásmo se určuje podle předvolby, ale předvolby lžou (lidé se stěhují). Hlavní platformy (Klaviyo, Postscript, Attentive) to řeší automaticky; ověř, že ta tvoje taky.

### Zpracování STOP/HELP

**Varianty STOP, které musíš respektovat**: STOP, END, CANCEL, UNSUBSCRIBE, QUIT, STOPALL, OPTOUT

**Odpověď na STOP** (po přijetí STOP):
```
You're unsubscribed from [Brand] alerts. No more messages will be sent. Reply HELP for help.
```

**Varianty HELP**: HELP, INFO

**Odpověď na HELP**:
```
[Brand] alerts: For help, visit [URL] or email [support@brand.com]. Msg & data rates may apply. Reply STOP to cancel.
```

**Klíčová pravidla**:
- Respektuj STOP **během sekund**, vždy, u každé varianty klíčového slova
- Nevyžaduj, aby se příjemce kvůli odhlášení přihlašoval nebo navštívil web
- Jedno potvrzení STOP je povolené; potom už žádné další zprávy neposílej
- Odpovědi na HELP se nepočítají jako marketingové zprávy a nevztahují se na ně klidové hodiny

### Ukázkové patičky v souladu s TCPA podle typu sekvence

- **Potvrzení přihlášení**: „Reply HELP for help, STOP to cancel. Msg & data rates may apply.“ — povinné
- **Opakované propagační zprávy**: „Reply STOP to opt out“ — povinné minimálně čtvrtletně; operátoři doporučují v každé zprávě
- **Transakční**: TCPA to nevyžaduje, ale operátoři to očekávají; pro jistotu uveď

---

## Spojené státy — A2P 10DLC

### Co to je

Registrace Application-to-Person 10-Digit Long Code, kterou provozuje The Campaign Registry (TCR). Od roku 2022 povinná pro firmy, které posílají SMS přes čísla 10DLC (běžná dlouhá čísla). Operátoři (T-Mobile, AT&T, Verizon) ji vymáhají; neregistrovaný provoz se omezuje nebo blokuje.

### Součásti registrace

1. **Registrace značky**
   - Název právnické osoby, EIN, typ podnikání
   - Přidělené trust score (Standard nebo Verified)
   - Vyšší důvěryhodnost = lepší propustnost, nižší poplatky

2. **Registrace kampaně** (jedna na každý případ užití)
   - Případ užití: Marketing, Account Notification, Customer Care, Public Service, Higher Education, Polling and Voting, 2FA, Delivery Notification atd.
   - Ukázkový text zprávy (musí odpovídat tomu, co skutečně posíláš)
   - Popis procesu přihlášení a snímek obrazovky
   - Text pro odhlášení
   - Text zprávy HELP
   - Odhad objemu

3. **Přiřazení telefonních čísel** ke kampaním

### Úrovně propustnosti (liší se podle operátora a trust score)

| Trust score + případ užití | Propustnost |
|------------------------|-----------|
| Ověřená značka, marketing | 75–100+ zpráv/s |
| Standardní značka, marketing | 4–10 zpráv/s |
| Neregistrováno | 0,1 zprávy/s nebo blokace |

### Časté důvody zamítnutí

- Ukázkový text zprávy neodpovídá skutečně odesílaným zprávám
- Snímek procesu přihlášení neukazuje povinný informační text
- Obsah „SHAFT“ (Sex, Hate, Alcohol, Firearms, Tobacco — sex, nenávist, alkohol, zbraně, tabák) bez výslovného případu užití
- Obecné nebo vágní popisy kampaní

**Doba zpracování**: 1–7 pracovních dní. Počítej s tím v harmonogramu spuštění.

---

## EU / UK — GDPR + směrnice ePrivacy

### Požadavky na souhlas

- **Výslovný opt-in**: jasné aktivní jednání (žádná předem zaškrtnutá pole)
- **Konkrétní**: souhlas se musí týkat konkrétně marketingových SMS, odděleně od obecných obchodních podmínek
- **Informovaný**: subjekt údajů musí vědět, kdo údaje zpracovává a proč
- **Svobodný**: nesmí být podmínkou přístupu ke službě

### Povinné náležitosti

- Identita odesílatele v každé zprávě
- Snadné odhlášení v každé zprávě
- Právo na přístup k údajům (DSAR)
- Právo na výmaz
- Záznamy o souhlasu uchovávané po dobu zpracování + promlčecí lhůtu

### Riziko sankcí

Pokuty podle GDPR až 20 mil. EUR nebo 4 % celosvětového obratu, podle toho, co je vyšší.

---

## Česká republika — zákon č. 480/2004 Sb. + GDPR

### Kdy smíš poslat obchodní SMS

- **S předchozím souhlasem** příjemce (opt-in). Souhlas musí být svobodný, konkrétní (pro SMS/obchodní sdělení, ne schovaný v obchodních podmínkách) a bez předem zaškrtnutého pole.
- **Bez souhlasu jen vlastním zákazníkům**: pokud jsi kontakt získal v souvislosti s prodejem výrobku nebo služby, smíš na něj posílat obchodní sdělení k **vlastním obdobným produktům či službám** — a zákazník musel mít možnost to jednoduše a bezplatně odmítnout už při získání kontaktu.
- Koupené nebo převzaté databáze čísel bez souhlasu = nevyžádané obchodní sdělení.

### Co musí obsahovat každá obchodní SMS

- Zřetelné označení, že jde o obchodní sdělení (u SMS stačí, když je to z obsahu zjevné, např. nabídka slevy od uvedené značky)
- Identifikaci odesílatele (název značky na začátku nebo alfanumerický odesílatel)
- **Platný a bezplatný způsob odhlášení** v každé zprávě, např. „Odhlaseni: SMS STOP na 9xxxxxxx“ nebo krátký odkaz na odhlášení

### Šablona textu souhlasu (ČR)

```
Souhlasím se zasíláním obchodních sdělení (novinky, akce a slevy) od [Značka]
formou SMS na uvedené telefonní číslo. Souhlas mohu kdykoli odvolat odpovědí
STOP nebo odkazem v každé zprávě. Více v [Zásadách ochrany osobních údajů](link).
```

Pole pro souhlas musí být **nezaškrtnuté** a oddělené od souhlasu s obchodními podmínkami.

### Délka a diakritika

- Česká diakritika není v sadě GSM-7 — jeden znak s háčkem/čárkou přepne zprávu do UCS-2 (70 znaků, u spojených zpráv 67 znaků na segment).
- Patička pro odhlášení bez diakritiky („Odhlaseni: STOP na 9xxxxxxx“) má cca 27 znaků — počítej s ní v rozpočtu znaků každé zprávy.

### Dozor a sankce

Dodržování kontroluje Úřad pro ochranu osobních údajů (ÚOOÚ), který řeší stížnosti na nevyžádaná obchodní sdělení a ukládá pokuty. K tomu se přidávají sankce podle GDPR za zpracování bez právního základu.

---

## Kanada — CASL

### Souhlas

- **Výslovný souhlas**: výslovný opt-in (stejný standard jako výslovný písemný souhlas podle TCPA)
- **Implicitní souhlas**: existující obchodní vztah do 24 měsíců — omezené použití, vyprší

### Každá zpráva musí obsahovat

- Identifikaci odesílatele (právní název + případné obchodní názvy)
- Poštovní adresu
- Telefon, e-mail nebo web pro kontakt
- Mechanismus odhlášení, který začne fungovat do 10 pracovních dní

### Riziko sankcí

Až 10 mil. CAD za porušení. Vymáhá CRTC.

---

## Austrálie — Spam Act 2003

- Výslovný nebo odvozený souhlas (odvozený má úzké použití)
- Povinné ID odesílatele
- Povinné funkční odhlášení
- Vymáhá ACMA

---

## Programy ve více jurisdikcích

Pokud posíláš současně do USA + EU + Kanady:

- Jako výchozí ber **nejpřísnější** standard ze všech jurisdikcí (výslovný písemný souhlas podle TCPA + výslovný opt-in podle GDPR)
- U každého odběratele eviduj jurisdikci souhlasu
- Klidové hodiny nastav výchozí na 9:00–20:00 místního času příjemce
- Do každé zprávy zahrň všechny povinné identifikátory

---

## Checklist compliance připravený na audit

- [ ] Registrace A2P 10DLC dokončena (USA, pokud se týká)
- [ ] Proces přihlášení obsahuje všechny povinné informace, hned vedle pole pro telefon
- [ ] Informační text odpovídá ukázkovým zprávám registrovaným v A2P
- [ ] Událost přihlášení zachycuje: časové razítko, IP, URL stránky, přesný zobrazený text
- [ ] Klíčová slova STOP/HELP se respektují ve všech variantách
- [ ] Klidové hodiny vynucené na úrovni platformy (místní čas příjemce)
- [ ] Zásady ochrany osobních údajů obsahují sekci o SMS
- [ ] Obchodní podmínky obsahují podmínky pro SMS
- [ ] Záznamy o souhlasu uchovávané podle příslušného práva (v USA typicky 4+ roky, v EU déle)
- [ ] Proces pro vyřizování DSAR (EU) a odvolání souhlasu
- [ ] Identita odesílatele v každé zprávě
- [ ] Patička compliance v každé propagační zprávě (doporučeno; v ČR povinné u každého obchodního sdělení) nebo minimálně čtvrtletně (povinné v USA)
- [ ] Jednou za čtvrtletí otestuj STOP/HELP ze skutečného telefonního čísla, ať ověříš, že stále funguje
