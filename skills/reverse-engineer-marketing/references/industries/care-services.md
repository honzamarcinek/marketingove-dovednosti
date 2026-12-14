# Pečovatelské služby: balíček pro rozbor

Tento balíček načti, když cílová firma poskytuje péči o lidi: senior bydlení, domácí péči, domácí zdravotní péči, hospicovou péči, péči o děti a jesle, nebo doučování a vzdělávací centra provozovaná jako lokální služba. Růst tu vede přes rodiny a doporučitele. Kupujícím bývá dospělé dítě nebo rodič, rozhodnutí je emotivní a naléhavé a to, kdo bude vybrán, ovlivňují zprostředkovatelské agentury, nemocnice a registry oprávnění.

## Obsah
- Jak segment poznat
- Co tu pohání růst
- Signály ke sběru
- Pohled zevnitř
- Pravidla, která omezují kopírování
- Postupy, které se obvykle dají převzít
- Metriky, na které se ptát

---

## Jak segment poznat

- Hlavní výzvy k akci typu „Domluvit prohlídku“, „Bezplatné posouzení doma“, „Ověřit volnou kapacitu“ nebo „Zapsat se do pořadníku“.
- Stránky lokalit nebo zařízení s úrovněmi péče (samostatné bydlení, asistované bydlení, péče o lidi s demencí), seznamy služeb (společnost, osobní péče, odborná ošetřovatelská péče) nebo věkovými skupinami a třídami u péče o děti.
- Ceníky s „od“ nebo „kontaktujte nás“ a stránky o platbách z pojištění dlouhodobé péče, výjimek Medicaid, veteránských dávek nebo příspěvků na péči o děti.
- Prohlášení o oprávnění a čísla licencí v patičce, u domácí zdravotní a hospicové péče „Medicare-certified“.
- Franšízové značky s mnoha lokálními územími (`/locations/<city>`). `teardown.mjs detect <domain>` a `teardown.mjs site <domain>` většinu z toho označí.

## Co tu pohání růst

- **Plátce rozděluje model.** Medicare hradí domácí zdravotní a hospicovou péči na základě lékařské indikace, takže ty rostou přes doporučení nemocnic a lékařů. Nezdravotní domácí péče a většina asistovaného bydlení se platí soukromě, z pojištění dlouhodobé péče nebo z výjimek Medicaid, takže rostou přes rodiny, vyhledávání a zprostředkovatelské agentury. Péče o děti stojí na soukromých platbách a státních příspěvcích. V ČR jde o kombinaci úhrad zdravotních pojišťoven (domácí zdravotní péče), příspěvku na péči a plateb klientů a rodin.
- **Uprostřed stojí zprostředkovatelské a doporučovací agentury.** Služby pro umisťování seniorů a tržiště péče sbírají poptávky rodin a předávají je poskytovatelům, často za poplatek za doporučení. Závislost poskytovatele na nich je náklad i riziko.
- **Skutečným omezením je obsazenost a kapacita.** Senior bydlení roste zaplňováním jednotek, domácí péče náborem pečovatelů, péče o děti počtem povolených míst a poměrem personálu k dětem. Signály náboru a kapacity často vysvětlí křivku lépe než marketing.
- **Rozhodnutí nesou recenze a inspekce.** Rodiny si před zavoláním čtou recenze, státní hvězdičková hodnocení a inspekční zprávy.
- **Záleží na lokální hustotě.** Franšízy a řetězce rostou území po území a doporučovací vztahy s místními nemocnicemi, lékaři a školami se časem sčítají.

## Signály ke sběru

| Signál | Kde nebo jak | Co ukazuje |
|---|---|---|
| ★ Státní hodnocení a inspekce | CMS Care Compare a CMS Provider Data Catalog pro domácí zdravotní péči, hospice a pečovatelské domy; státní vyhledávače oprávnění a inspekcí pro asistované bydlení a péči o děti | Hvězdičková hodnocení, výsledky kontrol, nedostatky a kapacita: veřejná fakta, která rodiny vidí jako první |
| ★ Záznamy o oprávnění | Státní databáze oprávnění (povolená kapacita, data vydání, sankce); v ČR Registr poskytovatelů sociálních služeb (MPSV) a Národní registr poskytovatelů zdravotních služeb | Nové lokality a povolená místa nebo lůžka, s datem jako tahy v moves.csv |
| Počet lokalit a území | Záznamy stránky lokalit ve Wayback Machine; `teardown.mjs sitemap-growth <domain>` | Tempo expanze a akvizice |
| Přítomnost u zprostředkovatelů a na tržištích | Profily na platformách pro umisťování seniorů a tržištích péče, vyhledávače péče o děti | Závislost na doporučovacích agenturách a kde je rodiny nacházejí |
| Recenze zaměřené na péči | Recenzní weby senior bydlení a domácí péče, tržiště péče, plus oficiální Places API nebo ruční čtení Google | Rychlost přibývání recenzí podle lokality; špičky jsou kampaně |
| ★ Nábor pečovatelů a personálu | Kariérní stránky a pracovní portály, podle lokality | Růst kapacity a zda je nábor úzkým hrdlem |
| Stránky s cenami a platbami | `teardown.mjs history <url>` na ceníkových stránkách; Wayback stránek s možnostmi úhrady | Změny cen a kdy přidali možnosti Medicaid, VA nebo příspěvků |
| Programy pro doporučující partnery | Stránky pro nemocnice, lékaře, propouštěcí sestry nebo školy | Profesní doporučovací motory |
| Obsah pro rodinné rozhodovatele | Průvodci, jak péči zaplatit, jak vybrat školku, varovné signály; `teardown.mjs sitemap-growth <domain>` | Jejich motor ve vyhledávání a kdy ho spustili |
| Placené vyhledávání a sociální sítě | `teardown.mjs sc-ads <name> --domain <domain>` a knihovny reklam | Které úrovně péče a lokality platí za zaplnění |
| Prohlídky a dny otevřených dveří | Stránky akcí a příspěvky na sociálních sítích | Jejich hlavní konverzní událost a její frekvence |
| Sledování hovorů | `teardown.mjs phones <url>` | Které kanály sledují zvlášť |

## Pohled zevnitř

- **Nerezervuj prohlídky ani posouzení, které nebudeš potřebovat.** Prohlídka senior bydlení nebo posouzení doma zabere čas obchodní ředitelce nebo zdravotní sestře. Rezervuj jen tehdy, když uživatel péči skutečně potřebuje pro vlastní rodinu.
- **Neodesílej poptávky zprostředkovatelům kvůli průzkumu.** Jedna poptávka se předá mnoha poskytovatelům a spustí hovory na uživatele.
- Se souhlasem a při skutečné potřebě: rezervuj prohlídku nebo si vyžádej informace pod skutečným jménem uživatele a pak zaznamenej dobu odezvy, frekvenci follow-upů, kladené otázky, transparentnost cen a nabídky záloh nebo nástupu.
- Nikdy nesdílej zdravotní údaje, věk ani rodinné poměry jiných lidí. Nikdy nefoť klienty ani děti.

## Pravidla, která omezují kopírování

- **Doporučení v rámci Medicare a Medicaid:** federální Anti-Kickback Statute zakazuje platit za doporučení pacientů krytých federálními zdravotními programy. Doporučovací programy domácí zdravotní a hospicové péče musí zkontrolovat právník.
- **Pravidla pro zprostředkovatelské agentury:** některé státy regulují agentury pro umisťování a doporučování seniorů. Například Washington a Oregon vyžadují zveřejnění poplatků a vztahů. Než spustíš model s poplatkem za doporučení nebo na něj spolehneš, ověř státní pravidla.
- **Oprávnění a reklama:** státy omezují, jak se smějí nazývat poskytovatelé bez oprávnění („assisted living“, „licencovaná školka“), a mnohé vyžadují čísla licencí v reklamách. V ČR smí sociální služby poskytovat jen registrovaní poskytovatelé podle zákona o sociálních službách.
- **Zdraví a soukromí:** na poskytovatele domácí zdravotní a hospicové péče se vztahuje HIPAA, takže platí omezení sledování z balíčku pro zdravotnictví. V EU jsou zdravotní údaje zvláštní kategorií podle GDPR. Fotky a příběhy dětí vyžadují souhlas rodičů.
- **Recenze:** platí pravidlo FTC o spotřebitelských recenzích (v ČR/EU zákaz falešných recenzí podle zákona o ochraně spotřebitele) a rodiny často píší za klienta; nežádej o recenze výměnou za slevy.

## Postupy, které se obvykle dají převzít

| Postup | Proveď pomocí |
|---|---|
| Průvodci pro rodinné rozhodovatele (jak péči zaplatit, jak ji vybrat) | **content-strategy**, **lead-magnets** |
| Stránky lokalit s hodnoceními, oprávněními a skutečným personálem | **programmatic-seo**, **schema** |
| Program prohlídek a dnů otevřených dveří s follow-upem | **events**, **emails** |
| Program pro profesní doporučující partnery | **co-marketing**, **sales-enablement** |
| Program recenzí od rodin po nástupu nebo zápisu | **referrals** |
| Komunikace pořadníku a kapacity pro plně obsazené lokality | **cro**, **copywriting** |
| Nábor pečovatelů jako marketingový kanál | **ads**, **social** |

## Metriky, na které se ptát

- **Obsazenost nebo míra zápisu:** obsazené jednotky, obsloužení klienti nebo zaplněná místa, podle lokality.
- **Poměr poptávek k prohlídkám nebo posouzením** a **poměr prohlídek k nástupu nebo zápisu.**
- **Náklady na nástup nebo nového klienta:** podle kanálu, včetně poplatků zprostředkovatelům.
- **Skladba zdrojů doporučení:** rodiny, zprostředkovatelské agentury, nemocnice a lékaři, vyhledávání.
- **Délka pobytu nebo trvání klientského vztahu:** měsíce na klienta, rezidenta nebo dítě.
- **Nábor a fluktuace pečovatelů:** kapacitní omezení domácí péče.
