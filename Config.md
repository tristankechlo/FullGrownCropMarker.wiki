# Config
With the config you can configure how the markers appear over the crops.  
There are two parts of the config:  
 - defaultOptions: options are applied to all crops that do not have a override
 - overrides: allows to define special options only related to a single crop
After you changed the config you need to reload the config with the command `/crop_marker config reload` or restart the game.

## Location
The config can be found here `./minecraft/config/crop_marker.json`  
You can edit the config with any text editor. One with syntax highlighting for json is recommended.  
You can check if the config has a valid json-syntax with [this website](https://jsonlint.com).

## Structure
### Default Options
The options defined here are applied to all crops that are not defined in the Overrides section.

### Overrides
Allows to define special options only related to a single crop.  
Possible keys for the overrides can be found [here](https://github.com/tristankechlo/FullGrownCropMarker/wiki/Known-IDs)

## Config Values
All values of the config are objects that define how the marker looks ingame.  
example:  
```json
{
	"offset": 0,
	"animated": false,
	"position": "top",
	"color": "green"
}
```
 - offset: allows to offset the marker on the y-axis
 - animated: whether or not the marker is animated (not yet implemented)
 - position: the position relative to the crop where the marker appears
     - possible values: `top` or `none`
 - color: the color the marker will have
     - possible values: `green`, `red`, `blue`, `yellow`, `orange`, `purple`

## Default Config
the default config look like this  
```json
{
	"defaultOptions": {
		"offset": 0,
		"animated": false,
		"position": "top",
		"color": "green"
	},
	"overrides": {
		"minecraft:block/beetroots_stage3": {
			"offset": -4,
			"animated": false,
			"position": "top",
			"color": "red"
		},
		"minecraft:block/nether_wart_stage2": {
			"offset": -1,
			"animated": false,
			"position": "top",
			"color": "red"
		},
		"minecraft:block/carrots_stage3": {
			"offset": -2,
			"animated": false,
			"position": "top",
			"color": "orange"
		},
		"minecraft:block/potatoes_stage3": {
			"offset": 1,
			"animated": false,
			"position": "top",
			"color": "green"
		},
		"minecraft:block/wheat_stage7": {
			"offset": 1,
			"animated": false,
			"position": "top",
			"color": "yellow"
		}
	}
}
```