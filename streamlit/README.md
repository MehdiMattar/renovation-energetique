# Simulateur de rénovation
Placer streamlit_fusion à côté du dossier ML contenant le model.joblib exporté par ML.ipynb. Le .env du projet reste à la racine. Son jeton motherduck_token sert à la page Visualisations.
Depuis streamlit_fusion dans PowerShell :

    docker compose --env-file ..\.env up --build -d --wait

Ouvrir http://localhost:8501 pour Streamlit et http://localhost:8000/docs pour FastAPI. Les ports 8501 et 8000 doivent être disponibles. Pour utiliser la version de scikit-learn ayant entraîné le modèle, reporter la version affichée par sklearn.__version__ dans api/requirements.txt avant de construire les images.

Si votre équipe a modifié app/pages/Visualisations.py, conservez votre copie. Le simulateur est dans app/app.py et les projections sont calculées dans api/api.py.
