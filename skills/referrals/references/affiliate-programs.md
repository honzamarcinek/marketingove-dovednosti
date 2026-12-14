# Návrh affiliate programu

Podrobné vodítko pro budování a řízení affiliate programů.

## Obsah
- Provizní struktury
- Platnost cookie
- Nábor affiliate partnerů
- Vybavení affiliate partnerů
- Ověření stávajícího partnerského odkazu
- Nástroje a platformy (nástroje pro doporučovací programy, nástroje pro affiliate programy, výběr nástroje)
- Prevence podvodů (běžné podvody s doporučeními, preventivní opatření)

## Provizní struktury

**Procento z prodeje:**
- Standard: 10–30 % z prvního prodeje nebo prvního roku
- Funguje pro: e-commerce, SaaS s jasným ceníkem
- Příklad: „Získejte 25 % z každého prodeje, který doporučíte“

**Fixní částka za akci:**
- Standard: 5–500 USD podle hodnoty
- Funguje pro: generování leadů, triály, freemium
- Příklad: „1 000 Kč za každé kvalifikované demo“

**Opakovaná provize:**
- Standard: 10–25 % z opakovaných tržeb
- Funguje pro: produkty na předplatné
- Příklad: „20 % z předplatného po dobu 12 měsíců“

**Stupňovaná provize:**
- Funguje pro: motivaci nejvýkonnějších
- Příklad: „20 % za 1–10 prodejů, 25 % za 11–25, 30 % za 26+“

---

## Platnost cookie

Jak dlouho po kliku dostane affiliate partner provizi připsanou?

| Doba | Použití |
|----------|----------|
| 24 hodin | Nákupy ve velkém objemu s malým rozmýšlením |
| 7–14 dní | Standardní e-commerce |
| 30 dní | Standardní SaaS/B2B |
| 60–90 dní | Dlouhé prodejní cykly, enterprise |
| Doživotně | Prémiové affiliate vztahy |

*V ČR/EU:* affiliate cookies nejsou technicky nezbytné, takže podle zákona č. 127/2005 Sb. (ePrivacy) a GDPR vyžadují souhlas uživatele v cookie liště. Bez souhlasu tracking přes cookie nefunguje — počítej se slevovými kódy nebo serverovým trackingem jako zálohou.

---

## Nábor affiliate partnerů

### Kde affiliate partnery hledat:
- Stávající zákazníci, kteří tvoří obsah
- Oboroví blogeři a recenzenti
- YouTubeři ve tvé nice
- Autoři newsletterů
- Firmy s doplňkovými nástroji
- Konzultanti a agentury

### Šablona oslovení:
```
Předmět: Nabídka spolupráce — [Váš produkt]

Dobrý den, [Jméno],

sleduji váš obsah o [téma] — hlavně [konkrétní článek/video] — a myslím, že by se mohla nabízet skvělá spolupráce.

[Váš produkt] pomáhá [publikum] [dosáhnout výsledku] a myslím, že by ho vaše publikum ocenilo.

Partnerům nabízíme [provizní struktura] a navíc [další výhody: předběžný přístup, co-marketing apod.].

Měl/a byste zájem dozvědět se víc?

[Vaše jméno]
```

---

## Vybavení affiliate partnerů

Dej affiliate partnerům:
- [ ] Unikátní trackovací odkazy/kódy
- [ ] Přehled produktu a klíčové přínosy
- [ ] Popis cílového publika
- [ ] Srovnání s konkurenty
- [ ] Kreativní materiály (loga, bannery, obrázky)
- [ ] Ukázkové copy a klíčové body
- [ ] Případové studie a reference zákazníků
- [ ] Přístup k demu nebo účet zdarma
- [ ] FAQ a práci s námitkami
- [ ] Platební podmínky a harmonogram výplat

---

## Ověření stávajícího partnerského odkazu

Použij, když partner už doporučující odkaz sdílí a potřebuje vědět, zda se mu pořád připisuje (například poté, co program poslal nový odkaz nebo změnil nabídku).

1. Vezmi obě přesné URL: tu, která se skutečně posílá zákazníkům (včetně případného zkracovače), a tu, kterou program dodává teď. Každý řetězec přesměrování projdi zvlášť z čisté relace běžným požadavkem **GET**; `HEAD` může vrátit jiný stav, aniž by prošel cestu zákazníka:

   ```sh
   set -o pipefail
   curl -sS --location --max-redirs 8 --max-time 20 --dump-header - --output /dev/null -- "$url" \
     | awk 'tolower($0) ~ /^(http\/|location:)/'
   ```

   Pokud cesta potřebuje cookies, použij pro každý odkaz samostatný soubor cookies a hodnoty cookies ani ID jednotlivých kliknutí nedávej do sdílených poznámek. Pokud měření závisí na prohlížeči, použij zdokumentovaný test kliknutí dané sítě; kontrola hlaviček není úplný test konverze od začátku do konce.
2. Porovnej, co rozhoduje o atribuci: partnerský klíč sítě, přítomnost ID kliknutí, konečný výsledek HTTP, trh a viditelnou nabídku nebo registrační CTA. Každá síť má vlastní parametry; podívej se do její dokumentace. PartnerStack například používá `ps_partner_key` s `ps_xid` nebo `gspk` s `gsxid` (nejdřív dekóduj dotaz v URL a dekóduj i klíč, pokud vypadá zakódovaně; viz jejich [průvodce sdílením odkazů](https://support.partnerstack.com/hc/en-us/articles/360009184274-Sharing-your-link)). Klíč porovnej se známým klíčem partnera nebo s přesným odkazem dodaným pro daný účet. Samotný název kampaně nebo UTM vlastnictví nedokazuje.
3. Používej URL ke sdílení tak, jak ji program vydal, ne URL landing page ani vygenerované ID kliknutí. Dva odkazy mohou nést stejný partnerský klíč, a přesto vést na různé nabídky: nesoulad nabídky hlas odděleně od atribuce. Měřené přesměrování dokazuje jen výsledek na úrovni odkazu; u otázky na provizi zkontroluj v partnerském dashboardu doporučenou registraci a stav provize.

---
## Nástroje a platformy

### Nástroje pro doporučovací programy

**Plnohodnotné platformy:**
- ReferralCandy — zaměřený na e-commerce
- Ambassador — enterprise doporučovací programy
- Friendbuy — e-commerce a předplatné
- GrowSurf — SaaS a technologické firmy
- Mention Me — doporučovací marketing s AI
- Viral Loops — kampaně založené na šablonách

**Vestavěné možnosti:**
- Stripe (základní tracking doporučení)
- HubSpot (integrovaný s CRM)
- Segment (tracking a analytika)

### Nástroje pro affiliate programy

**Affiliate sítě:**
- ShareASale — velká síť obchodníků
- Impact — enterprise partnerství
- PartnerStack — zaměřený na SaaS
- Tapfiliate — jednoduchý affiliate tracking pro SaaS
- FirstPromoter — správa affiliate pro SaaS

**Partner Relationship Management (PRM):**
- Introw — plnohodnotné PRM s registrací obchodů, provizemi, úrovněmi, QBR a sledováním zapojení partnerů ([návod k integraci](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/introw.md))

**Další platformy:**
- Rewardful — affiliate integrovaný se Stripe
- Refersion — affiliate pro e-commerce

*V ČR:* e-shopy na Shoptetu mohou využít affiliate doplňky z jeho doplňkového katalogu; ověř si aktuální nabídku přímo tam.

### Výběr nástroje

Zvaž:
- Integraci s tvým platebním systémem
- Schopnosti detekce podvodů
- Správu výplat
- Reporting a analytiku
- Možnosti přizpůsobení
- Cenu vs. rozsah programu

---

## Prevence podvodů

### Běžné podvody s doporučeními
- Doporučení sám sobě (zakládání falešných účtů)
- Doporučovací kroužky (skupiny doporučující jedna druhé)
- Neoprávněná distribuce kuponů nebo zachytávání atribuce
- Falešné e-mailové adresy
- Podvrhování VPN/zařízení

### Preventivní opatření

**Technická:**
- Povinné ověření e-mailu
- Fingerprinting zařízení
- Monitoring IP adres
- Odložená výplata odměny (po aktivaci)
- Minimální práh aktivity

**Pravidla:**
- Jasné obchodní podmínky
- Maximální počet doporučení za období
- Vrácení odměny při refundaci/chargebacku
- Ruční kontrola podezřelých vzorců

**Strukturální:**
- Vyžaduj, aby doporučený uživatel udělal smysluplnou akci
- Zastropuj celoživotní odměny
- Vyplácej odměny kreditem v produktu (pro podvodníky méně atraktivní)
