# Creation
To create a new slider call:
```lua
	local mySlider = ErumiUILib.Slider.CreateSlider(screen,
	{ Name = "Slider1",
	Group = "Combat_Menu",
	ShowSlider = true,
	ItemAmount = 100,
	StartingFraction = 1,
	ItemWidth = 3,
	Image = "ShrineMeterBarFill",
	Scale = {ButtonsX = 0.01249999999, ButtonsY = 0.25, ImageX = 0.75, ImageY = 1.25},
	X = 800,
	Y = 500,
	SliderOffsetX = 85,
	Color = {1,1,1,1}})
```
This will create a new slider and mySlider will be the object that is created.

|Field Name|Type|Description|
|----------|----|-----------|
|Name| String | The name of the slider, having a unique name is better as if 2 sliders have the same name only the most recently created one will be interactable|
|Group| String | The group of UI elements that the new UI elements will be created in|
|ShowSlider| Bool | Should always be true unless testing button sizes. When false the slider image won't appear on top of the buttons, but it will also cause large errors, so unless testing is being done on it, keep true|
|ItemAmount| Int | The amount of buttons to create|
|Image| String | The image of the slider, ShrineMeterBarFill seems to work best|
|Scale| Table (all ints) | ButtonsX is the X scale of the buttons, ButtonsY is the Y scale of the buttons, ImageX is the X scale of the slider image, ImageY is the Y scale of the slider image|
|X| Int | The starting X position of the buttons and slider|
|Y| Int | The starting Y position of the buttons and slider|
|SliderOffSetX| Int | The offset on the X axis for the slider as scaling it up will cause it to create more and more offset|
|Color| A Color | An optional field that will dye the slider image that color, white won't change anything. If nil then nothing will change|
# Slider Functions
To create an event and provide functionality besides clicking on the slider call:
```lua
ErumiUILib.Slider.CreateListener(mySlider, {
	AlwaysUpdate = true, 
	OnPass = false,
	eventIndex = "30",
	sliderEvent = function(sliderProgess, sliderEventArgs, slider)
		DebugPrint({Text = "ALWAYS"})
	end,
	sliderEventArgs = {}})
```
|Field Name|Type|Description|
|-----------|----|----------|
|AlwaysUpdate| Bool | If true will call the sliderEvent whenever the slider is changed, sliderEvent will be passed the values of the actual buton pressed|
|OnPass| Bool | If true will call the sliderEvent whenever the slider passes through eventIndex, sliderEvent will be passed the values of the actual buton pressed, AlwaysUpdate has priority so if it is true, this is disregarded|
|eventIndex| Bool | When the slider rests on that exact value, unless OnPass is true, then it will call sliderEvent, AlwaysUpdate has priority so if it is true, this is disregarded|
|sliderEvent| Function | The function run when the criteria set in the fields above is true <br />* sliderProgress: A table with the values ```index``` ( the index of the button pressed, 1 is the first button, up to the number of buttons you have, from left to right) and ```percentage``` (The percentage of the slider filled from 0% to 100%) <br />* sliderEventArgs: the same as the sliderEventArgs passed in in the CreateListener function <br />* slider: the slider object|
|sliderEventArgs| Anything | passed into the sliderEvent as the 2nd argument|

You can also call:
```
ErumiUILib.Slider.Destroy(sliderObject)
```
This will destroy the slider object and all its children components