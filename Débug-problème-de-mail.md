Afin de diagnostiquer un problème d'envoi de mail voici les éléments aidant à tracer les opérations réalisées lors d'un envoie de mail:
* Dans le fichier logback.xml ajouter du debug sur les classes suivantes:
  * `com.eportfolium.karuta.data.utils.MailUtils`  level `DEBUG`
  * `javax.mail` level `DEBUG`
  * `com.eportfolium.karuta.data.attachment.MailService` level `TRACE` - **optionnel** car utile uniquement pour débug un problème avec l'UI, cela ne doit pas être le cas avec les versions AVENIR(s)
* Ajouter aux variables d'environnement d'exécution de l'application, via le fichier `setEnv.sh` déployé sur le tomcat, la variable `-Dmail.debug=true`
  * Il se peut que vous ayez à configurer la version du protocole de sécurité d'échange des données via le paramètre `smtp.tlsver`. La variable est définie dans le fichier `configKaruta.properties` par défaut à `TLSv1.2` (protocole encore majoritairement utilisé et normalement minimum recommandé), les protocoles supportés et donc utilisables avec java 11 sont `TLSv1, TLSv1.1, TLSv1.2, TLSv1.3, DTLSv1.0 et DTLSv1.2`, une seule valeur est à définir.

**NB:** Bien évidemment, il faut Vérifier que le compte destinataire du message a bien une adresse mail de définie dans son compte en base de données (cas des étudiants et enseignants).
