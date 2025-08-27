## 1. Préparation de l’environnement

### 1.1 Définition des noms d’hôtes

Afin de simplifier la gestion du cluster, attribuons des noms clairs à chaque serveur :  

```bash
# VPS principal (54.36.181.87)
sudo hostnamectl set-hostname manager-1
sudo nano /etc/hosts
# Ajouter ou adapter :
127.0.1.1 manager-1 vps-1234567.vps.ovh.net vps-1234567

# Deuxième VPS (54.36.182.168)
sudo hostnamectl set-hostname manager-2
sudo nano /etc/hosts
127.0.1.1 manager-2 vps-1234567.vps.ovh.net vps-1234567

# Troisième VPS (54.36.181.115)
sudo hostnamectl set-hostname worker-1
sudo nano /etc/hosts
127.0.1.1 worker-1 vps-1234567.vps.ovh.net vps-1234567
```

### 1.2 Règles de pare-feu

Ouvrir les ports nécessaires pour permettre la communication Swarm et l’accès à l’application :  

```bash
sudo ufw allow 2377/tcp   # gestion du cluster
sudo ufw allow 7946/tcp   # communication interne
sudo ufw allow 7946/udp   # communication interne
sudo ufw allow 4789/udp   # overlay network (VXLAN)
sudo ufw allow 8080/tcp   # futur service web
```

---

## 2. Création et publication d’une image Docker

### 2.1 Image web personnalisée

On va préparer une petite page PHP pour afficher des infos sur le conteneur :  

```bash
mkdir ~/tp-swarm && cd ~/tp-swarm

# Fichier index
cat > index.php << 'EOF'
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>TP Docker Swarm – WoodyToys</title>
  <style>
    body { font-family: sans-serif; background:#fafafa; text-align:center; margin:50px; }
    h1 { color:#34495e; }
    .box { background:#fff; padding:20px; border-radius:10px; box-shadow:0 2px 5px rgba(0,0,0,0.1); display:inline-block; }
  </style>
</head>
<body>
  <div class="box">
    <h1>Bienvenue chez WoodyToys</h1>
    <p>Servi depuis un conteneur dans le cluster Swarm 🚀</p>
    <hr>
    <p>Conteneur: <b><?php echo gethostname(); ?></b></p>
    <p>IP serveur: <b><?php echo $_SERVER['SERVER_ADDR']; ?></b></p>
    <p>Date/heure: <b><?php echo date('d/m/Y H:i:s'); ?></b></p>
  </div>
</body>
</html>
EOF
```

Créons le **Dockerfile** :  

```bash
FROM php:8.3-apache
COPY index.php /var/www/html/index.php
EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=5s   CMD curl -f http://localhost/ || exit 1
```

### 2.2 Build & push vers DockerHub

```bash
docker build -t votrenom/woodytoys:1.0 .
docker login
docker push votrenom/woodytoys:1.0
```

### 2.3 Vérification locale

```bash
docker run -d -p 8080:80 --name demo votrenom/woodytoys:1.0
curl http://localhost:8080
docker rm -f demo
```

---

## 3. Mise en place du cluster Swarm

### 3.1 Initialiser le cluster

Sur le premier manager :  

```bash
docker swarm init --advertise-addr 54.36.181.87
```

Un jeton pour **manager** et un pour **worker** seront générés. Conservez-les.

### 3.2 Rejoindre le cluster

```bash
# Sur manager-2
docker swarm join --token <token-manager> 54.36.181.87:2377

# Sur worker-1
docker swarm join --token <token-worker> 54.36.181.87:2377
```

### 3.3 Vérification

```bash
docker node ls
```

Promotion éventuelle d’un nœud :  

```bash
docker node promote <NODE_ID>
```

---

## 4. Déploiement d’un service

### 4.1 Lancer le service

```bash
docker service create   --name woodytoys-app   --publish 8080:80   --replicas 3   votrenom/woodytoys:1.0

docker service ls
docker service ps woodytoys-app
```

### 4.2 Tester la résilience

```bash
curl http://localhost:8080

# Arrêter Docker sur un nœud
sudo systemctl stop docker

# Vérifier que le service est toujours dispo
curl http://<IP>:8080
docker service ps woodytoys-app
```

### 4.3 Mise à jour de l’image

```bash
# Modifier index.php puis rebuild
docker build -t votrenom/woodytoys:1.1 .
docker push votrenom/woodytoys:1.1

docker service update --image votrenom/woodytoys:1.1 woodytoys-app
```

### 4.4 Scaling

```bash
docker service scale woodytoys-app=5
```

---

## 5. DNS Round Robin

Configuration dans votre zone DNS :  

```zone
swarm IN A 54.36.181.87
swarm IN A 54.36.182.168
swarm IN A 54.36.181.115
```

Tests :  

```bash
dig swarm.m1-3.ephec-ti.be
curl http://swarm.m1-3.ephec-ti.be:8080
```

---

## 6. Extensions possibles

- Sécurisation (rotation des tokens, chiffrement du trafic entre nœuds)  
- Gestion des configs via `docker config`  
- Déploiement avec `docker stack deploy` et un `docker-compose.yml`  

---

## 7. Nettoyage

```bash
docker service rm woodytoys-app
docker stack rm woodytoys
docker swarm leave
docker swarm leave --force   # sur le manager principal
```
