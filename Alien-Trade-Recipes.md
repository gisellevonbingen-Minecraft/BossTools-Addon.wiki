# Notice

**Aliens DOES NOT restock**

So, each recipe must either make infinite trades, or specify the number of trades per alien entity

# Recipe Type List

|order|name|description|
|-|-|-|
|1|[[alien_trading_itemstack\|Alien-Trade-Recipes#alien_trading_itemstack]]|simplest, itemstacks from itemstacks|
|2|[[alien_trading_enchantedbook\|Alien-Trade-Recipes#alien_trading_enchantedbook]]|enchanted book from itemstacks<br>can determine enchant level range|
|3|[[alien_trading_enchanteditem\|Alien-Trade-Recipes#alien_trading_enchanteditem]]|enchanted item from itemstacks<br>can determine result item, enchant level range|
|4|[[alien_trading_map\|Alien-Trade-Recipes#alien_trading_map]]|structure map from itemstacks<br>e.g.) Mansion or Monument|
|5|[[alien_trading_potioneditem\|Alien-Trade-Recipes#alien_trading_potioneditem]]|using for tipped arrow|
|6|[[alien_trading_dyeditem\|Alien-Trade-Recipes#alien_trading_dyeditem]]|dyeable item from itemstacks<br>e.g.) Leather Armors|

# Recipe Type Description

## Common

### Scheme

|order|key|description|
|-|-|-|
|1|type|alien_trading_XXX (XXX : each recipe type)|
|2|job|minecraft:XXX (XXX : alien's job, a.k.a. villager profession)|
|3|level|requirement of alien's level<br>1. novice<br>2. Apprentice<br>3. Journeyman<br>4. Expert<br>5. Master|
|4|xp|xp of alien's level|
|5|maxUses|number of trade available<br>Aliens DOES NOT restock<br>if empty, will be 9999999|
|6|priceMultiplier|discount ratio<br>if empty, will be 0.05|


## alien_trading_itemstack

### Scheme

|order|key|description|
|-|-|-|
|1|costA|first itemstack for trade<br>**can't be empty**|
|2|costB|secend itemstack for trade<br>can be empty<br>it will mean no need|
|3|result|result itemstack of trade<br>**can't be empty**<br>can declare NBT Tags|

### Example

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

## alien_trading_enchantedbook

## alien_trading_enchanteditem

## alien_trading_map

## alien_trading_potioneditem

## alien_trading_dyeditem