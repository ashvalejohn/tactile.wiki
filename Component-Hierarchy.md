# Component Hierarchy

* App
  * ImageIndexContainer
    * AppDemo (maybe a "How it works" modal? Ugh.)
    * ImageIndex (photo scroll)
       * Image
       * ImageMap
  * ItemDetailContainer
    * ItemIndex (panel)
      * ItemDetail (title, item image, sizes)
      * AddToCart
  * CartContainer
    * Cart (panel)
      * CartIndex (list of items)
      * CartIndexItem (title, item image, sizes)
      * CheckOut (non-functional)
