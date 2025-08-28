# Sécurisation du service mail pour m1-4.ephec-ti.be

## 1. Initialisation de l'environnement
```bash
# Création d'une structure organisée pour les fichiers de configuration
mkdir -p ~/mail-secure/docker-data/dms/{mail-data,mail-state,mail-logs,config}
cd ~/mail-secure
```

---

## 2. Configuration DNS pour le service mail

### 2.1. Mise à jour de la zone DNS
```bash
cat > ~/dns-public/zone/m1-4.zone << 'EOF'
; Zone file for m1-4.ephec-ti.be
$TTL 86400      ; 1 day
@       IN      SOA     ns.m1-4.ephec-ti.be. admin@m1-4.ephec-ti.be. (
                        2025082801      ; serial (YYYYMMDD + version)
                        21600           ; refresh (6h)
                        3600            ; retry (1h)
                        1209600         ; expire (14d)
                        3600            ; minimum (1h)
                        )
; Serveurs de noms
@       IN      NS      ns.m1-4.ephec-ti.be.

; Enregistrements A
@       IN      A       54.36.181.87
ns      IN      A       54.36.181.87
www     IN      A       54.36.181.87
mail    IN      A       54.36.181.87
blog    IN      A       54.36.181.87

; Challenge Let's Encrypt
_acme-challenge IN TXT "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"

; Enregistrement MX
@       IN      MX      10 mail.m1-4.ephec-ti.be.

; Enregistrement SPF
@       IN      TXT     "v=spf1 mx ip4:54.36.181.87 -all"

; Enregistrement DKIM
mail._domainkey IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
          "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEApG7+xxF82M3Exxxxx..."
          "xxxxxxxFinCléPubliqueDKIMxxxxxx" )

; Enregistrement DMARC
_dmarc  IN      TXT     "v=DMARC1; p=quarantine; sp=quarantine; adkim=s; aspf=s; pct=100; fo=1; rf=afrf; ri=86400; rua=mailto:postmaster@m1-4.ephec-ti.be; ruf=mailto:postmaster@m1-4.ephec-ti.be"

; Enregistrements CAA
@       IN      CAA     0 issue "letsencrypt.org"
@       IN      CAA     0 issuewild "letsencrypt.org"
@       IN      CAA     0 iodef "mailto:admin@m1-4.ephec-ti.be"

; Enregistrements TXT
@       IN      TXT     "v=TLSRPTv1; rua=mailto:admin@m1-4.ephec-ti.be"
EOF
```

```bash
cd ~/dns-public
docker restart dns

dig @localhost mail.m1-4.ephec-ti.be
dig @localhost MX m1-4.ephec-ti.be
dig @localhost TXT m1-4.ephec-ti.be
```

### 2.2. Configuration du PTR record
Le PTR doit être configuré via le fournisseur du VPS (OVH).  

**Exemple d’email :**
```
Objet : Demande de configuration PTR pour le serveur mail

Bonjour,

Dans le cadre du projet, je souhaite configurer le PTR record pour mon serveur mail.
Voici les informations nécessaires :

- Identifiant DNS du VPS : 0356fc47
- Adresse IP : 54.36.181.86
- Nom souhaité pour le PTR : mail.m1-4.ephec-ti.be

Merci de votre aide.

Cordialement,
[Votre nom]
```

---

## 3. Mise en place du serveur mail

### 3.1. Récupération des fichiers
```bash
cd ~/mail-secure
wget https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master/setup.sh
chmod +x setup.sh
```

### 3.2. Configuration `compose.yaml`
```yaml
services:
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    container_name: mailserver
    hostname: mail.m1-4.ephec-ti.be
    env_file: mailserver.env
    ports:
      - "25:25"
      - "143:143"
      - "465:465"
      - "587:587"
      - "993:993"
    volumes:
      - ./docker-data/dms/mail-data/:/var/mail/
      - ./docker-data/dms/mail-state/:/var/mail-state/
      - ./docker-data/dms/mail-logs/:/var/log/mail/
      - ./docker-data/dms/config/:/tmp/docker-mailserver/
      - /etc/localtime:/etc/localtime:ro
      - web-secure_letsencrypt:/etc/letsencrypt:ro
    restart: always
    stop_grace_period: 1m
    healthcheck:
      test: "ss --listening --tcp | grep -P 'LISTEN.+:smtp' || exit 1"
      timeout: 3s
      retries: 0

volumes:
  web-secure_letsencrypt:
    external: true
```

### 3.3. Configuration `mailserver.env`
```bash
cat > mailserver.env << 'EOF'
OVERRIDE_HOSTNAME=mail.m1-4.ephec-ti.be
POSTMASTER_ADDRESS=postmaster@m1-4.ephec-ti.be
LOG_LEVEL=info
PERMIT_DOCKER=none
TZ=Europe/Brussels
ENABLE_UPDATE_CHECK=1

SPOOF_PROTECTION=1
ENABLE_SRS=1

ENABLE_OPENDKIM=1
ENABLE_OPENDMARC=1
ENABLE_POLICYD_SPF=1

ENABLE_IMAP=1
ENABLE_POP3=0
ENABLE_CLAMAV=0
ENABLE_AMAVIS=1
SMTP_ONLY=0

SSL_TYPE=letsencrypt
SSL_CERT_PATH=/etc/letsencrypt/live/m1-4.ephec-ti.be/fullchain.pem
SSL_KEY_PATH=/etc/letsencrypt/live/m1-4.ephec-ti.be/privkey.pem
TLS_LEVEL=modern

POSTSCREEN_ACTION=enforce

ENABLE_SPAMASSASSIN=1
SPAMASSASSIN_SPAM_TO_INBOX=1
MOVE_SPAM_TO_JUNK=1
MARK_SPAM_AS_READ=0
SA_TAG=2.0
SA_TAG2=6.31
SA_KILL=10.0

ENABLE_QUOTAS=1
POSTFIX_MESSAGE_SIZE_LIMIT=15728640

ENABLE_FAIL2BAN=1
FAIL2BAN_BLOCKTYPE=drop

POSTFIX_REJECT_UNKNOWN_CLIENT_HOSTNAME=1

POSTFIX_INET_PROTOCOLS=all
DOVECOT_INET_PROTOCOLS=all
EOF
```

### 3.4. Démarrage du serveur
```bash
docker compose up -d
docker logs -f mailserver
```

### 3.5. Création des comptes
```bash
./setup.sh email add admin@m1-4.ephec-ti.be
./setup.sh email add test@m1-4.ephec-ti.be
./setup.sh alias add postmaster@m1-4.ephec-ti.be admin@m1-4.ephec-ti.be
./setup.sh email list
```

---

## 4. Sécurisation du service mail

### 4.1. Génération DKIM
```bash
./setup.sh config dkim
ls -la docker-data/dms/config/opendkim/keys/m1-4.ephec-ti.be/
cat docker-data/dms/config/opendkim/keys/m1-4.ephec-ti.be/mail.txt
```

### 4.2. Authentification du domaine
- SPF : `v=spf1 mx ip4:54.36.181.87 -all`
- DKIM : clé publique ajoutée dans DNS
- DMARC : `v=DMARC1; p=quarantine; sp=quarantine; adkim=s; aspf=s; ...`

```bash
dig @localhost TXT m1-4.ephec-ti.be | grep "v=spf1"
dig @localhost TXT mail._domainkey.m1-4.ephec-ti.be | grep "v=DKIM1"
dig @localhost TXT _dmarc.m1-4.ephec-ti.be | grep "v=DMARC1"
```

### 4.3. Test SpamAssassin
```
XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X
```

### 4.4. Vérification TLS
```bash
openssl s_client -connect mail.m1-4.ephec-ti.be:465 -servername mail.m1-4.ephec-ti.be </dev/null | grep -A 2 "issuer\|subject"
openssl s_client -connect mail.m1-4.ephec-ti.be:993 -servername mail.m1-4.ephec-ti.be </dev/null | grep -A 2 "issuer\|subject"
nmap --script ssl-enum-ciphers -p 465,993 mail.m1-4.ephec-ti.be
```

---

## 5. Tests et vérifications

### 5.1. MXToolbox
- SPF Lookup  
- DKIM Lookup  
- DMARC Lookup  
- Blacklist Check  

### 5.2. DKIMValidator
- Envoyer un mail de test sur [dkimvalidator.com](https://dkimvalidator.com/)  

### 5.3. Client mail
- IMAP : `mail.m1-4.ephec-ti.be`, port `993`, SSL/TLS  
- SMTP : `mail.m1-4.ephec-ti.be`, port `465`, SSL/TLS  

Tests :  
- Envoi interne : `admin@m1-4.ephec-ti.be` → `test@m1-4.ephec-ti.be`  
- Envoi externe : Gmail / Outlook  
- Réception externe  

```bash
docker logs -f mailserver
```
