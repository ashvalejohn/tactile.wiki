## Photo Roll
    `{
         entities:{
            images: {
               1: {
                  id: 1,
                  image_url: "http://res.cloudinary.com/image/upload/v1511394433/2017-dec1-lwl-img14_sojgem.jpg"
                  map: {
                    "red-dress":[
                       "<area alt='red-dress' shape='poly' coords='355, 112, 375, 115, 392, 147, 400, 202, 420, 234, 416, 
                         257, 424, 268, 420, 275, 426, 293, 418, 297, 423, 313, 406, 313, 395, 247, 383, 195, 385, 195, 379, 
                         147, 368, 124' />", 
                       "<area alt='red-dress' shape='poly' coords='273, 239, 315, 175, 337, 198, 357, 248, 370, 319, 381, 
                         398, 383, 436, 394, 453, 401, 501, 406, 509, 409, 561, 426, 607, 465, 664, 453, 681, 461, 695, 441, 
                         709, 430, 721, 430, 728, 407, 741, 396, 724, 389, 727, 375, 714, 371, 715, 358, 696, 349, 698, 347, 
                         647, 334, 625, 314, 634, 309, 672, 298, 700, 278, 625, 223, 638, 222, 614, 201, 600, 171, 626, 148, 
                         613, 186, 551, 228, 450, 252, 402, 272, 317, 290, 280, 290, 253' />"
                     ], 
                    "gray-fair-isle-sweater":[
                       "<area alt='gray-fair-isle-sweater' shape='poly' coords='392, 448, 405, 499, 407, 508, 410, 557, 414, 
                         569, 451, 578, 453, 563, 485, 602, 494, 673, 498, 713, 505, 757, 524, 809, 534, 868, 547, 883, 579, 
                         888, 601, 809, 604, 743, 614, 720, 606, 699, 612, 687, 643, 693, 650, 685, 645, 658, 656, 616, 587, 
                         547, 564, 506, 550, 450, 580, 467, 595, 470, 603, 458, 568, 419, 540, 407, 512, 411, 507, 426, 510, 
                         436, 529, 439, 529, 448, 516, 448, 520, 470, 527, 482, 542, 540, 558, 580, 483, 524, 453, 498, 460, 
                         461, 449, 438, 439, 449, 439, 458, 429, 458, 426, 466, 397, 432, 397, 452' />"
                     ]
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