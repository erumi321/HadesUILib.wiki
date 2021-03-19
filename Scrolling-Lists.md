#Creation
To create a new Dropdown call:
```lua
    local myScroll = ErumiUILib.ScrollingList.CreateScrollingList(
		screen, {
				Name = "MyScrollingList", 
				Group = "GardenBoxGroup",
				Scale = {X = 0.6, Y = 1},
				Padding = {X = 0, Y = 5},
				X = 1550, Y = 115,
				ImageStyle = {
					Image = "GUI\\Screens\\SeasonalItem",
					Offset = {X = -225, Y = 0},
				},
				GeneralOffset = {X = -195, Y = -25},
				GeneralFontSize = 18,
				Justification = "Left",
				Font = "AlegreyaSansSCBold",
				ItemsPerPage = 9,
				ArrowStyle = {
					Offset = {X = 325, Y = 0},
					Scale = 1,
					CreationPositions = {Style = "TB"}
				},
				DescriptionFontSize = 13,
				DescriptionOffset = {X = -195, Y = 0},
				DescriptionColor = Color.Yellow,
				DeEnabledColor = {1,0,0,0.33},
			Items = {
				{
					event = function(list)
						DebugPrint({Text = "Woah you enabled me"})
					end,
					Text = "I'm not enabled",
					IsEnabled = false
                                        Description = "Denabled's desc"
				},
				{
					event = function(list)
						DebugPrint({Text = "Option 1"})
					end,
					Text = "Entry 1",
					Offset = {X = 0, Y = 0},
					Justification = "Center"
                                        Description = "Entry1's desc"
				},
				{
					event = function(list)
					DebugPrint({Text = "Option 2"})
					end,
					Text = "Entry 2",
					FontSize = 20,
					Font = "MonospaceTypewriterBold",
                                        Description = "Entry2's desc"
				},
                {
					event = function(list)
					    DebugPrint({Text = "Option 3"})
					end,
					Text = "Entry 3",
					ImageStyle = {
						Image = "Tilesets\\Gameplay\\Gameplay_Gemstones_01",
						Offset = {X = -225, Y = 0},
						Scale = 0.7,
                                                
					},
                                        Description = "Entry3's desc"
				},
			},
		})
```
This will create a new UI element, and myScroll will be the object of that element
|Field Name|Type|Description|
|----------|----|-----------|
|Name| String | The name of the scrolling list, having a unique name is better |
|Group| String | The group of UI elements that the new UI elements will be created in|
|Scale| Table(ints only) | The scale of the items, X is the X scale, and Y is the Y scale|
|Padding| table (ints only)| The amount of room between each item, X currently does nothing, Y increases or decreases the amount of space between the options when it is expanded, at 0 they very slightly overlap|
|X| Int | The X position of the first option of the list|
|Y| Int | The Y position of the first option of the list|
|GeneralOffset| Table(ints only) | The values used when the Offset inside the individual items is nil, X is the offset of the Text on the X axis, Y is the offset of the text on the Y axis.|
|GeneralFontSize| Int | The value used when the FontSize inside the individual items is nil, the size of the font of the text in the items|
|Justification| String (Left, Center, Right) | Used when determining Justification of the textbox inside the item if Items have no override|
|Font| String (a font name) | Used when Items has no Font override, is the font for all items|
|ItemsPerPage| Int | The amount of items displayable per page before you must go to the next one, MUST BE GREATER THEN 1|
|ArrowStyle| Table (see below) | The style of the arrows that are used to swap pages|
|DescriptionFontSize| int | The fontsize of the description textboxes of the items|
|DescriptionOffset| table (only ints) | The offset of the description textboxes, X is the X offset, Y is the Y offset|
|DescriptionColor| Color| The color of the description text|
|DeEnabledColor| Color | The color of the outline of the items when de-enabled (the alpha will effect the background itself while the R, G, B will effect the colored outline)|
|Items| Table (see below)| A table of the items that is created|
## Items:
|Field Name|Type|Description|
|----------|----|-----------|
|event| Function | The function that is run when the option is chosen. The function will always be passed 2 arguments which is (the list, the item chosen (see this table)).|
|Text| String | The text displayed inside the option and on the dropdown's base when chosen|
|IsEnabled| Bool | If false the item will be the color of the DeEnabledColor arg and un-interactable, but will still appear in the list|
|Offset| Table (ints only) | Will override the GeneralOffset table with these values,X is the offset of the Text on the X axis, Y is the offset of the text on the Y axis|
|FontSize| Int | Will override the GeneralFontSize value, the size of the font of the text in the dropdown items|
|Font| String (a font name) | Overrides the Font arg. Used as the font inside the textbox in the option|
|Justification| String (Left, Center, Right) | Overrides the Justification arg. Used as the Justification inside the textbox in the option|
|Description| string | The text in the description textbox, uses the base args style unless the fields are overwritten in the item|

## Arrow Style
Used to determine the look of the arrows that change pages.
* Offset: The offset on the X and Y from the center of the item they are spawned with
* Scale: The scale of the arrow images
### Creation Positions: Has 3 types of Style:
* First: The arrows are created at the same postion (before offset) as the first two items in the page (up arrow first then down arrow)
* TB (Or Top-Bottom): The arrows are created at the first and last item on the page (Up arrow first then down arrow)
* Custom: Has a Positions arg that will determine where the arrows are created. The first value in the positions table will be the index the up arrow is created at and the 2nd value is the index the down arrow is created at (Th above sample is just to show this, dont use what is given as the arrows are "Reversed" from how people would normally see them)

# List Functions
To call any function type ErumiUILib.Dropdown.FunctionName(Arguments)
|Function Name|Arguments|Description|
|----------|----|-----------|
|Update| a List Object| Deletes then re-creates all the objects in the list to update (normally isn't called by the Modder) |
|GetEntries| a List Object| Returns a list of the items in the passed in list that are enabled|
|NewEntry| a List Object, An Item Object(see above table)| Adds the passed in item object to the passed in List's items and refreshes the list using Update|
|DelEntry| a List Object, Int or String| Deletes an item in the passed in List's item list  and then refreshes the List using .Update <br />Int: Deletes the entry at the index of the passed in int <br />String: Deletes the entry with the same text value as the passed in string|
|DisableEntry| a List Object, Int or String| Disables an item in the passed in List's item list and then refreshes the List with .Update <br />Int: Disables the entry at the index of the passed in int <br />String: Disables the entry with the same text value as the passed in string|
|EnableEntry| a List Object, Int or String| Enables an item in the passed in List's item list and then refreshes the list using .Update <br />Int: Enables the entry at the index of the passed in int <br />String: Enables the entry with the same text value as the passed in string|
|Destroy | a List Object| Destroys the List object and all children elements|
