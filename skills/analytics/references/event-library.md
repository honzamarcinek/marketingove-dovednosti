# Knihovna událostí — reference

Ucelený seznam událostí k měření podle typu byznysu a kontextu.

## Obsah
- Události marketingového webu (navigace a zapojení, interakce s CTA a formuláři, konverzní události)
- Události produktu/aplikace (onboarding, základní používání, chyby a podpora)
- Monetizační události (ceník a pokladna, správa předplatného)
- E-commerce události (prohlížení, košík, pokladna, po nákupu)
- Události specifické pro B2B / SaaS (tým a spolupráce, integrace, účet)
- Vlastnosti událostí (parametry)
- Sekvence událostí ve funnelu

## Události marketingového webu

### Navigace a zapojení

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| page_view | Načtení stránky (rozšířené) | page_title, page_location, content_group |
| scroll_depth | Uživatel doscrolloval k hranici | depth (25, 50, 75, 100) |
| outbound_link_clicked | Kliknutí na externí web | link_url, link_text |
| internal_link_clicked | Kliknutí v rámci webu | link_url, link_text, location |
| video_played | Spuštění videa | video_id, video_title, duration |
| video_completed | Dokončení videa | video_id, video_title, duration |

### Interakce s CTA a formuláři

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| cta_clicked | Kliknutí na výzvu k akci | button_text, cta_location, page |
| form_started | Uživatel začal vyplňovat formulář | form_name, form_location |
| form_field_completed | Vyplněné pole | form_name, field_name |
| form_submitted | Formulář úspěšně odeslán | form_name, form_location |
| form_error | Selhala validace formuláře | form_name, error_type |
| resource_downloaded | Stažený materiál | resource_name, resource_type |

### Konverzní události

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| signup_started | Zahájení registrace | source, page |
| signup_completed | Dokončení registrace | method, plan, source |
| demo_requested | Odeslán formulář pro demo | company_size, industry |
| contact_submitted | Odeslán kontaktní formulář | inquiry_type |
| newsletter_subscribed | Přihlášení k odběru newsletteru | source, list_name |
| trial_started | Zahájení bezplatného trialu | plan, source |

---

## Události produktu/aplikace

### Onboarding

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| signup_completed | Vytvořen účet | method, referral_source |
| onboarding_started | Zahájení onboardingu | - |
| onboarding_step_completed | Dokončen krok | step_number, step_name |
| onboarding_completed | Hotové všechny kroky | steps_completed, time_to_complete |
| onboarding_skipped | Uživatel onboarding přeskočil | step_skipped_at |
| first_key_action_completed | Dosažen aha moment | action_type |

### Základní používání

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| session_started | Zahájena relace v aplikaci | session_number |
| feature_used | Interakce s funkcí | feature_name, feature_category |
| action_completed | Dokončena hlavní akce | action_type, count |
| content_created | Uživatel vytvořil obsah | content_type |
| content_edited | Uživatel upravil obsah | content_type |
| content_deleted | Uživatel odstranil obsah | content_type |
| search_performed | Vyhledávání v aplikaci | query, results_count |
| settings_changed | Změněno nastavení | setting_name, new_value |
| invite_sent | Uživatel pozval další | invite_type, count |

### Chyby a podpora

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| error_occurred | Došlo k chybě | error_type, error_message, page |
| help_opened | Otevřena nápověda | help_type, page |
| support_contacted | Odeslán požadavek na podporu | contact_method, issue_type |
| feedback_submitted | Uživatel dal zpětnou vazbu | feedback_type, rating |

---

## Monetizační události

### Ceník a pokladna

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| pricing_viewed | Zobrazena stránka s ceníkem | source |
| plan_selected | Vybrán tarif | plan_name, billing_cycle |
| checkout_started | Zahájena pokladna | plan, value |
| payment_info_entered | Zadány platební údaje | payment_method |
| purchase_completed | Úspěšný nákup | plan, value, currency, transaction_id |
| purchase_failed | Nákup selhal | error_reason, plan |

### Správa předplatného

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| trial_started | Zahájen trial | plan, trial_length |
| trial_ended | Trial vypršel | plan, converted (bool) |
| subscription_upgraded | Přechod na vyšší tarif | from_plan, to_plan, value |
| subscription_downgraded | Přechod na nižší tarif | from_plan, to_plan |
| subscription_cancelled | Zrušeno | plan, reason, tenure |
| subscription_renewed | Obnoveno | plan, value |
| billing_updated | Změněn způsob platby | - |

---

## E-commerce události

### Prohlížení

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| product_viewed | Zobrazena stránka produktu | product_id, product_name, category, price |
| product_list_viewed | Zobrazena kategorie/seznam | list_name, products[] |
| product_searched | Provedeno vyhledávání | query, results_count |
| product_filtered | Použity filtry | filter_type, filter_value |
| product_sorted | Použito řazení | sort_by, sort_order |

### Košík

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| product_added_to_cart | Položka přidána | product_id, product_name, price, quantity |
| product_removed_from_cart | Položka odebrána | product_id, product_name, price, quantity |
| cart_viewed | Zobrazena stránka košíku | cart_value, items_count |

### Pokladna

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| checkout_started | Zahájena pokladna | cart_value, items_count |
| checkout_step_completed | Dokončen krok | step_number, step_name |
| shipping_info_entered | Zadána adresa | shipping_method |
| payment_info_entered | Zadána platba | payment_method |
| coupon_applied | Použit kupon | coupon_code, discount_value |
| purchase_completed | Objednávka odeslána | transaction_id, value, currency, items[] |

V ČR je u e-shopů užitečné v `shipping_method` rozlišovat výdejní místa a boxy (např. Zásilkovna, Balíkovna) od doručení na adresu a v `payment_method` platbu kartou, bankovním převodem a dobírkou — jde o časté příčiny odchodů z pokladny.

### Po nákupu

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| order_confirmed | Zobrazeno potvrzení | transaction_id |
| refund_requested | Zahájena žádost o vrácení peněz | transaction_id, reason |
| refund_completed | Vrácení peněz zpracováno | transaction_id, value |
| review_submitted | Odesláno hodnocení produktu | product_id, rating |

---

## Události specifické pro B2B / SaaS

### Tým a spolupráce

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| team_created | Vytvořen nový tým/organizace | team_size, plan |
| team_member_invited | Odeslána pozvánka | role, invite_method |
| team_member_joined | Člen pozvánku přijal | role |
| team_member_removed | Člen odebrán | role |
| role_changed | Změněna oprávnění | user_id, old_role, new_role |

### Integrace

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| integration_viewed | Zobrazena stránka integrace | integration_name |
| integration_started | Zahájeno nastavení | integration_name |
| integration_connected | Úspěšně připojeno | integration_name |
| integration_disconnected | Integrace odebrána | integration_name, reason |

### Účet

| Název události | Popis | Vlastnosti |
|------------|-------------|------------|
| account_created | Nový účet | source, plan |
| account_upgraded | Přechod na vyšší tarif | from_plan, to_plan |
| account_churned | Účet uzavřen | reason, tenure, mrr_lost |
| account_reactivated | Vracející se zákazník | previous_tenure, new_plan |

---

## Vlastnosti událostí (parametry)

### Standardní vlastnosti k zahrnutí

**Kontext uživatele:**
```
user_id: "12345"
user_type: "free" | "trial" | "paid"
account_id: "acct_123"
plan_type: "starter" | "pro" | "enterprise"
```

**Kontext relace:**
```
session_id: "sess_abc"
session_number: 5
page: "/pricing"
referrer: "https://google.com"
```

**Kontext kampaně:**
```
source: "google"
medium: "cpc"
campaign: "spring-sale"
content: "hero-cta"
```

**Kontext produktu (e-commerce):**
```
product_id: "SKU123"
product_name: "Product Name"
category: "Category"
price: 99.99
quantity: 1
currency: "USD"
```

**Časování:**
```
timestamp: "2024-01-15T10:30:00Z"
time_on_page: 45
session_duration: 300
```

---

## Sekvence událostí ve funnelu

### Registrační funnel
1. signup_started
2. signup_step_completed (email)
3. signup_step_completed (password)
4. signup_completed
5. onboarding_started

### Nákupní funnel
1. pricing_viewed
2. plan_selected
3. checkout_started
4. payment_info_entered
5. purchase_completed

### E-commerce funnel
1. product_viewed
2. product_added_to_cart
3. cart_viewed
4. checkout_started
5. shipping_info_entered
6. payment_info_entered
7. purchase_completed
