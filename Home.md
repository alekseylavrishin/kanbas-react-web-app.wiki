Welcome to the kanbas-react-web-app wiki!

This is the client-side of my final project for CS5610 - Web Development, created using ReactJS and Bootstrap.
The Node Server app can be found here: https://github.com/alekseylavrishin/kanbas-node-server-app

This application is called Recipe Finder. 

Recipe Finder utilizes the Spoonacular API to search and retrieve various culinary recipes. 


## Users:
Not including anonymous users, there are 3 distinct types of users:
1. Users: Ordinary users that can search and Like recipes. When a user "Likes" a recipe, it is added to their user profile under "Liked Recipes". Their username is also displayed in the recipe details, under the "Liked By" section. In addition to creating/deleting likes under recipes, users can also update their first name and last name under users/${myuserId}/edit.

2. Admins: Can perform all functions of a User. Admins can also view all registered users, create new users, delete users, and update user's information.

3. Influencers: Can perform all functions of a User. Influencers have the ability to "Feature" a recipe. "Featuring" a recipe allows it to be visible to all users accessing the application's homepage, /home.


## Domain Objects:
The Domain Objects selected for this project are the most important parts of a Recipe: Nutrition, Ingredients, Instructions.

When a Recipe is Featured: all 3 domain objects are captured from the API and uploaded to separate collections in MongoDB. These 3 Domain Objects are retrieved when a user presses the "Quick Look" button under "Featured Recipes" on the homepage. 

The Nutrition Domain Object is also retrieved when a user views their Liked Recipes and when an Influencer views their Featured Recipes.

## Relationship Diagram
![image](https://github.com/alekseylavrishin/kanbas-react-web-app/assets/78001914/8492dbba-8a4e-471d-8fd2-e3fc7b3e4c42)

 
