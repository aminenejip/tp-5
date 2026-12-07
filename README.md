# TP5 — Configuration centralisée avec Spring Cloud Config

## Présentation et architecture

Ce projet prolonge le TP4 : Spring Cloud Config centralise dans un dépôt Git voisin les propriétés métier et les réglages partagés. Les clients récupèrent leur configuration au démarrage et peuvent la recharger avec Actuator. Le projet comprend cinq modules Maven et s’exécute en six programmes, car `calcul-service` a deux instances.

| Programme | Port | Profil / rôle |
|---|---:|---|
| `eureka-service` | 8761 | Annuaire Eureka |
| `config-service` | 9999 | Serveur Spring Cloud Config, adossé au dépôt Git |
| `gateway-service` | 8888 | Passerelle et routage vers les services |
| `calcul-service` | 8081 | Instance du profil `dev` |
| `calcul-service` | 8083 | Instance du profil `prod` |
| `historique-service` | 8082 | Profil `dev` |

Les modules utilisent Java 21, Spring Boot 4.0.9 et Spring Cloud 2025.1.2. Démarrer dans l’ordre : Eureka, Config Server, les deux instances de calcul, historique, puis la passerelle.

Depuis la racine du projet, le Config Server utilise par défaut le dépôt voisin `file:../calculatrice-config-repo`, la branche `master` et le chemin de recherche `.`. Ces valeurs peuvent être remplacées par variables d’environnement :

| Variable | Valeur par défaut |
|---|---|
| `CONFIG_GIT_URI` | `file:../calculatrice-config-repo` |
| `CONFIG_GIT_DEFAULT_LABEL` | `master` |
| `CONFIG_GIT_SEARCH_PATHS` | `.` |
| `EUREKA_SERVICE_URL` | `http://localhost:8761/eureka` |

Le Config Server clone le dépôt au démarrage : une URI invalide ou un dépôt inaccessible empêche son démarrage. Pour un dépôt privé, fournir `SPRING_CLOUD_CONFIG_SERVER_GIT_USERNAME` et `SPRING_CLOUD_CONFIG_SERVER_GIT_PASSWORD` comme secrets d’environnement, jamais dans l’URI ni dans les fichiers suivis.

## Historique Git du dépôt de configuration

Sortie réelle de `git -C ..\calculatrice-config-repo log --oneline` :

```text
7e7763d Restaure la limite par defaut de calcul-service
b3eedc5 Limite d'historique-service abaissee a 2, nom d'equipe modifie
7fda00e Limite de calcul-service relevee a 2000
3b0b1a8 Configuration initiale de la calculatrice
```

Le dépôt de configuration voisin est également fourni sous forme d’archive `calculatrice-config-repo.zip` à la racine du projet.

## Captures d’écran — résultats finaux uniquement

Déposer les cinq images dans `captures/` :

1. Tableau de bord Eureka : quatre services enregistrés et deux instances `CALCUL-SERVICE`.

   ![Tableau de bord Eureka](captures/01-eureka.png)

2. Fenêtre Services ou consoles : les six ports démarrés et `Located environment` indiquant les profils `dev` et `prod`.

   ![Consoles des six programmes et profils actifs](captures/02-consoles.png)

3. Swagger UI : réponse de `POST /actuator/refresh` et changement de configuration.

   ![Refresh Actuator et configuration mise à jour](captures/03-refresh-swagger.png)

4. Passerelle : deux réponses alternant entre `GET /calcul-service/calcul/config` en profil `dev` (8081) et `prod` (8083).

   ![Configurations dev et prod via la passerelle](captures/04-gateway-profils.png)

5. Swagger UI de `historique-service` en profil `dev` : `maxOperations=3` ou erreur HTTP `409` lorsque la limite est atteinte.

   ![Historique en profil dev et limite d’opérations](captures/05-historique-dev.png)

## Réponses aux questions du TP5

### Partie A — A.4 : questions 1 à 3

1. `historique-service` doit connaître l’adresse du Config Server avant de pouvoir lui demander sa configuration. Eureka ne peut pas fournir cette adresse à ce stade : pour découvrir des services dans Eureka, le client doit déjà disposer de la configuration lui indiquant comment joindre l’annuaire.
2. Si le Config Server tombe après le démarrage, les calculs continuent avec la configuration déjà chargée en mémoire. En revanche, un redémarrage pendant la panne ne peut pas récupérer la configuration distante ; avec `optional:`, l’import est ignoré, mais les propriétés obligatoires absentes peuvent ensuite faire échouer le démarrage (par exemple lors de l’injection de `calcul.max-operande`).
3. Après le refresh de 8081, cette instance renvoie la nouvelle configuration, tandis que 8083 garde l’ancienne. La passerelle peut router vers l’une ou l’autre : ses réponses alternent donc entre deux états, ce qui crée une incohérence temporaire jusqu’au refresh de 8083.

### Partie B — B.1

La propriété partagée `eureka.instance.instance-id=${spring.application.name}:${server.port}` est interpolée par chaque client avec son environnement local : les instances déclarent respectivement `calcul-service:8081` et `calcul-service:8083`. Le nom et le port sont définis localement ou par arguments de lancement, pas substitués par le Config Server.

### Partie C — C.1 et C.2

- **C.1** : en profil `dev`, le client retient `calcul.max-operande=100` dans `calcul-service-dev.properties`, plutôt que `1000` dans `calcul-service.properties`. La source la plus spécifique au profil prime sur la source générale.
- **C.2** : ne pas renvoyer d’erreur pour un service inconnu permet une configuration commune et des déploiements souples. En contrepartie, une faute dans `spring.application.name` peut empêcher le chargement des propriétés propres au service et n’être détectée que plus tard, par exemple si une propriété requise manque.

### Partie D — D.1 à D.3

- **D.1** : `server.port` et `spring.application.name` ne figurent pas dans les sources Git actuelles. La réponse Config Server pour `calcul-service` ne fournit donc pas ces propriétés ; le client conserve les valeurs de sa configuration locale et de ses arguments de lancement.
- **D.2** : avec le Config Server arrêté, `optional:` autorise l’application à poursuivre le chargement sans configuration distante ; elle échoue ensuite si une propriété requise n’est pas disponible. Sans `optional:`, le chargement de la configuration échoue immédiatement, avant la création du contexte applicatif, avec une erreur de ressource/config distante introuvable. `optional:` tolère une panne au démarrage de l’import, mais ne garantit pas que l’application puisse fonctionner sans les propriétés nécessaires.
- **D.3** : ne pas exposer de route publique vers `config-service` par la passerelle et protéger l’accès au serveur par authentification/autorisation. Pour les secrets stockés dans Git, utiliser les valeurs `{cipher}` et garder la clé de chiffrement hors du dépôt. Le Config Server les déchiffre lorsqu’il fournit la configuration : cela protège le dépôt, mais ne remplace pas le contrôle d’accès au serveur.

### Partie E — E.1 à E.3

- **E.1** : le Config Server ne conserve pas un environnement métier à recharger ; il lit le dépôt Git lorsqu’un client demande sa configuration. Le refresh concerne donc le client, qui redemande les propriétés et reconstruit son environnement.
- **E.2** :

  | Façon de lire une propriété | Valeur après `POST /actuator/refresh` |
  |---|---|
  | `@Value` dans un bean annoté `@RefreshScope` | Mise à jour après recréation du bean |
  | `@Value` dans un bean ordinaire | Garde la valeur injectée au démarrage |
  | Attribut d’un bean `@ConfigurationProperties` | Rebinding avec la nouvelle configuration |

  Pour un groupe de paramètres susceptible d’évoluer à chaud, préférer un bean `@ConfigurationProperties`; pour quelques valeurs isolées, `@Value` avec `@RefreshScope` convient.
- **E.3** : le backend Git sert la configuration validée dans `HEAD`. Une modification non commitée du répertoire de travail n’apparaît donc pas dans la réponse du serveur, ne change pas `version` et n’est pas appliquée au client par refresh. Après commit, une nouvelle requête puis le refresh du client rendent les valeurs visibles.

### Partie F — F.1 et F.2

- **F.1** : `calculatrice.equipe` et les propriétés `eureka.instance.*` proviennent de `application.properties` commun dans le dépôt. Elles sont fusionnées avec les propriétés de `calcul-service-prod.properties` et n’ont pas à être recopiées dans le fichier de profil.
- **F.2** : créer `application-prod.properties` dans le dépôt et y mettre :

  ```properties
  eureka.instance.lease-renewal-interval-in-seconds=30
  ```

  Cette propriété propre au profil `prod` remplace la valeur commune de 5 secondes sans modifier les autres profils.

### Questions de synthèse — 1 à 11

1. **Différences TP4/TP5 et étapes observées** : ajout de `config-service` et du dépôt Git (B.1, C.1) ; dépendances Config Client et Actuator (D.1, D.5) ; déplacement des propriétés vers Git et centralisation des réglages communs (B.1, D.2) ; modification à chaud et refresh (E.1–E.3) ; profils `dev`/`prod` (F.1–F.2) ; versionnement et historique Git (B.2, E.1) ; lecture via `@RefreshScope` et `@ConfigurationProperties` (D.3, D.5, E.2) ; Actuator sur les clients et nouvel ordre de lancement (D.2, E.2, F.3).
2. **Démarrage d’`historique-service` en `dev`** : l’application lit ses propriétés locales, dont `spring.application.name`, `server.port`, le profil et `spring.config.import`. Elle contacte ensuite Config Server sur 9999, qui lit le dépôt et renvoie les sources applicables : `historique-service-dev.properties`, `historique-service.properties`, puis `application.properties`. La valeur prioritaire est `historique.max-operations=3`, issue du fichier `dev`. Avec les réglages Eureka ainsi reçus, le client s’enregistre ensuite auprès d’Eureka sur 8761 avec l’identifiant `historique-service:8082`, puis termine son démarrage.
3. **Propriétés à garder en local** : `spring.application.name` identifie le service demandé au Config Server ; `spring.config.import` indique comment joindre ce serveur avant que les propriétés distantes soient chargées ; `server.port` fixe le port d’écoute local et distingue les instances (8081 et 8083).
4. **Préfixe `optional:`** : avantage, l’import distant manquant ne bloque pas immédiatement le chargement de l’application ; inconvénient, l’application peut démarrer sans configuration nécessaire ou échouer plus tard sur une propriété manquante. En production, choisir le démarrage fail-fast sans `optional:` lorsque la configuration centrale est indispensable.
5. **Spring Cloud Bus** : ajouter Spring Cloud Bus et un broker partagé tel que RabbitMQ ou Kafka. Un appel à `POST /actuator/busrefresh` diffuse la demande de rafraîchissement aux instances abonnées, au lieu d’appeler `/actuator/refresh` sur chacune.
6. **`@Value` et `@ConfigurationProperties`** : `@Value` est simple pour quelques valeurs, convertit les types usuels et nécessite `@RefreshScope` pour être recréé au refresh. `@ConfigurationProperties` regroupe des paramètres typés, permet le binding hiérarchique et la validation, et est rebindé au refresh. Préférer cette dernière approche pour une configuration structurée ; employer `@Value` pour une valeur isolée.
7. **Chiffrement** : la clé (symétrique ou clé privée d’un keystore) est détenue et configurée côté serveur, pas dans Git. Les valeurs chiffrées avec `/encrypt` sont stockées avec le préfixe `{cipher}` ; Config Server les déchiffre avant de les transmettre aux clients. `/decrypt` sert à déchiffrer une valeur via le serveur et doit lui aussi être protégé.
8. **Passerelle et annuaire** : pour centraliser la configuration de la passerelle, ajouter `spring-cloud-starter-config`, définir localement `spring.application.name=gateway-service` et `spring.config.import=optional:configserver:http://localhost:9999` dans `application.yml`, puis ajouter ses réglages à `gateway-service.properties` dans le dépôt. Cela permet de centraliser et de modifier ses réglages sans rebâtir le JAR. Eureka pourrait techniquement être configuré ainsi, mais ce n’est pas souhaitable : il doit être disponible avant le Config Server et ne peut dépendre d’un service dont le démarrage dépend de lui.
9. **Retour arrière** : exécuter `git revert <hash>` pour créer un nouveau commit qui annule la mauvaise modification sans réécrire l’historique, puis rafraîchir chaque instance concernée. Il faut donc une requête par instance (`POST /actuator/refresh`), sauf si Spring Cloud Bus diffuse le refresh.
10. **Mode `native`** : il permet au Config Server de lire un répertoire sans Git, ce qui peut suffire pour un développement local simple. On perd notamment les commits, l’auteur et la date des changements, les branches/tags, la traçabilité et le retour arrière direct par `git revert`.
11. **Construction et lancement sans IntelliJ** : depuis la racine, une seule commande Maven construit les cinq modules. Lancer ensuite les six JAR dans six terminaux, dans cet ordre :

    ```bash
    mvn clean package

    java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar
    java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar
    java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
    java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.profiles.active=prod
    java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
    java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar
    ```
