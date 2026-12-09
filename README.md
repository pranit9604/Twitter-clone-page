<p align="center">
  <img src="docs/banner.png" alt="Twitter clone – a lightweight micro-blogging feed built with React" width="100%" />
</p>

<h1 align="center">🐦 Twitter Clone Page</h1>

<p align="center">
  A simple Twitter-style feed built with <b>React</b>. Post short updates, like, retweet, reply and delete – and everything is kept in your browser between visits.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Storage-localStorage-1d9bf0" alt="localStorage" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3" />
</p>

> A learning project – not affiliated with Twitter / X.

---

## ✨ Features

- ✍️ **Post tweets** – newest posts appear at the top with a timestamp
- ❤️ **Like** – a like counter on every tweet
- 🔁 **Retweet** – repost any tweet to the top of the feed
- 💬 **Reply** – open a reply box under a tweet and add threaded replies
- 🗑️ **Delete** – remove a tweet from the feed
- 💾 **Persistent feed** – tweets and replies are saved to `localStorage`, so they survive a page reload

## 🛠️ Tech Stack

| Area        | Technology |
| ----------- | ---------- |
| Framework   | React 18 (Create React App) |
| State       | `useState`, `useEffect` with lazy initial state |
| Persistence | Browser `localStorage` |
| Styling     | Component-level CSS files |

## 🧩 Component Overview

```mermaid
flowchart TD
    App["App.js<br/>tweets state + localStorage sync"] --> Header
    App --> TweetInput["TweetInput<br/>compose a new tweet"]
    App --> TweetList["TweetList<br/>renders each tweet"]
    TweetList --> Tweet["Tweet<br/>like · retweet · reply · delete"]
```

## 📂 Project Structure

```
Twitter-clone-page/
└── src/
    ├── App.js                 # Holds tweets, saves them to localStorage
    ├── index.js
    └── components/
        ├── Header.js / .css
        ├── TweetInput.js / .css
        ├── TweetList.js / .css  # Tweet card with actions and replies
        ├── Tweet.js
        └── Reply.js
```

## 🚀 Getting Started

**Prerequisites:** Node.js 18+ and npm.

```bash
# 1. Clone the repository
git clone https://github.com/pranit9604/Twitter-clone-page.git
cd Twitter-clone-page

# 2. Install dependencies
npm install

# 3. Start the app
npm start
```

Open **http://localhost:3000** in your browser.

### Available scripts

| Command         | What it does                     |
| --------------- | -------------------------------- |
| `npm start`     | Run the app in development mode  |
| `npm test`      | Run tests in watch mode          |
| `npm run build` | Build the app for production     |

## 🗺️ Roadmap

- [ ] Save like counts along with tweets
- [ ] User accounts and a shared feed with Firebase
- [ ] Character limit and image attachments

## 👤 Author

**Pranit Kakan** – [@pranit9604](https://github.com/pranit9604)

If you like this project, please give it a ⭐!
