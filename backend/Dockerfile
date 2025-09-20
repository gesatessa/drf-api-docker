# Use Python base
FROM python:3.12-slim

# Set env vars
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# Create work dir
WORKDIR /app

# Install system dependencies before pip packages (if you need psycopg2, Pillow, etc.)
# RUN apt-get update && apt-get install -y \
#     build-essential libpq-dev \
#     && rm -rf /var/lib/apt/lists/*

# Install deps (as root)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Create a non-root user
RUN addgroup --system django && adduser --system --ingroup django django

# Copy source and fix ownership
COPY --chown=django:django . /app

# Switch to non-root user
USER django

# document port exposed by the app
EXPOSE 8000

# Run server
# 0.0.0.0 to be accessible from outside the container
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]