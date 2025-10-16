# Backend container for Flask + Playwright
# Use Playwright base image to include browsers and deps
FROM mcr.microsoft.com/playwright/python:v1.37.0-jammy

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PORT=5000

WORKDIR /app

# Install Python deps first for caching
COPY backend/requirements.txt ./
RUN pip install --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt && \
    pip install --no-cache-dir gunicorn

# Copy app source
COPY backend/ ./

EXPOSE 5000

# Run with gunicorn in production
CMD ["gunicorn", "-k", "gthread", "-w", "4", "-b", "0.0.0.0:5000", "app:app", "--timeout", "120"]
