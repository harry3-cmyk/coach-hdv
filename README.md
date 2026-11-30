# Tenir

Une appli web (en français) pour préparer une grosse sélection physique sur 8 à 12 mois : endurance, marche lestée, force au poids du corps lesté, prévention des blessures, cartographie et orientation, nutrition.

**Ouvrir l'appli : https://harry3-cmyk.github.io/coach-hdv/**

## Ce qu'elle fait

- **Ma semaine** : le point de la semaine (dimanche soir ou lundi matin). Bilan rapide de la semaine passée, puis chaque jour : libre, garde avec ou sans entraînement, indisponible, créneau (matin par défaut) et temps disponible. Le programme se réorganise et s'allège si besoin.
- **Aujourd'hui** : la séance du jour (la semaine se réorganise autour des gardes de 24 h) avec son échauffement express, un check-in du matin (sommeil, énergie, courbatures, stress, douleur, FC de repos) qui donne un feu vert, orange ou rouge, et un journal (durée, km, RPE). Le ratio de charge aigu/chronique est calculé à partir du journal.
- **Programme** : 5 phases (Fondations, Base, Construction, Spécifique, Affûtage), un cycle 3+1, des tests au départ et à la fin de chaque phase. Le volume de course monte de 10 % par semaine au maximum. Pour la marche lestée, la distance ou la charge augmente, jamais les deux la même semaine.
- **Force** : séances A et B construites pour le matériel disponible (barre de traction, dips, banc 30/60/90°, 2 gilets de 10 kg, 2 haltères de 12,5 kg, élastiques de 30 et 45 kg), et une bibliothèque de 21 exercices avec consignes, échelle de progression et dosage par phase.
- **Course & marche** : zones, types de séances, technique de marche lestée, chaussures.
- **Prévention** : 8 règles de charge, routine préhab de 12 min, soin des pieds, signes qui doivent faire consulter.
- **Orientation** : un entraînement par quiz générés à l'infini (relief, pente, azimut à l'œil, coordonnées, calculs), 30 exercices terrain classés par contexte (carte, ville, montagne, nuit, fatigue, binôme), 12 modules de cours et des calculateurs.
- **Nutrition** : calories et macros estimées à partir de la masse maigre, méthode de la main, ravitaillement à l'effort.
- **Suivi** : courbe de poids (moyenne sur 14 jours), tests, charge par semaine, sauvegarde et restauration.
- **Profil** : toutes les données qui recalculent le programme, et les questions à régler.

## L'installer sur ton téléphone

1. Ouvre **https://harry3-cmyk.github.io/coach-hdv/** sur ton téléphone.
2. **iPhone (Safari)** : bouton Partager, puis « Sur l'écran d'accueil ».
   **Android (Chrome)** : bouton « Installer Tenir » dans l'appli, ou menu ⋮ puis « Installer l'application ».
3. Tenir s'ouvre alors en plein écran depuis son icône et marche hors ligne (service worker).

## Tes données

Tout est enregistré dans ton navigateur (localStorage) : rien n'est envoyé ailleurs. Utilise **Suivi › Sauvegarde** pour copier tes données et les restaurer sur un autre appareil.

## Modifier

Tout tient dans `index.html` : HTML, CSS et JavaScript, sans étape de build. Les exercices (`EX`), les phases (`PHASES`), les modules d'orientation (`NAV`) et le moteur du programme (`buildPlan`, `sessionFor`) sont en haut du script.

---

Ne remplace pas un avis médical : une visite chez un médecin du sport avant de commencer est conseillée.
