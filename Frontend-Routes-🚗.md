# Frontend Routes 🚗

This web app uses the following frontend routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## USER AUTHENTICATION/AUTHORIZATION 👥

### `/login`

#### Log in page

This page displays a log in form.

* **Request:**
  * **GET /login**
  * **POST /login**

### `/signup`

#### Sign up page

This page displays a signup form.

* **Request:**
  * **GET /signup**
  * **POST /signup**

## HOME PAGE 🏠

### `/`

#### Home page

This page displays the ten most recent Businesses and their reviews, as well as a navigation bar with login/signup or logout buttons. Each Business has an update and delete button if it belongs to the currently logged in user. 

* **Request:**
  * **GET /**

## BUSINESSES 🏪

### `/bus`

#### New Business page

This page displays a form with which a logged in user can create a new Business, as well as a navigation bar with login/signup or logout buttons.

* **Request:**
  * **POST /bus**

### `/bus/:id`

#### Business detail page

This page displays individual Businesses with associated Reviews, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the Business, this page also displays an update and delete button. Logged in users can add reviews to the Business. The logged in owners of those reviews can update or delete them.

* **Request:**
  * **GET /bus/:id**
  * **POST /bus/:id/reviews**
  * **PUT /bus/:id**
  * **DELETE /bus/:id**
  * **DELETE /bus/:id/reviews**

## REVIEWS ⭐️

### `/reviews/:id`

#### Review detail page

This page displays individual Reviews, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the Review, this page also displays an update and delete button. 

* **Request:**
  * **GET /reviews/:id**
  * **PUT /reviews/:id**
  * **DELETE /reviews/:id**

## IMAGES 📸

### `/bus/:id/images`

#### Business Images

Logged in users can add images to the Business. The logged in owners of those images can delete them.

* **Request:**
  * **GET /bus/:id**
  * **POST /bus/:id/images**
  * **DELETE /bus/images/:image_id**

## SEARCH/FILTER 🔎

### `/bus`

#### Search and Filter page

This page allows users to search for Businesses and apply various filters to refine the search results.

* **Request:**
  * **POST /bus?query**
  * **GET /bus?query=example&minPrice=0&maxPrice=100&page=1&size=10**
