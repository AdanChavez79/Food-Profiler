# Food Profiler :hamburger: :cake: :apple: 
~**_Meal Recommendation Mobile App_**
## Team Members
* Adan Chavez (Team Lead)
* Alexander Lenz
* Kafai Lei

## Summary
Our application gives recommendations for users who want help planning their meals for the day. It will output 10 meals for the user to choose from and record their choices. Based on their history it will recommend meals it thinks they will like. Time of day, user preferences, allergies and last time eaten in a certain span of days is what we consider when recommending meals to users.

## System Overview 
#### Target Users and Scenario:
The app aims to make planning easier by tailoring recommendations via taste preferences, and time of day. Although college students were the main inspiration behind this idea, many people such as working professionals with busy lives could utilize this application to a great extent. A concrete example is a person logs a meal in the app. Let's say this meal contains beef, the next time the person uses the app they will be recommended items with beef in it. Over time the user will eat different things modifying what is recommended to them.

#### User Need → System Response:
Upon opening the app you will automatically receive recommendations based on what ingredients you like. These ingredients are weighted by a multitude of factors, meals with the ingredients that have high weightings will be at the top of the list. Our recommendation system contains multiple stages. 
The first phase is the ingredient phase which will weigh ingredients based on the frequency of items eaten, and the last time they were eaten (to lower scores if it hasn’t been eaten in a while). 
The second phase is the meal portion and will mirror the same process as phase 1. 
The goal of this is to represent a person’s taste, but also being flexible to change.

#### Current UI/UX:
The current UI has five main views: home, meal details, search, history, and preferences. The home screen highlights a daily recommended meal card and can expand into a recommendation feed with 10 personalized meal cards based on the user’s preferences. Users can open any meal to see a detailed view with nutrition information, servings, recipe category, ingredient lists pulled from the backend, step-by-step instructions, and an “Eat meal” action that saves the meal to history. The search view lets users browse meals by searching up ingredients. Upon clicking the ingredient all meals that contain it will be shown. The history page shows previously chosen meals with images, basic stats, and timestamps. The preferences page is focused on unwanted ingredients and allergens, with autocomplete suggestions and a day-parting toggle that affects recommendations.

## Data & Ingestion
#### Data Sources:
This is a recipe dataset that we used for our main source of data. Includes meal recipes, ingredients, calories, time to prepare, ratings etc.
https://www.kaggle.com/datasets/mayankkurta/recipe-dataset

#### Collection / Ingestion Pipeline:
To create the flavor profile, data is gathered when a user chooses to log a food. Once it is logged the meal and ingredients will be put into their food profile. We have around 10,000 meals with around 2700 ingredients.
The user is also able to input their preferences, exclude certain ingredients from the list provided form our dataset, these preferences will be logged in our database for future context recommendations.

## Personal Model & Context
#### Personal Model:
We are storing the users history of meals, their preferences of meals, preferences of ingredients, and allergies. We have a weight for every meal and ingredient. The weights are determined by how often the items are logged and how long it has been since they have eaten an item. For example if you log a meal, the weight for this meal will increase by one, as well as all of its ingredients. On top of that a variable named meals_since_eaten will be set to zero (same for its ingredients). Conversely meals_since_eaten will be increased by one for all other meals (same for all ingredients). Once meals_since_eaten has reached a certain threshold the weight of the meal of the ingredient will be lowered by one every time another meal is eaten.

#### Context:
We modify our recommendations based on time of day (breakfast meals: 3173, lunch meals: 1676, dinner meals: 5146), and when the last time a food was eaten. If you are eating a lot of the same food in a week, you want it to be recommended to you but not everyday.

## Search/Recommendation & Ranking
#### How Personal Model + Context Affect Ranking:
Once the personal model starts to be filled out, the rankings will shift to reflect the user's flavor profile. Furthermore only certain food items will be shown based on the time of day. Our distribution of food items are the following breakfast: 3173, lunch: 1676, dinner: 5146

## How to Run
#### Frontend:
* Have the latest version of node installed
* cd frontend
* npm install 
* npm start
* Press “w” to open web
* Inspect and change to phone view

#### Backend(.env file with a URL is required to connect to DB):
* Have python installed
* cd backend
* python -m venv venv
* venv\Scripts\activate
* Install all dependencies: pip install numpy pandas fastapi[all] asyncpg python-dotenv uvicorn
* uvicorn main:app --reload


## We Used
* TypeScript
* React Native & Expo
* Tailwind (NativeWind)
* PostgreSQL (NeonDB)
* FastAPI
* Uvicorn
* Asyncpg
* Pandas
* Numpy
