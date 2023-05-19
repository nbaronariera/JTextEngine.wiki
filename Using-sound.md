The sound engine is somewhat limited, but it allows us to play mp3 and wav files. For that we need to create a Sound file and run it with SoundEngine. All sounds have a volume equal to SoundEngine's default volume, unless otherwise set using Sound.setVolume before running it.

```java
Sound s = new Sound("quest.wav");

SoundEngine.play(s);
```

The sound system has two important volume variables, the default volume, and the general volume. The default volume is the volume that all new sounds initially have when they are created. Master volume, on the other hand, goes from 1 to 0 and all volume values are multiplied by that value, creating a global volume control (Volume values must be updated if master volume is updated)

