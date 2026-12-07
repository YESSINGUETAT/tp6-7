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

## Captures d'écran finales (TP6)

1. **Eureka (`http://localhost:8761/eureka/apps/CALCUL-SERVICE`) — Métadonnées `grpc.port` (`9091` et `9093`)**  
   ![Eureka CALCUL-SERVICE metadata grpc.port](tp6/captures/01_eureka_grpc_metadata.png)

2. **`historique-service` (`8082`) — `POST /operations` (`201`, calcul via gRPC)**  
   ![Swagger historique POST operations 201](tp6/captures/02_swagger_historique_post_201.png)

3. **`historique-service` (`8082`) — `POST /operations` (`400`, `INVALID_ARGUMENT` division par 0)**  
   ![Swagger historique POST division par 0](tp6/captures/03_swagger_historique_div0_400.png)

4. **`historique-service` (`8082`) — `POST /operations` (`400`, limite `2000` en gRPC)**  
   ![Swagger historique POST hors limite 2000](tp6/captures/04_swagger_historique_limite_400.png)

5. **`calcul-service` (`8081`) — `GET /calcul/somme?a=2&b=3` (`200`, API REST intacte)**  
   ![Swagger calcul REST somme 2+3](tp6/captures/05_swagger_calcul_rest_intact.png)

---

# TP7 Spring AI — Réponses aux questions

## Historique du dépôt de configuration TP7 (`git log --oneline`)

```text
d3de2a3 Passer au modele gemini-3.5-flash-lite
952e296 Serveurs MCP derriere la passerelle en mode STATELESS
8feea3b Remettre traces Spring AI a INFO
b65528a Activer traces DEBUG Spring AI
eba9c95 Configuration d'assistant-service
99cbd78 Serveur MCP d'historique-service
2364e22 Serveur MCP de calcul-service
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
Si la description de l'outil `division` est vide ou trompeuse (ex. « additionne deux nombres »), Gemini — qui choisit les outils uniquement à partir de leur nom, de leur description et de celle des paramètres — risque de **ne pas choisir `division`** lors d'une division, de **l'appeler par erreur pour une addition**, ou de passer des arguments mal interprétés.

**Question A.4.2**  
1. **Fiabilité :** un LLM est probabiliste et peut commettre des erreurs arithmétiques (surtout sur de grands nombres ou des divisions décimales), alors que `calcul-service` est déterministe et exact.
2. **Rôle des microservices :** l'agent ne doit contenir aucune logique métier ni contourner les règles centralisées (comme la limite `calcul.max-operande` ou l'enregistrement dans `historique-service`) ; il orchestre les microservices existants.

**Question A.4.3**  
Non, les clients existants (Swagger UI en REST, `historique-service` en gRPC) ne sont pas affectés car `/mcp` s'ajoute comme un troisième point d'entrée sans modifier les contrôleurs REST ni le serveur gRPC. C'est l'intérêt des microservices : chaque service reste indépendant et peut exposer une nouvelle interface (MCP) pour de nouveaux clients (agents IA) sans casser les consommateurs existants.

**Question A.4.4**  
C'est **`historique-service`** (via `HistoriqueTools.enregistrerOperation`) qui appelle `calcul-service`, en utilisant le **client gRPC `CalculGrpcClient`** du TP6 (découverte dans Eureka + métadonnée `grpc.port` + Protobuf sur HTTP/2). Si l'on retirait Gemini, il ne resterait qu'une coquille technique vide sans intelligence ni compréhension du langage naturel : un `AssistantController` (`/chat`, `/outils`), un `ChatMemory` et une liste d'outils MCP incapables de comprendre des questions en français ou de décider quel outil appeler.

**Question A.4.5**  
- **À placer dans le dépôt Git (`calculatrice-config-repo`) :** le nom/protocole du serveur MCP (`spring.ai.mcp.server.*`), les URL des serveurs MCP (`spring.ai.mcp.client.streamable-http.connections.*`), le nom du modèle Gemini (`gemini-2.5-flash`) et la température (`0.2`).
- **Ne doit jamais figurer dans le dépôt :** la **clé d'API Gemini** (`AIza...`), car le dépôt Git et le Config Server sont lisibles en clair par quiconque y accède : y mettre une clé reviendrait à publier un secret.

---

## Partie B

**Question B.1**  
- **Points communs :** `CalculController`, `CalculGrpcService` et `CalculTools` sont trois adaptateurs d'entrée qui vérifient la limite `calcul.max-operande`, délèguent le calcul à `Calculatrice` et tracent l'appel.
- **Différences :** `CalculController` sert du HTTP/REST (`/calcul/...` sur `8081`), `CalculGrpcService` sert du binaire Protobuf sur HTTP/2 (`9091`), et `CalculTools` expose des outils JSON-RPC MCP (`POST /mcp` sur `8081`) décrits par `@McpTool` pour un LLM.
- **Pourquoi ne pas annoter le contrôleur :** parce que le contrôleur REST retourne des `ResponseEntity<String>` adaptés à HTTP (statuts 200/400), alors qu'un outil MCP attend des paramètres et types de retour simples (`int`/`double` ou phrase) et des descriptions orientées LLM sans polluer la couche HTTP.

**Question B.2**  
Parce que le message retourné par un outil MCP en erreur est lu et interprété par le **LLM**, puis reformulé pour l'utilisateur : une exception avec un message clair (`"Erreur : Division par 0 impossible"`) permet à Gemini d'expliquer l'impossibilité de diviser par zéro au lieu de retourner silencieusement `-1` ou `0`, qui passeraient pour un vrai résultat mathématique.

**Question B.3**  
Après avoir relevé `calcul.max-operande=5000` et envoyé `POST /actuator/refresh` sur `8081`, les trois points d'entrée (`GET /calcul/somme`, gRPC `Calculer` et l'outil MCP `somme`) acceptent `3000 + 1` sans redémarrage car `CalculGrpcService` et `CalculTools` relisent `Environment` à chaque appel (et `CalculController` est `@RefreshScope`).  
Pour n'écrire cette vérification qu'une seule fois, il suffit de créer une classe **`@ConfigurationProperties`** partagée (ex. `CalculParams` avec `maxOperande`) injectée dans `Calculatrice`, et de déplacer `verifierLimite(a, b)` directement dans **`Calculatrice`**.

---

## Partie C

**Question C.1**  
Les lignes communes entre `HistoriqueTools.enregistrerOperation` et `OperationController.creer` sont la vérification de l'opérateur dans `OPERATEURS`, l'appel à `calculGrpcClient.calculer(operateur, a, b)`, le traitement de `StatusRuntimeException` / `IllegalStateException` et l'appel à `operationService.ajouter(...)`. On évite la duplication en déplaçant cette logique (« vérifier + calculer en gRPC + ajouter ») dans **`OperationService`** (ou un service métier dédié), de sorte que le contrôleur REST et les outils MCP ne fassent plus que formater la réponse (`ResponseEntity` JSON vs `String` pour le LLM).

**Question C.2**  
Pour garantir l'**intégrité et l'authenticité du résultat enregistré** : si l'agent appelait séparément `calcul-service` puis envoyait le résultat à `historique-service`, un bug ou une hallucination du LLM entre les deux appels pourrait enregistrer un faux résultat (ex. enregistrer `12` au lieu de `10`). En confiant le calcul gRPC à `historique-service` lui-même, le résultat stocké provient toujours directement de `calcul-service`.

---

## Partie D

**Question D.1**  
Ordre exact pour la question 5 (« Enregistre dans l'historique la somme de 8 et 2 ») :
1. Swagger UI → `GET /chat` sur `assistant-service` (`8090`).
2. `assistant-service` → **HTTPS** vers **Gemini** (prompt + historique + 7 définitions d'outils) → Gemini répond par une demande d'appel `enregistrerOperation(somme, 8, 2)`.
3. `assistant-service` → `POST http://localhost:8082/mcp` (`tools/call`) vers **`historique-service`**.
4. `historique-service` (`HistoriqueTools`) → consulte sa copie locale d'**Eureka** (`DiscoveryClient`), lit la métadonnée `grpc.port` (`9091` ou `9093`) → appelle **`calcul-service`** en **gRPC** (`CalculGrpcClient`).
5. `calcul-service` trace `[calcul-service:808x] gRPC somme 8,2`, calcule `10` et renvoie `CalculReponse` en gRPC → `historique-service` enregistre l'opération n° 1 et retourne la phrase de confirmation en réponse MCP.
6. `assistant-service` → **HTTPS** vers **Gemini** avec le résultat de l'outil → Gemini rédige la réponse finale en français → renvoyée à Swagger UI.

La question 6 (« Enregistre aussi le produit de 6 par 7, puis la division de 7 par 2 ») nécessite **3 aller-retours** vers Gemini si les deux appels d'outil sont séquentiels (1 pour demander `produit`, 1 avec le résultat de `produit` pour demander `division`, et 1 final avec le résultat de `division` pour rédiger la réponse) — ou **2 aller-retours** si Gemini demande les deux appels en parallèle dans la même réponse.

**Question D.2**  
- Les traces **MCP `somme`** apparaissent **uniquement sur l'instance `8081`** (jamais sur `8083`), car `assistant-service.properties` pointe en dur sur `http://localhost:8081` et le client MCP de Spring AI ne consulte pas Eureka.
- Les traces **gRPC `somme`** (question 5) alternent entre **`8081` et `8083`** (3 chacune), car `HistoriqueTools` passe par `CalculGrpcClient`, qui lit les instances dans Eureka et applique le tour de rôle (exactement comme au TP6, étape D.4).

**Question D.3**  
Avec `conversation=autre`, l'agent ne connaît pas l'opération précédente (« 10 ») et répond qu'il ne sait pas de quel résultat on parle (ou demande de préciser), car `MessageChatMemoryAdvisor` isole l'historique par `conversationId`. Pour que la mémoire survive à un redémarrage d'`assistant-service`, il faut remplacer la mémoire en RAM (`MessageWindowChatMemory` par défaut) par un **`ChatMemoryRepository` persistant** (ex. `JdbcChatMemoryRepository` avec une base de données relationnelle, ou Redis).

**Question D.4**  
Sans l'interdiction « tu ne calcules jamais toi-même… » dans le prompt système, pour un calcul simple comme `8 + 2`, Gemini a tendance à répondre directement `10` **sans appeler l'outil MCP** `somme` : aucune trace n'apparaît alors dans la console de `calcul-service`.

---

## Partie E

**Question E.1**  
- La question 2 (« Combien font 8 plus 2 ? ») provoque **2 requêtes HTTP** vers Gemini : la 1ʳᵉ retourne la demande d'appel à l'outil `somme`, la 2ᵉ contient tout l'historique précédent **plus** la demande d'appel d'outil émise par Gemini et le **résultat (`10`)** retourné par le serveur MCP, afin que Gemini rédige la réponse finale.
- La question 1 (« Bonjour, que sais-tu faire ? ») ne provoque qu'**1 seule requête HTTP**, car aucun outil n'est appelé.

**Question E.2**  
Envoyer des centaines de définitions d'outils dans chaque requête :
1. **Augmente fortement la taille du prompt** (nombre de tokens en entrée).
2. **Augmente le coût et la latence** (chaque requête consomme beaucoup plus de tokens, facturés ou décomptés du quota).
3. **Dégrade la qualité de sélection du LLM**, qui risque plus facilement de confondre deux outils ou d'en choisir un mauvais parmi des centaines.

---

## Partie F

**Question F.1**  
- En D.4 (`http://localhost:8081`) comme au TP4 E.2, l'adresse est figée sur une seule instance : si elle tombe ou si on ajoute une 2ᵉ instance (`8083`), celle-ci est ignorée.
- En F.2 (`http://localhost:8888` avec `endpoint=/calcul-service/mcp`, équivalent à `lb://CALCUL-SERVICE`), le client ne connaît qu'un point d'entrée unique. Pour MCP, c'est **`gateway-service` (avec Spring Cloud LoadBalancer + Eureka)** qui joue le rôle que jouait LoadBalancer pour OpenFeign (TP4) et `CalculGrpcClient` pour gRPC (TP6).  
*(Note technique avec Spring AI 2.0.0 : pour éviter que `HttpClientStreamableHttpTransport` ne résolve `/mcp` à la racine `http://localhost:8888/mcp`, on configure `url=http://localhost:8888` et `endpoint=/calcul-service/mcp`, resp. `/historique-service/mcp`.)*

**Question F.2**  
L'autre solution en mode `STREAMABLE` est d'activer l'**affinité de session (*sticky sessions*)** dans la passerelle, afin que toutes les requêtes portant le même `Mcp-Session-Id` soient routées vers la même instance.  
**Inconvénient :** déséquilibre de la charge (un client reste collé à une instance) et perte de tolérance aux pannes : si cette instance tombe, la session est perdue et les requêtes suivantes échouent.

**Question F.3**  
Un `POST /actuator/refresh` met à jour les beans `@RefreshScope`, `@ConfigurationProperties` et les réglages relus dynamiquement comme `logging.level.*` ou `Environment`, mais **ne recrée pas** les composants d'infrastructure initialisés une seule fois au démarrage (serveurs MCP `spring.ai.mcp.server.*`, clients/connexions MCP ouverts au démarrage), qui nécessitent un **redémarrage** du microservice.

---

## Questions de synthèse

**1. Tableau A.3 et étapes d'observation**

| Aspect | TP6 | TP7 | Étape |
|---|---|---|---|
| Client | Swagger UI (humain) | Agent IA en français (`assistant-service`) | D.8 |
| Programmes | 6 | 7 (+ `assistant-service`) | D.2, D.7 |
| Dépendances Maven | Spring Cloud + gRPC | + `spring-ai-starter-mcp-server-webmvc`, `mcp-client`, `model-google-genai` | B.1, C.1, D.2 |
| Configuration | Git + fichier local | + `assistant-service.properties`, `spring.ai.mcp.*`, `GEMINI_API_KEY` local | B.3, C.3, D.4 |
| API des services | REST + gRPC | + MCP `POST /mcp` (7 outils `@McpTool`) | B.2, C.2 |
| Découverte | Eureka | Eureka + `tools/list` MCP au démarrage | D.6, D.7 |
| Décision d'appel | Code du programmeur | LLM Gemini d'après les descriptions | D.8, E.1 |
| Mémoire | Aucune | `ChatMemory` par `conversationId` | D.5, D.8 |
| Erreurs | HTTP 400/503, gRPC statuts | Message texte expliqué par le LLM | B.2, C.2, D.8 |

**2. Trajet complet de `GET :8888/assistant-service/chat?question=Enregistre la somme de 1 et 2`**  
1. Swagger UI → **REST HTTP/1.1** `GET :8888/assistant-service/chat?...` vers `gateway-service` → consultation du cache **Eureka** (`ASSISTANT-SERVICE`) → routage vers `assistant-service:8090`.
2. `CalculatriceAgent` → **HTTPS** vers **Gemini** (prompt système + mémoire + 7 outils) → Gemini demande l'outil `enregistrerOperation(somme, 1, 2)`.
3. `assistant-service` → **MCP (`POST /mcp` JSON-RPC sur HTTP)** vers `historique-service:8082` (ou via `gateway-service:8888/historique-service/mcp` en F.2).
4. `HistoriqueTools` → consultation locale d'**Eureka** (`DiscoveryClient` + métadonnée `grpc.port`) → appel **gRPC (Protobuf sur HTTP/2)** vers `calcul-service:9091` ou `9093`.
5. `CalculGrpcService` → `Calculatrice.somme(1, 2)` → renvoie `3.0` en gRPC → `HistoriqueTools` enregistre l'opération dans `OperationService` et répond en MCP à `assistant-service`.
6. `assistant-service` → **HTTPS** vers **Gemini** avec le résultat de l'outil → Gemini rédige la phrase en français → retournée en **REST HTTP 200 (text/plain)** via `gateway-service` jusqu'à Swagger UI.

**3. Les quatre modes d'exposition de `calcul-service`**
- **REST (TP3) :** client = navigateur / Swagger UI / passerelle ; contrat = annotations Spring MVC / OpenAPI ; adresse = `localhost:8081` ou Eureka (`lb://CALCUL-SERVICE`).
- **REST via OpenFeign (TP4, remplacé au TP6) :** client = `historique-service` ; contrat = interface `@FeignClient` + Spring MVC ; adresse = Eureka + LoadBalancer.
- **gRPC (TP6) :** client = `historique-service` (`CalculGrpcClient`) ; contrat = `calcul.proto` ; adresse = `DiscoveryClient` + métadonnée `grpc.port` dans Eureka.
- **MCP (TP7) :** client = `assistant-service` (`spring-ai-starter-mcp-client`) ; contrat = schéma JSON des `@McpTool` exposé par `tools/list` ; adresse = `assistant-service.properties` (directement `8081` ou via `gateway-service:8888`).

**4. `assistant-service` comparé à `historique-service`**  
- **Points communs :** Spring Boot WebMVC, inscription Eureka, Config Client (`spring.config.import`), Actuator (`/actuator/refresh`), Swagger UI (`springdoc`), fichier `{nom}.properties` dans Git, routé par `gateway-service`.
- **Différences :** pas d'OpenFeign ni de gRPC, pas de serveur MCP ni de stockage métier d'opérations ; embarque `spring-ai-starter-model-google-genai` et `mcp-client`, lit `GEMINI_API_KEY` en variable d'environnement et délègue la décision à un LLM.
- **Deux instances derrière la passerelle :** oui, c'est possible techniquement, mais avec `ChatMemory` en mémoire vive chaque instance aura sa propre mémoire isolée : l'utilisateur perdra le fil d'une conversation lorsqu'une requête basculera sur l'autre instance, sauf à utiliser un **`ChatMemoryRepository` partagé (ex. JDBC)** en base de données.

**5. Les trois leviers de prévisibilité de l'agent**
- **Prompt système :** s'il n'interdit pas de calculer soi-même, le LLM répond « 10 » directement sans appeler `calcul-service` (ou répond à « capitale de la Tunisie » au lieu de « JE NE SAIS PAS »).
- **Description des outils :** si elle est absente ou fausse, le LLM appelle le mauvais outil ou passe de mauvais arguments.
- **Température :** si elle est trop élevée (ex. `1.5`), le LLM devient moins déterministe, peut ignorer les consignes de format/outil ou varier fortement d'un appel à l'autre.

**6. Erreurs impossibles vs erreurs encore possibles**  
- **Erreurs impossibles :** erreur de calcul arithmétique (le calcul est exécuté par `calcul-service`) ou stockage d'une opération avec un faux résultat (fait par `historique-service` via gRPC).
- **Erreurs possibles :** mauvaise interprétation de la question (ex. soustraction inversée `b - a` au lieu de `a - b`), choix du mauvais outil, ou oubli d'appeler un outil malgré le prompt système.

**7. Chaîne d'appels et protocoles traversés**  
`Client` → **(1) REST HTTP/1.1** → `gateway-service` → `assistant-service` → **(2) HTTPS** → `Gemini` → **(3) MCP (JSON-RPC sur HTTP)** → `historique-service` → **(4) gRPC (Protobuf sur HTTP/2)** → `calcul-service`. L'agent n'a besoin ni d'OpenFeign ni de gRPC car il dialogue uniquement via le protocole standard **MCP** avec ses outils, et **4 protocoles différents** sont traversés (REST/HTTP1.1, HTTPS vers Gemini, MCP, gRPC/HTTP2).

**8. Sécurité de `GEMINI_API_KEY`**  
- **Risques si écrite dans GitHub :** (1) vol immédiat de la clé par des bots scannant les dépôts publics et consommation frauduleuse du quota/facturation ; (2) révocation automatique ou compromission durable dans l'historique Git.
- **En production :** utiliser le chiffrement `{cipher}` de Spring Cloud Config Server ou un gestionnaire de secrets dédié comme **HashiCorp Vault** (ou variables/secrets injectés par Kubernetes). Elle n'a pas été mise dans `calculatrice-config-repo` car ce dépôt est lu en clair par quiconque accède au Config Server ou à la passerelle.

**9. Multi-canaux (REST, web, Telegram, Discord)**  
Parce que toute la logique d'orchestration IA (`ChatClient`, prompt, mémoire, outils MCP) est encapsulée dans la classe de service **`CalculatriceAgent`**. Ajouter un canal (ex. un contrôleur ou listener Telegram) consiste simplement à injecter `CalculatriceAgent` et appeler `agent.repondre(conversationId, message)` sans toucher ni à `CalculatriceAgent`, ni aux serveurs MCP, ni aux microservices métier.

**10. Commandes CLI pour construire et lancer les 7 programmes dans l'ordre**
```bash
# Construction des 6 modules dans tp7/
mvn clean package -DskipTests

# Variable d'environnement de la cle Gemini (dans le terminal d'assistant-service)
set GEMINI_API_KEY=AIza...   # Windows CMD (ou $env:GEMINI_API_KEY="AIza..." en PowerShell)

# Lancement dans l'ordre (7 terminaux)
java -jar eureka-service/target/eureka-service-0.0.1-SNAPSHOT.jar
java -jar config-service/target/config-service-0.0.1-SNAPSHOT.jar
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar
java -jar calcul-service/target/calcul-service-0.0.1-SNAPSHOT.jar --server.port=8083 --spring.grpc.server.port=9093
java -jar historique-service/target/historique-service-0.0.1-SNAPSHOT.jar
java -jar assistant-service/target/assistant-service-0.0.1-SNAPSHOT.jar
java -jar gateway-service/target/gateway-service-0.0.1-SNAPSHOT.jar
```

**11. Classification des propriétés ajoutées dans le dépôt de configuration TP7**
- **`calcul-service.properties` :** `spring.ai.mcp.server.name`, `version`, `protocol` (`STREAMABLE`/`STATELESS`), `type`, `annotation-scanner.enabled` → **nécessitent un redémarrage** (le serveur MCP est créé au démarrage).
- **`historique-service.properties` :** `spring.ai.mcp.server.name`, `version`, `protocol` (`STREAMABLE`/`STATELESS`), `type`, `annotation-scanner.enabled` → **nécessitent un redémarrage**.
- **`assistant-service.properties` :**
  - `spring.ai.google.genai.chat.model`, `temperature`, `spring.ai.mcp.client.streamable-http.connections.*` (`url`, `endpoint`), `type`, `toolcallback.enabled` → **nécessitent un redémarrage** (`ChatClient` et connexions MCP ouverts au démarrage).
  - `logging.level.org.springframework.ai` → **appliquée par simple `POST /actuator/refresh`**.
- **Clé `GEMINI_API_KEY` :** **ne doit jamais figurer dans le dépôt** (reste en variable d'environnement lue par le fichier local).

---

## Captures d'écran finales (TP7)

1. **Tableau de bord Eureka (`http://localhost:8761/`) — 5 services enregistrés**  
   ![Eureka 5 services TP7](tp7/captures/01_eureka_5_services.png)

2. **`assistant-service` (`8090`) — `GET /outils` (7 outils MCP découverts)**  
   ![Swagger assistant GET outils](tp7/captures/02_swagger_assistant_outils.png)

3. **`assistant-service` (`8090`) — `GET /chat` : « Combien font 8 plus 2 ? »**  
   ![Swagger assistant GET chat calcul](tp7/captures/03_swagger_assistant_chat_calcul.png)

4. **`assistant-service` (`8090`) — `GET /chat` : « Enregistre dans l'historique la somme de 8 et 2 » (MCP + gRPC)**  
   ![Swagger assistant GET chat enregistre](tp7/captures/04_swagger_assistant_chat_enregistre.png)

5. **`assistant-service` (`8090`) — `GET /chat` : « Et maintenant, multiplie le resultat de la premiere par 3 » (mémoire `ChatMemory`)**  
   ![Swagger assistant GET chat memoire](tp7/captures/05_swagger_assistant_chat_memoire.png)



