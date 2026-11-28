FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
COPY start.py ./start.py
ENV VOTERGUARD_DB=/app/data/voterguard.db
CMD ["python", "/app/start.py"]
