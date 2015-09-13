Return to the forked ```empty-app``` repository that you created in the [first graphics tutorial]
(./TUTORIAL:-Displaying-Graphics). Add a new source file called ```tutorial2.py``` and open it 
[runpython.com](http://runpython.com).

Copy the following code into your editor:

```python
from ggame import App, Color, LineStyle, Sprite
from ggame import CircleAsset

red = Color(0xff0000, 1.0)
green = Color(0x00ff00, 1.0)
blue = Color(0x0000ff, 1.0)
black = Color(0x000000, 1.0)


myapp = App()
myapp.run()
```

This is a "skeleton" for creating a graphics program with ggame. It should look familiar to you.

In the [lists and sequences](./TUTORIAL:-Lists-and-sequences-using-Runpython-Console) tutorial, you
learned about the Python *list comprehension*. For example:

```python
>>> [x//5 for x in range(0, 360, 10)]
[0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, 28, 30, 32, 
34, 36, 38, 40, 42, 44, 46, 48, 50, 52, 54, 56, 58, 60, 62, 64, 
66, 68, 70]
```
