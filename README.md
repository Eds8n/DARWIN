# DARWIN · Neuroévolution d’un humanoïde

Est-ce qu’un humanoïde peut apprendre à se déplacer si on lui donne simplement un corps, un réseau neuronal et une façon de mesurer ses progrès ? J’ai créé DARWIN pour explorer cette question dans le cadre de mon cours **Technologies émergentes des applications (420-5G4)** en Techniques de l’informatique au Collège Montmorency.

Le projet est écrit en **Python**. **NumPy** sert aux calculs du réseau et à la manipulation des génomes. **Gymnasium** relie le programme à l’environnement `Humanoid-v5`, et **MuJoCo** simule le corps et ses contacts avec le sol.

![Humanoïde de DARWIN en mouvement dans le simulateur MuJoCo](images/darwin-demo.gif)

[Voir la vidéo complète](https://raw.githubusercontent.com/Eds8n/420-5G4-projet-A26/8d6d76c1058ca0f32655bfc10068e0e144adddca/content/Projet/remises/darwin/images/humanoide.webm)

## Comment ça fonctionne

1. Le réseau lit les observations du robot et produit des commandes pour ses articulations.
2. Le simulateur applique ces commandes et renvoie un nouvel état. La boucle se répète pendant l’essai.
3. À la fin de l’essai, une fonction fitness attribue un score au génome. Un génome rassemble les poids et les biais du réseau.
4. L’algorithme génétique sélectionne des parents, croise ou mute leurs génomes et évalue une nouvelle population. Les meilleurs génomes sont sauvegardés pour pouvoir revoir leurs mouvements.

## Ce que j’ai observé

Certaines expériences ont permis au robot de rester debout plus longtemps et de faire quelques pas en simulation. La marche stable et autonome reste à démontrer.

Un résultat qui m’a marqué vient du bonus du laboratoire. Quand j’ai donné plus de poids à la distance dans la fitness, le meilleur score a augmenté alors que le déplacement et la durée sont restés identiques dans les deux essais courts. Depuis, je compare aussi les mesures physiques et les replays pour comprendre ce qui a changé dans le comportement.

## Essayer le projet sous Linux

Depuis la racine du dépôt, créez et activez un environnement Python.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy "gymnasium[mujoco]"
```

Ces commandes lancent le chapitre bonus avec le corrigé et le génome fournis, dans un dossier temporaire.

```bash
essai_darwin=$(mktemp -d)
cp -r laboratoire/exercice_03/. "$essai_darwin/"
cp reference_enseignant/exercice_03/training.py "$essai_darwin/training.py"
cd "$essai_darwin"
python test_exercice.py
python training.py --generations 5 --population 10 --genome genomes/depart.npy --output essai1
```

Vous trouverez les résultats dans `essai1/scores.csv`. Avec un affichage graphique, lancez `python replay.py 5 --output essai1` pour voir le meilleur génome de la dernière génération.

## Voir le site Hugo

Le thème et le Dockerfile font partie du dépôt du cours. Pour retrouver la présentation complète des notes et des ateliers, clonez la branche de remise et lancez Hugo avec Docker.

```bash
git clone --branch darwin-remise --recurse-submodules https://github.com/Eds8n/420-5G4-projet-A26.git DARWIN-Hugo
cd DARWIN-Hugo
docker build -t hugo_relearn .
docker run --rm -it -p 8080:8080 -v "$PWD:/src" -w /src hugo_relearn hugo server --bind 0.0.0.0 --port 8080
```

[Ouvrir DARWIN dans le site local](http://localhost:8080/420-5G4/projet/remises/darwin/).

## Explorer le dépôt

| Ressource | Contenu |
|---|---|
| [Notes de cours](notes-de-cours.md) | Les algorithmes génétiques, le réseau neuronal et la simulation. |
| [Veille technologique](veille-technologique.md) | Les références consultées et la comparaison avec d’autres projets. |
| [Atelier](atelier/_index.md) | Deux exercices guidés et un bonus sur la fitness et l’entraînement. |
| [Laboratoire](laboratoire/) | Les scripts étudiants, les tests et les génomes de départ. |
| [Corrigés](reference_enseignant/) | Les trois fichiers de référence du laboratoire. |
| [Simulation](simulation/) | Les versions expérimentales de DARWIN. |
