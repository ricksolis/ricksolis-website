FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .
COPY templates/ templates/
COPY viztool/ viztool/

EXPOSE 8000

# The viz page is ~5MB, so give workers a generous timeout and let
# gunicorn handle a few concurrent recruiters just fine.
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "--timeout", "60", "app:app"]
