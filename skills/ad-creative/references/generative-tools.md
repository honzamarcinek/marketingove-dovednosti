# Generativní AI nástroje pro reklamní kreativu

Přehled použití AI generátorů obrázků, generátorů videa a nástrojů pro video z kódu k výrobě reklamních vizuálů ve velkém.

---

## Kdy použít generativní nástroje

| Potřeba | Kategorie nástroje | Nejvhodnější |
|---------|--------------------|--------------|
| Statické reklamní obrázky (bannery, sociální sítě) | Generování obrázků | GPT Image, Gemini image, Flux, Ideogram |
| Reklamní obrázky s textovým overlayem | Generování obrázků (umí text) | Ideogram, Gemini image, Recraft |
| Krátké video reklamy (6–30 s) | Generování videa | Veo, Kling, Runway, Seedance |
| Video reklamy s voiceoverem | Generování videa + hlas | Veo (nativně), nebo Runway + ElevenLabs |
| Voiceover stopy pro reklamy | Generování hlasu | ElevenLabs, OpenAI TTS, Cartesia |
| Jazykové verze reklam | Generování hlasu | ElevenLabs, Cartesia |
| Klonování hlasu značky | Generování hlasu | ElevenLabs, Resemble AI |
| Produktové mockupy a varianty | Generování obrázků + reference | Flux (reference z více obrázků) |
| Šablonové video reklamy ve velkém | Video z kódu | Remotion, Hyperframes |
| Personalizované video (jméno, data) | Video z kódu | Remotion, Hyperframes |
| Varianty konzistentní se značkou | Generování obrázků + stylové reference | Flux, Ideogram, Gemini image |

---

## Generování obrázků

Modely, verze a ceny zde byly ověřeny podle dokumentace dodavatelů 19. 11. 2026. Mění se každých pár měsíců, takže než zafixuješ ID modelu nebo uvedeš cenu, projdi odkazy.

### Gemini Image („Nano Banana“, Google)

Modely Googlu pro generování obrázků, dostupné přes Gemini API.

**Hodí se na:** reklamní obrázky, produktové vizuály, obrázky s krátkým textem, úpravy existujících obrázků
**API:** Gemini API (Google AI Studio, Vertex AI)
**Ceny:** za obrázek, podle úrovně modelu a rozlišení. Viz [ceník](https://ai.google.dev/gemini-api/docs/pricing)

**Co popisuje dokumentace:**
- Vykreslování textu v obrázcích (loga, titulky)
- Úpravy obrázků: změna existujícího obrázku pomocí promptu
- Až 14 referenčních obrázků v jednom požadavku
- Několik úrovní, od levného modelu Lite po Pro

**Využití pro reklamní kreativu:**
- Generování obrázků pro reklamy na sociálních sítích z textového popisu
- Tvorba variant produktových mockupů
- Úpravy existujících reklamních obrázků (výměna pozadí, změna barev)
- Generování obrázků s napevno vloženým textem titulku

**Volání:** dokumentace Googlu teď pro generování obrázků uvádí Interactions API (`POST /v1beta/interactions`) a `gemini-2.5-flash-image` označuje jako starší model. Aktuální požadavek a ID modelu zkopíruj z dokumentace, ne z příkladu zafixovaného zde.

**Dokumentace:** [Gemini Image Generation](https://ai.google.dev/gemini-api/docs/image-generation)

---

### Flux (Black Forest Labs)

Obrazové modely s přístupem přes vlastní API BFL, Replicate a fal.ai.

**Hodí se na:** fotorealistické obrázky, varianty konzistentní se značkou, generování z více referencí
**API:** BFL API, Replicate, fal.ai
**Ceny:** FLUX 3 Image se účtuje za obrázek podle rozlišení; FLUX.2 za megapixel. Viz [ceník](https://docs.bfl.ai/quick_start/pricing)

**Přehled modelů:**
| Model | Co to je |
|-------|----------|
| FLUX 3 Image | Aktuální rodina; bere až deset referenčních obrázků |
| FLUX 3 Image Klein | Levnější úroveň aktuální rodiny |
| FLUX.2 [pro], [max], [flex], [klein] | Předchozí rodina, stále podporovaná |
| FLUX.2 [dev] | Otevřené váhy pro lokální nekomerční použití; bez hostovaného API |

**Co popisuje dokumentace:**
- Reference z více obrázků pro konzistentní identitu napříč reklamami
- Konzistence produktu: stejný produkt v různých kontextech
- Přenos stylu z referenčních obrázků

**Využití pro reklamní kreativu:**
- Vygenerování 50+ variant reklam s konzistentní identitou produktu/osoby
- Obrázky produktu v kontextu (tvůj SaaS na různých zařízeních)
- Sladění stylu s existujícími podklady značky pomocí referenčních obrázků
- Rychlé obrazové varianty pro A/B testy

**Dokumentace:** [BFL API](https://docs.bfl.ai/), [Replicate Flux](https://replicate.com/black-forest-labs)

---

### Ideogram

Obrazové modely zaměřené na typografii a vykreslování textu v obrázcích.

**Hodí se na:** reklamní bannery s textem, grafiku se značkou, obrázky pro sociální sítě s titulky
**API:** Ideogram API, Runware
**Ceny:** za obrázek, podle modelu a úrovně kvality. Viz [ceník](https://ideogram.ai/pricing/?pricing_tab=api)

**Co popisuje dokumentace:**
- Text a typografie v obrázku jako deklarované zaměření
- Stylové reference (přes API až 10 obrázků), stylové presety a barevné palety
- Magic Prompt, který prompt automaticky přepisuje, pokud ho nevypneš
- Aktuální jsou modely 4.x; 3.0 je stále dostupný

**Využití pro reklamní kreativu:**
- Generování reklamních bannerů s textem titulku přímo v obrázku
- Grafika pro sociální sítě s textovým overlayem značky
- Více designových variant s konzistentní typografií
- Propagační materiály bez nutnosti designéra pro každou iteraci
- U češtiny vždy zkontroluj diakritiku ve vykresleném textu — generátory ji často zkomolí

**Dokumentace:** [Ideogram API](https://developer.ideogram.ai/), [Ideogram](https://ideogram.ai/)

---

### Další obrazové nástroje

| Nástroj | Hodí se na | Stav API | Poznámka |
|---------|------------|----------|----------|
| **GPT Image** (OpenAI) | Obecné generování a úpravy obrázků | Oficiální API | DALL-E 2 a 3 byly vypnuty v květnu 2026. Aktuální ID modelu vezmi z [dokumentace OpenAI](https://platform.openai.com/docs/guides/image-generation) |
| **Recraft** | Vektorový výstup (SVG) a ilustrace | Oficiální API | Výchozím modelem je V4.1 |
| **Midjourney** | Stylizované obrázky s art direction | Bez oficiálního veřejného API | Discord a web; neoficiální API existují, ale hrozí ban |
| **Stable Diffusion** | Vlastní hosting, přizpůsobitelný | Otevřené váhy | Pro týmy s GPU infrastrukturou |

---

## Generování videa

Modely, limity a ceny zde byly ověřeny 19. 11. 2026. Mění se každých pár měsíců, takže než naplánuješ délku klipu nebo uvedeš cenu, projdi odkazy. Kde se vlastní dokumentace dodavatele nenačetla, řádek uvádí, z jakého výpisu fakt pochází.

### Google Veo

Modely Googlu pro generování videa.

**Hodí se na:** krátké klipy s generovaným zvukem, na výšku i na šířku
**API:** Google Cloud (Vertex AI). Hostují ho i třetí strany, např. API Runwaye
**Ceny:** za sekundu, podle modelu. Viz [ceník Google Cloud](https://cloud.google.com/vertex-ai/generative-ai/pricing)

**Co popisuje dokumentace:**
- Veo 3.1 a Veo 3.1 Fast jsou v Google Cloud obecně dostupné (`veo-3.1-generate-001`, `veo-3.1-fast-generate-001`)
- Klipy o délce 4, 6 nebo 8 sekund, takže delší reklamy se skládají z několika klipů
- 9:16 a 16:9; 720p a 1080p, u standardního modelu i 4K
- Generování zvuku, text-to-video, image-to-video, první a poslední snímek, prodloužení a referenční obrázky
- Preview modely Veo 3.1 v Gemini API byly vypnuty 22. 10. 2026. Dokumentace Gemini API teď odkazuje na Gemini Omni Flash, který vytváří klipy 3 až 15 sekund se zvukem

**Využití pro reklamní kreativu:**
- Generování krátkých klipů a skládání 15–30s reklam z nich
- Vertikální video reklamy pro TikTok, Reels, Shorts
- Produktové klipy s generovaným zvukem
- Několik variant téhož promptu v různých stylech

**Dokumentace:** [Veo on Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/docs/video/overview), [Gemini API video](https://ai.google.dev/gemini-api/docs/video)

---

### Kling (Kuaishou)

Generování videa se zvukem a referenčními vstupy.

**Hodí se na:** delší samostatné klipy, image-to-video, klipy se zvukem
**API:** vývojářská platforma Kling. Hostují ho i třetí strany, např. Runway a fal.ai
**Ceny:** za sekundu, podle modelu a rozlišení. Ověř u poskytovatele, přes kterého ho voláš

**Co se dalo ověřit** (z výpisu modelů u Runwaye; vlastní vývojářská dokumentace Klingu se nenačetla):
- Kling 4.0 vytváří klipy 3 až 30 sekund v 720p nebo 1080p, včetně zvuku
- Kling 3.0 vytváří klipy 3 až 15 sekund, až do 4K
- Vstupy: text, snímky a obrazové nebo video reference

**Využití pro reklamní kreativu:**
- Delší produktové klipy na jeden záběr
- Videa značky se synchronizovaným zvukem
- Oživení produktových obrázků do video reklam

**Dokumentace:** [Kling AI Developer](https://kling.ai/dev/model/video)

---

### Runway

Generování a střih videa, s API, které hostuje i modely jiných laboratoří.

**Hodí se na:** text a obrázek na video, úpravy existujících záběrů, srovnání více modelů přes jedno API
**API:** Runway API
**Ceny:** kredity po 0,01 USD, účtované za sekundu podle modelu. Viz [ceník API](https://docs.dev.runwayml.com/guides/pricing/)

**Co popisuje dokumentace:**
- Gen-4.5 pro text a obrázek na video, Gen-4 Turbo pro obrázek na video a Aleph pro úpravy video-to-video
- Modely jiných laboratoří přes stejné API, včetně Veo, Kling a Seedance
- Délka, rozlišení a ovládací funkce se liší podle modelu; než naplánuješ záběr, zkontroluj stránku modelu

**Využití pro reklamní kreativu:**
- Generování video reklam z referenčního snímku
- Přestylování nebo úprava existujících záběrů podle estetiky značky
- Spuštění stejného briefu přes několik modelů s jedním klíčem

**Dokumentace:** [Runway API](https://docs.dev.runwayml.com/)

---

### Seedance (ByteDance)

Video modely ByteDance, které generují zvuk a video společně a přijímají několik druhů referencí.

**Hodí se na:** klipy se zvukem vygenerovaným v jednom průchodu, generování řízené obrazovými, video a zvukovými referencemi
**API:** BytePlus ModelArk (oficiálně). Hostují ho i třetí strany, např. Runway, Replicate a fal.ai
**Ceny:** za sekundu, podle modelu a rozlišení. Ověř u poskytovatele, přes kterého ho voláš

**Co se dalo ověřit:**
- ByteDance popisuje Seedance 2.0 jako společné generování zvuku a videa, které přijímá textové, obrazové, zvukové a video vstupy a reference
- Seedance 2.5 je na BytePlus uvedený vedle 2.0. Výpis u Runwaye mu dává až 30 sekund na klip a rozlišení až 4K
- Pro 2.0 existují levnější úrovně Fast a Mini

**Využití pro reklamní kreativu:**
- Video reklamy se synchronizovaným voiceoverem a zvukovými efekty v jednom průchodu
- Generování z více referencí (produktové obrázky, podklady značky, stylové reference)
- Rychlá iterace konceptů video reklam s levnějšími úrovněmi

**Dokumentace:** [Seedance](https://seed.bytedance.com/en/seedance2_0)

---

### Higgsfield

Aplikace pro tvorbu videa postavená kolem ovládání pohybu kamery.

**Hodí se na:** video reklamy na sociální sítě, kde je nápadem samotný pohyb kamery
**Platforma:** [higgsfield.ai](https://higgsfield.ai/), web a mobil. Veřejné API není uvedeno; web uvádí MCP konektor pro Claude

**Co popisuje web:**
- Pohyby kamery volené jako tagy (statická, z ruky, zoom, panorama)
- Střižna, která mění úhel, světlo a kameru existujícího videa
- Cinema Studio: až jedna minuta na generování, ve 4K
- Modely jiných laboratoří dostupné uvnitř aplikace

**Využití pro reklamní kreativu:**
- Video reklamy na sociální sítě s promyšleným pohybem kamery
- Oživení produktových obrázků do dynamického videa
- Několik variant jednoho záběru s různými styly kamery

---

### Srovnání video nástrojů

| Nástroj | Délka klipu | Zvuk | API | Hodí se na |
|---------|-------------|------|-----|------------|
| **Veo 3.1** | 4, 6 nebo 8 s | Generovaný | Google Cloud; třetí strany | Krátké klipy se zvukem, na výšku i na šířku |
| **Kling 4.0** | 3–30 s (výpis Runwaye) | Součástí | Kling; třetí strany | Delší samostatné klipy |
| **Runway Gen-4.5** | Viz dokumentace | Viz dokumentace | Oficiální | Generování z referenčního snímku, úpravy video-to-video |
| **Seedance 2.5** | Až 30 s (výpis Runwaye) | Generovaný s videem | BytePlus; třetí strany | Generování z více referencí |
| **Higgsfield** | Až 1 min (Cinema Studio) | Viz web | Neuvedeno | Ovládání pohybu kamery |

---

## Generování hlasu a zvuku

Pro vrstvení realistických voiceoverů do video reklam, namluvení produktových dem nebo generování zvuku pro videa renderovaná z kódu. Tyto nástroje promění reklamní scénáře v přirozeně znějící hlasové stopy.

### Kdy použít hlasové nástroje

Řada generátorů videa (Veo, Kling, Seedance) dnes zahrnuje nativní zvuk. Samostatné hlasové nástroje použij, když potřebuješ:

- **Voiceover na němé video** — přidat hlasovou stopu k němým AI klipům nebo šablonám renderovaným z kódu
- **Konzistentní hlas značky** — naklonovat konkrétní hlas pro všechny reklamy
- **Jazykové verze** — stejný reklamní scénář ve 20+ jazycích
- **Iteraci scénáře** — přenamluvit voiceover bez přetáčení videa
- **Přesnou kontrolu** — přesné načasování, emoce a tempo

V ČR: češtinu zvládá jen část nástrojů a modelů a kvalita se výrazně liší — před výběrem si vždy poslechni český vzorek (přízvuk, skloňování čísel, výslovnost cizích názvů).

---

### ElevenLabs

Platforma pro generování a klonování hlasu.

**Hodí se na:** voiceovery, klonování hlasu značky, jazykové verze
**API:** REST API s podporou streamování
**Ceny:** plány s měsíčními kredity; převod textu na řeč stojí zhruba 1 kredit za znak. Viz [ceník](https://elevenlabs.io/pricing)

**Co popisuje dokumentace:**
- 90+ jazyků u modelů v4; 29 u Multilingual v2
- Klonování hlasu z krátkého klipu (instantní) nebo delších nahrávek (profesionální)
- Streamování pro generování v reálném čase
- Knihovna předpřipravených hlasů

**Využití pro reklamní kreativu:**
- Generování voiceover stop pro video reklamy
- Naklonování hlasu mluvčího značky pro všechny varianty reklam
- Stejná reklama v 10+ jazycích z jednoho scénáře
- A/B test různých hlasových stylů (autoritativní vs. přátelský vs. naléhavý)

**Příklad API:**
```bash
curl -X POST "https://api.elevenlabs.io/v1/text-to-speech/{voice_id}" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Přestaňte trávit hodiny ručním reportingem. Vyzkoušejte DataFlow 14 dní zdarma.",
    "model_id": "eleven_multilingual_v2",
    "voice_settings": {"stability": 0.5, "similarity_boost": 0.75}
  }' --output voiceover.mp3
```

`eleven_multilingual_v2` je výchozí model API. [Stránka modelů](https://elevenlabs.io/docs/models) dodavatele uvádí novější `eleven_v4` pro kvalitu a `eleven_v4_turbo` pro nízkou latenci.

**Dokumentace:** [ElevenLabs API](https://elevenlabs.io/docs/api-reference/text-to-speech/convert)

---

### OpenAI TTS

Převod textu na řeč v OpenAI API.

**Hodí se na:** rychlé voiceovery a drafty, když už OpenAI API používáš
**API:** OpenAI API (stejné SDK jako modely GPT)
**Ceny:** viz [ceník OpenAI](https://platform.openai.com/docs/pricing)

**Co popisuje dokumentace:**
- Vestavěné hlasy (průvodce jich uvádí 13)
- Vlastní hlasy vytvořené ze souhlasné nahrávky mluvčího a odpovídajícího vzorku
- Streamování v reálném čase
- **Datum vypnutí:** `tts-1`, `tts-1-hd` a `gpt-4o-mini-tts` budou vypnuty 6. 1. 2027. Než na nich začneš stavět, najdi v průvodci náhradu

**Využití pro reklamní kreativu:**
- Rychlý voiceover pro draftové a testovací verze reklam
- Namlouvání ve velkém objemu
- Prototyp reklamního zvuku, než investuješ do klonovaného hlasu

**Dokumentace:** [OpenAI TTS](https://platform.openai.com/docs/guides/text-to-speech)

---

### Cartesia Sonic

Generování hlasu stavěné pro aplikace v reálném čase.

**Hodí se na:** hlas v reálném čase a interaktivní hlas, streamování
**API:** REST + streamování přes WebSocket
**Ceny:** bezplatná úroveň a placené plány, účtované v kreditech zhruba 1 za znak. Viz [ceník](https://cartesia.ai/pricing)

**Co popisuje dokumentace:**
- Aktuálním modelem je `sonic-3.6`
- 44 jazyků
- Instantní a profesionální klonování hlasu
- Tempo a intonace, které sledují emoční kontext textu, bez značkovacích tagů
- Streamovací API pro generování v reálném čase

**Využití pro reklamní kreativu:**
- Náhled reklamy v reálném čase během kreativní iterace
- Interaktivní demo videa s dynamickým namluvením
- Voiceovery klonovaným hlasem značky

**Dokumentace:** [Cartesia Sonic](https://docs.cartesia.ai/build-with-cartesia/tts-models/latest)

---

### Voicebox (open source)

Bezplatné studio pro syntézu hlasu, které běží na tvém vlastním počítači a stojí za ním několik otevřených TTS enginů.

**Hodí se na:** klonování hlasu bez poplatků za znak, soukromý nebo předlaunchový materiál, který nemá opustit počítač
**API:** lokální REST API na `http://127.0.0.1:17493`
**Ceny:** zdarma (licence MIT). Běží kompletně na tvém počítači.
**Stack:** Tauri (Rust) + React + FastAPI (Python)

**Co popisuje projekt:**
- Osm TTS enginů, včetně Qwen3-TTS, Chatterbox a Kokoro
- 23 jazyků napříč enginy; některé enginy umí jen anglicky
- Klonování hlasu z krátkých zvukových vzorků
- Vícestopý editor časové osy pro skládání konverzací
- GPU akcelerace na Apple Silicon, NVIDIA a AMD
- Bez závislosti na cloudu: veškeré zpracování v zařízení

**Využití pro reklamní kreativu:**
- Klonování hlasu mluvčího značky napříč všemi variantami reklam
- Hromadné generování voiceoverů bez poplatků za znak
- Soukromé lokální generování, když je obsah reklamy citlivý nebo před uvedením na trh
- Prototypy hlasových variant, než se zavážeš k placené službě

**Příklad API** (anglický text odpovídá parametru `"language": "en"`; pro češtinu nejdřív ověř, který engine ji podporuje):
```bash
curl -X POST http://127.0.0.1:17493/generate \
  -H "Content-Type: application/json" \
  -d '{"text": "Stop wasting hours on manual reporting.", "profile_id": "abc123", "language": "en"}'
```

**Instalace:** desktopové aplikace pro macOS a Windows na [voicebox.sh](https://voicebox.sh); linuxové buildy ze zdrojového kódu:
```bash
git clone https://github.com/jamiepine/voicebox.git
cd voicebox && make setup && make dev
```

**Dokumentace:** [GitHub](https://github.com/jamiepine/voicebox)

---

### Další hlasové nástroje

| Nástroj | Hodí se na | Co uvádí dodavatel | Web |
|---------|------------|--------------------|-----|
| **Resemble AI** | Firemní práce s hlasem, která musí zůstat in-house | Nasazení on-premise v kontejnerech | [resemble.ai](https://www.resemble.ai/) |
| **WellSaid Labs** | Licencované hlasy pro komerční použití | Hlasy nahrané souhlasícími, placenými dabéry; 55+ jazyků a přízvuků | [wellsaid.io](https://www.wellsaid.io/) |
| **Fish Audio** | Klonování hlasu s ovládáním emocí | Klonování z krátkého vzorku, emoční tagy, 30+ jazyků | [fish.audio](https://fish.audio/) |
| **Murf AI** | Netechnické týmy | Studio v prohlížeči, 200+ hlasů, 35+ jazyků | [murf.ai](https://murf.ai/) |
| **Google Cloud TTS** | Týmy na Google Cloud | Součást Google Cloud; zkontroluj seznam hlasů | [Google TTS](https://cloud.google.com/text-to-speech) |
| **Amazon Polly** | Týmy na AWS | Ovládání přes SSML; 100+ hlasů ve 40+ jazycích a variantách | [Amazon Polly](https://aws.amazon.com/polly/) |

---

### Srovnání hlasových nástrojů

Fakta uváděná dodavateli, ověřeno 19. 11. 2026. Kvalita je věc sluchu: otestuj krátký scénář ve dvou až třech nástrojích.

| Nástroj | Klonování hlasu | Jazyky | Běží |
|---------|-----------------|--------|------|
| **ElevenLabs** | Instantní i profesionální | 90+ u modelů v4 | Cloudové API |
| **OpenAI TTS** | Vlastní hlasy ze souhlasné nahrávky | Viz průvodce | Cloudové API |
| **Cartesia Sonic** | Instantní i profesionální | 44 | Cloudové API |
| **Fish Audio** | Z krátkého vzorku | 30+ | Cloudové API |
| **WellSaid** | Licencované hlasy herců | 55+ jazyků a přízvuků | Cloudové API |
| **Voicebox** | Ano, lokálně | 23 napříč enginy | Tvůj počítač (open source) |

### Možnosti hlasových nástrojů podle potřeby

Jde o možnosti k vyhodnocení, ne o žebříček. Otestuj krátký scénář ve dvou až třech nástrojích a posuď sluchem; u každého dodavatele ověř aktuální ceny a seznam jazyků.

```
Potřebuješ voiceover pro reklamy?
├── Naklonovat konkrétní hlas značky → možnosti: ElevenLabs, Cartesia, Fish Audio, Resemble AI (on-premise)
├── Vícejazyčně (stejná reklama, mnoho jazyků) → možnosti: ElevenLabs, Cartesia, WellSaid Labs
├── Zdarma / open source / lokálně → možnosti: Voicebox
├── Už používáš OpenAI API → možnosti: OpenAI TTS (ověř datum vypnutí modelu)
├── Licencované hlasy s odměnou pro herce → možnosti: WellSaid Labs
└── V reálném čase / interaktivně → možnosti: Cartesia Sonic
```

### Postup: hlas + video

```
1. Napiš scénář reklamy (pro copy použij skill ad-creative)
2. Vygeneruj voiceover v ElevenLabs/OpenAI TTS
3. Vygeneruj nebo vyrenderuj video:
   a. Němé video (generované AI nebo renderované z kódu) → přidej hlasovou stopu
   b. Nebo použij Veo/Seedance s nativním zvukem (samostatný VO vynech)
4. Pokud vrstvíš zvlášť, spoj pomocí ffmpeg:
   ffmpeg -i video.mp4 -i voiceover.mp3 -c:v copy -c:a aac output.mp4
5. Vygeneruj varianty (jiné scénáře, hlasy nebo jazyky)
```

---

## Video z kódu

Pro šablonové, daty řízené video reklamy renderuj video z kódu místo z promptů. Na rozdíl od AI generátorů videa, které pokaždé vytvoří jedinečné video, frameworky pro video z kódu renderují deterministické video přesně podle značky ze šablon a dat. Dvě běžné možnosti jsou **Remotion** (React komponenty) a **Hyperframes** (HTML soubory). Jak se liší a jak vybrat, popisuje skill `video`; licence a aktuální funkce ověř v dokumentaci jednotlivých projektů ([remotion.dev](https://www.remotion.dev/docs), [hyperframes.heygen.com](https://hyperframes.heygen.com/introduction)).

**Hodí se na:** šablonové varianty reklam, personalizované video, produkci konzistentní se značkou

### Proč video z kódu pro reklamy

| AI generátory videa | Video z kódu |
|---------------------|--------------|
| Pokaždé jiný výstup | Deterministické, přesné na pixel |
| Řízené promptem, menší kontrola | Plná kontrola nad každým snímkem v kódu |
| Těžko přesně trefit značku | Přesné barvy, písma a rozestupy značky |
| Generování po jednom | Hromadný render stovek videí z dat |
| Bez vkládání dynamických dat | Personalizace jmény, cenami, statistikami |

### Využití pro reklamní kreativu

**1. Dynamické produktové reklamy**
Předej pole produktů v JSON a vyrenderuj pro každý jedinečnou video reklamu. Příklad v Remotionu (stejná šablona funguje jako HTML kompozice v Hyperframes):
```tsx
// Zjednodušená komponenta Remotion pro produktové reklamy
export const ProductAd: React.FC<{
  productName: string;
  price: string;
  imageUrl: string;
  tagline: string;
}> = ({productName, price, imageUrl, tagline}) => {
  return (
    <AbsoluteFill style={{backgroundColor: '#fff'}}>
      <Img src={imageUrl} style={{width: 400, height: 400}} />
      <h1>{productName}</h1>
      <p>{tagline}</p>
      <div className="price">{price}</div>
      <div className="cta">Nakupte teď</div>
    </AbsoluteFill>
  );
};
```

**2. Video varianty pro A/B testy**
Vyrenderuj stejnou šablonu s různými titulky, CTA nebo barevnými schématy:
```tsx
const variations = [
  {headline: "Dnes ušetříte 50 %", cta: "Chci slevu", theme: "urgent"},
  {headline: "Přes 10 000 týmů", cta: "Začít zdarma", theme: "social-proof"},
  {headline: "Postaveno na rychlost", cta: "Vyzkoušet", theme: "benefit"},
];
// Vyrenderuj všechny varianty programově
```

**3. Personalizovaná videa pro outreach**
Generuj videa, která oslovují potenciální zákazníky jménem, pro cold outreach nebo obchod. V EU: zpracování jmen a dat potenciálních zákazníků podléhá GDPR a obchodní sdělení e-mailem bez předchozího souhlasu omezuje zákon č. 480/2004 Sb.

**4. Hromadná výroba reklam na sociální sítě**
Vyrenderuj stejný obsah v každém poměru stran, s jednou kompozicí (rozvržením) na poměr:
- 1:1 pro feed
- 9:16 pro Stories/Reels
- 16:9 pro YouTube

Každý poměr potřebuje vlastní rozvržení: soubor Hyperframes se renderuje jen ve svém poměru a produktová fotka komponovaná pro 9:16 se v 16:9 ořízne. U každé velikosti zkontroluj snímek s maximálním zoomem, jestli není uříznutý produkt, logo nebo text (viz [průvodce Hyperframes](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/hyperframes.md#product-photos)).

### Postup videa z kódu pro reklamní kreativu

```
1. Navrhni šablonu, jedno rozvržení na poměr stran (nebo ji nech napsat AI agenta)
2. Definuj datové schéma (produkty, titulky, CTA, obrázky)
3. Předej pole dat do šablony
4. Hromadně vyrenderuj všechny varianty a zkontroluj snímky ve všech velikostech
5. Nahraj na reklamní platformu
```

### Začínáme

Níže jsou příkazy pro Remotion; nastavení Hyperframes popisuje skill `video`.

```bash
# Vytvoř nový projekt Remotion
npx create-video@latest

# Vyrenderuj jedno video
npx remotion render src/index.ts MyComposition out/video.mp4

# Hromadný render z dat
npx remotion render src/index.ts MyComposition --props='{"data": [...]}'
```

---

## Výběr správného nástroje

### Možnosti podle potřeby

Začni přístupem (video z kódu vs. AI generování) a pak vyber nástroj. Uvedené nástroje jsou možnosti k vyhodnocení, ne žebříček: modely se rychle mění, takže stejný brief pusť přes dva až tři a porovnej výstup, a aktuální verze a ceny ověř na webu každého dodavatele.

```
Potřebuješ video reklamy?
├── Šablonové, daty řízené (stejná struktura, jiná data)
│   └── Video z kódu (Remotion, Hyperframes; viz skill video)
├── Jedinečná kreativa z promptů (průzkumně)
│   ├── Dialog/voiceover v klipu → možnosti: Veo, Kling, Seedance
│   ├── Konzistence napříč scénami → možnosti: modely, které berou referenční obrázky (Veo, Seedance, Kling)
│   ├── Nativní vertikální výstup (9:16) → možnosti: Veo
│   ├── Velký objem za nízkou cenu → možnosti: úrovně Fast, Lite nebo Mini u Veo, Kling a Seedance
│   └── Filmová práce s kamerou → možnosti: Higgsfield, Kling
└── Obojí → AI generování pro hlavní kreativu, video z kódu pro varianty

Potřebuješ obrazové reklamy?
├── Text/titulky v obrázku → možnosti: Ideogram, Gemini image, Recraft
├── Konzistence produktu napříč variantami → možnosti: Flux a Gemini image (více referencí)
├── Rychlé iterace existujících obrázků → možnosti: Gemini image, GPT Image
├── Vyladěné finální podklady → možnosti: Flux, Midjourney
└── Velký objem za nízkou cenu → možnosti: úroveň Klein u Fluxu, obrazový model Lite u Gemini
```

### Srovnání nákladů na 100 variant reklam

Hrubé řádové odhady pro srovnání přístupů, ne nabídky. Ceny se často mění; než sestavíš rozpočet, ověř je na ceníku každého dodavatele.

| Přístup | Nástroj | Přibližné náklady |
|---------|---------|-------------------|
| 100 statických obrázků | Obrazové API | ~3–25 USD, při cenách 0,03–0,25 USD za obrázek zveřejněných ověřenými dodavateli 19. 11. 2026 |
| 100 × 15s videí | Veo 3.1 Fast přes API Runwaye (0,15 USD za sekundu se zvukem, ověřeno 19. 11. 2026) | ~225 USD |
| 100 × 15s videí | Video z kódu (šablonové) | Jen výpočetní výkon na render (vlastní hosting); ověř licenční podmínky |
| 10 hlavních videí + 90 šablonových | Veo + video z kódu | ~22 USD + čas renderu |

### Postup škálované produkce reklam

1. **Vygeneruj hlavní kreativu** pomocí AI (Nano Banana, Flux, Veo) — ve vysoké kvalitě, průzkumně
2. **Postav šablony** v kódu (Remotion nebo Hyperframes) podle vítězných kreativních vzorců
3. **Hromadně vyráběj varianty** z dat (produkty, titulky, CTA)
4. **Iteruj** — AI nástroje pro nové úhly, šablony z kódu pro škálování

Tento hybridní přístup ti dá kreativní průzkum AI generátorů i konzistenci a škálu renderování z kódu.

---

## Specifikace obrázků podle platforem

Při generování obrázků pro reklamy požaduj správné rozměry:

| Platforma | Umístění | Poměr stran | Doporučená velikost |
|-----------|----------|-------------|---------------------|
| Meta Feed | Jeden obrázek | 1:1 | 1080x1080 |
| Meta Stories/Reels | Na výšku | 9:16 | 1080x1920 |
| Meta Carousel | Čtverec | 1:1 | 1080x1080 |
| Google Display | Na šířku | 1,91:1 | 1200x628 |
| Google Display | Čtverec | 1:1 | 1200x1200 |
| LinkedIn Feed | Na šířku | 1,91:1 | 1200x627 |
| LinkedIn Feed | Čtverec | 1:1 | 1200x1200 |
| TikTok Feed | Na výšku | 9:16 | 1080x1920 |
| Twitter/X Feed | Na šířku | 16:9 | 1200x675 |
| Twitter/X Card | Na šířku | 1,91:1 | 800x418 |

Uveď tyto rozměry v promptech pro generování, abys nemusel obrázky ořezávat nebo měnit jejich velikost.
