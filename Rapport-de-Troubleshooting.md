# 1. Bug report
### Description du bug
Nous avons rencontré un problème lors de la configuration du DNS durant le TP04.  
Le conteneur docker Bind (DNS) ne voulait pas démarrer et renvoie une erreur.

#### Résultat attendu
Après avoir créé et lancé le conteneur DNS avec la commande : ```docker run -d --name=dns -p 53:53/udp -p 53:53/tcp internetsystemsconsortium/bind9:9.18```,  
le résultat attendu est que le conteneur Docker Bind (DNS) devrait démarrer sans erreur et écouter sur le port 53 (TCP/UDP)

#### Résultat obtenu
Le conteneur ne démarre pas et renvoie une erreur indiquant qu'il est impossible de se lier au port 53.  
Cette erreur nous indique que le port 53 est déjà utilisé

<img width="1256" height="152" alt="Capture d'écran 2025-08-27 172226" src="https://github.com/user-attachments/assets/7d662cb6-747a-44ec-b41d-2ae4ff167e61" />


### Description du système

<img width="397" height="657" alt="Capture d'écran 2025-08-27 235647" src="https://github.com/user-attachments/assets/d8452f70-702b-42ea-ae9a-0c83c6583b9c" />
 
Le problème se trouve sur notre DNS

### Les étapes pour reproduire le bug
Pour reproduire ce bug, il faut supprimer le conteneur docker Bind à l'aide de la commande ```docker rm <nom du conteneur>```
Il faut ensuite réactiver ```system-resolved``` sur le port 53


# 2. Analyse du problème 
Nous allons maintenant analyser les différents symptômes afin de pouvoir comprendre pourquoi notre conteneur Bind ne démarre pas correctement. 

### Vérification des processus écoutant sur le port 53
- Commande à effectuer : 
```sudo netstat -tulnp | grep :53```
- Résultat obtenu : 

<img width="1204" height="206" alt="Capture d'écran 2025-08-27 172426" src="https://github.com/user-attachments/assets/60521b6d-f7e4-4dce-aec4-1ec53526b6de" />

- Conclusion : On peut voir que le service ```systemd-resolved``` écoute sur le port 53. On peut donc en conclure qu'un service occupe déjà se port et cela empêche notre conteneur de s'y connecter. 

### Test du DNS local à l'aide de l'outil dig
- Commande à effectuer : ```dig @127.0.0.53 -p 53 google.com
- Résultat obtenu : 

<img width="632" height="411" alt="Capture d'écran 2025-08-27 172523" src="https://github.com/user-attachments/assets/61f4a91a-f321-4c32-88fc-a0c2fa3cbae1" />

- Conclusion : On reçoit bien une réponse ce qui nous montre que le service ```systemd-resolved``` répond bien aux requêtes DNS. Cela explique que le port 53 soit utilisé.

### Vérification des logs du service
- Commande à effectuer : ```journalctl -u systemd-resolved```
- Résultat obtenu : 
<img width="1254" height="232" alt="Capture d'écran 2025-08-27 172629" src="https://github.com/user-attachments/assets/593b8ca4-e595-4b5e-a0a2-d119eaeb4e64" />

- Conclusion : D'après les logs, nous pouvons voir que le service ```systemd-resolved```est bien actif depuis le démarrage du système.

### Analyse du réseau à l'aide de l'outil Wireshark
- Commande à effectuer : ```sudo tshark -i any -f "host 127.0.0.53" -w /tmp/systemd_resolved.pcapng```
- Résultat obtenu : 
<img width="1074" height="210" alt="Capture d'écran 2025-08-27 175928" src="https://github.com/user-attachments/assets/33e0a293-33d3-4e21-b19e-dd09c25dcd4e" />

- Conclusion : Nous pouvons observer, grâce à la trace, que le trafic DNS passe par l'adresse 127.0.0.53. On peut donc confirmer que le service ```systemd-resolved``` utilise le port 53 pour la résolution DNS locale.

### Test avec un autre port pour notre conteneur Bind
- Commande à effectuer : ```donner la commande```
- Résultat obtenu : 
<img width="1239" height="126" alt="Capture d'écran 2025-08-27 173625" src="https://github.com/user-attachments/assets/4b5a647c-b321-4e00-b85d-40ec7b8f8ec6" />


- Conclusion : On peut voir que le conteneur démarre sans erreur avec le port 5353 ce qui nous confirme que le problème vient du port et pas du conteneur.

### Vérification de l'état du service
- Commande à effectuer : ```sudo systemctl status systemd-resolved```
- Résultat obtenu : 
<img width="1256" height="536" alt="Capture d'écran 2025-08-27 173757" src="https://github.com/user-attachments/assets/e3904e02-3776-490e-89c8-aadeaca3876f" />

- Conclusion : le service ```systemd-resolved``` est bien activé et démarre automatiquement avec le système. 


# 3. Explication du problème 
Le conteneur DNS n'arrive pas à démarrer.  
Le problème vient du fait que le port 53 est déjà occupé par le service ```systemd-resolved``` qui est fonctionnel et donc le conteneur ne peut pas démarrer sur ce port déjà occupé.

# 4. Correction du bug
Pour résoudre ce bug, nous devons désactiver le service ```systemd_resolved``` qui utilise le port 53 pour le remplacer par notre service bind.  
Nous allons d'abord effectuer ```sudo systemctl stop systemd-resolved``` qui va nous permettre d'arrêter le service.  
Nous allons ensuite désactiver le service ```systemd-resolved``` pour qu'il ne redémarre plus automatiquement avec cette commande : ```sudo systemctl disable systemd-resolved```  
Nous pouvons maintenant vérifier que le service ```systemd-resolved``` est bien désactivé à l'aide de la commande : ```sudo systemctl status system-resolved``` 

<img width="550" height="76" alt="Capture d'écran 2025-08-27 174134" src="https://github.com/user-attachments/assets/eb7e718d-6ce1-443f-9cac-84e869af3037" />


On peut aussi vérifier que le port 53 est bien libre à l'aide de la commande ```sudo netstat -nltpu | grep :53```. Si rien n'est retourné, c'est que le port 53 est disponible.

<img width="490" height="48" alt="Capture d'écran 2025-08-27 174225" src="https://github.com/user-attachments/assets/167a0272-a2bd-4f6e-be98-07588396c114" />


# 5. Validation
Maintenant que le port 53 est libre et que le service gênant n'est plus actif, nous pouvons essayer de lancer notre conteneur Bind : 

<img width="1157" height="65" alt="Capture d'écran 2025-08-27 174332" src="https://github.com/user-attachments/assets/041f8a72-eb5f-48c5-9691-5375b6fd6e2c" />


On peut ensuite vérifier que le conteneur docker est bien lancé à l'aide de la commande ```docker ps --latest```

<img width="1261" height="149" alt="Capture d'écran 2025-08-27 174424" src="https://github.com/user-attachments/assets/aed17217-7009-463f-8505-6e00cb0340dd" />

