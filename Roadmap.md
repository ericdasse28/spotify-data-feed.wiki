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
- [ ] Mettre à jour le readme

**Extraction**
- [x] Créer une application d'extraction (nommée `extractor`)
- [x] Créer un modèle `MyPlayedTracks`
- [ ] Implémentation en TDD
  - [ ] Connexion à l'API de Spotify grâce au client ID

Installer une CI GitHub
-----------------------


Intégrer un calendrier
----------------------
Le calendrier permettra de définir une période précise pour les chansons récemment écoutées