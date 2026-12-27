# Sanjeevini (AyurSutra)

Healthcare therapy-centre management web application built with Python, Flask, and MySQL.

## Features
- Role-based dashboards (`templates/dashboards/`: `admin.html`, `doctor.html`, `patient.html`, `bot.html`, `homerem.html`).
- Appointment booking (`book-appointment.html`) and rule-based + Gemini-assisted support (`rules.json`).
- Environment-variable configuration for MySQL, Flask session secret, and Gemini API key.

## Setup
```bash
pip install -r requirements.txt
cp .env.example .env
# Fill in DB_HOST, DB_USER, DB_PASSWORD, DB_NAME, FLASK_SECRET_KEY, and GEMINI_API_KEY in .env
python app.py
```
