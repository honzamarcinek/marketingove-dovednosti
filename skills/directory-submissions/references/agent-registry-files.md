# Soubory pro registry agentů

Pokud produkt obsahuje MCP server, plugin pro coding agenta nebo agent skill, o tom, kde ho agenti a jejich uživatelé najdou, rozhoduje pár souborů v jeho veřejném repozitáři. Některé registry repozitář zalistují, jakmile soubor existuje; většina stále potřebuje krok nárokování nebo odeslání. Nejdřív přidej soubory, pak proveď ruční kroky z Tier 4 v `directory-list.md`.

Ověřeno proti vlastní dokumentaci každého registru 11. 11. 2026. Mění se to často, takže než se na detail spolehneš, zkontroluj odkazovanou dokumentaci znovu.

| Soubor | Registr | Zalistování | Co udělat |
|---|---|---|---|
| `server.json` | Oficiální MCP Registry | Ruční publikace | `mcp-publisher publish` (kroky v `directory-list.md`, Tier 4A). `description` musí mít 1–100 znaků; použij `summary_100` z listing kitu. |
| `glama.json` | Glama | Ruční nárokování | Soubor v kořeni s `"$schema": "https://glama.ai/mcp/schemas/server.json"` a `"maintainers": ["your-github-username"]`. Povinný pro repozitáře organizací; osobní repozitáře lze nárokovat přihlášením přes GitHub. Po změně nárokování zopakuj. |
| `gemini-extension.json` | Galerie rozšíření Gemini CLI | Automaticky | Veřejný repozitář, soubor v kořeni repozitáře (nebo v kořeni archivu vydání) a GitHub topic `gemini-cli-extension`. Galerie denně prochází otagované repozitáře. |
| `.cursor-plugin/plugin.json` | Cursor Marketplace | Odeslání + kontrola | Odešli na cursor.com/marketplace/publish; každý plugin se kontroluje ručně. |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | Claude Code | Vlastní hosting, katalog po kontrole | Commitnutý `marketplace.json` umožní komukoli instalaci přes `/plugin marketplace add owner/repo`. Katalog pluginů Anthropicu je samostatné odeslání s kontrolou. |
| `SKILL.md` | skills.sh | Automaticky, z instalací | Skilly se v žebříčku objeví díky anonymní telemetrii instalací, když lidé spustí `npx skills add owner/repo`. Žádný krok odeslání ani soubor, který tě zalistuje, neexistuje. |
| `SKILL.md` | ClawHub | Ruční publikace | `clawhub skill publish <path>`. Nejdřív si přečti bezpečnostní upozornění v `directory-list.md`. |
| URL repozitáře | MCP Market | Odeslání + kontrola | Odešli GitHub repozitář; bezplatná fronta trvá týdny, placená rychlá cesta je rychlejší. |

## Co oficiální MCP Registry naplní

Dokumentace registru uvádí, že agregátory čerpají z jeho API, takže publikace tam jako první může ušetřit samostatné zápisy. Každý ověř, nepředpokládej:

- **PulseMCP** uvádí, že servery z registru přebírá automaticky, ale v době kontroly byl jeho katalog pozastavený.
- **MCP Registry GitHubu** (github.com/mcp) byl oznámen jako automaticky zobrazující servery z registru. Než vynecháš jakýkoli jiný krok, ověř, že se tam tvůj server objevuje.

## Kontroly před publikací

- Všechny manifesty používají stejný zobrazovaný název, popis a URL jako listing kit. Identifikátory registrů jsou samostatné: `name` v `server.json` musí být ID s jmenným prostorem, například `io.github.yourname/your-server`, ne název značky.
- Popisy přesně splňují každý limit. Registry pole s nadměrnou délkou při publikaci odmítnou.
- U registrů, které indexují GitHub repozitář (Glama, galerie Gemini, MCP Market, tržiště pluginů), je repozitář veřejný a má soubor s licencí a README, které říká, co produkt dělá a jak ho nainstalovat. Uzavřený vzdálený MCP server může do oficiálního MCP Registry publikovat i jen s metadaty endpointu.
- Verze se shodují napříč manifesty (`package.json`, `server.json`, manifesty pluginů) pro vydání, které publikuješ. Verze v oficiálním MCP Registry po publikaci nelze změnit.

## Zdroje

- [Schéma server.json oficiálního MCP Registry](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/server-json/draft/server.schema.json) a [přehled registru](https://modelcontextprotocol.io/registry/about.md)
- [Co je glama.json](https://glama.ai/blog/2025-07-08-what-is-glamajson)
- [Vydávání rozšíření Gemini CLI](https://geminicli.com/docs/extensions/releasing/)
- [Pluginy pro Cursor](https://cursor.com/docs/plugins)
- [Publikace pluginů Claude Code](https://code.claude.com/docs/en/plugins/publish.md)
- [FAQ skills.sh](https://skills.sh/docs/faq)
- [ClawHub](https://github.com/openclaw/clawhub) a [odeslání na MCP Market](https://mcpmarket.com/submit)
