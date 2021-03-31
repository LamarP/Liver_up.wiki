```javascript...

{
  entities: {
    distilleries: {
      1: {
        id: 1,
          name: "Siete Leguas",
          location: "Atotonilco el Alto, Jalisco",
          region: "Jalisco"
      },
      2: {
        id: 2,
        name: "Del Maguey",
        location: "Remote villages of Oaxaca and Puebla",
        region: "Oaxaca and Puebla"
      },
      3: {
        id: 3,
        name: "Casa de Los Gonzalez",
        location: "Ayotlan, Jalisco",
        region: "Jalisco"
      }
    },
    tequila/mezcals: {
      1: {
        id: 1,
        distillery_id: 1,
        name: "Siete Leguas",
        nom: "1120",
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
            tequila_id: 2,
            rating: 5,
            body: "barfed!!!"
          }
          2: {
            id: 2,
            user_id: 2,
            tequila_id: 1,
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