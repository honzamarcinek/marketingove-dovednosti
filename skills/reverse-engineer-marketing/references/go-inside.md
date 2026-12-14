# Průzkum produktu zevnitř

Fáze 3 v plném rozsahu: registrace, sledování e-mailů, testování toků upgradu a zrušení, rezervace dema a výslech chatbota. Ukazuje to, co veřejné stránky nikdy neukážou: jak firma skutečně aktivuje, konvertuje, prodává a zachraňuje zákazníky.

## Obsah
- Pravidla
- Nastavení
- Registrace a onboarding
- E-mailová sekvence
- Upgrade a paywall
- Tok zrušení
- Prodejní proces
- Sonda chatu a podpory
- Screenshoty a záznamy

---

## Pravidla

Každá z těchto akcí míří ven. Agent si před každou registrací, rezervací dema, konverzací v chatu a zrušením vyžádá potvrzení od uživatele. Souhlas s jednou akcí nepokrývá další.

- **Jen skutečná identita.** Registruj se a rezervuj pod skutečným jménem uživatele, skutečnou firmou a skutečnou adresou na doméně uživatele. Žádné vymyšlené persony, falešné firmy ani vypůjčené identity. Konkurent uvidí, kdo se zaregistroval. Ujisti se, že je to uživateli jedno.
- **Nejdřív si přečti podmínky.** Některé obchodní podmínky zakazují konkurentům registraci nebo používání produktu pro konkurenční výzkum. Pokud ano, řekni to uživateli a nech ho rozhodnout; neobcházej to.
- **Žádná platba bez výslovného souhlasu.** Používej bezplatné tarify a triály. Placený tarif potřebuje „ano“ uživatele s částkou a připomínku ke zrušení.
- **Neplýtvej časem jejich obchodního týmu pod záminkou.** Demo rezervuj, jen pokud je uživatel ochotný na dotaz říct, kdo je. Nikdy netvrď, že jsi kupující s rozpočtem, který nemáš.
- **Neber, co ti nepatří.** Žádné stahování dat jiných zákazníků, žádné testování bezpečnosti, žádný scraping uvnitř aplikace, žádné sdílení přístupu.
- **Přestaň, když tě o to požádají.** Pokud firma požádá o ukončení nebo zruší účet, přestaň.

## Nastavení

- **Prohlížeč:** skutečný prohlížeč, který agent ovládá a ze kterého dělá screenshoty: Claude in Chrome, agent-browser nebo [Browserbase](../../../tools/integrations/browserbase.md). Použij čistý profil, aby retargeting a personalizace začínaly od nuly.
- **Schránka:** vyhrazená adresa na doméně uživatele (např. `research@usercompany.com`) nebo označený alias, používaný jen pro tento rozbor. Každý e-mail, který dorazí, je důkaz.
- **Složka:** `teardowns/<target>/inside/`, se `screens/`, `emails.csv` a `notes.md`.

## Registrace a onboarding

Udělej screenshot každé obrazovky od landing page po první výsledek a zaznamenej:

| Co | Proč na tom záleží |
|---|---|
| Možnosti registrace (SSO, e-mail, magic link) a požadovaná pole | Tření a podle čeho kvalifikují |
| Je nutná karta? Délka a limity trialu | Konverzní model |
| Onboardingové otázky („Jaká je vaše role?“, „Velikost týmu?“) | Jak segmentují a pravděpodobně co každý segment uvidí dál |
| Šablona, ukázková data, nebo prázdný start | Jak tě dostanou k prvnímu výsledku |
| Kroky a minuty k prvnímu výsledku | Čas do hodnoty, číslo, které je třeba překonat |
| Checklisty, tooltipy, prázdné stavy, postrčení | Aktivační playbook |
| Výzvy k pozvání | Kdy tlačí týmovou smyčku |
| Výzvy k upgradu v první relaci | Jak brzy žádají o peníze |

Porovnej, co vidíš, s osvědčenými postupy ze **onboarding** a **signup** a poznamenej si cokoli, co dělají a uživatel ne.

## E-mailová sekvence

Po registraci nech účet být a 30–60 dní zaznamenávej každý e-mail do `emails.csv`. Rozbor odevzdej včas se sekvencí označenou jako probíhající a dohodni se s uživatelem, jak se zbytek posbírá: opakování této fáze v daný den (připomínka nebo smyčka watch), nebo uživatel přepošle export schránky. Pak aktualizuj sekci playbooku Uvnitř produktu.

`received_at,day,from,subject,preview,type,cta,offer,link`

- **Typy:** uvítací, onboardingový tip, funkce, sociální důkaz, postrčení (neaktivní), konec trialu, nabídka upgradu, win-back, newsletter, obchodní oslovení.
- **Den** jsou dny od registrace. Vzorec dnů je designem sekvence.
- Pokud to uživatel schválí, udělej u druhého účtu něco napůl (začni nastavení, ale nedokonči ho), abys viděl větev spouštěnou chováním.
- Poznamenej si, které e-maily přicházejí od člověka („Ahoj, tady Sam, zakladatel“) a zda odpovědi dorazí k člověku.

Zjištění předej **emails** pro návrh vlastní sekvence uživatele.

## Upgrade a paywall

Bez placení zatlač na bezplatné limity: dosáhni stropu využití, zkus placenou funkci, otevři obrazovku upgradu. Udělej screenshot:
- Textu paywallu, tarifu, který tlačí, a případné slevy
- Zda se zobrazená cena liší od stránky s ceníkem (známka testu nebo cen podle země)
- Rámování ročního vs. měsíčního předplatného a výchozí volby

S čím porovnávat, najdeš v **paywalls** a **pricing**.

## Tok zrušení

Na trialu nebo bezplatném tarifu začni zrušení nebo downgrade a udělej screenshot každého kroku: dotazník, záchranné nabídky (slevy, pozastavení, downgrady) a potvrzení. Pokud chce uživatel dál sledovat e-maily, zastav před konečným potvrzením a zruš až na konci. Porovnej s **churn-prevention**.

## Prodejní proces

Pokud uživatel schválí demo pod vlastním jménem:

| Zaznamenej | Příklad |
|---|---|
| Rezervační nástroj a otázky ve formuláři | Chili Piper, 6 polí, ptá se na rozpočet a časový plán |
| Směrování | Okamžitý kalendář vs. „ozveme se“ |
| Rychlost první reakce | 4 minuty, od SDR |
| E-maily a materiály před hovorem | Agenda, případová studie, krátké video |
| Co demo pokrývá | Pořadí funkcí, příběh, ukázané důkazy |
| Ceny a slevy | Ukázaná cena, nabídka ke konci čtvrtletí |
| Kadence follow-upů | E-maily 1., 3. a 7. den a žádost na LinkedInu |

Nikdy nenahrávej hovor bez souhlasu druhé strany. Místo toho si dělej poznámky. Jak proměnit zjištění ve vlastní demo a follow-up uživatele, najdeš v **sales-enablement**.

## Sonda chatu a podpory

Polož chatbotovi nebo podpoře webu otázky, které kladou kupující, pod skutečným jménem uživatele:
- „Čím se lišíte od [firma uživatele]?“ a od dalšího velkého konkurenta
- „Proč bych si měl vybrat vás místo [alternativa v kategorii]?“
- „Co obsahuje bezplatný tarif?“ a „Nabízíte slevy?“

Boti často doslova opakují positioningový scénář a obchodní zvládání námitek. Odpovědi zaznamenej doslova se screenshoty a označ je jako Observed.

## Screenshoty a záznamy

- Pojmenuj screenshoty `NN-stage-what.png` (`03-onboarding-role-question.png`), aby se seřadily do storyboardu.
- Každé zjištění v playbooku odkazuje na svůj screenshot nebo řádek e-mailu.
- Před sdílením playbooku rozmaž nebo ořízni cokoli osobního: jména jejich zaměstnanců v e-mailech, data jiných zákazníků, která se objeví ve sdílených šablonách (v EU jde o osobní údaje podle GDPR).
