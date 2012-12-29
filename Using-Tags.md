## Existing Tags
* [``!query``](#query)
* [``!getitems``](#getitems)
* [``!include``] (#include)

<a name="query" />
### ``!query``

#### Parameters

``!query`` expects an associative array or mapping with the following keys:

Key Name | Description
-------- | -----------
``model`` | The name of the **model** (not table, see [world.py](/darvid/trine/tree/master/trine/models/world.py)) to query
``what`` | The column or list of columns to select
``where`` | a mapping of columns/comparison strings for the ``WHERE`` clause of the statement

#### Example
```yml
npc:
  - method: UPDATE
    where:
        name: [Braindeadly, Hunter Trainer]
    name: Braindeadly
    subname: Hunter Trainer
    npcflag: [GOSSIP, TRAINER, VENDOR]
    items: !query
        model: item
        what: entry
        where:
            name: Glyph of %
            AllowableClass: HUNTER
```

The above example produces the following SQL:

```
UPDATE creature_template SET name='Braindeadly', npcflag=145, subname='Hunter Trainer' WHERE creature_template.name = 'Braindeadly' OR creature_template.name = 'Hunter Trainer';
DELETE FROM npc_vendor WHERE npc_vendor.entry = 26325;
INSERT INTO npc_vendor (`ExtendedCost`, entry, incrtime, item, maxcount, slot) VALUES (0, 26325, 0, 42897, 0, 0);
...
```

<a name="getitems" />
### ``!getitems``
This tag is basically shorthand for ``!query {model: item_template, what: entry, where: { ... }}``.

#### Parameters
Key Name | Description
-------- | -----------
*Valid ``item_template`` column name* | Valid comparison string *(see [[Comparison and Logical Operators]])*.

#### Example
```yml
npc:
  - method: MERGE
    # Kalecgos, human form
    merge-from: {entry: 38017}
    entry: 50004
    name: Kalecgos
    subname: Relentless Offsets
    npcflag: VENDOR
    items:
      - !getitems {name: Relentless Gladiator's Cuffs %}
      - !getitems {name: Relentless Gladiator's Cord %}
      - !getitems {name: Relentless Gladiator's Treads %}
      - !getitems {name: Relentless Gladiator's Armwraps %}
      - !getitems {name: Relentless Gladiator's Belt %}
      - !getitems {name: Relentless Gladiator's Boots %}
      - !getitems {name: Relentless Gladiator's Bracers %}
      - !getitems {name: Relentless Gladiator's Girdle %}
      - !getitems {name: Relentless Gladiator's Greaves %}
      - !getitems {name: Relentless Gladiator's Wristguards %}
      - !getitems {name: Relentless Gladiator's Waistguard %}
      - !getitems {name: Relentless Gladiator's Sabatons %}
      - !getitems {name: Relentless Gladiator's Pendant of %}
      - !getitems {name: Relentless Gladiator's Band of %}
      - !getitems {name: Relentless Gladiator's Cloak of %}
      - !getitems {name: Relentless Gladiator's Idol of %}
      - !getitems {name: Relentless Gladiator's Libram of %}
      - !getitems {name: Relentless Gladiator's Totem of %}
      - !getitems {name: Relentless Gladiator's Sigil of %}
      # Medallion of the Horde, iLvL 226
      - 42126
      # Medallion of the Alliance, iLvL 226
      - 42124
```

The above example populates a vendor with all season 7 offsets (back, wrist, waist, feet, and totem/idol/sigil slot items) and PVP trinkets.

<a name="include" />
### ``!include``

#### Parameters
A single string with the relative (to the current file) path to a valid YAML document.

#### Example
```yml
--- # vendors.yml
item:
  - comment: make PVE weapons free
    method: UPDATE
    where: {name: !include "itemlists/pve_weapons.yml"}
--- # pve-weapons.yml
- Anguish
- Archon Glaive
- Ardent Guard
- Argent Resolve
- Attrition
- ...
```