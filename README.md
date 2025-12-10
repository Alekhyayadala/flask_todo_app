# Flask To-Do App

A simple task management web application built with Flask and SQLite.

## Features
- Add tasks
- Mark tasks as completed / undo
- Delete tasks
- Persistent storage with SQLite
- Bootstrap-styled UI

## Setup (local)

1. Create and activate a virtual environment (recommended)
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Run the app
```bash
python app.py
```

4. Open your browser at http://127.0.0.1:5000

## Project Structure
```
flask_todo/
├─ app.py
├─ tasks.db (created at runtime)
├─ templates/
│  ├─ base.html
│  └─ index.html
├─ static/
│  └─ style.css
├─ requirements.txt
└─ README.md
```

## Deployment (optional)
- You can deploy this app to Render or Heroku. Make sure to set `FLASK_ENV=production` and use a production-ready server like Gunicorn.

## License
MIT
