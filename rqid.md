The RQG System manages content in different languages using the RQG System ID or "rqid".  Currently items have "rqid", "rqidPriority", and "rqidLang" properties.  Other entity types store this information using the same property names in the Foundry "flags" object under the "rqg" scope. 

When a macro, module, or internal RQG system code, needs a specific entity, for example a Broadsword or the journal entry describing dwarves, it can call `await game.system.api.rqid.fromRqid("i.weapon-broadsword", "es")`, where the first parameter is the invariant rqid, and the second parameter is the requested language code.  If you do not include a language code, it will return the English language version of the item.  

First the system looks for entities the user has created or imported into the world that have the same rqid and have an "rqidLang" with a value matching the parameter.  If it finds any entities, it will return the one with the highest priority.  In this way the Game Master can import items and "override" the system.

If the system does not find any matching entities in the world, it will look through all the compendia for entities that have a matching rqid and "rqidLang", and it will return the one with the highest priority.  This allows later RQG content packs to override older information.

