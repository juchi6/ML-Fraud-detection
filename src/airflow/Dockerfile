FROM apache/airflow:2.10.5
#createmodel directory and take ownership of it
USER root
RUN mkdir -p /app/models

USER airflow
#copy requirements.txt to the image
COPY requirements.txt /tmp/requirements.txt
#install dependencies as root to avoid permission issues
RUN pip install -r /tmp/requirements.txt
#switch back to airflow user for safety
USER AIRFLOW