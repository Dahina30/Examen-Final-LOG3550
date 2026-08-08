# Task Manager API

Nom : Isidore Dahina
Matricule : isid95580200

## Description

API construite avec FastAPI permettant de gerer des taches (creer, consulter,
modifier, supprimer) au format JSON. Les donnees sont conservees
temporairement dans une liste Python en memoire ; aucune base de donnees
n'est utilisee.

## Installation

pip install -r requirements.txt

## Demarrage

python -m uvicorn app.main:app --reload

## Documentation

http://127.0.0.1:8000/docs

## Endpoints

| Methode | Endpoint          | Resultat attendu                    |
|---------|--------------------|----------------------------------------|
| GET     | /                  | Message d'accueil                     |
| GET     | /student           | Nom et matricule de l'etudiant        |
| GET     | /tasks             | Liste de toutes les taches            |
| GET     | /tasks/{task_id}   | Une tache precise ou une erreur 404   |
| POST    | /tasks             | Creation d'une tache, reponse 201     |
| PUT     | /tasks/{task_id}   | Modification d'une tache              |
| DELETE  | /tasks/{task_id}   | Suppression d'une tache               |

## Amelioration personnelle

Fonctionnalite choisie : recherche de taches par titre.

- GET /tasks/search?query=mot : retourne les taches dont le titre contient
  le mot recherche.