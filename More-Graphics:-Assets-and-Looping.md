This tutorial will show you how to add the following features to your 
[ggame](http://brythonserver.github.io/ggame/) based applications:

* Image-based sprite assets.
* Sound assets.
* Respond to keyboard input.
* Respond to mouse button.
* Movement.

## Fork the Tutorial Repository

Visit the [ggame-tutorials repository](https://github.com/HHS-IntroProgramming/ggame-tutorials) 
and fork a copy to your own Github account (just like you did for the last graphics tutorial).
Note that this repository is different from the one you forked earlier because it contains
a number of *assets* that we will use for the final ggame tutorials.

After forking, add a new Python source file (press the ```+``` link for your new
repository) and name it ```tutorial3.py```. You can insert a comment at the top of the file
with your name and the name of the file then commit it. Copy the URL for the file and load it
up in [runpython](http://runpython.com).

Now start by pasting in some "boilerplate" code for out tutorial. This should look familiar:

```python
from ggame import App, RectangleAsset, ImageAsset, SoundAsset
from ggame import LineStyle, Color, Sprite, Sound

myapp = App()
myapp.run()
```

If you test your program now it should open a new, blank tab in your browser, but that's 
about all.

## Fixed Graphics Area

In the past tutorial and graphics assignments we have used all of the available space
in the browser for our graphics. For this one, we would like to know in advance what the 
size will be, so we'll fix it and use the size to create a colored background for the
app. Add the following lines after the imports:

```python
SCREEN_WIDTH = 640
SCREEN_HEIGHT = 480

green = Color(0x00ff00, 1)
black = Color(0, 1)
noline = LineStyle(0, black)
bg_asset = RectangleAsset(SCREEN_WIDTH, SCREEN_HEIGHT, noline, green)
bg = Sprite(bg_asset, (0,0))
```

We have created a couple of variables that hold the width and height of our
app in pixels. We use upper case characters for the name as a *convention*
that suggests these variables hold values that we don't intend to change.
In other computer languages, we would call them *constants*, but Python
doesn't actually support this idea of having constant variables. 

Furthermore, we should create our app with the width and height limitation
as well. Do this by changing the line that reads ```myapp = App()``` to read:

```python
myapp = App(SCREEN_WIDTH, SCREEN_HEIGHT)
```

instead. The width and height values are *optional* arguments to the ```App``` 
creation function. Without them, ```App``` will use most of the available tab size.

Commit, then run your app to see the difference. You should be seeing a 640x480 pixel
green rectangle in the upper left corner of the browser.

### BIG IDEA

Any time you have a number that you will use in multiple places
(i.e. the screen width and height), **don't** use the literal *number* everywhere
in the code. Instead, create a variable to hold the number and use the variable
*name* everywhere instead. Then, later, if you need to change the number you only
have to change it in **one place**. This embodies a fundamental principal of Python
and programming in general: **DRY** or Don't Repeat Yourself.

## Image Assets

Next, add the following lines to your program, *after* the other asset and sprite lines, 
but *before* the App creation:

```python
# A ball! This is already in the ggame-tutorials repository
ball_asset = ImageAsset("images/orb-150545_640.png")
ball = Sprite(ball_asset, (0, 0))
# Original image is too big. Scale it to 1/10 its original size
ball.scale = 0.1
# custom attributes
ball.dir = 1
ball.go = True
```

Step by step, here is what we have added:

* The ```ImageAsset``` function creates an *image asset* from an image file
already in the ```ggame-tutorials``` repository. If you go back to the Github
pages for your forked repository you can click on the ```images``` link in the
file list to see all the images included in the repository.
* The ```Sprite``` function makes a sprite from the image asset, just the way
it did in the earlier tutorials and assignments.
* Since the image asset we are using is a very large image, the ```ball.scale = 0.1```
line will shrink the displayed image on your screen to 1/10 its original size.
* The next two lines actually *create* two attributes of the ball sprite that 
don't already exist in Sprite objects. The first is a number (```dir```) that
will represent the direction the sprite is moving. The second is a *boolean* 
(True or False) attribute (```go```) that will indicate whether the sprite is 
moving.

## Make Your Own Function

So far you have been *using* functions in Python. A function is a name that
refers to a collection of Python code that you can run at any time. For example, the 
```print``` function executes code that displays text on the computer console.
To use a function, you type the name of the function, followed by ```()```. If the
function accepts additional information (like the ```print``` function does), then
you insert that information inside the ```()```. If you are expected to insert
more than one piece of information, then you separate items with commas.

Now it is time to create your own functions! Insert the following code in your
tutorial (immediately after the code you already added, but before the ```App``` 
function):

```python
def reverse(b):
    b.dir *= -1
```

This code uses the special keyword ```def``` to **def**ine a new function. The 
name of the function is ```reverse``` and it accepts one parameter, ```b```. The
name ```b``` is used *only* inside the definition of the function. When you call
the function ```reverse```, you typically insert a different name in the parentheses.
In our case, we intend to call the ```reverse``` function and give it the name of
our sprite (```ball```). The ```reverse``` does one small thing: it takes whatever
the value of the ball's ```dir``` is and multiplies it by -1. 

If you create a function that should *return* a value then use Python's ```return```
keyword (e.g. ```return 99```).

Note: you have created simple functions already using the ```lambda``` statement. 
The ```def``` keyword allows you to create functions with multiple lines.

## Execute Code Repeatedly

The execution of a graphical computer game implies an infinite **loop**. The graphics
display is changed and redrawn many times per second and each time this happens 
computer code needs to run in order to figure out how the screen should be redrawn.
In a ggame program, the code that does this is known as the **step** function.

Next, add the following function to your tutorial code (after the ```reverse``` function):

```python
# Set up function for handling screen refresh
def step():
    if ball.go:
        ball.x += ball.dir
        if ball.x + ball.width > SCREEN_WIDTH or ball.x < 0:
            ball.x -= ball.dir
            reverse(ball)
```

This function is intended to be run once every time the screen updates. It
checks to see if the ball should be moving (```ball.go``` is True), increments
the x position of the ball with the value of ```ball.dir```, then checks
to see if the ball has moved to the edge of the game screen. Do you see how
this function doesn't need to know exactly how many pixels wide the screen 
is?

Finally, if the function decides that the ball needs to change direction, 
it calls the ```reverse``` function that we created earlier.

Before we can try the program, we have to tell ```myapp``` that our ```step```
function exists. Change the last line of your program from ```myapp.run()```
to ```myapp.run(step)```.

Now run it!

## Handle User Input

Computer games are *much* more fun if you get to control them in some way,
so let's add mouse and keyboard controls. Insert the following function
definitions after your ```step``` function, but before the is 
created:

```python
# Handle the space key
def spaceKey(event):
    ball.go = not ball.go

# Handle the "reverse" key
def reverseKey(event):
    reverse(ball)

# Handle the mouse click
def mouseClick(event):
    ball.x = event.x
    ball.y = event.y
```

These functions will be executed when the "space" and "reverse" keys are
pressed, and when the mouse button is pressed. However, we need to tell
the App about them in order for them to work. Insert the following code
after the App is created, but before you call ```myapp.run```:

```python
# Set up event handlers for the app
myapp.listenKeyEvent('keydown', 'space', spaceKey)
myapp.listenKeyEvent('keydown', 'r', reverseKey)
myapp.listenMouseEvent('click', mouseClick)
```

The ```listenKeyEvent``` method of the application will tell it
to "listen" for buttons to be pressed (```'keydown'```), and which
specific key to listen for (```'space'``` and ```'r'```) on the 
keyboard. If the keys are pressed then the applicaiton will call
the functions ```spaceKey``` and ```reverseKey```, respectively.
Note: the functions you create to handle keypresses must accept an
```event``` argument. 

The ```listenMouseEvent``` method listens for the user to do 
something with the mouse. In this case, we're only waiting for 
the user to ```'click'``` the mouse button. In response, the
application will call the ```mouseClick``` function that
we created. 

Note: you can call your mouse and keyboard event handler functions
whatever you want.

Run the program and experiment with **space**, **r** and mouse button.
Do you understand how the program works?

## Sounds

For the last piece, we will add a couple of sounds to the game.
Insert the following lines near where your other assets are created:

```python
# Sounds
pew1_asset = SoundAsset("sounds/pew1.mp3")
pew1 = Sound(pew1_asset)
pop_asset = SoundAsset("sounds/reappear.mp3")
pop = Sound(pop_asset)
```

Then add the line, ```pew1.play()```, inside the ```mouseClick``` function.
Add the line ```pop.play()```, inside the ```reverse``` function.

Your final program should look something like this:

```python
"""
tutorial3.py
by E. Dennison
"""
from ggame import App, RectangleAsset, ImageAsset, SoundAsset, Sprite, Sound
from ggame import LineStyle, Color

SCREEN_WIDTH = 640
SCREEN_HEIGHT = 480

green = Color(0x00ff00, 1)
black = Color(0, 1)
noline = LineStyle(0, black)
bg_asset = RectangleAsset(SCREEN_WIDTH, SCREEN_HEIGHT, noline, green)
bg = Sprite(bg_asset, (0,0))

# Sounds
pew1_asset = SoundAsset("sounds/pew1.mp3")
pew1 = Sound(pew1_asset)
pop_asset = SoundAsset("sounds/reappear.mp3")
pop = Sound(pop_asset)
# A ball! This is already in the ggame-tutorials repository
ball_asset = ImageAsset("images/orb-150545_640.png")
ball = Sprite(ball_asset, (0, 0))
# Original image is too big. Scale it to 1/10 its original size
ball.scale = 0.1
ball.y = 200
# custom attributes
ball.dir = 1
ball.go = True
# Sounds
pew1_asset = SoundAsset("sounds/pew1.mp3")
pew1 = Sound(pew1_asset)
pop_asset = SoundAsset("sounds/reappear.mp3")
pop = Sound(pop_asset)


def reverse(b):
    b.dir *= -1
    pop.play()

# Set up function for handling screen refresh
def step():
    if ball.go:
        ball.x += ball.dir
        if ball.x + ball.width > SCREEN_WIDTH or ball.x < 0:
            ball.x -= ball.dir
            reverse(ball)

# Handle the space key
def spaceKey(event):
    ball.go = not ball.go

# Handle the "reverse" key
def reverseKey(event):
    reverse(ball)

# Handle the mouse click
def mouseClick(event):
    ball.x = event.x
    ball.y = event.y
    pew1.play()

myapp = App(SCREEN_WIDTH, SCREEN_HEIGHT)
# Set up event handlers for the app
myapp.listenKeyEvent('keydown', 'space', spaceKey)
myapp.listenKeyEvent('keydown', 'r', reverseKey)
myapp.listenMouseEvent('click', mouseClick)

myapp.run(step)
```

## Play With It

Feel free to play with the app and substitute other assets. Enjoy!