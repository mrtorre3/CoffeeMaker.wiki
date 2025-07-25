# Users Guide

## Customer
### Customer Login 
A customer has the ability to log in. Upon start, the login screen will appear.

![Login Screen](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/d7fee598080d2647ca0160c040ebcef4e0efc4bc/images/log_in_screen.png)

**Login Screen**

The user can enter in a username and password. With valid credentials, the user will be redirected to the following screen to order beverages and view the order status of previous orders.

![Customer Index Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/d7fee598080d2647ca0160c040ebcef4e0efc4bc/images/customer_index.png)

**Main Menu for Customers**

If the field is left blank or invalid credentials are entered, an error message will appear and the user will be prompted to re-enter their username or password. 

![Invalid Customer Login](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/d7fee598080d2647ca0160c040ebcef4e0efc4bc/images/invalid_log_in.png)

**Invalid Login**

### Order Beverage
A customer has the ability to order a beverage based on a list of recipes that are provided by the staff. To order a beverage, navigate to the "Order Coffee" option on the main menu

![Order Coffee Option](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/order_coffee_option.png)

**Main Menu for Customer**

After navigating, the user will be redirected to a new form that will allow them to order coffee.

![Order Coffee Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/order_coffee_page.png)

**Order Coffee Screen for Customers**

There will be a selection menu where users can choose a provided recipe to order. Once a recipe is selected, the customer will be able to enter a price greater than the cost of the beverage. If the price entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid price. If the price is lower than what the beverage costs, then an error message will be shown and the user will be prompted to re-enter a valid price.

![Insufficient Funds](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/order_coffee_insufficient_funds.png)

**Not enough money to order**

After, the customer will click "Make Coffee" and this will be sent to the staff to be able to view. The amount of change the customer will receive will be reported.

![Successful Order Made](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/order_coffee_successful.png)

**Successfully ordered coffee**

### View Order Status 
A customer has the ability to view the status on their order. To view this status, navigate to the "View Orders" option on the main menu.

![Customer View Orders Option](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/view_orders_option_customer.png)

**View Orders Option for Customers**

After navigating, the user will be redirected to a new form that will show them all of their current orders. It will show whether the coffee is ready or not for pickup.

![Customer View Orders Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/view_order_status_page.png)

**View Orders Screen for Customers**

If the coffee is ready for pickup, the order can be chosen and the button for pickup can be selected.

![Order Ready for Pickup](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/order_ready_for_pickup.png)

**Order ready for pickup**

When an order is successfully picked up, a success message will appear to tell the user that they have received their order.

![Order Pickup Success](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/order_pickup_success.png)

**Order pickup success message**

Once the order has been picked up, it will disappear from the view orders screen.

![Order Picked Up](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/order_picked_up.png)

**Order has been picked up and removed from the list of orders**

## Staff
### Staff Login 
A staff has the ability to log in. Upon start, the login screen will appear. 

![Login Screen](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/d7fee598080d2647ca0160c040ebcef4e0efc4bc/images/log_in_screen.png)

**Login Screen**
The user can enter in a username and password. With valid credentials, the user will be redirected to the following screen to make coffee and handle other operations. 

![Staff Index Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/c7621ce0cfc2199fc23ca0eceabcfc8adc5c21eb/images/staff_index.png)

**Main Menu for Staff**
With invalid credentials, the user will be prompted to re-enter their username or password.

![Invalid Staff Login](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/d7fee598080d2647ca0160c040ebcef4e0efc4bc/images/invalid_log_in.png)

**Invalid Login**

### Add Recipe
The staff member has the ability to add a new recipe to the list that will be provided to customers when they order a beverage. To add a recipe, navigate to the "Add Recipe" option on the main menu.

![Add Recipe Option](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/a6b771ab724ce5bb495f6ff88f6922ae818c7012/images/User's%20Guide/add_recipe_option.png)

**Main Menu for Staff**

After navigating, the user will be redirected to a new form that will allow them to add a recipe.

![Add Recipe Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/a6b771ab724ce5bb495f6ff88f6922ae818c7012/images/User's%20Guide/add_recipe_page.png)

**Add Recipe Page**

The user will enter a name for the recipe. Next the user will be able to enter a price. If the price entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid price.

![Valid Add Recipe](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/a6b771ab724ce5bb495f6ff88f6922ae818c7012/images/User's%20Guide/valid_add_recipe.png)

To add ingredients to this recipe, the staff member look to the "Select Ingredients" section of the page.

To add an ingredient, the user will select the box under the ingredient they wish to add, then add an amount for that ingredient. If the amount entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid amount.

![Select Ingredients to add to Recipe](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/a6b771ab724ce5bb495f6ff88f6922ae818c7012/images/User's%20Guide/select_recipe_ingredients.png)

**Add Ingredient to Recipe**

The staff can add as many ingredients as they want to this recipe, as long as there is one ingredient in the recipe. After the recipe has been completed, the staff will navigate to the "Add Recipe" button and the recipe will be added to the list for customers. If the user tries to add the recipe with no ingredients added, an error message will be displayed and the user will be returned to the Add Recipe form.

![Add Recipe Success](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/a6b771ab724ce5bb495f6ff88f6922ae818c7012/images/User's%20Guide/add_recipe_success.png)

**Add Recipe Success**

The CoffeeMaker supports the addition of three recipes at a time. Once three recipes have been added, one must be deleted in order for a Staff member to create another new recipe.

### Delete Recipe
The staff member has the ability to delete a recipe from the list that will be provided to customers when they order a beverage. To delete a recipe, navigate to the "Delete Recipe" option on the main menu.

![Delete Recipe Option](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/a6b771ab724ce5bb495f6ff88f6922ae818c7012/images/User's%20Guide/delete_recipe_option.png)

**Main Menu for Staff**

After navigating, the user will be redirected to a new form that will allow them to delete a recipe.

![Delete Recipe Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/a6b771ab724ce5bb495f6ff88f6922ae818c7012/images/User's%20Guide/delete_recipe_page.png)

The user will have the option to delete one recipe at a time or all recipes in the list. To delete all recipes in the list, the user will select the button that says "Delete All Recipes" and then select "Delete". The recipes will all be deleted and there will be a message in the box saying "There are no recipes in the Coffee Maker." and one below saying "Recipe deleted successfully".

![Delete all Recipes](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/a6b771ab724ce5bb495f6ff88f6922ae818c7012/images/User's%20Guide/delete_all_recipes.png)

**Deleting all recipes**

If the staff member wants to delete one at a time, they will select a recipe from a list of all of the current recipes. After a recipe is selected, the user will be able to press the "Delete" button to delete this recipe from the list that is shown to customers. The recipe will disappear from the list and the user is able to continue to delete another recipe.

![Delete one Recipe](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/a6b771ab724ce5bb495f6ff88f6922ae818c7012/images/User's%20Guide/delete_one_recipe.png)

**Deleting one recipe**

### Edit Recipe
The staff member has the ability to edit a recipe from the list that will be provided to customers when they order a beverage. To edit a recipe, navigate to the "Edit Recipe" option on the main menu.

![Edit Recipe Option](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/a6b771ab724ce5bb495f6ff88f6922ae818c7012/images/User's%20Guide/edit_recipe_option.png)

**Main Menu for Staff**

After navigating, the user will be redirected to a new form that will allow them to edit a recipe.

![Edit Recipe Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/1369fd7bfba98fe47f97f4234d1cbbab4400b42e/images/User's%20Guide/edit_recipe_page.png)

The user select from a dropdown list of all of the current recipes. After a recipe is selected, the form will fill with all of the recipe information including name, price, and ingredients.

(Insert picture of the edit recipe screen with dropdown clicked and the recipe form filled)

![Select Recipe to Edit](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/1369fd7bfba98fe47f97f4234d1cbbab4400b42e/images/User's%20Guide/select_recipe_to_edit.png)

Here the user will be able to edit the price, units of ingredients, and adding or deleting an ingredient from the recipe. If the user wants to edit the price, they will navigate to the field and enter a new price. If the price entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid price.

If the user wants to edit the amount of an ingredient in the recipe, they will navigate to the Ingredients section and enter a new amount. If the amount entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid amount.

To add a new ingredient, the staff member will navigate to the "Available Ingredients" section towards the bottom of the page. Then, the user will be able enter a name and amount for the ingredient in the new form. If the amount entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid amount.

![Adding Ingredient to Existing Recipe](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/1369fd7bfba98fe47f97f4234d1cbbab4400b42e/images/User's%20Guide/add_ingredient_to_existing_recipe.png)

**Adding a new ingredient to an existing recipe. In this case, Chocolate was added.**

If the user wants to delete an ingredient from the recipe, they will navigate to the "Delete" button in the Ingredients section next to the ingredients listed. They will be able to press this button and delete ingredients one at a time from the recipe. If the recipe has no ingredients, an error message will be printed and the user is returned to the form to edit and the recipe is not updated.

![Removing Ingredient from Existing Recipe](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/1369fd7bfba98fe47f97f4234d1cbbab4400b42e/images/User's%20Guide/remove_ingredient_from_existing_recipe.png)

**Deleting an ingredient from an existing recipe. In this case, Vanilla was removed.**

Once the recipe is updated to the user's liking, the user will be able to press "Submit" and the new recipe will be updated from the old one and sent out to the list for customers to view.

![Edit Recipe Success](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/1369fd7bfba98fe47f97f4234d1cbbab4400b42e/images/User's%20Guide/edit_recipe_success.png)

**Edit Recipe success message**

### View Beverage Orders 
The staff member has the ability to view all of the orders made by customers that they will need to fulfill. To view these orders, navigate to the "View Orders" option on the main menu.

![View Orders Option](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/1369fd7bfba98fe47f97f4234d1cbbab4400b42e/images/User's%20Guide/view_orders_option.png)

**Main Menu for Staff**

After navigating, the user will be redirected to a new form that will allow them to view all of the orders from the customers. The staff will be able to see what recipe was ordered and from which customer.

![Staff View Orders Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/view_customer_orders_page.png)

**View Orders Page for Staff**

### Fulfilling Beverage Orders
The staff member has the ability to fulfill orders made by customers. To fulfill these orders, the staff must navigate to the "View Orders" option on the main menu.

![View Orders Option for Staff](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/view_orders_option.png)

**Main Menu for Staff**

After navigating, the user will be redirected to a new form that will allow them to view all of the orders from the customers. The staff will be able to see what recipe was ordered and from which customer.

![Staff View Orders Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/view_customer_orders_page.png)

**View Orders Page for Staff**

To fulfill an order made by a customer, the staff can select an order and navigate to the "Fulfill" button at the bottom of the page.

![Select an Order to Fulfill](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/select_order_to_fulfill.png)

**Selecting an order to fulfill**

After the button is clicked, the system will check if there are enough ingredients in the inventory. If there are not enough ingredients, the system will display an error message and the user will be returned to the View Orders form. If the order is completed, a message will display saying that the order has been fulfilled.

![Fulfill Order Success](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/fulfill_order_success.png)

**Fulfill order success message**

The order will then disappear from the list.

![Order Fulfilled](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/fe7f54f548b04d7fdf341219380771d8e4c8477a/images/User's%20Guide/order_fulfilled.png)

**Fulfilled order removed from list of orders**

After an order has been fulfilled, the customer display on the View Order Status page will be updated to reflect the order being completed. 

## Inventory Manager
### Inventory Manager Login
An inventory manager has the ability to log in. Upon start, the login screen will appear.

![Login Screen](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/d7fee598080d2647ca0160c040ebcef4e0efc4bc/images/log_in_screen.png)

**Login Screen**
The user can enter in a username and password. With valid credentials, the user will be redirected to the following screen to add inventory and handle other operations.

![Inventory Manager Index](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/2dd99bd03c61b6b4b987001d22ad2143851f9594/images/User's%20Guide/inventory_manager_index.png)

**Main Menu for Inventory Manager**

With invalid credentials, the user will be prompted to re-enter their username or password.

![Invalid Inventory Manager Login](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/d7fee598080d2647ca0160c040ebcef4e0efc4bc/images/invalid_log_in.png)

**Invalid Login**

### Add Ingredient
The inventory manager has the ability to add a new ingredient to the list of inventory. To add an ingredient, navigate to the "Add Ingredient" option on the main menu.

![Add Ingredient Option](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/2dd99bd03c61b6b4b987001d22ad2143851f9594/images/User's%20Guide/add_ingredient_option.png)

**Main Menu for Inventory Manager**

After navigating, the user will be redirected to a new form that will allow them to add a new ingredient.

![Add Ingredient Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/2dd99bd03c61b6b4b987001d22ad2143851f9594/images/User's%20Guide/add_ingredient_page.png)

**Add Ingredient Page**

The user will enter a name and amount for the ingredient.

![Valid Add Ingredient Fields](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/2dd99bd03c61b6b4b987001d22ad2143851f9594/images/User's%20Guide/valid_add_ingredient.png)

**Adding a new ingredient**

If the ingredient is valid, meaning that it has a positive integer for the amount and that it does not have the same ingredient name another ingredient that has already been created, a success message will appear.

![Add Ingredient Success](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/2dd99bd03c61b6b4b987001d22ad2143851f9594/images/User's%20Guide/add_ingredient_success.png)

If the amount entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid amount.

![Invalid Ingredient](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/1369fd7bfba98fe47f97f4234d1cbbab4400b42e/images/User's%20Guide/invalid_add_ingredient.png)

**Trying to add an invalid ingredient**

The inventory manager can add one ingredient at a time to the inventory, an unlimited amount of times, as long as there are no duplicate ingredients. The inventory manager will navigate to the "Submit" button and the ingredient will be added to the inventory list.

### Add Inventory
The staff member has the ability to add inventory to the list of current inventory of ingredients. To add inventory, navigate to the "Add Inventory" option on the main menu.

![Update Inventory Option](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/c7621ce0cfc2199fc23ca0eceabcfc8adc5c21eb/images/update_inventory_option.png)

**Main Menu for Inventory Manager**

After navigating, the user will be redirected to a new form that will allow them to update the inventory. The user will be shown a list of all the current ingredients and their amount in the inventory.

![Update Inventory Page](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/e74c8ce1fb87f1596201be23215e7c8375b9fc9d/images/User's%20Guide/add_inventory_page.png)

**Add Inventory Page**

The inventory manager will have the option to update the current amount of ingredients. To do this, the user will enter a new amount of inventory to add for an ingredient. If the amount entered is not a positive integer, the inventory will not be updated and the user will be prompted to re-enter a valid amount. Each ingredient needs an amount added to it, with each amount being either a positive integer or zero.

![Valid Add Inventory](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/e74c8ce1fb87f1596201be23215e7c8375b9fc9d/images/User's%20Guide/valid_add_inventory.png)
**Adding inventory**

After the user has added the amount of inventory needed for the ingredients, they can navigate to the "Submit" button at the bottom of the page.

![Updated Inventory](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-204-4/blob/e74c8ce1fb87f1596201be23215e7c8375b9fc9d/images/User's%20Guide/updated_inventory_page.png)

**Updated Add Inventory Page**

After the "Update" button is clicked, the list of ingredients at the top of the page will update with the new values and the user is able to update however many times needed.