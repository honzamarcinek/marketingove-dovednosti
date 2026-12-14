# Paywally mobilních předplatitelských aplikací

Spotřebitelské předplatitelské aplikace pro iOS a Android (fitness, vzdělávání, soustředění, víra, skenery) fungují na jiné mechanice paywallu než upgradové obrazovky SaaS. Platby jdou přes obchody s aplikacemi, paywall obvykle sedí uvnitř onboardingu a většina tržeb pochází z ročního tarifu prodaného hned první den. Tuto referenci používej pro takové aplikace; zbytek skillu dál platí pro copy, design a testování.

## Obsah

- Umístění: po prvním personalizovaném výsledku
- Tvrdý paywall vs. freemium
- Prezentace tarifů
- Triály
- Jedna nabídka při opuštění
- Poplatky obchodů a webová pokladna
- Unit economics na stažení
- Checklist pro schválení v App Store

## Umístění: po prvním personalizovaném výsledku

Běžný vzorec je **onboarding → personalizovaný výsledek → paywall**. Onboarding položí pár otázek na cíl uživatele, aplikace ukáže něco vytvořeného přímo pro něj (plán, skóre, první analýzu) a paywall následuje, dokud je ten výsledek na obrazovce. Výsledek je moment hodnoty, o který se paywall opírá; paywall při prvním spuštění, než se stalo cokoli osobního, žádá peníze, aniž by měl na co ukázat.

## Tvrdý paywall vs. freemium

Tvrdý paywall (bez trialu nebo nákupu nejde používat jádro aplikace) i freemium (omezený bezplatný tarif) jsou legitimní. RevenueCat State of Subscription Apps 2026 zjistil, že aplikace s tvrdým paywallem převedly za prvních 35 dní na placené zhruba pětkrát víc uživatelů než freemium aplikace, zatímco roční retence ročních předplatitelů byla u obou zhruba stejná (27 % vs. 28 %). Freemium se pořád hodí, když bezplatný tarif pohání sdílení nebo doporučení. Pokud bezplatný tarif necháš, omez ho denně, aby byl limit cítit v rámci návyku, ne až po měsíci.

## Prezentace tarifů

1. **Na první místo dej roční tarif** a jako doprovodný text uveď ekvivalent za týden nebo měsíc („$0.58/týden, účtováno $29.99 ročně“). Účtovaná částka a období musí zůstat jasné; rozpad je rámování, ne náhrada.
2. **Nabídni nanejvýš jednu kratší variantu** (týdenní nebo měsíční) pro srovnání.
3. **Lokalizuj ceny podle storefrontu**, místo abys přepočítával jednu cenu (pro ČR nastav cenu v Kč s „kulatou“ psychologickou hladinou, ne mechanický přepočet z dolarů).
4. **Testuj cenu, mix tarifů, délku trialu a design** vzdáleně, aby změny nevyžadovaly vydání nové verze aplikace. Umí to platformy pro paywally jako Superwall, RevenueCat Paywalls a Adapty; vyber podle toho, co sedí k tvému stacku.

## Triály

- **Nabídni bezplatný trial na ročním tarifu** a naplánuj připomínku před jeho koncem. Překvapivá obnovení vedou k refundacím, jednohvězdičkovým recenzím a chargebackům.
- **Délka trialu je test, ne výchozí nastavení.** Data RevenueCat za rok 2026 ukazují, že delší triály (17+ dní) konvertují s vyšším mediánem než triály na čtyři dny a méně, za cenu delšího čekání na tržby. Krátké triály sedí aplikacím, kde hodnota dorazí během dne či dvou; delší triály návykům, které se tvoří týden.

## Jedna nabídka při opuštění

Když někdo zavře paywall bez zahájení trialu, standardním krokem je jedna zlevněná roční nabídka. Ukaž ji **jednou**, ne při každém zavření, a drž ji v souladu s pravidly z hlavního skillu (respektuj odmítnutí, žádné falešné odpočty).

## Poplatky obchodů a webová pokladna

Poplatky se mění a liší podle země, takže je ber jako snímek stavu (říjen 2026) a před modelováním ověř aktuální podmínky:

- **Apple:** předplatné platí 15 % pro členy App Store Small Business Program (pod 1 mil. USD ročních výnosů). Jinak 30 % v prvním roce předplatitele a 15 % potom.
- **Google Play (USA, Spojené království, EHP, od 30. června 2026):** 10% servisní poplatek u předplatného plus 5% poplatek za billing, když se použije billing Google Play, tedy v praxi 15 %. 10% servisní poplatek platí i tehdy, když uživatelé platí přes alternativní platební systém nebo webový odkaz; odpadá jen poplatek za billing. Další trhy následují později.
- **Odkazy z iOS v USA na webovou pokladnu** jsou povolené a provize Applu z nich se teprve určuje u soudu. Modeluj webovou cestu v rozpětí možných sazeb, ne s nulou.

V EU: podmínky alternativních plateb a odkazů ven se v EU řídí nařízením DMA a liší se od USA; před stavbou webové cesty ověř aktuální pravidla Applu a Googlu pro EU storefronty.

**Funnel web → aplikace:** reklama → webový onboardingový kvíz → webový paywall → odkaz ke stažení. Přesouvá platbu mimo obchod a umožňuje testovat onboarding bez vydávání aplikace, ale přidává krok mezi reklamou a aplikací. Než ho postavíš, ověř pravidla odkazů ven pro každý storefront.

## Unit economics na stažení

```
revenue per download = trial start rate × trial-to-paid rate × yearly price × (1 − store fee)
```

(tržby na stažení = míra zahájení trialu × konverze trialu na placený × roční cena × (1 − poplatek obchodu))

Pracovní odhad jednoho zakladatele je, že trial zahájí 30 % stažení a 30 % trialů zaplatí zhruba $30 ročně, což dává asi $2.70 na stažení před poplatky. Ber to jako výchozí předpoklad, který během pár týdnů po spuštění nahradíš vlastními čísly, ne jako benchmark. Tržby na stažení ti řeknou, kolik můžeš zaplatit za instalaci v reklamách nebo u tvůrců.

## Checklist pro schválení v App Store

- [ ] Cena, období účtování, délka trialu a „automaticky se obnovuje až do zrušení“ zobrazené na paywallu
- [ ] Odkazy na podmínky použití (EULA) a zásady ochrany osobních údajů
- [ ] Obnovení nákupů (Restore Purchases)
- [ ] Viditelné zavírací tlačítko, žádné dark patterns
- [ ] Naplánovaná připomínka konce trialu
- [ ] Události `paywall_viewed`, `trial_started` a `subscription_started` se odesílají s ID varianty paywallu

---

*Vzorce převzaty z ai-app-playbook Blakea Andersona (MIT, říjen 2026); data o konverzi a délce trialu z RevenueCat State of Subscription Apps 2026; poplatky z Android Developers Blogu od Googlu (červen 2026), podmínek Apple Small Business Program a zpravodajství o řízení Epic v. Apple ohledně odkazů ven.*
