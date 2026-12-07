# TP6 gRPC — Réponses aux questions

## Historique du dépôt de configuration (`git log --oneline`)

```text
f10fb27 Remise de calcul.max-operande a 2000
dce9c25 Limite de calcul-service abaissee a 500
a61caa2 Port gRPC de calcul-service publie dans Eureka
508ea78 TP6 prerequis : remise de historique.max-operations a 50
b49dade Modification message calcul-service (question E.3)
5942e9c Limite d'historique-service abaissee a 2, nom d'equipe modifie
24b18bb Limite de calcul-service relevee a 2000
5fd5388 Configuration initiale de la calculatrice
```

---

## Partie A

**Question A.4.1**  
Le contrat formel est désormais le fichier **`calcul.proto`**. Comme il est compilé des deux côtés en classes Java, toute incohérence de nom de méthode, de type ou de champ est détectée **à la compilation** (`mvn compile`), et non plus par une erreur 404 à l'exécution.

**Question A.4.2**  
`historique-service` récupère le port gRPC de chaque instance dans les **métadonnées Eureka** publiées sous la clé `grpc.port` (`instance.getMetadata().get("grpc.port")`). Si l'on oubliait de publier cette métadonnée, `CalculGrpcClient` utiliserait le port de repli `9090` et échouerait à joindre les serveurs gRPC qui écoutent sur `9091` et `9093` (`UNAVAILABLE`).

**Question A.4.3**  
Non, un client REST ou la passerelle ne sont pas affectés car l'API REST de `calcul-service` sur les ports `8081`/`8083` reste inchangée. C'est un avantage clé des microservices : on peut faire évoluer un protocole de communication **interne** sans impacter les clients externes ni casser les contrats publics existants.

**Question A.4.4**  
Non, le port gRPC (`spring.grpc.server.port=9091`) est propre à chaque instance (`9091` et `9093`) et doit rester dans le fichier local (ou en argument CLI `--spring.grpc.server.port=9093`), comme `server.port`. En revanche, la ligne `eureka.instance.metadata-map.grpc.port=${spring.grpc.server.port}` est identique pour toutes les instances et se place dans `calcul-service.properties` du dépôt Git : chaque instance résout `${spring.grpc.server.port}` localement avec son propre port.

---

## Partie B

**Question B.1**  
- Si l'on renumérote `resultat = 3` et `b = 4` côté serveur sans recompiler le client, le client continue d'envoyer `b` sur le champ numéro `3` et de lire `resultat` sur le champ numéro `4` : il y aura **inversion sémantique ou erreur de décodage** (car seuls les numéros circulent sur le réseau, pas les noms).
- Si l'on renomme `resultat` en `valeur` sans changer son numéro `4`, le client déjà déployé **continue de fonctionner sans recompilation**, car le fil binaire utilise toujours le numéro `4`.
- **Règle de compatibilité :** en Protobuf, on ne change jamais le numéro ni le type d'un champ existant ; on peut renommer un champ ou en ajouter un avec un nouveau numéro.

**Question B.2**  
Recopier `calcul.proto` dans deux modules introduit un risque de **désynchronisation** si l'on modifie le `.proto` d'un côté en oubliant l'autre. Pour l'éviter, on crée un module Maven partagé **`calcul-api`** contenant uniquement `src/main/proto/calcul.proto` et le plugin `protobuf-maven-plugin`, puis `calcul-service` et `historique-service` déclarent `calcul-api` comme dépendance Maven.

---

## Partie C

**Question C.1**  
- **Points communs :** `CalculController` et `CalculGrpcService` sont deux adaptateurs d'entrée qui extraient les paramètres (`operateur`, `a`, `b`), appliquent la limite, délèguent le calcul à `Calculatrice` et construisent la réponse.
- **Différences :** format et protocole (HTTP/JSON ou texte vs HTTP/2 + Protobuf binaire), gestion des erreurs (`ResponseEntity` 400 vs exceptions traduites en statuts gRPC par `GrpcExceptionHandler`), outil de test (Swagger UI vs Postman gRPC / réflexion).
- **Pourquoi séparer `Calculatrice` :** pour ne pas dupliquer la logique métier et la réutiliser à l'identique dans les deux protocoles.
- **Où placer `verifierLimite` et le choix d'opérateur :** dans `Calculatrice` (ou un service applicatif intermédiaire, ex. `CalculApplicationService`) afin de ne les écrire qu'une seule fois pour REST et gRPC.

**Question C.2**  
Le message d'erreur est placé dans la **description du statut gRPC** (`Status.INVALID_ARGUMENT.withDescription("Erreur : " + exception.getMessage())`) par `CalculGrpcConfig`. Côté client, il provoque une `StatusRuntimeException` et le client le lit via **`e.getStatus().getDescription()`** (avec code `e.getStatus().getCode()`).

**Question C.3**  
Grâce à la dépendance `io.grpc:grpc-services`, Spring gRPC active le service standard de **réflexion gRPC**, qui permet à Postman d'interroger le serveur pour découvrir dynamiquement la définition de `calcul.Calcul/Calculer` sans fichier `.proto`. En production, il est préférable de **désactiver la réflexion** (`spring.grpc.server.reflection.enabled=false`) pour ne pas exposer publiquement le schéma complet des services et messages internes.

---

## Partie D

**Question D.1**  
- Sur 6 envois consécutifs, les appels alternent régulièrement entre `[calcul-service:8081]` et `[calcul-service:8083]` (3 appels chacun), exactement comme avec LoadBalancer au TP4.
- Dans la console d'`historique-service`, on observe **6 lignes** `[historique-service] gRPC -> 172.31.32.1:909x : somme`, mais seulement **2 canaux `ManagedChannel`** ont été créés (un pour `:9091` et un pour `:9093`, via `canaux.computeIfAbsent`).

**Question D.2**  
Avec la faute `"grpc.prt"`, `getMetadata().getOrDefault("grpc.port", "9090")` retourne la valeur de repli **`9090`**. Comme aucun serveur gRPC n'écoute sur `9090`, l'appel échoue avec le statut HTTP **`503 Service Unavailable`** et le message contenant le code gRPC **`UNAVAILABLE`** (`calcul-service injoignable (gRPC UNAVAILABLE)`).

**Question D.3**  
Dans `OperationController`, `CalculClient` (OpenFeign) et `FeignException` ont été remplacés par `CalculGrpcClient` et `StatusRuntimeException` (`Status.Code.INVALID_ARGUMENT`). Dans `calculer(Operation op)`, l'appel `calculClient.calculer(...)` retournant un `String` converti par `Double.parseDouble(corps)` a été remplacé par `reponse.getResultat()`, qui retourne directement un **`double`** typé grâce au contrat Protobuf.

**Question D.4**  
1. **Retry sur instance suivante :** en cas de `StatusRuntimeException` avec code `UNAVAILABLE`, retirer/ignorer l'adresse défaillante sur cet essai et réessayer sur une autre instance de la liste.
2. **Contrôle de santé côté client :** activer le health-check gRPC (`spring.grpc.client.channels.<nom>.health.enabled=true`) ou filtrer les instances injoignables avant de les utiliser.  
Au TP4, Spring Cloud LoadBalancer utilisait un cache de courte durée (`ttl=5s`) mais subissait le même délai de propagation du cache Eureka côté serveur ; Spring Cloud Retry / Circuit Breaker permettait également de basculer automatiquement.

---

## Partie E

**Question E.1**  
Non, un navigateur ou un client gRPC standard ne peut pas appeler `calcul.Calcul/Calculer` en passant par `gateway-service` tel qu'il est configuré : Spring Cloud Gateway ici ne route que du HTTP vers des routes REST (`CALCUL-SERVICE` sur `8081`/`8083`) et ne connaît ni les ports `9091`/`9093`, ni le protocole **gRPC-Web**. Pour le permettre, il faudrait un proxy compatible HTTP/2 et gRPC / gRPC-Web (tel qu'**Envoy**) ou configurer une passerelle compatible HTTP/2 h2c + traduction gRPC-Web vers `hôte:909x`.

**Question E.2**  
- **Moment de lecture :** `@Value` + `@RefreshScope` lit la propriété à la création/recréation du proxy après `/actuator/refresh`, tandis que `Environment.getProperty(...)` relit la source de configuration à **chaque appel**.
- **Bean sans proxy :** l'approche **`Environment`** fonctionne pour `CalculGrpcService`, car Spring gRPC enregistre le vrai `BindableService` au démarrage et n'accepte pas de bean proxifié par `@RefreshScope`.
- **Inconvénient à très fort débit :** consulter `Environment` (qui parcourt la liste des `PropertySources` et convertit le type) à chaque requête coûte plus cher en CPU que de lire un champ Java déjà injecté ou un bean `@ConfigurationProperties`.

**Question E.3**  
1. **REST direct (`/calcul/...` sur 8081/8083) :** client = navigateur / Swagger UI / passerelle ; contrat = annotations Spring MVC / OpenAPI ; adresse = `localhost:8081` ou via Eureka + passerelle (`lb://CALCUL-SERVICE`).
2. **REST via OpenFeign (`CalculClient`, TP4) :** client = `historique-service` ; contrat = interface Java `@FeignClient` + annotations Spring MVC ; adresse = Eureka + LoadBalancer.
3. **gRPC (`CalculGrpcService`, TP6) :** client = `historique-service` (`CalculGrpcClient`) ; contrat = `calcul.proto` ; adresse = Eureka (`DiscoveryClient`) + métadonnée `grpc.port`.  
On supprime l'**appel OpenFeign REST interne** (redondant avec gRPC) pour ne garder que **REST vers l'extérieur** (passerelle/Swagger) et **gRPC en interne** entre microservices.

**Question E.4**  
En REST (HTTP/1.1), pour obtenir le même affichage progressif en temps réel, il faudrait soit envoyer **N requêtes HTTP distinctes** (une par ligne de la table), soit passer par **Server-Sent Events (SSE)** ou **WebSocket**.  
Un **streaming client** (`stream CalculRequest` → `CalculReponse`) aurait du sens pour envoyer un lot ou un flux continu de nombres à agréger côté serveur (par exemple calculer la somme ou la moyenne progressive d'un flux de valeurs envoyées par un capteur ou un fichier).

---

## Questions de synthèse

**1. Tableau A.3 et étapes d'observation**

| Aspect | TP5 (REST + OpenFeign) | TP6 (gRPC) | Étape |
|---|---|---|---|
| Contrat interne | Annotations implicites | Fichier `calcul.proto` compilé des deux côtés | B.1, B.3, D.1 |
| Format des données | Texte / JSON (`parseDouble`) | Binaire Protobuf typé | B.1, C.5, D.3 |
| Transport | HTTP/1.1 | HTTP/2 (canal persistant multiplexé) | A.2, D.2 |
| Code client | Interface `@FeignClient` | Stub `CalculBlockingStub` + `CalculGrpcClient` | D.1, D.2 |
| Choix d'instance | Spring Cloud LoadBalancer | `DiscoveryClient` + tour de rôle | D.2, D.4 |
| Ports de `calcul-service` | 8081 / 8083 | + ports gRPC 9091 / 9093 + métadonnée `grpc.port` | C.3, C.4 |
| Erreurs d'appel | `FeignException` | `StatusRuntimeException` (`INVALID_ARGUMENT`, `UNAVAILABLE`) | C.2, D.3, D.4, D.5 |
| Erreurs côté service | `ResponseEntity.badRequest()` | `GrpcExceptionHandler` | C.2 |
| Test direct | Swagger UI | Postman mode gRPC + réflexion | C.5 |
| Dépendances Maven | `openfeign` | `spring-grpc-*-starter`, `grpc-services`, `protobuf-maven-plugin` | B.2, D.1 |
| Configuration | Dépôt Git + fichier local | `spring.grpc.server.port` local ; `grpc.port` & `max-operande` dans Git | C.3, E.2 |
| API REST / Passerelle | — | Inchangés | C.4, E.1 |

**2. Trajet complet de `POST :8888/historique-service/operations` (`{"operateur":"somme","a":1,"b":2}`)**  
1. Le client envoie `POST http://localhost:8888/historique-service/operations` en **HTTP/1.1 + JSON** à `gateway-service`.  
2. `gateway-service` consulte son cache de l'annuaire **Eureka** pour `HISTORIQUE-SERVICE` et transmet la requête HTTP/JSON à `historique-service:8082`.  
3. `OperationController.creer` vérifie `HistoriqueParams` puis appelle `CalculGrpcClient.calculer("somme", 1, 2)`.  
4. `CalculGrpcClient` interroge `DiscoveryClient.getInstances("calcul-service")` (copie locale de l'annuaire Eureka), choisit l'instance suivante au tour de rôle, lit la métadonnée `grpc.port` (`9091` ou `9093`), récupère/crée le `ManagedChannel` HTTP/2 et appelle `CalculBlockingStub.calculer(CalculRequest)`.  
5. Le message binaire **Protobuf** (`CalculRequest`) transite sur **HTTP/2** jusqu'au serveur Netty gRPC de `calcul-service`, qui exécute `CalculGrpcService.calculer` → `Calculatrice.somme(1, 2)` et renvoie `CalculReponse{resultat=3.0, port=...}` en Protobuf sur HTTP/2.  
6. `OperationController` stocke `3.0` dans `OperationService` et retourne **HTTP `201 Created`** + JSON à `gateway-service`, qui le retransmet au client.

**3. Trois erreurs de TP4 détectées désormais à la compilation par `calcul.proto`**
1. Faute de frappe sur le nom de l'URI ou de la méthode (ex. `/calcul/calculr` au lieu de `calculer(CalculRequest)`).
2. Incohérence de nom ou de type d'un paramètre (ex. passer une chaîne à la place de `int32 a`, ou `op` au lieu de `operateur`).
3. Erreur de type de retour (attendre un `String` et faire `Double.parseDouble` au lieu du `double` retourné par `getResultat()`).

**4. `CalculGrpcClient` vs Spring Cloud LoadBalancer**  
- **Ce qu'il fait :** sélectionne une instance en Round-Robin sur `DiscoveryClient.getInstances(...)` et réutilise les canaux HTTP/2 par adresse.
- **Ce qu'il ne fait pas :** pas de cache réactif dédié LoadBalancer, pas de vérification de santé active par instance, pas de réessai automatique (*retry*) si une instance renvoie `UNAVAILABLE`, ni de métriques/statistiques de latence ou d'erreurs par instance.

**5. Rôle de `grpc.port` et conflit de port sur une même machine**  
Eureka ne stocke nativement qu'un seul port (le port HTTP `8081`/`8083`). La métadonnée `grpc.port` permet d'annoncer le second port d'écoute (`9091`/`9093`) aux clients gRPC. Si deux instances sur la même machine partageaient le même port gRPC (ex. `9091`), la seconde échouerait immédiatement au démarrage avec **`Address already in use`** (`BindException`).

**6. Classement des propriétés et effet sur les appels gRPC sans redémarrage**  
- `spring.grpc.server.port` : **fichier local** (et argument CLI pour la 2ᵉ instance), car chaque instance a un port différent.
- `eureka.instance.metadata-map.grpc.port=${spring.grpc.server.port}` : **dépôt Git** (`calcul-service.properties`), car la règle est commune et chaque instance résout la variable avec son propre port.  
Oui, `calcul.max-operande` modifiée dans le dépôt agit sur les appels gRPC sans redémarrage après `POST /actuator/refresh`, car `CalculGrpcService` la lit dans `Environment` à chaque appel.

**7. Ajout d'une opération `puissance` — fichiers touchés dans l'ordre**
1. `calculatrice-config-repo` / `Calculatrice.java` (ajouter la méthode `puissance(int a, int b)`).
2. `calcul-service/src/main/java/.../CalculController.java` (exposer l'endpoint REST `/puissance` si souhaité).
3. `calcul-service/src/main/java/.../CalculGrpcService.java` (ajouter le `case "puissance"` dans le `switch` de `calculer`).
4. `historique-service/src/main/java/.../OperationController.java` (ajouter `"puissance"` à la liste `OPERATEURS`).  
*(Remarque : `calcul.proto` n'a pas besoin de changer car `operateur` est déjà une `string` générique ; aucun fichier Protobuf n'est donc à régénérer pour ce seul cas, sinon il faudrait modifier `calcul.proto` des deux côtés et relancer `mvn compile` qui régénère `target/generated-sources/protobuf/...`.)*

**8. Quand garder REST/JSON vs quand choisir gRPC, et frontière dans la calculatrice**  
- **Garder REST/JSON :** (1) API exposée aux navigateurs web / clients tiers publics (standard universel, Swagger/OpenAPI) ; (2) API nécessitant débogage rapide lisible à l'œil nu et cache HTTP standard.
- **Choisir gRPC :** (1) appels internes fréquents à faible latence entre microservices ; (2) besoin de contrat strict typé multi-langages ou de streaming HTTP/2.
- **Frontière :** **REST/JSON à l'extérieur** (client ↔ `gateway-service` ↔ points REST de `calcul-service` et `historique-service`) et **gRPC à l'intérieur** (`historique-service` ↔ `calcul-service`).

**9. Équivalents générés de `@GetMapping` (serveur vs client)**  
- **Côté serveur :** `CalculGrpc.CalculImplBase` (classe abstraite étendue par `CalculGrpcService`).
- **Côté client :** `CalculGrpc.CalculBlockingStub` (appelé par `CalculGrpcClient`).  
Toutes deux sont générées automatiquement dans `target/generated-sources/protobuf/com/exemple/calcul/grpc/CalculGrpc.java` par `protoc` + `protoc-gen-grpc-java` à partir de `calcul.proto`.

**10. Commandes CLI pour construire et lancer les 6 programmes dans l'ordre**
```bash
# Construction des 5 modules (exécute protoc dans calcul-service et historique-service)
mvn clean package -DskipTests

# Lancement dans l'ordre (6 terminaux)
java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar
java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.grpc.server.port=9093
java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar
java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar
```

**11. Sécurité en production sur le port gRPC**  
- **Absence de TLS :** le trafic gRPC circule en clair sur le réseau (risque d'écoute/interception) → activer TLS via les **SSL bundles** de Spring Boot / configuration SSL de Spring gRPC.
- **Absence d'authentification :** n'importe quel processus atteignant le port `9091`/`9093` peut exécuter des calculs → sécuriser avec **Spring Security** intégré à Spring gRPC (mTLS ou jetons JWT/Bearer).
- **Réflexion activée :** permet à tout attaquant de lister l'ensemble des services, méthodes et schémas de messages → la désactiver en production avec `spring.grpc.server.reflection.enabled=false`.

**12. Comparaison du trajet `POST :8888/historique-service/operations` (TP4 vs TP6)**  
- **Segment qui a changé :** uniquement le tronçon interne **`historique-service` → `calcul-service`**, passé de **HTTP/1.1 + REST (`@FeignClient` + texte)** à **HTTP/2 + gRPC (Protobuf binaire)**.
- **Segments inchangés visibles du client :** l'entrée `Client → gateway-service` et `gateway-service → historique-service` restent strictement identiques en **HTTP/1.1 + REST/JSON**, avec les mêmes URI, statuts HTTP et corps JSON.

---

## Captures d'écran finales

1. **Eureka (`http://localhost:8761/eureka/apps/CALCUL-SERVICE`) — Métadonnées `grpc.port` (`9091` et `9093`)**  
   ![Eureka CALCUL-SERVICE metadata grpc.port](captures/01_eureka_grpc_metadata.png)

2. **`historique-service` (`8082`) — `POST /operations` (`201`, calcul via gRPC)**  
   ![Swagger historique POST operations 201](captures/02_swagger_historique_post_201.png)

3. **`historique-service` (`8082`) — `POST /operations` (`400`, `INVALID_ARGUMENT` division par 0)**  
   ![Swagger historique POST division par 0](captures/03_swagger_historique_div0_400.png)

4. **`historique-service` (`8082`) — `POST /operations` (`400`, limite `2000` en gRPC)**  
   ![Swagger historique POST hors limite 2000](captures/04_swagger_historique_limite_400.png)

5. **`calcul-service` (`8081`) — `GET /calcul/somme?a=2&b=3` (`200`, API REST intacte)**  
   ![Swagger calcul REST somme 2+3](captures/05_swagger_calcul_rest_intact.png)

