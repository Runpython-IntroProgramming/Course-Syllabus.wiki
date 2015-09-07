Python doesn't include any *native* capability to display or manipulate graphics, or react
to user input via keyboard or mouse in a "real time" manner. Instead, Python supports the 
ability to ```import``` external Python code that makes this possible. For this course, we 
will use a graphics library called ```ggame``` that is available from the [Github ggame]
(https://github.com/BrythonServer/ggame) repository.

In this tutorial, we will show you how to use ```ggame``` to write your own graphical programs.

## Create Your Own ```empty-app```

Visit [empty-app](https://github.com/BrythonServer/empty-app), then click the ```Fork```
button in the upper right corner of the page. This will create your own version of the 
Brython Server ```empty-app``` repository to experiment with.

Now in **your** version of ```empty-app```, notice the link that looks like: ```empty-app / +```.

Click on the ```+``` link to create a new file in your ```empty-app``` repository. Name it
```tutorial1.py``` and give it some initial contents like this:

```python
from ggame import App
myapp = App()
myapp.run()
```

Commit the changes, then copy the contents of your browser's URL window (it should look
something like ```https://github.com/yourusername/empty-app/blob/master/tutorial1.py```).

Switch to [Runpython.com(http://runpython.com), ```LOGIN``` with Github (if you haven't 
already), then paste the URL into the window at the top, 
LOAD it, then ```>``` it.

If this is the first time you have run a graphical program from runpython.com, then your browser
should display a warning and refuse to open a new window. Click the popup warning and set your
browser to **always** allow popups from runpython.com. Now go back to the runpython.com tab and 
run it again. This should open a simple, blank window.

### What Does the Program Do?

The first line, ```from ggame import App```, tells Python to run an external Python module 
called ```ggame``` and bring the resulting ```App``` name in to our *name space*. In other words,
the external module called ```ggame``` defines a new type of Python object called ```App``` and 
this line of code imports it and allows us to use it.

The second line, ```myapp = App()```, runs the imported ```App()``` function to create a  new
```App``` object in the computer's memory. The object is assigned to the ```myapp``` name. Note
that the ```myapp``` name could be *any* legal Python name.

The second line, ```myapp.run()``` executes the ```run()``` function (technically called a 
"method") that is attached to the ```App``` object. Notice that you have to run this method
by referring first to the name of the object (```myapp```), then use the period character, then
the name of the method *with a pair of parenthesis* following.

## Fill With Graphics

Unfortunately, there is currently no way to display graphics while working with the Runpython Console,
so we will have to write short programs like this instead.

Modify your program (tutorial1.py) to look like the following (make changes in runpython.com, then
press ```COMMIT``` to save them):

```python
from ggame import App, Color, LineStyle, Sprite
from ggame import RectangleAsset, CircleAsset, EllipseAsset, PolygonAsset

# Three primary colors with no transparency (alpha = 1.0)
red = Color(0xff0000, 1.0)
green = Color(0x00ff00, 1.0)
blue = Color(0x0000ff, 1.0)
black = Color(0x000000, 1.0)

# Define a line style that is a thin (1 pixel) wide black line
thinline = LineStyle(1, black)

Sprite(RectangleAsset(50, 20, thinline, blue))

myapp = App()
myapp.run()
```


