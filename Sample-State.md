```js
{
  entities: {
    users: {
       22: {
          id: 22,
          first_name: "David",
          last_name: "Bobo",
          primary_location: 3,
          review_ids: [1, 3],
          favorite_cafe_ids: [3, 5],
          reservation_ids: [2, 3, 5]
        },
       25: {
          id: 25,
          first_name: "john",
          last_name: "Roro",
          primary_location: 2,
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
           street: "1 Main St.",
           city: "New York",
           state: "New York",
           country: "United States",
           phone_number: "111-222-3333"
         }
     },
     reviews: {
         12: {
           id: 12,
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
           user_id: 15,
           cafe_id: 2
        }
     },
     reservations: {
       23: {
         id: 23,
         user_id: 35,
         cafe_id: 1,
         date: "11/30/2019",
         party_size: 2,
         time: 6:00:00,
         cancelled: false 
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