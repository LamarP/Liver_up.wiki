```javascript

{
  entities: {
    bars: {
      1: {
        id: 1,
          name: "Tempest",
          location: "431 Natoma St, San Francisco, CA 94103,
          type: "Dive"
      },
      2: {
        id: 2,
        name: "The Royale",
        location: "800 Post St, San Francisco, CA 94109",
        type: "Cocktail"
      },
      3: {
        id: 3,
        name: "Louies",
        location: "55 Stevenson St, San Francisco, CA 94105",
        type: "Pub"
      }
    },
    drinks: {
      1: {
        id: 1,
        distillery_id: 1,
        name: "Siete Leguas",
        type: "Reposado",
        aged: "8 months, in white oak barrels"
        description: "Aroma of agave with hints of lemon and vanilla. Enjoy neat or in a cocktail"
    users: {
      11: {
        id: 11,
        username: "the_worm1902",      
      },
      25: {
        id: 25,
        username: "sancho_87",
        
      }
        },
        checkins/reviews: {
          1: {
            id: 1,
            user_id: 1,
            drink_id: 2,
            rating: 5,
            body: "barfed!!!"
          }
          2: {
            id: 2,
            user_id: 2,
            drink_id: 1,
            rating: 4,
            body: "Met my first wife drinking this one"
          }
        }
  },

  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 2 }
}
'''