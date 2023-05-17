To install the library, download the latest released jar and load it into your project. Once done, we can start programming.

The first thing we need to do is create the start menu. This is the menu that will start when we start the program.

```java

import Engine.Menu;

public class StartMenu extends Menu {
    @override
    public String Frame() {return "This is a menu";}
}
```

This class extends my Menu class. It has the following methods:
-> Start. Code that is executed when starting the menu
-> Update. Code that is executed every frame
-> Frame. What is displayed on the screen when rendering
-> OnRescale -> Code that is executed when the menu is rescaled

Our menu only shows a fixed message. Now it remains to initialize the engine and show our menu

```java

import Engine.Engine;

public class Start
{
   public static void main(String[] args){
      //We set the target of each frame to 20 ms
      Engine.SetFrameTime(20);
      //And then we start the Engine with the menu
      Engine.Start(new StartMenu());
   }
}
```

We can activate several extra menus for our engine, such as debug mode, profiler mode and fps mode. But we'll see that later