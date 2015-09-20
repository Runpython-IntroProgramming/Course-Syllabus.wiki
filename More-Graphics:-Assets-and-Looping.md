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
from ggame import App, RectangleAsset, ImageAsset, SoundAsset, Sprite, Sound
from ggame import LineStyle, Color

myapp = App()
myapp.run()
```