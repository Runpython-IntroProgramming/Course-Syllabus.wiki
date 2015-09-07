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

