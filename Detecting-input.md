The class that detects our input is Keyboard. This class allows us to obtain the last key pressed in 4 different ways, with its numerical code, with its value as a string, with its value in char, and finally its type. At the bottom of the page I leave the link to a list with the types. We can use the "TestInput" example to get information from the keys we pressed, if necessary.

```java
Keyboard.getKeyValue() //returns the string value of the last key pressed
Keyboard.Clear() //We must clear the keyboard after our checks
```
We can get a KeyType with a string using Keyboard.KeyTypeByString(string)

[List of all keytipes](https://github.com/Luubstar/JTextEngine/wiki/KeyTypes) 
