# Component Hierarchy

**All under App component**
*** 
* Header
  * SearchBar
  * Logo
  * OpenCartButton
* PhotoRollContainer
  * Demo (only at root route)
  * PhotoRoll
    * SearchResultsTitle (only after search)
    * Image
      * ImageMap
* SignUpModal (LoginModal)
  * SignUpForm (LoginForm)
  * SignUpButton (LoginButton)
* ItemDetailContainer
  * ItemDetail
    * ItemInfo
    * ItemOptions
    * AddToCartButton
* CartContainer
  * Cart
    * CartItemInfo
    * CheckOutButton
*Contact