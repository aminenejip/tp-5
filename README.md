# TP5 - Configuration centralisee avec Spring Cloud Config

Projet issu du TP4, implemente avec Spring Boot 4.0.9 et Spring Cloud 2025.1.2.

## Architecture

| Service | Port | Role |
|---|---:|---|
| eureka-service | 8761 | Annuaire Eureka |
| config-service | 9999 | Serveur Spring Cloud Config |
| calcul-service | 8081 | Instance dev |
| calcul-service | 8083 | Instance prod |
| historique-service | 8082 | Historique, profil dev |
| gateway-service | 8888 | Passerelle |

Ordre de lancement : Eureka, Config Server, instances calcul, historique, gateway.

## Partie A - Conception

- **A.4.1** : `spring.config.import` est resolu au debut du cycle de Bootstrap/EnvironmentPostProcessor, avant la creation des beans et du client Eureka. Les services connaissent donc l'adresse du serveur pour recuperer leur configuration Eureka.
- **A.4.2** : Si le Config Server tombe apres le demarrage, les clients continuent avec leur environnement charge en memoire. Au redemarrage avec `optional:`, l'import est absent et une injection `@Value("${calcul.max-operande}")` peut echouer avec `Could not resolve placeholder`.
- **A.4.3** : Via la passerelle, le load balancer alterne entre l'instance 8081 rafraichie et l'instance 8083 non rafraichie. Cela provoque une incoherence temporaire entre instances.

## Partie B

- **B.1** : Les instances utilisent `${spring.application.name}:${server.port}`. Elles declarent respectivement `calcul-service:8081` et `calcul-service:8083`; les valeurs viennent de leur configuration locale et de leurs arguments.

## Partie C

- **C.1** : L'instance dev charge `100` depuis `calcul-service-dev.properties`, qui l'emporte sur `calcul-service.properties`.
- **C.2** : Une erreur sur `spring.application.name` est un inconvenient: le service peut demarrer avec les seules proprietes communes sans charger sa configuration specifique.

## Partie D

- **D.1** : Les proprietes locales `server.port` et `spring.application.name` gagnent sur les memes noms eventuels du depot. `/actuator/env/{prop}` affiche `application.properties` ou `commandLineArgs` comme source gagnante.
- **D.2** : Sans `optional:`, Spring echoue au demarrage avec `ConfigDataResourceNotFoundException` si le serveur est indisponible. C'est le comportement fail-fast, plus explicite et preferable en production.
- **D.3** : La configuration peut etre protegee en desactivant le routage du config-service depuis la passerelle, et en chiffant les secrets du depot avec `{cipher}` via les endpoints `/encrypt` et `/decrypt`.

## Partie E

- **E.1** : Le Config Server est sans etat vis-a-vis des proprietes: il lit le depot pour chaque requete. La mise en cache se fait dans l'environnement du client.
- **E.2** : L'endpoint refresh recharge les beans adaptes:

| Mecanisme | Rechargement |
|---|---|
| `@Value` dans `@RefreshScope` | Oui |
| `@Value` dans un bean ordinaire | Non |
| Attribut `@ConfigurationProperties` | Oui |

Utiliser `@ConfigurationProperties` pour les groupes dynamiques ou `@RefreshScope` sur les beans utilisant `@Value`.

- **E.3** : Un depot local ne prend en compte que les fichiers valides dans `HEAD`. Une modification non committee ne change ni les valeurs ni la version. Meme principe avec un depot distant: seul un commit pousse fournit les nouvelles valeurs.

## Partie F

- **F.1** : `calculatrice.equipe` et `eureka.instance.*` viennent de `application.properties` commun. Ils ne doivent pas etre dupliques dans les profils.
- **F.2** : Pour definir les leases plus longs en production, ajouter `application-prod.properties`:

```properties
eureka.instance.lease-renewal-interval-in-seconds=30
eureka.instance.lease-expiration-duration-in-seconds=90
```

## Questions de synthese

1. **Tableau A.3** : Ce TP couvre les 6 programmes, leur depot Git, les dependances Maven, la suppression des proprietes locales communes, le refresh, les profils, l'historique Git, les deux mecanismes de rechargement, Swagger/Actuator et l'ordre de lancement.
2. **Trajet historique dev** : lecture du fichier local -> import de la configuration port 9999 -> requete `/historique-service/dev` -> lecture des trois niveaux de proprietes -> fusion avec `3` prioritaire -> creation de `HistoriqueParams` -> enregistrement Eureka -> demarrage sur 8082.
3. **Trois proprietes locales obligatoires** : `spring.application.name`, `spring.config.import` et `server.port`.
4. **`optional:`** : avantage de tolérance au demarrage; inconvenient de masquer l'indisponibilite et de produire des erreurs tardives. En production, preferer le fail-fast sans `optional:`.
5. **Spring Cloud Bus** : RabbitMQ ou Apache Kafka diffuse `busrefresh` a toutes les instances apres une seule requete.
6. **Rechargement** : `@Value + @RefreshScope` convient a des proprietes isolees avec attention aux proxies CGLIB. `@ConfigurationProperties` fournit typage, validation, binding hierarchique et rechargement automatique.
7. **Chiffrement** : `{cipher}` est dechiffre par le Config Server; les cles sont definies localement avec une cle symetrique ou un keystore asymetrique.
8. **Gateway** : la passerelle doit ajouter le client Config et placer ses regles/routes dans `gateway-service.properties`. Eureka ne doit pas utiliser le Config Server pour lui-meme si cela cree une dependance circulaire.
9. **Rollback** : `git revert <hash>` preserve l'historique, puis refresh chaque instance ou busrefresh avec Spring Cloud Bus.
10. **Mode native** : il perd l'historique Git, les auteurs, les branches/tags et git revert. Il reste utile localement ou avec une autre gestion externe.

## Historique du depot de configuration

Commande executee depuis la racine de `calculatrice-spring-cloud` :

```powershell
git -C ..\calculatrice-config-repo log --oneline
```

```text
7e7763d Restaure la limite par defaut de calcul-service
b3eedc5 Limite d'historique-service abaissee a 2, nom d'equipe modifie
7fda00e Limite de calcul-service relevee a 2000
3b0b1a8 Configuration initiale de la calculatrice
```

## Commandes de compilation et lancement

```bash
mvn clean package -DskipTests

java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar
java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.profiles.active=prod
java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar
```

## Livrables

- Depot voisin: `C:/education/microservice/calculatrice-config-repo`
- Archive: `calculatrice-config-repo.zip` a la racine du projet
- Captures d'ecran a ajouter (les six groupes de preuves demandes) :
  - [ ] Tableau de bord Eureka (`http://localhost:8761`) montrant `CALCUL-SERVICE` avec ses deux instances UP (8081 et 8083), ainsi que `CONFIG-SERVICE`, `HISTORIQUE-SERVICE` et `GATEWAY-SERVICE`.
  - [ ] Configuration centralisee et provenance : reponse de `GET http://localhost:9999/calcul-service/default` (version Git et sources de proprietes) et resultat de `GET /actuator/env/calcul.max-operande` sur calcul-service.
  - [ ] Refresh E.2 : resultat de `POST /actuator/refresh` sur 8081, avec `GET /calcul/config` avant et apres montrant la nouvelle valeur; montrer aussi que 8083 ne change qu'apres son propre refresh.
  - [ ] Gateway / Swagger (D.6 et F.2) : Swagger UI et `GET /actuator/gateway/routes`, puis deux reponses consecutives de `GET /calcul-service/calcul/config` faisant apparaitre les profils dev/8081 et prod/8083; inclure `GET /historique-service/operations/config`.
  - [ ] Tableaux de requetes des etapes C.5, D.4, D.5, D.6, E.1, E.3, F.1, F.2 et F.3 : pour chaque preuve, afficher la requete, le statut HTTP et le corps; inclure le test de la limite d'historique E.3 (creation 201, refus 409, suppression 204, nouvelle creation 201).
  - [ ] Les six consoles (ou la fenetre Services IntelliJ) montrant les demarrages sur 8761, 9999, 8081, 8083, 8082 et 8888, et les profils actifs dev/prod/dev des trois clients.
