# Příklady doporučovacích programů

Příklady úspěšných doporučovacích programů z praxe.

## Obsah
- Dropbox (klasika)
- Uber/Lyft
- Morning Brew
- Notion
- Srovnání typů pobídek
- Rámec pro dimenzování pobídek
- Virální koeficient a metriky (klíčové metriky, výpočet ROI doporučovacího programu)

## Dropbox (klasika)

**Program:** Dej 500 MB úložiště, získej 500 MB úložiště

**Proč to fungovalo:**
- Odměna přímo navázaná na hodnotu produktu
- Nízké tření (stačí e-mail)
- Obě strany profitují stejně
- Gamifikace se sledováním pokroku

---

## Uber/Lyft

**Program:** Dej kredit 10 USD na jízdu, získej 10 USD, až pojede

**Proč to fungovalo:**
- Okamžitá, jasná hodnota
- Oboustranná pobídka
- Snadné sdílení (kód/odkaz)
- Spouštěné v přirozených momentech

---

## Morning Brew

**Program:** Stupňované odměny za doporučení odběratelů
- 3 doporučení: samolepky newsletteru
- 5 doporučení: tričko
- 10 doporučení: hrnek
- 25 doporučení: mikina

**Proč to fungovalo:**
- Gamifikace pohání průběžné zapojení
- Fyzické odměny se dají sdílet (víc doporučení)
- Nízké náklady vzhledem k hodnotě odběratele
- Budoval status/identitu

---

## Notion

**Program:** Kredit 10 USD za doporučení (vzdělávání)

**Proč to fungovalo:**
- Cílení na publikum, které hodně sdílí (studenti)
- Produkt se přirozeně šíří v týmech
- Kredit udržuje uživatele aktivní

---

## Srovnání typů pobídek

| Typ | Výhody | Nevýhody | Nejlepší pro |
|------|------|------|----------|
| Peníze/kredit | Cení si jich všichni | Působí transakčně | Tržiště, fintech |
| Kredit v produktu | Podporuje používání | Hodnotný, jen pokud ho využijí | SaaS, předplatné |
| Měsíce zdarma | Jasná hodnota | Může přilákat lovce věcí zdarma | Produkty na předplatné |
| Odemčení funkce | Nízké náklady pro tebe | Funguje jen u uzamčených funkcí | Freemium produkty |
| Merch/dárky | Zapamatovatelné, sdílitelné | Logistická složitost | Firmy zaměřené na značku |
| Dar na charitu | Dobrý pocit | Nižší osobní motivace | Značky s posláním |

---

## Rámec pro dimenzování pobídek

**Udrž pobídku v rámci celkového rozpočtu na akvizici:**
```
Total Referral CAC = Total Reward Cost + Other Acquisition Cost
Max Total Reward Cost = max(0, Target CAC - Other Acquisition Cost)
```

(Celkové CAC z doporučení = celkové náklady na odměny + ostatní náklady na akvizici; maximální celkové náklady na odměny = max(0, cílové CAC − ostatní náklady na akvizici).)

Používej náklady na nově získaného platícího zákazníka za stejnou kohortu a období. Celkové náklady na odměny zahrnují obě strany oboustranné odměny; ostatní náklady na akvizici zahrnují alokované náklady na nástroje, kampaně a správu. Skutečné náklady nebo ušlý příspěvek u kreditů a měsíců zdarma odhaduj konzistentně, místo abys jejich nominální hodnotu bral jako peněžní náklad nebo je ignoroval.

**Příklad:**
- Celoživotní tržby: 1 200 USD; hrubá marže: 70 % → celoživotní hrubý zisk: 840 USD
- Cílové celkové CAC z doporučení: 200 USD
- Ostatní náklady na akvizici na získaného zákazníka: 40 USD
- Maximální kombinované náklady na odměnu: 200 USD − 40 USD = 160 USD (např. 80 USD v hotovosti každé straně)
- Celkové CAC z doporučení: 160 USD + 40 USD = 200 USD

Původní odměna 640 USD by s těmito ostatními náklady vytvořila CAC 680 USD, což překračuje cíl 200 USD. Celoživotní hrubý zisk pomáhá posoudit, zda je zvolený rozpočet na akvizici životaschopný; není to rozpočet na odměny minus cílové CAC. Před přidělením rozpočtu zkontroluj retenci, refundace a dobu návratnosti v penězích. Pokud ostatní náklady už dosahují cílového CAC nebo ho překračují, program pozastav nebo přepracuj; nulový zbývající rozpočet na odměny nedělá z akvizice, která už je přes rozpočet, přijatelnou.

Definici nákladů/kohorty pro CAC najdeš v [návodu Stripe k výpočtu CAC](https://stripe.com/resources/more/cac-in-saas).

**Typické odměny za doporučení:**
- B2C: 10–50 USD nebo 10–25 % z prvního nákupu
- B2B SaaS: 50–500 USD nebo 1–3 měsíce zdarma
- Enterprise: vyšší, často na míru

V ČR počítej s nižšími absolutními částkami úměrnými místním cenám; poměrová vodítka (% z prvního nákupu, měsíce zdarma) se přenášejí lépe než dolarové částky.

---

## Virální koeficient a metriky

### Klíčové metriky

**Virální koeficient (K-faktor):**
```
K = Invitations × Conversion Rate

K > 1 = Viral growth (each user brings more than 1 new user)
K < 1 = Amplified growth (referrals supplement other acquisition)
```

(K = počet pozvánek × konverzní poměr; K > 1 = virální růst, každý uživatel přivede víc než 1 nového; K < 1 = zesílený růst, doporučení doplňují ostatní akvizici.)

**Příklad:**
- Průměrný zákazník pošle 3 pozvánky
- 15 % pozvánek konvertuje
- K = 3 × 0,15 = 0,45

**Míra doporučování:**
```
Referral Rate = (Customers who refer) / (Total customers)
```

(Míra doporučování = zákazníci, kteří doporučují / všichni zákazníci.)

Benchmarky:
- Dobré: doporučuje 10–25 % zákazníků
- Skvělé: 25–50 %
- Výjimečné: 50 %+

**Doporučení na doporučujícího:**

Benchmarky:
- Průměr: 1–2 doporučení na doporučujícího
- Dobré: 2–5
- Výjimečné: 5+

### Výpočet ROI doporučovacího programu

```
Referral program return = (Incremental contribution before program costs - Program costs) / Program costs

Contribution before program costs = Net referred revenue - Serving / product costs
Program costs = Reward economic cost + Allocated tool / campaign costs + Management hours × Loaded hourly cost
```

(Návratnost programu = (přírůstkový příspěvek před náklady programu − náklady programu) / náklady programu. Příspěvek před náklady programu = čisté tržby z doporučení − náklady na obsluhu/produkt. Náklady programu = ekonomické náklady odměn + alokované náklady na nástroje/kampaně + hodiny správy × plně zatížená hodinová sazba.)

Pro tržby i náklady používej stejnou kohortu a stejné období pozorování. Čisté tržby zohledňují refundace a slevy; náklady na obsluhu/produkt zahrnují náklady nutné k dodání nákupu doporučeného zákazníka. Kredity oceňuj konzistentně a neodečítej slevu zároveň v čistých tržbách i v nákladech na odměny. Při vynásobení 100 uváděj poměr v procentech. Při nulových nákladech programu je poměr nedefinovaný; reportuj příspěvek a náklady zvlášť.

**Ilustrativní kontrola marže:** 10 000 USD čistých tržeb z doporučení při 20% příspěvkové marži dává 2 000 USD příspěvku před náklady programu. Při nákladech programu 3 000 USD je návratnost (2 000 USD − 3 000 USD) / 3 000 USD = **−33,3 %**, přestože poměr tržby minus náklady programu je +233,3 %. Tržby nejsou zisk; viz [vysvětlení ROI od Googlu](https://support.google.com/google-ads/answer/1722066?hl=en).

Atribuce doporučení nedokazuje, že všechny doporučené prodeje jsou přírůstkové. Kontrafaktuál odhadni vhodnou kontrolní skupinou (holdout) nebo jiným obhajitelným designem. Pokud máš jen přiřazené prodeje, označ výsledek jako **návratnost přiřazeného příspěvku**, uveď předpoklad přírůstkovosti a netvrď kauzální ROI programu. Odděl pozorovaný návrat hotovosti od projektovaného celoživotního příspěvku.

**Sleduj zvlášť:**
- Náklady na doporučeného zákazníka (CAC přes doporučení)
- LTV doporučených zákazníků (často vyšší než průměr)
- Dobu návratnosti odměn za doporučení
