# Nextcloud


Le déploiement s'inspire de [nextcloud/all-in-one](https://github.com/nextcloud/all-in-one/tree/main/manual-install).


## Configuration D4G

Étapes pour reproduire la configuration D4G (cluster Docker Swarm avec reverse proxy Traefik, PostgreSQL et S3 chez Scaleway) :

1. Récupérer la configuration « manual install » all-in-one la plus récente (docker compose et .env) sur [GitHub](https://github.com/nextcloud/all-in-one/blob/main/manual-install/latest.yml)
2. Utiliser des volumes de chemins d'hôte (répertoires créés par Ansible) pour les conteneurs, à la place des volumes nommés de compose
3. Retirer le service de base de données et régler les variables d'environnement `POSTGRES_*` pour qu'elles correspondent à notre configuration Scaleway
4. Configurer S3 avec les variables d'environnement `OBJECTSTORE_S3_*`
5. Configurer le service de mail, à usage interne, avec les variables d'environnement `SMTP_*` qui pointent vers le mail stalwart.
6. Le réseau est : traefik (conteneur) -> nextcloud apache (conteneur) -> nextcloud (conteneur) -> applications nextcloud (conteneur(s)).<br/>Cela signifie : retirer les port bindings de docker compose, parce que traefik se charge de proxyfier vers le conteneur apache, et ajouter le réseau `d4g-internal`. Voir la documentation de Nextcloud sur le reverse proxy [ici](https://github.com/nextcloud/all-in-one/blob/main/reverse-proxy.md) et [là](https://docs.nextcloud.com/server/32/admin_manual/configuration_server/reverse_proxy_configuration.html)


## Documentation

* Documentation de référence : https://docs.nextcloud.com/server/32/admin_manual/contents.html
* Les images Docker sont maintenues avec des scripts entrypoint/start.sh qui acceptent des variables d'environnement pour la configuration dynamique ; voir le code source des images : https://github.com/nextcloud/all-in-one/tree/main/Containers  


## TODO

- [x] Créer l'infra Scaleway : base postgres et utilisateur, bucket S3
- [x] Déployer et valider une installation Nextcloud simple : nextcloud avec redis + clamav
- [ ] Configurer la connexion des utilisateurs par OIDC, cf [doc](https://docs.nextcloud.com/server/32/admin_manual/configuration_user/user_auth_oidc.html)
- [ ] Configurer et activer des applications Nextcloud supplémentaires :
  - [ ] spreed (visioconférence talk) -> ports supplémentaires à exposer (cf variable d'environnement `TALK_PORT`)
  - [ ] collabora/onlyoffice
  - [ ] recherche plein texte (elasticsearch avec état)


## Exploitation


### Option 1 : interface web

Nextcloud crée un groupe d'utilisateurs `admin` qui accède à `Administration settings` dans l'[interface web](https://nextcloud.services.dataforgood.fr/settings/admin/overview) ; ajouter des comptes au groupe en fait des administrateurs. Les administrateurs peuvent modifier les réglages de l'instance, installer, activer et désactiver des applications, régler les applications, etc.

### Option 2 : cli

Connecte-toi à la machine où la stack est déployée (actuellement metal-2) et ouvre un shell dans le conteneur docker de nextcloud. Lance des commandes `php occ` pour modifier la configuration et les applications, voir la [documentation d'occ](https://docs.nextcloud.com/server/latest/admin_manual/occ_command.html), par exemple `php occ app:list` (liste les applications installées) ou `php occ config:system:set loglevel --value="0" --type=integer` (passe les logs en debug).

### Dépannage

Le conteneur Nextcloud embarque un [entrypoint.sh](https://github.com/nextcloud/all-in-one/blob/main/Containers/nextcloud/entrypoint.sh) qui lance des commandes occ à chaque démarrage du conteneur. Une configuration modifiée à la main, en contradiction avec celle de l'image Docker ou avec une variable d'environnement, peut donc être perdue.
