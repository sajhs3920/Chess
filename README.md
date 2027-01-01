# ♟️ Chess vs Computer

A free, browser-based chess game where you can challenge an AI opponent, improve your skills, and compete for a place on the global leaderboard. No downloads, installations, or account registration required.

## 🎮 Features

### ♟️ Play Against Computer
- Play chess directly in your browser.
- Choose from five difficulty levels:
  - Beginner
  - Easy
  - Intermediate
  - Advanced
  - Maximum
- Select your starting colour: White or Black.
- Choose match formats of 1, 3, or 5 rounds.
- Optional game timers of 5 or 10 minutes.

### 🏆 Scoring System
- Earn points for wins and draws.
- Higher difficulty levels award more points.
- Using hints or undoing moves costs 10 points per action.
- Challenge yourself to achieve the highest possible score.

### 🎨 Customisation
- Three different chessboard colour themes.
- Sound effects for an immersive playing experience.
- Light and dark display modes.
- Move history with an option to copy your moves.

### 🌍 Global Leaderboard
- Compete for a place among the top 10 players.
- Save your match scores to a shared leaderboard.
- Powered by Supabase database integration.

## 🛠️ Technology Stack

- **HTML5** – Application structure.
- **CSS3** – Styling, themes, and responsive interface.
- **JavaScript** – Game logic and interactions.
- **Chess Engine** – Computer opponent and chess gameplay logic.
- **Supabase** – Shared leaderboard database.

## 📁 Project Structure

```text
Chess-vs-Computer/
│
├── index.html       # Main game and chess engine
├── config.js        # Supabase leaderboard configuration
├── robots.txt       # Search engine crawling instructions
└── google*.html     # Google Search Console verification
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the project

```bash
cd Chess-vs-Computer
```

### 3. Launch the game

Open `index.html` in your browser.

No build process or package installation is required.

## ⚙️ Leaderboard Configuration

The leaderboard uses Supabase to store and retrieve player scores.

To configure the connection:

1. Create or access a Supabase project.
2. Configure the appropriate database table and permissions.
3. Add the required connection details in `config.js`.
4. Ensure the database policies allow the intended leaderboard operations.

**Security note:** Never expose your Supabase service-role key or other privileged credentials in client-side JavaScript. Use only appropriately restricted
