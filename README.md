# Dealership Reviews

A full-stack course capstone. Visitors browse car dealerships and read reviews. Signed-in users can post their own.

The course supplied the starter code, page templates and data files. My work was completing the application on top of them.

## What I built

- Django models for car makes and models
- Django views for sign-up, sign-out, dealers, dealer details and reviews
- Express endpoints that read dealerships from MongoDB
- React registration page and the app's routes
- Calls to a sentiment service that labels each review as positive, neutral or negative
- A GitHub Actions workflow that lints the Python and JavaScript on every push

## How it fits together

| Part | Folder | Job |
| --- | --- | --- |
| React frontend | `server/frontend` | Pages for dealers, reviews and accounts |
| Django app | `server/djangoapp` | Accounts, car data and calls to the other services |
| Express API | `server/database` | Dealers and reviews, stored in MongoDB |
| Sentiment service | `server/djangoapp/microservices` | Flask app that scores review text |

## Run it locally

You need Python 3, Node.js and Docker.

**Database and Express API**

```bash
cd server/database
docker build . -t nodeapp
docker compose up
```

**Frontend**

```bash
cd server/frontend
npm install
npm run build
```

**Django**

```bash
cd server
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open http://localhost:8000. Set `backend_url` and `sentiment_analyzer_url` in `server/djangoapp/.env` to match your own setup. Reviews show as neutral when the sentiment service isn't running.
