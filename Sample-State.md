```js 
{   
  entities: {  
      users: {  
         1: {  
           id: 1,   
           username: "Tristan22"  
             },  
         2: {  
           id: 2,   
           username: "Marcie10"  
             }  
          },  
      campsites: {  
         1: {  
           id: 1,   
           title: ChesterWood Vineyards,  
           description: "Secluded rustic campsite, on a 
                         working 30+ acre "farm", in 
                         the heart of Michigan's Wine 
                         Country.", 
           location: "Sawyer, Michigan", 
           price: 60,
           ownerId: 2,
           maxGuests: 12 
             },  
         2: {  
           id: 2,   
           title: "Tranquil site, with beautiful 
                   views.",  
           description: "Join us on our property for a 
                         peaceful stay, and to get in 
                         touch with nature.",
           location: "Sawyer, Michigan", 
           price: 40,
           ownerId: 1,
           maxGuests: 8
             }  
          },  
       bookings: {  
         1: {  
           id: 1,   
           campsiteId: 1,  
           camperId: 1,
           num_guests: 4,    
           arrival_date: 2019/11/15,   
           depart_date: 2019/11/22 
            }  
          },
       reviews: {  
         1: {  
           id: 1,
           body: "Relaxing, great host, clean showers."
           campsiteId: 1,  
           authorId: 1,
           host: 5,
           bathrooms: 5,
           check-in: 4,
           value: 5
            }  
          },
       ui: {
           loading: true/false
        },
       errors: {
           login: ["Invalid username/password combo!"]
        },
       session: {
           currentUserId: 1
        }
} 

