Looking to create a custom biome? Well you came to the right place.

> [!WARNING]
> It is advised to not set custom biomes in any area (such as spawn) in any world that loads by default.  
> The world will load before your custom biome registers.  
> If you have a spawn area with your custom biome load before, then it will fail and default back to whatever vanilla decides.

## Docs:
- Register a custom biome using the [**biome definition registration section**](https://skripthub.net/docs/?id=13000) in the [**registry registration structure**](https://skripthub.net/docs/?id=13061)
- Apply some nice effects to your biome using the [**biome effects section**](https://skripthub.net/docs/?id=12999) in the biome definition `effects` section.
- Apply features to your biome using the [**feature types sections**](https://skripthub.net/docs/?id=13059) and [**apply feature effect**](https://skripthub.net/docs/?id=13054) in the biome definition `features` section.
- Decide which mobs spawn in your biomes using the [**spawners categories sections**](https://skripthub.net/docs/?id=13060) and the [**apply spawner effect**](https://skripthub.net/docs/?id=13055) in the biome definition `spawners` section.
- Apply your biome to a Minecraft biome tag using the [**apply to tag effect**](https://skripthub.net/docs/?id=13056) in the biome definition `tags` section.
  - This could be used to make a specific structure (like a village) spawn in your biome.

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
This biome creates a funky little coast with some deltas and nice vegetation. 
I included some `features` from the Wythers DataPack as well as my owwn custom DataPack called Beer, just to show something different.
<details>
  <summary>Code</summary>
  
```applescript
registry registration:
	register new biome:
		id: "skbee:colorful_coast"
		has_precipitation: true
		temperature: 0.7
		downfall: 0.8
		effects:
			fog_color: rgb(252, 191, 134)
			water_color: rgb(91, 153, 211)
			water_fog_color: rgb(134, 252, 236)
			sky_color: rgb(85, 247, 220)
			grass_color: rgb(91, 211, 110)
			foliage_color: rgb(6, 193, 34)
			particle: particle option of cherry_leaves with probability 0.0005
		spawners:
			creature:
				apply spawner for frog, armadillo with weight 10 with min count 1 and max count 2
			monster:
				apply spawner for illusioner with weight 1 and with min count 1
				apply spawner for zombie, skeleton and creeper with weight 3 and with min count 1
		tags:
			apply to tag "minecraft:has_structure/swamp_hut"
			apply to tag "minecraft:has_structure/shipwreck_beached"
			apply to tag "minecraft:has_structure/ocean_ruin_warm"
			apply to tag "minecraft:is_beach"
		features:
			raw_generation:
				apply feature "wythers:terrain/placed_random_patch/diorite_cliffs"
				apply feature "beer:delta/coastal_delta"
			underground_ores:
				apply feature "beer:vegetation/patch_water_leaves"
				apply feature "minecraft:ore_dirt"
				apply feature "minecraft:ore_coal_upper"
				apply feature "minecraft:ore_coal_lower"
				apply feature "minecraft:disk_sand"
				apply feature "minecraft:disk_clay"
				apply feature "minecraft:disk_gravel"
			vegetal_decoration:
				apply feature "beer:tree/palm_beach_palm"
				apply feature "wythers:vegetation/placed_random_patch/large_ferns_dense_forests"
				apply feature "wythers:vegetation/bushes_azaleas"
				apply feature "wythers:vegetation/placed_random_patch/dark_oak_roots"
				apply feature "wythers:terrain/placed_random_patch/mossify_grass"
				apply feature "wythers:vegetation/bushes_mediterranean"
				apply feature "wythers:vegetation/placed_random_patch/mediterranean_lilacs"
				apply feature "wythers:vegetation/placed_random_patch/dripleaves_bayou"
				apply feature "minecraft:glow_lichen"
				apply feature "minecraft:patch_grass_savanna"
				apply feature "minecraft:seagrass_normal"
```

</details>

<details>
  <summary>Visual Sample</summary>

<img width="966" alt="Screenshot 2025-01-28 at 4 00 43 PM" src="https://github.com/user-attachments/assets/9b529744-0e75-4e7d-a955-519c3ca432aa" />
<img width="966" alt="Screenshot 2025-01-28 at 4 05 28 PM" src="https://github.com/user-attachments/assets/f4bc00ea-c5a3-4dbc-901f-a86c34b4f7e1" />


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

## Palm Beach
This biome is a simple little beach biome with some palm trees and thirst quenching deltas.
<details>
  <summary>Code</summary>

```applescript
registry registration:
	register new biome:
		id: "skbee:palm_beach"
		has_precipitation: false
		temperature: 2.0
		downfall: 0.0
		effects:
			fog_color: rgb(252, 191, 134)
			water_color: rgb(91, 153, 211)
			water_fog_color: rgb(134, 252, 236)
			sky_color: rgb(85, 247, 220)
			grass_color: rgb(91, 211, 110)
			foliage_color: rgb(6, 193, 34)
		spawners:
			creature:
				apply spawner for frog with weight 15 and with min count 2
		tags:
			apply to tag "minecraft:has_structure/village_desert"
		features:
			raw_generation:
				apply feature "wythers:terrain/placed_random_patch/diorite_cliffs"
				apply feature "beer:terrain/grass_to_sand"
				apply feature "beer:delta/beach_delta"
			underground_ores:
				apply feature "minecraft:ore_dirt"
				apply feature "minecraft:ore_coal_upper"
				apply feature "minecraft:ore_coal_lower"
				apply feature "minecraft:disk_sand"
				apply feature "minecraft:disk_clay"
				apply feature "minecraft:disk_gravel"
			vegetal_decoration:
				apply feature "beer:tree/palm_beach_palm"
				apply feature "minecraft:patch_waterlily"
				apply feature "beer:vegetation/patch_small_dripleaf"
```

</details>

<details>
  <summary>Visual Sample</summary>

<img width="966" alt="Screenshot 2025-01-28 at 4 09 14 PM" src="https://github.com/user-attachments/assets/cb1afc90-add1-4a3a-8465-3d9b69cbe8c8" />
<img width="966" alt="Screenshot 2025-01-28 at 4 10 01 PM" src="https://github.com/user-attachments/assets/4f71d15a-3fcb-4083-a30c-6e7c3f3e8807" />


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
