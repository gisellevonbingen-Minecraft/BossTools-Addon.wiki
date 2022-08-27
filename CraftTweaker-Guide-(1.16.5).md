# Notice

1. \<recipetype:XXX:YYY\>.removeRecipe(IItemStack) is not working
2. getRecipesByOutput is not working too

# Recipe Type List

1. [[Compressing\|CraftTweaker-Guide-(1.16.5)#1-compressig]]
2. [[Fuel Refining\|CraftTweaker-Guide-(1.16.5)#2-fuel-refining]]
3. [[Generating\|CraftTweaker-Guide-(1.16.5)#3-generating]]
4. [[Oxygen Loader / Oxygen Bubble Distributor\|CraftTweaker-Guide-(1.16.5)#4-oxygen-loader--oxygen-bubble-distributor]]
5. [[NASA Workbenching\|CraftTweaker-Guide-(1.16.5)#5-nasa-workbenching]]
6. [[Space Station\|CraftTweaker-Guide-(1.16.5)#6-space-station]]
7. [[Alien Trading\|CraftTweaker-Guide-(1.16.5)#7-alien-trading]]
8. [[Rolling\|CraftTweaker-Guide-(1.16.5)#8-rolling]]
9. [[Extruding\|CraftTweaker-Guide-(1.16.5)#9-extruding]]

# Recipe Type Description

## 1. Compressig

Uses at: Compressor, Advanced Compressor(Compressing Mode)

**Methods**

### 1. addJSONRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|JSON Object|recipe's json data|

_JSON Scheme_

|order|name|type|description|
|-|-|-|-|
|1|output|IItemStack|output itemstack|
|2|input|JSON Object|input data<br>include Ingredient|
|3|cookTime|int|processing duration [ticks]|

_Example_

```JS
<recipetype:boss_tools:compressing>.addJSONRecipe("compressing_test_1", {
	"output": { "item": "minecraft:diamond" },
	"input": { "ingredient": { "tag": "minecraft:coals" } },
	"cookTime": 200
});
```

![image](https://user-images.githubusercontent.com/44163945/185734712-ebceebb4-48df-4241-b24e-70be3bd66405.png)

### 2. addRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|output|IItemStack|output itemstack|
|3|input|IIngredient|intput ingredient|
|4|cookTime|int|processing duration [ticks]<br>if empty, will be 200|

_Example_

```JS
<recipetype:boss_tools:compressing>.addRecipe("compressing_test_2",
	<item:mekanism:dust_charcoal>,
	<tag:items:forge:dusts/wood>
);

<recipetype:boss_tools:compressing>.addRecipe("compressing_test_3",
	<item:boss_tools:compressed_steel>,
	<tag:items:forge:nuggets/steel>,
	50
);
```

![image](https://user-images.githubusercontent.com/44163945/185735008-62d89ddf-5007-47d6-b929-9f9353676b77.png)

![image](https://user-images.githubusercontent.com/44163945/185735069-20921df4-e5d3-49eb-8a3c-f999bdf2664e.png)

## 2. Fuel Refining

Uses at: Fuel Refinery

**Methods**

### 1. addJSONRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|JSON Object|recipe's json data|

_JSON Scheme_

|order|name|type|description|
|-|-|-|-|
|1|output|JSON Object|output fluid (name or tag) with amount|
|2|input|JSON Object|input fluid (name or tag) with amount|

_Example_

```JS
<recipetype:boss_tools:fuelrefining>.addJSONRecipe("fuelrefining_test_1", {
	"output": {
		"name": "boss_tools:fuel",
		"amount": 2
	},
	"input": {
		"tag": "tconstruct:blazing_blood",
		"amount": 2
	},
   
});
```

![image](https://user-images.githubusercontent.com/44163945/185735719-2ddd4cca-c19e-47c7-86e5-8368943aa724.png)

### 2. addRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|fluidOutput|IFluidStack|output fluidstack|
|3|fluidInput|IFluidStack<br>or CTFluidIngredient<br>or MCTag\<Fluid\><br>or MCTagWithAmount\<Fluid\>|intput fluid ingredient|

_Example_

```JS
<recipetype:boss_tools:fuelrefining>.addRecipe("fuelrefining_test_2",
	<fluid:boss_tools:fuel> * 3,
	<fluid:minecraft:lava> * 5
);

<recipetype:boss_tools:fuelrefining>.addRecipe("fuelrefining_test_3",
	<fluid:boss_tools:fuel> * 5,
	<tag:fluids:tconstruct:slime> * 3
);
```

![image](https://user-images.githubusercontent.com/44163945/185735902-cf30299e-328e-4d12-80db-1ddf9d2297fd.png)

![image](https://user-images.githubusercontent.com/44163945/185735861-9e2dcd01-eefd-4c2a-afbb-8e225d084ef2.png)

## 3. Generating

Uses at: Coal Generator

**Methods**

### 1. addJSONRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|JSON Object|recipe's json data|

_JSON Scheme_

|order|name|type|description|
|-|-|-|-|
|1|burnTime|int|generating duration [ticks]|
|2|input|JSON Object|input data<br>include Ingredient|

_Example_

```JS
<recipetype:boss_tools:generating>.addJSONRecipe("generating_test_1", {
	"burnTime": 1998,
	"input": { "ingredient": { "item": "minecraft:lava_bucket" } } 
});
```

![image](https://user-images.githubusercontent.com/44163945/185736259-17cfaf9e-c9d5-4ec1-9e86-62b639619fb8.png)

### 2. addRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|burnTime|int|generating duration [ticks]|
|3|input|IIngredient|input ingredient|

_Example_

```JS
<recipetype:boss_tools:generating>.addRecipe("generating_test_2",
	19998,
	item:tconstruct:blazing_blood_bucket>
);

<recipetype:boss_tools:generating>.addRecipe("generating_test_3",
	25,
	<tag:items:forge:dusts/wood>
);
```

![image](https://user-images.githubusercontent.com/44163945/185736517-ab1a813f-70fd-4db4-a1a7-d9640b1f955c.png)

![image](https://user-images.githubusercontent.com/44163945/185736521-d6acd5ab-b40f-4081-8459-7f07d716d950.png)

## 4. Oxygen Loader / Oxygen Bubble Distributor

Uses at: Oxygen Loader, Oxygen Bubble Distributor

**Methods**

### 1. addJSONRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|JSON Object|recipe's json data|

_JSON Scheme_

|order|name|type|description|
|-|-|-|-|
|1|oxygen|int|output oxygen amount|
|2|input|JSON Object|input fluid (name or tag) with amount|

_Example_

```JS
<recipetype:boss_tools:oxygenloader>.addJSONRecipe("oxygenloader_test_1", {
	"oxygen": 25,
	"input": { "name": "minecraft:lava", "amount": 5 }
});

<recipetype:boss_tools:oxygenbubbledistributor>.addJSONRecipe("oxygenbubbledistributor_test_1", {
	"oxygen": 20,
	"input": { "name": "minecraft:lava", "amount": 1 }
});
```

_Oxygen Loader_

![image](https://user-images.githubusercontent.com/44163945/185739175-72f49f07-4f5a-4c31-a514-ea2167223d63.png)

_Oyxgen Bubble Distributor_

![image](https://user-images.githubusercontent.com/44163945/185739178-47e48bf0-600a-4041-9577-162d26d6fd78.png)

### 2. addRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|oxygenOutput|int|output oxygen amount|
|3|fluidInput|IFluidStack<br>or CTFluidIngredient<br>or MCTag\<Fluid\><br>or MCTagWithAmount\<Fluid\>|intput fluid ingredient|

_Example_

```JS
<recipetype:boss_tools:oxygenloader>.addRecipe("oxygenloader_test_2",
	100,
	tag:fluids:forge:milk> * 5
);

<recipetype:boss_tools:oxygenbubbledistributor>.addRecipe("oxygenbubbledistributor_test_2",
	80,
	<tag:fluids:forge:milk>
);
```

_Oxygen Loader_

![image](https://user-images.githubusercontent.com/44163945/185739742-b7e886c3-1b77-4d09-87a2-f76bbb26ef41.png)

_Oxygen Bubble Distributor_

![image](https://user-images.githubusercontent.com/44163945/185739747-3fa6bf24-3845-44b5-918a-d03cfee4fd54.png)

### 3. addRecipePair

this method will add loader/bubble distributor recipes using same input at once

_Method Scheme 1_

defaultly, bubble distributor's oxygen is 4 times of loader<br>
<recipetype:boss_tools:oxygenloader>, oxygenbubbledistributor both useable

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|loaderOxygen|int|oxygen loader's output oxygen amount|
|3|fluidInput|IFluidStack<br>or CTFluidIngredient<br>or MCTag\<Fluid\><br>or MCTagWithAmount\<Fluid\>|intput fluid ingredient|

_Method Scheme 2_

set each recipe's output amount at once

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|loaderOxygen|int|oxygen loader's output oxygen amount|
|3|bubbleDistributor|int|oxygen bubble distributor's output oxygen amount|
|4|fluidInput|IFluidStack<br>or CTFluidIngredient<br>or MCTag\<Fluid\><br>or MCTagWithAmount\<Fluid\>|intput fluid ingredient|

_Example_

```JS
<recipetype:boss_tools:oxygenloader>.addRecipePair("oxygenpair_test_1",
	5,
	<tag:fluids:forge:experience> * 2
);

/* same with this
<recipetype:boss_tools:oxygenbubbledistributor>.addRecipePair("oxygenpair_test_2",
	5,
	20,
	<tag:fluids:forge:experience> * 2
);
*/
```

_Oxygen Loader_

![image](https://user-images.githubusercontent.com/44163945/185741014-fab0691b-8297-44e2-9949-4b02c8ecbfef.png)

_Oxygen Bubble Distributor_

![image](https://user-images.githubusercontent.com/44163945/185741020-8dbe9b5d-9152-4bad-a4ea-8b725ed039e6.png)

## 5. NASA Workbenching

Uses at: NASA Workbench

### Rocket Parts

These rocket parts are Space-BossTools's built-in parts

|order|name|with bracket|
|-|-|-|
|1|boss_tools:nose|<rocket_part:boss_tools:nose>|
|2|boss_tools:body|<rocket_part:boss_tools:body>|
|3|boss_tools:tank|<rocket_part:boss_tools:tank>|
|4|boss_tools:fin_left|<rocket_part:boss_tools:fin_left>|
|5|boss_tools:fin_right|<rocket_part:boss_tools:fin_right>|
|6|boss_tools:engine|<rocket_part:boss_tools:engine>|

![image](https://user-images.githubusercontent.com/44163945/185742045-7acb373c-59f8-49ac-96c4-f6430a5a7d53.png)

Other mods can register own Rocket Part<br>
But NASA Workbench is use their 6 part only<br>
Each part's slots are placed left to right, up to down

**Methods**

### 1. addJSONRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|JSON Object|recipe's json data|

_JSON Scheme_

|order|name|type|description|
|-|-|-|-|
|1|output|IItemStack|output itemstack|
|2|input|JSON Object|input data<br>include Part Ingredients|

* RocketParts and Ingredients can skippable
* See Example

_Part Ingredients JSON Scheme_

|order|name|type|description|
|-|-|-|-|
|1|key|String|rocket part's resource location|
|2|value|Array of IItemStack|part ingredients|

_Example_

```JS
<recipetype:boss_tools:workbenching>.addJSONRecipe("workbenching_test_1", {
	"output": { "item": "boss_tools:rover" },
	"input": {
		"parts": {
			"boss_tools:nose": [
				{ "tag": "forge:gems/lapis" }
			],
			"boss_tools:body": [
				{ "tag": "forge:plates/iron" },
				{ "tag": "forge:plates/iron" },
				{ "tag": "forge:plates/iron" },
				{ "tag": "forge:plates/iron" },
				{ "tag": "forge:plates/iron" },
				{ "tag": "forge:plates/iron" }
			],
			"boss_tools:tank": [
				{ "item": "minecraft:bucket" },
				{ "item": "minecraft:bucket" }
			],
			"boss_tools:fin_left": [
				{ "item": "boss_tools:wheel" },
				{ "item": "boss_tools:wheel" }
			],
			"boss_tools:fin_right": [
				{ "item": "boss_tools:wheel" },
				{ "item": "boss_tools:wheel" }
			],
			"boss_tools:engine": [
				{ "item": "minecraft:furnace" }
			]
		}
	}
});
```

![image](https://user-images.githubusercontent.com/44163945/185741791-65007b95-297c-43b6-8a47-5170115288d3.png)

_Example 2 (RocketParts and Ingredients skipped)_

```JS
<recipetype:boss_tools:workbenching>.addJSONRecipe("workbenching_test_2", {
	"output": { "item": "minecraft:enchanting_table", count: 2 },
	"input": {
		"parts": {
			"boss_tools:nose": [
				{ "item": "minecraft:book" }
			],
			"boss_tools:body": [
				{ "tag": "forge:obsidian" },
				{ "tag": "forge:obsidian" },
				{ "tag": "forge:obsidian" },
				{ "tag": "forge:obsidian" }
			],
			"boss_tools:fin_left": [
				{ "tag": "forge:gems/diamond" }
			],
			"boss_tools:fin_right": [
				{ "tag": "forge:gems/diamond" }
			]
		}
	}
});
```

![image](https://user-images.githubusercontent.com/44163945/185742847-222fc4d2-d386-4c62-abb4-e25a1c4e9fda.png)

### 2. addRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|output|IItemStack|output itemstack|
|3|input|RocketPart[IIngredient[]]|array of input ingredients with rocket part|

_Example 1_

```JS
<recipetype:boss_tools:workbenching>.addRecipe("workbenching_test_3",
	<item:minecraft:beetroot_soup>,
	{
		<rocket_part:boss_tools:body> : [
			<item:minecraft:beetroot>,
			<item:minecraft:beetroot>,
			<item:minecraft:beetroot>,
			<item:minecraft:beetroot>,
			<item:minecraft:beetroot>,
			<item:minecraft:beetroot>
		],
		<rocket_part:boss_tools:engine>: [
			<item:minecraft:bowl>
		]
	}
);
```

![image](https://user-images.githubusercontent.com/44163945/185742986-851f1ed9-d695-4e20-9d60-7933e2b9121c.png)

_Example 2_

```JS
<recipetype:boss_tools:workbenching>.addRecipe("workbenching_test_4",
	<item:boss_tools:rocket_t1>,
	{
		<rocket_part:boss_tools:nose> : [
			<tag:items:forge:gems/diamond>
		],
		<rocket_part:boss_tools:body> : [
			<item:minecraft:potato>,
			<item:minecraft:potato>,
			<item:minecraft:potato>,
			<item:minecraft:potato>,
			<item:minecraft:potato>,
			<item:minecraft:potato>
		],
		<rocket_part:boss_tools:tank> : [
			<item:minecraft:baked_potato>,
			<item:minecraft:baked_potato>
		],
		<rocket_part:boss_tools:fin_left> : [
			<item:boss_tools:rocket_fin>
		],
		<rocket_part:boss_tools:fin_right>: [
			<item:boss_tools:rocket_fin>
		],
		<rocket_part:boss_tools:engine> : [
			<item:minecraft:furnace>
		]
	}
);
```

![image](https://user-images.githubusercontent.com/44163945/185742990-07948fa7-5043-493f-9aa7-c63a3b48cdaa.png)

## 6. Space Station

Change Space Station craftion ingredients

Space Station's recipe is always exist only one<br>
So, please don't remove recipes,<br>
If you want change recipe, just call 'setJSONReipe' or 'setRecipe'

**Methods**

### 1. setJSONRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|data|JSON Object|recipe's json data|

_JSON Scheme_

|order|name|type|description|
|-|-|-|-|
|1|ingradients|JSON ARRAY|array of Ingredient|

_Example_

```JS
<recipetype:boss_tools_giselle_addon:space_station>.setJSONRecipe({
	"ingredients": [
		{ "ingredient": { "tag": "forge:gems/diamond" }, "count": 60 },
		{ "ingredient": { "tag": "forge:ingots/steel" }, "count": 16 },
		{ "ingredient": { "tag": "forge:plates/iron" } , "count": 12 },
		{ "ingredient": { "tag": "forge:plates/desh" } , "count": 40 }
	]
});
```

![image](https://user-images.githubusercontent.com/44163945/185745096-303937f8-19f5-4bd9-ac74-3dd188136577.png)

![image](https://user-images.githubusercontent.com/44163945/185745104-69999e5d-e4d3-4e15-9d87-447ea9d06e46.png)

### 2. setRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|input|Array of IIngredient<br>or IIngredientWithAmount<br>or MCTagWithAmount\<Item\><br>or MCTag\<Item\>|input item ingredients|

_Example_

```JS
<recipetype:boss_tools_giselle_addon:space_station>.setRecipe([
	<tag:items:forge:storage_blocks/iron> * 5, 
	<item:minecraft:diamond_block> * 3, 
	<item:boss_tools:nasa_workbench>
]);
```

![image](https://user-images.githubusercontent.com/44163945/185745431-166bcd6a-60c5-48c3-9266-58a507724515.png)

![image](https://user-images.githubusercontent.com/44163945/185745435-ffd2a1dc-e421-443e-9dac-9165dc192c42.png)

## 7. Alien Trading

Change Alien's trade offer list

**Methods**

### 1. removeByJob

Remove all trades in that job

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|job|String or Profession|alien job (a.k.a Profession)|

_Example_

```JS
boss_tools_alien_trading.removeByJob("minecraft:fletcher");

boss_tools_alien_trading.removeByJob(<profession:minecraft:cleric>);
```

### 2. removeByJobWithLevel

Remove all trades matching job and level

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|job|String or Profession|alien job (a.k.a Profession)|
|2|level|int|removing level|

_Example_

```JS
boss_tools_alien_trading.removeByJobWithLevel("minecraft:fletcher", 1);

boss_tools_alien_trading.removeByJobWithLevel(<profession:minecraft:cleric>, 2);
```
### 3. addJSONRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|JSON Object|recipe's json data|


_JSON Scheme_

Pls, see this document https://github.com/gisellevonbingen/Minecraft-BossTools-Addon/wiki/Alien-Trade-Recipes-(1.16.5)

_Example_

```JS
boss_tools_alien_trading.addJSONRecipe("alien_trading_test_1", {
	"type": "boss_tools_giselle_addon:alien_trading_itemstack",
	"job": "minecraft:fletcher",
	"level": 1,
	"xp": 1,
	"costA": { "item": "minecraft:emerald" },
	"result": { "item": "minecraft:arrow", "count": 16 }
});
```

![image](https://user-images.githubusercontent.com/44163945/185746209-8795c849-a544-4d9d-a266-27aac9473dfc.png)

## 8. Rolling

Uses at: Advanced Compressor(Rolling Mode)

**Methods**

### 1. addJSONRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|JSON Object|recipe's json data|

_JSON Scheme_

|order|name|type|description|
|-|-|-|-|
|1|output|IItemStack|output itemstack|
|2|input|JSON Object|input data<br>include Ingredient|
|3|cookTime|int|processing duration [ticks]|

_Example_

```JS
<recipetype:boss_tools_giselle_addon:rolling>.addJSONRecipe("rolling_test_1", {
	"output": { "item": "minecraft:oak_pressure_plate" },
	"input": { "ingredient": { "item": "minecraft:oak_planks" } },
	"cookTime": 200
});
```

![image](https://user-images.githubusercontent.com/44163945/185756231-23a8c98f-0b66-4a87-ab17-165a872c9817.png)

### 2. addRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|output|IItemStack|output itemstack|
|3|input|IIngredient|intput ingredient|
|4|cookTime|int|processing duration [ticks]<br>if empty, will be 200|

_Example_

```JS
<recipetype:boss_tools_giselle_addon:rolling>.addRecipe("rolling_test_2",
	<item:minecraft:stone_pressure_plate>,
	<item:minecraft:stone>,
	50
);
```

![image](https://user-images.githubusercontent.com/44163945/185756255-661394a6-06ba-4781-b3c0-4ae8f4a06ecc.png)

## 9. Extruding

Uses at: Advanced Compressor(Extruding Mode)

**Methods**

### 1. addJSONRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|JSON Object|recipe's json data|

_JSON Scheme_

|order|name|type|description|
|-|-|-|-|
|1|output|IItemStack|output itemstack|
|2|input|JSON Object|input data<br>include Ingredient|
|3|cookTime|int|processing duration [ticks]|

_Example_

```JS
<recipetype:boss_tools_giselle_addon:extruding>.addJSONRecipe("extruding_test_1", {
	"output": { "item": "minecraft:stick", count: 2 },
	"input": { "ingredient": { "tag": "minecraft:planks" } },
	"cookTime": 50
});
```

![image](https://user-images.githubusercontent.com/44163945/185756615-4c83ec40-e2b1-4c41-abd0-6d3171bb70d6.png)

### 2. addRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|output|IItemStack|output itemstack|
|3|input|IIngredient|intput ingredient|
|4|cookTime|int|processing duration [ticks]<br>if empty, will be 50|

_Example_

```JS
<recipetype:boss_tools_giselle_addon:extruding>.addRecipe("extruding_test_2",
	<item:minecraft:string> * 4,
	<tag:items:minecraft:wool>
);
```

![image](https://user-images.githubusercontent.com/44163945/185756837-3a8d62b0-f29e-4e4a-bdb7-028082153e8c.png)
