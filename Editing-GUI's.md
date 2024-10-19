## What do I have to do texture-wise?

You can edit a GUI texture just like you edit a normal Minecraft texture, but now the entire texture space can be used. If you plan on offsetting the GUI texture from the top left, take note in how many pixels right and down you move it.

## Okay, so what about the .properties file?

The .properties file is how you tell the game if you are using a differently sized texture file, or if you are offsetting the texture.
To do this, make a new folder within assets named "utfft" and a sub folder named "gui". You can then take the GUI's name and make a .properties file for it. For example, for the player inventory we would make a file named "inventory.properties" because the player inventory is named "inventory.png"

Using the example above, the structure would look like this:
- (Your Resource Pack name)
  - pack.mcmeta
  - assets
    - minecraft
      - (minecraft texture stuff)
    - utfft
      - gui
        - inventory.properties


The .properties file for a GUI has 4 things that can be set.
- width
  - The width of the texture file
- height
  - The height of the texture file
- x_offset
  - If you moved the texture file from the top left, this is the amount of pixels it moved to the right.
- y_offset
  - If you moved the texture file from the top left, this is the amount of pixels it moved to the bottom.

> [!IMPORTANT]
> A file that offsets the original texture space HAS to have a .properties file AND have x_offset and y_offset specified, or else the texture will not line up with the real GUI.

You might have noticed that we have a place to specify the height and width of a texture file. This is because we can make an inventory use a different texture size than the original. For example, you can make an inventory have double the height for extra silly things above and below the GUI.

> [!WARNING]
> I have not tested using values that dont follow the Minecraft base-16 multiplicative texture system. It might work, but I have no clue as of this moment.