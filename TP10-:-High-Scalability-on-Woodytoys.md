# Architecture Microservices WoodyToys - Groupe M1-4

## Section 1. Décomposition en services distribués

### 1.1. Segmentation modulaire de l'application

La refactorisation de l'application monolithique s'articule autour de six domaines métier distincts:

```bash
# Architecture des composants distribués
high-throughput/
  ├── services/
  │   ├── misc-service/        # Service utilitaire et calculs
  │   ├── product-service/     # Service catalogue produits
  │   ├── order-service/       # Service traitement commandes
  │   ├── database/            # Couche de persistance MySQL
  │   ├── reverse-proxy/       # Point d'entrée unifié Nginx
  │   └── front/              # Interface utilisateur
  ├── stack.yml               # Configuration Docker Swarm
  ├── build_push.sh           # Script de construction des images
  └── deploy-swarm.sh         # Script de déploiement automatisé
```

Chaque module opère de manière autonome avec ses propres responsabilités:

- **misc-service**: Centralise les opérations de calcul et fonctions utilitaires
- **product-service**: Responsable de la gestion complète du catalogue
- **order-service**: Orchestration du processus de commande client

### 1.2. Containerisation des services

L'ensemble des services utilise une approche de containerisation standardisée:

```bash
# Template Dockerfile unifié
FROM python:3.12.3-bookworm

RUN pip install --upgrade pip setuptools wheel

WORKDIR /app

COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD [ "python", "main.py" ]
```

Le processus de déploiement s'appuie sur l'orchestration Swarm avec Docker Hub **osirus705**:

```bash
# Pipeline de construction et publication
./build_push.sh

# Orchestration distribuée
docker stack deploy -c stack.yml woodytoys
```

## Section 2. Messaging asynchrone avec RabbitMQ

### 2.1. Infrastructure de messaging

L'intégration de RabbitMQ comme courtier de messages permet la communication asynchrone inter-services sur le VPS **54.36.181.86**:

```yaml
# Configuration du broker de messages
rabbitmq:
  image: rabbitmq:3-management
  volumes:
    - rabbitmq-data:/var/lib/rabbitmq
  ports:
    - "15672:15672"
  deploy:
    replicas: 1
    placement:
      constraints:
        - node.role == manager
    restart_policy:
      condition: on-failure
  healthcheck:
    test: ["CMD", "rabbitmqctl", "status"]
    interval: 30s
    timeout: 10s
    retries: 3
    start_period: 30s
```

### 2.2. Pattern producteur-consommateur pour les commandes

L'architecture de traitement des commandes implémente un pattern asynchrone robuste:

1. **Service order-service**: Réceptionne les demandes et les publie dans la queue

   ```python
   # Module de publication des messages
   channel.queue_declare(queue='order_queue', durable=True)
   order_payload = json.dumps({'order_ref': order_ref, 'item': item})
   channel.basic_publish(
       exchange='',
       routing_key='order_queue',
       body=order_payload,
       properties=pika.BasicProperties(
           delivery_mode=2,  # Persistance garantie
       ))
   ```

2. **Service order-worker**: Traite les commandes de manière asynchrone

### 2.3. Bénéfices de l'architecture asynchrone

Cette approche architecturale présente plusieurs avantages stratégiques:

- **Isolation des services**: Couplage faible entre composants
- **Tolérance aux pannes**: Persistance des messages en cas d'indisponibilité
- **Élasticité**: Ajout dynamique de processeurs sans interruption
- **Absorption des pics**: Lissage automatique des variations de charge

## Section 3. API Gateway avec Nginx avancé

### 3.1. Routage intelligent vers les microservices

La configuration Nginx implémente un routage sophistiqué basé sur les patterns d'URL:

```nginx
# Configuration de routage avancée
# Service utilitaire
location ~ ^/api/misc {
    proxy_pass http://misc-service:5000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    
    # Limitation de débit adaptatif
    limit_req zone=api_limit burst=15 nodelay;
    
    # Timeouts optimisés pour calculs intensifs
    proxy_connect_timeout 180s;
    proxy_send_timeout 180s;
    proxy_read_timeout 180s;
}

# Service catalogue
location ~ ^/api/product {
    proxy_pass http://product-service:5000;
    # Configuration similaire...
}

# Service commandes
location ~ ^/api/order {
    proxy_pass http://order-service:5000;
    # Configuration similaire...
}
```

### 3.2. Système de protection anti-abus avancé

Implémentation d'un mécanisme de rate limiting différencié par service:

```nginx
# Zones de limitation par typologie de service
# Configuration globale
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

# Application aux endpoints
location /api {
    proxy_pass http://api:5000;
    limit_req zone=api_limit burst=10 nodelay;
}

location / {
    proxy_pass http://front:80;
    # Limitation pour simuler du trafic élevé
    limit_rate 300k;
}

# Gestion personnalisée des dépassements
error_page 503 /api_limit_reached.html;
location = /api_limit_reached.html {
    return 503 '{"error": "API rate limit exceeded", "details": "Request frequency too high", "status_code": 503}';
    add_header Content-Type application/json;
}
```

## Section 4. Orchestration et mise à l'échelle Docker Swarm

### 4.1. Stratégie de réplication optimisée

La configuration d'orchestration définit une stratégie de scaling différenciée dans `stack.yml`:

```yaml
# Configuration de réplication optimisée
misc-service:
  # ...
  deploy:
    replicas: 3
    # ...

product-service:
  # ...
  deploy:
    replicas: 3
    # ...

order-service:
  # ...
  deploy:
    replicas: 2
    # ...

order-worker:
  # ...
  deploy:
    replicas: 5
    # ...
```

### 4.2. Politique de déploiement avancée

Les services implémentent une stratégie de déploiement zéro-downtime:

- Mise à jour en cascade contrôlée
- Placement intelligent sur les nœuds
- Auto-recovery en cas de défaillance
- Monitoring de santé intégré

```yaml
# Template de déploiement robuste
deploy:
  replicas: 3
  update_config:
    parallelism: 1
    delay: 10s
    failure_action: rollback
  restart_policy:
    condition: on-failure
    delay: 5s
    max_attempts: 3
  placement:
    constraints:
      - node.role == worker
    preferences:
      - spread: node.labels.zone
```

## Section 5. Scripts d'automatisation du groupe M1-4

### 5.1. Script de construction des images (`build_push.sh`)

```bash
#!/bin/bash
set -e
username="osirus705"
version="1.0"

# Construction des images pour chaque service
docker build -t $username/woody_misc:$version services/misc-service
docker build -t $username/woody_product:$version services/product-service
docker build -t $username/woody_order:$version services/order-service
docker build -t $username/woody_order_worker:$version -f services/order-service/Dockerfile.worker services/order-service
docker build -t $username/woody_rp:$version services/reverse-proxy
docker build -t $username/woody_database:$version services/database
docker build -t $username/woody_front:$version services/front

# Publication automatique sur Docker Hub
docker login
docker push $username/woody_misc:$version
docker push $username/woody_product:$version
# ... (toutes les images)
```

### 5.2. Script de déploiement automatisé (`deploy-swarm.sh`)

```bash
#!/bin/bash
set -e

echo "=== Déploiement sur Docker Swarm ==="

# 1. Construction et publication des images
./build_push.sh

# 2. Déploiement de la stack sur le cluster M1-4
docker stack deploy -c stack.yml woodytoys

# 3. Vérification du déploiement
docker stack services woodytoys
sleep 60
docker stack ps woodytoys

echo "Pour accéder à l'application: http://swarm.m1-4.ephec-ti.be"
echo "Interface RabbitMQ: http://54.36.181.86:15672 (guest/guest)"
```

## Section 6. Points d'accès et monitoring

### 6.1. URLs d'accès du groupe M1-4

- **Application principale**: `http://swarm.m1-4.ephec-ti.be`
- **Interface RabbitMQ**: `http://54.36.181.86:15672` (guest/guest)
- **VPS principal**: `54.36.181.86`

### 6.2. Healthchecks et monitoring

Chaque service intègre des vérifications de santé:

```yaml
# Healthchecks pour les services applicatifs
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:5000/api/ping"]
  interval: 30s
  timeout: 5s
  retries: 3
  start_period: 10s

# Healthchecks pour l'infrastructure
rabbitmq:
  healthcheck:
    test: ["CMD", "rabbitmqctl", "status"]

redis:
  healthcheck:
    test: ["CMD", "redis-cli", "ping"]
```

## Section 7. Configuration réseau et volumes

### 7.1. Réseau overlay

```yaml
networks:
  default:
    driver: overlay  # Réseau distribué entre les nœuds du cluster
```

### 7.2. Persistance des données

```yaml
volumes:
  db-data:         # Données MySQL persistantes
  rabbitmq-data:   # Messages RabbitMQ persistants
  redis-data:      # Cache Redis (non utilisé actuellement)
```

## Section 8. Architecture de cache avec Redis

### 8.1. Intégration Redis dans les services

Les services `misc-service` et `product-service` utilisent Redis comme cache distribué:

```yaml
# Configuration Redis dans les services
environment:
  - REDIS_HOST=redis
```

Cette configuration permet:
- Cache partagé entre réplicas
- Amélioration des performances de lecture
- Réduction de la charge sur MySQL

## Section 9. Spécificités du groupe M1-4

### 9.1. Nomenclature des services

- **Namespace Docker Hub**: `osirus705`
- **Stack name**: `woodytoys`
- **Domain**: `swarm.m1-4.ephec-ti.be`
- **VPS**: `54.36.181.86`

### 9.2. Structure de projet

```bash
high-throughput/
├── services/           # Code source des microservices
├── stack.yml          # Configuration de production
├── build_push.sh      # Automatisation de build
├── deploy-swarm.sh    # Automatisation de déploiement
├── stack_redis.yml    # Variante avec Redis
└── test-services.sh   # Script de tests (si disponible)
```

Cette architecture offre une solution microservices complète avec haute disponibilité, mise à l'échelle automatique et monitoring intégré pour le projet WoodyToys du groupe M1-4.