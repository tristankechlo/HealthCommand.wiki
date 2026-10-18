Config structure as of modversion: `1.5.0` or higher

## Location

`.minecraft/config/healthcommand.json`

## Default Config

```json
{
	"requiredPermissionLevel": 2,
	"fireLivingHealEvent": true
}
```

### requiredPermissionLevel

The permission level player need to have to execute the `/health` command.  
Number in range `[0,4]`  
Defaults to: `2`

### fireLivingHealEvent

When using the command `/health add`, and the health of an entity increases,
should the `LivingHealEvent` be fired?  
Might be useful for compatibility with other mods.  
Defaults to: `true`

## Related Commands

### /healthcommand config reset

Resets the configuration to its default values.

### /healthcommand config reload

Loads the config from the file system, and uses its values.
