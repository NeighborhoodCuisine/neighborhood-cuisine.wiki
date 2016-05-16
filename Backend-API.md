<a name="top"></a>
# example v0.1.0

apiDoc basic example

- [Recipe](#recipe)
	- [](#)
	


# Recipe

## 
[Back to top](#top)

<p>Retrieve a list of recipes which can be cooked using as many of the given ingredients as possible</p>

	GET /recipes-from-ingredients



### Parameter Parameters

| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| ingredients | String[] | <p>List of ingredient names which shall be used in the recipe.</p>|


### Success 200

| Name     | Type       | Description                           |
|:---------|:-----------|:--------------------------------------|
| recipes | Object[] | <p>List of possible recipes</p>|
| recipes.ingredients | String[] | <p>List of ingredients of the recipe</p>|
| recipes.image_url | String | <p>Url of an image of the recipe</p>|
| recipes.missing_ingredients | String[] | <p>List of ingredients which were not included in the search</p>|
| recipes.recipe_url | String | <p>Original Url of source of the recipe</p>|


