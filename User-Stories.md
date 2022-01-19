***
# Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up through a page form.
* When I'm on the ```/signup``` page:
  * I would like to be able to enter an email, username, and password on a clearly organized form.
  * I would like the website to log me in after completing the sign-up form in order to immediately access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to display a list of the validations I failed to meet, and then repopulate the form with the valid entries 
(excluding password) so that I may retry without needing to refill forms I entered valid data into.

### Log in
* As a registered and authorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the ```/``` page:
  * I would like to be able to enter my email and password on a clearly organized form.
  * I would like the website to log me in after completing the sign-in form in order to immediately access the site's functionality.
  * When I enter invalid data on the log-up form:
    * I would like the website to notify me of this with an error message.

### **Demo User**
 * As an unregistered and unauthorized user, I would like an easily accessible and clear button on both the ```/signup``` and ```/``` pages to 
   allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the ```/signup``` or ```/``` pages:
    * I can click on a Guest User button to log me in and allow me access as a logged in user.
      * I'll be able to test the site's features and functionality without needing to stop and enter credentials.

### Log Out 
* As a logged in user, I want to easily log out with a LogOut button on the navigation bar
* While on any page of the site:
 * I can log out of my account and be redirected to the login page.
   * So that I can easily log out to keep my information secure.


***

# Pizza

### Create a pizza
* As a logged in user, I want to be able to create a new Pizza.
    * I can choose all of the ingredients on the pizza and then press add to cart.
        * I am then redirected to the menu page
            * so that I can continue ordering.

### Update A Pizza
* As a logged in User I can edit a pizza I've made.
    * I can chose to edit the pizzas ingredients through the cart.
        * So that I can make the pizza I want.

### Delete a Pizza
* As a logged in User I can delete a pizza.
    * I can chose to click a delete button in the cart.
        * Which well then pop up a confirm model
            * So that I can delete a pizza if I don't want it.

### View a Pizza
* As a logged in user, I want to be able to view the pizza I made:
    * I can see the pizza I made in the cart 
        * So that I Know what I made

***

# Cart

## Viewing Cart
* As a logged in user, I can view my own cart.
    * When I open my cart I can see everything I've ordered.
 	* So that I can see what I'm ordering before checking out.

## Creating Cart
* As a logged in user, I can create Cart.
	* When I add something to cart.
 	    * So that I can checkout.

## Updating Cart
* As a logged in user, I can update the Cart.
 	* When I can add more to the cart to.
		* so that my order is everything I want.

## Deleting Cart
* As a logged in user, I can delete Cart.
    * When I click the delete button of a item in the Cart it will be removed from the cart.
	* So that the cart only has everything I want. 

***

# Progress page.
## View Progress
* As a logged in User, I want to be able to view The progress of my order
  * When I'm on the `/order/:orderId`
      * So that I know when the order is done
***
# Reactions
## Get Reactions:
* As a logged in user, I want to be able to see the reactions on a message.
  * When I'm on the `/channels/:serverId/:channelId` page:
    * I can see all Reactions on a message
## Post a Reaction
* As a logged in User, I want to be able to Post a Reaction to a message
  * When I am on the `/channels/:serverId/:channelId` page:
      * I can click a messages `+` symbol to add a reaction to a specific message
## Delete a Reaction
* As a logged in User, I want to be able to Delete a Reaction to a message I've posted
  * When I am on the `/channels/:serverId/:channelId` page:
      * I can click on the reaction I've posted to Delete a reaction
***