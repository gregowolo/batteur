# Batteur d'accompagnement

![Icône de batterie](batterie.png)

Boîte à rythmes dans le navigateur pour jouer par-dessus une batterie : 19 styles, tempo de 40 à 260 BPM, couplet et refrain, breaks, montée en tempo progressive, motifs modifiables et mixage.

## Utilisation

Ouvrir `index.html` dans un navigateur récent. Il n'y a rien à installer : tout tient dans ce fichier et les sons sont synthétisés avec la Web Audio API. Seule la police vient de Google Fonts ; hors ligne, une police du système la remplace.

| Touche | Action |
| --- | --- |
| Espace | Lire ou arrêter |
| ↑ / ↓ | Tempo +1 / −1 |
| T | Taper le tempo |
| F | Break |

## Ajouter un style

Les styles sont dans le tableau `STY` de `index.html`. Chaque motif contient un caractère par pas : `X` accentuée, `x` normale, `g` légère, `.` silence. `|` sépare deux mesures différentes.
