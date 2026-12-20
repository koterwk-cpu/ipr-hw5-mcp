FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt requirements.txt

RUN ["python", "-m", "pip", "install", "-r", "requirements.txt"]

COPY schedule.json schedule.json
COPY server.py server.py
COPY tools.py tools.py

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]