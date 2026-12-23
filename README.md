# OriginEbene

Site e-commerce de produits d'Afrique : alimentation, mode, beauté et artisanat.
Le site affiche pour l'instant une page d'attente.
## Liens du projet
- [Tableau Trello](https://trello.com/b/3nJBloqh/originebene-suivi-agile)
- [Maquette Figma](https://www.figma.com/design/LjS4qR6Xm0ZEhxISYJMNIt)

## Technologies
- HTML et CSS
- Docker Compose
- nginx (serveur web)
- PostgreSQL 16 (base de données)

## Lancer le projet
Prérequis : Git et Docker Desktop.

```bash
git clone https://github.com/soukeyendoye1/OriginEbene-app.git
cd OriginEbene-app
cp .env.example .env
```

Remplacer le mot de passe dans `.env`, puis :

```bash
docker compose up -d
```

Le site est disponible sur http://localhost:8080.
Pour l'arrêter : `docker compose down`.

## Choix UX
- **Couleurs** : fond crème `#fbf6ee` pour une ambiance chaleureuse, bleu `#243b6b` pour le menu, terracotta `#a8432a` pour les éléments importants.
- **Typographie** : Playfair Display pour les titres, Inter pour la lisibilité des textes.
- **Navigation** : quatre catégories prévues dans le menu (Alimentation, Mode, Beauté, Artisanat).

## Organisation des branches
- `main` : version stable
- `dev` : intégration
- `feat/...` : une branche par fonctionnalité
