# Game-stats-tracker
A clean and lightweight Flask web application for tracking player statistics across different games. Users can enter kills, deaths, wins, losses, and matches played. The app automatically calculates each player's K/D ratio and displays all stats in a clean table.

🏷️ Badges
https://img.shields.io/badge/Python-3.x-blue  
https://img.shields.io/badge/Flask-3.1.3-lightgrey  
https://img.shields.io/badge/SQLite-Database-blue  
https://img.shields.io/badge/Status-Active-brightgreen

📌 Overview
This project allows users to:

Add player statistics through a web form

View all saved players in a structured table

Automatically calculate Kill/Death (K/D) ratio

Delete individual players

Clear all stored stats

Store data locally using SQLite

It’s simple, fast, and perfect for personal use or as a starter Flask project.

🧠 Features
✔️ Add player stats

✔️ Auto‑calculated K/D ratio

✔️ SQLite database (no setup required)

✔️ Delete individual entries

✔️ Clear all stats

✔️ Clean HTML templates using Jinja2

✔️ Minimal dependencies

📂 Project Structure
Code
game-stats-tracker/
│
├── app.py               # Flask routes and server logic
├── database.py          # Database functions + K/D calculation
├── game_stats.db        # SQLite database (auto-created)
├── requirements.txt     # Python dependencies
│
└── templates/
    ├── index.html       # Add stats form
    └── players.html     # Stats table
🧮 K/D Ratio Logic
The K/D ratio is calculated inside database.py:

Code
kd = kills / deaths if deaths != 0 else float(kills)
This ensures:

No division-by-zero errors

Players with 0 deaths receive a perfect K/D equal to their kills

📦 Installation
1. Clone the repository
Code
git clone https://github.com/Ashton0806/game-stats-tracker.git
cd game-stats-tracker
2. Install dependencies
Code
pip install -r requirements.txt
▶️ Running the App
Start the Flask server:

Code
python app.py
Then open your browser and go to:

Code
http://127.0.0.1:5000/
🗄 Database Schema
Column	Type	Description
id	INTEGER	Primary key
username	TEXT	Player name
game_name	TEXT	Game title
kills	INTEGER	Total kills
deaths	INTEGER	Total deaths
wins	INTEGER	Total wins
losses	INTEGER	Total losses
matches_played	INTEGER	Total matches


🧹 Data Management
Delete a single player using the delete button

Clear all players using /clear

All changes update the SQLite database instantly

🤝 Contributing
Pull requests are welcome.
If you’d like to expand the project (charts, leaderboards, authentication, etc.), feel free to fork and build on it.

📄 License
This project is open-source and free to use.
