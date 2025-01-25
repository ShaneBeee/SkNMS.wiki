# EXAMPLES:

## Swampy Swamp
This biome has similarities to the vanilla swamp biome, but with a yellowish water, brown leaves, and a yellow fog.
<details>
  <summary>Code</summary>
  
```applescript
on load:
	if {-biomes::swampy_swamp} is not set:
		set {-biomes::swampy_swamp} to register new biome:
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