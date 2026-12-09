From python:3.9-slim

Workdir /app

Copy app.py requirements.txt .

Run pip install -r requirements.txt

Expose 8501

Cmd ["streamlit", "run", "app.py", "--server.address=0.0.0.0"]