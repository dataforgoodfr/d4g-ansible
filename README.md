# d4g-ansible

Ce dépôt contient toute la configuration Ansible de l'infrastructure d4g.

Le dépôt est organisé ainsi :
 - `playbooks/` contient les playbooks à appliquer aux hôtes. Chaque playbook combine des rôles pour décrire un environnement (p. ex. `swarm-staging.yml` associe les rôles `docker`, `acme.sh` et `traefik` à ceux des services du staging). Il y en a deux : `swarm-production.yml` et `swarm-staging.yml`.
 - `roles/services` contient les rôles Ansible des services. Ils configurent les éléments propres à un service (p. ex. la configuration docker-compose).
 - `roles/utilities` contient des rôles Ansible utilitaires autonomes, qu'on compose dans les playbooks (p. ex. le rôle `docker` installe Docker).

Plusieurs services ont quitté le Swarm pour k8s. Ce dépôt ne décrit que ce que les playbooks déploient encore : un rôle absent de `playbooks/swarm-production.yml` n'est plus déployé en production.

## Installer le dépôt

Comme tous nos dépôts d4g, d4g-ansible fournit un utilitaire `bin/setup` qui installe la plupart des dépendances dont tu as besoin sur ta machine.
La seule dépendance obligatoire est nodejs, que chacun installe et configure comme il veut. La CLI de Bitwarden a besoin de nodejs.

Pour installer les dépendances et préparer le dépôt, lance :
```bash
bin/setup
```

Tu peux maintenant lancer les playbooks.

## Lancer un playbook

**NE LANCE PAS LES PLAYBOOKS DIRECTEMENT AVEC `ansible-playbook` : CELA SUPPRIMERAIT TOUS LES SECRETS PARTAGÉS ET CASSERAIT TON DÉPLOIEMENT.**
**UTILISE `bin/d4g-ansible`, COMME EXPLIQUÉ CI-DESSOUS.**

Lance un playbook avec cette commande :
```
bin/d4g-ansible playbook playbooks/swarm-production.yml --diff --verbose
```

Tu peux n'appliquer que certaines étapes, repérées par leur tag, avec l'option `--tags` :
```bash
bin/d4g-ansible playbook playbooks/swarm-production.yml --diff --verbose --tags=acme
```
Tu peux aussi limiter l'application à un hôte de l'inventaire avec l'option `--limit` :
```bash
bin/d4g-ansible playbook playbooks/swarm-production.yml --diff --verbose --limit=metal-1.dataforgood.fr
```
