# Resume Screening System

## Overview

Resume Screening System is a Streamlit-based web application designed to simplify the resume screening process. The application allows users to upload resumes, process candidate information, and store data in a database for further analysis and management.

## Features

* Upload resume files
* Extract information from resumes
* Store candidate data in a database
* Interactive web interface built with Streamlit
* Resume management and screening workflow

## Technologies Used

* Python
* Streamlit
* SQLite
* python-docx
* lxml

## Project Structure

* `app.py` – Main application file
* `uploads/` – Stores uploaded resumes
* `exports/` – Stores exported files
* `ats_enterprise.db` – Application database
* `resume_screening.db` – Resume screening database
* `resume_screening_enterprise.db` – Enterprise database

## Installation

1. Clone the repository
2. Create a virtual environment
3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Run the application

```bash
streamlit run app.py
```

## Purpose

This project was developed to automate and streamline the resume screening process through a simple and interactive web application.
