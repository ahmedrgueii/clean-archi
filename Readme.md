# Clean Architecture Symfony 6 & ApiPlatform

Ce projet propose une base Symfony 6 utilisant ApiPlatform pour exposer des APIs tout en respectant les principes de l'architecture hexagonale. Il combine DDD (Domain-Driven Design) et le pattern CQRS afin de séparer clairement la logique métier des détails techniques.

## Installation

```bash
make init
```

Cette commande installe les dépendances PHP et JavaScript, génère les clés JWT pour l'exposition sécurisée des APIs, applique les migrations de base et lance les conteneurs nécessaires.

## Architecture hexagonale

L'architecture hexagonale (ou ports & adapters) vise à isoler le domaine du projet des préoccupations techniques.

- **Domain** : logique métier pure, invariants, règles et agrégats. Aucune dépendance vers l'infrastructure.
- **Application** : oriente les cas d'usage (commandes/queries) et orchestre les services du domaine.
- **Infrastructure** : implémentations techniques (ORM, bus de messages, ApiPlatform, persistance, HTTP, etc.).
- **Ports** : interfaces définies côté domaine ou application pour décrire les besoins (ex. repository, services tiers).
- **Adapters** : implémentations concrètes pour relier un port à une technologie précise.

Cette séparation facilite les tests (mocks des ports), la maintenabilité et la possibilité de remplacer un adapter sans toucher au cœur métier.

## Domain-Driven Design (DDD)

Le projet suit les principes DDD pour modéliser le domaine de façon explicite.

- **Ubiquitous Language** : vocabulaire métier partagé dans le code, les tests et la documentation.
- **Aggregates** : regroupent entités et value objects autour d'invariants métier. Un agrégat expose un root qui est le seul point d'entrée pour les modifications.
- **Repositories** : ports qui abstraient la persistance pour manipuler les agrégats.
- **Domain Services** : capturent les règles métier qui ne trouvent pas naturellement leur place dans un agrégat.
- **Domain Events** : événements émis par le domaine pour rendre explicites les changements significatifs.

## Command Query Responsibility Segregation (CQRS)

CQRS sépare les chemins de lecture et d'écriture pour optimiser la cohérence du domaine et la performance.

- **Commandes** : représentent une intention de modification. Elles sont traitées par des handlers applicatifs qui appliquent la logique métier puis persistent l'état via les ports.
- **Queries** : dédiées aux lectures et peuvent disposer d'un modèle de données différent et optimisé.
- **Bus** : les commandes et queries sont dispatchées via un bus (Messenger Symfony) permettant logging, middleware, ou traitement asynchrone.

## Organisation du code

- `src/Domain` : agrégats, value objects, services de domaine et événements.
- `src/Application` : cas d'usage, commandes, queries et leurs handlers.
- `src/Infrastructure` : adapters techniques (ORM Doctrine, configuration ApiPlatform, contrôleurs, etc.).
- `config/` : configuration Symfony et ApiPlatform.
- `templates/` et `assets/` : ressources front si nécessaire.

## Bonnes pratiques

- Faire évoluer le langage omniprésent avec le métier et l'utiliser pour nommer classes, méthodes et tests.
- Limiter les dépendances du domaine : il ne doit importer que des types internes ou des primitives.
- Tester le domaine en priorité via des tests unitaires et les cas d'usage via des tests d'application.
- Utiliser des événements de domaine pour maintenir la cohérence et intégrer facilement d'autres bounded contexts.

## Aller plus loin

- Ajouter des read models dédiés pour les queries à forte volumétrie ou à latence critique.
- Introduire des middlewares Messenger (retries, audit logs, métriques) pour enrichir le bus de commandes/queries.
- Expérimenter avec des adapters alternatifs (ex. stockage event-sourcing, API REST/GraphQL distincts) sans modifier le domaine.

![Clean Architecture](./.docs/clean-archi.png)
