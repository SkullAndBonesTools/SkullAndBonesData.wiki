## Commodities


## Contracts


## Cosmetics


## Events


## Cosmetics / Items
Getting the `aBloodyPromise` sails emblem and printing all its properties. The same example could be used for an item like `divineThunder` by using the `Items` object.

```javascript
import { Cosmetics, Items } from '@skullandbonestools/snbdata';
import { Cosmetic } from '@skullandbonestools/snbdata/dist/daos/cosmetics'; //TS type

const aBloodyPromise = Cosmetics.aBloodyPromise; // Works the same for items e.g. Items.heydensGuard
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