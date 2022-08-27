# Notice

**Aliens DOES NOT restock**

So, each recipe must either make infinite trades, or specify the number of trades per alien entity

Some recipes result can random
if you want specified result, use type 'alien_trading_itemstack' and declare NBT Tag

# Recipe Type List

|name|description|
|-|-|
|[[1. alien_trading_itemstack\|Alien-Trade-Recipes-(1.16.5)#1-alien_trading_itemstack]]|simplest, itemstacks from itemstacks|
|[[2. alien_trading_enchantedbook\|Alien-Trade-Recipes-(1.16.5)#2-alien_trading_enchantedbook]]|enchanted book from itemstacks|
|[[3. alien_trading_enchanteditem\|Alien-Trade-Recipes-(1.16.5)#3-alien_trading_enchanteditem]]|enchanted item from itemstacks<br>can determine result item, enchant level range|
|[[4. alien_trading_map\|Alien-Trade-Recipes-(1.16.5)#4-alien_trading_map]]|structure map from itemstacks<br>e.g.) Mansion, Monument|
|[[5. alien_trading_potioneditem\|Alien-Trade-Recipes-(1.16.5)#5-alien_trading_potioneditem]]|using for tipped arrows, potions|
|[[6. alien_trading_dyeditem\|Alien-Trade-Recipes-(1.16.5)#6-alien_trading_dyeditem]]|dyeable item from itemstacks<br>e.g.) Leather Armors|

# Recipe Type Description

## Common

**Scheme**

|order|key|description|
|-|-|-|
|1|type|alien_trading_XXX (XXX : each recipe type)<br>**can't be empty**|
|2|job|minecraft:XXX (XXX : alien's job, a.k.a. villager profession)<br>**can't be empty**|
|3|level|requirement of alien's level<br>**can't be empty**<br>1. novice<br>2. Apprentice<br>3. Journeyman<br>4. Expert<br>5. Master|
|4|xp|xp of alien's level<br>**can't be empty**|
|5|maxUses|number of trade available<br>Aliens DOES NOT restock<br>if empty, will be 9999999|
|6|priceMultiplier|discount ratio<br>if empty, will be 0.05|


## 1. alien_trading_itemstack

**Description**

1. simplest, itemstacks from itemstacks

**Scheme**

|order|key|description|
|-|-|-|
|1|type|boss_tools_giselle_addon:alien_trading_itemstack|
|2|costA|first itemstack for trade<br>**can't be empty**|
|3|costB|secend itemstack for trade<br>can be empty<br>it will mean 'no need'|
|4|result|result itemstack of trade<br>**can't be empty**<br>can declare NBT Tags|

**Example 1**

```json
{
	"type": "boss_tools_giselle_addon:alien_trading_itemstack",
	"job": "minecraft:fletcher",
	"level": 1,
	"xp": 1,
	"costA": {
		"item": "minecraft:emerald"
	},
	"result": {
		"item": "minecraft:arrow",
		"count": 16
	}
}
```

**Example 2**

```json
{
	"type": "boss_tools_giselle_addon:alien_trading_itemstack",
	"job": "minecraft:fisherman",
	"level": 1,
	"xp": 1,
	"costA": {
		"item": "minecraft:emerald"
	},
	"costB": {
		"item": "minecraft:cod",
		"count": 6
	},
	"result": {
		"item": "minecraft:cooked_cod",
		"count": 6
	}
}
```

## 2. alien_trading_enchantedbook

**Description**

1. enchanted book from itemstacks
1. enchantment is random

**Scheme**

|order|key|description|
|-|-|-|
|1|type|boss_tools_giselle_addon:alien_trading_enchantedbook|
|2|costA|first itemstack for trade<br>count will be base cost in trade|
|3|costB|secend itemstack for trade<br>mean 'no need' when empty|
|4|costBaseLevelMultiplier|additional cost per level<br>if empty, will be 3|
|5|costRangeBase|random additional cost range's start<br>if empty, will be 5|
|6|costRangeLevelMultiplier|random additional cost range's length per level<br>if empty, will be 10|
|7|costTreasureOnlyMultiplier|multiple cost when enchantment is treasure only<br>e.g.) Mending, FrostWalker<br>if empty, will be 2|

**Example 1**

```json
{
	"type": "boss_tools_giselle_addon:alien_trading_enchanteditem",
	"job": "minecraft:armorer",
	"level": 4,
	"xp": 15,
	"priceMultiplier": 0.2,
	"costA": {
		"item": "minecraft:emerald",
		"count": 8
	},
	"result": {
		"item": "minecraft:diamond_boots"
	}
}
```

**Cost Evaluate (Advanced)**

1. Alien select Enchantment type, level
1. Create a temporary variable with name 'COST'
1. 'COST' is 'costA's count + (level * costBaseLevelMultiplier)
1. (costRangeBase + level * costRangeLevelMultiplier) will be additional cost range
1. Select random value in additional cost range<br>0 ~ range(exclusive)
1. Add that value to 'COST'
1. If type is treasure only, multiply costTreasureOnlyMultiplier to 'COST'
1. finally, 'COST' will be 'costA's count when trade

**Cost Evaluate (Example)**

_Precondition_

1. Enchantment = Unbreaking II
1. costA = minecraft:emerald x 2
1. costB = minecraft:book
1. costBaseLevelMultiplier = 3
1. costRangeBase = 5
1. costRangeLevelMultiplier = 10

_Scenario_

1. 'COST' is 2 (from emeraldx2)
1. Add 6 to 'COST' (from II * 3)
1. Add random value in additional cost range<br>0 ~ 25(5 + 20, exclusive)
1. 'COST' is in range 6 ~ 31(exclusive)
1. Finally, trade itemstack will be like below

* CostA = minecraft:emerald x {6 ~ 31(exclusive)}
* CostB = minecraft:book
* Result = minecraft:enchanted_book (Unbreaking II)

## 3. alien_trading_enchanteditem

**Description**

1. enchanted item from itemstacks
1. enchantment is random

**Scheme**

|order|key|description|
|-|-|-|
|1|type|boss_tools_giselle_addon:alien_trading_enchanteditem|
|2|costA|first itemstack for trade<br>count will be base cost in trade|
|3|costB|secend itemstack for trade<br>mean 'no need' when empty|
|4|levelBase|enchantments level base<br>if empty, will be 5|
|5|levelRange|enchantments level range<br>if empty, will be 15|
|6|costBaseLevelMultiplier|additional cost per level<br>if empty, will be 1|
|7|costRangeBase|random additional cost range's start<br>if empty, will be 0|
|8|costRangeLevelMultiplier|random additional cost range's length per level<br>if empty, will be 0|

**Example 1**

```json
{
	"type": "boss_tools_giselle_addon:alien_trading_enchanteditem",
	"job": "minecraft:weaponsmith",
	"level": 4,
	"xp": 15,
	"priceMultiplier": 0.2,
	"costA": {
		"item": "minecraft:emerald",
		"count": 12
	},
	"result": {
		"item": "minecraft:diamond_axe"
	}
}
```

**Cost Evaluate (Advanced)**

1. Select level in range<br>min = base, max = base + range<br>min ~ max(exclusive)
1. 'COST' will be 'costA's count + (level * costBaseLevelMultiplier)
1. (costRangeBase + level * costRangeLevelMultiplier) will be additional cost range
1. Select random value in additional cost range<br>0 ~ range(exclusive)
1. Add that value to 'COST'
1. finally, 'COST' will be 'costA's count when trade

**Cost Evaluate (Example)**

_Precondition_

1. selected level is 19
1. costA = minecraft:emerald x 2
1. result = minecraft:iron_sword
1. costBaseLevelMultiplier = 1
1. costRangeBase = 10
1. costRangeLevelMultiplier = 1

_Scenario_

1. 'COST' is 2 (from emeraldx2)
1. Add 19 to 'COST' (from 19 * 1, level * costBaseLevelMultiplier)<br>'COST' be 21 in this step
1. Add random value in additional cost range<br>it range's max values is 'costRangeBase + (level * costRangeLevelMuliplier)'<br>so will be 0 ~ 29(10 + 1 * 19, exclusive)
1. 'COST' is in range 21 ~ 50(exclusive)
1. Finally, trade itemstack will be like below

* CostA = minecraft:emerald x {21 ~ 50(exclusive)}
* CostB = not needed
* Result = minecraft:iron_sword (Random Enchantments in level 19)

## 4. alien_trading_map

**Description**

1. structure map from itemstacks
1. Warning: Alien's trades be determine when entity spawned<br>
So when entity spawn, if structure not exist in world, display as 'Unknown Map' at trade result

**Scheme**

|order|key|description|
|-|-|-|
|1|type|boss_tools_giselle_addon:alien_trading_map|
|2|costA|first itemstack for trade|
|3|costB|secend itemstack for trade<br>mean 'no need' when empty|
|4|result#structureName|structure name<br>e.g.) Mansion, Monument, Stronghold|
|5|result#mapDecorationType|target decoration in map gui<br>no meaning, just decoration|

**Example 1**

```json
{
	"type": "boss_tools_giselle_addon:alien_trading_map",
	"job": "minecraft:cartographer",
	"level": 2,
	"xp": 5,
	"costA": {
		"item": "minecraft:emerald",
		"count": 12
	},
	"costB": {
		"item": "minecraft:compass"
	},
	"result": {
		"structureName": "monument",
		"mapDecorationType": "monument"
	}
}
```

**Example 2**

```json
{
	"type": "boss_tools_giselle_addon:alien_trading_map",
	"job": "minecraft:cartographer",
	"level": 3,
	"xp": 10,
	"costA": {
		"item": "minecraft:emerald",
		"count": 12
	},
	"costB": {
		"item": "minecraft:compass"
	},
	"result": {
		"structureName": "mansion",
		"mapDecorationType": "mansion"
	}
}
```

## 5. alien_trading_potioneditem

**Description**

1. using for tipped arrows, potions, splash potions. etc.
1. can use other mods item what use Minecraft Potion API
So when entity spawn, if structure not exist in world, display as 'Unknown Map' at trade result
1. potion type is random

**Scheme**

|order|key|description|
|-|-|-|
|1|type|boss_tools_giselle_addon:alien_trading_potioneditem|
|2|costA|first itemstack for trade|
|3|costB|secend itemstack for trade<br>mean 'no need' when empty|
|4|result|result itemstack of trade<br>**can't be empty**<br>can declare NBT Tags|

**Example 1**

```json
{
	"type": "boss_tools_giselle_addon:alien_trading_potioneditem",
	"job": "minecraft:fletcher",
	"level": 5,
	"xp": 30,
	"costA": {
		"item": "minecraft:emerald",
		"count": 2
	},
	"costB": {
		"item": "minecraft:arrow",
		"count": 5
	},
	"result": {
		"item": "minecraft:tipped_arrow",
		"count": 5
	}
}
```

**Example 2**

```json
{
	"type": "boss_tools_giselle_addon:alien_trading_potioneditem",
	"job": "minecraft:cleric",
	"level": 1,
	"xp": 1,
	"costA": {
		"item": "minecraft:emerald"
	},
	"result": {
		"item": "minecraft:splash_potion"
	}
}
```

## 6. alien_trading_dyeditem

**Description**

1. dyeable item from itemstacks<br>e.g.) Leather Armors
1. can use other mods item what use Minecraft IDyeableArmorItem API
1. color is random
1. maximum 2 colors using chance<br>if fail chance test, item will not dye

**Scheme**

|order|key|description|
|-|-|-|
|1|type|boss_tools_giselle_addon:alien_trading_potioneditem|
|2|costA|first itemstack for trade|
|3|costB|secend itemstack for trade<br>mean 'no need' when empty|
|4|result|result itemstack of trade<br>**can't be empty**<br>can declare NBT Tags|
|5|chance1|chance of dye first color<br>when empty, will be 0.7 => 70%|
|6|chance2|chance of dye second color<br>when empty, will be 0.8 => 80%|

**Example 1**

```json
{
	"type": "boss_tools_giselle_addon:alien_trading_dyeditem",
	"job": "minecraft:leatherworker",
	"level": 1,
	"xp": 1,
	"costA": {
		"item": "minecraft:emerald",
		"count": 7
	},
	"result": {
		"item": "minecraft:leather_chestplate"
	}
}
```
