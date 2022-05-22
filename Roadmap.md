Welcome to the spotify-data-feed wiki!


Plan d'action de migration vers Django 4
----------------------------------------
- [x] Installer pip tools
- [x] Renseigner les dépendances dans le fichier `requirements.in`
- [x] Générer le fichier `requirements.txt` grâce à `pip-compile`
- [x] Renseigner les dépendances de dev dans un fichier dev-requirements.txt
- [x] Rajouter Django aux dépendances
- [x] Créer un environnement virtuel et installer les dépendances
- [x] Créer un projet django spotify_feed


Toilettage de code
------------------
- [x] Corriger les erreurs générées par `flake8`
- [x] Formater le code avec `black`
- [x] Intégration de dotenv pour la gestion des variables d'environnement nécessaires au projet (USER_ID, TOKEN)

Migration vers Django
---------------------
- [x] Relier Django à PostgreSQL
- [ ] Rectification de l'arborescence du code
- [ ] Mettre à jour le readme

**Extraction**
- [x] Créer une application d'extraction (nommée `extractor`)
- [x] Créer un modèle `MyPlayedTracks`
- [x] Implémentation en TDD
  - [x] Récupération de chansons écoutées avant une période donnée
  - [x] Récupération de chansons écoutées après une période donnée

**Transformation**

Il s'agit de formatter les données reçues de l'API Spotify pour qu'elles
correspondent au modèle `MyPlayedTracks`

- [x] Créer une dataclasse pour représenter les données en provenance de Spotify
- [x] Implémenter le formatage des données dans la base de données
- [x] Ajouter une fixture paramétrisée au test de formatage
- [x] Créer un test pour s'assurer que les timestamps des données ainsi produites sont uniques

**Chargement en base de données**

Définir les données à charger...
La conception laisse à désirer

Améliorations
-------------
- [ ] Changer s'il y a lieu les types des champs du modèle `MyPlayedTracks`
- [ ] Ajouter l'album de chaque chanson
- [ ] Faire un modèle pour les artistes ainsi qu'une relation many-to-many entre les chansons et les artistes
- [ ] Intégrer les images des chansons
- [ ] Ajouter la durée des chansons dans le modèle
- [ ] Ajouter un attribut pour décrire si la chanson est explicite ou non
- [ ] Ajouter un modèle pour les requêtes de chansons

**Améliorations Django**
  - [ ] Amélioration du système d'authentification: Connexion à l'API de Spotify grâce au client ID

Intégration de d'autres sources
-------------------------------
Deezer ? Youtube ? Youtube Music ?
Une liste de sources ?

Migration vers une architecture hexagonale
------------------------------------------

Documentation
-------------
Mettre en place une documentation avec sphinx

Installer une CI GitHub
-----------------------
- [ ] Faire en sorte que les tests ne fassent pas de vrais appels à l'API de Spotify (VCR?)
- [ ] Mettre en place des actions GitHub
- [ ] Mettre en place un hook

Intégrer un calendrier
----------------------
Le calendrier permettra de définir une période précise pour les chansons récemment écoutées