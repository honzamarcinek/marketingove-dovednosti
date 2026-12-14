# Playbook algoritmu X (Twitter)

Jak feed „For You“ na X řadí posty podle open-source algoritmu od xAI ([xai-org/x-algorithm](https://github.com/xai-org/x-algorithm), vydání z května 2026 – ranker Phoenix a pipeline pro porozumění obsahu Grox) a co kvůli tomu změnit v praxi postování.

**Poznámka ke zdrojům:** vydání zveřejňuje *strukturu* řazení (které signály se bodují a jak se kombinují), ale ne *hodnoty* vah (`params.rs` je zadržený). Pravidla níže jsou označena **[ověřeno]**, když je mechanismus vidět v kódu, a **[uváděno]**, když konkrétní číslo nebo velikost pochází ze sekundární analýzy vydání. Struktura se mění pomalu; uváděná čísla rychle stárnou – ber je jako směrově pravdivá.

## Jak funguje řazení (verze na 60 sekund)

1. Kandidátní posty pocházejí ze dvou zdrojů: z účtů, které divák sleduje (Thunder), a z ML výběru z globálního korpusu (Phoenix retrieval). Vždy soutěžíš o dosah mimo svou síť, nejen ve feedech svých sledujících.
2. Filtry odstraní nezpůsobilé posty *před* bodováním: příliš staré, už viděné nebo doručené, se ztlumenými klíčovými slovy, od blokovaných/ztlumených autorů.
3. Transformer Phoenix předpoví pravděpodobnost každého typu zapojení – ne jedno „skóre kvality“, ale ~15 samostatných predikcí.
4. Výsledné skóre = vážený součet těchto pravděpodobností. Pozitivní akce přičítají; předpovězené negativní akce (nezajímá mě, ztlumit, blokovat, nahlásit) odečítají.
5. Bodovač rozmanitosti autorů pak v rámci jedné odpovědi feedu snižuje skóre opakujících se autorů, takže tvé posty soutěží mezi sebou.

Model nemá ručně navržené prvky „kvality“ – učí se výhradně z historie zapojení. Nemůžeš optimalizovat přímo pro algoritmus; optimalizuješ pro konkrétní *chování*, které předpovídá. A všimni si, co to je za chování: zůstat a číst, poslat kamarádovi, začít sledovat autora, zapojit se do konverzace. Přesně to vyvolá dobře vyprávěný příběh. Vyprávění a skutečné spojení s publikem nejsou samostatná strategie vedle mechaniky níže – je to právě to, co mechanika odměňuje. Pravidla ladí distribuci; zapojení si vyslouží příběh.

## Signály, podle kterých se tvůj post boduje [ověřeno]

Každý signál níže je v bodovacím kódu samostatný vážený člen:

| Signál | Čeho si všimnout |
|--------|---------------|
| Favorite (lajk) | Základ – a nejslabší páka vzhledem k tomu, kolik dalších signálů existuje |
| Odpověď | Posty, které rozjedou konverzaci, získávají samostatný signál |
| Repost | Veřejné zesílení |
| Citace **a** proklik na citovaný post | Dva samostatné členy: boduje se zapojení u citujícího postu *i* prokliky na citovaný post |
| Klik | Otevření detailu postu |
| Klik na profil | Proklik na tvůj profil je samostatně bodovaná akce |
| Sdílení, sdílení přes DM, sdílení zkopírováním odkazu | **Tři samostatné signály sdílení** – soukromé sdílení je modelováno výslovně, ne slité do jednoho |
| Kvalitní zhlédnutí videa | Počítá se jen tehdy, když délka videa překročí minimální hranici (`MIN_VIDEO_DURATION_MS`); krátké klipy získají nulový kredit za video |
| Doba setrvání (dvě podoby) | Čas strávený čtením se boduje jako překročení hranice i jako spojitý čas |
| Rozbalení fotky | Klepnutí pro zvětšení obrázku |
| Začít sledovat autora | Post, který z diváka udělá sledujícího, získává vlastní signál |
| Nezajímá mě / ztlumit / blokovat / nahlásit | **Záporné váhy** – model předpovídá i tyto akce a odečítají se od tvého skóre |

## 10 pravidel

1. **Začni konkrétním tvrzením v prvních 8 slovech.** [uváděno] Doba setrvání se boduje dvěma způsoby [ověřeno] a odscrollování ji zabíjí. Nerozjížděj se – háček *je* post.

2. **Mezi původními posty počkej ~60 minut.** [uváděné číslo] Bodovač rozmanitosti autorů je ověřený: v rámci jedné odpovědi feedu dostane každý další post stejného autora snížené skóre. Nahuštěné posty si navzájem kanibalizují dosah.

3. **Téma pojmenuj v prvních 10 slovech.** [uváděno] Výběr kandidátů podle témat i doplňování sledovaných témat jsou v pipeline ověřené – algoritmus směruje posty sledujícím témat, ale jen když pozná, o jaké téma jde. Vágní úvahy se nikam nenasměrují.

4. **Piš kvůli přeposlání v DM, ne kvůli lajku.** [ověřená struktura; relativní váha uváděná] Sdílení přes DM je samostatně bodovaný signál. Test pro každý post: „poslal by to někdo kamarádovi?“ porazí „dal by tomu někdo lajk?“

5. **Quote tweety se počítají dvakrát.** [ověřená struktura] Zapojení u citace a proklik na citovaný post jsou samostatné členy. Citace s přidaným vhledem porazí prostý repost – pro obě strany.

6. **Piš kvůli novému sledování.** [ověřená struktura] Začít sledovat autora je samostatný signál. Posty, při kterých si cizí člověk pomyslí „chci od toho víc“, porazí posty, při kterých si pomyslí „ha, hezký“.

7. **Vzbuď takovou zvědavost, aby lidé klikli na tvůj profil.** [ověřená struktura] Kliky na profil se bodují. To je mechanický argument pro silné bio a připnutý post: algoritmus odměňuje posty, které klik vyvolají, a tvůj profil ho konvertuje.

8. **Jmenuj konkrétní věci.** [ověřený mechanismus] Ze dvou důvodů: konkrétnost umožňuje směrování podle témat (pravidlo 3) a filtr ztlumených klíčových slov odstraňuje posty *před bodováním* – obecné fráze lovící zapojení bývají často ztlumené; konkrétní podstatná jména („Claude“, „Stripe“) zřídka.

9. **Video musí překonat minimální délku – a mít titulky.** [ověřený mechanismus; ~8 s uváděno] Váha kvalitního zhlédnutí videa platí jen nad `MIN_VIDEO_DURATION_MS`. Pod hranicí video nezíská žádný kredit za video. Titulky slouží signálům doby setrvání (většina sledování je bez zvuku).

10. **Prvních 30 minut buď k dispozici.** [uváděno] Rané odpovědi se násobí: každá odpověď, na kterou zareaguješ, je nová událost zapojení a řetězce odpovědí živí signály doby setrvání a konverzace. Postuj, když můžeš zůstat, ne když se spustí plánovač.

## Co zabíjí dosah [ověřeno]

- **Ztlumená klíčová slova** – odfiltrují se ještě před bodováním. Spamové fráze v CTA a slovník vyvolávající vztek bývají hojně ztlumené.
- **Předpovězené negativní akce** – pokud tvůj post svým vzorcem připomíná obsah, který lidé blokují, ztlumují nebo u něj klikají na „nezajímá mě“, je penalizován *dřív, než kdokoli něco udělá*. Lovení zapojení lidi jen neotravuje; je to modelovaný negativní signál.
- **Dávky postů** – snižování skóre kvůli rozmanitosti autorů (pravidlo 2). Tvůj druhý post během hodiny startuje s handicapem.
- **Už viděný obsah** – rychlé opakované publikování stejného obsahu narazí na filtry dříve viděného/doručeného. Evergreen reprízy potřebují rozestupy.

## Upozornění

- **Váhy nejsou zveřejněné.** Tvrzení typu „sdílení má hodnotu N× lajků“ jsou odvozená, ne ze zdroje. Bezpečný závěr je, které chování se boduje *vůbec* – a že soukromá sdílení, nová sledování, kliky na profil a doba setrvání mají každé samostatnou váhu.
- **Tohle rychle stárne.** Repozitář dostává aktualizovaná vydání; pokud to čteš dlouho po květnu 2026, než budeš čísla brát jako aktuální, zkontroluj změny v [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm).
- **Tato pravidla jsou specifická pro X.** Obecné principy (háček brzy, konkrétnost, přítomnost u odpovědí) platí i na jiných platformách; mechaniky (60minutové rozestupy, dvojí započtení citací, minimální délka videa) ne.
