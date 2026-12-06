FROM python:3.12-slim
WORKDIR /app
# Le gradient boosting utilise la bibliothèque OpenMP pour ses calculs.
RUN apt-get update && apt-get install -y --no-install-recommends libgomp1 && rm -rf /var/lib/apt/lists/*
# Installer les dépendances de l’API.
COPY streamlit/api/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Placer l’API et le modèle dans /app.
COPY streamlit/api/api.py .
COPY ML/model.joblib /app/model.joblib

# Utiliser le port fourni par Render, ou 8000 en local.
CMD ["sh", "-c", "exec uvicorn api:app --host 0.0.0.0 --port ${PORT:-8000}"]