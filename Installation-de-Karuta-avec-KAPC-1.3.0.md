## Installation des services
[Replay Webinaire Technique Installation Karuta + KAPC+1.3.0](https://videos.esup-portail.org/video/1269-avenirs-replay-webinaire-technique-karuta-kapc-130/)

### Pré-requis:
1. Accès à un serveur Linux où installer Karuta
2. paquet git et java 8 installé [temurin-8-jdk](https://blog.adoptium.net/2021/12/eclipse-temurin-linux-installers-available/)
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

5. Adresse DNS pour service karuta + configuration frontal (Apache/HAProxy/Nginx) et éventuellement avoir configuré le proxy du service. [cf exemples](#Configuration-du-frontal)
6. Configuration du serveur CAS afin d'autoriser le service (avec le nom DNS et + selon règles interne)
7. Paramètres SMTP afin de configurer l'envoie de mails à partir de karuta

### Configuration du frontal
Exemples de configuration des principaux services servant de frontaux.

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

### Déroulé:

1. Récupération des sources
   * `git clone https://github.com/EsupPortail/karuta-deployer.git`
   * `cd karuta-deployer`
   * se baser sur une version ou rester sur la branche main. ex: `git tag -l` pour lister les version puis `git checkout -b v1.0.2 v1.0.2`
   * vérification via ` git status`
1. Initialisation de la BDD
   * `cd etc/database/`
   * connexion `mysql -h 127.0.0.1 -u karutaTest -p karuta`
   * `\. karuta-backend-func.sql`
   * `\. karuta-backend.sql`
   * `\. report-helper.sql`
   * `show tables;` # pour vérifier la création de l'ensemble des tables
   * Ajout des comptes admin
    `INSERT INTO credential (login,is_admin,display_firstname,display_lastname,email,password) VALUES ('CAS_USER_ID', 1,'PRENOM', 'NOM', 'EMAIL', UNHEX(SHA1('MDP_A_CHANGER')));`
   * `exit`
   * `cd -`
1. Configuration des chemins de déploiement
   * `cp build.properties.sample build.properties`
   * éditer `build.properties` # spécifier les chemins de déploiement - par défaut déploiement dans un répertoire sous `/opt/${user}` appartenant à l'utilisateur en écriture
     * décommenter `project.home` pour spécifier le répertoire créé au préalable, où se trouveront les configs et des datas (de préférence un montage netapp pour faire du load-balancing) - peut-être géré par variable d'environnement
     * `karuta.appliNames` utile si on déploie plusieurs instances et des uri différentes de celle par défaut
1. Configuration des contextes applicatifs, dans `etc/tomcat/conf/server.xml`
   * configuration du pool JNDI BDD en décommentant la ressource et en configurant le user/mdp/url
   * ajouter les `context` nécessaires en fonction du `karuta.appliNames` # optionnel
1. Configuration complémentaire de tomcat
   * éditer `etc/tomcat/conf/tomcat-users.xml` pour changer le mdp du user manager
   * tuner la jvm via `etc/tomcat/bin/setenv.sh` cf préconisations du projet sur github
     * Variables d'environnement pour tomcat ainsi que pour set certains chemins de configuration pour Karuta

      ```shell
      CATALINA_HOME=/opt/${USER}/tomcat
      CATALINA_BASE=/opt/${USER}/tomcat
      CATALINA_TMPDIR=$CATALINA_BASE/temp
      CATALINA_PID=/opt/${USER}/tomcat/karuta.pid
      CATALINA_OPTS="$CATALINA_OPTS -server -d64 -XX:+UseG1GC -XX:+PrintFlagsFinal"
      CATALINA_OPTS="$CATALINA_OPTS -Djava.net.preferIPv4Stack=true -Dnetworkaddress.cache.ttl=3600"
      CATALINA_OPTS="$CATALINA_OPTS -Djava.awt.headless=true -Dcom.sun.management.jmxremote -Dhttps.protocols=TLSv1.2,TLSv1.3"
      CATALINA_OPTS="$CATALINA_OPTS -Dhttp.agent=Java-Karuta"

      CATALINA_OPTS="$CATALINA_OPTS -Dserver.webapps=/opt/${USER}/webapps -Dserver.home=/opt/${USER}/tomcat"
      CATALINA_OPTS="$CATALINA_OPTS -Dkaruta.home=/opt/${USER}/config" # doit être identique à project.home dans build.properties
      CATALINA_OPTS="$CATALINA_OPTS -Dkaruta.report-folder=/opt/${USER}/reports" # facultatif cf https://github.com/karutaproject/karuta-backend_legacy#back-end

      ```
   * Une fois le tomcat start vérifier la commande via `jps` (pour récupérer le process id) et faire un `cat /proc/${PID}/cmdline`
1. Paramétrage des applications karuta
   * éditer `etc/karuta/karuta-backend_config/configKaruta.properties`
   ```INI
     * enable_password_reset=N # car configuration avec CAS uniquement sinon attention pb de sécurité
     * activate_login=N # car configuration avec CAS uniquement sinon attention pb de sécurité
     * mail_login=no-reply@univ.fr # adresse mail d'authentification sur le serveur smtp - sinon renseigner une adresse no-replyet commenter le paramètre suivant
     * mail_sender=no-reply@univ.fr # adresse mail vue par les utilisateurs lors d'envoie de mails de notification par exemple - peut-être commenté si identique à mail_login
     * smtp.server=smtp.univ.fr
     * smtp.port=25  # port par défaut non sécurisé - sinon 585
     * smtp.useauth=false # installation du smtp par défaut pour l'envoie de mail de façon non authentifiée
     * smtp.starttls=false
     * sys_email=admin.mail@univ.fr # adresse mail de l'administrateur applicatif
     * error_log=error.log
     * JDBC.external.resourceName=jdbc/karutaBackend # il est préférable d'utiliser un pool JNDI défini dans la configuration du tomcat - cela sécurise la plateforme et apporte la possibilité d'un monitoring en jmx
     * casUrlValidation=https://mon.univ.fr/cas  # où casUrlsValidation pour un mapping avec plusieurs CAS mais nécessite le déploiement de plusieurs frontend - me contacter pour les détails de ce cas
     ```
   * éditer `etc/karuta-config/_init.js`
     * var cas_url = "https://mon.univ.fr/cas";
1. Configuration du frontal
   [Examples de configurations avec différents types de frontaux](#Configuration-du-frontal)

1. Déploiement et lancement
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
   
## Installation des zips dans Karuta

1. Import des ZIP (nécessaire) [disponibles ici](https://github.com/avenirs-esr/karuta-deployer/tree/v1.0.2/etc/model)
   1. Importer le zip "1-karuta-${date}"
   2. Importer le zip "2-karuta-configuration-${date}"
   3. Importer le zip "3-kapc-${date}"
   4. Importer le zip "4-referentiels-competences-BUT-kapc-1.3-${date}.zip" en prenant soin de suivre les recommandations (attention selon votre fonctionnement en option) 
   5. **Puis respecter la marche à suivre dans « Formulaire KAPC+ »**


## Migration 1.2 vers 1.3

Télécharger le zip "module-passage-1-2-a-1-3.zip" (lien pour télécharger le zip juste au dessus dans "disponible ici").

En haut à gauche cliquer sur « Importer un modèle ou dossier .zip » et sélectionner le zip : 

![Picture](https://github.com/user-attachments/assets/1dfa779f-23c8-470f-8411-848330606f05)

Il faudra ensuite suivre l'ensemble des étapes du module de migration.

0-  ATTENTION, toutes les SAés dans les portfolios étudiants seront soumises et ne pourront plus être utilisées. Il est conseillé d’attendre la fin d’une session d’évaluation (fin de trimestre/fin d’année par exemple) pour faire le passage de la 1.2 à la 1.3

1- Mise à jour karuta-backend + frontend + fileserver

2- Importer/remplacer dans le portfolio karuta-configuration.configuration-tech les fichiers JS et CSS fournis avec KAPC 1.3 (le plus simple il faudra par contre refaire vos modifications de design). Pour les établissements qui souhaitent garder leurs fichiers suivre cette procédure : 

2.1- Page Instructions CSS et fichiers CSS
Remplacer le fichier kapc 1-2.css par le fichier kapc1-3.css (je viens de le déposer sur notre plateforme d'échange de documents).

2.2- Page Fichiers Javascript
Remplacer le fichier fonctions kapc 1-2.js par  kapc1.3.js puis à l'aide du bouton Ajouter un fichier JS dans le coin supérieur droit de la page ajouter les fichiers suivants :
variable_report.js 
variables_batch.js  
variables globales kapc 1-3.js et 
import-export.js (tous sur notre plateforme d'échange de documents - le dernier est optionnel).
2.3- Page Variables globales
Tout supprimer : supprimer les sous-sections 
Variables pour les menus des scripts de batchs
Variables pour les menus des scripts de rapports et 
Variables globales du projet KAPC (toutes ces variables sont maintenant dans des fichier JS importés à l'étape précédente).

3- Supprimer le dossier KAPC 1.2 Modèles et mettre le nouveau dossier KAPC 1.3 Modèles

4- Remplacer les référentiels de compétences 1.2 avec ceux 1.3

5- Supprimer les portfolios enseignants (le plus rapide supprimer le dossier « portfolio enseignants », attention cela risque d’être long selon le nombre
de portfolio présents) et les recréer avec la procédure normale de KAPC 1.3 

6- Utiliser le batch « FORMULAIRE mise à jour répertoires de SAés » pour mettre à jour les répertoires de SAés

7- Pour mettre à jour les cohortes d'étudiants, utiliser le batch « FORMULAIRE mise à jour instances de portfolio étudiants » 


