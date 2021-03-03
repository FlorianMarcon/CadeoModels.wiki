# Docker Compose DNS

L'objectif de ce cette recherche est de chercher la possibilité de rediriger une requête vers un service docker en fonction du nom de domaine

## Step 1 - Création de faux container

Utilisation de [httpd](https://hub.docker.com/_/httpd) pour créer deux container nommé
  * apache-1-toremove
  * apache-2-toremove
qui contiennent chacun deux sites web différents.

## Step 2 - Création du docker compose


```yml

version: "1"
services:
  apache-1-toremove:
    image: apache-1-toremove
    ports:
      - "80:8080"
  apache-2-toremove:
    image: apache-2-toremove
    ports:
      - "80:80"
```

## Step 3 - Build du docker compose