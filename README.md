# RateGames 🎮

## About

RateGames is a simple web application for rating and reviewing games. It displays games with their average ratings calculated from user reviews.

Visitors can open any game to view previous reviews, add their own review, or add a new game.

The project is built using **PHP** and **MySQL**, with all data stored dynamically in the database.

## Features

- View available games
- View average game ratings
- Read previous reviews
- Add a new review
- Add new games
- Dynamic data stored in MySQL

## Technologies

- PHP
- MySQL
- HTML
- CSS
- XAMPP
- phpMyAdmin

## Requirements

- XAMPP
- Internet connection
- Visual Studio Code (optional)

## How to Run

### 1. Download the Project

Download the project files and place them inside the `htdocs` folder in XAMPP.

### 2. Start XAMPP

Open **XAMPP Control Panel** and start:

- Apache
- MySQL

### 3. Import the Database

Open **phpMyAdmin** by clicking **Admin** next to MySQL.

Select **Import**, choose the `.sql` database file, then click **Go**.

The database is named:

`reviews_db`

It contains two tables:

- `reviews`
- `games`

### 4. Run the Website

Make sure Apache and MySQL are running, then open the project in your browser.

Example:

```text
http://localhost/rategame/index.php
