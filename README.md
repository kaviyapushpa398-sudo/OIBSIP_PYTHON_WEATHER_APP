# OIBSIP_PYTHON_WEATHER_APP

🌦️ Python Weather App 

A simple yet powerful Weather Application built using Python that displays weather details for a user-entered city using a local dataset (CSV/JSON) instead of external APIs.

---

📌 Internship Information

This project was developed as part of my internship at Oasis Infobyte, where I worked on real-world tasks to strengthen my skills in Python, data handling, and application development.

The internship provided:

- Hands-on project experience
- Exposure to real-world problem solving
- Opportunity to build portfolio-ready applications

Oasis Infobyte offers internships across multiple domains like web development, data science, and Python programming, helping students gain practical knowledge through project-based learning.

---

🎯 Project Overview

This project simulates a real-world weather app by fetching data from a local file. It helps in understanding core programming concepts like:

- File handling
- Data processing
- User input validation
- CLI and GUI development

---

🎯 Features

🔰 CLI Version

- Enter a city name via terminal
- Displays:
  - 🌡️ Temperature
  - 💧 Humidity
  - 🌥️ Weather condition
  - 🌬️ Wind speed
- Handles invalid city input gracefully

---

🖥️ GUI Version (Advanced)

- Built using Tkinter / PyQt
- User-friendly interface with:
  - Input field
  - Search button
  - Dynamic weather display
- Optional visual enhancements (icons, themes)

---

📂 Project Structure

weather-app/
│── data/
│   └── weather_data.csv
│── cli_app.py
│── gui_app.py
│── README.md

---

📊 Sample Dataset (CSV)

city,temperature,humidity,condition,wind_speed
Chennai,32,70,Sunny,15
Mumbai,30,80,Cloudy,10
Delhi,28,60,Clear,12
Bangalore,25,65,Rainy,8
Hyderabad,31,55,Sunny,14

---

⚙️ Installation

pip install pandas

---

▶️ Usage

Run CLI Version

python cli_app.py

Run GUI Version

python gui_app.py

---

🚀 Advanced Features

- 🔍 Partial city search
- 🕘 Recent search history
- 🌡️ Unit conversion
- 📊 Charts using matplotlib
- 🌙 Dark/light mode
- ✏️ Add/update weather manually

---

⚠️ Limitations

- No real-time weather updates
- Static dataset
- No API usage

---

🎯 Learning Outcomes

- Python file handling
- Data filtering
- GUI basics
- Error handling
- Project structuring

---

✨ Developed during internship to demonstrate practical Python application development skills.
