# RateGames

A video game review site. Every game shows its average rating and number of reviews, and visitors can post 1–5 star reviews and add new games.

**Portfolio:** https://genaa06.github.io/Portfolio/Profile/

![RateGames home page](https://genaa06.github.io/Portfolio/Profile/assets/web/rategames.webp)

## The problem

Player opinions are scattered across many sites and accounts, so it is hard to see a game's overall rating quickly before trying it.

## What I did

- Built the database and connected it to PHP pages that list, add and delete games.
- Designed the site's interface and pages in HTML and CSS.
- Programmed the review system and the average rating for each game.

## Features

- Stats bar: number of games, number of reviews and the overall average rating
- A page for every game with its reviews and a 1–5 star review form
- Add games with colour-coded categories, and delete a game together with its reviews
- Arabic interface

## Tech

| Area | Used |
|---|---|
| Backend | PHP (mysqli, prepared statements against SQL injection) |
| Database | MySQL: `games` and `reviews` tables, `utf8mb4` for Arabic |
| Queries | `LEFT JOIN` with `AVG` and `COUNT` for each game's rating and review count |
| Frontend | HTML, CSS, JavaScript |

## Project files

| File | Purpose |
|---|---|
| `index.php` | Home page: stats and all games |
| `game_details.php` | One game with its reviews and the review form |
| `add_game.php` / `add_review.php` / `delete_game.php` | Add a game, add a review, delete a game |
| `config.php` | Database connection |
| `database.sql` | Creates the tables with sample games |

## Run it locally

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** and **MySQL**.
2. Copy this folder into `C:\xampp\htdocs\rategames`.
3. Open http://localhost/phpmyadmin, create a database named `reviews_db` (collation `utf8mb4_general_ci`), then open it → **Import** → choose `database.sql` → **Go**.
4. Open http://localhost/rategames/index.php
