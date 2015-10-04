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
