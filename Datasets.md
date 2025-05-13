## Commodities


## Contracts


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
Getting the required materials for **Orca Intricate Apparatus** in Javascript.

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


## Seasons


## Sets


## Ships
Getting the season the **Barque** in typescript.

```typescript
import { Ships } from "@skullandbonestools/snbdata";
import { Season } from '@skullandbonestools/snbdata/dist/daos/seasons';

const season:Season = Ships.barque.season; // Retrieves the season object for the barque
console.log(season.id); // Returns ragingTides
```

## World Events