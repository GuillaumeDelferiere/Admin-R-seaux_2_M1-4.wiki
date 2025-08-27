# 1. Bug report
### Description du bug
Nous avons rencontré un problème lors de la configuration du DNS durant le TP04.  
Le conteneur docker Bind (DNS) ne voulait pas démarrer et renvoie une erreur.

#### Résultat attendu
Après avoir créé et lancé le conteneur DNS avec la commande : (mettre la commande),  
le résultat attendu est que le conteneur Docker Bind (DNS) devrait démarrer sans erreur et écouter sur le port 53 (TCP/UDP)

#### Résultat obtenu
Le conteneur ne démarre pas et renvoie une erreur indiquant qu'il est impossible de se lier au port 53.  
Cette erreur nous indique que le port 53 est déjà utilisé


### Description du système 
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

- Conclusion : On peut voir que le service ```systemd-resolved``` écoute sur le port 53. On peut donc en conclure qu'un service occupe déjà se port et cela empêche notre conteneur de s'y connecter. 

### Test du DNS local à l'aide de l'outil dig
- Commande à effectuer : ```dig @127.0.0.53 -p 53 google.com
- Résultat obtenu : 

- Conclusion : On reçoit bien une réponse ce qui nous montre que le service ```systemd-resolved``` répond bien aux requêtes DNS. Cela explique que le port 53 soit utilisé.

### Vérification des logs du service
- Commande à effectuer : ```journalctl -u systemd-resolved```
- Résultat obtenu : 
- Conclusion : D'après les logs, nous pouvons voir que le service ```systemd-resolved```est bien actif depuis le démarrage du système.

### Analyse du réseau à l'aide de l'outil Wireshark
- Commande à effectuer : ```sudo tshark -i any -f "host 127.0.0.53" -w /tmp/systemd_resolved.pcapng```
- Résultat obtenu : 
- Conclusion : Nous pouvons observer, grâce à la trace, que le trafic DNS passe par l'adresse 127.0.0.53. On peut donc confirmer que le service ```systemd-resolved``` utilise le port 53 pour la résolution DNS locale

### Test avec un autre port pour notre conteneur Bind
- Commande à effectuer : ```donner la commande```
- Résultat : 
- Conclusion : On peut voir que le conteneur démarre sans erreur avec le port 5353 ce qui nous confirme que le problème vient du port et pas du conteneur.

### Vérification de l'état du service
- Commande à effectuer : ```sudo systemctl status systemd-resolved```
- Résultat obtenu : 
- Conclusion : le service ```systemd-resolved``` est bien activé et démarre automatiquement avec le système. 


# 3. Explication du problème 
Le contenur DNS n'arrive pas à démarrer.  
Le problème vient du fait que le port 53 est déjà occupé par le service ```systemd-resolved``` qui est fonctionnel et donc le conteneur ne peut pas démarrer sur ce port déjà occupé.

# 4. Correction du bug
Pour résoudre ce bug, nous devons désactiver le service ```systemd_resolved``` qui utilise le port 53 pour le remplacer par notre service bind.
Nous allons d'abord effectuer ```sudo systemctl stop systemd-resolved``` qui va nous permettre d'arrêter le service.  
Nous allons ensuite désactiver le service ```systemd-resolved``` pour qu'il ne redémarre plus automatiquement avec cette commande : ```sudo systemctl disable systemd-resolved```  
Nous pouvons maintenant vérifier que le service ```systemd-resolved``` est bien désactivé à l'aide de la commande : ```sudo systemctl status system-resolved``` 
=> mettre la photo

On peut aussi vérifier que le port 53 est bien libre à l'aide de la commande ```sudo netstat -nltpu | grep :53```. Si rien n'est retourné, c'est que le port 53 est disponible.
=> mettre la photo

# 5. Validation
Maintenant que le port 53 est libre et que le service gênant n'est plus actif, nous pouvons essayer de lancer notre conteneur Bind : 
=> mettre la photo

On peut ensuite vérifier que le conteneur docker est bien lancé à l'aide de la commande ```docker ps -a```
=> mettre la photo
