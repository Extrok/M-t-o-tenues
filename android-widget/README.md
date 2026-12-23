# Widgets Android pour Météo & Tenue

Les quatre widgets reprennent les quatre cartes de la maquette : panneaux arrondis, dégradés bleus et gris, bordures claires et texte blanc. Chaque modèle a son icône et son aperçu dans le sélecteur Android.

- **Prévisions** : météo actuelle, six heures et cinq jours avec plages de températures.
- **Horaires** : météo actuelle et six prochaines heures.
- **Soleil** : coucher, lever et trajectoire du soleil.
- **Conditions** : température, maximum et minimum, précipitations et vent.

Chaque widget peut afficher une ville différente. Les données viennent d’Open-Meteo et se rafraîchissent environ toutes les 30 minutes. Le bouton ↻ déclenche une actualisation immédiate.

## Installer ou mettre à jour

1. Ouvre le [workflow Android](https://github.com/Extrok/M-t-o-tenues/actions/workflows/android-home-widgets.yml) et télécharge l’artefact de la dernière compilation réussie.
2. Décompresse l’artefact et installe app-debug.apk. Android peut demander d’autoriser l’installation depuis cette source.
3. Si l’écran d’accueil affiche encore « Can’t load widget », retire cet ancien emplacement, puis fais un appui long sur l’écran et ouvre **Widgets**.
4. Choisis chacun des quatre modèles, ajoute-le et règle sa ville.
5. Si Android refuse la mise à jour de l’application, désinstalle l’ancienne version puis installe le nouvel APK. La désinstallation retire les widgets existants; il faudra les ajouter à nouveau.

Le fournisseur principal conserve l’identifiant utilisé par la première version afin qu’Android puisse retrouver les anciens widgets lors d’une mise à jour compatible. Android 8 ou plus récent et une connexion Internet sont nécessaires. Le site web n’est pas modifié.
