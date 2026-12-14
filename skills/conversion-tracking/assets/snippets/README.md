# Detekční snippety

Každý soubor v této složce detekuje konverzní moment pro jeden konkrétní nástroj a pushne dataLayer událost. Jsou to stejné otestované listenery, které jsou součástí GTM receptů v `../gtm-recipes/detect/`, dodané jako čistý JavaScript pro weby, které nepoužívají Google Tag Manager.

**Předání snippetu někomu (včetně agentů).** Přečti soubor a předej jeho obsah doslovně, včetně hlavičky. Blok `/*! ... */` nahoře jmenuje událost, kterou snippet pushuje, a na ní stojí všechno další. Nikdy snippet nepřepisuj zpaměti.

## Jak jeden nainstalovat

Vyber JEDNU z těchto možností, nikdy obě:

1. **Bez GTM** – vlož snippet do tagu `<script>` v `<head>` svého webu přes nastavení vlastního kódu své webové platformy.
2. **S GTM** – tuto složku úplně přeskoč a místo toho naimportuj odpovídající recept z `../gtm-recipes/detect/`. Stejný kód, instalace na 2 kliknutí.

Snippet konverzi jen detekuje a oznámí. Aby se někde skutečně zaznamenala, musí na dataLayer událost, kterou pushuje, něco naslouchat. Buď tag v GTM (viz `../gtm-recipes/send/`), natvrdo vložené volání `gtag()` napojené na událost, nebo server-side tracker.

V EU/ČR: samotné snippety nenastavují žádné cookies, ale tagy, které na jejich události naslouchají (pixely, konverzní tagy), se smí spouštět až po souhlasu návštěvníka.

## Kanonické názvy událostí

Na těchto názvech všechno stojí. Auditní cesty v SKILL.md kontrolují přesně tyto řetězce a GTM recepty se spouštějí přesně na tyto řetězce. Pokud událost přejmenuješ, nic navazujícího se nespustí.

| Nástroj | Snippet | Moment | dataLayer událost |
|---|---|---|---|
| Acuity Scheduling | `acuity-scheduling.js` na webu, plus `acuity-scheduling-field.html` v Acuity | Rezervace schůzky | `acuity_appointment_scheduled` |
| Cal.com | `cal-com.js` | Rezervace schůzky | `calcom_booking_successful` |
| Calendly | `calendly.js` | Rezervace schůzky | `calendly_event_scheduled` |
| Contact Form 7 | `contact-form-7.js` | Odeslání formuláře | `contact_form_7_submitted` |
| Divi Forms | `divi-forms.js` | Odeslání formuláře | `divi_form_submitted` |
| Elementor Forms | `elementor-forms.js` | Odeslání formuláře | `elementor_form_submitted` |
| Fluent Forms | `fluent-forms.js` | Odeslání formuláře | `fluent_forms_submitted` |
| Formidable Forms | `formidable-forms.js` | Odeslání formuláře | `formidable_forms_submitted` |
| Forminator | `forminator.js` | Odeslání formuláře | `forminator_form_submitted` |
| Framer Forms | `framer-forms.js` | Odeslání formuláře | `framer_form_submitted` |
| Gravity Forms | `gravity-forms.js` | Odeslání formuláře | `gravity_form_submitted` |
| HubSpot Forms | `hubspot-forms.js` | Odeslání formuláře | `hubspot_form_submitted` |
| Jotform | `jotform.js` | Odeslání formuláře | `jotform_form_submitted` |
| Ninja Forms | `ninja-forms.js` | Odeslání formuláře | `ninja_forms_submitted` |
| Squarespace Forms | `squarespace-forms.js` | Odeslání formuláře | `squarespace_form_submitted` |
| Tally | `tally.js` | Odeslání formuláře | `tally_form_submitted` |
| Typeform | `typeform.js` | Odeslání formuláře | `typeform_form_submitted` |
| Webflow Forms | `webflow-forms.js` | Odeslání formuláře | `webflow_form_submitted` |
| Wix Forms | `wix-forms.js` | Odeslání formuláře | `wix_form_submitted` |
| Wix Bookings | `wix-scheduling.js` | Provedená rezervace | `wix_appointment_scheduled` |
| WPForms | `wpforms.js` | Odeslání formuláře | `wpforms_form_submitted` |
| WS Form | `ws-form.js` | Odeslání formuláře | `ws_form_submitted` |

Čtyři univerzální vzory pokrývají momenty, které nepatří žádnému formulářovému nástroji:

| Vzor | Snippet | Moment | dataLayer událost |
|---|---|---|---|
| Klik na telefon | `phone-click.js` | Záměr zavolat | `phone_click` |
| Stažení souboru | `file-download.js` | Stažení souboru | `file_download` |
| Děkovací stránka | `thank-you-page.js` | Potvrzovací stránka | `thank_you_page_view` |
| Obecný AJAXový formulář | `generic-ajax-form.js` | Odeslání formuláře | `form_submitted` |

Strojově čitelná verze této tabulky je `../gtm-recipes/event-map.json`.

## Jak spolehlivý je každý snippet

Ne každý snippet se spouští na potvrzený úspěch. Některé nástroje žádný signál úspěchu nevystavují, takže se snippet aktivuje na odeslání nebo klik a úspěch buď odvodí z toho, co stránka udělá dál, nebo započítá pokus. Tři úrovně:

- **Nativní událost úspěchu** – úspěšné odeslání oznamuje sám nástroj (JS událost, callback nebo postMessage). Selhání validace a odmítnutí na straně serveru ji nikdy nespustí.
- **Odvozeno z DOM po odeslání** – snippet se aktivuje na odeslání nebo klik a pak se spustí, jen když se objeví UI úspěchu nástroje (nebo se načte potvrzovací stránka) bez viditelné chyby. Silné, ale rozbije se, pokud nástroj změní svůj markup.
- **Nejlepší snaha podle odeslání/kliku** – snippet se spustí na samotné odeslání nebo klik. Odmítnutí na straně serveru, blokace spamu a selhání CAPTCHA se pořád počítají. Když záleží na přesnosti, zkombinuj to s přesměrováním na děkovací stránku plus `thank-you-page.js`.

| Snippet | Typ signálu | Přesný signál |
|---|---|---|
| `acuity-scheduling.js` | Nativní událost úspěchu | zpráva z `acuity-scheduling-field.html`, který Acuity spouští po každé rezervaci ve svém sandboxovém rámci Custom Conversion Tracking na `conversion-tracking-sandbox.acuityinnovation.com` a který posílá `%id%`, `%type%`, `%appointmentType%` a `%price%` na vlastní adresu webu; přijímá se jen z HTTPS rámce `acuityinnovation.com` uvnitř stránky, nesoucí vlastní název `source` a verzi snippetu z pole; jednou na ID schůzky. Přeplánování se nikdy nepočítají. Spouštějí se i nákupy balíčků a dárkových poukazů, takže filtruj na `acuity_type` rovno `appointment` |
| `cal-com.js` | Nativní událost úspěchu | postMessage `bookingSuccessfulV2` s `originator` `CAL`, přijímaná jen z iframu Cal.com na stránce a jen z originu, kterým začíná jeho adresa (`https://app.cal.com` pro inline, popup a plovoucí tlačítko od Cal.com, `https://cal.com` pro rezervační stránku v obyčejném iframu); jednou na UID rezervace. Přeplánování a zastaralá `bookingSuccessful`, která nese jméno a e-mail účastníka, se nikdy nepočítají. Rezervace, kterou musí potvrdit hostitel, se spustí hned s `booking_status` `PENDING`. Self-hosted Cal.com pokrytý není |
| `calendly.js` | Nativní událost úspěchu | postMessage `calendly.event_scheduled` s originem `https://calendly.com`, přijímaná jen z připojeného `iframe[src^="https://calendly.com/"]` a jen když URI `scheduled_events` u události a pozvaného jmenují stejnou událost; jednou na dvojici událost–pozvaný |
| `contact-form-7.js` | Nativní událost úspěchu | DOM událost `wpcf7mailsent` na formuláři CF7 s číselným ID formuláře; překrývající se požadavky z jednoho pokusu (opakované `wpcf7beforesubmit`, zatímco je formulář stále ve stavu `submitting`) se počítají jednou |
| `divi-forms.js` | Odvozeno z DOM po odeslání | `.et_pb_contact_form_container` ukáže `.et-pb-contact-message.et_pb_success_message` poté, co odpověď Divi odstranila `form.et_pb_contact_form`, bez `.et_pb_contact_error_meesage` (pravopis Divi) nebo `.et_contact_error`; jednou na uzel zprávy |
| `elementor-forms.js` | Nativní událost úspěchu | jQuery `submit_success` na `document` z `form.elementor-form`, který má ID, název jiný než `New Form`, nebo `data-id` widgetu; každá událost se počítá jednou |
| `fluent-forms.js` | Nativní událost úspěchu | jQuery `fluentform_submission_success` nesoucí formulář Fluent a objekt `response`; jednou na objekt odpovědi a formulář, protože Fluent posílá jeden úspěch třemi událostmi |
| `formidable-forms.js` | Nativní událost úspěchu (AJAX); odvozeno z DOM po odeslání (ne-AJAX) | jQuery `frmFormComplete` / `frmBeforeFormRedirect`, jednou na objekt odpovědi; ne-AJAX: odeslání zanechá při odchodu ze stránky značku v sessionStorage, pak do 60 s další stránka ukáže `.frm_message` v `#frm_form_<id>_container`, nebo změnu cesty na stejném webu se zmizelým formulářem, bez značek `.frm_error` / `.frm_blank_field` |
| `forminator.js` | Nativní událost úspěchu (AJAX); odvozeno z DOM po odeslání (ne-AJAX) | jQuery `forminator:form:submit:success` z `form.forminator-custom-form`, každá událost se počítá jednou; ne-AJAX: viditelná `.forminator-response-message.forminator-success` uvnitř formuláře bez `forminator_ajax` na vrácené stránce, jednou na formulář |
| `framer-forms.js` | Odvozeno z DOM po odeslání | vlastní formulářový požadavek Frameru: každá OK odpověď na `fetch` POST na `api.framer.com/forms/v1/forms/<id>/submit` se spustí jednou (snippet obaluje `window.fetch`, takže se musí načíst před odesláním); `submit` ve fázi capture, nebo Enter v platném formuláři Frameru, během předchozích 60 s jen dodává `form_name`, který zůstane prázdný, když čeká víc formulářů |
| `gravity-forms.js` | Nativní událost úspěchu; odvozeno z DOM po odeslání (buildy bez `gform.utils`) | výsledek `gform/ajax/post_ajax_submission` s `success`, `is_valid`, `submission_type` `submit`, `is_spam` false a kladným `entry_id`, jednou na formulář a ID záznamu (snippet přepíná ne-AJAX odeslání a odeslání z iframu na AJAX Gravity); starší buildy: odeslání nebo klik na `gform_submit_button_`, pak jQuery `gform_confirmation_loaded`, postback AJAXového iframu nebo viditelné `gform_confirmation_message_<id>`, nebo po znovunačtení potvrzení toho formuláře do 60 s bez validačních chyb; jednou na pokus |
| `hubspot-forms.js` | Nativní událost úspěchu | u formulářů z aktuálního editoru DOM událost HubSpotu `hs-form-event:on-submission:success`, počítaná jen tehdy, když `HubSpotFormsV4.getFormFromEvent` vrátí formulář a instanci, které událost jmenuje, jednou na ID konverze HubSpotu; u formulářů ze staršího editoru (v2.js `hbspt.forms.create`) zpráva `hsFormCallback` s `onFormSubmitted` poslaná z vlastního okna stránky, nikdy `onFormSubmit`, která se spouští i u odeslání, která pak selžou. Pushuje jen `form_id`. Starší formuláře v cross-origin iframu se nepočítají. Odeslání, která bot filtr HubSpotu zařadí do Spamu, pořád spouštějí událost úspěchu HubSpotu, takže se počítají |
| `jotform.js` | Nativní událost úspěchu | postMessage `{action: 'submission-completed', formID}` z `https://form.jotform.com` nebo `https://submit.jotform.com`, přijímaná jen z iframu na stránce, jehož adresa `form.jotform.com/<id>` odpovídá ID formuláře; jednou na iframe do znovunačtení stránky. Pokrývá iframe a skriptové embedy, ne embed s plným zdrojovým kódem |
| `ninja-forms.js` | Nativní událost úspěchu | Radio kanál `forms`, `submit:response` s prázdným `errors`, bez `halt`, s `form_id` odpovídajícím callbacku a uloženým ID záznamu (`actions.save.sub_id`, takže formulář potřebuje akci Record Submission); jednou na ID záznamu, bez záložního řešení přes DOM |
| `squarespace-forms.js` | Odvozeno z DOM po odeslání | odeslání bloku Form ve Squarespace 7.1 (`form.react-form-contents`), pak první z: značka úspěchu, která se při zahájení pokusu neukazovala (`react-form-contents--submitted`, zpráva `.form-submission-text` nebo třída `success` tlačítka), nebo odpověď 2xx na vlastní požadavek Squarespace `/api/form/SaveFormSubmission`, přečtená z resource timing (Chromium a Firefox vystavují jeho stav, Safari ne) a připsaná jen tehdy, když kolem něj nebyl odeslán žádný jiný formulář, nebo kterékoli z toho, když formulář s přesměrováním opouští stránku; nikdy při 400 nebo 401, vyplněném antispamovém poli nebo uložení, které nelze přiřadit k jednomu formuláři; jednou na formulář a zobrazení stránky. Formuláře v lightboxu, formuláře 7.0 a obchodní a členské formuláře pokryté nejsou |
| `tally.js` | Nativní událost úspěchu | postMessage `Tally.FormSubmitted` z `https://tally.so`, přijímaná jen z načteného iframu `tally.so/embed`, `/r` nebo `/popup` pro stejné ID formuláře, s `id` odeslání a polem `fields`; jednou na formulář a ID odeslání |
| `typeform.js` | Nativní událost úspěchu | postMessage `form-submit` z https originu `typeform.com` nesoucí `formId` a `responseId`, přijímaná jen z iframu Typeformu na stránce, jehož adresa `/to/<formId>` odpovídá; jednou na formulář a ID odpovědi |
| `webflow-forms.js` | Odvozeno z DOM po odeslání | odeslání formuláře v `.w-form`, pak do 30 s se zviditelní `.w-form-done`, nebo vlastní stav formuláře Webflow ukáže přesměrování s `success === true` (kontrolováno při jQuery `ajaxComplete`); nově zobrazené `.w-form-fail` nebo vypršení časového limitu zruší a opětovné odeslání nahradí čekající sledování |
| `wix-forms.js` | Odvozeno z DOM po odeslání | klik na `[data-hook="submit-button"]` aktuálního formuláře Wix, pak do 60 s se uvnitř toho formuláře přidá vlastní děkovací zpráva Wixu (`[data-hook="submit-form-success-message"]`); druhý klik obnoví stejné sledování. Starší kontaktní formuláře Wixu a formuláře nastavené na přesměrování po odeslání pokryté nejsou |
| `wix-scheduling.js` | Nativní událost úspěchu | `Purchase` z proudu analytiky webu Wix (`window.wixDevelopersAnalytics.register`) na stránce Thank You, počítaný jen tehdy, když `catalogReference.appId` některé položky je Wix Bookings (`13d21c63-b5ec-5912-8397-c3a5ddb27a97`), takže objednávky Wix Stores na stejné stránce se nepočítají; jednou na ID objednávky, pushnuto jako `booking_id`. Wix událost pozdnímu listeneru nepřehraje, takže snippet načítej na každé stránce. Wix ji posílá několik sekund po načtení stránky Thank You (při testech 3 až 13,5 sekundy), takže návštěvník, který odejde dřív, se nezapočítá |
| `wpforms.js` | Nativní událost úspěchu (AJAX); odvozeno z DOM po odeslání (ne-AJAX) | jQuery `wpformsAjaxSubmitSuccess` následované novým uzlem `#wpforms-confirmation-<id>` (jednou na uzel), nebo `wpformsAjaxSubmitBeforeRedirect`; ne-AJAX: odchod ze stránky do 10 s od odeslání bez klientských validačních chyb uloží značku do sessionStorage, pak do 120 s další stránka ukáže `#wpforms-confirmation-<id>` nebo jinou cestu, bez značek `.wpforms-error` / `[aria-invalid]` |
| `ws-form.js` | Nativní událost úspěchu | jQuery `wsf-submit-success` na `form.wsf-form` s číselným ID formuláře; opakování pro stejný formulář a instanci do 2 s se počítají jednou |
| `phone-click.js` | Nejlepší snaha podle odeslání/kliku | klik na `a[href^="tel:"]` (záměr zavolat, ne uskutečněný hovor) |
| `file-download.js` | Nejlepší snaha podle odeslání/kliku | klik na odkaz s příponou stahovatelného souboru |
| `thank-you-page.js` | Odvozeno z DOM po odeslání | cesta stránky začíná nakonfigurovanou potvrzovací cestou; obnovení nebo návrat tlačítky zpět/vpřed se znovu nepočítá, pokud není `COUNT_EVERY_VIEW` nastaveno na true |
| `generic-ajax-form.js` | Odvozeno z DOM po odeslání | do 7 s od odeslání se objeví zpráva o úspěchu bez viditelné validační chyby |

**Poznámka k Acuity.** Acuity Scheduling potřebuje oba své soubory, protože polovina kódu jde dovnitř Acuity. Acuity stránce o rezervaci nic neřekne. Nabízí pole Custom Conversion Tracking a po každé rezervaci spustí cokoli, co je do něj vložené, uvnitř sandboxového rámce na `conversion-tracking-sandbox.acuityinnovation.com`.

1. Vlož `acuity-scheduling-field.html` do toho pole v Acuity (Integrations, pak Custom Conversion Tracking) a do `SITES` zadej adresu svého webu, jinak se nic nezapočítá. Acuity v poli uchová zhruba 2 KB a tento soubor má zhruba 1,3 KB.
2. Nainstaluj `acuity-scheduling.js` na web, nebo naimportuj jeho GTM recept.

Snippet z pole posílá `%id%`, `%type%`, `%appointmentType%` a `%price%` na vlastní adresu webu a nikdy nečte jméno, e-mail ani telefon návštěvníka. Listener přijímá jen HTTPS rámce `acuityinnovation.com` uvnitř stránky, jednou na ID schůzky. Přeplánování se nikdy nepočítají. Spouštějí se i nákupy balíčků a dárkových poukazů, takže do spouštěče přidej `acuity_type` rovno `appointment`, abys počítal jen rezervace. `appointment_type` je vlastní název služby, který používá firma, takže pokud jmenuje zdravotní službu, nepřeposílej ho reklamním platformám (zdravotní údaje jsou podle GDPR zvláštní kategorie). Živou kontrolou prošel 15. 10. 2026 se dvěma skutečnými rezervacemi provedenými ručně, protože rezervační formulář Acuity má reCAPTCHA, a odmítnutý e-mail nezapočítal nic.

**Poznámka k Jotformu.** Pro každý formulář použij jednu metodu, buď přesměrování na děkovací stránku s `thank-you-page.js`, nebo tento snippet, nikdy obojí. Tento snippet pokrývá iframe a skriptové embedy Jotformu, kde Jotform posílá stránce zprávu o dokončení, a prošel živými kontrolami na obou, včetně odeslání, které validace Jotformu odmítla. Nepokrývá embed s plným zdrojovým kódem, který žádnou takovou zprávu neposílá, takže tam použij přesměrování. Platební, vícestránkové formuláře, formuláře s uložením a pokračováním a formuláře s captchou nejsou otestované, takže i u nich upřednostni přesměrování.

**Poznámka k osobním údajům u `phone-click.js`.** Pushuje do dataLayer kliknuté číslo (`phone_number`) a text odkazu (`link_text`) a kterýkoli tag je může přeposlat dál. U vlastních zveřejněných čísel firmy je to v pořádku. Pokud stránka ukazuje čísla specifická pro návštěvníka (stránka účtu, číslo „vašeho obchodníka“ vytažené z CRM), před instalací tato dvě pole z push odstraň.

## Ověření, že snippet funguje

Otevři konzoli prohlížeče na stránce s formulářem, odešli testovací záznam a spusť `window.dataLayer.filter(e => e.event === 'THE_EVENT_NAME')` s dosazenou událostí, kterou tento snippet pushuje (uvedena výše). Nefiltruj podle `includes('submit')`: potichu to mine každý moment, který není formulářem, včetně rezervací, kliků na telefon, stažení a děkovacích stránek. Událost nástroje by se měla objevit přesně jednou na odeslání. Dvě instalace stejného snippetu (například vložený v head A ZÁROVEŇ naimportovaný do GTM) sdílejí jednu pojistku, takže se nespustí dvakrát. Dvojitý záznam má několik možných příčin, třeba dva detektory pod různými názvy, nástroj posílající stejnou zprávu o úspěchu dvakrát, nebo samostatný listener pro stejný formulář. Pokud naslouchají dva detektory, jeden odstraň.

Stejné detektory se pod jinými názvy dodávají také v sadě nástrojů ConversionKit, ze které tento skill vychází. Instaluj je jen z jednoho zdroje, jinak web, který provozuje oboje, může konverze započítat dvakrát.

---

*Detekční snippety a GTM recepty v tomto skillu jsou převzaty z open-source [sady nástrojů ConversionKit conversion-tracking](https://github.com/ConversionKit/conversion-tracking) (MIT), kterou udržuje tým stojící za Converly ◆, Verified Partnerem tohoto repozitáře. Tento tým je sem přispěl pod stejnou licencí MIT, s neutrálním pojmenováním.*
