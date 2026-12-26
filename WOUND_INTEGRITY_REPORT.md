# Wound Integrity Audit

## Audit summary

- JSON files scanned: 7704
- Parsed JSON values: 7697
- Trailing commas removed: 0
- Multi-object JSON files: 0
- Empty JSON files: 0
- JSON parsing failures: 7
- Wound definitions found: 56
- Unique wound IDs: 56
- Duplicate wound IDs: 0
- Invalid field values: 0
- Missing references: 0
- Inheritance errors: 0

## Multi-object JSON files

These files contain multiple parsed top-level JSON values. They are not automatically considered malformed.

No multi-object JSON files detected.

## Empty JSON files

No empty JSON files detected.

## JSON parsing failures

- `extracted/com.cleverraven.cataclysmdda.experimental/files/data/mods/Secronom-Zombies-0.I_v5/secronom/Modification_Files/Maps/Flesh/flesh_city.json`: Expecting value at line 6188, column 1; near: '[ "t_secro_sidewalk_flesh", 250 ], [ "t_sidewalk", 1000 ] ]\\n      }\\n    }\\n  }\\n]\\ns_flesh", 150 ],\\n          [ "t_grass", 600 ],\\n          [ "t_secro_shrub_flesh"'
- `extracted/com.cleverraven.cataclysmdda.experimental/files/data/mods/Secronom-Zombies-0.I_v5/secronom/Modification_Files/Monsters/Crimson Horrors/Wildlife/Flesh_bird.json`: Expecting value at line 1006, column 2; near: '": ["NO_BREED"]\\n    },\\n    "fear_triggers": [],\\n    "placate_triggers": []\\n  }\\n]le": true,\\n    "extend": { "species": [ "SFLESH" ], "flags": [ "NO_BREED" ] },\\n '
- `extracted/com.cleverraven.cataclysmdda.experimental/files/data/mods/Secronom-Zombies-0.I_v5/secronom/Modification_Files/Monsters/Crimson Horrors/Wildlife/Flesh_insect_spider.json`: Expecting value at line 1635, column 2; near: '    "upgrades": false,\\n    "fear_triggers": [],\\n    "placate_triggers": []\\n  }\\n]on_sflesh_strider_nymph",\\n    "copy-from": "mon_strider_nymph",\\n    "type": "MON'
- `extracted/com.cleverraven.cataclysmdda.experimental/files/data/mods/Secronom-Zombies-0.I_v5/secronom_lore_expansion/Modification Files/Items/Armors/secro_power_armors.json`: Expecting value at line 383, column 1; near: ' "coverage": 0, "material": [ "secro_null" ], "material_thickness": 1 } ]\\n  }\\n]\\nickness": 1 } ]\\n  }\\n]\\n'
- `extracted/com.cleverraven.cataclysmdda.experimental/files/data/mods/Secronom-Zombies-0.I_v5/secronom_lore_expansion/Modification Files/NPCs/secro_npcs.json`: Expecting value at line 110, column 2; near: '": 0,\\n    "chat": "TALK_STRANGER_FRIENDLY",\\n    "faction": "secro_faction"\\n  }\\n]_fleshvessel",\\n    "name_suffix": "experimental",\\n    "class": "NC_SECRO_FLESHVE'
- `extracted/com.cleverraven.cataclysmdda.experimental/files/data/mods/Xedra_Evolved/monsters/monster_spells.json`: Expecting value at line 1065, column 5; near: 'blast",\\n    "effect": "summon",\\n    "effect_str": "mon_shifter_feral"\\n  }\\n]\\n": "blast",\\n    "effect": "summon",\\n    "effect_str": "mon_shifter_feral"\\n  }\\n]\\n'
- `extracted/com.cleverraven.cataclysmdda.experimental/files/save/Onawa/external_options.json`: Expecting value at line 1, column 1; near: '# This is saved for debugging purposes only.  Nothing in this file is ever read '

## Duplicate wound IDs

Duplicates are review findings, not automatic errors. Some mods intentionally override existing definitions.

No duplicate wound IDs found.

## Invalid field values

No invalid field formats detected.

## Missing references

No missing references detected.

## Inheritance resolution

Inheritance is resolved provisionally using the last discovered definition for duplicate IDs. This does not reproduce the complete CDDA mod loading and override order.

No inheritance errors detected.

## Upstream source inspection

Commit: `c23c7de2ad704234cb6b230686e46135b349bdce`

### `wound::get_pain`

Source: `upstream/src/wound.cpp`
Match: 1

```cpp
wound::get_pain() const
{
    return pain * ( 1 - healing_percentage() );
}
```

### `wound::healing_percentage`

Source: `upstream/src/wound.cpp`
Match: 1

```cpp
wound::healing_percentage() const
{
    return healing_progress / to_seconds<float>( healing_time );
}
```

### `bodypart::add_or_worsen_wound`

Source: `upstream/src/bodypart.cpp`
Match: 1

```cpp
bodypart::add_or_worsen_wound( const wound_type_id wd )
{
    wound wo = wound( wd );
    add_or_worsen_wound( wo );
}
```

Source: `upstream/src/bodypart.cpp`
Match: 2

```cpp
bodypart::add_or_worsen_wound( const wound &wd )
{
    const std::vector<wound_progress> &wound_progression = wd.type->wound_progression;

    // todo: move one_in( 2 ) to something more reasonable
    // maybe checking hit_size of a limb against some new wound size property?
    if( has_wound( wd.type ) && !wound_progression.empty() && one_in( 2 ) ) {
        for( const wound_progress &wdp : wound_progression ) {
            if( x_in_y( wdp.chance, 100 ) ) {

                const wound *old_wound = get_wound( wd.type );
                wound new_wound = wound( wdp.id );
                new_wound += *old_wound;

                add_msg_debug( debugmode::DF_WOUNDS,
                               "at bodypart %s, wound %s (pain %d, duration %s) progresses to wound %s (pain %d, duration %s).",
                               id.str(),
                               wd.type.str(),
                               wd.get_pain(),
                               to_string_writable( wd.get_healing_time() ),
                               new_wound.type.str(),
                               new_wound.get_pain(),
                               to_string_writable( new_wound.get_healing_time() )
                             );

                remove_wound( *old_wound );
                add_wound( new_wound );
            }
        }

    } else {

        add_msg_debug( debugmode::DF_WOUNDS,
                       "at bodypart %s, adding wound %s (pain %d, duration %s).",
                       id.str(),
                       wd.type.str(),
                       wd.get_pain(),
                       to_string_writable( wd.get_healing_time() )
                     );

        add_wound( wd );
    }
}
```

### `Character::apply_wound`

Source: `upstream/src/character_health.cpp`
Match: 1

```cpp
Character::apply_wound( bodypart_id bp, wound_type_id wd )
{
    bodypart &body_bp = body.at( bp.id() );
    body_bp.add_or_worsen_wound( wd );
    morale->on_stat_change( "perceived_pain", get_perceived_pain() );
}
```

### `Character::apply_random_wound`

Source: `upstream/src/character_health.cpp`
Match: 1

```cpp
Character::apply_random_wound( bodypart_id bp, const damage_instance &d )
{
    weighted_int_list<wound_type_id> possible_wounds;

    for( const auto &[potential_wound, wound_weight] : bp->potential_wounds ) {

        if( potential_wound.id->can_be_applied( this, potential_wound, bp, d ) ) {
            possible_wounds.add( potential_wound.id, wound_weight );
        }
    }

    if( !possible_wounds.empty() ) {
        apply_wound( bp, *possible_wounds.pick() );
    }
}
```

## Source extraction summary

- Total matching function definitions: 6

## Important limitations

- The JSON parser supports comments, trailing commas, and multiple top-level values. It is still not a complete implementation of CDDA's JSON loader.
- Empty files are reported separately from files that fail parsing.
- Duplicate wound IDs may be intentional overrides.
- Inheritance resolution uses a provisional definition order and does not reproduce CDDA's full mod loading rules.
- Field checks are structural checks, not a complete validation against CDDA's C++ schema.
- C++ extraction is lexical and may miss or misidentify definitions involving complex macros, raw strings, templates, or unusual syntax.
- Multiple extracted matches are not guaranteed to represent every overload in every build path.
- Source extraction does not prove that a runtime wound instance is valid.
- A clean report does not establish the root cause of the `wound::get_pain()` crash.
- Runtime testing is still required.
