# Green Sensor — site web

Site web du projet **Green Sensor**, un service de gestion de capteurs connectés (technologie Arduino). Projet de groupe réalisé en 2022 pendant mes études d'informatique.

## Ce que fait le projet

- Page d'accueil et présentation du service, avec trois formules d'abonnement (gratuite, standard, professionnelle)
- Pages de connexion, d'inscription et de réinitialisation du mot de passe
- Gestion des capteurs : ajout d'un capteur, fiche d'identité, détails
- Groupes de capteurs, outil d'analyse, paiement et souscription d'abonnement
- Authentification des utilisateurs (mots de passe hachés en SHA-256)

Certaines vues sont encore à l'état de maquette : les routes en commentaire dans `views.py` ne sont pas implémentées.

## Technologies

Python · Flask · Flask-SQLAlchemy (SQLite) · Flask-Login · Flask-WTF · Bootstrap 4 · HTML / CSS

## Lancer le projet

```bash
python -m venv venv
source venv/bin/activate      # Windows : venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env         # puis changer SECRET_KEY
flask syncdb                  # crée les tables
flask newuser <nom> <mot_de_passe>
flask run
```

Le site est ensuite disponible sur http://127.0.0.1:5000.

## Mon rôle

J'ai développé la grande majorité du site web (≈ 40 commits sur 43 dans le dépôt GitLab d'origine). Le dépôt de l'équipe, avec la partie capteur (base de données, code embarqué) et la soutenance, est sur GitLab : https://gitlab.com/Tidam/projetcapteur2a
