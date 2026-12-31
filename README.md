# Ambreval

Un jeu d'action et d'exploration, à jouer seul ou à plusieurs. Version d'essai pour Windows et Linux, 64 bits.

## Installer

1. Télécharge le zip de ton système dans la [dernière version](../../releases/latest) : **Ambreval-Windows.zip** ou **Ambreval-Linux.zip**.
2. Extrais tout, dans un dossier à toi (pas dans « Program Files »).
3. Windows : lance `Ambreval.exe`. Si un avertissement s'affiche (le jeu n'est pas signé) : « Informations complémentaires », puis « Exécuter quand même ».
   Linux : `chmod +x Ambreval.x86_64`, puis lance-le.

## Mettre à jour

Au lancement, le jeu demande à GitHub s'il existe une version plus récente. Si oui, une pastille rouge apparaît sur « Mise à jour » : un clic télécharge la nouvelle version, l'installe et relance le jeu. Les parties sont conservées.

## Si le jeu rame

Dans le menu de lancement, ouvre « Options » et baisse « Qualité de l'image » : Élevé, Moyen ou Bas. Au premier lancement, le jeu choisit tout seul selon la carte graphique. La limite d'images par seconde se règle au même endroit.

Sur un portable Linux avec deux cartes graphiques, lance le jeu avec `DRI_PRIME=1 ./Ambreval.x86_64` s'il n'utilise pas la bonne.

## Jouer à plusieurs

1. Installe [Tailscale](https://tailscale.com), connecte-toi, puis ouvre le lien de partage reçu de l'hôte.
2. Dans le menu du jeu, choisis « Jouer à plusieurs », puis « rejoindre », et tape l'adresse donnée par l'hôte (elle commence par `100.`).

Tout le monde doit avoir la même version du jeu.
