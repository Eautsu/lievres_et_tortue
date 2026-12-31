# Le Lièvre et la Tortue

Un jeu de course pour s'entrainer à **se déplacer sur la frise numérique jusqu'à 50** . Le dé change selon la ceinture de calcul mental travaillée. Niveau CE1.

**[Jouer en ligne](https://eautsu.github.io/lievres_et_tortue/)** · [Version papier](papier/) · [Version hors ligne](hors_ligne/)

![Capture du jeu](capture.png)

Dans le menu du jeu, deux boutons ouvrent la **règle du jeu** et la **fiche pédagogique** (objectif, démarche, progression, conduite de la séance, aides). La fiche existe aussi [en PDF](papier/fiche_pedagogique.pdf).

## Le jeu

- **En équipe (1 à 6 joueurs)** : chaque joueur a son lièvre. Il lance le dé et touche sa nouvelle case. Si un seul lièvre arrive à 50 avant la Tortue, toute l'équipe gagne.
- **En duel (2 joueurs)** : un joueur est le Lièvre, l'autre est la Tortue. La Tortue a son propre dé : elle va toujours vers l'arrivée.
- **Les réveils** : un nombre négatif endort le lièvre, qui recule. Un réveil l'en empêche. Il y en a trois pour toute l'équipe.

## Un dé par ceinture

| Ceinture (Kata-Calcul) | Faces du dé | Ce que l'élève travaille |
|---|---|---|
| Blanche | −10, −10, −1, +1, +10, +10 | avancer et reculer de 1 et de 10 |
| Jaune | −10, −2, −1, +1, +2, +10 | la même chose, et de 2 |
| Verte, puis Bleue | +3, +4, +5, +6, +7, Zzz | passer la dizaine en avançant |
| Verte foncée | −3, −4, −5, −6, −7, Zzz | passer la dizaine en reculant (course de 50 à 1) |
| Marron foncée | −9, −9, −1, +1, +9, +9 | ajouter 9, c'est ajouter 10 puis enlever 1 |

Sur Zzz, le lièvre passe son tour. La vitesse de la Tortue est réglée pour chaque dé.

## Les réglages

| Réglage | Choix |
|---|---|
| Plateau | **Lignes de 10** : avancer de 10, c'est descendre d'une ligne. **Chemin** : cet appui disparait. |
| Difficulté | **Découverte** : les erreurs ne comptent pas. **Normal** : toutes les 3 erreurs, la Tortue avance d'une case de plus. **Expert** : à chaque erreur. |

Les erreurs de toute l'équipe s'additionnent, et la Tortue n'avance qu'à la fin du tour : aucun élève n'est désigné.

## L'aide en cas d'erreur

Une frise de 1 à 50 est affichée sous le plateau.

1. Première erreur : une flèche montre la case de départ et le sens.
2. Deuxième erreur : des sauts de 1 en 1 apparaissent, à compter.
3. Troisième erreur : la case d'arrivée s'allume.

Après une réponse juste, le bond entier se dessine sur la frise.

## Durée

Moyennes simulées à 3 joueurs, sans erreur de calcul ; la durée est une estimation.

| Dé | Calculs par joueur | Durée |
|---|---|---|
| Blanche | 9 | environ 6 min |
| Jaune | 18 | environ 12 min |
| Verte, Bleue, Verte foncée | 9 | environ 5 min |
| Marron foncée | 12 | environ 8 min |

Conseil : des groupes de 2 ou 3 élèves.

## Données

Aucun compte, aucun nom d'élève, aucune donnée d'élève. Les réglages du menu sont gardés dans le navigateur. La version en ligne compte les visites avec GoatCounter ; la version hors ligne ne compte rien et fonctionne sans internet.

## Contenu du dépôt

- `index.html` : le jeu en ligne, en un seul fichier
- `hors_ligne/` : le jeu à télécharger, à ouvrir sans internet
- `papier/` : le matériel à imprimer

## Licence

© Eautsu. [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr) : vous pouvez utiliser, modifier et partager ce jeu, sans usage commercial, en citant l'autrice et en gardant la même licence. Détails dans [LICENSE-NOTICE.md](LICENSE-NOTICE.md).
