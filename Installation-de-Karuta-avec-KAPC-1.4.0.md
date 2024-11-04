- [Installation des services](#installation-des-services)
  - [0. Pré-requis](#0-pré-requis)
  - [1. Récupération des sources](#1-récupération-des-sources)
  - [2. Initialisation de la BDD](#2-initialisation-de-la-bdd)
    - [1ère façon: En se connectant à la BDD](#1ère-façon-en-se-connectant-à-la-bdd)
    - [2ème méthode: En exécutant uniquement des commandes shell](#2ème-méthode-en-exécutant-uniquement-des-commandes-shell)
    - [Ajout des comptes admin](#ajout-des-comptes-admin)
  - [3. Configuration des chemins de déploiement](#3-configuration-des-chemins-de-déploiement)
  - [4. Configuration de tomcat](#4-configuration-de-tomcat)
    - [Les contextes applicatifs](#les-contextes-applicatifs)
    - [Configurations complémentaires](#configurations-complémentaires)
  - [5. Paramétrage des applications karuta](#5-paramétrage-des-applications-karuta)
  - [6. Configuration du frontal](#6-configuration-du-frontal)
    - [Apache](#apache)
    - [HAproxy](#haproxy)
    - [NGINX](#nginx)
  - [7. Déploiement et lancement](#7-déploiement-et-lancement)
  - [8. Import des ZIPs](#8-import-des-zips)
- [Installation des zips dans Karuta](#installation-des-zips-dans-karuta)

## Installation des services

Cette installation a été enregistrée lors de précédents ateliers, vous pouvez suivre le déroulé en vidéo en vous référent à cette documentation car peut d'éléments changent.
* [Vidéo atelier installation Karuta + KAPC+ 1.3.5](https://videos.esup-portail.org/video/1353-avenirs-replay-webinaire-technique-karuta-kapc-135/)
* [Vidéo atelier installation Karuta + KAPC+ 1.3.0](https://videos.esup-portail.org/video/1269-avenirs-replay-webinaire-technique-karuta-kapc-130/)

### 0. Pré-requis
Vous devez disposer d'un serveur où installer les applicatifs + un SGBD (type mariadb) + un frontal (type apache/nginx/ha-proxy avec nom de domaine en https)

1. Accès à un serveur Linux où installer Karuta
2. paquet git et java 11 installé [temurin-11-jdk par exemple](https://blog.adoptium.net/2021/12/eclipse-temurin-linux-installers-available/)
3. Compte (login + mdp) et accès BDD configurés à partir du serveur Karuta (mariadb ou mysql antérieur à la version 8 car problématique)
   * `create database karuta;`
   * `grant all privileges on karuta.* to 'karutaTest'@'127.0.0.1' identified by 'XXXXXX';` # par exemple
   * vérifier l'accès depuis le serveur Karuta `mysql -h 127.0.0.1 -u karutaTest -p` # par exemple
4. Tuning de la conf du mariaDb, sous debian 11 créer le fichier `/etc/mysql/mariadb.conf.d/51-custom.cnf` 
```conf
[mariadb]
tmp_memory_table_size=2G
max_heap_table_size=2G
``` 
  Cela permet de corriger l'erreur `Error: 1114-HY000: The table 't_node_cache' is full ` et un freeze de l'interface durant quelques instants.

5. Adresse DNS pour service karuta + configuration frontal (Apache/HAProxy/Nginx) et éventuellement avoir configuré le proxy du service. [cf examples de configurations du frontal](#6-configuration-du-frontal)
6. Configuration du serveur CAS afin d'autoriser le service (avec le nom DNS et + selon règles interne)
7. Paramètres SMTP afin de configurer l'envoie de mails à partir de karuta

### 1. Récupération des sources
   * `git clone https://github.com/avenirs-esr/karuta-deployer.git`
   * `cd karuta-deployer`
   * se baser sur une / la dernière version ou rester sur la branche main. **exemple**: 
      * `git tag -l` # pour lister les version
      * `git checkout -b v1.0.8 v1.0.8` # pour basculer sur une version précise (selon choix - il est recommandé de partir sur la dernière version)
   * vérification via ` git status`
### 2. Initialisation de la BDD
#### 1ère façon: En se connectant à la BDD
```bash
   cd etc/database/
   mysql -h 127.0.0.1 -u karutaTest -p karuta # connexion à la BDD
   \. karuta-backend-func.sql
   \. karuta-backend.sql
   \. report-helper.sql
   show tables; # pour vérifier la création de l'ensemble des tables
   exit
   cd -
  ```
#### 2ème méthode: En exécutant uniquement des commandes shell 
```bash
    cd karuta-deployer/
    mysql -h${sql.server.host} -u ${user} -p ${password} ${database} < etc/database/karuta-backend-func.sql
    mysql -h${sql.server.host} -u ${user} -p ${password} ${database} < etc/database/karuta-backend.sql
    mysql -h${sql.server.host} -u ${user} -p ${password} ${database} < etc/database/report-helper.sql

```
#### Ajout des comptes admin
Attention, il n'y a pas de gestion multi-profils, donc les admin ne peuvent pas avoir de compte enseignant, il faut donc dissocier les comptes si cela devait être le cas. Il est préférable qu'aucun enseignant ne soit admin, cette fonction doit plutôt être supportée par un ingénieur pédagogique ou une personne technique, de part la gestion et la manipulation des csv contenant des données à caractère personnel pour gérer les comptes.

```sql
# Ajout des comptes admin
   INSERT INTO credential (login,is_admin,display_firstname,display_lastname,email,password) VALUES ('CAS_USER_ID', 1,'PRENOM', 'NOM', 'EMAIL', UNHEX(SHA1('MDP_A_CHANGER')));
```
### 3. Configuration des chemins de déploiement
   * `cp build.properties.sample build.properties`
   * éditer `build.properties` # spécifier les chemins de déploiement - par défaut déploiement dans un répertoire sous `/opt/${user}` appartenant à l'utilisateur en écriture
     * décommenter `project.home` pour spécifier le répertoire créé au préalable, où se trouveront les configs et des datas (de préférence un montage netapp pour faire du load-balancing) - peut-être géré par variable d'environnement
     * `karuta.appliNames` utile si on déploie plusieurs instances et des uri différentes de celle par défaut
### 4. Configuration de tomcat
#### Les contextes applicatifs
   * éditer `etc/tomcat/conf/server.xml`
     * configuration du pool JNDI BDD en décommentant la ressource et en configurant le user/mdp/url
     * ajouter les `context` nécessaires en fonction du `karuta.appliNames` # optionnel
#### Configurations complémentaires
   * éditer `etc/tomcat/conf/tomcat-users.xml` pour changer le mdp du user manager
   * tuner la jvm via `etc/tomcat/bin/setenv.sh` cf préconisations du projet sur github
     * Variables d'environnement pour tomcat ainsi que pour set certains chemins de configuration pour Karuta

      ```bash
      CATALINA_HOME=/opt/${USER}/tomcat
      CATALINA_BASE=/opt/${USER}/tomcat
      CATALINA_TMPDIR=$CATALINA_BASE/temp
      CATALINA_PID=/opt/${USER}/tomcat/karuta.pid
      CATALINA_OPTS="$CATALINA_OPTS -server -XX:+UseG1GC -XX:+PrintFlagsFinal"
      #CATALINA_OPTS="$CATALINA_OPTS -Xmx6G"
      CATALINA_OPTS="$CATALINA_OPTS -Djava.net.preferIPv4Stack=true -Dnetworkaddress.cache.ttl=3600"
      CATALINA_OPTS="$CATALINA_OPTS -Djava.awt.headless=true -Dcom.sun.management.jmxremote -Dhttps.protocols=TLSv1.2,TLSv1.3"
      CATALINA_OPTS="$CATALINA_OPTS -Dhttp.agent=Java-Karuta"

      CATALINA_OPTS="$CATALINA_OPTS -Dserver.webapps=/opt/${USER}/webapps -Dserver.home=/opt/${USER}/tomcat"
      CATALINA_OPTS="$CATALINA_OPTS -Dkaruta.home=/opt/${USER}/config" # doit être identique à project.home dans build.properties
      CATALINA_OPTS="$CATALINA_OPTS -Dkaruta.report-folder=/opt/${USER}/reports" # facultatif cf https://github.com/karutaproject/karuta-backend_legacy#back-end

      ```
   * Une fois le tomcat start vérifier la commande via `jps` (pour récupérer le process id) et faire un `cat /proc/${PID}/cmdline`
### 5. Paramétrage des applications karuta
   * éditer `etc/karuta/karuta-backend_config/configKaruta.properties`
```INI
  enable_password_reset=N # car configuration avec CAS uniquement sinon attention pb de sécurité
  activate_login=N # car configuration avec CAS uniquement sinon attention pb de sécurité
  mail_login=no-reply@univ.fr # adresse mail d'authentification sur le serveur smtp - sinon renseigner une adresse no-replyet commenter le paramètre suivant
  mail_sender=no-reply@univ.fr # adresse mail vue par les utilisateurs lors d'envoie de mails de notification par exemple - peut-être commenté si identique à mail_login
  smtp.server=smtp.univ.fr
  smtp.port=25  # port par défaut non sécurisé - sinon 585
  smtp.useauth=false # installation du smtp par défaut pour l'envoie de mail de façon non authentifiée
  smtp.starttls=false
  sys_email=admin.mail@univ.fr # adresse mail de l'administrateur applicatif
  error_log=error.log
  JDBC.external.resourceName=jdbc/karutaBackend # il est préférable d'utiliser un pool JNDI défini dans la configuration du tomcat - cela sécurise la plateforme et apporte la possibilité d'un monitoring en jmx
  casUrlValidation=https://mon.univ.fr/cas  # où casUrlsValidation pour un mapping avec plusieurs CAS mais nécessite le déploiement de plusieurs frontend - me contacter pour les détails de ce cas
```
   * éditer `etc/karuta-config/_init.js`
```js
var cas_url = "https://mon.univ.fr/cas";
```

### 6. Configuration du frontal
Examples de configuration avec différents types de frontaux:

#### Apache

```apache
<VirtualHost *:443>
    ...
    # SSL stuff
    ...
    # required arguments for proxying app
    RequestHeader set X-Forwarded-Proto "https"
    RequestHeader set X-Forwarded-Port "443"
    ProxyPreserveHost On

    ProxyPass /karuta/ http://an_ip:8080/karuta/
    ProxyPass /karuta-backend http://an_ip:8080/karuta-backend
    ProxyPass /karuta-config http://an_ip:8080/karuta-config
    # not needed expect for redirecting from inside
    #ProxyPassReverse / http://an_ip:8080/
</VirtualHost>
```

#### HAproxy

```
frontend https-in
  bind PUBLIC_IP ssl .....

...
  acl acl_uri_karuta path -i /karuta
  acl acl_uri_karuta path_beg -i /karuta/ /karuta-backend/ /karuta-config/
...
  use_backend bk_karuta if acl_uri_karuta



backend bk_karuta

    option forwardfor

    redirect scheme https code 301 if !{ ssl_fc }

    http-request set-header X-Forwarded-Proto https if { ssl_fc }
    http-request set-header X-Forwarded-Port %[dst_port]

    server karuta AN_IP:8080
```

#### NGINX

```
server {
   server_name URL_KARUTA;
   listen 443 ssl;
   listen [::]:443 ssl;

    ...
   # SSL stuff and other things
    ...

   # etc...  

   #
   #Proxy headers
   proxy_set_header Host $http_host;
   proxy_set_header X-Real-IP $remote_addr;
   proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
   proxy_set_header X-Forwarded-Proto $scheme;
   proxy_pass_header Content-type;

   #
   # Le proxy
   #
   location /karuta {
   proxy_pass http://IP_VM:8080/karuta/;
   }
   location /karuta-backend {
   proxy_pass http://IP_VM:8080/karuta-backend;
   }
   location /karuta-config {
   proxy_pass http://IP_VM:8080/karuta-config;
   }

   ... etc ...
  
}
```

### 7. Déploiement et lancement

   * `./gradlew tomcatInstall` install le tomcat et fait appel à la tâche `tomcatConfig` pour déployer les dossiers `etc/karuta/karuta-backend_config/` et `etc/karuta/karuta-fileserver_config/`
   * `./gradlew tomcatDeploy --refresh-dependencies`
   * `./gradlew deployKarutaConfig`
   * `./gradlew tomcatStart`
     * ajout l'argument `-Pwith-jpda` pour activer le débug distant en exportant éventuellement la variable d'environnement `JPDA_ADDRESS=${IP}:${PORT}`
     * pour arrêter le service`./gradlew tomcatStop`
     * Une fois démarrer
       * Vérifier les logs `tail -f /opt/${USER}/tomcat/logs/backend.log`
       * Puis aller sur https://mon-univ.fr/karuta
       
   **Astuce: `./gradlew tomcatConfig` peut être utile pour redéployer les dossiers `etc/karuta/karuta-backend_config/` et `etc/karuta/karuta-fileserver_config/` si des changements de paramètres ont eu lieu après la commande du `tomcatInstall`**
   
   **Astuce: il est possible de customiser les logs en recopiant le fichier `logback.xml` des sources déployées sous `overlays/karuta-backend/src/main/resources/` puis l'adapter.**
   
   **Note: `./gradlew tomcatStart` est optionnel mais utile pour un premier test de lancement, on peut très bien gérer via un service systemd ou en faisant appel au `startup.sh` du tomcat.**
   
### 8. Import des ZIPs
[Les ZIPs sont disponibles ici](https://github.com/avenirs-esr/karuta-deployer/tree/main/etc/model)

   1. Importer le zip "1-karuta-XXXXX"
   2. Importer le zip "2-karuta-configuration-kapc-XXXXX"
   3. Importer le zip "3-kapc-XXXXX"
   4. Importer le zip "4-europass.zip"
   5. Importer le zip "5-referentiels-competences-BUT-kapc-XXXXX.zip" en prenant soin de suivre les recommandations (attention selon votre fonctionnement en option) 
   6. Puis respecter la marche à suivre dans « Formulaire KAPC+ » ou bien «QUICKSTART»

**SURTOUT NE PAS IMPORTER LES AUTRES FICHIERS À UTILISER UNIQUEMENT POUR LES MIGRATIONS**

## Installation des zips dans Karuta

L'installation du "module KAPC+ compétences APC" et du "module KAPC+ Projet" de vie se passe en deux étapes.

Il faut d'abord installer le "module KAPC+ compétences APC" pour ensuite pouvoir installer le "module KAPC+ Projet de vie". 
Vous pouvez installer et utiliser seulement le "module KAPC+ compétences APC" mais pas l'inverse (le "module KAPC+ Projet de vie" est dépendant du "module KAPC+ compétences APC").

Voici la vidéo d'installation du "module KAPC+ compétences APC" : https://pod.recia.fr/video/0149-tuto-installation-zip-kapc/

Et ensuite il faudra suivre la vidéo concernant l'installation du "module KAPC+ Projet de vie" :
https://pod.recia.fr/video/0195-avenirs-tuto-installation-zip-projet-de-vie/

D'autres guides d'utilisation et de paramétrage sont disponibles sur le site Avenir(s) : https://avenirs-esr.fr/

Exemple pour l'installation : 
![XzCPaQy](https://github.com/user-attachments/assets/0bd50feb-c5b0-40d8-a011-e5936d773d1e)

**Information supplémentaire :** 
Attention un enseignant ne peut pas être conseiller et inversement, ce sont deux rôles bien distincts. Les conseillers sont sélectionnables par les étudiants de l’ensemble des formations présentes sur votre serveur tandis que les enseignants ne sont sélectionnables que pour la/leur(s) formations que vous leur avaient attribuées.

Ainsi le conseiller a pour rôle de guider, d’accompagner et donner des indications aux étudiants sous forme de feedback, uniquement, dans le portfolio projet de vie tandis que l’enseignant peut éventuellement donner des feedbacks dans le portfolio projet de vie mais surtout évalue les actions et compétences dans le portfolio APC.
En résumé dans KAPC+ le conseiller à un rôle d'accompagnateur et l'enseignant a un rôle d'évaluateur.