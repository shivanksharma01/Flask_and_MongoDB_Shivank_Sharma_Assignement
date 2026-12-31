# Flask & MongoDB – TuteDude DevOps Assignment

**Student:** Shivank Sharma

## Project setup

1. Create and activate a virtual environment:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Create your local environment file and add your own MongoDB Atlas credentials:
   ```bash
   cp .env.example .env
   ```
4. Run the application:
   ```bash
   python3 app.py
   ```
5. Open http://127.0.0.1:5000/

## Routes
- `/` displays the submission form.
- `/api` reads `data.json` and returns JSON.
- `/submit` validates the form and inserts the record into MongoDB Atlas.
- `/success` displays the success message.

## Security
- `.env` is intentionally excluded. Add your own MongoDB URI locally.
- Never commit database credentials or share your `.env` file.

## Screenshots
The existing screenshots folder is retained from the source archive and has not been relabelled as Shivank’s execution proof. Replace these with screenshots captured while running this project in Shivank’s own environment before submission.

## GitHub repository
Add the actual repository URL after creating and pushing the repository.
