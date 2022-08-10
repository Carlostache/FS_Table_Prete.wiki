```js

{
 entities: {
  users: {
   1: {
    id: 1,
    username: "John Doe"
    email: "johndoe123@gmail.com",
    event_booker: false,
    reservationIds: [4],
    savedRestaurantIds: [1]
   },
   2: {
    id: 2,
    username: "Jane Doe"
    email: "janedoe123@gmail.com",
    event_booker: true,
    reservationIds: [3, 7, 9],
    savedRestaurantIds: [3, 4, 11]
   },
  },

  restaurants: {
   1: {
    id: 1,
    name: "Vanessa's Dumplings",
    address: "118A Eldridge St, New York, NY, 10002",
    phone: "212-625-8008",
    description: "Place to grab quick dumplings and sesame pancakes to go",
    cuisine: "Chinese, dumplings etc.",
    pricing: "$",
    neighborhood: "Lower East Side",
    reviewIds: [1, 8, 19]
   }
  },
  
  reservations: {
   4: {
    id: 4,
    date: "8/15/2022",
    time: "7:00 pm",
    group_size: "4",
    user_phone: "user1.phone",
    restaurantId: 1,
    userId: 1
   },
   9: {
    id: 9,
    date: "8/27/2022",
    time: "8:30 pm",
    group_size: "8",
    user_phone: "user2.phone",
    restaurantId: 11,
    userId: 2
   },
  },

  saved: {
   14: {
    id: 14,
    restaurantId: 11,
    userId: 2
   }
  },

  reviews: {
   19: {
    id: 19,
    body: "Great spot to grab some delicious dumplings!!!",
    overall_rating: 5,
    food_rating: 5,
    service_rating: 4,
    ambiance_rating: 3,
    restaurantId: 1,
    userId: 1
   }
  }
 },

 ui: {
  loading: true/false,
  modal: true/false
 },

 errors: {
  login: [],
  submitForm: ["Need email and password to create new account"]
 },

 session: {
  currentUser: {
   id: 1,
   username: "John Doe",
   email: "johndoe123@gmail.com"
   }
  }
}

```