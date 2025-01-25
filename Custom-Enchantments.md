hold

# EXAMPLES:
## Wither Enchantment
Will apply a wither effect to mobs hit by a sword/axe enchanted with this.  
The level of the enchantment will determine how long to add the effect for (3 seconds * level).
```AppleScript
on load:
	if {-enchantment::wither} is not set:
		set {-enchantment::wither} to register enchantment:
			id: "my_pack:wither"
			description: "<light red>Wither"
			supported_items: "#minecraft:enchantable/sharp_weapon"
			primary_items: "#minecraft:enchantable/sword"
			exclusive_set: "#minecraft:exclusive_set/damage"
			max_level: 5
			weight: 10
			min_cost_base: 1
			min_cost_per_level_above_first: 11
			max_cost_base: 21
			max_cost_per_level_above_first: 11
			is_discoverable: true

on damage of mob by player:
	set {_level} to enchantment level of {-enchantment::wither} of attacker's tool
	if {_level} > 0:
		set {_time} to "%{_level} * 3% seconds" parsed as timespan
		apply wither to victim for {_time}

```