# First-party atribuce — postup pro vlastní atribuci

Jak měřit a propojovat atribuci vlastními silami, když ovládáš web/aplikaci. Tohle je stavební větev (Pilíř B). Vychází ze skutečných produkčních implementací a je nezávislá na nástroji — **PostHog + SavvyCal jsou zpracovaný příklad**, ale vzor platí pro jakýkoli nástroj produktové analytiky s `identify()`/merge (Segment, Amplitude, user-id v GA4) a jakoukoli konverzní doménu třetí strany s metadata passthrough + webhookem (Calendly, Cal.com, Stripe Checkout, Typeform).

Hlavní metoda — uzavření mezery v `identify()`, aby se konverze spojily s anonymní historií prohlížení — je **převzata z přístupu Tessy Kriesel k atribuci v PostHogu**. Několik produkčních vylepšení, díky kterým to funguje ve velkém, je také od ní a zásluhy uvádíme přímo v textu: zachycení celé cesty kontaktů, které zásobuje modelovou větev (Krok 4), poslední míle do CRM se source/confidence/basis a rozlišením Placené vs. Organické (Krok 5), agregace na účet a období „počítej s téměř nulou, dokud není propojení ověřené, se záložním kampaňovým oknem + zpětným doplněním“ (Propojení napříč subdoménami). Čest, komu čest náleží.

## Jedna myšlenka

First-party atribuce spojuje **anonymní prohlížení** s **konečnou konverzí**:

```
anonymous visitor          identify() at conversion         breakdown
─────────────────          ────────────────────────         ─────────
distinct_id = anon_uuid    identify(email)                  conversion event
$initial_utm_source=...  → merges anon history        →     by $initial_utm_source
$initial_referrer=...      into person(email)               = "where do customers come from"
```

(Volně: anonymní návštěvník → `identify()` při konverzi sloučí anonymní historii s osobou podle e-mailu → konverzní událost rozpadnutá podle `$initial_utm_source` = „odkud přicházejí zákazníci“.)

Všechno níže slouží tomuto spojení. Pokud se `identify()` nikdy neodpálí, každý zákazník vypadá, jako by se zjevil odnikud — to je *ta mezera*.

V ČR/EU: anonymní ID a first-touch vlastnosti se ukládají do cookies/localStorage, takže potřebuješ souhlas podle zákona č. 127/2005 Sb. (ePrivacy) a právní základ podle GDPR. Bez souhlasu analytiku nespouštěj a identity neslučuj; v metrikách pokrytí počítej s tím, že část návštěvníků chybí.

## Krok 0 — Než začneš stavět, udělej audit

Nejdražší chybou je přestavět atribuci, která už funguje. Mnoho SaaS aplikací už volá `identify()` při registraci a first-touch už mají v profilech osob. **Nejdřív zkontroluj živá data:**

- Obsahují profily osob `$initial_utm_source` / `$initial_referring_domain`?
- Rozpadá se konverzní událost (`Signed up`, `Converted to paid`) *čistě* podle kanálu, nebo je všechno „Direct“?
- Je identita klíčovaná **e-mailem**, nebo interním **UUID**? (To mění každou pojistku níže.)
- Funguje propojení napříč subdoménami (marketingový web → app.yourdomain.com)?

Měř jen **konkrétní konverze, které opravdu nejsou propojené**. V jednom reálném auditu byl samoobslužný funnel už vyřešený od začátku do konce; *jedinou* mezerou byla rezervace na doméně třetí strany. Nesahej na to, co funguje.

## Krok 1 — Identify při každé skutečné konverzi

V každém okamžiku konverze zavolej `identify()` se stabilním ID a nastav vlastnosti osoby:

```js
// Před použitím jako distinct_id normalizuj — analytické nástroje porovnávají přesné řetězce,
// takže "Corey@x.com" a "corey@x.com" by se jinak rozdělily na dvě osoby.
export function identifyUser(email) {
  const normalized = email.trim().toLowerCase();
  window.posthog?.identify(normalized, { email: normalized });
}
```

S `person_profiles: 'identified_only'` je tohle okamžik, kdy se osoba vytvoří a připíší se jí first-touch vlastnosti. Odpal to při úspěšném odeslání formuláře, registraci, prvním nákupu — v jakémkoli okamžiku, kdy zjistíš, kdo anonymní návštěvník ve skutečnosti je.

## Krok 2 — Propojení konverzí na doméně, kterou nevlastníš

Když se konverze dokončí na doméně třetí strany (rezervační nástroj, hostovaná pokladna), nemůžeš tam spustit svou analytiku. Propašuj anonymní ID přes **metadata passthrough** daného nástroje a pak ho ve **webhooku** slouč zpět.

### 2a — Dekorátor odkazů ve fázi capture

Jeden posluchač na úrovni dokumentu přepíše každý odchozí rezervační odkaz v okamžiku kliknutí — žádné úpravy jednotlivých CTA, a pokryje běžná kliknutí, aktivaci klávesnicí i kliknutí prostředním tlačítkem (`auxclick`):

```js
// Při každé aktivaci SavvyCal obnov anonymní metadata; zastaralá ID vymaž.
function decorate(e) {
  const anchor = e.target?.closest?.("a[href]");
  if (!(anchor instanceof HTMLAnchorElement)) return;

  let url;
  try { url = new URL(anchor.href); } catch { return; }
  const host = url.hostname;
  if (host !== "savvycal.com" && !host.endsWith(".savvycal.com")) return;

  const distinctId = getPostHogDistinctId();   // jen anonymní — viz pojistka
  if (distinctId) {
    url.searchParams.set("metadata[ph_distinct_id]", distinctId);
  } else {
    // Stejný odkaz mohl být dekorován už před identify() nebo reset().
    url.searchParams.delete("metadata[ph_distinct_id]");
  }
  anchor.href = url.toString();
}
document.addEventListener("click", decorate, true);    // fáze capture
document.addEventListener("auxclick", decorate, true);
```

Předčasný návrat, když pojistka aktuální ID odmítne, by na odkazu nechal dříve přidaná metadata. Místo toho odstraň právě ten jeden parametr a zachovej cestu rezervace, ostatní parametry i fragment. Po změně identity zkontroluj `click` i `auxclick`.

U **vloženého embedu** (např. `/demo` s vloženým kalendářem) předej stejné ID v konfiguraci metadat embedu; při nových návštěvách na ID krátce počkej (polling ~2 s), ale nikdy neblokuj vykreslení kalendáře.

### 2b — Bezpečné čtení anonymního ID

Stub SDK řadí volání do fronty, než se načte, takže `get_distinct_id()` zpočátku vrací undefined — sáhni proto po vlastní cookie nástroje:

```js
export function getPostHogDistinctId() {
  if (typeof window === "undefined") return null;

  // Preferuj načtené SDK.
  try {
    if (window.posthog?.__loaded) {
      const id = window.posthog.get_distinct_id();
      if (id) return isAnonymousDistinctId(id) ? id : null;
    }
  } catch {}

  // Než SDK dokončí načítání, použij cookie PostHogu.
  try {
    const prefix = `ph_${POSTHOG_API_KEY}_posthog=`;
    const cookie = document.cookie.split(/;\s*/).find(c => c.startsWith(prefix));
    if (!cookie) return null;
    const parsed = JSON.parse(decodeURIComponent(cookie.slice(prefix.length)));
    return typeof parsed.distinct_id === "string" && isAnonymousDistinctId(parsed.distinct_id)
      ? parsed.distinct_id : null;
  } catch { return null; }
}
```

### 2c — Sloučení ve webhooku

Nástroj třetí strany vrátí tvoje metadata ve webhooku `booking.created` (nebo `checkout.completed`). Odpal sloučení identit + konverzní událost do ingestion endpointu tvé analytiky:

```js
// E-mail z rezervace normalizuj stejně jako aplikace (Krok 1), jinak se
// osoba z rezervace oddělí od identity téhož uživatele v aplikaci.
const userId = email.trim().toLowerCase();

const events = [];
if (anonId) {
  events.push({
    event: "$identify",
    distinct_id: userId,                                  // známá osoba
    properties: { $anon_distinct_id: anonId, $set: { email: userId, name } },  // sloučení cesty
  });
}
events.push({
  event: "discovery_call_booked",
  distinct_id: userId,
  properties: { booking_id, journey_linked: Boolean(anonId) },  // sleduj míru záložního režimu
});

// Spouštěj až po obchodně kritické práci rezervace; analytika ji nesmí shodit.
try {
  const response = await fetch(`${POSTHOG_HOST}/batch/`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ api_key: POSTHOG_API_KEY, batch: events }),
    signal: AbortSignal.timeout(3000),
  });
  // fetch se vyřeší i při HTTP chybách; vyřešený promise neznamená přijetí.
  if (!response.ok) {
    console.warn("Analytics ingestion rejected", { booking_id, status: response.status });
  }
} catch {
  // Timeouty a síťové chyby nejsou fatální. Nikdy neloguj payload ani e-mail.
  console.warn("Analytics ingestion unavailable", { booking_id });
}
```

Když žádné ID nepřežije (odkaz obešel dekorátor, např. rezervační odkaz ve vygenerovaném e-mailu/PDF), přejdi na **zachycení jen podle e-mailu** s `journey_linked: false`. Konverzi pořád máš; jen pro ni nemáš cestu.

**Výhrada k přežití first-touch (specifika PostHogu):** sloučení přes `$anon_distinct_id` přenese historii *událostí* anonymní osoby, ale s `person_profiles: 'identified_only'` anonymní návštěvník možná nikdy neměl profil osoby, takže jeho first-touch vlastnosti `$initial_*` nemusejí na sloučenou osobu dopadnout. Dvě robustní řešení: zavolej na klientovi `posthog.createPersonProfile()` *dřív*, než návštěvník odejde na doménu třetí strany (aby profil a jeho `$initial_*` existovaly a bylo do čeho slučovat), **nebo** zachyť first-touch hodnoty na klientovi, pošli je stejným metadata passthrough a ve webhooku je znovu nastav pomocí `$set_once` (`$set_once` nikdy nepřepíše existující hodnotu, takže je bezpečný). Bez jednoho z nich můžeš mít rezervaci spojenou s *událostmi* cesty, ale prázdné `$initial_utm_source` u osoby — ověř na skutečné rezervaci. ([posthog-js#1524](https://github.com/PostHog/posthog-js/issues/1524).)

## Krok 3 — Pojistky (nepřeskakuj)

### Ochrana anonymity — při pochybnosti nic

Pašuj vždy jen *anonymní* ID. Po `identify()` se z aktuálního `distinct_id` stane e-mail/UUID uživatele — jeho únik do URL třetí strany nebo slučování podle něj ve webhooku spojí nesouvisející lidi a vyzradí osobní údaje.

**Vyber pojistku, která odpovídá tvému modelu identity — ty dvě nejsou zaměnitelné.** Kontrola `@` níže je bezpečná *jen*, když aplikace identifikuje přes **e-mail**; nekopíruj ji do aplikace s identitou přes UUID.

```js
// JEN pro aplikace s identitou přes E-MAIL. True jen pro ID, která je bezpečné propašovat:
// odmítni hodnoty ve tvaru e-mailu (identifikovaný e-mail) a omez délku.
export function isAnonymousDistinctId(id) {
  return id.length > 0 && id.length <= 100 && !id.includes("@");
}
```

**Pokud aplikace identifikuje přes UUID, ne e-mail**, je kontrola `@` k ničemu — identifikované UUID by jí prošlo a uniklo. Místo toho otestuj, že aktuální `distinct_id` je stále rovno `device_id` (volání `identify()` změní `distinct_id`, ale `device_id` ponechá), a **při pochybnosti neposílej nic**, když `device_id` nejde přečíst:

```js
// Varianta pro identitu přes UUID: anonymní jen tehdy, když distinct_id == device_id.
function isAnonymous(posthog) {
  const did = posthog.get_distinct_id?.();
  const dev = posthog.get_property?.("$device_id");
  if (!did || !dev) return false;   // nejednoznačné → ber jako identifikované, neposílej nic
  return did === dev;
}
```

Pravidlo v jednom řádku: **když je identita nejednoznačná, neposílej nic.** Chybějící cesta je mezera v datech; chybné sloučení je poškození.

### Kvalita first-touch dat — nejlevnější velká výhra

Přesměrování přepisují skutečný první kontakt, nafukují „Direct“/„Referral“ a skrývají skutečnou akvizici. Vyřaď tyto domény z klasifikace referrerů/kanálů (obvykle změna *nastavení* v analytickém nástroji, ne kód):

- **OAuth / checkout přesměrování:** `accounts.google.com`, `login.microsoftonline.com`, `login.live.com`, `checkout.stripe.com` (v ČR přidej i domény platebních bran, které používáš, např. Comgate, GoPay, ČSOB)
- **Vlastní / subdoménové referraly:** `yourdomain.com`, `app.yourdomain.com`, `auth.yourdomain.com`
- **Vývojový/interní provoz:** `localhost`, `127.0.0.1`, testovací účty

Je to oprava s **nejvyšší důvěryhodností na vynaložené úsilí** v celém postupu — žádný deploy, okamžité zpřesnění. Udělej ji jako první.

### Propojení napříč subdoménami

Marketingový web → aplikace na subdoméně musí sdílet **jeden analytický projekt** a **cookie napříč subdoménami** (výchozí `cross_subdomain_cookie` v PostHogu zvládne `yourdomain.com` → `app.yourdomain.com`). Ověř, že cesta přežije předání, jinak bude každá registrace vypadat, jako by začala v aplikaci.

**Dokud propojení neověříš v produkci, počítej s téměř nulovými čísly — nepanikař.** (Produkční poznámka od Tessy Kriesel.) Než se potvrdí, že propojení napříč subdoménami běží, ukazuje first-party atribuce *v podstatě nic* — cesty se při předání přetrhnou a všechno vypadá jako direct. Z ~0 na skutečná čísla se překlopí v týdnu, kdy propojení opravdu vyjde. Tímto obdobím tě provedou dvě věci:

- **Záložní heuristika podle kampaňového okna.** Když registrace nemá propojenou cestu, připiš ji kampani/kanálu, který běžel v době registrace — ale jen tehdy, když ji **datum + landing page + aktivní UTM jednoznačně zúží na jeden zdroj**. Při překrývajících se kampaních, stále běžících reklamách, rozesílkách e-mailů, brandové/direct poptávce nebo sdílené landing page okno příčinu izolovat nedokáže — takové případy označ jako `unknown` / nízká jistota, místo abys falešně připsal zásluhu čemukoli, co zrovna běželo. Úzce použitá je to během stabilizace propojení skutečný signál a je lepší než prázdno; použitá hrubě vyrábí falešnou atribuci.
- **Zpětně doplň jen ty záznamy z doby před propojením, kterým zdroj skutečně chybí.** Mnoho registrací z doby před propojením už má ověřenou nebo self-reported atribuci — **nikdy nepřepisuj zdroj s vyšší jistotou heuristikou.** Doplň jen prázdná místa (kampaňové okno nebo self-reported), označ je tak a historii doplněnou heuristikou drž vizuálně oddělenou od ověřených trendů, abys skok v den spuštění nečetl jako skutečnou změnu.

Konverze přiřazené záložním způsobem označ `basis` s nižší jistotou (viz Krok 5), abys nikdy nezaměnil heuristický odhad s ověřenou cestou.

### Zabezpečení webhooku

- Ověř **podpis** poskytovatele (`SAVVYCAL_WEBHOOK_SECRET` apod.).
- Před sloučením **zvaliduj** propašované ID (řetězec, ≤100 znaků, bez `@`).
- Volání analytiky spouštěj **až po** veškeré obchodně kritické práci, s omezeným timeoutem a tak, aby při selhání **nebylo fatální**. Kontroluj HTTP status a zachytávej timeouty/síťová odmítnutí jako v Kroku 2c. Pokud doručení potřebuje záruku opakování, zařaď analytiku do fronty zvlášť s idempotencí, místo abys shazoval nebo opakoval rezervaci.
- **Loguj ID rezervace, nikdy e-mail.**

## Krok 4 — Reporting

- **Kontrola nastavení:** mnoho nástrojů má výchozí *last-touch* (třeba sekce Marketing Analytics v PostHogu). First-party atribuce chce first-touch — stav reporty výslovně nad `$initial_*`, nebo změň výchozí nastavení.
- **Hlavní poznatek:** konverzní událost rozpadnutá podle `$initial_utm_source` / `$initial_referring_domain` — „odkud přichází každá registrace/rezervace“.
- **Kanál → tržby:** konverzní událost podle kanálu, spojená s vlastnostmi osoby o tržbách/MRR. Pozor: některé nástroje počítají vlastnosti tržeb *při ingestu* (person-on-events), takže historické události mohou ukazovat 0 — pro aktuální MRR použij tabulku osob, nebo rozděl podle tarifu.
- **Sleduj vlastní pokrytí:** míra `journey_linked: false` ti řekne, kolik konverzí propojení obešlo. Po spuštění ji hlídej.
- **Ukládej celou cestu kontaktů, nejen `$initial_*`.** (Vylepšení od Tessy Kriesel.) Samotný first-touch ti umožní rozpadnout konverze podle *prvního* kanálu — ale nerozjede modely s více kontakty z interpretační větve (SKILL.md §2: position-based, lineární, time-decay). Pokud u každé osoby ukládáš i **seřazenou posloupnost kontaktů** (kanál + časové razítko pro každý, např. dotazem nad tabulkou událostí nebo polem `touch_path` u osoby), stavební větev *zásobuje* interpretační: stejnou cestu teď můžeš nad vlastními daty vyhodnotit šesti způsoby, místo abys o modelech jen četl. Tady si Pilíř A a Pilíř B podávají ruce — first-touch zachyť, abys mohl spustit, celou cestu zachyť, abys mohl modelovat.

## Krok 5 — Poslední míle: dostaň atribuci do CRM

(Celý tento krok je produkční vylepšení od Tessy Kriesel — právě to udělalo z first-party atribuce místo dashboardu provozní signál.)

Rozpad podle kanálů v analytickém nástroji je *report*. Obchod a lifecycle marketing ve skutečnosti jednají podle **atribuce zapsané do záznamu v CRM**, pro každý účet. Synchronizuj ji ven:

- **Pole `source` plus `source_confidence` a `source_basis`.** Nezapisuj holý kanál — zapiš kanál *a to, jak ho víš*. `basis` je **typ důkazu**: `journey_linked` (ověřené propojení), `self_reported` (dotazník) nebo `campaign_window` (záložní heuristika výše). `confidence` se počítá z **kvality důkazu, ne jen z basis** — kontakt journey_linked s čistými UTM má vysokou jistotu, tentýž kontakt se špinavými/chybějícími UTM nižší, a *konkrétní* self-reported odpověď může mít vysokou jistotu, zatímco vágní nízkou. Obchod zachází se zdrojem s vysokou jistotou úplně jinak než s odhadem s nízkou jistotou — dej jim obě pole, jinak nebudou věřit ničemu.
- **Rozlišení Placené vs. Organické podle média.** V praxi nejpoužívanější řez: kontakt označ jako **`paid`** jen podle výslovně placených médií (`cpc`, `ppc`, `paid-social`, `display`, `paid`) a zbytek zařaď do malé, konfigurovatelné taxonomie místo hrubého „organic“ — `owned` (e-mail, push, SMS — ovšem sponzorovaný newsletter je *placený*), `earned` (organické vyhledávání/sociální sítě, referral — ale referral od partnera/affiliate má blíž k placenému), `direct` (bez média — neznámé, ne organické), `unknown`. Rychlá provozní otázka, kterou obchodník nebo nurturing potřebuje, je ve skutečnosti **placené vs. neplacené** (stál nás tento účet akviziční peníze?) — tuhle hranici nastav správně a jemnější kategorie nech konfigurovatelné. V ČR přiřaď ke `paid` i média Skliku a srovnávačů (Heureka, Zboží.cz), pokud je v UTM značíš.
- **Agreguj na účet, ne jen na kontakt** (B2B) — viz poznámka o agregaci na účet níže a v `by-business-type.md`.
- **Předej záznam revops.** Jakmile source/confidence/basis + placené/organické žijí na účtu, jak je pipeline a lifecycle *použijí* (směrování, lead scoring, větvení nurturingu, reporting atribuce tržeb), je práce skillu **revops**. Úkolem tohoto postupu je dostat do záznamu důvěryhodný, označený zdroj.

**Agregace na účet (B2B).** Jedna organizace je několik lidí, kteří se registrují se smíšenými pracovními *i* osobními e-maily, takže atribuce na úrovni osoby rozptýlí příběh napříč záznamy. Zdroj každé osoby agreguj na **účet** a atribuuj na úrovni účtu — tam musí signál dopadnout, aby byl užitečný obchodníkovi, který pracuje s celým nákupním týmem. Páruj podle domény e-mailu, **ale vyřaď freemailové domény** (`gmail.com`, `yahoo.com`, `outlook.com`, … a v ČR také `seznam.cz`, `email.cz`, `centrum.cz`, `volny.cz`) — ty firmu neidentifikují, takže shoda domén by sloučila nesouvisející lidi do jednoho falešného účtu. U registrací s osobním e-mailem se vrať k obohacení dat, vazbě kontakt→účet v CRM nebo ručnímu párování.

## Kontrolní seznam ověření

- Klikni na rezervační CTA → URL obsahuje `metadata[<id_param>]=<anon-uuid>`.
- V konzoli: `posthog.identify('test@x.com')` → klikni znovu → parametr se **NESMÍ** objevit (pojistka funguje). Poté `posthog.reset()`.
- Ručně odešli payload webhooku na `/batch/` → očekávej `{"status":"Ok"}`, osoba se zobrazí sloučená.
- Po nasazení: první log skutečného webhooku ukazuje `journey_linked: true`.
- Ověř, že first-touch přežije přechod mezi subdoménami: začni na marketingovém webu, zaregistruj se v aplikaci, zkontroluj, že osoba nese původní `$initial_utm_source`.

## Přizpůsobení jiným stackům

| Část | PostHog (zpracovaný příklad) | Obecně odpovídá |
|---|---|---|
| Anonymní ID | `distinct_id` / `$device_id` | Segment `anonymousId`, Amplitude `deviceId`, GA4 client_id |
| Volání sloučení | `$identify` + `$anon_distinct_id` | Segment `identify` (známé `userId`, stejné `anonymousId`) + případně `alias`; Amplitude `setUserId` v session, která stále drží anonymní `deviceId` (propojení je deviceId↔userId — Identify API v Amplitude jen nastavuje *vlastnosti* uživatele, neslučuje); GA4 `user_id` na stejném `client_id` |
| Ingestion | `/batch/` | Segment HTTP API, Amplitude HTTP v2, GA4 Measurement Protocol |
| Passthrough třetí strany | SavvyCal `metadata[...]` | **Calendly:** jen standardní UTM (`utm_source`/`medium`/`campaign`/`content`/`term`) plus `salesforce_uuid` — anonymní ID namapuj do podporovaného UTM (např. `utm_term`), ne do volného parametru `metadata[]`. Cal.com metadata; Stripe `client_reference_id`/metadata |
| First-touch vlastnosti | `$initial_*` | First-touch v Segmentu/Amplitude, dimenze first_user_* v GA4 |

Tvar se nikdy nemění: **vezmi anonymní ID → přenes ho přes hranici → na druhé straně slouč → rozpadni konverzi podle first-touch.**
