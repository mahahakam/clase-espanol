# Clase de español en vivo

Application web pour un petit groupe d'espagnol : chaque élève répond aux exercices sur son appareil, la professeure voit les réponses en direct, pilote la séance et peut modifier les exercices.

- Une seule page : `index.html` (HTML + JavaScript, sans compilation).
- Connexion et base de données : Firebase (Authentication + Cloud Firestore).
- Configuration : coller l'objet `firebaseConfig` du projet dans la constante `FIREBASE_CONFIG` en haut du script.
- Les règles de sécurité Firestore (liste des adresses autorisées) se collent dans la console Firebase, pas dans ce dépôt.
