# Měření dopadu AI vyhledávání za hranicí doporučeného prokliku

Odpovědi AI ovlivňují kupující, kteří nikdy na odkaz neklepnou. Přečtou si doporučení a o pár dní později vyhledají vaši značku nebo napíšou vaši URL. Přehledy doporučené návštěvnosti většinu z toho nezachytí, takže „AI nám skoro žádnou návštěvnost neposílá“ je obvykle mezera v měření a dopad se projevuje v jiných kanálech.

Profound propojil více než dva miliony konverzací s AI s pozdějším chováním při prohlížení (Profound, červenec 2026; observační, jen USA, měřil návštěvy webu, ne nákupy). Nastavení níže formují dvě zjištění:

- Jen **42 %** navazujících návštěv poté, co AI asistent představil značku, proběhlo do 24 hodin. Okno v rámci jedné relace většinu efektu mine.
- Více než **97 %** těchto návštěv nemělo žádný parametr AI doporučení, a to i poté, co ChatGPT zjednodušil klikání na své odkazy.

Data SimilarWebu o cestách zákazníků ukazují stejným směrem: asi 9 % návštěv po doporučení dorazilo jako viditelná AI doporučení (viz [citations-vs-recommendations.md](citations-vs-recommendations.md)). Profound prodává sledování viditelnosti v AI, takže jeho čísla ber jako výzkum dodavatele a nárůst z ani jedné studie neprezentuj jako prognózu pro konkrétní značku.

## Čtyři vrstvy

Každou vrstvu reportuj zvlášť. Rostoucí viditelnost nedokazuje rostoucí tržby.

| Vrstva | Co zachycuje | Odkud pochází |
|---|---|---|
| **Expozice** | Zmínky, doporučení, výraznost, rámování, citace | Sledování promptů (viz [prompt-portfolio.md](prompt-portfolio.md)) |
| **Okamžité chování** | Relace doporučené z AI, vstupní stránky, relace se zapojením | Analytika se seskupenými AI zdroji (viz skill **analytics**) |
| **Odložené chování** | Brandové hledání, přímé návštěvy, opakované návštěvy, konverze napříč relacemi | Brandové dotazy v Search Console, analytika, CRM |
| **Byznysový výsledek** | Registrace, leady, kvalifikovaná pipeline, nákupy, tržby, retence | CRM a fakturace |

## Nastavení

1. **Pojmenuj rozhodnutí.** „Máme dál financovat AEO obsah?“ potřebuje jiný design než „Změnila něco oprava naší stránky s ceníkem?“
2. **Definuj expozici** podle vyhledávače, kohorty promptů, trhu, jazyka a data, abys věděl, co se kdy změnilo.
3. **Oprav zachycení doporučení.** Seskup známé AI zdroje (chatgpt.com, perplexity.ai, gemini.google.com, copilot.microsoft.com, claude.ai atd.) do jednoho kanálu. Zachovej vstupní stránku, referrer a parametry dotazu. Počítej s tím, že to bude podhodnocené. V EU navíc část návštěv bez souhlasu s cookies (zákon č. 127/2005 Sb., ePrivacy) v analytice vůbec neuvidíš.
4. **Přidej odložená okna.** Měř brandové hledání a přímé návštěvy exponovaných stránek v oknech 1 hodina, 24 hodin a 7 dní po známé změně expozice.
5. **Zeptej se lidí.** Pole „Jak jste se o nás dozvěděli?“ s možností AI a doplňující otázka „Na co jste se ptali?“, plus otagované poznámky z obchodních hovorů zachytí cesty, které analytika nevidí.
6. **Propoj s výsledky** v CRM, aniž bys stejnou konverzi započítal napříč vrstvami dvakrát.

## Evaluační designy

Vyber nejsilnější design, který si můžeš dovolit, a řekni, který jsi použil.

| Design | Kdy použít | Spolehlivost |
|---|---|---|
| **Holdout** | Můžeš nechat srovnatelné stránky, produkty nebo trhy beze změny | Nejvyšší |
| **Párové srovnání** | Podobné stránky nebo trhy existují, ale nemůžeš randomizovat | Střední |
| **Přerušená časová řada** | Jedno jasné datum zásahu a dlouhá, stabilní baseline | Střední |
| **Před/po na stabilní kohortě** | Nic lepšího není možné | Nízká; matoucí faktory ji snadno přehluší |
| **Expoziční panel nebo studie inkrementality** | Máš rozpočet na panel dodavatele | Liší se podle metody panelu |

Než začneš číst výsledky, sepiš matoucí faktory: kampaně, launche, mediální pokrytí, sezónnost, změny cen a aktualizace modelů nebo načítání.

## Jazyk reportingu

Řekni, kterou ze tří věcí máš: **pozorování** („brandové hledání po změně vzrostlo o 18 %“), **asociaci** („stránky s více zmínkami v AI měly víc přímých návštěv“), nebo **kauzální výsledek** („holdout stránky se nepohnuly; ošetřené ano“). Většina AEO reportingu podporuje jen první dvě. Řekni to.

U panelových a samostatně vykazovaných dat respektuj pravidla ochrany soukromí: malé skupiny agreguj a dodržuj své zásady souhlasu a uchovávání (v EU GDPR).

---

*Původ frameworku: čtyřvrstvý model, atribuční okna a evaluační designy převzaté (přeformulované a přestrukturované) ze skillu ai-search-attribution-planner od Profound pod licencí MIT a z jeho studie „AI mention effect“ (červenec 2026), uvedeno.*
