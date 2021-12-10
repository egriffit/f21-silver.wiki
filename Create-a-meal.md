Author: Peter Whitfield

# Adding a Meal

To add a meal, navigate to the nutrition overview page and open the Create Meal dropdown. Input a name into the Create Meal input box and click on Add Meal. An entry will appear in the Today's Meals section.

Once a meal is added, a section titled Status appears above the Today's Meals section. This area displays the user's consumed calories, carbohydrates, protein, and fat for the current day.

![Empty Nutrition Overview](https://github.com/egriffit/f21-silver/blob/main/documentation/images/empty_nutrition_overview.png)

# Editing a Meal

To edit a meal, click on a dropdown next to a meal displayed in the Today's Meals section. An input box for adding a food will appear. Input the name of a food and click Search. The Workout Companion will search for the entered food using external APIs and its own internal database. If results are found from either place, a clickable food item will appear for each result.

![Food Search Results](https://github.com/egriffit/f21-silver/blob/main/documentation/images/food_search_results.png)

Once a food item is clicked, the food's nutritional information is displayed on a page with options to either add the food to the meal or cancel.

![Add Food or Cancel](https://github.com/egriffit/f21-silver/blob/main/documentation/images/add_food_or_cancel.png)

Add the food to the meal. The nutritional overview page reappears, showing Today's Meals and the foods added to each meal. The Status section is updated to show new calories, carbohydrates, protein, and fat values which include the added food.

![Full Nutrition Overview](https://github.com/egriffit/f21-silver/blob/main/documentation/images/nutrition_overview_data.png)

Note: If no results are found for entered food, there is a button to cancel. Once pressed, the nutritional overview page and the input box for adding a food reappears.


# Remove all Meals

To remove all meals, open the Create Meal dropdown. Click on the Remove All Meals button. No meals will be displayed in the Today's Meals section and the Status section will disappear.

![Remove all Meals](https://github.com/egriffit/f21-silver/blob/main/documentation/images/remove_all_meals.png)
