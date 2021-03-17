# Creation
Creating Sub-menus is different then other UI elements in the library. They can be created almost entirely like normal screens with a few excpetions.
### Creating the Parent
To create them at the end of your screen creation:
```lua
    function OpenMenu()
        ...
	screen.KeepOpen = true
--->    Here!!!!!!!
	thread( HandleWASDInput, screen )
	HandleScreenInput( screen )
    end
```
thread a function to create a new screen like so:
```lua
    function OpenMenu()
        ...
	screen.KeepOpen = true
        thread(OpenPopUp1, screen)
	thread( HandleWASDInput, screen )
	HandleScreenInput( screen )
    end
```
Next insert the code:
```lua
       ErumiUILib.SubScreen.RegisterScreen(screen)
```
above the thread of the PopUpMenu like so:
```lua
    function OpenMenu()
        ...
	screen.KeepOpen = true
        ErumiUILib.SubScreen.RegisterScreen(screen)
        thread(OpenPopUp1, screen)
	thread( HandleWASDInput, screen )
	HandleScreenInput( screen )
    end
```
This will come up later

### Creating the Pop-Up
At the end of you pop-up screen instead of threading a new screen open insert:
```lua
       ErumiUILib.SubScreen.RegisterScreen(screen)
```
where screen is the newly created screen, which should look like:
```lua
  function OpenPopUp1(parentScreen)
        ...
	screen.KeepOpen = true
        ErumiUILib.SubScreen.RegisterScreen(screen)
	thread( HandleWASDInput, screen )
	HandleScreenInput( screen )
  end
```
Underneath the RegisterScreen function insert:
```lua
ErumiUILib.SubScreen.AssignParent(child, parent)
```
which would look like:
```lua
  function OpenPopUp1(parentScreen)
        ...
	screen.KeepOpen = true
        ErumiUILib.SubScreen.RegisterScreen(screen)
        ErumiUILib.SubScreen.AssignParent(screen, parentScreen)
	thread( HandleWASDInput, screen )
	HandleScreenInput( screen )
  end
```
And your finished creating a pop-up. Now when the parent screen closes the child screen will to but when the child closes the parent won't

### Functions
To call any function type ErumiUILib.SubScreen.FunctionName(Arguments)
|Function Name|Arguments|Description|
|----------|----|-----------|
|AssignParent| A child screen object, A parent screen object| Assigns the child to the parent for use when closing|
|GetRegisteredScreen| string | This will return the first registered screen it finds with the name of the passed in string (useful for assigning menus when the parent or child can't be passed in)|
|RegisterScreen| screen object| Registers the screen object, is needed for creating parents and children|