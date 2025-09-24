# elements.py_button
## Button

The Button Element is really just a Simple Button,

its Constructor looks like this:
```python
def __init__(self,
   text, # The Text Shown on the Button
   center, # A tuple[int,int] that has the Buttons Center in it, this may be affected in future API Updates to use pygame.Rect
   size, # The Size of the Button in Pixels, This may be deleted in future API Updates when center uses pygame.Rect
   font, # A SysFont you want to use to display the Text
   on_click, # a Reference to the method that should be executed when clicked, lambdas are Supported
   color=(60, 120, 255), # the Color of the Button
   hover_color=(40, 90, 210), # the Hover Color of the Button
   text_color=(240, 240, 240), # the Color of the Text
   on_click_values = () # A Tuple of Additional values given to the on_click method as Parameters
):
```
## ToggleButton
Coming Soon...

## TextureButton
A Button with no Text of Background, just a Image Displayed that can be clicked

it's Constructor looks like this:

```python
def __init__(self,
   texture_path, # The Path to the Texture
   center, # A tuple[int,int] that has the Buttons Center in it, this may be affected in future API Updates to use pygame.Rect
   size, # The Size of the Button in Pixels, This may be deleted in future API Updates when center uses pygame.Rect
   on_click, # a Reference to the method that should be executed when clicked, lambdas are Supported
   texture_size=Vector2i(32,32), # A better_math.Vector2i that specifies the Size of the Texture
   on_click_values=() # A Tuple of Additional values given to the on_click method as Parameters
):
```

# elements.text
## Text
A Simple Object that Displays Text

It's Constructor looks like this:

```python
def __init__(self,
   text: str, # The Text to be Displayed
   font, # The Name of the Font you want your Text to have
   rect: pygame.Rect # The Position and Size of the Text, its recommended to make width 0 to center the Text, Width is not used but height is used as the size of the font
):
```

## TextEdit
A Simple TextEdit Object without much Functionality, I plan to add a TextEditPro in the future that adds Text Selection, and moving the Caret

It's Constructor looks like this:

```python
def __init__(self,
   text: str, # The Original Text, this is Important if Update is called again the already Written Text is deleted so you should save it somewhere in the scene and set it again here
   placeholder: str, # The Placeholder Text, this Text is just shown until you Text isnt Emtpy or the TextEdit is focused
   font, # The name of the Font you want to use
   rect: pygame.Rect, # The rect of the Text Edit, The Width is used here
   can_write = None # The Method reference that has the text in it after something is written, returns false if i shouldn't be edited.
):
```
## UnderlinedTextEdit
A Text Edit Too, but it works more like the way Text Edits work in games like HangMan or Wordle

It's Constructor looks like:

```python
def __init__(self, text: str, line_amount: int, font, pos : Vector2i, can_write = None, centered : bool = False, skip : list[int] = []):
```
*Explanation Coming Soon