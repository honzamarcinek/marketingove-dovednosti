# AI SEO podle typu obsahu

Taktické rady, jak optimalizovat konkrétní typy obsahu pro citace v AI vyhledávání. Tyto taktiky fungují u AI vyhledávačů mimo Google (ChatGPT, Claude, Perplexity, Copilot) a Google AI Overviews / AI Mode neškodí.

Průřezovou strategii najdeš v [SKILL.md](../SKILL.md).

---

## Produktové stránky SaaS

**Cíl:** Být citován v dotazech „Co je [kategorie]?“ a „Nejlepší [kategorie]“. (Realistickým cílem je tu citace; být v odpovědi *doporučen* závisí na konsenzu mimo web — viz [citations-vs-recommendations.md](citations-vs-recommendations.md).)

**Optimalizuj:**
- Jasný popis produktu v prvním odstavci (co dělá, pro koho je)
- Srovnávací tabulky funkcí (vy vs. kategorie, nejen konkurenti)
- Konkrétní metriky („zpracuje 10 000 transakcí za sekundu“, ne „bleskově rychlý“)
- Počet zákazníků nebo sociální důkaz s čísly
- Transparentní ceny (AI cituje stránky s viditelným ceníkem) — přidej soubor `/pricing.md`, aby AI agenti mohli zpracovat vaše tarify bez vykreslení stránky (viz „Strojově čitelné soubory“ v hlavním skillu)
- Sekce FAQ s častými otázkami kupujících

---

## Blogový obsah

**Cíl:** Být citován jako autoritativní zdroj k tématům ve vašem oboru.

**Optimalizuj:**
- Jeden jasný cílový dotaz na článek (nadpis odpovídá dotazu)
- Definice v prvním odstavci u dotazů „Co je“
- Původní data, výzkum nebo citáty expertů
- Viditelné datum „Naposledy aktualizováno“
- Medailonek autora s relevantní kvalifikací
- Interní odkazy na související produktové stránky / stránky funkcí

---

## Srovnávací stránky / stránky alternativ

**Cíl:** Být citován v dotazech „[X] vs [Y]“ a „Nejlepší alternativy k [X]“.

**Optimalizuj:**
- Strukturované srovnávací tabulky (nejen souvislý text)
- Férovost a vyváženost (AI penalizuje zjevně zaujatá srovnání; v ČR/EU musí srovnávací reklama navíc splňovat podmínky občanského zákoníku — objektivní, ověřitelná srovnání)
- Konkrétní kritéria s hodnocením nebo skóre
- Aktuální údaje o cenách a funkcích
- Pro tvorbu těchto stránek použij skill `competitors`

---

## Oborové / segmentové stránky

**Cíl:** Být doporučen, když prompt jmenuje obor nebo velikost firmy („software pro e-mail marketing pro e-commerce“, „software pro výběrová řízení pro státní správu“, „enterprise [kategorie]“). Modely čím dál víc řadí značky do segmentů a personalizují odpovědi, takže obecná stránka může prohrát se segmentovou stránkou konkurenta.

**Optimalizuj:**
- Jedna stránka na každý klíčový obor nebo segment, který skutečně obsluhujete, s oborově specifickými workflow, integracemi, compliance a důkazy od zákazníků
- Začni klíčovými segmenty. Hodně stránek je v pořádku, pokud každá přináší skutečnou hodnotu specifickou pro segment; šablonové stránky, které jen mění název oboru, jsou přesně to, na co míří zásada proti obsahu ve velkém (viz skill `programmatic-seo`). Na malém českém trhu navíc bývá segmentů s reálnou poptávkou méně — začni užším výběrem
- Sjednoť jazyk segmentu s tím, který používáš na profilech u třetích stran (viz [positioning-and-consensus.md](positioning-and-consensus.md))

---

## Dokumentace / obsah nápovědy

**Cíl:** Být citován v dotazech „Jak udělat [X] s [vaším produktem]“.

**Optimalizuj:**
- Formát krok za krokem s číslovanými seznamy
- Ukázky kódu, kde je to relevantní
- Podporovaná strukturovaná data odpovídající viditelnému obsahu (Google zrušil HowTo rich results v září 2023; viz skill **schema**)
- Snímky obrazovky s popisným alt textem
- Jasné předpoklady a očekávané výsledky

---

## Lokální firmy / e-commerce (důraz Googlu)

AI funkce Googlu u lokálních a e-commerce dotazů čerpají z produktových feedů a firemních profilů. Optimalizuj:

- **Feedy Merchant Center** udržované aktuální s přesnými zásobami, cenami a atributy (v ČR obdobně XML feedy pro Heureku, Zboží.cz a Glami)
- **Firemní profil na Googlu** kompletní s otevírací dobou, službami, fotkami, příspěvky a zodpovězenými dotazy (v ČR i profil na Firmy.cz, který se propisuje do Mapy.com a vyhledávání Seznamu)
- **Recenze** — čerstvé a v dostatečném počtu; odpovídej na ně, abys signalizoval aktivní správu (falešné recenze zakazuje zákon o ochraně spotřebitele)
- **Schema oblasti působnosti** pro lokální služby
- **Business Agent** (kde je k dispozici) pro konverzační komunikaci se zákazníky
