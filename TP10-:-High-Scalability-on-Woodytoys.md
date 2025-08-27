## Section 1. Décomposition en services distribués

### 1.1. Segmentation modulaire de l'application

La refactorisation de l'application monolithique s'articule autour de quatre domaines métier distincts:

```bash
# Architecture des composants distribués
microservices/
  ├── utility-api/         # Service utilitaire et calculs
  ├── catalog-api/         # Service catalogue produits
  ├── fulfillment-api/     # Service traitement commandes
  ├── data-layer/          # Couche de persistance
  ├── gateway-proxy/       # Point d'entrée unifié
  └── web-interface/       # Interface utilisateur
```

Chaque module opère de manière autonome avec ses propres responsabilités:

- **utility-api**: Centralise les opérations de calcul et fonctions utilitaires
- **catalog-api**: Responsable de la gestion complète du catalogue
- **fulfillment-api**: Orchestration du processus de commande client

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

Le processus de déploiement s'appuie sur l'orchestration Swarm:

```bash
# Pipeline de construction et publication
./container_builder.sh

# Orchestration distribuée
docker stack deploy -c distributed-stack.yml woody-platform
```

## Section 2. Messaging asynchrone avec RabbitMQ

### 2.1. Infrastructure de messaging

L'intégration de RabbitMQ comme courtier de messages permet la communication asynchrone inter-services:

```yaml
# Configuration du broker de messages
message-broker:
  image: rabbitmq:3-management
  volumes:
    - message-data:/var/lib/rabbitmq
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
    test: ["CMD", "rabbitmqctl", "node_health_check"]
    interval: 45s
    timeout: 15s
    retries: 5
    start_period: 60s
```

### 2.2. Pattern producteur-consommateur pour les commandes

L'architecture de traitement des commandes implémente un pattern asynchrone robuste:

1. **Service fulfillment-api**: Réceptionne les demandes et les publie dans la queue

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

2. **Service order-processor**: Traite les commandes de manière asynchrone

   ```python
   # Module de consommation des messages
   channel.queue_declare(queue='order_queue', durable=True)
   channel.basic_qos(prefetch_count=1)
   channel.basic_consume(queue='order_queue', on_message_callback=process_order)
   ```

3. **Logique de traitement**:

   ```python
   def process_order(channel, method, properties, body):
       # Désérialisation du payload
       order_data = json.loads(body)
       order_ref = order_data['order_ref']
       item = order_data['item']
       
       # Processus de validation métier
       validation_result = woody.make_heavy_validation(item)
       woody.save_order(order_ref, validation_result, item)
       
       # Confirmation de traitement
       channel.basic_ack(delivery_tag=method.delivery_tag)
   ```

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
location ~ ^/api/utility {
    proxy_pass http://utility-api:5000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    
    # Limitation de débit adaptatif
    limit_req zone=utility_zone burst=15 nodelay;
    
    # Timeouts optimisés pour calculs intensifs
    proxy_connect_timeout 180s;
    proxy_send_timeout 180s;
    proxy_read_timeout 180s;
}

# Service catalogue
location ~ ^/api/catalog {
    proxy_pass http://catalog-api:5000;
    # Configuration similaire...
}

# Service commandes
location ~ ^/api/fulfillment {
    proxy_pass http://fulfillment-api:5000;
    # Configuration similaire...
}
```

### 3.2. Système de protection anti-abus avancé

Implémentation d'un mécanisme de rate limiting différencié par service:

```nginx
# Zones de limitation par typologie de service
# Configuration globale
limit_req_zone $binary_remote_addr zone=utility_zone:10m rate=8r/s;
limit_req_zone $binary_remote_addr zone=catalog_zone:10m rate=12r/s;
limit_req_zone $binary_remote_addr zone=fulfillment_zone:10m rate=5r/s;

# Application aux endpoints
location ~ ^/api/utility {
    # ...
    limit_req zone=utility_zone burst=15 nodelay;
}

location ~ ^/api/catalog {
    # ...
    limit_req zone=catalog_zone burst=8 nodelay;
}

location ~ ^/api/fulfillment {
    # ...
    limit_req zone=fulfillment_zone burst=3 nodelay;
}

# Gestion personnalisée des dépassements
error_page 503 /api_limit_reached.html;
location = /api_limit_reached.html {
    return 503 '{"error": "API rate limit exceeded", "details": "Request frequency too high", "status_code": 503}';
    add_header Content-Type application/json;
}
```

Cette configuration avancée:

- Applique des limites spécialisées par domaine métier
- Gère les bursts avec des seuils adaptés au contexte
- Fournit des messages d'erreur structurés en JSON

## Section 4. Orchestration et mise à l'échelle

### 4.1. Stratégie de réplication Swarm

La configuration d'orchestration définit une stratégie de scaling différenciée:

```yaml
# Configuration de réplication optimisée
utility-api:
  # ...
  deploy:
    replicas: 4
    # ...

catalog-api:
  # ...
  deploy:
    replicas: 3
    # ...

fulfillment-api:
  # ...
  deploy:
    replicas: 2
    # ...

order-processor:
  # ...
  deploy:
    replicas: 6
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
  replicas: 4
  update_config:
    parallelism: 2
    delay: 15s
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

## Section 5. Suite de tests et validation

### 5.1. Framework de tests automatisés

Script de validation complète de l'écosystème distribué:

```bash
#!/bin/bash

# Suite de tests pour l'architecture distribuée WoodyToys

echo "=== Validation de l'architecture microservices ==="

echo -e "\n→ Test du service utilitaire..."
curl -s http://localhost/api/utility/time
echo

echo -e "\n→ Validation du cache distribué..."
echo "Première requête (cache miss):"
time curl -s http://localhost/api/utility/compute?name=validation
echo -e "\nSeconde requête (cache hit):"
time curl -s http://localhost/api/utility/compute?name=validation

echo -e "\n→ Test du service catalogue..."
echo "Insertion d'un nouvel item:"
curl -s -X GET "http://localhost/api/catalog?product=TestItem$(date +%s)"
echo -e "\nRécupération du dernier élément:"
curl -s http://localhost/api/catalog/latest

echo -e "\n→ Validation du traitement asynchrone..."
echo "Soumission d'une commande:"
REFERENCE=$(curl -s http://localhost/api/fulfillment/submit?order=TestItem | grep -o '[0-9a-f]\{8\}-[0-9a-f]\{4\}-[0-9a-f]\{4\}-[0-9a-f]\{4\}-[0-9a-f]\{12\}')
echo "Référence: $REFERENCE"

echo -e "\nAttente du traitement en arrière-plan..."
sleep 12

echo "Contrôle du statut de traitement:"
curl -s http://localhost/api/fulfillment/?order_id=$REFERENCE

echo -e "\n→ Test de résistance au rate limiting..."
echo "Envoi de 25 requêtes en rafale:"
for iteration in {1..25}; do
    http_status=$(curl -s -w "%{http_code}" -o /dev/null http://localhost/api/utility/time)
    echo "Requête $iteration: HTTP $http_status"
    sleep 0.08
done

echo -e "\n→ Validation de l'interface de monitoring RabbitMQ..."
echo "Interface disponible sur http://54.36.181.87:15672 (guest/guest)"

echo -e "\n→ Test de charge distribuée..."
echo "Lancement de tests parallèles:"
for worker in {1..5}; do
    (
        for req in {1..10}; do
            curl -s http://localhost/api/catalog/latest > /dev/null
            sleep 0.1
        done
        echo "Worker $worker terminé"
    ) &
done
wait

echo -e "\n=== Validation complète terminée ==="
```

### 5.2. Métriques et observabilité

Le système intègre plusieurs points de monitoring:

- Santé des services via healthchecks
- Métriques de performance des queues RabbitMQ
- Logs centralisés pour le debugging
- Monitoring de la charge réseau

## Section 6. Outils d'automatisation

### 6.1. Pipeline de déploiement

```bash
# Script de construction des images
./image_builder.sh

# Script de déploiement orchestré
./deploy_distributed.sh

# Suite de validation automatisée
./validate_platform.sh
```

### 6.2. Scripts utilitaires

```bash
# Monitoring en temps réel des services
./monitor_services.sh

# Scaling dynamique basé sur la charge
./auto_scale.sh

# Sauvegarde et restauration des données
./backup_platform.sh
```

## Section 7. Patterns d'architecture avancés

### 7.1. Circuit Breaker Pattern

Implémentation de la protection contre les cascades de pannes:

```python
# Exemple d'implémentation circuit breaker
class ServiceCircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.failure_count = 0
        self.last_failure_time = None
        self.state = 'CLOSED'  # CLOSED, OPEN, HALF_OPEN
    
    def call_service(self, service_function, *args, **kwargs):
        if self.state == 'OPEN':
            if time.time() - self.last_failure_time > self.timeout:
                self.state = 'HALF_OPEN'
            else:
                raise ServiceUnavailableError("Service temporarily unavailable")
        
        try:
            result = service_function(*args, **kwargs)
            if self.state == 'HALF_OPEN':
                self.state = 'CLOSED'
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            if self.failure_count >= self.failure_threshold:
                self.state = 'OPEN'
            raise e
```

### 7.2. Event Sourcing

Pattern de traçabilité complète des événements métier:

```python
# Exemple d'event store
class OrderEventStore:
    def __init__(self):
        self.events = []
    
    def append_event(self, event_type, aggregate_id, event_data):
        event = {
            'event_id': str(uuid.uuid4()),
            'event_type': event_type,
            'aggregate_id': aggregate_id,
            'timestamp': datetime.utcnow(),
            'data': event_data
        }
        self.events.append(event)
        return event['event_id']
    
    def get_events(self, aggregate_id):
        return [e for e in self.events if e['aggregate_id'] == aggregate_id]
```

Cette architecture offre une traçabilité complète et une capacité de reconstruction d'état à tout moment.