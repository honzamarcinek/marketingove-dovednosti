# Šablony SMS sekvencí

Kompletní šablony textů s počty znaků, načasováním a logikou segmentace pro všechna hlavní SMS flow.

> Uvedené počty znaků předpokládají kódování GSM-7 a počítají tokeny tak, jak jsou napsané. Emoji vynutí UCS-2 (70 znaků/segment místo 160). Všechny šablony používají jako zástupné tokeny `[Brand]`, `[FirstName]` a `[short.link]`.
>
> **Česká verze**: ukázky jsou záměrně **bez diakritiky**, aby zůstaly v GSM-7 (160 znaků/segment). Jakmile přidáš jediné „ě“ nebo „č“, zpráva přejde do UCS-2 (70 znaků, u spojených zpráv 67 znaků/segment) a většina šablon níže by stála 2 segmenty. Pokud chceš diakritiku, zkrať text pod 70 znaků. Obchodní SMS v ČR musí podle zákona č. 480/2004 Sb. obsahovat způsob odhlášení **v každé zprávě** — ukázky s patičkou `STOP` ber jako vzor pro všechny marketingové zprávy (cca +27 znaků).

---

## Uvítání / potvrzení přihlášení

### Zpráva 1 — okamžitě (po přihlášení)

```
[Brand]: Vitejte! Tady je vas kod na slevu 10 %: VITEJTE10. Nakupujte: [short.link]
Odhlaseni: SMS STOP na [cislo]. Pomoc: HELP. Zpravy zpoplatneny dle tarifu.
```
~159 znaků / 1 segment. Patička je u první zprávy povinná.

### Zpráva 2 — o 24 hodin později (volitelně)

```
[Brand]: Nezapomente na kod VITEJTE10 - plati jeste 48 hodin. Nase tipy: [short.link]
```
~85 znaků / 1 segment.

### Zpráva 3 — o 7 dní později (volitelně, jen pokud nenakoupil)

```
[Brand]: Posledni sance na slevu 10 % s kodem VITEJTE10. Konci dnes o pulnoci: [short.link]
```
~91 znaků / 1 segment.

---

## Opuštěný košík (flow s nejvyšší návratností pro e-shopy)

### Zpráva 1 — 30 minut po opuštění

```
[Brand]: Dobry den, [FirstName], neco jste u nas zapomneli! Kosik na vas ceka: [short.link]
```
~91 znaků / 1 segment.

### Zpráva 2 — 4 hodiny po opuštění (pokud nenakoupil)

```
[Brand]: Zbozi ve vasem kosiku rychle mizi. Drzime vam ho 24 hodin: [short.link]
```
~80 znaků / 1 segment.

### Zpráva 3 — 24 hodin po opuštění (pokud nenakoupil a sleva je povolená)

```
[Brand]: Jeste se rozmyslite? Tady je sleva 10 % na dokonceni objednavky: SLEVA10. [short.link]
```
~95 znaků / 1 segment.

**Poznámky**:
- Sleva ve zprávě 1 učí zákazníky košíky opouštět. Nech si ji na zprávu 2 nebo 3.
- Vyřaď zákazníky s hodnotou košíku pod X Kč a ty, kdo košík opouštějí opakovaně (zneužívají slevu).
- Sekvenci zastav při nákupu, odhlášení nebo po 48 hodinách.
- Oslovení „[FirstName]“ v češtině vyžaduje 5. pád; pokud ho platforma neumí, použij jen „Dobry den,“.

---

## Opuštěné prohlížení

### Zpráva 1 — 1 hodinu po prohlížení (jeden produkt nebo kategorie)

```
[Brand]: Porad premyslite o [product]? Podivejte se na nej znovu: [short.link]
```
~78 znaků / 1 segment.

**Poznámky**:
- Spouštěj jen po smysluplném signálu z prohlížení (3+ zobrazené produkty nebo 2+ min na stránce produktu).
- Vyřaď, pokud mezitím proběhl nákup jiného produktu.

---

## Flow po nákupu

### Zpráva 1 — hned po nákupu (transakční, samostatný souhlas)

```
[Brand]: Objednavka c. 12345 potvrzena! Informace o doruceni posleme sem. Sledovani: [short.link]
```
~97 znaků / 1 segment.

### Zpráva 2 — v den odeslání

```
[Brand]: Vase objednavka je na ceste. Predpokladane doruceni: [date]. Sledovani: [short.link]
```
~93 znaků / 1 segment.

### Zpráva 3 — v den doručení

```
[Brand]: Vase objednavka by mela dorazit dnes! Dotazy? Odpovezte nebo navstivte [short.link]
```
~92 znaků / 1 segment.

### Zpráva 4 — 2 dny po doručení (vyžaduje marketingový souhlas)

```
[Brand]: Jak jste spokojeni s [product]? Za recenzi dostanete 15 % na dalsi nakup: [short.link]
```
~95 znaků / 1 segment.

### Zpráva 5 — 14 dní po doručení (cross-sell, marketingový souhlas)

```
[Brand]: K vasemu [product] se skvele hodi [related-item]. Sada se slevou 10 %: [short.link]
```
~92 znaků / 1 segment.

---

## Win-back (neaktivní zákazníci)

### Zpráva 1 — 60–90 dní po posledním nákupu

```
[Brand]: [FirstName], chybite nam! Vybrali jsme pro vas, co by se vam mohlo libit: [short.link]
```
~95 znaků / 1 segment.

### Zpráva 2 — o 14 dní později (pokud nenakoupil)

```
[Brand]: Vratte se k nam se slevou 15 %: VRATSE15. Plati 7 dni: [short.link]
```
~76 znaků / 1 segment.

### Zpráva 3 — 14 dní po zprávě 2 (poslední, pokud nenakoupil)

```
[Brand]: Posledni sance - sleva 20 % konci dnes: VRATSE20. Pokud uz SMS nechcete, odpovezte STOP. [short.link]
```
~110 znaků / 1 segment.

**Poznámky**:
- Pokud po zprávě 3 nepřijde žádná reakce, potlač kontakt minimálně na 90 dní.
- Po dvou celých win-back cyklech bez reakce kontakt „uspi“ (odeber z aktivní databáze).

---

## Propagační / kampaňové zprávy

### Bleskový výprodej (jedna zpráva)

```
[Brand]: 24HODINOVA AKCE: sleva 25 % na vse s kodem BLESK25. Konci o pulnoci: [short.link]
```
~90 znaků / 1 segment.

### Limitovaná kolekce / launch

```
[Brand]: Prave dorazila novinka: [product-name]. Omezene mnozstvi, clenove maji prednostni pristup: [short.link]
```
~112 znaků / 1 segment.

### Svátky / Black Friday (sekvence 2 zpráv)

Zpráva 1 — v den spuštění:
```
[Brand]: Black Friday prave zacal - slevy az 50 % na cely sortiment. Nakupujte: [short.link]
```
~92 znaků / 1 segment.

Zpráva 2 — týž den (nebo večer, tlak na konec akce):
```
[Brand]: Poslednich 6 hodin Black Friday slev. Nenechte si je ujit: [short.link]
```
~80 znaků / 1 segment.

V ČR u slev pamatuj na zákon o ochraně spotřebitele: „sleva až 50 %“ se počítá z nejnižší ceny za posledních 30 dní před slevou.

---

## Transakční zprávy / upozornění k účtu

### Potvrzení objednávky

```
[Brand]: Objednavka c. 12345 potvrzena. Celkem XXX Kc. Sledovani: [short.link]. Pomoc: odpovezte HELP.
```

### Odeslání objednávky

```
[Brand]: Vase objednavka c. 12345 byla odeslana! Sledovani: [short.link]. Doruceni [date].
```

### Potvrzení doručení

```
[Brand]: Objednavka c. 12345 dorucena. At slouzi! Problem? Odpovezte nebo [support-link].
```

### Ověřovací kód (2FA)

```
[Brand] overovaci kod: 123456. Plati 10 min. Nikomu ho nesdelujte.
```

### Upozornění k účtu

```
[Brand]: Prihlaseni z noveho zarizeni v lokalite [location]. Nebyli jste to vy? Zabezpecte ucet: [short.link]
```

---

## Opětovné zapojení / reaktivace (odběratelé, kteří vychladli)

Pro SMS odběratele, kteří 60+ dní nereagovali na žádnou zprávu.

### Zpráva 1 — jemná reaktivace

```
[Brand]: Chybite nam, [FirstName]! Podivejte se, co je u nas noveho: [short.link]
```
~81 znaků / 1 segment.

### Zpráva 2 — potvrzení zájmu (pokud nereaguje)

```
[Brand]: Chcete od nas dal dostavat zpravy? Odpovezte ANO a zustanete, nebo STOP pro odhlaseni.
```
~95 znaků / 1 segment.

Pokud neodpoví: potlač na 60 dní, pak odeber z aktivní databáze. Chrání to metriky míry odhlášení a snižuje zbytečné výdaje.

---

## Doplnění zásob (e-shopy se spotřebním zbožím)

Pro produkty s předvídatelným cyklem spotřeby (kosmetika, doplňky stravy, káva, krmivo pro zvířata).

### Zpráva 1 — v očekávaném okně pro doobjednání (např. 28 dní u zásoby na 30 dní)

```
[Brand]: Dochazi vam [product]? Objednejte znovu jednim klepnutim: [short.link]
```
~79 znaků / 1 segment.

### Zpráva 2 — o 7 dní později (pokud nenakoupil)

```
[Brand]: At vam [product] nedojde! Sleva 10 % na dalsi objednavku: DOPLNIT10 [short.link]
```
~89 znaků / 1 segment.

---

## VIP / členové věrnostního programu

Vyšší frekvence, exkluzivní nabídky, předběžný přístup — platí jiná pravidla kadence, ale klidové hodiny a STOP jsou stále povinné.

### Předběžný přístup

```
[Brand]: VIP clenove maji novou kolekci o 24 hodin driv. Je vase: [short.link]
```
~78 znaků / 1 segment.

### Milník ve věrnostním programu

```
[Brand]: Gratulujeme, mate status Gold! Vase vyhody: sleva 15 % + doprava zdarma. [short.link]
```
~94 znaků / 1 segment.

---

## Pravidla segmentace napříč všemi flow

- **Potlač** zákazníky v aktivních sekvencích z propagačních rozesílek (žádné dvojité oslovení)
- **Potlač** odhlášené odběratele ze všeho (platforma to řeší sama)
- **Limit frekvence**: max. 4–6 marketingových zpráv týdně na odběratele (u nových odběratelů méně)
- **Klidové hodiny**: 9:00–20:00 místního času příjemce
- **Pauza**: po nákupu se slevou potlač propagační zprávy na 14 dní
