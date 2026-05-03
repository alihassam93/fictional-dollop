# AI Side Hustles Flask App

## Setup
1. Install requirements:
   pip install -r requirements.txt

2. Set DATABASE_URL:
   export DATABASE_URL=your_neon_postgres_url

3. Run app:
   python app.py

## Neon Table
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    title TEXT,
    description TEXT
);
