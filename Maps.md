The maps are a small utility that I have integrated into the engine to facilitate the creation of programs such as video games. It has an integrated storage and loading system. It is nothing more than a representation of a group of Tile objects. I put an example below, you can find the example in the examples folder

```java 
        String[] textures = new String[]{"1","2","3","4","5","6","7","8","9"};

        int Width = 3;
        int Height = 3;
        List<Tile> Tiles = new ArrayList<>();

        for (String t: textures){
            Tiles.add(new Tile(t, Colors.White));
        }

        try{
            mapa = new MapObject(Width, Height);
            MapEngine.updateMap(mapa, Tiles);
            MapEngine.saveMap(mapa, "mapa.map");
            Keyboard.Clear();
        }
        catch(Exception e){System.out.println(e.getMessage());}
    
        System.out.print(MapEngine.printMap(mapa));

```