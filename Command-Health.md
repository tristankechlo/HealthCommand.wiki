Syntax and arguments as of modversion: `1.5.0` or higher

## /health add

### Syntax

`/health add <targets> <amount> [<updateMaxHealth>]`

### Description

Adds the specified amount of health to the target(s).  
If the `updateMaxHealth` argument is set to true, it will also update the maximum health of the target(s) to match the new health value.

### Arguments

targets:
- required
- type: Vanilla [Target selector](https://minecraft.wiki/w/Target_selectors)

amount:
- required
- type: float
- can be positive and negative

updateMaxHealth:
- optional
- type: boolean

## /health set

### Syntax

`/health set <targets> <health> [<updateMaxHealth>]`

### Description

Sets the health of the target(s) to the specified amount.  
If the `updateMaxHealth` argument is set to true, it will also update the maximum health of the target(s) to match the new health value.

### Arguments

targets:
- required
- type: Vanilla [Target selector](https://minecraft.wiki/w/Target_selectors)

health:
- required
- type: float

updateMaxHealth:
- optional
- type: boolean

## /health get

### Syntax

`/health get <targets>`

### Description

Returns the health of the target(s).  
If only one target is selected, it will return the health of that target.

### Arguments

targets:
- required
- type: Vanilla [Target selector](https://minecraft.wiki/w/Target_selectors)

## /health reset

### Syntax

`/health reset <targets>`

### Description

Removes the health modifications of the target(s), that were added by this mod.

### Arguments

targets:
- required
- type: Vanilla [Target selector](https://minecraft.wiki/w/Target_selectors)
