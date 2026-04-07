# KinoSamkaro (Movie Universe) 🎬

A modern, interactive movie catalog web application inspired by IMDb. This project features a clean, light-mode design and provides a seamless user experience for browsing movies, discovering top-rated films, exploring actors, and managing a personal watchlist.

## ✨ Features

* **Movie Catalog:** A clean grid layout displaying movie posters.
* **Detailed Movie Pages:** Edge-to-edge layout featuring the movie's title, release year, duration, IMDb rating, synopsis, director, cast, and a playable embedded trailer.
* **Top Rated Podium:** A creative, Olympic-style podium displaying the top 3 highest-rated movies.
* **Interactive Actors Section:** A dedicated section for actors with circular, grayscale portraits that turn into full color on hover. Clicking an actor opens a modal with their biography.
* **Personal Watchlist:** Users can add or remove movies from their watchlist. The data is saved locally in the browser using `localStorage`, so the list persists even after a page refresh.
* **Responsive Design:** Styled with raw CSS to ensure a smooth experience.

## 🛠️ Technologies Used

* **HTML5:** Semantic markup for structuring the application.
* **CSS3:** Custom styling, Flexbox, CSS Grid, animations, and transitions (No external frameworks).
* **Vanilla JavaScript (ES6+):** DOM manipulation, event handling, data rendering, and `localStorage` management.

## 📁 Project Structure

```text
├── index.html   # The main HTML document
├── style.css    # All styles and layout configurations
├── script.js    # Movie data, actor data, and application logic
└── README.md    # Project documentation