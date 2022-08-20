# Notice

1.<<recipetype:XXX:YYY>>.removeRecipe(IItemStack) is not working

# Supported Recipe Type List

# Recipe Type Description

## 1. Compressig

Uses at: Compressor, Advanced Compressor(Compressing Mode)

### Methods

#### 1. addJSONRecipe

##### Method Scheme

|order|namme|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|JSON Object|recipe's json data|

###### JSON Scheme

|order|namme|type|description|
|-|-|-|-|
|1|output|IItemStack|output itemstack|
|2|input|JSON Object|input data<br>include Ingredient|

##### Example

Code

```JS
<recipetype:boss_tools:compressing>.addJSONRecipe("compressing_test_1", {
	"output": { "item": "minecraft:diamond" },
	"input": { "ingredient": { "tag": "minecraft:coals" } },
	"cookTime": 200
});
```

Screenshot

![image](https://user-images.githubusercontent.com/44163945/185734712-ebceebb4-48df-4241-b24e-70be3bd66405.png)

#### 2. addRecipe

##### Method Scheme

|order|namme|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|output|IItemStack|output itemstack|
|3|input|IIngredient|intput ingredient|
|4|cookTime|int|cookTime<br>if empty, will be 200|

##### Example

Code

```JS
<recipetype:boss_tools:compressing>.addRecipe("compressing_test_2", <item:mekanism:dust_charcoal>, <tag:items:forge:dusts/wood>);

<recipetype:boss_tools:compressing>.addRecipe("compressing_test_3", <item:boss_tools:compressed_steel>, <tag:items:forge:nuggets/steel>, 50);
```

Screenshot

![image](https://user-images.githubusercontent.com/44163945/185735008-62d89ddf-5007-47d6-b929-9f9353676b77.png)

![image](https://user-images.githubusercontent.com/44163945/185735069-20921df4-e5d3-49eb-8a3c-f999bdf2664e.png)

## 2. Fuel Refining

Uses at: Fuel Refinery

### Methods

#### addJSONRecipe

##### Method Scheme

|order|namme|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|JSON Object|recipe's json data|

###### JSON Scheme

|order|namme|type|description|
|-|-|-|-|
|1|output|JSON Object|output fluid (name or tag) with amount|
|2|input|JSON Object|input fluid (name or tag) with amount|


##### Example

Code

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

Screenshot

![image](https://user-images.githubusercontent.com/44163945/185735719-2ddd4cca-c19e-47c7-86e5-8368943aa724.png)

#### addRecipe

##### Method Scheme

|order|namme|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|output|IFluidStack|output fluidstack|
|3|input|IFluidStack<br>or CTFluidIngredient<br>or MCTag\<Fluid\><br>or MCTagWithAmount\<Fluid\>|intput fluid ingredient|

##### Example

Code

```JS
<recipetype:boss_tools:fuelrefining>.addRecipe("fuelrefining_test_2", <fluid:boss_tools:fuel> * 3, <fluid:minecraft:lava> * 5);

<recipetype:boss_tools:fuelrefining>.addRecipe("fuelrefining_test_3", <fluid:boss_tools:fuel> * 5, <tag:fluids:tconstruct:slime> * 3);
```

Screenshot

![image](https://user-images.githubusercontent.com/44163945/185735902-cf30299e-328e-4d12-80db-1ddf9d2297fd.png)

![image](https://user-images.githubusercontent.com/44163945/185735861-9e2dcd01-eefd-4c2a-afbb-8e225d084ef2.png)

## 3. Generating

Uses at: Coal Generator

### Methods

#### 1. addJSONRecipe

##### Method Scheme

|order|namme|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|data|JSON Object|recipe's json data|

###### JSON Scheme

|order|namme|type|description|
|-|-|-|-|
|1|burnTime|Int|generating duration [ticks]|
|2|input|JSON Object|input data<br>include Ingredient|

##### Example

Code

```JS
<recipetype:boss_tools:generating>.addJSONRecipe("generating_test_1", {
	"burnTime": 1998,
	"input": { "ingredient": { "item": "minecraft:lava_bucket" } } 
});
```

Screenshot

![image](https://user-images.githubusercontent.com/44163945/185736259-17cfaf9e-c9d5-4ec1-9e86-62b639619fb8.png)

#### 2. addRecipe

##### Method Scheme

|order|namme|type|description|
|-|-|-|-|
|1|name|String|recipe's name|
|2|burnTime|Int|generating duration [ticks]|
|3|input|IIngredient|input data<br>include Ingredient|

###### JSON Scheme

|order|namme|type|description|
|-|-|-|-|
|1|output|IItemStack|output itemstack|
|2|input|JSON Object|intput ingredient|

##### Example

Code

```JS
<recipetype:boss_tools:generating>.addRecipe("generating_test_2", 19998, <item:tconstruct:blazing_blood_bucket>);

<recipetype:boss_tools:generating>.addRecipe("generating_test_3", 25, <tag:items:forge:dusts/wood>);
```

Screenshot

![image](https://user-images.githubusercontent.com/44163945/185736517-ab1a813f-70fd-4db4-a1a7-d9640b1f955c.png)

![image](https://user-images.githubusercontent.com/44163945/185736521-d6acd5ab-b40f-4081-8459-7f07d716d950.png)

