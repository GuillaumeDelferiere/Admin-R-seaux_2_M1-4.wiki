# # TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  Delferiere Guillaume, Jones Cian

Date de réalisation : 

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  
Nous disposons d'un dossier `services` dans le home directory de l'utilisateur `debian`. Chaque sous-dossier de services sera destiné à contenir les fichiers de configurations employés pour construire le conteneur correspondant. 

**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ? 
 
Le repository contient une arborescence similaire à celle du VPS, avec un dossier pour chaque service. Le wiki contiendra une page par TP.

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
Nous avons décidé d'employer un Bind Mount, reliant le dossier ./services/bind du VPS au dossier /etc/bind du conteneur.

### Nom de domaine 
`m1-4.ephec-ti.be`

/ 
## 1.2. Mise en place du serveur autoritaire
Lors du lancement du container, nous pouvons observer l'erreur suivante :  
`Error response from daemon: driver failed programming external connectivity on endpoint bind (986bd7998844cae8cdb21b932aeb72b18e00c300565d2ee569c27d26a9973538): failed to bind host port for 0.0.0.0:53:172.18.0.2:53/tcp: address already in use`  

Cette erreur provient du fait qu'un service est déjà à l'écoute sur le port 53 (`systemd-resolved`). Il nous suffit donc d'arrêter le service et de le désactiver.  
`sudo systemctl disable systemd-resolved.service
sudo systemctl stop systemd-resolved.service`

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions. 
 
Le conteneur fait office de résolveur car lorsque nous faisons un `dig`, la ligne `SERVER: ::1#53(localhost) (UDP)` nous indique que le serveur ayant récupéré la réponse est la machine locale elle-même.

### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 
1. Interdiction de la mise en cache : `recursion no;` et `allow-query-cache {none; };`
2. Requêtes acceptées depuis tout l’Internet : `allow-query { any; };`
3. Définition du serveur en tant que maître de la zone, en lui indiquant le fichier de zone à utiliser : `type master;` pour indiquer qu'il est autoritaire sur la zone, `file "/etc/bind/m1-4.zone";` pour indiquer le fichier de zone, et `allow-transfer { none; };` pour empêcher les transferts de zones.

- Pourquoi interdit-on la récursion ? 
Le serveur ne fera pas le rôle de résolveur donc il ne doit pas répondre aux requêtes récursives

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  
Elle n'est pas obligatoire mais pourrait être intéressante pour que les professeurs puissent faire une requête reverse DNS pour pouvoir vérifier rapidement à quel groupe appartient tel VPS 


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  
`named.conf`

`m1-4.zone`

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 
1. `dig @localhost google.com`
2. `dig @localhost www.m1-4.ephec-ti.be`

- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  
Le serveur DNS fait name server autoritaire sur le domaine de notre VPS mais ne fait pas office de résolveur donc il ne nous permet pas de faire des requêtes DNS en dehors de notre zone

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 
## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 
  
`Dockerfile`

```aaa ```

`compose.yaml`

```à compléter```

- Comment avez-vous validé votre image ? 
Le docker compose up s'est effectué sans soucis et nous avons effectué les commandes suivantes :  
1. `dig @localhost google.com`
2. `dig @localhost www.m1-4.ephec-ti.be`

## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente

```mettre les RR de m1-4.zone```

- Montrez via des screenshots que la délégation fonctionne.  

Pour vérifier que la délégation fonctionne, nous faisons un `dig @ns110.ovh.net www.m1-4.ephec-ti.be`  
ce qui donne :  
```montrer le screen```

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
- Expliquez avec vos mots ce que signifie chaque test
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
Nous devons faire une modification dans le fichier de configuration du DNS en ajoutant :  
```inline-signing yes; dnssec-policy default;```

- Après redémarrage de votre serveur, quels changements observez-vous? 
En faisant cette commande : `dig +dnssec @localhost www.m1-4.ephec-ti.be`  
Voici la réponse : 
```à compléter```

## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
Pour pouvoir commencer la création du record DS, il nous faut trouver la KSK
`ls /var/cache/bind`  
Voici le fichier où se trouve la KSK :  
```Km1-4.ephec-ti.be.+013+06275.key ```

- Reproduisez ici votre record DS. 

```m1-4.ephec-ti.be. IN DS 6275 13 2 27C45914D395F9A55D6126F388A51ACB3603D9579E75253A43D24FB505C9222A```

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

Il s'agit de l'instruction :

`dnssec-validation`

qui spécifie si le résolveur doit valider les signatures ou non.

Il existe la commande :

`trusted-keys`

Avec laquelle on peut spécifier les clés de confiance à Bind.

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  



