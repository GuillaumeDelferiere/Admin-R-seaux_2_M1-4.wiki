# # TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  Delferiere Guillaume, Jones Cian
Date de réalisation : ....................................

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  

    .
    ├── services
    │   ├── bind
    │   │   └── named.conf
    │   │   └── m1-4.zone
    │   └── compose.yaml
    │   └── Dockerfile

Chaque sous-dossier de services nous servira à contenir les fichiers de configuration pour construire le conteneur correspondant

**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ?  

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
Nous avons décidé d'employer un Bind Mount qui reliera le dossier `./services/bind` du VPS au dossier `/etc/bind` du conteneur.

### Nom de domaine 

`m1-4.ephec-ti.be`
## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Quand on lance le conteneur, on obtient l'erreur suivante : 

    Error response from daemon: driver failed programming external connectivity on endpoint bind 
    (986bd7998844cae8cdb21b932aeb72b18e00c300565d2ee569c27d26a9973538): failed to bind host port for 0.0.0.0:53:172.18.0.2:53/tcp: address already in 
    use

Cette erreur nous indique qu'un service est déjà à l'écoute sur le port 53. Ce service est le suivant : `systemd-resolved`
Nous l'arrêtons à l'aide la commande suivante : 

    sudo systemctl disable systemd-resolved.service
    sudo systemctl stop systemd-resolved.service

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.
Lorsque nous faisons un `dig`, nous pouvons observer la ligne `SERVER: ::1#53(localhost) (UDP)`
Ceci indique que le serveur qui a récupéré la réponse est bien la machine locale et donc que le conteneur fait office de résolveur.

### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 
1. `recursion no;` et `allow-query-cache {none;};` : interdiction de la récursion et de la mise en cache
2. `allow-query {any;};` : requêtes acceptées depuis tout l'Internet
3. Définition du serveur en tant que maître de la zone, en lui indiquant le fichier de zone à utiliser : `type master;` pour indiquer qu'il est autoritaire sur la zone, `file "/etc/bind/m1-4.zone";` pour indiquer le fichier de zone, et `allow-transfer { none; };` pour empêcher les transferts de zones.

- Pourquoi interdit-on la récursion ? 

Le serveur n'est pas un résolveur donc il ne doit pas répondre aux requêtes récursives

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  
Ce n'est pas obligatoire mais possible pour que les professeurs puissent faire une requête inverse DNS pour savoir à quel groupe appartient quel VPS


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.
 
`named.conf`

    options {
        directory "/var/cache/bind";
        version "not currently available";
        allow-query { any; };
        allow-query-cache { none; };
        recursion no;
        listen-on-v6 { none; };  # Désactive IPv6 si inutile
    };

    zone "m1-4.ephec-ti.be." {  # Notez le changement de nom ici
        type master;
        file "/etc/bind/m1-4.zone";  
        allow-transfer { none; };
    };

`m1-4.zone`

    $ORIGIN m1-4.ephec-ti.be.  # Doit correspondre à la zone déclarée
    $TTL 86400

    @    IN    SOA    ns.m1-4.ephec-ti.be. admin.m1-4.ephec-ti.be. (
                    2025032001 ; Serial
                    21600      ; Refresh
                    3600       ; Retry
                    604800     ; Expire
                    86400      ; Minimum TTL
    )

    ; Enregistrements NS et A
    @       IN    NS    ns.m1-4.ephec-ti.be.

    ; Enregistrements A
    ns      IN    A     54.36.181.86
    www     IN    A     54.36.181.86
    mail    IN    A     54.36.181.86

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 

`dig @localhost www.google.com` 
`;; WARNING: recursion requested but not available`

Ce message de warning est normal car nous n'avons pas accepté les requêtes récursives sur notre serveur

- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  
- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 

## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile.
 
`Dockerfile`

    FROM ubuntu/bind9:latest

    COPY bind/named.conf /etc/bind/named.conf
    COPY bind/m1-4.zone /etc/bind/m1-4.zone

    RUN chown -R bind:bind /etc/bind /var/cache/bind && \
        chmod 644 /etc/bind/named.conf /etc/bind/m1-4.zone

    CMD ["/usr/sbin/named", "-g", "-u", "bind"]

`compose.yaml`

    version: "3.8"

    services:
      bind:
        build: .
        container_name: bind
        ports:
          - "53:53/udp"
          - "53:53/tcp"
        volumes:
          - ./bind/named.conf:/etc/bind/named.conf:ro
          - ./bind/m1-4.zone:/etc/bind/m1-4.zone:ro
          - bind_cache:/var/cache/bind
        restart: unless-stopped

     volumes:
      bind_cache:

- Comment avez-vous validé votre image ? 

Pour valider le bon fonctionnement, nous avons lancé les commandes suivantes : 
`docker compose up -d --build` : cette commande nous a permis de boot le docker compose 

`dig @localhost www.google.com`
`dig @localhost www.m1-4.ephec-ti.be`

Les résultats de ces dig ont renvoyés les réponses attendues
## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente

`m1-4    IN  NS ns.m1-4.ephec-ti.be`

`ns.m1-4 IN  A  54.36.181.86`

- Montrez via des screenshots que la délégation fonctionne.  

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
- Expliquez avec vos mots ce que signifie chaque test
- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
- Après redémarrage de votre serveur, quels changements observez-vous? 
## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
- Reproduisez ici votre record DS. 

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  