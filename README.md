🎬 IMDB Movie Information & PDF Generator

<img width="1275" height="662" alt="image" src="https://github.com/user-attachments/assets/5b6917d3-4128-45cf-aaf7-8c08cf01dae8" />

<img width="1260" height="664" alt="image" src="https://github.com/user-attachments/assets/e3cb183e-dbfa-4312-9ad1-47c991055757" />

<img width="594" height="456" alt="image" src="https://github.com/user-attachments/assets/ef41bb86-6b54-4c8a-8ab9-8eaf823242ce" />



A Python-based application that fetches movie details using the OMDB API and generates structured movie reports (including PDF output).
This project demonstrates API integration, modular Python design, and document generation.

🚀 Features

🔍 Fetch movie details from OMDB API

🎞 Retrieve IMDB ratings, cast, plot, year, genre, etc.

📄 Generate structured PDF reports

🧩 Modular architecture (agents, tools, API handler)

🔐 Environment variable support (.env for API keys)

📂 Project Structure
IMDB/
│
├── agents.py          # Agent logic for handling tasks
├── movie.py           # Movie data model
├── omdb.py            # OMDB API interaction
├── omdb_tools.py      # Helper tools for OMDB
├── pdf_tools.py       # PDF generation utilities
├── requirements.txt   # Dependencies
├── .env               # API key configuration
├── .gitignore
└── IMDB.code-workspace
⚙️ Installation
1️⃣ Clone the Repository
git clone https://github.com/your-username/IMDB-Movie-Project.git
cd IMDB-Movie-Project
2️⃣ Create Virtual Environment (Recommended)
python -m venv venv
venv\Scripts\activate   # Windows
3️⃣ Install Dependencies
pip install -r requirements.txt
🔑 Setup OMDB API Key

Get your free API key from:
👉 https://www.omdbapi.com/apikey.aspx

Create a .env file in root folder:

OMDB_API_KEY=your_api_key_here
▶️ Usage

Run the main script:

python agents.py

Enter the movie name when prompted.
The application will fetch movie details and generate a structured output (and PDF if enabled).

🛠 Technologies Used

Python

Requests

ReportLab / PDF Libraries

OMDB API

dotenv

📌 Example Output

Movie Title

Year

Genre

IMDB Rating

Plot Summary

Cast

Runtime

Director

🎯 Learning Outcomes

API Integration

Environment Variable Handling

Modular Python Development

PDF Automation

Clean Project Structuring

📜 License

This project is for educational purposes.


