# Pixio

Pixio est une appli web (PWA) pour **redimensionner, compresser et convertir vos photos**. Elle fonctionne hors ligne et 100 % dans le navigateur : aucune photo n'est envoyée sur un serveur.

## Modes d'ajustement

Quand les nouvelles dimensions n'ont pas les mêmes proportions que la photo (cadenas déverrouillé), choisissez :

- **Étirer** : l'image est déformée aux dimensions demandées.
- **Flou** : l'image entière reste visible, le vide est rempli par la même image agrandie et floutée.
- **Couleur** : le vide est rempli d'une couleur unie (sélecteur, pipette ou couleur dominante de chaque image).
- **Recadrer** : l'image remplit tout le cadre (zoom). Faites glisser l'aperçu « Après » pour déplacer le cadrage.

L'aperçu est en direct et le mode s'applique aussi au traitement par lot.

## Installer l'appli avec Chrome

1. Ouvrez l'adresse de l'appli dans Chrome : https://mycslelaphein.github.io/Pixio/
2. **Android** : appuyez sur le bouton **Installer** de l'appli, ou sur le menu ⋮ puis « Installer l'application » (ou « Ajouter à l'écran d'accueil »).
3. **Ordinateur** : cliquez sur l'icône d'installation à droite de la barre d'adresse de Chrome.

Une fois installée, Pixio s'ouvre comme une appli classique et marche sans connexion.

## Publier avec GitHub Pages

1. Dans le dépôt, allez dans **Settings > Pages**.
2. Sous « Build and deployment », choisissez **Deploy from a branch**.
3. Sélectionnez la branche **main** et le dossier **/ (root)**, puis **Save**.
4. Après environ une minute, l'appli est disponible à l'adresse `https://<votre-pseudo>.github.io/<nom-du-dépôt>/`.

Tous les chemins (manifest, service worker, icônes) sont relatifs, l'appli fonctionne donc dans un sous-dossier comme `/Pixio/`.

## Contenu

- `index.html` : l'appli
- `manifest.json` : informations d'installation
- `sw.js` : service worker (mode hors ligne)
- `icons/` : icônes de l'appli
