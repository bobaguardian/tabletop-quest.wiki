# Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in and redirect me to the products page upon successful completion of the sign-up form 
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries excluding my password 
      * So that I can try again without needing to refill forms I entered valid data into.

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in and redirect me to the products page upon successful completion of the log-in form 
      * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries excluding my password 
      * So that I can try again without needing to refill forms I entered valid data into.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent products
      * So that I can easily log out to keep my information secure.

### Demo User
* As an unregistered and unauthorized user, I would like an easy demo button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without having to sign up or log in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access to the website as a normal user
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

# Products
### Create Products
* As a logged in user, I want to be able to create a new Product.
  * While on any page of the site:
    * I can click a "submit product" button via the navbar and be redirected to a form to submit a product
      * so that I can enter all the information needed for the product
    * Upon submission, I would like to be redirected to the products page to see the list of products with my newly created product on that list
      * so that I can visually see my product has been added to the website

### Viewing Products
* As an unregistered and unauthorized user, I want to be able to browse products available on Tabletop Quest
  * While on the `/products` page:
    * I can view a list of products
      * So that I can see the products users have posted
    * I can click on a specific product
      * So I can see the specific product's profile page with all its details 
  * While on the `/products/:productId` page:
    * I can view the details of that specific product corresponding to its product Id
      * So that I can be informed on the product and see if I want to play it

### Updating Products
* As a logged in user, I want to be able to edit my product's page
  * While on the `/products` page:
    * I can see and click on edit buttons on the products that I previously created and be redirected to a form to edit my product
      * so that I can enter the updated information for my product
  * While on the `/products/:productId` page of a product that I created:
    * I can see and click on an edit button and be redirected to a form to edit my product
      * so that I can enter the updated information for my product
  * Upon edit submission, I would like to be redirected to my specific product's profile page at `/products/:productId`
    * so that I can visually see the information that I updated

### Deleting Products
* As a logged in user, I want to be able to delete my product
  * While on the `/products` page:
    * I can see and click on delete buttons on the products that I previously created and be prompted an "are you sure" message
      * so that I can confirm I want do delete my product
  * While on the `/products/:productId` page of a product that I created:
    * I can see and click on a delete button and be prompted an "are you sure" message
      * so that I can confirm I want do delete my product
  * Upon clicking the confirm delete button, I would like to be redirected to the products page to see the list of products with my newly created product on that list
    * so that I can see the updated list of products without the product I just deleted
