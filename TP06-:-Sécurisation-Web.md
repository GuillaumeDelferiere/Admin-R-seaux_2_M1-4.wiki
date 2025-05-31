# TP6 : Sécurisation du service web public

Noms des auteurs :  Guillaume Delferiere Cian Jones
Date de réalisation : ....................................

# 2. Sécurisation serveur

Documentez et faites le point ici sur l'état de sécurisation de votre serveur.  

- Les mises à jour logicielles sont effectuées chaque semaine avec `sudo apt update && sudo apt upgrade`
- Les images des conteneurs sont fixes et non plus latest
- Seuls les ports utiles sont ouverts sur le vps  

![image](https://github.com/user-attachments/assets/a7cd651e-31a4-46fa-bcf3-5e406748ab94)



# 3. Sécurisation des données

## 3.1. Isolation de la base de données

- Documentez ici les modifications effectuées sur votre infrastructure pour isoler la base de données.  
Nous avons créé des sous-réseaux Docker pour isoler la base de données. Celle-ci est connectée au sous-réseau `db_net`. Le conteneur php est aussi connecté au sous-réseau `db_net` mais est aussi connecté au sous-réseau `dmznet` qui contient le conteneur `nginx` et `bind`

- Etablissez une procédure de validation de l'isolation de la base de données.  

Voici le résultat de la commande `ping` depuis le conteneur nginx 

![image](https://github.com/user-attachments/assets/74d64104-6990-4e7d-b1df-3bcdaa36dfa4)

On peut voir ici qu'il n'est pas possible de contacter la base de données ce qui prouve l'isolation de la DB. 

## 3.2. Configuration d'un utilisateur non privilégié

- Documentez les modifications effectuées

Un utilisateur non-privilégié a été créé dans la base de données lui donnant uniquement la possibilité de faire des `SELECT`.  
Le fichier `db.env` a été modifié pour que ce soit cet utilisateur qui fasse les requêtes provenant du web.

- Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB. 
## 3.3.  Backup de la DB

- Documentez la procédure de backup de votre base de données. 
- Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.    

## 3.4. Logs de la DB

- Documentez brièvement comment accéder aux logs de la DB. 

La commande `docker logs mariadb` va nous permettre d'accéder au logs du conteneur `mariadb`

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

 - Montrez par un screenshot la mise en place de votre certificat auto-signé.  

{: .question }
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.  

Le navigateur nous signale que le certificat n'est pas digne de confiance car il a été auto-signé. L'autorité qui a signé le certificat (le même serveur qui expose ses services web) n'est pas vérifiée.

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle.  

    http {
        server {
            listen 80;
            server_name www.m1-4.ephec-ti.be;
            return 301 https://www.m1-4.ephec-ti.be;
        }
        server {
            listen 443 ssl;
            ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
            ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
            server_name www.m149.ephec-ti.be;
            index index.html;
            root /var/www/html/www;
            location ~* \.php$ {
                    fastcgi_pass php:9000;
                    include fastcgi_params;
                    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            }
        }
    }

![image](https://github.com/user-attachments/assets/f9317a1c-a81c-406a-a371-5184375c00f4)


## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  

{: .question}
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 
	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 
	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?

On peut retrouver les challenges ACME en utilisant la commande `cat /var/log/letsencrypt/letsencrypt.log | grep -i --after 20 challenges` qui va filtrer les logs

      "challenges": [
        {
          "type": "dns-01",
          "url": "https://acme-v02.api.letsencrypt.org/acme/chall/2357957887/527850809377/YeL0OA",
          "status": "pending",
          "token": "0By5M-YrKB5Svu9Z8HY0TQiU2_VZAJEWVfEq9VFWbXc"
        },
        {
          "type": "tls-alpn-01",
          "url": "https://acme-v02.api.letsencrypt.org/acme/chall/2357957887/527850809377/8Dae1A",
          "status": "pending",
          "token": "0By5M-YrKB5Svu9Z8HY0TQiU2_VZAJEWVfEq9VFWbXc"
        },
        {
          "type": "http-01",
          "url": "https://acme-v02.api.letsencrypt.org/acme/chall/2357957887/527850809377/VWSF4A",
          "status": "pending",
          "token": "0By5M-YrKB5Svu9Z8HY0TQiU2_VZAJEWVfEq9VFWbXc"
        }
      ]
    }

>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 

Les certificats sont gérés par `certbot` qu'on peut voir avec les lignes suivantes : 

    ssl_certificate /etc/letsencrypt/live/www.m1-4.ephec-ti.be/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/www.m1-4.ephec-ti.be/privkey.pem; # managed by Certbot

>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur

![image](https://github.com/user-attachments/assets/546f8d3c-3949-4bb8-9fc0-1ef367376715)

>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 
>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ? 

Le virtual host `blog` n'est pas certifié HTTPS mais nous pouvons simplement généré un second certificat pour le nom `blog`



## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 