# Creation
To create a new Keyboard call:
```lua
ErumiUILib.Keyboard.RegisterLayout("simpleCalc", {
                  {Text = [[7 8 9]], Offset = 150},
                  {Text = [[4 5 6 + ]], Offset = 100},
                  {Text = [[1 2 3 - ]], Offset = 100},
                  {Text = [[0 . = <||\]], Offset = 70 },
                })
local myKeyboard = ErumiUILib.Keyboard.CreateKeyboard(screen,{ 
		Name = "Keyboard1",
		Group = "Combat_Menu",
		Width = {Start = 320, End = 1680},
		Height = {Start = 780, End = 900},
		Layout = {Style = "simpleCalc"},
		X = {Start = 960, End = 960},
		Y = {Start = 1260, End = 905},
		BackgroundScale = {X = 0.75, Y = 0.3333333333333333333333},
		Colors = {Background = {0.5, 0.5, 0.5, 1}, Text = {1,1,1,1}, ShiftPressed = {0.988, 0.792, 0.247, 1}},
		CreationTime = 0.5,
                ExpandCallback = function(keyboard)
                 DebugPrint({Text = "Wow expansion!")}
                end,
                CollapseCallback = function(keyboard)
                 DebugPrint({Text = "Wow collapsion!")}
                end,
		KeyPressedFunction = function(keyboard, key)
			ErumiUILib.Textbox.Write(myTextBox, key)
		end,
		SpecialKeys = {
			Shift = function(keyboard)
				keyboard.IsUpper = not keyboard.IsUpper
				ErumiUILib.Keyboard.Refresh(keyboard)
			end,
			Back = function(keyboard)
				ErumiUILib.Textbox.Delete(myTextBox, 1)
			end,
			Enter = function(keyboard)
				DebugPrint({Text = "Enter"})
			end,
			Close = function(keyboard)
				ErumiUILib.Keyboard.Collapse(keyboard)
			end,
			Left = function (keyboard)
				ErumiUILib.Textbox.SetCursorPosition(myTextBox, myTextBox.cursorPosition - 1)
			end,
			Right = function (keyboard)
				ErumiUILib.Textbox.SetCursorPosition(myTextBox, myTextBox.cursorPosition + 1)
			end,
			Clear = function (keyboard)
				ErumiUILib.Textbox.SetText(myTextBox,"")
			end,
		}
	})
```
This will create a new Keyboard and myKeyboard will be the object that is created.
|Field Name|Type|Description|
|----------|----|-----------|
|Name| String | The name of the keyboard|
|Group| String | The group of UI elements that the new UI elements will be created in|
|Width| Table(ints only) | The starting and ending X for keyboard buttons|
|Height| Table(ints only) | The starting and ending Y for keyboard buttons|
|Layout| Table(see below)| The layout of the table, 5 options:<br />Alphanumeric: Standard English qwerty keyboard<br />Calcualtor: 1-9 +,-,/,X, Enter and equal keys<br />Numeric 1-9, ., and enter keys<br />Alphabetic: Standard qwerty english keyboard without the number row(Backspace is next to<br />Custom: Allows entry for a custom layout table to allow for custom layouts by modders|) |
|X| Table(ints only) | The starting and ending X for the entire keyboard|
|Y| Table(ints only) | The starting and ending Y for the entire keyboard|
|Colors| Table(Colors only) | The colors of the different UI elemetns <br />Background: The color of  the keyboard's background rectangle<br />Text: The color of the text on the buttons<br />ShiftPressed: The color of the shift key text when shift is pressed|
|TooltipStyle| Table (see below) | The options of where to create a tooltip when hovering over the radial menu buttons, defaults to Center if nil|
|CreationTime| Int | The time it for the keyboard to slide up or down when expanding, 0 is instant|
|ExpandCallback| function | Calls the function on expansion|
|CollapseCallback| function | Calls the function on collapse|
|KeyPressedFunction| Function(keyboard, key)| Runs anytime a non-special key is pressed, keyboard is the keyboard object and key is the string of the key pressed|
|SpecialKeys| Table(all functions) | The different functions performed by the special keys when pressed, all functions are passed the keyboard object. Applicable special keys are: Shift, Back, Enter, Close, Left, and Right|

### Layout Style
The style is a table consisting of tables. Each of these sub-tables is one line on the keyboard. It is advised that you put all these strings in [[ ]] as that allows for escape sequences to be ignored. To create a line the string consists of 2 character chunks. These chunks are (lowercase)(uppercase) like: "aA". If the 2nd character is a space, then the 1st character will always be displayed. Special keys have their own commands to display in the keyboard (see table below). Unfortunately, [, {, and @ cannot be displayed inside the keyboard for whatever reason.
|Special Key Name|Command|
|----------|----|
|Enter|<\||
|Backspace|<-|
|Shift|\|\||
|Space|"  "(2 spaces)|
|Clear|\|/|
|Close|\|\  |
|Left Arrow|<<|
|Right Arrow|>>|

### Items
|Field Name|args|Description|
|----------|----|-----------|
|Image| String | The path to an image inside the button, the same string that is used when calling SetAnimation on a normal button|
|Scale| Table (ints only) | X is the X scale, Y is the Y scale of the image|
|Title| String | The text that appears inside the tooltip, is at the top of the tooltip and yellow|
|Desc| String | The text that appears inside the tooltip, is below the title, smaller then it, and white|
|Color| Color | The Color of the button for that item|
|Event| Function | The function called when the button is pressed|

# Keyboard Functions
To call any function type ErumiUILib.Keyboard.FunctionName(Arguments)
|Function Name|Arguments|Description|
|--|--|--|
|Expand| keyboard (the keyboard object that your expanding), instant (optional bool if keyboard expansion is instant), ignoreCallback (optional bool if ExpandCallback is ignored)| Slides the keyboard from the starting x and y to the ending x and y stated in the args, then creates the buttons|
|Collapse| keyboard (the keyboard object that your expanding), instant (optional bool if keyboard collapse is instant), ignoreCallback (optional bool if CollapseCallback is ignored)| Deletes the buttons, then slides the keyboard from the ending x and y to the starting x and y stated in the args| 
|Refresh| keyboard (the keyboard object that your expanding)| Runs `ErumiUILib.Keyboard.Collapse(keyboard, true, true)`<br />`ErumiUILib.Keyboard.Expand(keyboard, true, true)`|
|RegisterLayout| string, Layout (see above)| Registers a layout corresponding to name so that you can reference it later when creating keyboards|
|Destroy| A Keyboard Object| Destroys the keyboard and all children components|