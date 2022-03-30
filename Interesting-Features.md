# Interesting Features
## Popular Products at Home
On the home page of the app, we have in the center of it a list in which appear the 10 most popular fish of the e-commerce, 5 as pets and 5 as food which you can access from the respective button.

Code: ShopController.php , line 12 function index.

## Random Fish Button
On the pages of PetShop and FoodShop are a button “DON'T KNOW WHAT TO ORDER? TRY RANDOM” when this button is pressed it redirects you to a page of a random fish of the respective shop.

Code: ShopController.php , line 93, function getRandomPet.

## Map of Species Locations
In the species view when you enter to an specific specie you can see a map whit de location, geo position, country, poblational density of the fish species, in a possible future it can appear the real location in the map image using google maps or something similar.

Code: SpecieController.php , line 20, function show($id)

## Shopping Cart
In the app we have a shopping cart in which you can put the fishes that you want to buy, in this you can see the fish that you are buying whit they CUT(if foof) or SIZE(if pet) the quantity of buying and the value of that fish according to the quantity, then the total price and the checkout button, when you checkout the price of this is reduced from the account.

Code: OrderController.php , line 14, function cart(Request $request)