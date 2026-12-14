# GTM recepty

Importovatelné kontejnery Google Tag Manageru, které pro každý nástroj a cíl vytvoří jeden soubor připravený k importu, bez ručního stavění tagů (26 detektorů × 6 cílů).

## 2 vrstvy

**`detect/` (26 receptů, připravené k importu tak, jak jsou).** Každý obsahuje listener tag, který detekuje konverzní moment jednoho nástroje (odeslaný formulář, rezervovaná schůzka) a pushne kanonickou dataLayer událost, plus spouštěč vlastní události na tuto událost a dataLayer proměnné pro ID formuláře nebo rezervace. Názvy událostí jsou uvedené v `../snippets/README.md` a v `event-map.json`.

**`send/` (6 šablon, před importem je potřeba doplnit hodnoty).** Každá obsahuje tag, který konverzi skutečně zaznamená, napojený na zástupný spouštěč:

- `send/google-ads.json` – konverzní tag Google Ads plus tag Conversion Linker. Tokeny k nahrazení: `__GOOGLE_ADS_CONVERSION_ID__` (jen číslice, bez prefixu AW-), `__GOOGLE_ADS_CONVERSION_LABEL__`, `__DETECTION_EVENT__`, `__RECIPE_LABEL__`. Neposílá žádnou hodnotu konverze ani měnu, takže Google Ads použije výchozí hodnotu konverzní akce. Pro value-based bidding (Maximalizace hodnoty konverze, tROAS) otevři po importu tag a vyplň **Conversion Value** a **Currency Code** (pevnou hodnotu jako `150` a `USD`, u českých účtů třeba `3000` a `CZK`, nebo dataLayer proměnnou), nebo před importem přidej do seznamu `parameter` tagu `{ "type": "TEMPLATE", "key": "conversionValue", "value": "150" }` a `{ "type": "TEMPLATE", "key": "currencyCode", "value": "USD" }`.
- `send/ga4.json` – tag události GA4. Tokeny k nahrazení: `__GA4_MEASUREMENT_ID__`, `__GA4_EVENT_NAME__` (použij `generate_lead`, pokud uživatel nemá vlastní schéma pojmenování), `__DETECTION_EVENT__`, `__RECIPE_LABEL__`. Předpokládá, že na webu už běží tag GA4. Tato šablona posílá jen konverzní událost, takže nemůže dvojitě započítat zobrazení stránek.

## Sestavení kombinovaného receptu (preferovaná cesta)

`../../scripts/build_recipe.py` sloučí detekční recept a šablonu pro odeslání do JEDNOHO importovatelného souboru s doplněnými ID uživatele:

```bash
python3 ../../scripts/build_recipe.py --tool gravity-forms --send google-ads \
    --conversion-id 123456789 --conversion-label AbCdEfGhIj -o import-me.json
```

Pokud jsi AI agent, který používá tento repozitář: nejdřív sesbírej ID uživatele (referenční soubory k nastavení v `../../references/` přesně ukazují, kde v UI každé platformy které ID najít), spusť skript a předej uživateli jediný výstupní soubor s těmito instrukcemi k importu. V Google Tag Manageru jdi do Admin, pak Import Container, vyber soubor, zvol svůj stávající pracovní prostor a zvol MERGE (sloučit). Pak Preview pro test a Publish.

Nemáš k dispozici Python? Slouč to ručně: naimportuj detekční recept tak, jak je, pak otevři šablonu pro odeslání, nahraď každý `__TOKEN__`, nastav hodnotu `arg1` jejího spouštěče na název události nástroje a naimportuj ji do stejného pracovního prostoru přes MERGE.

## Po importu

1. **Preview** v GTM, odešli testovací záznam a ověř, že se spustí vlastní událost a s ní konverzní tag.
2. **Publikuj** pracovní prostor. Tagy v nepublikovaném pracovním prostoru nic nezaznamenají.
3. Pokud kontejner už tag Conversion Linker měl, smaž duplikát, který přidal recept.
4. Stejné detektory se pod jinými názvy dodávají také v sadě nástrojů ConversionKit, ze které tento skill vychází. Instaluj je jen z jednoho zdroje, jinak web, který provozuje oboje, může konverze započítat dvakrát.

## Souhlas a soukromí

Každý tag v `send/` má v GTM nastavené **Additional consent checks** na „Require additional consent for tag to fire“ (`consentStatus: NEEDED` v JSON):

| Tag | Požadované typy souhlasu |
|---|---|
| Google Ads Conversion | `ad_storage` |
| Conversion Linker | `ad_storage` |
| GA4 Event | `analytics_storage` |
| Základní a konverzní tagy Meta, TikTok, LinkedIn, Microsoft | `ad_storage` |

Konverzní tag Google Ads nevyžaduje `ad_user_data` ani `ad_personalization`, protože měření konverze není personalizace reklam, návštěvník, který přijme reklamní cookies, ale odmítne personalizované reklamy, by se měl pořád započítat, a tag Googlu pro tyto dva typy uplatňuje vlastní kontroly.

Samotné detekční listenery zůstávají `NOT_SET`: jen pushují dataLayer událost a nenastavují žádné cookies.

**Co se stane s nastavením souhlasu a bez něj.** Tyto kontroly čtou stav souhlasu, který nastavuje platforma pro správu souhlasu (CMP) přes Google Consent Mode, obvykle z tagu na spouštěči Consent Initialization. API souhlasu od Googlu bere typ souhlasu, který nikdo nenastavil, jako udělený, a aktuální gtm.js se chová stejně (ověřeno v říjnu 2026). Na webu bez nastavení souhlasu se tedy tyto tagy spustí, a tam, kde lišta nastaví výchozí stav na zamítnuto, se podrží, dokud návštěvník nesouhlasí. Podržený tag nepřehraje konverzi, ke které došlo před souhlasem.

V EU/ČR web bez nastavení souhlasu neodpovídá pravidlům pro cookies (zákon č. 127/2005 Sb., GDPR), takže skutečnost, že se tagy bez CMP spustí, není důvod CMP vynechat. Nasaď CMP s výchozím stavem zamítnuto dřív, než recepty publikuješ.

Základní pixely se spouštějí na All Pages. Když návštěvník udělí souhlas až po načtení stránky, základní pixel se sám znovu nepokusí. Přidej k základním tagům druhý spouštěč na dataLayer událost aktualizace souhlasu tvé CMP (například `cookie_consent_update`), aby se načetly, jakmile souhlas dorazí.

**Jak to změnit:** v GTM otevři tag, pak Advanced Settings, pak Consent Settings a zvol „No additional consent required“ nebo uprav uvedené typy. Pokud to chceš změnit před importem, uprav `consentSettings` tagu v JSON: `{"consentStatus": "NOT_NEEDED"}`, nebo `NEEDED` se seznamem `consentType` položek `{"type": "TEMPLATE", "value": "<consent type>"}`. Vlastní tagy Googlu (Google Ads, Conversion Linker, GA4) mají také vestavěné kontroly souhlasu, takže web, který provozuje Consent Mode v pokročilém režimu (pingy bez cookies před souhlasem), může tyto tři přepnout na „No additional consent required“ a nechat je obsloužit Consent Mode.

## Co recepty v prohlížeči nedokážou

Tyto recepty spouštějí konverze z prohlížeče návštěvníka. Blokátory reklam (nezanedbatelná část uživatelů), limity cookies v Safari a odmítnutí souhlasu potichu zahodí část skutečných konverzí a nástroje vložené v iframu i odesílání do více platforem mají strukturální limity. Poctivé srovnání měření v prohlížeči se server-side možnostmi najdeš v `../../references/server-side.md`.

---

*Detekční snippety a GTM recepty v tomto skillu jsou převzaty z open-source [sady nástrojů ConversionKit conversion-tracking](https://github.com/ConversionKit/conversion-tracking) (MIT), kterou udržuje tým stojící za Converly ◆, Verified Partnerem tohoto repozitáře. Tento tým je sem přispěl pod stejnou licencí MIT, s neutrálním pojmenováním.*
