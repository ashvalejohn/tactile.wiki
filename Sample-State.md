## Photo Roll
    `{
         entities:{
            image_maps: {
               1: {
                   id: 1,
                   image_id: 1,
                   map: {
                      hat: {"326,523,391,611,446,567,392,523,348,512"},
                      pants: {"561,268,599,276,601,390,645,386,619,564,573,520,510,347,530,372,567,318"},
                      sweater: {"592,204,598,153,605,123,632,127,603,171,606,238,641,247,613,236,687,258,683,208,604,247"}
                   }
                }
             }
          },
         ui: {
            loading: false
         },
         errors: {
            login: ["Incorrect username or password"],
            itemDetail: ["Please select a size"]
         },
         session: {
            currentUser : {
                id: 12,
                username: "ashvalejohn"
            }
        }
    }`

## Item Detail
    `{
         entities:{
            items: {
               1: {
                   id: 1,
                   image_id: 1,
                   item_type: "sweater",
                   description: "Cableknit Pullover Sweater",
                   price: 98,
                   detail_image_url: "cableknit_pullover_sweater_detail.png"
                },
               2: {
                   id: 2,
                   image_id: 1,
                   item_type: "pants",
                   description: "Langford Wide-Leg Crop Pants",
                   price: 125,
                   detail_image_url: "lanford_wide-leg_crop_pants_detail.png"
                }
             }
          },
         ui: {
            loading: false
         },
         errors: {
            login: ["Incorrect username or password"],
            itemDetail: ["Please select a size"]
         },
         session: {
            currentUser : {
                id: 12,
                username: "ashvalejohn"
            }
        }
    }`

## Cart
     `{
         entities:{
            cart: {
               items: {
                  1: {
                      item_id: 2,
                      size: "S"
                  }
                  2: {
                      item_id: 4,
                      size: "M"
                  }
               }
             }
          },
         ui: {
            loading: false
         },
         errors: {
            login: ["Incorrect username or password"],
            itemDetail: ["Please select a size"]
         },
         session: {
            currentUser : {
                id: 12,
                username: "ashvalejohn"
            }
        }
    }`