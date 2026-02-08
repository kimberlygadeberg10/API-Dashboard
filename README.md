
🌐 API Dashboard
A JavaScript Final Project

📌 Project Overview
This project is a multi-card API Dashboard built with vanilla JavaScript.
 Each card connects to a different public API and displays real-time data.
The goal of this project was to practice:
Using fetch() with real APIs


Working with async/await


Handling JSON responses (objects, arrays, nested data)


Updating the DOM dynamically


Debugging using DevTools


Using Git and GitHub properly


This project was built step-by-step, committing each feature along the way.

🧱 Project Structure
api-dashboard/
│
├── index.html
├── style.css
├── script.js
└── README.md


🐶 1. Dog API Card
API: Dog CEO API
 Endpoint: https://dog.ceo/api/breeds/image/random
 Function: loadDog()
What It Does
Fetches a random dog image


Displays it inside the Dog card


Runs automatically when the page loads


Skills Practiced
Basic fetch request


Handling a simple object response


Updating the DOM with innerHTML



🐱 2. Cat API Card
API: The Cat API
 Endpoint: https://api.thecatapi.com/v1/images/search
 Function: loadCat()
What It Does
Fetches a random cat image


Displays the first image from the returned array


Skills Practiced
Handling array-based API responses


Accessing data[0].url


Understanding different response structures



🌤 3. Weather API Card (Chicago, IL)
API: Open-Meteo
 Function: loadWeather()
What It Does
Fetches current weather for Chicago


Displays:


Temperature


Wind Speed


Skills Practiced
Working with latitude and longitude


Accessing nested JSON data


data.current_weather.temperature


Template literals



💱 4. Currency API Card
API: ExchangeRate API
 Function: loadCurrency()
What It Does
Fetches live exchange rates


Displays USD to EUR conversion


Skills Practiced
Accessing deeply nested properties


data.rates.EUR


Understanding large JSON objects



🎬 5. Movie API Card
API: TMDb (The Movie Database)
 Function: loadMovies()
What It Does
Fetches trending movies


Displays:


Movie title


Rating


Poster image


Notes
Required generating an API key


Required reading official documentation


Skills Practiced
Working with API keys


Parsing arrays of results


Building dynamic image URLs



🧑‍💻 6. GitHub User Card
API: GitHub Users API
 Function: loadGitHub()
What It Does
Takes user input (GitHub username)


Displays:


Profile picture


Name


Public repositories


Follower count


Link to profile


Skills Practiced
Handling user input


Dynamic API URLs


Real-time DOM updates



😂 7. Joke API Card
API: JokeAPI
 Function: loadJoke()
What It Does
Fetches a random joke


Displays joke text inside the card


Skills Practiced
Working with text-based API responses


Simple error handling



📚 8. Custom API Card
For this card, I experimented with an additional public API to practice reading documentation independently.
Goal
Learn how to explore unfamiliar APIs


Read response formats


Implement without step-by-step instructions


This helped build confidence working with APIs on my own.

🧠 What I Learned
APIs return data in many different formats


Some return objects, others return arrays


Nested data requires careful inspection


console.log() is extremely helpful


Git workflow matters (add → commit → push)


Rebasing and pulling fixes sync issues


This project made APIs feel less intimidating.

🚀 How to Run This Project
Clone the repository:

 git clone YOUR_REPO_URL


Open in VS Code


Open index.html with Live Server


Add your own TMDb API key inside script.js



💬 Final Thoughts
This project started off confusing, especially working with multiple APIs and different response formats. But building each card one at a time made everything more manageable.
It’s not perfect, but it shows my growth in:
JavaScript fundamentals


API integration


Debugging


Git workflow


I’m proud of how much I learned building this dashboard.

