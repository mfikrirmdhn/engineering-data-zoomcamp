FROM python:3.13.4

WORKDIR /app

# Install curl
RUN apt-get update && apt-get install -y curl

# Install Python packages
RUN pip install --no-cache-dir \
    pandas \
    sqlalchemy \
    psycopg2

# Copy script
COPY ingestion_data.py .

ENTRYPOINT ["python", "ingestion_data.py"]