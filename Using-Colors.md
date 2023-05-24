Colors is the class that allows us to paint the text of the console. There are two types, colors with the "Red" format, which are from the Colors class, or with the "RED" format, which are strings.

If we add the string of a color to a text, it will be displayed with that color. It is important to add the string Colors.SANE at the end, so that the color does not continue infinitely.

Another option is to use the Colors class, using its Colorize method, which allows you to color a string.

```java

Colors.RED + "This doesn't have color" + Colors.SANE;

//or

Colors.Red.colorize("This doesn't have color");

```

Now, you can create custom colors using RGB, with the function CreateTextColor and CreateBackgroundColor, but it is not supported by all terminal emulators



I leave here a link to the page with the [Colors](https://github.com/Luubstar/JTextEngine/wiki/Colors-List) and effects available 