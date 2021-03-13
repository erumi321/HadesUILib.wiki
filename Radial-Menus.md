# Creation
To create a new Radial Menu call:
```lua
	local myRadialMenu = ErumiUILib.RadialMenu.CreateMenu(screen,
	{ Name = "RadialMenu1",
	Group = "Combat_Menu",
	StartingAngle = 0,
	MaxAngle = 240,
        Radius = 200,
	Scale = {X = 1, Y = 1},
	X = itemLocationX,
	Y = itemLocationY,
	TooltipStyle = {Name = "Independent", args = {X = screen.Width, Y = screen.Height}},
        CreationTime = 0,
        GeneralColor = Color.White,
	TextStyle = {
		FontSize = 20,
		OffsetX = -220,
		TitleOffsetY = -30,
		DescOffsetY = 0,
		TextWidth = 600,
	},
	Items = {
		{
			Image = "Tilesets\\Gameplay\\Gameplay_StackUpgrade_01",
			Scale = {X = 0.5, Y = 0.5},
			Title = "Pom of Power",
			Desc = "A Pom of Power",
			Color = Color.Red,
			Event = function(menu)
				DebugPrint({Text = "Pom of Power selected"})
			end
		},
		{
			Image = "Tilesets\\Gameplay\\Gameplay_Gemstones_01",
			Scale = {X = 0.5, Y = 0.5},
			Title = "Shiny Gems",
			Desc = "Some Shiny Gems",
			Color = Color.LightBlue,
			Event = function(menu)
				DebugPrint({Text = "Shiny Gems selected"})
			end
		},
		{
			Image = "Tilesets\\Gameplay\\Gameplay_MaxHealthUp_01",
			Scale = {X = 0.5, Y = 0.5},
			Title = "Centaur Heart",
			Desc = "A Centaur Heart",
			Event = function(menu)
				DebugPrint({Text = "Centaur Heart selected"})
			end
		},
	}})
```
This will create a new radial and myRadialMenu will be the object that is created.
|Field Name|Type|Description|
|----------|----|-----------|
|Name| String | The name of the Radial menu having a unique name is better as if 2+ radial menushave the same name only the most recently created one will be interactable|
|Group| String | The group of UI elements that the new UI elements will be created in|
|StartingAngle| Int | The angle the first button is placed at, 0 is top, 180 is bottom|
|MaxAngle| Int | The angle that the final button will be placed at, 0 is top, 180 is bottom (For a full circle MaxAngle = StartingAngle)|
|Radius| Int | The radius of the radial menu|
|Scale| Table(ints only) | The scale of the center of the radial menu options, X is the X scale, and Y is the Y scale|
|X| Int | The X position of the base of the radial menu|
|Y| Int | The Y position of the base of the radial menu|
|TooltipStyle| Table (see below) | The options of where to create a tooltip when hovering over the radial menu buttons, defaults to Center if nil|
|CreationTime| Int | The time it takes to create the Radial Menu, 0 is instant|
|General Color| Color | The color used if the specialized color in the items is nil|
|FontStyle| Table(all ints) | The formatting for text while hovering over a button|
|Items| Table (see below) | The data for the radial menu buttons|

### TooltipStyle
|Field Name|args|Description|
|----------|----|-----------|
|Independent| {X = int, Y = int} | The tooltip will be in a specified position,  X and Y is the position that the tooltip will be at|
|Center| NA | The tooltip will appear in the center of the radial menu |

### Items
|Field Name|args|Description|
|----------|----|-----------|
|Image| String | The path to an image inside the button, the same string that is used when calling SetAnimation on a normal button|
|Scale| Table (ints only) | X is the X scale, Y is the Y scale of the image|
|Title| String | The text that appears inside the tooltip, is at the top of the tooltip and yellow|
|Desc| String | The text that appears inside the tooltip, is below the title, smaller then it, and white|
|Color| Color | The Color of the button for that item|
|Event| Function | The function called when the button is pressed|

# Radial Menu Functions
To call any function type ErumiUILib.RadialMenu.FunctionName(Arguments)
|Function Name|Arguments|Description|
|--|--|--|
|Expand| Radial Menu Object, (Optional Bool) Ignore time | Shows the buttons of the menu, if Ignore time is true then the buttons will instantly be created ignoring CreationTime|
|Collapse| Radial Menu Object, (Optional Bool) Ignore time | Removes the buttons of the menu, if Ignore time is true then the buttons will instantly be destroyed ignoring CreationTime|
|GetEntries| Radial Menu Object | Returns all the items of the passed in object that are enabled|
|NewEntry| Radial Menu Object, Item (see above table) | Inserts the item into the radial menu's item list, will refresh the menu if it is expanded|
|DelEntry| Radial Menu Object, Int or String| Deletes an item in the passed in Radial Menu's items list and then refreshes the radial menu if its expanded <br />Int: Deletes the entry at the index of the passed in int <br />String: Deletes the entry with the same Title value as the passed in string|
|DisableEntry| Radial Menu Object, Int or String| Disables an item in the passed in Radial Menu's items list and then refreshes the radial menu if its expanded. A disabled button wont create a tooltip or be interactable with <br />Int: Disables the entry at the index of the passed in int <br />String: Disables the entry with the same Title value as the passed in string|
|EnableEntry| Radial Menu Object, Int or String| Enables an item in the passed in Radial Menu's items list and then refreshes the radial menu if its expanded <br />Int: Enables the entry at the index of the passed in int <br />String: Enables the entry with the same Title value as the passed in string|
|Destroy| A Radial Menu Object| Destroys the radial menu and all children components|