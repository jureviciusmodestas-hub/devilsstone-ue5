# Devil's Stone — Unreal Engine 5 port

Visiškai atskiras projektas nuo `devilsstone-site`/`devilsstone` (originalas) ir
`devilsstone2` (three.js 3D prototipas). Turinys (NPC, pastatai, priešai,
objektai, proporcijos) kopijuojamas 1:1 iš originalo — čia keičiasi tik
variklis ir vizualas, ne žaidimo dizainas.

## Struktūra

```
DevilsStone.uproject      — atidaryk šį su Unreal Engine 5 (patikrink/pakeisk
                             "EngineAssociation" faile, jei turi kitą UE5 versiją)
Config/                    — variklio nustatymai (kol kas tušti, UE pats užpildys)
Content/
  Maps/                    — čia bus pagrindinis lygis (kaimelis + apylinkės)
  Blueprints/
    Characters/            — žaidėjo personažas, kamera/judėjimas
    NPC/                   — NPC Blueprint'ai (naudos DataTables/NPCs.csv)
    Monsters/              — priešų Blueprint'ai (naudos ZoneMonsters_*.csv)
    World/                 — pastatų/objektų spawn'inimo logika
    UI/                    — HUD
  DataTables/               — čia importuosi žemiau aprašytus CSV failus kaip
                             UE5 DataTable assets
Source/DevilsStone/        — C++ modulio vieta (kol kas tuščia; pradėsim nuo
                             Blueprint'ų, C++ pridėsim, kai/jei reikės)
Data/                       — ŽALIAVINIAI duomenys (CSV/JSON), paruošti importui
```

## Data/ failai — ką jie reiškia ir kaip naudoti

Visos koordinatės (`TileX`, `TileY`) yra **originalaus žaidimo** laukelio
(tile) koordinatės, tiksliai tokios, kokios yra `game.html` šaltinyje —
NIEKAS neišgalvota. `WorldTransform.json` aprašo, kaip jas paversti į realias
Unreal pasaulio koordinates (ta pati formulė, kuri jau patikrinta ir veikia
three.js versijoje — kaimelis "gražiai" išsidėstęs, be susikirtimų):

```
WorldX = (TileX - townOffsetTileX) * villageScale * UNIT_SCALE
WorldY = (TileY - townOffsetTileY) * villageScale * UNIT_SCALE
```

`UNIT_SCALE` — tai vienintelis dalykas, kurį reikės pasirinkti UE5 pusėje
(kiek Unreal centimetrų atitinka vieną "ištemptą" laukelį), priklausomai nuo
to, kokio dydžio bus tavo personažo/pastatų 3D modeliai. Rekomenduoju pradėti
nuo `UNIT_SCALE = 200` (t.y. 2 metrai per vienetą) ir koreguoti pagal akį,
kai pastatai/NPC jau bus scenoje.

### Failai (importuok kaip DataTable Unreal Editor'yje: Content Browser →
Import → pasirink CSV → DataTable → susikurk/pasirink atitinkamą Struct)

- **`NPCs.csv`** — 20 NPC (patikrinta, kad kiekis sutampa su originalu).
  Stulpeliai: vardas LT/EN, rolė LT/EN, pozicija, `Shop` (parduotuvės/tipo
  raktas iš originalo), `Approx` (`true`, jei originale pozicija buvo rasta
  per `findSpot()` paieškos funkciją, ne fiksuota — tai nereiškia netikslumo,
  tik kad šaltinis pats naudoja apytikslę vietą), `Statue` (pažymi Legendų
  statulą, kuri nėra gyvas NPC).
- **`Buildings.csv`** — 9 pastatai (irgi patikrintas kiekis). Stulpeliai:
  pozicija, plotis/gylis laukeliais, stogo spalvos, `Sign` (parduotuvės
  ženklas originale — pastebėk: siuvėjo pastatas turi ženklą, bet originale
  jam NĖRA priskirto NPC — tai šaltinio ypatybė, ne klaida), vizualinės
  vėliavėlės (dviaukštis, šiaudinis stogas, bokštas, rąstinės sienos,
  kaminas, gandralizdis).
- **`Landmarks.csv`** — fontanas, šulinio svertas (shadoof), šventykla.
- **`WorldObjects.csv`** — 108 objektai: fakelai (kaimelio, tako, girininko
  trobelės), statinės, tvoros stulpeliai. `Subset` sako, kuriai pogrupei jie
  priklauso (naudinga filtravimui/LOD).
- **`ZoneMonsters_SpiderWoods.csv`** — pirmoji priešų zona (Vorų giria), kuri
  prasideda iškart už kaimelio ribų ir tęsiasi iki 70 laukelių atstumu nuo
  centro. 65 vorai + 30 lapės, kiekiai tikslūs iš originalo `populate()`
  funkcijos. **Tik vizualo/spawn duomenys** — kovos sistemos (HP, žala,
  patirtis) dar nėra, tai kitas etapas.

## Kas toliau (planas, originalo tvarka)

1. Importuoti šiuos CSV kaip DataTables, susikurti atitinkamus Struct'us.
2. Pastatyti kamerą/judėjimą (WoW stiliaus — logika jau žinoma iš three.js
   versijos, tiesiog perrašoma Blueprint/C++ kalba).
3. Spawn'inti kaimelio pastatus/NPC/objektus iš DataTables.
4. Spawn'inti Vorų girios priešus (vizualiai).
5. Tolimesnės zonos ta pačia tvarka kaip originale: Vilkų slėnis → Goblinų
   dykros → Golemų uolos → Demonų žemės, taip pat takas, girininko trobelė,
   ir vėliau tolimesnės (Dausos/Realm, Užmaršties žemės, Dievų zona, Arena,
   požemiai) — kiekviena duomenų forma identiška šiam pavyzdžiui.
6. Kovos sistema, inventorius, lygių kėlimas ir t.t. — kai pasaulis stovės.
