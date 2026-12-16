# AYAM 3.0

Version mobile minimaliste : écran unique, dates à venir, statut de synchronisation et réglages de rappels dans une feuille compacte.

## Déploiement GitHub / Vercel
1. Décompresser l'archive.
2. Importer **le contenu du dossier `ayam-v3` à la racine du dépôt GitHub**. Le dossier `api` doit être au même niveau que `index.html`.
3. Vérifier la présence de `api/calendar.js` dans GitHub.
4. Vercel : Framework Preset `Other`, Root Directory `./`, Build Command vide, Output Directory `.`.
5. Commit/push : Vercel redéploie automatiquement.

## Vérification après déploiement
Ouvrir `/api/calendar?year=2026&month=12`. Une réponse JSON avec `data` indique que la fonction serveur est bien déployée. Un 404 signifie que le dossier `api` n'est pas à la racine du projet Vercel ou que le déploiement n'a pas pris les derniers fichiers.

## Données et limites
- Les prévisions proviennent d'AlAdhan, méthode 3 (Muslim World League), avec coordonnées de référence en France métropolitaine.
- Cache Vercel de 6 heures ; conservation locale des trois mois chargés pour affichage hors connexion.
- Le calendrier reste prévisionnel. Aucune confirmation d'observation lunaire n'est inventée.
- Les rappels sont exportés en fichier ICS pour import dans Calendrier iOS/Google Agenda. Les notifications Push natives lorsque le site est fermé ne sont pas incluses dans cette version.
- L'interface n'utilise aucune police externe ni dépendance front-end.
