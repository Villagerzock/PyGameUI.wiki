# elements.py_button
## Button

The Button Element is really just a Simple Button,

its Constructor looks like this:
```python
def __init__(self,
   text, # The Text Shown on the Button
   center, # A tuple[int,int] that has the Buttons Center in it, this may be affected in future API Updates to use pygame.Rect
   size, # The Size of the Button in Pixels, This may be deleted in future API Updates when center uses pygame.Rect
   font, # The name of the Font you want to use
   on_click, # a Reference to the method that should be executed when clicked, lambdas are Supported
   color=(60, 120, 255), # the Color of the Button
   hover_color=(40, 90, 210), # the Hover Color of the Button
   text_color=(240, 240, 240), # the Color of the Text
   on_click_values = () # A Tuple of Additional values given to the on_click method as Parameters
):
```