# Projet fullstack : Django &  Next.js

Application web moderne combinant la  puissance de django et DRF pour l'API et la rapidite de Next.js pour l'interface utilisateur qui permet de gerer ses depenses personelles.

## Structure  du Projet

- `/backend` : API REST avec **Django et DRF**
- `/frontend` : Application clientdeveloppee avec **Next.js(React)**

## Installation et lancement

### 1. Backend 

1. Naviguer dans le dossier backend:
```
cd backend
```

2. Creez et activez l'environnement virtuel:
python3 -m venv env
source env/bin/activate

3. Installez les dependances:
```
pip install -r requirements.txt
```

4. lancez les migrations et le serveur: 
```
python manage.py migrate
python manage.py runserver
```
