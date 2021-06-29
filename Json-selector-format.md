# Json selector format (for 1.17+)

## Root
this is the root of the json document

| field   | type     | comment                       |
| ------- | -------- | ----------------------------- |
| root    | selector | the main selector             |
| version | integer  | current version of the format |

## Selectors

### Constant

this is the leaf of the selectors tree

| field      | type       | comment                           |
| ---------- | ---------- | --------------------------------- |
| type       | string     | "varied-mobs:constant"            |
| identifier | identifier | the identifier to use as a result |


### Range

This will select the first options whose all predicates matches. An option with no predicates will always match.

An incomplete list of options (i.e. does not cover all possible options) will result in undefined behaviour.

| field      | type          | comment                              |
| ---------- | ------------- | ------------------------------------ |
| type       | string        | "varied-mobs:range"                  |
| when       | valueProp     | the numeric value used to select     |
| options    | [rangeOption] | the available options to choose from |


#### Range Option

| field        | type          | comment                                                    |
| ------------ | ------------- | ---------------------------------------------------------- |
| above        | number?       | true when the value is larger than this field              |
| aboveOrEqual | number?       | true when the value is larger than or equal to this field  |
| below        | number?       | true when the value is smaller than this field             |
| belowOrEqual | number?       | true when the value is smaller than or equal to this field |
| then         | selector      | if this option is selected then this selector will be used |


### String

This will select the first options whose all predicates matches. An option with no predicates will always match.

An incomplete list of options (i.e. does not cover all possible options) will result in undefined behaviour.

| field      | type           | comment                              |
| ---------- | -------------- | ------------------------------------ |
| type       | string         | "varied-mobs:string"                 |
| when       | stringProp     | the string value used to select      |
| options    | [stringOption] | the available options to choose from |


#### String Option

| field                 | type          | comment                                                        |
| --------------------- | ------------- | -------------------------------------------------------------- |
| matchExactly          | string?       | true when the value is equal to this field                     |
| containPattern        | regex?        | true when the value contains the pattern in this field         |
| doesNotMatchExactly   | string?       | true when the value is not equal to this field                 |
| doesNotContainPattern | regex?        | true when the value does not contain the pattern in this field |
| then                  | selector      | if this option is selected then this selector will be used     |


### If

if the prop `if` evaluates to true then the `then` selector will be used, otherwise the `else` will be used.

| field      | type           | comment                               |
| ---------- | -------------- | ------------------------------------- |
| type       | string         | "varied-mobs:if"                      |
| if         | boolProp       | the boolean value used to select      |
| then       | selector       | selector to use if the value is true  |
| else       | selector       | selector to use if the value is false |

## Props

### Bool Selectors

#### Bee Has Flower

| field      | type           | comment                                    |
| ---------- | -------------- | ------------------------------------------ |
| type       | string         | "varied-mobs:bee_has_flower"               |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns true when the bee has a flower

#### Bee Has Nest

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:bee_has_nest"                  |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns true when the bee has a nest

#### Bee has stung

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:bee_has_stung"                 |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns true after the bee has stung

#### Fox is sitting 

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:fox_is_sitting"                |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns true when the fox is sitting

#### Fox is sleeping 

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:fox_is_sleeping"               |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns true when the fox is sleeping

### Entity Props

#### Context

| field      | type           | comment                               |
| ---------- | -------------- | ------------------------------------- |
| type       | string         | "varied-mobs:context"                 |

returns the current entity from the context

### Item Props

#### Context

| field      | type           | comment                               |
| ---------- | -------------- | ------------------------------------- |
| type       | string         | "varied-mobs:context"                 |

returns the current item from the context

### String Props

#### Biome

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:entity_biome"                  |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns the name of the biome (e.g. "minecraft:the_void")

#### Item name

| field      | type           | comment                                    |
| ---------- | -------------- | ------------------------------------------ |
| type       | string         | "varied-mobs:item_name"                    |
| entity     | ItemSelector   | the item to inquire (defaults to context)  |

returns the user visible name of the item (e.g. "Iron Sword") or the custom name if present

NOTE: this is language dependant, if the game is set to another language you will get different results!

#### Item Type

| field      | type           | comment                                    |
| ---------- | -------------- | ------------------------------------------ |
| type       | string         | "varied-mobs:item_type"                    |
| entity     | ItemSelector   | the item to inquire (defaults to context)  |

returns the type of the item (e.g "minecraft:iron_sword")

#### Name

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:entity_name"                   |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

retuns the name of the entity (e.g. "Zombie") or the custom name if present

NOTE: this is language dependant, if the game is set to another language you will get different results!

### Value

#### Bee Anger

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:bee_anger"                     |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns the anger of the bee in ticks (how many ticks of anger left)

lower bound is 0 (inclusive)

#### Fire Ticks

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:entity_fire_ticks"             |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

retuns the fire ticks of the entity

lower bound is 0 (inclusive)

#### Freeze Ticks

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:entity_frozen_ticks"           |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

retuns the freeze ticks of the entity

lower bound is 0 (inclusive)

#### Entity health

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:entity_health"                 |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns the health of the entity

NOTE: there is no upper bound, lower bound is 0 (inclusive)

#### Entity pitch

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:entity_pitch"                  |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns the pitch of the entity

TODO: bounds

#### Entity random

| field      | type           | comment                                      |
| ---------- | -------------- | -------------------------------------------- |
| type       | string         | "varied-mobs:entity_random"                  |
| min        | number         | the minimum value to generate (inclusive)    |
| max        | number         | the maximum value to generate (exclusive)    |
| seed       | number         | a different seed will give different results |
| entity     | EntitySelector | the entity to inquire (defaults to context)  |

Returns a rangom number between `min` (inclusive) and `max` (exclusive)

this will always generate the same value for the same entity with the same seed

if missing they default to 0 for min and 1 for max

#### Entity x

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:entity_x"                      |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns the position of the entity on the x coordinate

#### Entity yaw

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:entity_yaw"                    |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns the yaw of the entity
TODO: bounds

#### Entity y

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:entity_y"                      |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns the position of the entity on the y coordinate

NOTE: there is no upper or lower bound for entities for their position. Don't assume that the maximum y is 256

#### Entity z

| field      | type           | comment                                     |
| ---------- | -------------- | ------------------------------------------- |
| type       | string         | "varied-mobs:entity_z"                      |
| entity     | EntitySelector | the entity to inquire (defaults to context) |

returns the position of the entity on the z coordinate
