# Notice

0. after 1.18.2
1. \<recipetype:XXX:YYY\>.removeRecipe(IItemStack) is not working
2. getRecipesByOutput is not working too
3. this page show recipes added from addon

# Recipe Type List

1. [[Rolling\|CraftTweaker-Guide-(1.18.2~)#1-rolling]]
2. [[Extruding\|CraftTweaker-Guide-(1.18.2~)#2-extruding]]

# Recipe Type Description

## 1. Rolling

Uses at: Advanced Compressor(Rolling Mode)

**Methods**

### 1. addJsonRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|Json Object|recipe's json data|

_Json Scheme_

|order|name|type|description|
|-|-|-|-|
|1|output|IItemStack|output itemstack|
|2|input|IIngredient|input ingredient|
|3|cookTime|int|processing duration [ticks]<br>if empty, will be 200|

_Example_

```JS
<recipetype:beyond_earth_giselle_addon:rolling>.addJsonRecipe("rolling_test_1", {
	"output": { "item": "minecraft:oak_pressure_plate" },
	"input": { "item": "minecraft:oak_planks" },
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
<recipetype:beyond_earth_giselle_addon:rolling>.addRecipe("rolling_test_2",
	<item:minecraft:stone_pressure_plate>,
	<item:minecraft:stone>,
	50
);
```

![image](https://user-images.githubusercontent.com/44163945/185756255-661394a6-06ba-4781-b3c0-4ae8f4a06ecc.png)

## 2. Extruding

Uses at: Advanced Compressor(Extruding Mode)

**Methods**

### 1. addJsonRecipe

_Method Scheme_

|order|name|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|Json Object|recipe's json data|

_Json Scheme_

|order|name|type|description|
|-|-|-|-|
|1|output|IItemStack|output itemstack|
|2|input|IIngredient|input ingredient|
|3|cookTime|int|processing duration [ticks]<br>if empty, will be 50|

_Example_

```JS
<recipetype:beyond_earth_giselle_addon:extruding>.addJsonRecipe("extruding_test_1", {
	"output": { "item": "minecraft:stick", count: 2 },
	"input": { "tag": "minecraft:planks" },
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
<recipetype:beyond_earth_giselle_addon:extruding>.addRecipe("extruding_test_2",
	<item:minecraft:string> * 4,
	<tag:items:minecraft:wool>
);
```

![image](https://user-images.githubusercontent.com/44163945/185756837-3a8d62b0-f29e-4e4a-bdb7-028082153e8c.png)
