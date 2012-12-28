*Methods* in **Trine** are flags which basically determine which SQL verb (``INSERT`` or ``UPDATE``) is used to manipulate entities in the database. The current **method** options are:

* [``CREATE``](#create) - performs an ``INSERT`` (or ``UPDATE`` if the row already exists)
* [``UPDATE``](#update) - performs an ``UPDATE`` on an existing row, based on a **where** mapping
* [``MERGE``](#merge) - copies all columns from an existing row (found with a **merge-from** mapping) into a new row, with optional overridden columns

<a name="create"/>
## CREATE
The default method for all models (or sub-mappings within a YAML document) is **CREATE**, which performs a SQL ``INSERT`` query. While it goes without saying that any identifiers which are primary keys in your model are expected to be unique, **Trine** automatically detects if a matching entry exists in the database and ``UPDATE``s it with your model if it does. Note that this only works reliably for tables with a *single* primary key, and the **UPDATE** method should be used if you want to actually update existing DB entries from the start.

### Example
```yml
---
QuestTemplate:
  - Id: 30000
    Title: This is an example quest
    Objectives: Do absolutely nothing at all.
    Details: Do nothing, and then proceed to not do anything, and then talk to Somebody.
    OfferRewardText: Congratulations, $n, on not doing anything!
```

As you can see, ``method: CREATE`` is not required, and the above model will be created if an entry with ``Id == 30000`` doesn't already exist, otherwise it will be updated ``WHERE `QuestTemplate`.Id == 30000``.

<a name="update"/>
## UPDATE
Unsurprisingly, the **UPDATE** method indicates that the SQL ``UPDATE`` verb be used to modify an existing entry in the database, based on a **where** sub-mapping. This **where** mapping simply reads keys/values as *column names/constraint values* for a given DB row. Everything else in the model is used to update that particular row.

### Example
```yml
---
npc:
  - method: UPDATE
    where:
      name: Drunken Northsea Pirate
    subname: Gems
    npcflag: VENDOR
    items:
      - !getitems {name: "/^[[:alpha:]]+ Earthsiege Diamond/"}
      - !getitems {name: "/^[[:alpha:]]+ Skyflare Diamond/"}
      - !getitems {name: "/^[[:alpha:]]+ Cardinal Ruby/"}
      - !getitems {name: "/^[[:alpha:]]+ Ametrine/"}
      - !getitems {name: "/^[[:alpha:]]+ King's Amber/"}
      - !getitems {name: "/^[[:alpha:]]+ Eye of Zul$/"}
      - !getitems {name: "/^[[:alpha:]]+ Majestic Zircon/"}
      - !getitems {name: "/^[[:alpha:]]+ Dreadstone/"}
      - !getitems {name: "/^[[:alpha:]]+ Dragon's Eye/", ItemLevel: 80}
      - Nightmare Tear
```

The above example finds a ``creature_template`` (``npc`` is an alias for ``creature_template``) where ``name == 'Drunken Northsea Pirate'`` and updates it with the subname and npcflag given in the model, and then populates ``npc_vendor`` with the items in the ``items`` mapping.

<a name="merge"/>
## MERGE
**MERGE** is probably one of the most, if not *the* most useful method available to **Trine** users. It basically allows you to use an existing row as a template for creating a completely new row in a given table. It requires that you specify a **merge-from** key, which is essentially a **where** mapping for finding the table row which is to be used as a template. **MERGE** also requires that a new, unique primary key be specified in the model, for obvious reasons.

The easiest way to understand **MERGE** is by an example.

### Example
```yml
---
npc:
  - method: MERGE
    merge-from: {name: High Tinker Mekkatorque}
    entry: 50000
    name: High Tinker Caistabane
    subname: Profession Trainer
    npcflag: GOSSIP
    ScriptName: profession_vendor
```
The above copies everything from the ``creature_template`` entry where ``name == 'High Tinker Mekkatorque'``, and then creates a new row with the ``entry`` PK as ``50000`` with the template data (from *High Tinker Mekkatorque*) as values overridden by the columns from the model (``name``, ``subname``, ``npcflag``, ``ScriptName``).