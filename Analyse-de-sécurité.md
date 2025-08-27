# Analyse de sécurité 

-----
## 1. Introduction
Dans le cadre du cours d'Administration Systèmes et Réseaux II, nous avons déployé plusieurs services sur nos VPS pour l'entreprise WoodyToys. Pour cette analyse de sécurité nous allons donc évaluer la sécurité de l'ensemble des services que nous avons mis en place.

Lors de cette analyse nous allons nous pencher sur les éléments suivants :

- Les hôtes Docker (VPS)
- Le service DNS
- Le service Web
- Le service Mail
Dans cette analyse nous allons donc identifier les menaces potentielles, évaluer les risques de ces menaces, et proposer des contre-mesures adaptées.

## 2. Schéma réseau

<img width="776" height="711" alt="Capture d'écran 2025-08-28 004303" src="https://github.com/user-attachments/assets/849ea870-cf82-418f-ad3d-c6085ec80df5" />


### Nos choix techniques et leurs raisons
##### Isolation de la base de donnée
Notre base de données fonctionne dans un réseau Docker spécifique et n'est accessible que depuis le service PHP. Cette mesure nous permet de renforcer la sécurité car si notre serveur web est compromis, un attaquant ne pourra pas accéder directement à la base de données. En plus de cette mesure, l'utilisateur de la base de données possède des droits limités ce qui renforce la sécurité. 

##### Séparation des services web
Notre service Nginx (web) et le service PHP sont gérés de manière séparée. Cette organisation permet d'appliquer des règles de sécurité adaptées à chaque service mais aussi de faciliter la maintenance.  
Notre service web Nginx, exposé à Internet, bénéficie de restrictions strictes. Notre service PHP quant à lui, reste protégé dans un environnement plus stricte car il communique avec notre base de données.

##### Rôle du deuxième serveur
Le deuxième vps sert de serveur de secours et de renfort en ajoutant de la capacité si nous avons besoin mais aussi de tester des modifications avant de les appliquer à l'entièreté de la structure.  
Cette flexibilité est très importante car elle nous permet de garantir la fiabilité du service tout en permettant de continuer à améliorer le système.

Cette organisation nous permet d'améliorer la sécurité sans pour autant nuire à la disponibilité de nos services. Cette structure permet à Woodytoys de rester performant et résistant face aux différents risques.

## 3. Identification des biens
### 3.1 Biens physiques et matériels
Notre infrastructure se constitue de 2 serveurs VPS hébergés chez OVH. Ces VPS, bien que virtuel représentent la base matérielle de nos systèmes dont la sécurité physique est assuré par OVH bien que nous soyons responsables de leurs bonnes configurations et gestion.  

L'infrastructure réseau comprend les routeurs, les équipements et les connexions qui permettent les échanges entre nos serveurs et l'extérieur. Cette infrastructure est gérée par OVH et un incident sur ces équipements aurait des conséquences sur l'ensemble de nos services.

### 3.2 Biens logiques
#### 3.2.1 Systèmes et services
Nos services reposent sur l'OS Debian. À partir de cela, nous utilisons BIND9 pour le service DNS, NGINX et PHP pour le service web, MariaDB pour la gestion des bases de données ainsi que Docker-mailserver pour le service mail.  

La gestion de ces services se fait via Docker-Engine ce qui facilite le déploiement et la maintenance.  
Concernant la sécurité, nous utilisons le pare-feu UFW et l'outil Fail2Ban qui nous permet de bloquer automatiquement les tentatives d'intrusions répétées.

Une protection globale est nécessaire car nos composants étant interdépendants, une défaillance peut en entraîner d'autres.

#### 3.2.2 Données
Notre infrastructure différents types de données importantes : zones DNS et clés DNSSEC, contenus du site web et du blog, informations des bases de données produits, emails, certificats et clés de sécurité, fichiers de configuration, journaux système et sauvegardes régulières.  
Ces données, selon leurs niveaux de sensibilités et d'importance pour nos services, demande une attention particulière.

#### Biens immatériels
Notre infrastructure soutient aussi des biens immatériels importants notamment la réputation de l'entreprise qui est liée à la fiabilité de nos services. En effet, la confiance des clients peut être mise à mal en cas de fuite de données ou d'indisponibilité de services prolongées. La disponibilité continue de nos services est primordial pour le bon fonctionnement de l'entreprise.  
Le respect de règles, comme le RGPD, est également essentiel pour éviter toute sanction possible.

## 4. Vulnérabilité et menaces
### 4.1 VPS et Docker
#### 4.1.1 Confidentialité
- Accès SSH mal configuré (authentification par mot de passe)
- Vulnérabilité du daemon Docker
- Fuite de secrets Docker et variables d'environnement

#### 4.1.2 Disponibilité
- Problèmes de réseau Docker
- Défaillance matérielles OVH
- Ressources insuffisantes (CPU, RAM, disque)
- Attaques DDoS

#### 4.1.3 Intégrité
- Images Docker non fiables ou non vérifiées
- Systèmes non mis à jour
- Configuration système non protégées

### 4.2 Service DNS
#### 4.2.1 Confidentialité
- Fuites d'informations dans les enregistrements
- Transferts de zone non autorisés

#### 4.2.2 Disponibilité
- Défaillance de synchronisation entre primaire et secondaire
- Expiration des signatures DNSSEC
- Attaques DoS sur le service DNS

#### 4.2.3 Intégrité
- Compromission des clés DNSSEC
- DNS cache poisoning
- Modification non autorisée des zones DNS

### 4.3 Service Web
#### 4.3.1 Confidentialité
- Certificats TLS mal configurés
- Accès non autorisé à la base de données
- Fuites de données via les erreurs ou les en-têtes

#### 4.3.2 Disponibilité
- Problèmes de mise à l'échelle lors de pics de trafic
- Attaques DDoS
- Épuisement des ressources

#### 4.3.3 Intégrité
- Vulnérabilité XSS et CSRF
- Injections SQL
- Problèmes de renouvellement des certificats

### 4.4 Service mail
#### 4.4.1 Confidentialité
- Fuites d'informations dans les en-têtes
- Accès non autorisé aux comptes
- Interception d'email non chiffrés

#### 4.4.2 Disponibilité
- Blacklistages des IPs
- Problèmes de persistance des données dans Docker
- Saturation par spam

#### 4.4.3 Intégrité
- Configuration incorrecte SPF/DKIM/DMARC
- Altération des massages en transit
- Usurpation d'identité

### 4.3 Docker Swarm
#### Risques principaux
- Problèmes de failover entre noeuds
- Perte de quorum entre managers
- Exposition des tokens d'authentification
- Échec de déploiements des mises à jour

## 5. Analyse des risques 
| Menace                              | Probabilité | Impact | Estimation du risque | Contre-mesure                                      |
|-------------------------------------|-------------|--------|----------------------|---------------------------------------------------|
| Accès au VPS pas autorisé           | Moyenne     | Fort   | Fort                 | Sécurisation de l'accès SSH                       |
| Exploitation d'une faille de sécurité | Forte       | Fort   | Fort                 | Sécurisation du système avec un pare-feu et Fail2Ban |
| Attaques DDoS                       | Moyenne     | Moyen  | Fort                 | Firewall, fail2ban                                |
| Panne matérielle                    | Faible      | Fort   | Moyen                | Backups réguliers                                 |
| Service DNS indisponible            | Moyenne     | Moyen  | Moyen                | Sauvegarde des fichiers de configuration DNS            |
| Fuite des données web               | Forte       | Moyen  | Moyen                | Chiffrement (SSL/TLS)                             |
| Injections SQL                      | Moyenne     | Faible | Moyenne              | Filtrage des entrées                              |
| Service web indisponible            | Moyenne     | Moyen  | Moyen                | Monitoring                                        |
| Interception d'email                | Moyenne     | Faible | Faible               | TLS                                               |
| Usurpation d'identité par mail      | Moyenne     | Moyenne| Moyenne              | SPF, DKIM et DMARC                                |
| Service mail indisponible           | Moyenne     | Faible | Faible               | Monitoring mail                                   |


## 6. Contre-mesures
### 6.1 Sécurisation de l'accès SSH
Il est important de sécuriser l'accès SSH afin de contrer les menaces liées à l'accès non autorisé aux VPS. Pour cela, nous avons implémenté différentes mesures notamment la désactivation de la connexion SSH en root et le changement du port SSH qui est utilisé par défaut.

Concernant les contre-mesures utiles futures, nous avons pensé à l'identification par clé SSH ainsi qu'à l'utilisation d'un bastion host pour accéder aux serveurs de manière plus sécurisée.

### 6.2 Sécurisation du système avec UFW et Fail2Ban
Nous avons configuré un pare-feu UFW et activé les mises à jours automatique des systèmes pour contre les menaces liées à l'exploitation des failles de sécurités.  
Nous avons aussi installé Fail2Ban afin de contrer les attaques par brute force.  
Ces mesures nous permettent aussi de contrer d'éventuelles attaques DDoS

Concernant les contre-mesures utiles futures, nous avons pensé à effectuer régulièrement une analyse des fichiers logs afin de pouvoir détecter des comportements inhabituels, des tentatives d'intrusion ou des erreurs.

### 6.3 Backups régulier
Afin de limiter les dégâts en cas de perte du matériel, nous effectuons des sauvegardes régulières de la base de données.  

Concernant les contre-mesures utiles futures, nous avions pensé à répliquer chaque service sur chaque VPS afin de pouvoir garantir un service continu si le VPS principal tombait en panne. Il serait également utile de sauvegarder les fichiers Docker afin de pouvoir recréer l'entièreté du réseau de manière rapide et facile.

### 6.4 Sauvegarde des fichiers de configuration DNS
Nous avons sauvegardé les fichiers de configuration liés au serveur DNS afin de pouvoir remettre en place le DNS rapidement et facilement

Concernant les contre-mesures futures, nous avons pensé à implémenter un DNS secondaire sur un autre VPS afin de pouvoir maintenir le service DNS même si celui-ci venait à ne plus fonctionner sur le premier VPS

### 6.5 Chiffrement (SSL/TLS)
Nous utilisons un certificat SSL/TLS Let's Encrypt qui va permettre le chiffrement des communications entre le client et le serveur. Cette mesure permet d'empêcher la modification ou l'interception des données par n'importe qui. En plus de cette mesure, nous utilisons le protocole HTTPS qui va permettre de protéger les échanges de données entre le navigateur web et le serveur web.

### 6.6 Filtrage des entrées
Le filtrage des entrées est la principale sécurité pour se protéger des attaques utilisant les injections SQL. Cette mesure va nous permettre d'éviter que du code SQL malveillant soit injecté dans un formulaire ou une URL. 

Une autre mesure que nous avons prise est de limiter les droits d'accès aux utilisateurs qui interagissent avec la base de données. Seuls les utilisateurs autorisés peuvent donc interagir avec la base de données en leur donnant des droits limités.

### 6.7 Monitoring web et monitoring mail
Le monitoring d'un service consiste d'un système de surveillance comme Prometheus qui va nous informer lors d'une panne ou d'une anomalie. Il est donc intéressant de mettre en place un système de monitoring sur le service web et le service mail.

### 6.8 TLS
Afin de sécuriser les échanges d'emails, il est important d'implémenter TLS qui va permettre de chiffrer ces échanges. Les données seront donc chiffrées pendant le transport et ne pourront pas être lues ou modifier bien qu'étant interceptées.

### 6.9 SPF, DKIM, DMARC
- SPF (Sender Policy Framework) : spécifie quels serveurs sont autorisés à envoyer des mails pour notre nom de domaine
- DKIM (DomainKeys Identified Mail) : fait en sorte que chaque mail envoyé est signé avec une signature sécurisée. Le serveur mail de destination peut vérifier cette signature pour s'assurer que le message n'a pas été modifié et qu'il vient bien de notre domaine
- DMARC (Domain-based Message Authentification Reporting & Conformance) : permet de dire aux autres serveurs comment gérer les emails suspects (ex : mettre dans les spams, les accepter ou les rejeter). Permet aussi de combiner SPF et DKIM pour plus de sécurité

### Validation et suivi des contre-mesures
- Vérification du fonctionnement du Fail2Ban : nous avons tentés plusieurs connexions ratées et grâce au Fail2Ban, l'ip a été bannie. Nous avons aussi vérifié que seul les ports nécessaires étaient ouverts dans la configuration du pare-feu
- Vérification SPF, DKIM et DMARC : nous avons utilisé des outils comme dkimvalidator et mxtoolbox pour vérifier qu'ils fonctionnent correctement.
- Vérification SSL/TLS : il suffit d'aller sur le site web et de vérifier que la connexion est bien en HTTPS et non plus en HTTP. Il faut surveiller régulièrement la date d'expiration de ces certificats pour les renouveler à temps. 

Sur le long terme, il est nécessaire de vérifier ces contre-mesures régulièrement notamment les certificats ou les backups pour vérifier que ces mesures soient toujours utilisables.

## 7. Gestion des risques résiduels
### 7.2 Procédures de réaction  

#### 7.2.1 Plan d’intervention en cas d’incident (IRP)  
Pour l’ensemble de nos VPS et services (DNS, Web, Mail), nous prévoyons de mettre en place des procédures documentées décrivant en détail les étapes à suivre en cas d’incident.  
Ces procédures incluront notamment :  
- une liste des personnes à contacter selon la gravité et la nature du problème,  
- les démarches précises à effectuer pour chaque type d’incident.  

Afin de garantir l’efficacité de ce plan, des sessions de formation et de sensibilisation obligatoires seront organisées tous les six mois.  

#### 7.2.2 Analyse et remédiation  
En cas d’incident, une analyse systématique sera réalisée pour identifier la cause et mesurer l’ampleur de l’impact.  
Les incidents feront l’objet d’une documentation détaillée, permettant de conserver un retour d’expérience et d’améliorer en continu nos procédures de sécurité.  

---

### 7.3 Procédures de récupération  

#### 7.3.1 Restauration des données  
Concernant nos VPS :  
- Le **RPO (Recovery Point Objective)** est fixé à un maximum de 12 heures, en tenant compte du fait que notre projet est académique et que nos disponibilités sont limitées.  
- Des procédures de restauration documentées seront établies pour la base de données.  
- Une vérification systématique de l’intégrité des données restaurées sera effectuée afin de garantir leur fiabilité.  

#### 7.3.2 Réactivation des services  
Pour les services (DNS, Web, Mail) :  
- Le **RTO (Recovery Time Objective)** est fixé à un maximum de 2 heures. La reprise du DNS sera facilitée par la présence d’un serveur secondaire déjà configuré.  
- La remise en ligne se fera via des procédures de redémarrage progressif des services.  
- Une validation des fonctionnalités sera réalisée avant la remise en production.  

#### 7.3.3 Communication de crise  
Un plan de communication, interne et externe, sera défini afin de gérer efficacement les situations de crise et d’éviter tout mouvement de panique.  
Ce plan sera accompagné de procédures documentées précisant les étapes de communication à suivre en cas d’incident.  

### 8. Amélioration continue  
Afin de maintenir durablement un niveau de sécurité adéquat, la mise en place d’un processus d’amélioration continue est indispensable.  

#### 8.1 Veille technologique  
Pour l’ensemble de nos VPS et services (DNS, Web, Mail), nous prévoyons d’assurer :  
- un suivi régulier des vulnérabilités et correctifs liés aux logiciels utilisés,  
- une surveillance des nouvelles menaces émergentes,  
- une consultation continue de la documentation relative aux technologies existantes et nouvelles,  
afin de garantir que nos systèmes restent constamment à jour et protégés.  

#### 8.2 Tests et audits réguliers  
Nous envisageons la mise en place de :  
- **audits de configuration** tous les six mois,  
- **tests automatisés de restauration des sauvegardes** tous les trois mois,  
- **exercices de simulation d’incident** de manière périodique.  

Ces actions permettront d’évaluer l’efficacité des systèmes de sécurité, de détecter d’éventuelles failles et de renforcer notre préparation face aux pannes et incidents.  

#### 8.3 Révision de la politique de sécurité  
Nous prévoyons :  
- des réunions de suivi des exigences de sécurité tous les six mois,  
- une réévaluation systématique des risques à chaque changement majeur d’infrastructure,  
- une adaptation des contre-mesures en fonction de l’évolution des menaces.  

Cette approche garantit que la politique de sécurité reste cohérente et adaptée aux besoins.  

#### 8.4 Documentation et formation  
Pour nos VPS et services, nous mettrons en place :  
- une mise à jour régulière des procédures et documentations,  
- des formations continues pour les administrateurs système,  
- des actions de sensibilisation auprès des utilisateurs afin de promouvoir les bonnes pratiques de sécurité.  

## 9. Conclusion
Cette analyse nous a permis d'identifier les principales vulnérabilités et menaces pesant sur une infrastructure réseau tel que celle de Woodytoys hébergeant les services DNS, Web et Mail en cluster Swarm. Nous avons mis en place plusieurs contre-mesures selon les priorités de risque tel quel le pare-feu UFW, Fail2Ban, chiffrement TLS, etc...

Pour limiter l’impact des risques résiduels, nous prévoyons la mise en place de procédures de **détection**, de **réaction** et de **récupération**, accompagnées d’objectifs clairement définis en termes de RPO et de RTO.  

En parallèle, des actions d’amélioration continue seront menées à travers une **veille technologique** active et des **audits réguliers** afin de renforcer en permanence notre posture de sécurité.  

La sécurité étant un processus en constante évolution, cette approche proactive nous permettra d’adapter nos défenses aux nouvelles menaces et de garantir la **résilience de l’infrastructure WoodyToys**.  


