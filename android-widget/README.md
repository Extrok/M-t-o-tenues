# Widgets Android pour Météo & Tenue

Cette extension ajoute quatre widgets indépendants à l’écran d’accueil. Leur design reprend la maquette fournie : cartes arrondies, dégradés bleus et gris, bordure claire et texte blanc.

- **Prévisions** : météo actuelle, six prochaines heures et températures minimales et maximales des cinq prochains jours.
- **Horaires** : météo actuelle et prévisions heure par heure.
- **Soleil** : heures du lever et du coucher du soleil.
- **Conditions** : température actuelle, maxima et minima, précipitations et vent.

Chaque widget peut afficher une ville différente. Les données viennent d’Open-Meteo et se rafraîchissent environ toutes les 30 minutes. Le bouton d’actualisation lance une mise à jour immédiate.

## Installer les widgets

1. Dans le dépôt GitHub, ouvre **Actions**, puis **Build Android home screen widgets**.
2. Ouvre la dernière exécution réussie et télécharge l’artefact **meteo-tenue-widget-android-debug**.
3. Retire les anciens widgets de l’écran d’accueil et désinstalle l’ancienne application avant d’installer cette nouvelle compilation. Les villes enregistrées dans les anciens widgets seront à saisir de nouveau.
4. Décompresse l’artefact téléchargé et installe app-debug.apk. Si Android le demande, autorise l’installation depuis cette source.
5. Sur l’écran d’accueil, fais un appui long, ouvre **Widgets**, puis choisis **Météo & Tenue**.
6. Ajoute les quatre modèles voulus, saisis une ville pour chacun et valide.

Android 8 ou une version plus récente et une connexion Internet sont nécessaires. Le site web n’est pas modifié par cette extension Android.
