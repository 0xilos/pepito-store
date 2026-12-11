# Pépito Store

Le mini Play Store des applis Pépito : https://0xilos.github.io/pepito-store/

Le store se remplit tout seul. Il affiche chaque dépôt GitHub de `0xilos` dont le nom commence par `pepito-` (sauf `pepito-website` et `pepito-store`), avec sa dernière **Release** qui contient un `.apk`.

## Ajouter une nouvelle appli

1. Crée un dépôt `pepito-nom` (public).
2. Ajoute un fichier `store.json` à la racine :

```json
{
  "nom": "Pépito Nom",
  "accroche": "Une phrase courte",
  "categorie": "Sport",
  "couleur": "#e3262b",
  "icone": "chemin/vers/icone.png",
  "apk": "PepitoNom.apk",
  "description": "Deux ou trois phrases.",
  "fonctions": ["Ce qu'elle fait", "..."]
}
```

3. Publie une Release avec l'APK (idéalement via GitHub Actions). L'appli apparaît dans le store.

## Mises à jour chez les amis

Ils installent Obtainium une fois, puis « Mises à jour auto » sur chaque fiche. Obtainium surveille les Releases GitHub et propose chaque nouvelle version.
Règle d'or : **toujours signer avec la même clé** et **augmenter le versionCode** à chaque version, sinon Android refuse la mise à jour.

## Mise en ligne

Settings → Pages → Source : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
