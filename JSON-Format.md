# Overview
Most resources in the game have their animations, textures, behavior and more loaded through the usage of JSON files. These can be found everywhere, from something as basic as a Super Mushroom, to Mario himself. This page aims to serve as a guide to the format of these files, the purposes they serve, and showcase examples of what they can accomplish.
***
## Root Keys
JSON files are split up into root keys. Root keys determine certain aspects of an object's behavior, with each one serving a different purpose. Below is a list of all of them:

### `animations`
Used to define the various animations the entity can use. The player specifically has a few extra animations, which can be optionally added into the json file, however they are purely optional, and the player will use other animations if the optional animation in question, isnt available.

_Example:_
```
"animations": {
	"Move": {
		"frames": [
			[
				64.0,
				0.0,
				32.0,
				32.0
			],
			[
				128.0,
				0.0,
				32.0,
				32.0
			],
			[
				96.0,
				0.0,
				32.0,
				32.0
			]
		],
		"speed": 5.0,
		"loop": true
	}
}
```
This example is being used in the context of the player, and adds an animation for the animation key "Move", with 3 frames determining what sections of its spritesheet to use for the animation, sets the frame speed to 5.0, and enables the animation to loop.

More information can be found SOMEWHERE. (WIP)

### `properties`
Used on a global scale to modify any variable inside an entity's script, such as an enemy's capability to turn its sprite based on its direction, and even gameplay modifiers like the game's current state.

_Example:_
```
"properties": {
	"can_air_turn": true,
	"JUMP_HEIGHT": 500
}
```
This example is being used in the context of a player character, and allows the player sprite to turn while in the air, along with overtuning the player's jump height to let them jump incredibly high.

You can view the variables through the [source code](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public) for SMB1R to find properties you can modify.

### `variations`
Used to define the different variations and styles used by sprites, determining important values such as the source image that an object will use for its texture.

_Example:_
```
"variations": {
	"Overworld": { "source": "Goomba.png", "rect": [0, 0, 48, 16] },
	"Underground": { "source": "Goomba.png", "rect": [48, 0, 48, 16] },
	"Castle": { "source": "Goomba.png", "rect": [96, 0, 48, 16] }
}
```
This example is being used in the context of the Goomba, and will use different sections of the Goomba's spritesheet depending on if the player is in an Overworld, Underground or Castle level.

There are many different variations to choose from, and a full list can be found on the page for [Variation Keys](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Variation-Keys).

> **IMPORTANT:** All JSON files _REQUIRE_ a variations root key, otherwise the game will not know where to look for its target asset!