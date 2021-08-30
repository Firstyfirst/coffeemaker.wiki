## Requirements

### 1. Add a Recipe
Only three recipes may be added to the CoffeeMaker. A recipe consists of a name, price,
units of coffee, units of milk, units of sugar, and units of chocolate. Each recipe name must
be unique in the recipe list. Price must be handled as an integer. A status message is
printed to specify if the recipe was successfully added or not.

### 2. Delete a Recipe
A recipe may be deleted from the CoffeeMaker if it exists in the list of recipes in the
CoffeeMaker. The recipes are listed by their name.

### 3. Edit a Recipe
A recipe may be edited in the CoffeeMaker if it exists in the list of recipes in the
CoffeeMaker. The recipes are listed by their name. After selecting a recipe to edit, the user
will then enter the new recipe information. A recipe name may not be changed.

### 4. Add Inventory
Inventory may be added to the machine at any time from the main menu, and is added to
the current inventory in the CoffeeMaker. The types of inventory in the CoffeeMaker are
coffee, milk, sugar, and chocolate. The inventory is measured in integer units. Inventory
may only be removed from the CoffeeMaker by purchasing a beverage.

### 5. Check Inventory
Inventory may be checked at any time from the main menu. The units of each item in the
inventory are displayed.

### 6. Purchase Beverage
The user selects a beverage and inserts an amount of money. The money must be an
integer. If the beverage is in the RecipeBook and the user paid enough money the
beverage will be dispensed and any change will be returned. The user will not be able to
purchase a beverage if they do not deposit enough money into the CoffeeMaker. A user's
money will be returned if there is not enough inventory to make the beverage.

### 7. Waiting State
When the Coffee Maker is not in use it waits for user input. There are six different options of
user input: 1) add recipe, 2) delete a recipe, 3) edit a recipe, 4) add inventory, 5) check
inventory, and 6) purchase beverage.

| Requirement ID | Requirement | Test case ID | Status |
| :---: | --- | --- | --- |
| RQ01 | Add a Recipe | TC01, TC02, TC03, TC04 | TC01-passed <br> TC02-failed <br> TC03-passed <br> TC04-passed |
| RQ02 | Delete a Recipe | TC05, TC06 | TC05-passed <br> TC06-passed |
| RQ03 | Edit a Recipe | TC07, TC08 | TC07-failed <br> TC08-passed |
| RQ04 | Add Inventory | TC09, TC10 | TC09-passed <br> TC10-passed |
| RQ05 | Check Inventory | TC11 | TC11-failed |
| RQ06 | Purchase Beverage | TC12, TC13, TC14, TC015 | TC12-passed <br> TC13-passed <br> TC14-passed <br> TC15-passed |
| RQ07 | Waiting State | N/A | N/A |