FROM mcr.microsoft.com/devcontainers/python:1-3.11-bookworm

WORKDIR /workspaces/Outbreak-Readiness-System

COPY requirements.txt /tmp/requirements.txt
RUN grep -ivE '^torch-cpu([[:space:]]|$)' /tmp/requirements.txt > /tmp/requirements-core.txt \
    && python -m pip install --no-cache-dir -r /tmp/requirements-core.txt \
    && python -m pip install --no-cache-dir torch --index-url https://download.pytorch.org/whl/cpu \
    && rm /tmp/requirements.txt /tmp/requirements-core.txt

RUN python -m pip install --no-cache-dir ipykernel

RUN python -m ipykernel install --prefix=/usr/local --name outbreak-readiness --display-name "Python 3 (Outbreak Container)"
