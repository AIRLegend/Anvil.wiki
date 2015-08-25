Menu class can be used for creating a simple window with various buttons (Options), and add an action to each button.

_Example:_

![](https://github.com/TheAIR20/Anvil/blob/master/images/MenuExample.png)


### **Available methods:**

 ·**addButton**: Adds a button to the menu with a text. It's necessary to give it an ActionListener with the action performed by the button (like creating another window).


 ·**addImage**: Adds an image given the path of the file which could be an icon for the window.

 ·**addHTMLFrame**: Adds a frame with html content given an URL (web page or local).

 ·**updateHTMLFrame**: Finds the frame with the oldURL and "refresh" it with the new URL.

 ·**addCheckBoxPanel**: Adds a DataCheckPanel to the window . (See [DataCheckPanel Class](https://github.com/TheAIR20/Anvil/wiki/DataCheckPanel-Class) )