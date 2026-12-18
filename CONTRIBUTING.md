# Contribuer à Vervet Labs

Merci de votre intérêt ! Ce guide s'applique à tous les dépôts de l'organisation.

## Avant de commencer

- Cherchez une [issue existante](https://github.com/issues?q=org%3AVervet-Labs) ; sinon ouvrez-en une pour discuter du changement avant d'écrire du code.
- Les issues marquées `good first issue` sont un bon point d'entrée.

## Flux de travail

1. Forkez le dépôt (ou créez une branche si vous êtes membre).
2. Nommez la branche `<type>/<numéro-issue>-<description-courte>`, par exemple `feat/42-terraform-parser`.
   Types : `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `perf`, `build`.
3. Écrivez des commits au format [Conventional Commits](https://www.conventionalcommits.org/fr/) :
   `feat(parser): support des modules Terraform`.
4. Ouvrez une pull request vers `main`. Le **titre de la PR** doit lui aussi suivre Conventional Commits : il devient le message du commit après le squash merge.
5. La CI doit être verte et une revue approuvée est nécessaire avant le merge.

## Règles de `main`

- Aucun push direct : tout passe par une PR.
- Merge en **squash** uniquement, historique linéaire.
- Les versions et le changelog sont générés automatiquement à partir des titres de PR.

## Signaler une vulnérabilité

N'ouvrez **pas** d'issue publique : suivez [SECURITY.md](SECURITY.md).

## Code de conduite

En participant, vous acceptez notre [code de conduite](CODE_OF_CONDUCT.md).
