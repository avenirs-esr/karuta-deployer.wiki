Afin de de diagnostiquer un problème d'envoi de mail voici les éléments à réaliser afin de tracer les opérations réalisées:
* Vérifier que le compte en réception a bien une adresse mail de définie dans son compte en base de données
* Dans le fichier logback.xml ajouter du debug sur les classes suivantes:
        * com.eportfolium.karuta.data.utils.MailUtils  en level DEBUG
        * javax.mail en level DEBUG
        * com.eportfolium.karuta.data.attachment.MailService en level TRACE (optionnel car utile uniquement pour débug un problème UI, cela ne doit pas être le cas dans AVENIR(s))
* Ajouter aux variables d'environnement d'exécution de l'application (fichier `setEnv.sh` déployé sur le tomcat) la variable `-Dmail.debug=true`
        Il se peut que vous ayez à configurer la version du protocole de sécurité d'échange des données qui est défini par défaut à TLSv1.2  (protocole majoritaire et minimum recommandé), les protocoles supportés avec java 11 sont TLSv1, TLSv1.1, TLSv1.2, TLSv1.3, DTLSv1.0 et DTLSv1.2.
