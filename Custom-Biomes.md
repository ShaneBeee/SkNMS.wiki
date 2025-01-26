# EXAMPLES:

## Burnt Forest
This biome has burnt looking grass/leaves, and some falling ash.
<details>
  <summary>Code</summary>
  
```applescript
registry registration:
    register new biome:
        id: "my_biomes:burnt_forest"
        has_precipitation: true
        temperature: 0.7
        downfall: 0.8
        effects:
            fog_color: 12638463
            water_color: 9614049
            water_fog_color: 329011
            sky_color: 7972607
            grass_color: 12295008
            foliage_color: 7435380
            particle: particle option of white_ash with probability 1
```

</details>

<details>
  <summary>Visual Sample</summary>

<img width="966" alt="Screenshot 2025-01-25 at 1 17 42 PM" src="https://github.com/user-attachments/assets/4ab11c4c-1bee-4c92-aaa4-ffbd2ef0e9ea" />

</details>

## Colorful Coast
This biome creates a nice colourful plains looking area.  
I included some `features` from the Wythers DataPack just to show something different.
<details>
  <summary>Code</summary>
  
```applescript
registry registration:
    register new biome:
        id: "my_biomes:colorful_coast"
        has_precipitation: true
        temperature: 0.7
        downfall: 0.8
        effects:
            fog_color: rgb(252, 191, 134)
            water_color: 9614049
            water_fog_color: rgb(134, 252, 236)
            sky_color: rgb(85, 247, 220)
            grass_color: rgb(85, 247, 110)
            foliage_color: rgb(6, 193, 34)
            particle: particle option of cherry_leaves with probability 0.005
        features:
            underground_ores:
                # Quite the boring mining experience, yeah?
                apply feature "minecraft:ore_dirt"
                apply feature "minecraft:ore_coal_upper"
                apply feature "minecraft:ore_coal_lower"
            vegetal_decoration:
                apply feature "wythers:vegetation/bushes_mediterranean"
                apply feature "wythers:vegetation/trees_mediterranean_woods"
                apply feature "wythers:vegetation/placed_random_patch/mediterranean_lilacs"
                apply feature "minecraft:glow_lichen"
                apply feature "minecraft:patch_grass_savanna"
                apply feature "minecraft:patch_tall_grass_2"
                apply feature "minecraft:brown_mushroom_normal"
                apply feature "minecraft:red_mushroom_normal"
                apply feature "minecraft:patch_sugar_cane"
```

</details>

<details>
  <summary>Visual Sample</summary>

<img width="966" alt="Screenshot 2025-01-25 at 3 56 21 PM" src="https://github.com/user-attachments/assets/15f68883-4db0-4908-b798-1f1ad4960ab5" />

</details>

## Cool Forest
This biome has cool looking grass/leaves, and some falling pale oak leaves.
<details>
  <summary>Code</summary>
  
```applescript
registry registration:
    register new biome:
        id: "my_biomes:cool_forest"
        has_precipitation: true
        temperature: 0.7
        downfall: 0.8
        effects:
            fog_color: 12638463
            water_color: 9614049
            water_fog_color: 329011
            sky_color: 7972607
            grass_color: 9617074
            foliage_color: 45188
            particle: particle option of pale_oak_leaves with probability 0.003
```

</details>

<details>
  <summary>Visual Sample</summary>

<img width="966" alt="Screenshot 2025-01-25 at 1 20 37 PM" src="https://github.com/user-attachments/assets/acc5238b-aa0f-44f9-ac99-10640bdc5079" />

</details>

## Mars
This biome comes with red grass, swampy green trees and a fuzzy peach looking sky.
<details>
  <summary>Code</summary>
  
```applescript
registry registration:
    register new biome:
        id: "my_biomes:mars"
        has_precipitation: false
        temperature: 0.8
        downfall: 0.4
        effects:
            fog_color: 16728403
            water_color: 65426
            water_fog_color: 329011
            sky_color: 16753935
            grass_color: 16732160
            foliage_color: 15527168
```

</details>

<details>
  <summary>Visual Sample</summary>

<img width="966" alt="Screenshot 2025-01-25 at 11 53 46 AM" src="https://github.com/user-attachments/assets/621c7933-df82-4052-8158-5065d1ab6eca" />

</details>

## Moonlight Valley
This is a copy of [**Terralith's Moonlight Valley**](https://github.com/Stardust-Labs-MC/Terralith/blob/1.20/data/terralith/worldgen/biome/moonlight_valley.json) but re-made in Skript.  
Obviously this would be missing the generation details of Terralith's biome, but it has the same colours.
<details>
  <summary>Code</summary>
  
```applescript
registry registration:
    register new biome:
        id: "my_biomes:moonlight_valley"
        has_precipitation: true
        temperature: 0.7
        downfall: 0.8
        effects:
            fog_color: 12638463
            water_color: 9614049
            water_fog_color: 329011
            sky_color: 7972607
            grass_color: 10400481
            foliage_color: 8177813
```

</details>

<details>
  <summary>Visual Sample</summary>

<img width="966" alt="Screenshot 2025-01-25 at 12 04 52 PM" src="https://github.com/user-attachments/assets/2230a45f-a82e-4393-b9e6-d0f218a9e91f" />

</details>

## Swampy Swamp
This biome has similarities to the vanilla swamp biome, but with a yellowish water, brown leaves, and a yellow fog.
<details>
  <summary>Code</summary>
  
```applescript
registry registration:
    register new biome:
        id: "my_biomes:swampy_swamp"
        has_precipitation: true
        temperature: 2.0
        downfall: 1.0
        effects:
            fog_color: rgb(227, 246, 156)
            water_color: rgb(188, 225, 102)
            water_fog_color: rgb(159,240,215)
            sky_color: rgb(156, 246, 223)
            foliage_color: rgb(156, 120, 9)
            grass_color_modifier: "swamp"
```

</details>

<details>
  <summary>Visual Sample</summary>

<img width="966" alt="Screenshot 2025-01-25 at 11 34 48 AM" src="https://github.com/user-attachments/assets/b4dd28eb-d5bb-4d63-bc0d-481d11a79f53" />

</details>
