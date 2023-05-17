Maybe it's not the top priority, but hunting bugs is important and knowing what tools you have on hand is always a good idea. My engine has 3 debugging systems:

-> The fps system, which shows the frames per second of the application

-> The debug console or debug menu, which is the part of the code that receives all exceptions (and displays them there as errors), and allows developers to find and fix bugs

-> The profiler console, which shows the ms it takes for the code to execute a part of it.

The fps system is self explanatory, but we will dive into the previous ones in depth.

## Debug System

The debug system consists of the Debug class. The main functions that we can use are:
-> Log, LogOK, LogMessage, LogWarning and LogError: These functions write a text to the debug console, with various colors and symbols
-> ClearLog: Clear the console
-> ExportLogs: Export the log to a file

Code example:

```java
import Engine.Debug.Debug;
import Engine.Engine;

public class Debugging{
    Engine.setDebugMode(true);
    Debug.LogOK("All is OK!");
    Engine.Start(new StartMenu());
}
```

## Profiler

The profiler is a somewhat more complex system, but it allows us to measure the time our code consumes. If you want to use the preset system, you just have to start at the beginning.


```java
import Engine.Engine;

public class Debugging{
    Engine.setProfilerMode(true);
    Engine.Start(new StartMenu());
}
```

This will display the system default, which shows what it costs to run the main thread. If you want to add more measurements, then you'll need some more code.

To add a new type of measure, we must add the following code in our class:

```java
Profiler.AddProfile(new ProfileMeasure("Time to complete", "My type", Colors.Red));
```

This adds a measure, labeled "Time to complete", type "My type", and color red.

We must set the profiler filter to "My type", or keep it in "All" as it is now

```java
Profiler.setFilter("My type");
```

If we want to add measurements to our measure, we need to use the following code. When the necessary steps are completed, it will display:

```java
//We set the number of measures until the display to 1
Profiler.SetMeasuresUntilData(1);
Profiler.StartMeasure("My type");
//busy code...
Profiler.EndMeasure("My type");
```

We can use other commands:

-> ExportPieChart: Export the data as a pie chart
-> ProfilerToFile: Export the profiler as a text document