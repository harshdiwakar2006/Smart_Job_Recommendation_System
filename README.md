# Smart_Job_Recommendation_System

# Smart Job Recommendation System

A full-stack web application that matches candidates with relevant job opportunities, provides AI-assisted workflow capabilities, and supports resume building/management. Deployed on Vercel and structured around modular Django apps.

**Live Demo:** [smart-job-recommendation-system-sage.vercel.app](https://smart-job-recommendation-system-sage.vercel.app/)

---

## Key Features

- **Authentication & Accounts (`authentication`, `accounts`)**: User registration, sign-in/sign-out flows, and profile/account management.
- **Job Matching & Recommendation Engine (`job_engine`)**: Core logic and views for discovering, filtering, and recommending job listings tailored to user profiles.
- **AI Assistance (`ai`)**: Dedicated module for AI-powered features and intelligent recommendations.
- **Resume Module (`resume`)**: Tools and workflows for creating and managing resumes alongside job applications.
- **Deployment Ready (`vercel.json`, `staticfiles`)**: Configured for serverless/web deployment on Vercel with static asset handling.

---

## Tech Stack

- **Backend**: Python, Django (`manage.py`, modular Django apps)
- **Frontend**: JavaScript (**31.6%**), CSS (**30.4%**), HTML (**23.3%**)
- **Database**: SQLite (`db.sqlite3` for local development) / PostgreSQL (production)
- **Hosting / Deployment**: Vercel (`vercel.json`)

---

## Project Structure

```text
Smart_Job_Recommendation_System/
├── accounts/          # User profile and account management
├── ai/                # AI-driven recommendation / assistant features
├── authentication/    # Login, registration, and session handling
├── job_engine/        # Job listings and recommendation engine
├── resume/            # Resume creation and management
├── static/            # Source static assets (CSS, JS, images)
├── staticfiles/       # Collected static assets for production/deployment
├── templates/         # HTML templates
├── db.sqlite3         # Local SQLite database
├── manage.py          # Django management CLI
├── requirements.txt   # Python dependencies
└── vercel.json        # Vercel deployment configuration
