# User Management App

Application web de gestion d’utilisateurs développée avec une architecture 3 tiers et déployable avec Docker, Docker Compose et Kubernetes.

## Objectif du projet

Le projet a pour objectif de créer une application permettant de gérer des utilisateurs à travers les opérations principales d’un CRUD :

- ajouter un utilisateur
- afficher la liste des utilisateurs
- modifier un utilisateur
- supprimer un utilisateur
- rechercher un utilisateur

L’accent a également été mis sur la partie déploiement avec Docker et Kubernetes.

## Architecture

L’application suit une architecture 3 tiers :

- **Frontend** : interface web servie par Nginx
- **Backend** : API REST développée avec Node.js et Express
- **Base de données** : PostgreSQL

### Schéma logique

Utilisateur → Frontend (Nginx) → Backend (Express) → PostgreSQL

## Technologies utilisées

- Node.js
- Express
- PostgreSQL
- Nginx
- Docker
- Docker Compose
- Kubernetes
- Minikube
- WSL / Linux

## Fonctionnalités

- ajout d’utilisateurs
- affichage de tous les utilisateurs
- recherche par nom, email, rôle ou statut
- modification d’un utilisateur
- suppression d’un utilisateur
- gestion des rôles et statuts
- persistance des données avec PostgreSQL

## Structure du projet

```bash
user-management-app/
│
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   └── nginx.conf
│
├── db/
│   └── init.sql
│
├── k8s/
│   ├── app-configmap.yaml
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   ├── frontend-deployment.yaml
│   ├── frontend-nginx-configmap.yaml
│   ├── frontend-service.yaml
│   ├── postgres-deployment.yaml
│   ├── postgres-pvc.yaml
│   ├── postgres-secret.yaml
│   └── postgres-service.yaml
│
└── docker-compose.yml
