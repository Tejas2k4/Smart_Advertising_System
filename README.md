# 📢 Personalized Ad Recommendation Platform

A web application built with **Flask** and **SQLite** where users can register, browse a personalized feed of ads, like or dislike them, publish their own ads with image uploads, and manage their profile. The ad ranking adapts to each user's behavior (clicks, likes and dislikes), and an admin panel gives an overview of all users and ads.

**Author:** Tejas ([@Tejas2k4](https://github.com/Tejas2k4))

---

## ✨ Features

**For users**

- Register, log in and log out
- Personalized ad feed (top 10 ads ranked for you)
- Like 👍 or dislike 👎 ads to tune what you see
- Click tracking that updates each ad's click-through rate (CTR)
- Publish your own ads with title, category, keywords, link, details, image and duration
- "My Ads" page to view stats, pause/activate or delete your ads
- Profile page with full name, email, gender, date of birth, phone, address and profile photo

**For admins**

- Separate admin login
- Dashboard listing all registered users and all ads with their stats

**Under the hood**

- Per-user folders storing preferences and profile as JSON
- Ads stored in SQLite, with an optional CSV backup (`ad_inventory.csv`)
- Image uploads restricted to `png`, `jpg`, `jpeg`, `gif`, `webp` and capped at 5 MB
- Automatic database setup and column migrations on startup

---

## 🧠 How the Ranking Works

Each ad gets a score, and the top 10 by score are shown:

```
score = CTR x 100
      + 15  if you liked this ad
      - 15  if you disliked this ad
      + 7   if the ad's category matches a category you liked
      - 7   if the ad's category matches a category you disliked
      + small random jitter (-3 to +3), fixed for your login session
```

- Ads with the same title are de-duplicated, keeping the one with the highest CTR.
- The jitter changes after each login, so the order feels fresh but stays stable during a session.
- Disliking an ad also lowers its global CTR by 0.4 (never below 0).

---

## 📋 Requirements

- Python 3.8 or higher
- Flask (SQLite, CSV and JSON support are built into Python)

---

## 🗂️ Project Structure

```
ad-platform/
├── app.py                  # Main Flask application
├── ads.db                  # Ads database (auto-created)
├── users.db                # Users database (auto-created)
├── ad_inventory.csv        # Ad backup/export (auto-created)
├── users/                  # Per-user JSON data (auto-created)
│   └── <username>/
│       ├── preferences.json
│       └── profile.json
├── static/
│   └── users/<username>/   # Uploaded images (auto-created)
└── templates/              # HTML pages (you must provide these)
    ├── index.html
    ├── login.html
    ├── register.html
    ├── publish.html
    ├── my-ads.html
    ├── profile.html
    ├── admin-login.html
    └── admin.html
```

> The `templates/` folder with all eight HTML files must exist before the app will work.

---

## 🚀 How to Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/Tejas2k4/personalized-ad-platform.git
   cd personalized-ad-platform
   ```

2. **(Recommended) Create a virtual environment**

   ```bash
   python -m venv venv
   ```

   Activate it:

   ```bash
   # Windows
   venv\Scripts\activate

   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install Flask**

   ```bash
   pip install flask
   ```

4. **Start the app**

   ```bash
   python app.py
   ```

5. **Open it in your browser**

   ```
   http://127.0.0.1:5000
   ```

On the first run, the app creates `ads.db`, `users.db`, the `users/` folders and `ad_inventory.csv` automatically.

---

## 📖 User Guide

### 1. Create an account

1. Go to `/register`.
2. Choose a username and password and submit.
3. Usernames are lowercased and must be unique.
4. You'll be redirected to the login page.

### 2. Log in

1. Go to `/login` and enter your credentials.
2. After logging in you land on the home page with your personalized ad feed.
3. Use **Logout** (`/logout`) when you're done.

### 3. Browse and interact with ads

- The home page shows up to 10 ads ranked for you.
- **Like** an ad to see more of it and similar categories.
- **Dislike** an ad to see less of it and similar categories.
- **Click** an ad to open it. This counts as a click and updates its CTR.

### 4. Publish your own ad

1. Open `/publish`.
2. Fill in the form:

   | Field | Required | Notes |
   |---|---|---|
   | Title | Yes | Name of your ad |
   | Image | Yes | png, jpg, jpeg, gif or webp, max 5 MB |
   | Category | No | Used for personalization |
   | Keywords | No | Comma-separated words |
   | Link | No | Where the ad should send people |
   | Details | No | Description shown with the ad |
   | Duration (days) | No | Defaults to 7, minimum 1 |

3. Submit. You'll be taken to **My Ads**.

### 5. Manage your ads

On `/my-ads` you can see each ad's clicks, impressions, CTR, status and dates, and you can:

- **Toggle** an ad on or off
- **Delete** an ad

You can only manage ads that you own.

### 6. Update your profile

On `/profile` you can set your full name, email, gender, date of birth, phone number, address and a profile photo. Saving without choosing a new photo keeps your old one.

### 7. Admin panel

1. Go to `/admin-login`.
2. Log in with the admin credentials set in `app.py`.
3. The `/admin` dashboard lists all users and all ads with their stats.

> ⚠️ **Change the default admin credentials in `app.py` before sharing or deploying this project.**

---

## 🔌 Routes Overview

| Route | Method | Purpose |
|---|---|---|
| `/` | GET | Home page (login required) |
| `/register` | GET, POST | Create an account |
| `/login` | GET, POST | Log in |
| `/logout` | GET | Log out |
| `/get_ads` | GET | JSON list of the top 10 personalized ads |
| `/like/<ad_id>` | POST | Like an ad |
| `/dislike/<ad_id>` | POST | Dislike an ad |
| `/click/<ad_id>` | POST | Record a click |
| `/publish` | GET, POST | Publish a new ad |
| `/my-ads` | GET | View your ads |
| `/ad/toggle/<ad_id>` | POST | Activate or pause your ad |
| `/ad/delete/<ad_id>` | POST | Delete your ad |
| `/profile` | GET, POST | View and edit your profile |
| `/admin-login` | GET, POST | Admin login |
| `/admin` | GET | Admin dashboard |

---

## ⚠️ Known Limitations

These are good to know, and worth fixing before using the project beyond learning or demos:

- **Passwords are stored in plain text** in the database (and in `users/<username>/details.txt`). Use hashing (e.g. `werkzeug.security.generate_password_hash`) instead.
- **Hardcoded secrets:** the Flask `secret_key` and the admin username/password are written in the code. Move them to environment variables.
- **Debug mode is on** (`app.run(debug=True)`). Turn it off in production.
- **No CSRF protection** on forms and POST actions.
- **Empty at first:** the ads table starts empty. Register a user and publish ads through `/publish` to see content in the feed.
- **Impressions are never incremented**, so CTR is effectively based on clicks only.
- **Paused and expired ads still appear** in the feed, because `/get_ads` does not check `is_active` or `end_date`.
- **Jitter only for logged-in users**, so the ranking for visitors without a session is not varied.
- The `ad_inventory.csv` file is only used to fill in missing ad links, not to import new ads.

---

## 🔮 Future Improvements

- Hash passwords and use environment variables for secrets
- Filter the feed by `is_active` and `end_date`
- Track impressions properly for accurate CTR
- Add search and category filters
- Add ad editing and analytics charts
- Add CSRF protection and form validation
- Deploy to a cloud platform with a production server (e.g. Gunicorn)

---

## 🤝 Contributing

Contributions, issues and suggestions are welcome. Fork the repo, create a branch, and open a pull request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ If you found this project helpful, consider giving it a star on GitHub!
