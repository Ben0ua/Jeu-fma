# Mots Croisés – Malaises & Aggravation de Maladies

Webapp de mots croisés médicaux avec chronomètre et **classement partagé** entre tous les joueurs.

## Fonctionnalités

- Saisie du nom du joueur
- Chronomètre qui démarre au clic sur **Départ**
- Grille tactile (optimisée mobile)
- Clic sur un numéro → affichage de la définition
- Validation automatique : **BRAVO** + temps
- **Classement partagé en ligne** (tous les appareils voient les mêmes scores)
- Mot de passe pour effacer les scores (organisateur)

---

## 1. Créer le projet Firebase (5 minutes – gratuit)

1. Va sur [https://console.firebase.google.com](https://console.firebase.google.com)
2. Clique sur **Créer un projet** (ou « Add project »)
3. Donne un nom (ex. `mots-croises-malaises`) → continue
4. Désactive Google Analytics si tu veux (optionnel) → **Créer le projet**

### Activer Realtime Database

5. Dans le menu de gauche : **Build → Realtime Database**
6. Clique sur **Créer une base de données**
7. Choisis l’emplacement **europe-west1** (Belgique) → **Suivant**
8. Mode de démarrage : **Mode test** (on changera les règles juste après) → **Activer**

### Règles de sécurité (important)

9. Onglet **Règles** → remplace tout par ceci :

```json
{
  "rules": {
    "scores": {
      ".read": true,
      ".write": true
    }
  }
}
```

10. Clique sur **Publier**

> Ces règles permettent à tout le monde de lire et écrire les scores. C’est suffisant pour un jeu de formation.

### Récupérer la configuration

11. Clique sur l’icône ⚙️ (Paramètres du projet) en haut à gauche
12. Descends jusqu’à **Vos applications** → clique sur l’icône **</>** (Web)
13. Donne un nom (ex. `webapp`) → **Enregistrer l’application**
14. **Copie** l’objet `firebaseConfig` qui s’affiche

---

## 2. Configurer le fichier index.html

Ouvre `index.html` et trouve cette section (vers le début du JavaScript) :

```js
const firebaseConfig = {
  apiKey: "VOTRE_API_KEY",
  authDomain: "VOTRE_PROJECT_ID.firebaseapp.com",
  databaseURL: "https://VOTRE_PROJECT_ID-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "VOTRE_PROJECT_ID",
  storageBucket: "VOTRE_PROJECT_ID.appspot.com",
  messagingSenderId: "VOTRE_SENDER_ID",
  appId: "VOTRE_APP_ID"
};
```

**Remplace** toutes les valeurs par celles que Firebase t’a données.

Tu peux aussi changer le mot de passe organisateur :

```js
const ADMIN_PASSWORD = "admin2024";   // ← change-le !
```

---

## 3. Déployer sur GitHub Pages

1. Crée un nouveau dépôt GitHub (ex. `mots-croises-malaises`)
2. Upload le fichier `index.html` (déjà configuré avec ta clé Firebase)
3. **Settings → Pages**
4. Source : **Deploy from a branch** → branche `main` → dossier `/ (root)`
5. Attends 1-2 minutes

Ton jeu sera disponible à :  
`https://TON-USERNAME.github.io/mots-croises-malaises/`

---

## 4. Utilisation

1. Partage le lien avec les participants
2. Chacun entre son nom et joue
3. Dès qu’un joueur termine, son score apparaît **pour tout le monde** dans le classement
4. Toi (organisateur) peux effacer les scores avec le bouton + mot de passe

---

## Solutions (pour l’organisateur)

| N° | Direction   | Mot              |
|----|-------------|------------------|
| 1  | Vertical    | HYPOGLYCEMIE     |
| 2  | Vertical    | CONVULSIONS      |
| 3  | Vertical    | ANAPHYLACTIQUE   |
| 4  | Horizontal  | AVC              |
| 5  | Vertical    | ADRENALINE       |
| 6  | Horizontal  | PARESIE          |
| 7  | Vertical    | ASTHME           |
| 8  | Horizontal  | PANCREAS         |
| 9  | Horizontal  | ISCHEMIQUE       |
| 10 | Horizontal  | VENTOLINE        |
| 11 | Horizontal  | QUINCKE          |
| 12 | Horizontal  | HYPERTHERMIE     |

---

## Dépannage

- **« Mode local »** apparaît dans le classement → Firebase n’est pas correctement configuré (vérifie `apiKey` et `databaseURL`)
- Les scores ne s’enregistrent pas → regarde les règles de la base de données (elles doivent autoriser `.write`)
- Erreur CORS / réseau → vérifie que `databaseURL` pointe bien vers `europe-west1` ou la région que tu as choisie
