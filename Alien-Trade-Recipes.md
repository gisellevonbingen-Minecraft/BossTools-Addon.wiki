# Notice

**Aliens DOES NOT restock**

So, each recipe must either make infinite trades, or specify the number of trades per alien entity

# Recipe Type List

|order|name|description|
|-|-|-|
|1|[[alien_trading_itemstack\|Alien-Trade-Recipes#alien_trading_itemstack]]|simplest, itemstacks from itemstacks|
|2|[[alien_trading_enchantedbook\|Alien-Trade-Recipes#alien_trading_enchantedbook]]|enchanted book from itemstacks|
|3|[[alien_trading_enchanteditem\|Alien-Trade-Recipes#alien_trading_enchanteditem]]|enchanted item from itemstacks<br>can determine result item, enchant level range|
|4|[[alien_trading_map\|Alien-Trade-Recipes#alien_trading_map]]|structure map from itemstacks<br>e.g.) Mansion, Monument|
|5|[[alien_trading_potioneditem\|Alien-Trade-Recipes#alien_trading_potioneditem]]|using for tipped arrow|
|6|[[alien_trading_dyeditem\|Alien-Trade-Recipes#alien_trading_dyeditem]]|dyeable item from itemstacks<br>e.g.) Leather Armors|

# Recipe Type Description

## Common

### Scheme

|order|key|description|
|-|-|-|
|1|type|alien_trading_XXX (XXX : each recipe type)<br>**can't be empty**|
|2|job|minecraft:XXX (XXX : alien's job, a.k.a. villager profession)<br>**can't be empty**|
|3|level|requirement of alien's level<br>**can't be empty**<br>1. novice<br>2. Apprentice<br>3. Journeyman<br>4. Expert<br>5. Master|
|4|xp|xp of alien's level<br>**can't be empty**|
|5|maxUses|number of trade available<br>Aliens DOES NOT restock<br>if empty, will be 9999999|
|6|priceMultiplier|discount ratio<br>if empty, will be 0.05|


## alien_trading_itemstack

### Scheme

|order|key|description|
|-|-|-|
|1|type|boss_tools_giselle_addon:alien_trading_itemstack|
|2|costA|first itemstack for trade<br>**can't be empty**|
|3|costB|secend itemstack for trade<br>can be empty<br>it will mean 'no need'|
|4|result|result itemstack of trade<br>**can't be empty**<br>can declare NBT Tags|

### Example 1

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

### Example 2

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

## alien_trading_enchantedbook

### Scheme

|order|key|description|
|-|-|-|
|1|type|boss_tools_giselle_addon:alien_trading_enchantedbook|
|2|costA|first itemstack for trade<br>count will be base cost in trade|
|3|costB|secend itemstack for trade<br>mean 'no need' when empty|
|4|costBaseLevelMultiplier|additional cost per level<br>if empty, will be 3|
|5|costRangeBase|random additional cost range's start<br>if empty, will be 5|
|6|costRangeLevelMultiplier|random additional cost range's length per level<br>if empty, will be 10|
|7|costTreasureOnlyMultiplier|multiple cost when enchantment is treasure only<br>e.g.) Mending, FrostWalker<br>if empty, will be 2|

### Example 1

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

### Cost Evaluate (Advanced)

1. Alien select Enchantment type, level
1. Create a temporary variable with name 'COST'
1. 'COST' is 'costA's count + (level * costBaseLevelMultiplier)
1. (costRangeBase + level * costRangeLevelMultiplier) will be additional cost range
1. Select random value in additional cost range<br>0 ~ range(exclusive)
1. Add that value to 'COST'
1. If type is treasure only, multiply costTreasureOnlyMultiplier to 'COST'
1. finally, 'COST' will be 'costA's count when trade

### Cost Evaluate (Example)

Precondition

1. Enchantment = Unbreaking II
1. costA = minecraft:emerald x 2
1. costB = minecraft:book
1. costBaseLevelMultiplier = 3
1. costRangeBase = 5
1. costRangeLevelMultiplier = 10

Scenario

1. 'COST' is 2 (from emeraldx2)
1. Add 6 to 'COST' (from II * 3)
1. Add random value in additional cost range<br>0 ~ 25(5 + 20, exclusive)
1. 'COST' is in range 6 ~ 31(exclusive)
1. Finally, trade itemstack will be like below

* CostA = minecraft:emerald x {6 ~ 31(exclusive)}
* CostB = minecraft:book
* Result = minecraft:enchanted_book (Unbreaking II)

## alien_trading_enchanteditem

### Scheme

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

### Example 1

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

### Cost Evaluate (Advanced)

1. Select level in range<br>min = base, max = base + range<br>min ~ max(exclusive)
1. 'COST' will be 'costA's count + (level * costBaseLevelMultiplier)
1. (costRangeBase + level * costRangeLevelMultiplier) will be additional cost range
1. Select random value in additional cost range<br>0 ~ range(exclusive)
1. Add that value to 'COST'
1. finally, 'COST' will be 'costA's count when trade

### Cost Evaluate (Example)

Precondition

1. selected level is 19
1. costA = minecraft:emerald x 2
1. result = minecraft:iron_sword
1. costBaseLevelMultiplier = 1
1. costRangeBase = 10
1. costRangeLevelMultiplier = 1

Scenario

1. 'COST' is 2 (from emeraldx2)
1. Add 19 to 'COST' (from 19 * 1, level * costBaseLevelMultiplier)
1. Add random value in additional cost range<br>0 ~ 29(10 + 19, exclusive)
1. 'COST' is in range 21 ~ 50(exclusive)
1. Finally, trade itemstack will be like below

* CostA = minecraft:emerald x {21 ~ 50(exclusive)}
* CostB = not needed
* Result = minecraft:iron_sword (Random Enchantments in level 19)

## alien_trading_map

### Scheme

|order|key|description|
|-|-|-|
|1|type|boss_tools_giselle_addon:alien_trading_map|
|2|costA|first itemstack for trade|
|3|costB|secend itemstack for trade<br>mean 'no need' when empty|
|4|result#structureName|structure name<br>e.g.) Mansion, Monument, Stronghold|
|5|result#mapDecorationType|target decoration in map gui<br>no meaning, just decoration|

### Example 1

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

### Example 2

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

## alien_trading_potioneditem

## alien_trading_dyeditem