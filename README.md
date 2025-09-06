# FastAPI Example Project

This is a simple FastAPI project demonstrating basic REST API endpoints.

## Setup

1. Make sure you have Python 3.7+ installed
2. Create a virtual environment (optional but recommended):
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Linux/Mac
   # or
   .venv\Scripts\activate  # On Windows
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Running the application

To run the application, use the following command:

```bash
uvicorn main:app --reload
```

The API will be available at http://localhost:8000

## Available Endpoints

- GET `/`: Returns a "Hello World" message
- GET `/items/{item_id}`: Returns an item by ID with an optional query parameter `q`

## API Documentation

Once the application is running, you can access:
- Interactive API documentation at http://localhost:8000/docs
- Alternative API documentation at http://localhost:8000/redoc
