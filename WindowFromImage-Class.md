Window from image class is used to create windows entirely with images.

_Example:_

![](https://github.com/TheAIR20/Anvil/blob/master/images/WindowFromImageExample.png)


This class uses a "sub-class" called _ImagePanel_ which stands for creating a Panel from an image. In the constructor of WindowFromImage class, an ImagePanel object is created and added to the frame.

### **Available methods:**

 ·**addCloseButton**: Adds a close button on the top right corner of the window (given the path to the image) by default, or it can be placed wherever you want (given the path and the "coordinates").


 ·**addButton**: Adds a button and placed in the desired place of the window given the path and the "coordinates".

 ·**addHTMLFrame**: Adds a frame with html content given an URL (web page or local).

 ·**updateHTMLFrame**: Finds the frame with the oldURL and "refresh" it with the new URL.

 ·**addCheckBoxPanel**: Adds a DataCheckPanel to the window . (See [DataCheckPanel Class](https://github.com/TheAIR20/Anvil/wiki/DataCheckPanel-Class) )