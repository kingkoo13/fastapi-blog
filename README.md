# FastAPI Blog API

A minimal FastAPI starter API.

## Run on Windows PowerShell

Create and activate a virtual environment, then install the project dependencies:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m pip install -r requirements.txt
```

Start the development server from the project root:

```powershell
fastapi dev app/main.py
```

Open `http://127.0.0.1:8000/` for the welcome endpoint or `http://127.0.0.1:8000/docs` for interactive API documentation. The `/health` endpoint returns a basic health status.
