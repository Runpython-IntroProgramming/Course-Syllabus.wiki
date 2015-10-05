For this tutorial, return to your ggame-tutorials repository that you forked earlier.
Create a new file called `tutorial4.py` and paste the following code into it to get
started:

```python
from ggame import App, RectangleAsset, ImageAsset, Sprite, LineStyle, Color

SCREEN_WIDTH = 640
SCREEN_HEIGHT = 480

# Background
black = Color(0, 1)
noline = LineStyle(0, black)
bg_asset = RectangleAsset(SCREEN_WIDTH, SCREEN_HEIGHT, noline, black)
bg = Sprite(bg_asset, (0,0))


myapp = App(SCREEN_WIDTH, SCREEN_HEIGHT)
myapp.run()
```

This snippet *should* look familiar, as it is a "cut down" version of the 
last tutorial that you worked on (`tutorial3.py`). Notice that we have 
removed the `step` function entirely. In this tutorial, we will add the `step`
function back, but in an entirely different way!

## Create a New App Class

For the first part of this tutorial, we would like to customize the behavior
of the standard `App` class by creating an entirely **new** application class
called `MyApp` that inherits its basic behavior from the standard `App` class.

Paste the following snippet in just before the `myapp = ...` line:

```python
class SpaceGame(App):
    """
    Tutorial4 space game example.
    """
    def __init__(self, width, height):
        super().__init__(width, height)
```

Then **cut** the four lines that create the background and **paste** them in below 
the `super()...` line and indent them to match. Now your code should look like this:

```python
class SpaceGame(App):
    """
    Tutorial4 space game example.
    """
    def __init__(self, width, height):
        super().__init__(width, height)
        black = Color(0, 1)
        noline = LineStyle(0, black)
        bg_asset = RectangleAsset(width, height, noline, black)
        bg = Sprite(bg_asset, (0,0))
```

Yes, you could have pasted this in from the get-go, but I want you to be very
clear about where this code is *coming from*.

Things to notice about the change:

* `class SpaceGame(App):` defines a new *class*, called `SpaceGame`, that 
  *inherits* all of the functionality of the standard `App` class.
* The next line defines the `__init__` method for the class. In this case
  it exactly matches the arguments of the `App` class' version of `__init__`.
* The `super().__init__(...` line forces the new SpaceGame class to call
  the standard App class' `__init__` function before beginning its own
  initialization. Always do this if you want your new class to fully 
  inherit the behavior of the parent class.
* Finally, since this code *initializes* the game, it makes sense to place
  the code for creating a black background in the `__init__` method of
  the game class. 

As it stands, your program is broken. To make the new SpaceGame class take
effect, we have to *instantiate* it instead of instantiating the App class.
Change the next to last line of the program to read:

```python
myapp = SpaceGame(SCREEN_WIDTH, SCREEN_HEIGHT)
```

Try running the program. You should see a black background that is 640x480 pixels.