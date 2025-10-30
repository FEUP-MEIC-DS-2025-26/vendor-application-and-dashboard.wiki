# 🚀 Project Setup & Run Guide

This section is a step-by-step guide on how to setup and run our application.

## 0. Prerequisites

In order to run the application, some dependencies are required and should be installed in the system. These dependencies include:

- Node.js (v16 or higher);
- Python 3.8+;
- pip.

## 1. Frontend Development Server

The following commands should be run from the project base directory in order to setup the frontend application: 

```pwsh
cd frontend
npm install
npm run dev
```

The frontend will be available at `http://localhost:5173`

## 2. Backend Development Server

To setup the backend a few more commands are needed. These should be used in a different terminal:

```pwsh
cd backend
# Create and activate a virtual environment (recommended)
python -m venv venv
.\venv\Scripts\Activate       # On Windows PowerShell
# source venv/bin/activate    # On Linux/Mac

# Install dependencies
pip install -r requirements.txt

# Start the server
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The backend API will be available at `http://localhost:8000`

## 3. Production Build

To build and serve the frontend statically through the backend:

```pwsh
# Build the frontend
cd frontend
npm run build

# Start the backend (serves static files)
cd ..\backend
uvicorn app.main:app --host 0.0.0.0 --port 8000
```