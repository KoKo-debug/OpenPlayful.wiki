```js
{
  entities: {
    users: {
       22: {
          id: 22,
          firstName: "David",
          lastName: "Bobo",
          locationId: 2,
          reviewIds: [1, 3],
          favoriteCafeIds: [3, 5],
          reservationIds: [2, 3, 5]
        },
       25: {
          id: 25,
          firstName: "john",
          lastName: "Roro",
          locationId: 5,
          reviewIds: [],
          favoriteCafeIds: [],
          reservationIds: []
        }
     },
     cafes: {
         1: {
           id: 1,
           name: "Joey's Kangaroo Cafe",
           animal: "Baby Kangaroo",
           description: "Have some tea while hanging out with baby kangaroos",
           cost: 3,
           average_rating: 3.4,
           number_reviews: 25,
           address: "1 Main St. New York, New York 10010 United States",
           lat: 24.2455,
           long: 53.2929,
           locationId: 1
           phone_number: "111-222-3333"
         }
     },
     reviews: {
         12: {
           id: 12,
           userId: 3,
           rating: 5,
           body: "Very fun place, tasty drinks as well."
           overall: 4,
           food: 4,
           service: 4,
           value: 3,
           ambience: 5
         }
     },
     favorites: {
        1: {
           userId: 15,
           cafeId: 2
        }
     },
     reservations: {
       23: {
         id: 23,
         userId: 35,
         cafeId: 1,
         date: "11/30/2019",
         party_size: 2,
         time: 6:00:00,
         cancelled: false 
       }
     },
     locations: {
        1: {
          id: 1,
          name: "New York",
          lat: 23.1343,
          long: 53.2321,
        },
        21: {
          id: 21
          name: "Florida",
          lat: 56.2131,
          long: 25.2144,
        }
      } 
   },
   ui: {
      loading: true/false
   },
   errors: {
      login: ["Incorrect email/password combination"],
      reservationForm: ["A valid time slot must be chosen"],
      reviewForm: ["Rating can't be blank", "Body can't be blank"]
   },
   session: { currentUserId: 10 }
}
```