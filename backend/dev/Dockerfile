FROM python:3.12-slim

ENV FLASK_APP=app.py \
    FLASK_DEBUG=0 \
    PORT=3002

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 3001
CMD ["flask", "run", "--host=0.0.0.0", "--port=3001"]