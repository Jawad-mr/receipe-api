**Recipe Sharing API – README**
This is a backend API built using Node.js and Express for a simple recipe-sharing platform.

**Live API URL**
https://recipie-api-5w32.onrender.com

**API Endpoints**
Add a New Recipe (POST)

URL:

POST /api/recipes


Request Body (JSON)

{
  "title": "Pasta",
  "ingredients": "Pasta, Tomato sauce, Salt",
  "instructions": "Boil pasta and mix with sauce",
  "cookTime": "20 minutes"
}


Validation:

title, ingredients, instructions → required

difficulty → optional (default = "medium")

Example Success Response (201)

{
  "id": 1732538092314,
  "title": "Pasta",
  "ingredients": "Pasta, Tomato sauce, Salt",
  "instructions": "Boil pasta and mix with sauce",
  "cookTime": "20 minutes",
  "difficulty": "medium"
}

2️Get All Recipes (GET)

URL:

GET /api/recipes


Response Example (200)

[
  {
    "id": 1732538092314,
    "title": "Pasta",
    "ingredients": "Pasta, Tomato sauce, Salt",
    "instructions": "Boil pasta and mix with sauce",
    "cookTime": "20 minutes",
    "difficulty": "medium"
  }
]


**How to Run Project Locally**

Clone the Repository
git clone https://github.com/Jawad-mr/receipe-api.git
cd recipe-api
Install Dependencies
npm install
Create a .env file
PORT=3000
Start the Server
npm run dev

**Challenges Faced (Sample)**

Render required correct PORT configuration using process.env.PORT.
JSON file path had to be relative (./data/recipes.json).
Initial deployment failed due to typos (e.g., variable name mismatches).
Delay in response on free Render tier due to cold start.

**Author:**

Muhammad Jawad MR
