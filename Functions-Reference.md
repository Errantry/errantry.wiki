# Functions
### Comment line
Add a comment to the event stack.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Comment|Yes|null|

##### Notes
* Comments are only for internal use within the editor.

### changeGamestate
Change a game state

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the game state|No|null|
|_mixed_|New value|No|null|
|_bool_|Increment|Yes|false|

##### Notes
*

### fade
Fade the screen to a color.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_float_ (0-1)|Opacity to fade to (1 is a solid color)|No|null|
|_float_|Duration of the fade in seconds (0 is instant)|No|1|
|_string_|Color of the fade, hexadecimal value as a string of 6 characters|Yes|null|

##### Notes
*

### launchDialogue
Launch a dialogue.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_int_|Dialogue ID|No|null|

##### Notes
*

### showAsset
Show an asset.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the asset|No|null|
|_bool_|If _true_, the input will not be enabled for the asset|Yes|false|

##### Notes
*

### hideAsset
Hide an asset.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the asset|No|null|

##### Notes
*

### modifyAsset
Access and modify all parameters of an asset.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the asset|No|null|
|_string_|Property of the asset|No|null|
|_mixed_|New value for the property|No|null|

##### Notes
* See [Asset properties]() for the complete list of properties.

### playAnimation
Play an animation on an asset or character.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the asset or character|No|null|
|_string_|Name of the animation|No|null|

##### Notes
*

### playFx
Play a sound effect.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the effect|No|null|

##### Notes
* See [Sound effects]() for more information.

### wait
Stop the propagation of the event stack and disable user interactions for a specific duration.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_int_|Duration of the wait in seconds|No|null|

##### Notes
*

### moveAssetTo
Move (instantly or with a tween) an asset to a new location.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_int_|Target X coordinate|No|null|
|_int_|Target Y coordinate|No|null|
|_string_|Name of the asset|No|null|
|_int_|Velocity, 0 is instant|Yes|null|

##### Notes
*

### moveCharacterTo
Move the player character to a new X coordinate with the standard walking speed.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_int_|Target X coordinate|No|null|
|_bool_|If _true_, followers will not move automatically after the character|Yes|null|

##### Notes
*

### changeQuestLog
Modify the quest log.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|_machineName_, name of the quest in the quest log object|No|null|
|_string_|Operation (see available operations below)|No|null|
|_int_|_textIndex_ (the index of the quest part, starting at 0)|Yes|null|

##### Available operations

|Operation|Purpose or effect
|-|-|
|hide|Hide the quest or quest part|
|show|Show the  quest or quest part|
|complete|Mark the  quest or quest part as completed|
|incomplete|Mark the  quest or quest part as incomplete|

##### Notes
* Use _textIndex_ of **_-1_** when controlling the main quest

### modifyNpc
Access a wide variety of functions to control NPC characters.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the NPC|No|null|
|_string_|Operation (see available operations below)|No|null|
|_mixed_|Value for the operation|Yes|null|

##### Available operations

|Operation|Type|Value|Purpose or effect|
|------|-------|-------|-------|
|getIn|_string_|doorName|Make an NPC to appear at a specified door|
|getOut|_string_|doorName|Make an NPC to leave the scene trough a specified door|
|startFollowing|-|none|Make the NPC start following the player character|
|stopFollowing|-|none|Make the NPC stop following the player character|
|hide|-|none|Hide the NPC|
|show|-|none|Show the NPC|
|attachToscene|_string_|sceneName|Attach the NPC to a scene so that it stays there even after returning|
|detachFromscene|_string_|sceneName|Detach the NPC from a scene. Leaving and returning the scene will make the NPC dissapear|
|changeY|_int_|New Y coordinate|Change the default Y coordinate of the NPC|
|toggleForeground|-|none|Toggle the character from foreground to background and back|
|changeWalkAnimation|_string_|Animation name|Change the default walking animation of the NPC|
|changeIdleAnimation|_string_|Animation name|Change the default idle animation of the NPC|

##### Notes
*

### moveNpcTo
Move the NPC to a new location.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the NPC|No|null|
|_int_|Target (X coordinate, asset or _character_)|No|null|
|_int_|Target Y coordinate|Yes|null|
|_int_|Velocity (0 is instant)|No|null|

##### Notes
* Currently the standard walking velocity is 450 pixels per second

### modifyDoor
Modify door to be either locked or open.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the door|No|null|
|_bool_|State of the door (_false_ = closed)|No|null|

##### Notes
*

### sendMessage
**THIS FUNCTION IS OBSOLETE, DO NOT USE**

### teleport
Teleport the character and possible followers to a new scene.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the scene to teleport into|No|null|
|_int_|Spawn X coordinate in the new scene|Yes|null|

##### Notes
*

### addToInventory
Add an asset to the player inventory.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the asset|No|null|

##### Notes
* The asset will not disappear from the scene, it has to be hidden with the **hideAsset** function
* See [Inventory management]() for more information.

### removeFromInventory
Remove an asset from the player inventory.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the asset|No|null|

##### Notes
* The asset will not reappear to the scene, it has to be shown with the **showAsset** function
* See [Inventory management]() for more information.

### incomingPhoneCall
**THIS FUNCTION IS OBSOLETE, DO NOT USE**

### flipNpc
Flip NPC (or player character)

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Name of the character|No|null|
|_string_|Target ('left', 'right, 'character' or x coordinate)|No|null|

##### Notes
*

### addPlayerName
Add the player name as a sprite to the scene

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Text ID, used only when deleting the player name|No|null|
|_string_|scene name where to add the name|No|null|
|_int_|X coordinate|No|null|
|_int_|Y coordinate|No|null|
|_int_|Font size|Yes|null|
|_string_|Font name|Yes|null|
|_string_|Text color in hexadecimal|Yes|FFFFFF|
|_int_|X anchor of the text|Yes|0|
|_int_|Y anchor of the text|Yes|0|

##### Notes
*

### removePlayerName
Remove the player name from the scene.

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Text ID, created with **addPlayerName** function|No|null|

##### Notes
*

### displayQuestText
Display a quest in the GUI

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Quest ID|No|null|
|_string_|TextIndex|No|null|

##### Notes
* See [Quests]() for more information.

### displayQuestCompleted
Display a quest completed image and text in the GUI

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Quest ID|No|null|

##### Notes
* See [Quests]() for more information.

### displayInfoBox
Display a custom tutorial / information box in the GUI

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_string_|Image prefix|No|null|

##### Notes
* See [In-game Guidance]() for more information.

### scalePlayer
Scale the player character

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_float_|Scale value|No|null|

##### Notes
* This is most often used when scene scale cannot be used, like when there is animations on NPCs that are matched to the scene size.

### changeGuiVisibility
Scale the player character

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_bool_|_True_ is visible|No|null|
|_int_|Tweening duration, default is instant|Yes|null|

##### Notes
*

### changeFollowerOffset
Change the distance that followers follow the player character

|Parameter|Description|Optional|Default|
|------|-------|-------|-------|
|_int_|Distance from the player character in pixels|No|null|

##### Notes
*
