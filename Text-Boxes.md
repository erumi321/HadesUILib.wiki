# Creation
To create a new Textbox call:
```lua
   local myTextBox = ErumiUILib.Textbox.CreateTextbox(screen, {
		Name = "Keyboard1",
		Group = "Combat_Menu",
		X = 900,
		Y = 500,
		StartingText = "",
		Scale = {X = 1, Y = 0.44},
		BackgroundColor = {0.5, 0.5, 0.5, 1},
		TextStyle = {
			FontSize = 10,
			Color = {0.988, 0.792, 0.247, 1},
			Width = 470,
			Justification = "Left",
			Offset = {X = -235, Y = -60},
		},
                ShowCursor = true,
		CursorColor = {1,0,0,1},
		CursorSpacing = 10,
		OnFocus = function (textbox)
			ErumiUILib.Keyboard.Expand(myKeyboard)
		end,
                MaxLength = 7,
	})
```
This will create a new Textbox and myTextbox will be the object that is created.
|Field Name|Type|Description|
|----------|----|-----------|
|Name| String | The name of the Textbox having a unique name is better|
|Group| String | The group of UI elements that the new UI elements will be created in|
|X| Int | The X position of the base of the textbox|
|Y| Int | The Y position of the base of the textbox|
|StartingText| String | The text that starts in the textbox|
|Scale| Table(ints only) | The scale of the base of the textbox, X is the X scale, and Y is the Y scale|
|BackgroundColor| Color | The color of the background of the textbox|
|TextStyle| Table(see below) | The formatting for the text inside the textbox|
|ShowCursor| Bool | The default value for showing a cursor or not, true show the cursor, false don't|
|CursorColor| Color | The color of the cursor|
|CursorSpacing| Int | The space from one character to the cursor|
|OnFocus| Function(textbox object) | Runs the function when the textbox is clicked on,  is passed the textbox object that is being clicked on|
|MaxLength| Int | The max amount of characters allowed in the textbox, if nil defaults to 999999|

### TextStyle
|Field Name|Type|Description|
|----------|----|-----------|
|FontSize| Int | The size of the font inside the textbox|
|Color| Color | The color of the text |
|Width| Int | The width of the textbox displaying the text inside the input field|
|Justification| Justification | Left, Center, or Right like normal justifications|
|Offset| Table(ints only) | The offset of the text from the center of the textbox|

# Textbox Functions
To call any function type ErumiUILib.Textbox.FunctionName(Arguments)
|Function Name|Arguments|Description|
|--|--|--|
|Update| Textfield Object, string| Sets the textbox's current text to the string (Will not update the cursor position)|
|Write| Textfield Object, string | Inserts the string into the textbox's text at the cursor position|
|Delete| Textfield Object, Int | Deletes the number of characters equal to the passed in int starting from the cursor and going left|
|SetCursorPosition| Textfield Object, int | Sets the Textbox's cursor position to the passed in int|
|GetText| Textfield Object| returns a string of the textbox's current text|
|SetText| Textfield Object, string| Sets the passd in textbox's text to the passed in string and sets the cursor position to the end|
|ShowCursor| Textfield Object, bool | Shows or hides cursor depending on bool ,if true show cursor, if false don't show cursor|
|Destroy| A Textfield Object| Destroys the Textfield and all children components|