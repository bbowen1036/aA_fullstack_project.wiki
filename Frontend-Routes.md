## Frontend Routes and Components

### The component structure will be as follows:

+ `Root`
  + `App`
    + `NavBar`
    + `Body`
    + `Modal`
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/product`
  + `ProductIndex`
    + `ProductIndexItem`
+ `/product/:productId`
  + `ProductProfileComponent`
+ `/users/:userId`
  + `UserProfileComponent`
  + `CartComponent`
+ `/cart`
  + `CartComponent`
  + `CartItem`
+ `/categories`
  + `CategoryIndex`
    + `CategoryIndexItems`
+ `/subscribe/new`
  + `SubscriptionForm`