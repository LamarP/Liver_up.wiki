# users
* GET/api/users/: id: returns user profile information and profile picture
* GET/api/users/: id/reviews: returns all reviews for user profile
* POST/api/users: sign up
# session
* POST/api/session: log-in
* DELETE/api/session: logout
# drinks
* GET/api/drinks: returns a list of drinks for the drinks index
* GET/api/drinks/: id: returns the show page for a specific drink, data includes name, distillery_id, type, average ratings, description, total ratings, avg ratings, total reviews, and number of reviews by current user
* POST/api/drinks: create a drink
* PATCH/api/drinks/: id: edit and update a drink
* DELETE/api/drinks/: id: delete a drink
* GET/api/drinks/: id/reviews: returns index of all reviewss for drink show page (nested)
# distillery
* GET/api/distillery: returns a list of distilleries for the search bar
* GET/api/distillery/: id: returns a show page for a specific distillery, data includes name, logo, location, average ratings, total tequilas
* POST/api/distillery: create a distillery
* PATCH/api/distillery/: id: edit a distillery
* DELETE/api/distillery/: id: delete a distillery
* GET/api/distillery/: id/checkins: returns index of all checkins for distillery show page (nested)
* GET/api/distillery/: id/drinks: returns all drinks for distillery show page (nested)
# review
* GET/api/reviews: returns relevant reviews (filtered by created_at), includes ojos/likes and comments
* GET/api/reviews/: id: returns a information for a reviews show page, including number of toasts and comments
* POST/api/reviews: create a reviews
* DELETE/api/reviews/: id: delete a reviews
# comments
* POST/api/comments: create a comment
* PATCH/api/comments/: id: edit a comment
* DELETE/api/comments: id: delete a comment
# ojos/likes
* POST/api/ojos: toast a review
* DELETE/api/ojo/: id: unlike a review
