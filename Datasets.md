## Commodities
Getting the **Gold Skull Gin** commodity in typescript.
```typescript
import { Commodities } from "@skullandbonestools/snbdata";

const goldSkullGin = Commodities.goldSkullGin; // Type Commodity could be added alternatively, is known out of context

// Object
{
  "id": "goldSkullGin",
  "rarity": "legendary",
  "category": "theHelm"
}
```

## Contracts
Getting the contract **A Pirates Deal** in typescript.
```typescript
import { Contracts } from "@skullandbonestools/snbdata";

const aPiratesDeal = Contracts.aPiratesDeal; // Type Contract could be added alternatively, is known out of context

// Object
{
  "id": "aPiratesDeal"
}
```

## Cosmetics
Getting the **A Bloody Promise** sails emblem and printing all its properties in javascript.

```javascript
import { Cosmetics } from '@skullandbonestools/snbdata';
import { Cosmetic } from '@skullandbonestools/snbdata/dist/daos/cosmetics'; // TS type

const aBloodyPromise = Cosmetics.aBloodyPromise;
Object.entries(aBloodyPromise).forEach(([key, value]) => {
  if(!value) return;
  console.log(`${key}: ${value}`);
});

// Output
id: aBloodyPromise
type: sailsEmblem
dateAdded: 2024-03-16
lastUpdated: 2024-03-30
set: ashenCorsair
obtainable: premiumEdition
```

## Events
Getting the **Dragons Regatta** event in typescript.
```typescript
import { Events } from "@skullandbonestools/snbdata";

const dragonsRegatta = Events.dragonsRegatta; // Type Contract could be added alternatively, is known out of context

// Object
{
  "id": "dragonsRegatta",
  "seasons": [ // Each season is typeof Season
    {
      "index": 2,
      "id": "chorusOfHavoc",
      "startDate": "2024-05-28T00:00:00.000Z",
      "endDate": "2024-08-21T00:00:00.000Z",
      "color": "#35BEF2"
    }
  ]
}
```

## Factions
Getting informations about the **Chorus Fleet** faction in typescript.
```typescript
import { Factions } from "@skullandbonestools/snbdata";

const chorusFleetFaction = Factions.chorusFleet;

// Object
{
  id: 'chorusFleet',
  firstAppearingSeason: Season {
    index: 2,
    id: 'chorusOfHavoc',
    startDate: 2024-05-28T00:00:00.000Z,
    endDate: 2024-08-21T00:00:00.000Z,
    color: '#35BEF2'
  },
  event: undefined,
  dateAdded: 2025-05-23T00:00:00.000Z,
  lastUpdated: 2025-05-23T00:00:00.000Z
}
```

## Items
Getting the **Heydens Guard** armor and printing all its properties in typescript.

```typescript
import { Items } from "@skullandbonestools/snbdata";
import { Item } from "@skullandbonestools/snbdata/dist/daos/items";

const heydensGuard:Item = Items["heydensGuard"]; // Can also be accessed like this instead of Items.heydensGuard
// List all damage mitigations
Object.entries(heydensGuard.damageMitigation).forEach(([key, value]) => {
    if(!value) return;
    console.log(`Mitigation - ${key}: ${value}`);
});

// Values can also be accessed directly
console.log("Armor: %s", heydensGuard.armor);

// Output
Mitigation - flooding: 0.1
Mitigation - fire: 0.4
Mitigation - electric: 0.1
Armor:  1150
```

## Materials
Getting the required materials for **Orca Intricate Apparatus** in javascript.

```javascript
import { Materials } from "@skullandbonestools/snbdata";

// Only check required materials not their amount
Materials.orcaIntricateApparatus.required.keys().forEach(material => {
  console.log("Id: %s - Required: %s", material.id, material.required?.keys().map((m) => m.id).toArray().join(", "));
});

// Output
Id: orcasMechanism - Required: undefined // undefined as orcasMechanism has no required/raw material
Id: torsionSpring - Required: planetaryGearset, woodPitch
Id: planetaryGearset - Required: cogwheel
Id: woodPitch - Required: woodTar
```

## Modifications
Getting all **Special** grade modifications in typescript.
```typescript
import { Modifications } from "@skullandbonestools/snbdata";

const specialMods = Object.values(Modifications) // Type Modification could be added alternatively, is known out of context
        .filter((mod) => mod.grade === "special")
        .map((mod) => mod.id); 

// Array
[
  "secondStorm",
  "overflow",
  "sailRipper",
  "winningStreak",
  "deadlyStrike",
  "highPressure",
  "longArm",
  "providence",
  "jointSupply",
  "preemptiveDefence",
  "empower",
  "longArmRepair",
  "winningStreakRepair"
]
```

## Seasons
Getting the current **Season** in typescript.
```typescript
import { Seasons } from "@skullandbonestools/snbdata";

const currentDate = new Date();
const currentSeason = Object.values(Seasons) // Type Season could be added alternatively, is known out of context
    .findLast((season) => currentDate > season.startDate);

// Object
{
  "index": 5,
  "id": "ascentIntoChaos",
  "startDate": "2025-04-15T00:00:00.000Z",
  "endDate": "2025-07-14T00:00:00.000Z",
  "color": "#f06e1d"
}
```

## Regions & Territories
Getting the **East Indies** region and its corresponding territories in typescript.
```typescript
import { Regions, Territories } from "@skullandbonestools/snbdata";

const region = Regions.eastIndies;
const eastIndiesTerritories = Object.values(Territories)
  .filter(territory => territory.region === region)
  .map(territory => territory.id);

// Region
{
  id: 'eastIndies',
  factions: [
    Faction {
      id: 'dutchMerchantCompany',
      firstAppearingSeason: [Season],
      event: undefined,
      dateAdded: 2025-05-23T00:00:00.000Z,
      lastUpdated: 2025-05-23T00:00:00.000Z
    },
    Faction {
      id: 'dominionOfRempah',
      firstAppearingSeason: [Season],
      event: undefined,
      dateAdded: 2025-05-23T00:00:00.000Z,
      lastUpdated: 2025-05-23T00:00:00.000Z
    }
  ],
  dateAdded: 2025-09-24T00:00:00.000Z,
  lastUpdated: 2025-09-24T00:00:00.000Z
}

// Territories
[
  'panyarJungle',      'deltaOfSain',
  'patamyarMountains', 'sunyOutskirts',
  'berukSea',          'chichomneahJungle',
  'deltaOfMe',         'kaongkangCoast',
  'gulfOfNakh',        'harimauPeninsula',
  'fortHarimau',       'telokPenjarah',
  'straitOfHarimau',   'pemburuIslands',
  'zamrud',            'easternGateSea',
  'nilamSea',          'logamHighlands',
  'musonStrait',       'hutanRainforest',
  'hutanHighlands',    'trisulaSea',
  'nagaSea',           'cendonoStrait',
  'trisulaCoast',      'nagaCoast',
  'spiceIslands',      'ringOfFire'
]
```

## Sets
Getting the first player cosmetic set in typescript.
```typescript
import { Sets } from "@skullandbonestools/snbdata";

const firstPlayerSet = Object.values(Sets)
    .find((set) => set.type === "player");

// Object
{
  "id": "suaveSeadog",
  "type": "player"
}
```

## Ships
Getting the season the **Barque** in typescript.

```typescript
import { Ships } from "@skullandbonestools/snbdata";
import { Season } from '@skullandbonestools/snbdata/dist/daos/seasons';

const season:Season = Ships.barque.season; // Retrieves the season object for the barque
console.log(season.id); // Returns ragingTides
```

## World Events
Getting the **Glory Adorned** world event in typescript.
```typescript
import { WorldEvents } from "@skullandbonestools/snbdata";

const gloryAdorned = WorldEvents.gloryAdorned; // Type WorldEvent could be added alternatively, is known out of context

// Object
{
  "id": "gloryAdorned"
}
```