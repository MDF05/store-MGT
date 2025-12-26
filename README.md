# Store Management System

A full-stack Store Management System built with Flask (Backend) and Vue.js (Frontend).

## Features
- **Inventory Management**: Add, update, and delete products and categories.
- **Point of Sale (POS)**: Process sales transactions with a shopping cart interface.
- **Analytics Dashboard**: View real-time sales data, charts, and key performance indicators.
- **Premium UI**: Modern dark-themed design with glassmorphism effects.

## Prerequisites
- Python 3.x
- Node.js & npm

## Setup Instructions

### 1. Backend Setup
The backend handles the database and API logic.

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment (Windows)
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Initialize Database with Seed Data
python seed.py

# Run the Server
python app.py
```
The backend will run on `http://localhost:5000`.

### 2. Frontend Setup
The frontend is a Vue.js Single Page Application.

```bash
cd frontend

# Install dependencies
npm install

# Run the Development Server
npm run dev
```
The frontend will typically run on `http://localhost:5173`.

## Architecture
- **Backend**: Flask, SQLAlchemy (SQLite), Pandas (Analytics)
- **Frontend**: Vue 3, Pinia (Store), Vue Router, Chart.js, Vanilla CSS

## Usage
1. Open the frontend URL.
2. Go to **Inventory** to add categories and products.
3. Go to **Point of Sale** to simulate sales.
4. Go to **Dashboard** to view the analytics (Revenue, Sales Count).
