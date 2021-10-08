# Installation

BGFX can be installed as a pip package through the following command
```cmd
python3 -m pip install git+https://github.com/koerismo/BGFX-Tkinter
```
and uninstalled by running
```cmd
python3 -m pip uninstall bgfx
```

------------

# Examples
A series of example programs can be found [here](https://github.com/koerismo/BGFX-Tkinter/tree/main/examples).

------------
# Classes
A list of the classes included with BGFX. (UNFINISHED!)

## Window
Represents a tkinter window, used as the base of the GUI.
### Constructor
```py
myWindow = Window(
	title:str = "Window",
	width:int = 256,
	height:int = 256,
	master:tk.Frame = None,
	bg:str = 'white',
	resizable:bool = False,
	cursor:bool = True
)
```
### Methods
```py
Window.update()			# Updates the window.
```
```py
Window.keyIsDown( key:str )	# Returns a boolean depending on whether the provided key is being pressed by the user.
```
```py
Window.mouseOver( object:any )	# Returns a boolean depending on whether the user is hovering over the provided object.
```

### Properties
```py
Window.width:int = 256		# The width of the window.
```
```py
Window.height:int = 256		# The height of the window.
```
```py
Window.bg:str = 'white'		# The background color of the window.
```
```py
Window.isOpen:bool = True	# Whether the window is open. (Read-only)
```
------------

## Rect
Represents a rectangle.

------------

## Oval
Represents an oval.

------------

## Line
Represents a line.

------------

## Text
Represents text.

------------

## Image
Represents an image.