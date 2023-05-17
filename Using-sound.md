The sound engine is somewhat limited, but it allows us to play mp3 and wav files. For that we need to create a Sound file and run it with SoundEngine. All sounds have a volume equal to SoundEngine's default volume, unless otherwise set using Sound.setVolume before running it.

```java
Sound s = new Sound("quest.wav");

SoundEngine.play(s);
```

