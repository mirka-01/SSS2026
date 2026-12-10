FROM python:3.12-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends git && rm -rf /var/lib/apt/lists/*

RUN git clone https://github.com/mmenapace/SomeBankingApp.git /tmp/repo && \
    cp -r /tmp/repo/backend/. /app/ && \
    rm -rf /tmp/repo

RUN pip install --no-cache-dir -r requirements.txt "fastapi[standard]"

EXPOSE 8000

CMD ["fastapi", "run", "main.py", "--host", "0.0.0.0", "--port", "8000"]
