# MySetlist

Application web installable (PWA) pour gérer une bibliothèque de morceaux et préparer des setlists.

## Mise en ligne
1. Dans GitHub, ouvrir **Settings → Pages**.
2. Dans **Build and deployment**, choisir **Deploy from a branch**.
3. Choisir la branche **main**, dossier **/(root)**, puis **Save**.
4. Attendre la publication. L'adresse sera https://leon-2048.github.io/mysetlist/.

## Installation sur iPhone
Ouvrir l'adresse dans Safari → bouton Partager → Ajouter à l'écran d'accueil.

## Données
Les morceaux, paroles, notes, documents et setlists sont enregistrés dans IndexedDB sur l'appareil. Le service worker met en cache l'application pour une ouverture hors ligne après le premier chargement.

**Important :** les données ne sont pas synchronisées ni sauvegardées dans GitHub. Effacer les données du site ou changer de navigateur/appareil peut les faire perdre. Prévoir une fonction d'export/sauvegarde avant d'y stocker un répertoire important.
