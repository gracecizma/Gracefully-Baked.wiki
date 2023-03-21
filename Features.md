## Products

### Create, Read, Update, Delete

* As a logged in user, I want to be able to submit a request for a new product to be added.
  * When on ```/:userId/profile/``` I should see an option to create a new product
* When on ```/products``` I should see a list of all available products for sale.
* When on ```/:userId/profile``` I should see a list of all products that I own, with the option to update or delete each product.

## Reviews

### Create, Read, Update, Delete

* As a logged in user, I should be able to submit a review for a product.
  * When on ```/products/:productId``` I should see a list of all reviews for that product, with the option to add a new one (unless I have already reviewed this product).
* When on ```/:userId/profile``` I should see a list of all reviews I have left in the past, with the option to edit or delete each one.

## Shopping Cart

### Create, Read, Update, Delete

* As a logged in user, I should be able to add any product to my shopping cart.
  * From ```/products/:productId``` I should see a button to add this product to my cart. Selecting this option should update my cart to reflect this product and the new subtotal of my cart.
* When items exist in my cart, I should see a list of all these products at ```/shopping-cart```, as well as the total quantity of products in my cart, and the subtotal should I wish to order all the items. If no items exist in my cart, I should see a screen telling me my cart is empty.
* I should see an option to update the quantity of each item in my cart, or the option to remove it from the cart.

## Search

### Create, Read

* From anywhere on the site, I should be able to submit a search from the navigation bar to find a particular item.
* Submitting a search should bring me to ```/search-results``` which will show me all products that match my search. If none do, I should see a screen requesting I try a new search.

## Favorites page (bonus)

### Create, Read, Delete

* From ```/:userId/profile``` I should see a list of all products I have added to my "favorites" list. I should see an option to remove these items from my favorites list, but it will not remove them from the site.
* From ```/products/:productId``` I should see an option to add this product to my list of favorites. After selecting this option, the list on my profile should automatically update, with the newest added shown first.

## Order history (bonus)

### Create, Read

* From ```/:userId/profile``` I should see a list of all orders I have placed in the past, shown in order from newest to oldest. each order should show what products were purchased.
* After placing an order through the shopping cart, this order history should automatically update with my newest order. 


