# Règles du projet OriginEbene

Site e-commerce de produits d'Afrique, en HTML et CSS, servi par nginx avec Docker Compose.

## HTML et accessibilité (RGAA AA)
- Utiliser du HTML5 sémantique et un seul `h1` par page.
- Contraste d'au moins 4,5:1 pour le texte courant.
- Un texte alternatif pour chaque image utile, une étiquette `label` pour chaque champ.
- Navigation au clavier avec un focus visible.

## Git
- `main` : version stable. `dev` : intégration. `feat/...` : une branche par fonctionnalité.
- Conventional Commits : `feat:`, `fix:`, `docs:`, `chore:`.

## Sécurité
- Ne jamais versionner `.env` ni écrire un mot de passe dans le code.
