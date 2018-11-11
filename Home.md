Welcome to the Roncabeanz wiki!

This is a project for Cool Prof.  Finn.  You can see the running project at [roncabeanz.com](www.roncabeanz.com).

For testing, these are user accounts:

| Name          | Email           | Password    | Type    |
| ------------- |:---------------:| -----------:|--------:|
|Alfred	Bravo	| ab@charlie.com	 | 123	| Customer
|Billybob Bodine	| bbodine@gmail.com	| password	 | Customer
|I.M.	Wired	| imwired@roncabeanz.com	 | adminPassword	| Administrator
|John Q	Public	| jqp@gmail.com	| password	 | Customer
|Nick	Caffeine	 | ncaffeine@gmail.com	| freshroast	| Customer

# Feature: Show most recently viewed products
This feature is implemented on the home page. 

To test:

1. Visit [Roncabeanz.com](Roncabeanz.com)# 
1.     You can log in as any user above, create your own user account, or run anonymously.
1.     From home page, click on "Shop".
1.     Click on any product.  You may go back and repeat this step with different products.
1.     Return to home page and see that the "Recently Viewed" products have changed to reflect the last 5 products you have visited.
1. The cookie is stored per-user, so if you log in as a different user, you will have a different set of products in the recently viewed area.

##  [Show product most visited by current customer](https://github.com/jonathannah/Roncabeanz/wiki/Feature:-Show-product-most-visited-by-current-customer)

This feature is implemented on the home page, in the "Viewed most by \<user\>" row.  

* This feature is implemented using cookies.  It will run for current user or anonymous if not logged in.
* The cookie is an associative array with the index being the product code.
* Each time a product is viewed, the element with that key is incremented.
* I sort the array descending, and the pull the top 5 keys.

To test:

1. Visit [Roncabeanz.com](Roncabeanz.com).
1. You can log in as any user above, create your own user account, or run anonymously.
1. See the row titles "Viewed most by <user>".
1. To see the change, navigate to "Shop" and click on any coffee that is no current trending. 
1. Refresh the page 5-6 times, to increment the view count.
1. Return to home page and note that the the coffee that was just accessed is moved to the front.

# Feature: Track Most Visited Products by all Users

This feature is implemented on the home page, in the "Viewed most by <user> Coffees" row.  

This feature is implemented using cookies.  It will run for current user or anonymous if not logged in.
The cookie is an associative array with the index being the product code.
Each time a product is viewed, the element with that key is incremented.
I sort the array descending, and the pull the top 5 keys.

To test:

1. Visit Roncabeanz.com.
1.     You can log in as any user above, create your own user account, or run anonymously.
1.     See the row titles "Viewed most by <user>".
1.     To see the change, navigate to "Shop" and click on any coffee that is no current trending. 
1.     Refresh the page 5-6 times, to increment the view count.
1.     Return to home page and note that the the coffee that was just accessed is moved to the front.

# Feature: non-admin users can "purchase" products.  The feature will not work properly for administrator.

1. Visit [Roncabeanz.com](roncabeanz.com)
1. You must be logged in as a non-Adminstrator user.
1. From the "Shop" page, click on any product.
1. From the Product page, click "Add to cart". Note that the amount is currently ignored.  Will always be one.
1. Add as many products to your cart as you wish.
1. From any page, hover over the Shopping Cart Icon.
1. Select "View" from the drop-down menu.
1. From the shopping cart page, select the "Purchase" link just under the cart contents table.
1. From any page, hover over the "Hello xxx" button on the top right of the page. 
1. Click the "Order History" option from the drop-down menu.
1. The "Orders" page will show all of the purchases for the user.
1. Select an order, and the details will be shown.


