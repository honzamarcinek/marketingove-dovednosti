# Listing kit

Většina katalogů, recenzních webů, registrů a awesome listů chce stejných 20–25 faktů s různými limity délky. Vyplň tento kit jednou před prvním zápisem a pak z něj kopíruj. Udržíš tak fakta konzistentní napříč zápisy (všude stejný název, URL, ceník a kategorie), což pomáhá moderátorům i AI přiřadit zápisy k jednomu produktu.

Kit obsahuje fakta a základní verzi textů v každé délce. Pravidlo 3 stále platí: před každým tierem uprav úvodní větu a důraz pomocí `positioning-variations.md`. Fakta drž stejná; měň podání.

Ulož ho jako `listing-kit.json` (nebo `.md`) do repozitáře nebo sdílené složky, aby pozdější zápisy, relaunche i kolegové používali stejný zdroj.

---

## Posbírej, než se zeptáš

Vyplň co nejvíc z toho, co už existuje, a uživatele se ptej jen na to, co chybí:

- `package.json`, `README.md` a případné manifesty pluginů nebo registrů v repozitáři
- `<title>` homepage, meta description a Open Graph tagy
- Stránky s ceníkem, ochranou osobních údajů, obchodními podmínkami a kontaktem
- Soubory loga, faviconu a screenshotů ve složce public nebo assets v repozitáři
- `.agents/product-marketing.md`, pokud existuje, kvůli publiku, konkurentům a positioningu

Označ vše, co se mezi zdroji neshoduje (dva různé slogany, stará cena na stránce s ceníkem), a před použitím se zeptej, co je aktuální.

U českých katalogů (Firmy.cz, Najisto.cz, Heureka, Zboží.cz) budeš navíc potřebovat české texty, IČO, sídlo nebo provozovnu, otevírací dobu (u lokálních firem) a u e-shopů produktový XML feed. Fakta drž stejná jako v anglickém kitu.

---

## Šablona

```json
{
  "product": {
    "name": "",
    "url": "https://",
    "pricing_url": "",
    "privacy_url": "",
    "terms_url": "",
    "contact_url": "",
    "listing_email": "",
    "launch_date": "",
    "company_name_public": "",
    "github_repo": ""
  },
  "copy": {
    "tagline_40": "",
    "tagline_60": "",
    "summary_100": "",
    "summary_160": "",
    "description_500": "",
    "description_150_words": "",
    "awesome_list_line": "- [Name](https://url) - Plain one-line description.",
    "key_features": [],
    "founder_story": ""
  },
  "taxonomy": {
    "primary_category": "",
    "secondary_categories": [],
    "tags": [],
    "alternatives_to": [],
    "audience": "",
    "platforms": []
  },
  "pricing": {
    "model": "free | freemium | free trial | paid | open source",
    "starting_price": "",
    "free_tier": "",
    "checked_on": ""
  },
  "assets": {
    "logo_svg": "",
    "logo_square_1024": "",
    "logo_square_512": "",
    "favicon": "",
    "og_image_1200x630": "",
    "screenshots_1920x1080": [],
    "screenshots_1280x800": [],
    "demo_video_url": ""
  },
  "agent": {
    "mcp_endpoint": "",
    "mcp_registry_name": "",
    "package": "",
    "install_command": "",
    "llms_txt": ""
  }
}
```

### Poznámky k polím

| Pole | Limit | Poznámky |
|---|---|---|
| `tagline_40` | 40 znaků | Launch weby a widgety odznaků. Řekni, co produkt dělá, ne slogan. |
| `tagline_60` | 60 znaků | Slogany ve stylu Product Huntu a pole názvu. Pojmenuj kategorii, aby seděl záměr hledání. |
| `summary_100` | 100 znaků | Pole krátkého popisu a popis v `server.json` pro oficiální MCP Registry (limit viz `agent-registry-files.md`). |
| `summary_160` | 160 znaků | Pole v délce meta description. Pro koho to je, co jde dovnitř, co vychází ven. |
| `description_500` | ~500 znaků | Pole s minimem nebo maximem kolem 500. Některé formuláře odmítnou text pod svým minimem, tak to před vložením zkontroluj. |
| `description_150_words` | ~150 slov | Dlouhé popisy. Začni od tohoto a pro každý tier ho uprav podle `positioning-variations.md`. |
| `awesome_list_line` | Jeden řádek | Přesně dodrž formát každého seznamu. Žádná hype slova, žádné sledovací parametry. |
| `alternatives_to` | 3–5 názvů | Pro AlternativeTo, SaaSHub a pole „alternativa“. Jen produkty, které by kupující skutečně srovnával. |
| `listing_email` | — | Rolová adresa na doméně produktu (`hello@`, `press@`), ne osobní schránka. Viz hygiena kontaktů v hlavním skillu. |
| `company_name_public` | — | Název značky, ne holding ani osobní s.r.o., pokud katalog nevyžaduje právnickou osobu. |
| `pricing.checked_on` | — | Datum posledního ověření ceníku. Před novou dávkou ho zkontroluj znovu. |

U polí `_40`, `_60`, `_100` a `_160` počítej znaky, ne slova. Limity formulářů jsou tvrdé a useknutý slogan vypadá na živém zápisu nedbale. Čeština bývá delší než angličtina, takže české varianty si spočítej zvlášť.

### Psaní textů

- Prosté, věcné věty. Moderátoři a správci awesome listů odmítají texty, které znějí jako reklama.
- Vynech hype slova („revoluční“, „bezproblémový“, „převratný“, „uvolněte“), vykřičníky a emoji.
- Jmenuj konkrétní vstupy, výstupy, integrace a limity. „Převádí exporty ze Stripe na měsíční report churnu“ porazí „výkonnou analytiku“.
- Uváděj jen tvrzení, která dokážeš doložit. Počet uživatelů, hodnocení ani „č. 1“ do zápisu nedávej, pokud nejsou aktuální a podložené.

### Velikosti podkladů

Před první dávkou je měj vyexportované a hostované na stabilních URL:

| Podklad | Velikost | Kdo ho používá |
|---|---|---|
| Čtvercové logo | 1024×1024 a 512×512 PNG, plus SVG | Většina katalogů; některé potřebují průhledné pozadí |
| Malá ikona | 48–64 px PNG nebo WebP, plus favicon | Karty v katalozích, registry |
| Sociální obrázek | 1200×630 | Náhledy odkazů, některé launch weby |
| Screenshoty | 1920×1080 a 1280×800 | Recenzní weby, launch weby; některé omezují velikost souboru, tak si nech komprimovanou kopii |
| Demo video | 60–90 sekund | Product Hunt, recenzní weby |

---

## Log zápisů

Veď jeden log všech pokusů včetně přeskočení a zamítnutí a před každým katalogem ho zkontroluj, aby nic nebylo odesláno dvakrát. Poslouží CSV v `submission-tracker-template.csv`, nebo veď stejná pole v JSON:

```json
{
  "directory": "AlternativeTo",
  "submit_url": "https://alternativeto.net/manage-item/",
  "tier": 2,
  "status": "submitted | live | rejected | skipped_paid_only | skipped_not_a_fit | needs_human",
  "listing_or_pr_url": "",
  "submitted_on": "2026-11-11",
  "link_check": "unqualified link observed | nofollow | sponsored | ugc | missing | unverified",
  "notes": ""
}
```

`needs_human` použij pro vše, na čem se agent zastavil: CAPTCHA, přihlášení, platba, právní smlouva nebo nejasná kategorie.

---

Přístup s jedním kitem a pravidla pro zápisy agentem v hlavním skillu inspiroval [skill directory-submissions od Iliase Isma](https://github.com/Illyism/seo-skills); obsah zde je napsán nezávisle.
