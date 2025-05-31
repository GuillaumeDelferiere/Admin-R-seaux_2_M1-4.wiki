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

    http local {
            endpoints { "/dns-query"; };
    };

    options {
            directory "/var/cache/bind";
        version "not currently available";
        allow-query { any; };
        allow-query-cache { none; };
        recursion no;
    };

    zone "m1-4.ephec-ti.be." {
        type master;
        file "/etc/bind/m1-4.zone";
        allow-transfer {
            none;
        };
        inline-signing yes;
        dnssec-policy default;
    };


`m1-4.zone`

    $ORIGIN m1-4.ephec-ti.be.
    $TTL 86400

    @    IN    SOA    ns    admin.m1-4.ephec-ti.be (
                    2025032001 ; serial
                    21600 ; refresh
                    3600 ; retry
                    604800 ; expire
                    86400 ; min TTL
    )
        IN    NS    ns
    ns    IN    A    54.36.181.86
    www    IN    A    54.36.181.86
    blog   IN    CNAME    www.m1-4.ephec-ti.be.

    @       IN  MX 10 mail.m1-4.ephec-ti.be.
    mail    IN  A      54.36.181.86

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées?   
1. `dig @localhost google.com`

`WARNING: recursion requested but not available`

2. `dig @localhost www.m1-4.ephec-ti.be`

`www.m1-4.ephec-ti.be.   86400   IN      A       54.36.181.86`

- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  
Le serveur DNS fait name server autoritaire sur le domaine de notre VPS mais ne fait pas office de résolveur donc il ne nous permet pas de faire des requêtes DNS en dehors de notre zone

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 
## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 
  
`Dockerfile`

    FROM ubuntu/bind9:latest

    COPY named.conf /etc/bind/named.conf
    COPY m1-4.zone /etc/bind/m1-4.zone

    RUN chown -R bind:bind /etc/bind/
    RUN mkdir -p /var/cache/bind
    RUN chown -R bind:bind /var/cache/bind

    CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"] 

`compose.yaml`

    services:
      bind:
        build:
          context: ./bind
          dockerfile: Dockerfile
        container_name: bind
        ports:
          - "53:53/udp"
          - "53:53/tcp"
        volumes:
          - bind_cache:/var/cache/bind

    volumes:
      bind_cache:

- Comment avez-vous validé votre image ? 
Le docker compose up s'est effectué sans soucis et nous avons effectué les commandes suivantes :  
1. `dig @localhost google.com`
2. `dig @localhost www.m1-4.ephec-ti.be`

## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente

    m1-4      IN  NS  ns.m1-4.ephec-ti.be.
    ns.m1-4   IN  A  54.36.181.86

- Montrez via des screenshots que la délégation fonctionne.  

Pour vérifier que la délégation fonctionne, nous faisons un `dig @ns110.ovh.net www.m1-4.ephec-ti.be`  
ce qui donne :  

![Capture d'écran 2025-05-31 144059](https://github.com/user-attachments/assets/b2156fcd-5a63-4668-81cd-6d6b18a2f758)


## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
![Capture d'écran 2025-05-31 141242](https://github.com/user-attachments/assets/dd51bd59-10fd-4a01-9121-4e04b5049e87)
![Capture d'écran 2025-05-31 141338](https://github.com/user-attachments/assets/bfd0afbb-6df6-465a-9328-3b2c26e2866d)
![Capture d'écran 2025-05-31 141348](https://github.com/user-attachments/assets/356e6c72-dfd0-4706-bfb3-bd50f9c0dc90)

- Expliquez avec vos mots ce que signifie chaque test
1. Test Système : Vérification de la version du zonemaster engine
2. Test Basique : Test pour savoir si le domaine a bien un domaine parent et un name server fonctionnel
3. Test Adresse : Check les entrées reverse DNS et vérifie que les adresses de name server sont bien routables
4. Test Connectivité : Vérifie que la connexion avec les names servers se font bien
5. Test Consistance : Vérifie la syntaxe et l'intégrité des RRs et autres données
6. Test DNSSEC : Vérifie les signatures, NSEC et différentes clés pour valider que DNSSEC fonctionne bien.  
le point du DS n'est pas bon car la gestion des records DS n'est pas prise en charge par la zone parente
7. Test Délégation : Vérifie la mise en place de la délégation à notre name server autoritaire
8. Test NameServer : Checking général du NS et vérifie la version du software
9. Test Syntaxe : Vérification de la syntaxe du nom de domaine, RNAME, MNAME
10. Test Zone : Vérifie les paramètres, refresh, retry, expire, minimum, maximum du SOA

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

![Capture d'écran 2025-05-31 144717](https://github.com/user-attachments/assets/651d3e38-6603-43e5-87b9-9e2db308949c)

## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS

Pour pouvoir commencer la création du record DS, il nous faut trouver la KSK
`ls /var/cache/bind`  

Voici le fichier où se trouve la KSK :  
```Km1-4.ephec-ti.be.+013+06275.key ```

- Reproduisez ici votre record DS. 

Nous générons le record DS avec cette commande `dnssec-dsfromkey /var/cache/bind/Km1-4.ephec-ti.be.+013+06275.key`

```m1-4.ephec-ti.be. IN DS 6275 13 2 27C45914D395F9A55D6126F388A51ACB3603D9579E75253A43D24FB505C9222A```

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 

`https://dnssec-analyzer.verisignlabs.com/m1-4.ephec-ti.be`

![Capture d'écran 2025-05-31 144908](https://github.com/user-attachments/assets/f189958b-3e6d-4ee6-9dd2-1d2111a4e51a)

`https://dnsviz.net/d/m1-4.ephec-ti.be/dnssec/`

![image](https://github.com/user-attachments/assets/5a4aebd1-a91d-4500-a8c5-6bc02a2c80c2)


Avec la commande `dig m1-4.ephec-ti.be +dnssec`
![image](https://github.com/user-attachments/assets/908bdd00-de7c-4db8-9060-6276780e5db0)

Et enfin la commande `dig DNSKEY m1-9.ephec-ti.be +short` qui nous renvoie la clé publique du DNS

`257 3 13 RE08T+fohJKxjyEwzKiiqO8inDH74NUcStCv+hYi+PiaMDOb7CCb85f0 nWtl7TRUsZOHpLT5tttmSozri401wA==`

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



