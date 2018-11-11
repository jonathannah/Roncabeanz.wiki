# Feature: Track Most Visited Products by User

This feature is implemented on the home page, in the "Viewed most by <user> Coffees" row.  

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
