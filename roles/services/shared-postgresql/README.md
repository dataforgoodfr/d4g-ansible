# Rôle Shared PostgreSQL

Ce rôle déploie un conteneur PostgreSQL 16 sur Docker Swarm, avec une création de bases et d'utilisateurs idempotente.

Seul `playbooks/swarm-staging.yml` l'utilise aujourd'hui. `playbooks/swarm-production.yml` ne l'appelle pas : les services de production se connectent à la base PostgreSQL gérée chez Scaleway, pas à ce conteneur.

## Fonctionnalités

- PostgreSQL 16 (image basée sur Alpine)
- Création idempotente des bases et des utilisateurs
- Sauvegardes S3 automatiques du répertoire de données de PostgreSQL
- Épinglé sur un nœud précis du cluster swarm
- Health checks configurés
- Exporter PostgreSQL pour les métriques Prometheus
- Utilisateur d'observabilité dédié, avec des droits de supervision

## Variables

### Variables obligatoires

- `databases` : liste des bases à créer (par défaut une liste vide). Chaque entrée doit avoir :
  - `db` : nom de la base
  - `user` : utilisateur de la base
  - `password` : mot de passe de l'utilisateur

- `postgres_root_password` : mot de passe root de PostgreSQL (utilisateur postgres). La valeur par défaut est `changeme` : surcharge-la toujours.

### Variables facultatives

- `deploy_on` : nom d'hôte du nœud où déployer PostgreSQL (par défaut : le premier nœud du groupe `staging_swarm_cluster_nodes`)
- `observability_user` : nom d'utilisateur de l'exporter PostgreSQL (par défaut : `postgres_exporter`)
- `observability_password` : mot de passe de l'utilisateur d'observabilité (par défaut : `changeme_exporter`)

## Exemple d'utilisation

Ajoute au playbook (extrait de `playbooks/swarm-staging.yml`) :

```yaml
- import_role:
    name: roles/services/shared-postgresql
  vars:
    deploy_on: "d4g-staging-01.d4g.fr"
    postgres_root_password: "{{ lookup('env', 'POSTGRES_ROOT_PASSWORD') }}"
    observability_password: "{{ lookup('env', 'POSTGRES_OBSERVABILITY_PASSWORD') }}"
    databases:
      - db: outline
        user: outline
        password: "{{ lookup('env', 'OUTLINE_DB_PASSWORD') }}"
      - db: mattermost
        user: mattermost
        password: "{{ lookup('env', 'MATTERMOST_DB_PASSWORD') }}"
      - db: authentik
        user: authentik
        password: "{{ lookup('env', 'AUTHENTIK_DB_PASSWORD') }}"
  tags:
    - postgresql
    - database
    - service
```

## Tags

- `pull` : récupère l'image Docker de PostgreSQL
- `up` : déploie la stack
- `db-init` : initialise les bases et les utilisateurs
- `backup` : configure les sauvegardes S3

## Fonctionnement

1. Crée le répertoire `/opt/shared-postgresql` sur tous les nœuds
2. Génère le script `init-databases.sql` à partir de la variable `databases`
3. Déploie le conteneur PostgreSQL et postgres-exporter, épinglés sur le nœud `deploy_on`
4. Attend que PostgreSQL soit prêt
5. Exécute le script SQL qui crée :
   - l'utilisateur d'observabilité, avec le rôle `pg_monitor` et un accès en lecture à toutes les bases
   - les bases et les utilisateurs des applications
6. Configure les sauvegardes S3 du répertoire de données

## Création idempotente des bases

Le rôle exécute le script de création des bases **à chaque lancement** du playbook, pas seulement à la première initialisation. Le script SQL utilise :

- des blocs `DO $$ ... IF NOT EXISTS` pour ne créer les utilisateurs que s'ils n'existent pas
- des commandes `CREATE DATABASE` conditionnelles
- Tu peux donc ajouter de nouvelles bases à la liste `databases` et relancer le playbook pour les créer, sans toucher aux bases existantes

## Accéder à la base

Les services se connectent à PostgreSQL avec :

- **Hôte** : `postgres_app` (nom du service Docker : la stack se nomme `postgres`)
- **Port** : `5432` (port PostgreSQL par défaut)
- **Base** : celle de ta liste `databases`
- **Utilisateur / mot de passe** : ceux de ta liste `databases`

Exemple de chaîne de connexion :
```
postgresql://outline:password@postgres_app:5432/outline
```

## Observabilité

L'exporter PostgreSQL est déployé et configuré automatiquement :

- **Nom du service** : `postgres_exporter`
- **Point d'accès des métriques** : `http://postgres_exporter:9187/metrics`
- **Labels Prometheus** : configurés pour la découverte automatique
  - `prometheus.io/scrape=true`
  - `prometheus.io/port=9187`
  - `prometheus.io/path=/metrics`

### Droits de l'utilisateur d'observabilité

L'`observability_user` est créé avec les droits suivants :

- Membre du rôle `pg_monitor` (accès en lecture seule aux vues de supervision)
- Droit `CONNECT` sur la base `postgres` et sur chaque base de la liste `databases`
- Droit `SELECT` sur toutes les tables du schéma `public` de chacune de ces bases
- Droits par défaut pour obtenir automatiquement `SELECT` sur les futures tables

L'exporter peut ainsi collecter des métriques complètes sur toutes ces bases sans avoir de droit d'écriture.
