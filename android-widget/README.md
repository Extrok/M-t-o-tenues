# Widget Android pour Météo & Tenue

Ce projet ajoute un composant Android séparé au site existant. Il propose trois tailles de widget inspirées de l’image fournie : température et état du ciel, aperçu des prochaines heures, puis prévisions sur sept jours avec plages de températures.

Chaque widget se configure avec une ville. Les prévisions viennent directement d’Open-Meteo, comme sur le site, et se rafraîchissent automatiquement environ toutes les 30 minutes. La flèche circulaire permet une actualisation immédiate.

## Installer le widget

1. Dans GitHub, ouvre l’onglet **Actions** du dépôt et sélectionne **Build Android home screen widgets**.
2. Ouvre la dernière exécution réussie et télécharge l’artefact `meteo-tenue-widget-android-debug`.
3. Installe `app-debug.apk` sur ton téléphone Android. Android peut demander d’autoriser l’installation depuis cette source.
4. Sur l’écran d’accueil, fais un appui long, ouvre **Widgets**, puis choisis **Météo & Tenue**.
5. Choisis une taille et entre la ville à afficher.

Le workflow de compilation démarre automatiquement après un changement de ce dossier. Il peut aussi être lancé manuellement depuis **Actions**.

Le widget nécessite Android 8 ou plus récent et une connexion Internet pour récupérer les prévisions. Ce composant Android ne modifie pas le site web.
