# 🎬 Personal Movie & TV Watchlist Telegram Bot

A self-hosted Telegram bot written in Python that imports your personal **IMDb ratings & watchlist CSVs**, tracks what you watch and rate, recommends new movies and TV shows tailored to your favorite genres and actors, and checks trailers and regional streaming availability.

## ✨ Key Features
- **IMDb CSV Import & Full JSON Backup:** Seed your catalog from IMDb `ratings.csv` and `watchlist.csv`, or export/restore via `/export` and JSON upload.
- **Smart Search & Actor Disambiguation:** `/search` and `/addactor` show a *"Did you mean?"* picker before opening full poster cards.
- **Trailers & Where to Watch:** One-tap **🎞 Trailer & Stream** button on cards using videos and regional watch providers.
- **Personalized Recommendations & Alerts:** `/recommend` suggests movies and series based on your top-rated genres and favorite people, while `/upcoming` tracks new releases starring your favorite actors.
- **Personal Stats & 10/10 Hall of Fame:** `/stats` displays your movie vs. series breakdown, rating distribution, top genres, and a clickable **🏆 10/10 Hall of Fame**.
- **24/7 Cloud Ready:** Includes `Dockerfile`, `Procfile`, and `requirements.txt` for Railway, Render, or local execution.
<img width="359" height="290" alt="Movie_Bot3" src="https://github.com/user-attachments/assets/aee81641-909e-4630-8967-3e6212418150" />
<img width="371" height="271" alt="Movie_Bot2" src="https://github.com/user-attachments/assets/53b1dd64-a836-4bd5-ad5b-2cc38ae05636" />
<img width="305" height="164" alt="Movie_Bot1" src="https://github.com/user-attachments/assets/9791b23d-4f9d-465c-a1ab-d6232cbd846c" />

---

## 🔑 Step 1: Get Your Free API Keys & Telegram Bot Token

### 1. Create a Telegram Bot & Get Your Token
1. Open Telegram and search for **`@BotFather`** (look for the blue verified checkmark) or open `https://t.me/BotFather`.
2. Send `/newbot` and follow the prompts:
   - Enter a **display name** (e.g., `My Movie Bot`).
   - Enter a unique **username** ending in `bot` (e.g., `my_personal_imdb_bot`).
3. `@BotFather` will reply with an **HTTP API Token** (looks like `123456789:AAHdqTcvCH1vGWJxfSeofSAs0K5PALDsaw`). Copy and keep it private.

### 2. Get a Free TMDb API Key
1. Create a free account at [themoviedb.org](https://www.themoviedb.org/) and verify your email.
2. Go to **Settings → API** (on desktop web) and click **Request an API Key → Developer**.
3. Fill out the short form (for **Application URL**, you can enter `https://github.com/yourusername` or `http://localhost`, and describe it as a personal non-commercial project).
4. Copy your **API Key (v3 auth)** from the API settings page.

### 3. Get a Free OMDb API Key
1. Go to [omdbapi.com/apikey.aspx](https://www.omdbapi.com/apikey.aspx).
2. Select the **FREE! (1,000 daily limit)** account type, enter your email address, and submit.
3. Open the email from OMDb and click the activation link to enable your API key.

---

## 🚀 Step 2: Run the Bot (Locally or in the Cloud)

### Option A: Run Locally on Your Computer
1. Install Python 3.11+ and run:
   ```bash
   pip install -r requirements.txt


Set your environment variables:
Windows (Command Prompt):

DOS
set TELEGRAM_BOT_TOKEN=your_telegram_token
set TMDB_API_KEY=your_tmdb_key
set OMDB_API_KEY=your_omdb_key
set WATCH_REGION=US
python movie_bot.py

macOS / Linux:

Bash
export TELEGRAM_BOT_TOKEN="your_telegram_token"
export TMDB_API_KEY="your_tmdb_key"
export OMDB_API_KEY="your_omdb_key"
export WATCH_REGION="US"
python movie_bot.py

Option B: Deploy 24/7 on Railway
Fork this repository to your own GitHub account.

Create a new project on railway.com from your forked repo.

Attach a Volume mounted at /data.

Add these Variables in your Railway service:

TELEGRAM_BOT_TOKEN

TMDB_API_KEY

OMDB_API_KEY

DATA_DIR=/data

WATCH_REGION=US (or your two-letter country code)

Step 3: Import Your IMDb Watch History
Go to IMDb → Your Ratings (and Your Watchlist) → click the three-dot menu → Export to download ratings.csv and watchlist.csv.
