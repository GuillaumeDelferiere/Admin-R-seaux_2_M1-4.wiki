

Noms des auteurs :  Delferiere Guillaume - Jones Cian

Date de réalisation : 20 Fevrier 2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

- [X] Mettre à jour le système d'exploitation
* La mise à jour de la liste des paquets :
```
sudo apt update
```
* La mise à jour des paquets à proprement parler :
```
sudo apt upgrade
```

- [X] Modifier le port d'écoute SSH par défaut.  
```
sudo nano /etc/ssh/sshd_config
```

```
Port 49152
#AddressFamily any
#ListenAddress 0.0.0.0
```

- [X] Créer un utilisateur avec des droits restreints
```
sudo adduser nouvel_utilisateur
```

```
sudo usermod -aG docker nouvel_utilisateur
```

- [X] Désactiver l'accès SSH de l'utilisateur ```root```
```
sudo nano /etc/ssh/sshd_config
```

```
PermitRootLogin no
```

```
sudo systemctl restart sshd
```

- [X] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

```
sudo apt-get install ufw
```

```
sudo ufw allow 49152/tcp
```

```
sudo ufw allow 53/tcp
sudo ufw allow 53/udp
```

```
sudo ufw enable
```
- [X] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

```
sudo apt install fail2ban
```

```
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

```
sudo systemctl restart fail2ban
sudo service fail2ban restart
```


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

* Creation du fichier html
```
mkdir ~/mon-site-web
```
```
nano index.html
```
```html
<!DOCTYPE html>
<html>
<head>
    <title>Mon Site Web</title>
</head>
<body>
    <h1>Bienvenue sur mon site web !</h1>
    <p>Ce site est hébergé dans un conteneur Docker.</p>
</body>
</html>
```

* Creation du fichier Dockerfile
```bash
cd ~/mon-site-web
nano Dockerfile
```
```
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

* Contruction de l'image docker
```bash
docker build -t mon-site-web .
```

* Start le container
```bash
docker run -d -p 80:80 --name mon-site-web-container mon-site-web
```

* Ouvrir le port 80 dans le pare-feu
```bash
sudo ufw allow 80/tcp
sudo ufw status verbose
```

* Gestion du conteneur
```bash
docker stop mon-site-web-container

docker start mon-site-web-container

docker rm -f mon-site-web-container

docker rmi mon-site-web
```

[Website](http://54.36.182.29)
