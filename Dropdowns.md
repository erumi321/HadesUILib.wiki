#Creation
To create a new Dropdown call:
```lua
	local myDropdown = ErumiUILib.Dropdown.CreateDropdown(
		screen, {
			Name = "MyDropdown", 
			Group = "Combat_Menu",
			Scale = {X = 1, Y = 1},
			Padding = {X = 0, Y = 5},
			X = itemLocationX, Y = itemLocationY,
			GeneralOffset = {X = -375, Y = -25},
			GeneralFontSize = 15,
			Justification = "Left",
			Font = "AlegreyaSansSCBold",
			Items = {
				["Default"] = {
					event = function(dropdown)
						DebugPrint({Text = "Default"})
					end,
					Text = "Default"
				},
				{
					event = function(dropdown)
						DebugPrint({Text = "Option 1"})
					end,
					IsEnabled = false,
					Text = "Entry 1",
					Offset = {X = 0, Y = 0},
					Justification = "Center"
				},
				{
					event = function(dropdown)
					DebugPrint({Text = "Option 2"})
					end,
					Text = "Entry 2",
					FontSize = 20,
					Font = "MonospaceTypewriterBold"
				},
			},
		})
```
This will create a new UI element, and myDropdown will be the object of that element
|Field Name|Type|Description|
|----------|----|-----------|
|Name| String | The name of the dropdown, having a unique name is better as if 2+ dropdowns have the same name only the most recently created one will be interactable|
|Group| String | The group of UI elements that the new UI elements will be created in|
|Scale| Table(ints only) | The scale of the dropdown options, X is the X scale, and Y is the Y scale|
|Padding| table (ints only)| The amount of room between each dropdown option, X currently does nothing, Y increases or decreases the amount of space between the options when it is expanded, at 0 they very slightly overlap|
|X| Int | The X position of the base of the dropdown|
|Y| Int | The Y position of the base of the dropdown|
|GeneralOffset| Table(ints only) | The values used when the Offset inside the individual items is nil, X is the offset of the Text on the X axis, Y is the offset of the text on the Y axis.|
|GeneralFontSize| Int | The value used when the FontSize inside the individual items is nil, the size of the font of the text in the dropdown items|
|Font| String (a font name) | Used when Items has no Font override, is the font for all items|
|Justification| String (Left, Center, Right) | Used when determining Justification of textbox inside dropdown if Items have no override|
|Items| Table | A table of the dropdown options that can be selected|
## Items:
|Field Name|Type|Description|
|----------|----|-----------|
|Key| String / int | Leave blank, unless the value is the default chosen value then set the key to "Default", index doesnt matter, but it must be a string otherwise it will not work|
|event| Function | The function that is run when the option is chosen. The function will always be passed 1 argument which is the dropdown object. If in default will be run when the dropdown is created|
|IsEnabled| Bool | If false the slider will be transparent and un-interactable, but will still appear in the list|
|Text| String | The text displayed inside the option and on the dropdown's base when chosen|
|Offset| Table (ints only) | Will override the GeneralOffset table with these values,X is the offset of the Text on the X axis, Y is the offset of the text on the Y axis|
|FontSize| Int | Will override the GeneralFontSize value, the size of the font of the text in the dropdown items|
|Font| String (a font name) | Used as the font inside the textbox in the option|
|Justification| String (Left, Center, Right) | Used as the Justification inside the textbox in the option|

# Dropdown Functions
To call any function type ErumiUILib.Dropdown.FunctionName(Arguments)
|Function Name|Arguments|Description|
|----------|----|-----------|
|GetValue| a Dropdown Object| returns the current selected item of the passed in dropdown (see item table above for data)|
|SetValue| A Dropdown Object, Int or String |Sets the passed in dropdowns current selected item based on the Int or String passed in <br />Int: The item at the passed in index <br />String: The item with the same Text value as the string passed in|
|GetEntries| A Dropdown Object| Returns a list of the items in the passed in dropdown that are enabled|
|NewEntry| A Dropdown Object, An Item Object(see above table)| Adds the passed in item object to the passed in Dropdown's items and refreshes the dropdown if it is expanded|
|DelEntry| A Dropdown Object, Int or String| Deletes an item in the passed in Dropdown's item list as long as it isn't currently selected and then refreshes the dropdown if its expanded <br />Int: Deletes the entry at the index of the passed in int <br />String: Deletes the entry with the same text value as the passed in string|
|DisableEntry| A Dropdown Object, Int or String| Disables an item in the passed in Dropdown's item list as long as it isn't currently selected and then refreshes the dropdown if its expanded <br />Int: Disables the entry at the index of the passed in int <br />String: Disables the entry with the same text value as the passed in string|
|EnableEntry| A Dropdown Object, Int or String| Enables an item in the passed in Dropdown's item list and then refreshes the dropdown if its expanded <br />Int: Enables the entry at the index of the passed in int <br />String: Enables the entry with the same text value as the passed in string|
|Destroy| A Dropdown Object| Destroys the dropdown object and all children elements|
|DisableDropdown| A Dropdown Object| Disables the dropdown to prevent clicking on it and changes the text currently displayed to 0.2 alpha|
|EnableDropdown| A Dropdown Object| Enables the dropdown to and changes the text currently displayed to 1 alpha|
|Destroy| A Dropdown Object| Destroys the dropdown and all children components|
