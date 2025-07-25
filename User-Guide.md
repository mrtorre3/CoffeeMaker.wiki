# Users Guide

## Customer
### Customer Login 
A customer has the ability to log in. Upon start, the login screen will appear.

**Login Screen**

The user can enter in a username and password. With valid credentials, the user will be redirected to the following screen to order beverages and view the order status of previous orders.

**Main Menu for Customers**

If the field is left blank or invalid credentials are entered, an error message will appear and the user will be prompted to re-enter their username or password. 

**Invalid Login**

### Order Beverage
A customer has the ability to order a beverage based on a list of recipes that are provided by the staff. To order a beverage, navigate to the "Order Coffee" option on the main menu

**Main Menu for Customer**

After navigating, the user will be redirected to a new form that will allow them to order coffee.

**Order Coffee Screen for Customers**

There will be a selection menu where users can choose a provided recipe to order. Once a recipe is selected, the customer will be able to enter a price greater than the cost of the beverage. If the price entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid price. If the price is lower than what the beverage costs, then an error message will be shown and the user will be prompted to re-enter a valid price.

**Not enough money to order**

After, the customer will click "Make Coffee" and this will be sent to the staff to be able to view. The amount of change the customer will receive will be reported.

**Successfully ordered coffee**

### View Order Status 
A customer has the ability to view the status on their order. To view this status, navigate to the "View Orders" option on the main menu.

**View Orders Option for Customers**

After navigating, the user will be redirected to a new form that will show them all of their current orders. It will show whether the coffee is ready or not for pickup.

**View Orders Screen for Customers**

If the coffee is ready for pickup, the order can be chosen and the button for pickup can be selected.

**Order ready for pickup**

When an order is successfully picked up, a success message will appear to tell the user that they have received their order.

**Order pickup success message**

Once the order has been picked up, it will disappear from the view orders screen.

**Order has been picked up and removed from the list of orders**

## Staff
### Staff Login 
A staff has the ability to log in. Upon start, the login screen will appear. 

**Login Screen**
The user can enter in a username and password. With valid credentials, the user will be redirected to the following screen to make coffee and handle other operations. 

**Main Menu for Staff**
With invalid credentials, the user will be prompted to re-enter their username or password.

**Invalid Login**

### Add Recipe
The staff member has the ability to add a new recipe to the list that will be provided to customers when they order a beverage. To add a recipe, navigate to the "Add Recipe" option on the main menu.

**Main Menu for Staff**

After navigating, the user will be redirected to a new form that will allow them to add a recipe.

**Add Recipe Page**

The user will enter a name for the recipe. Next the user will be able to enter a price. If the price entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid price.

To add ingredients to this recipe, the staff member look to the "Select Ingredients" section of the page.

To add an ingredient, the user will select the box under the ingredient they wish to add, then add an amount for that ingredient. If the amount entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid amount.

**Add Ingredient to Recipe**

The staff can add as many ingredients as they want to this recipe, as long as there is one ingredient in the recipe. After the recipe has been completed, the staff will navigate to the "Add Recipe" button and the recipe will be added to the list for customers. If the user tries to add the recipe with no ingredients added, an error message will be displayed and the user will be returned to the Add Recipe form.

**Add Recipe Success**

The CoffeeMaker supports the addition of three recipes at a time. Once three recipes have been added, one must be deleted in order for a Staff member to create another new recipe.

### Delete Recipe
The staff member has the ability to delete a recipe from the list that will be provided to customers when they order a beverage. To delete a recipe, navigate to the "Delete Recipe" option on the main menu.

**Main Menu for Staff**

After navigating, the user will be redirected to a new form that will allow them to delete a recipe.

The user will have the option to delete one recipe at a time or all recipes in the list. To delete all recipes in the list, the user will select the button that says "Delete All Recipes" and then select "Delete". The recipes will all be deleted and there will be a message in the box saying "There are no recipes in the Coffee Maker." and one below saying "Recipe deleted successfully".

**Deleting all recipes**

If the staff member wants to delete one at a time, they will select a recipe from a list of all of the current recipes. After a recipe is selected, the user will be able to press the "Delete" button to delete this recipe from the list that is shown to customers. The recipe will disappear from the list and the user is able to continue to delete another recipe.

**Deleting one recipe**

### Edit Recipe
The staff member has the ability to edit a recipe from the list that will be provided to customers when they order a beverage. To edit a recipe, navigate to the "Edit Recipe" option on the main menu.

**Main Menu for Staff**

After navigating, the user will be redirected to a new form that will allow them to edit a recipe.

The user select from a dropdown list of all of the current recipes. After a recipe is selected, the form will fill with all of the recipe information including name, price, and ingredients.

Here the user will be able to edit the price, units of ingredients, and adding or deleting an ingredient from the recipe. If the user wants to edit the price, they will navigate to the field and enter a new price. If the price entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid price.

If the user wants to edit the amount of an ingredient in the recipe, they will navigate to the Ingredients section and enter a new amount. If the amount entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid amount.

To add a new ingredient, the staff member will navigate to the "Available Ingredients" section towards the bottom of the page. Then, the user will be able enter a name and amount for the ingredient in the new form. If the amount entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid amount.

**Adding a new ingredient to an existing recipe. In this case, Chocolate was added.**

If the user wants to delete an ingredient from the recipe, they will navigate to the "Delete" button in the Ingredients section next to the ingredients listed. They will be able to press this button and delete ingredients one at a time from the recipe. If the recipe has no ingredients, an error message will be printed and the user is returned to the form to edit and the recipe is not updated.

**Deleting an ingredient from an existing recipe. In this case, Vanilla was removed.**

Once the recipe is updated to the user's liking, the user will be able to press "Submit" and the new recipe will be updated from the old one and sent out to the list for customers to view.

**Edit Recipe success message**

### View Beverage Orders 
The staff member has the ability to view all of the orders made by customers that they will need to fulfill. To view these orders, navigate to the "View Orders" option on the main menu.

**Main Menu for Staff**

After navigating, the user will be redirected to a new form that will allow them to view all of the orders from the customers. The staff will be able to see what recipe was ordered and from which customer.

**View Orders Page for Staff**

### Fulfilling Beverage Orders
The staff member has the ability to fulfill orders made by customers. To fulfill these orders, the staff must navigate to the "View Orders" option on the main menu.

**Main Menu for Staff**

After navigating, the user will be redirected to a new form that will allow them to view all of the orders from the customers. The staff will be able to see what recipe was ordered and from which customer.

**View Orders Page for Staff**

To fulfill an order made by a customer, the staff can select an order and navigate to the "Fulfill" button at the bottom of the page.

**Selecting an order to fulfill**

After the button is clicked, the system will check if there are enough ingredients in the inventory. If there are not enough ingredients, the system will display an error message and the user will be returned to the View Orders form. If the order is completed, a message will display saying that the order has been fulfilled.

**Fulfill order success message**

The order will then disappear from the list.

**Fulfilled order removed from list of orders**

After an order has been fulfilled, the customer display on the View Order Status page will be updated to reflect the order being completed. 

## Inventory Manager
### Inventory Manager Login
An inventory manager has the ability to log in. Upon start, the login screen will appear.

**Login Screen**
The user can enter in a username and password. With valid credentials, the user will be redirected to the following screen to add inventory and handle other operations.

**Main Menu for Inventory Manager**

With invalid credentials, the user will be prompted to re-enter their username or password.

**Invalid Login**

### Add Ingredient
The inventory manager has the ability to add a new ingredient to the list of inventory. To add an ingredient, navigate to the "Add Ingredient" option on the main menu.

**Main Menu for Inventory Manager**

After navigating, the user will be redirected to a new form that will allow them to add a new ingredient.

**Add Ingredient Page**

The user will enter a name and amount for the ingredient.

**Adding a new ingredient**

If the ingredient is valid, meaning that it has a positive integer for the amount and that it does not have the same ingredient name another ingredient that has already been created, a success message will appear.

If the amount entered is not a positive integer, then an error message will be shown and the user will be prompted to re-enter a valid amount.

**Trying to add an invalid ingredient**

The inventory manager can add one ingredient at a time to the inventory, an unlimited amount of times, as long as there are no duplicate ingredients. The inventory manager will navigate to the "Submit" button and the ingredient will be added to the inventory list.

### Add Inventory
The staff member has the ability to add inventory to the list of current inventory of ingredients. To add inventory, navigate to the "Add Inventory" option on the main menu.

**Main Menu for Inventory Manager**

After navigating, the user will be redirected to a new form that will allow them to update the inventory. The user will be shown a list of all the current ingredients and their amount in the inventory.

**Add Inventory Page**

The inventory manager will have the option to update the current amount of ingredients. To do this, the user will enter a new amount of inventory to add for an ingredient. If the amount entered is not a positive integer, the inventory will not be updated and the user will be prompted to re-enter a valid amount. Each ingredient needs an amount added to it, with each amount being either a positive integer or zero.

**Adding inventory**

After the user has added the amount of inventory needed for the ingredients, they can navigate to the "Submit" button at the bottom of the page.

**Updated Add Inventory Page**

After the "Update" button is clicked, the list of ingredients at the top of the page will update with the new values and the user is able to update however many times needed.