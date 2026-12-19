# StateSign – contrôle à distance

L'app StateSign lit le fichier `statesign.json` de ce dépôt à chaque ouverture et toutes les 5 minutes.
Les explications de chaque réglage sont dans le fichier lui-même (lignes `_aide`).

## Modifier un réglage
1. Ouvre `statesign.json`, puis clique sur le crayon (en haut à droite du fichier).
2. Change la valeur (`true` / `false`, un nombre, ou un texte entre guillemets).
3. Clique sur **Commit changes**. L'effet arrive en 5 minutes maximum.

## Codes affichés dans l'app
| Code | Signification |
|------|---------------|
| SS-OFF-01 | Bloqué à distance (`bloquer_tout`) |
| SS-MAJ-01 | Version trop vieille (`build_minimum`) |
| SS-E.. | Accès bloqué par sécurité : la personne doit contacter le support sur Discord |

## Sans Internet
L'app garde la dernière réponse reçue. Si elle n'a jamais rien reçu, elle fonctionne normalement.

Ne rends jamais ce dépôt privé : l'app ne pourrait plus lire le fichier.
