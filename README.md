# MovieReviewApp

# 🎬 Movie Review App

A full-stack Movie Review application built using **Node.js**, **Express.js**, **MongoDB**, and a JavaScript frontend. The application fetches movie information from **The Movie Database (TMDb) API** and allows users to add, edit, and view reviews stored in MongoDB.

## 🚀 Features

- Browse movie details using the TMDb API
- View movie posters, ratings, and descriptions
- Add reviews for any movie
- Edit existing reviews
- Store reviews in MongoDB
- RESTful API built with Node.js and Express
- Separate frontend and backend architecture

## 🛠️ Tech Stack

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB

### APIs
- The Movie Database (TMDb) API

## 📁 Project Structure

```
MovieReviewApp/
│
├── Fullstack/          # Frontend
│   ├── index.html
│   ├── movie.html
│   ├── script.js
│   ├── movie.js
│   ├── style.css
│   └── package.json
│
├── Review-Backend/     # Backend
│   ├── api/
│   ├── dao/
│   ├── server.js
│   ├── index.js
│   └── package.json
│
└── README.md
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/MovieReviewApp.git
cd MovieReviewApp
```

### 2. Install frontend dependencies

```bash
cd Fullstack
npm install
```

### 3. Install backend dependencies

```bash
cd ../Review-Backend
npm install
```

## ▶️ Running the Application

### Start the backend

```bash
cd Review-Backend
npm start
```

### Start the frontend

Open a second terminal.

```bash
cd Fullstack
npm start
```

The frontend and backend run independently.

## 🗄️ Database

This project uses **MongoDB** to store movie reviews.

Each review contains information such as:

- Movie ID
- Username
- Review text

Reviews can be:
- Created
- Updated
- Retrieved

through the backend REST API.

## 🌐 Movie Data

Movie information is fetched from **The Movie Database (TMDb) API**.

The application retrieves movie details such as:

- Title
- Overview
- Poster
- Rating
- Release date

## 📌 Future Improvements

- User authentication
- Delete reviews
- Search movies
- Pagination
- Responsive UI improvements
- User profiles
- Favorites/Watchlist
- Review Ananlysis with AI agents

## 👨‍💻 Author

**Kartheek Yadav**

GitHub: https://github.com/KartheekYadav87
