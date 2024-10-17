## Notes importantes
**ATTENTION**
* Toutes les actions dans les portfolios étudiants seront soumises/figées et ne pourront plus être utilisées mais aussi les demandes de feedbacks et d’évaluations en attente dans les tableaux de bord enseignants disparaîtront.  (mais pas celles qui sont dans l’historique)

* Il est conseillé d’attendre la fin d’une session d’évaluation (fin de trimestre/fin d’année par exemple) pour effectuer la migration.

* Durant le processus de migration toutes les personnalisations effectuées dans votre dossier KAPC+ 1.3.5 (personnalisation des modèles de portfolios par exemple) ne seront pas automatiquement reprises. Il faudra les reporter dans les nouveaux modèles du dossier KAPC+ 1.4, rattacher de nouveau les proxys dans les modèles étudiants (comment rattacher les proxys est décrit dans le portfolio « Formulaires APC ») et redéposer votre fichier de CGU personnalisé dans le modèle de portfolio étudiant.

**Nous rappelons qu'il est important de sauvegarder la base de données + le répertoire des datas + la configuration actuelle avant de procéder à la mise à jour. Un retour arrière peut être nécessaire en cas d'un problème rencontré durant la procédure !**

## Pré-requis

Rendez-vous sur https://github.com/avenirs-esr/karuta-deployer/tree/main/etc/model puis télécharger les zips : 
-	[1-karuta-2024-02-09.zip](https://github.com/avenirs-esr/karuta-deployer/blob/main/etc/model/1-karuta-2024-02-09.zip)
-	[3-kapc-1-4-0-modeles.zip](https://github.com/avenirs-esr/karuta-deployer/blob/main/etc/model/3-kapc-1-4-0-modeles.zip)
-	[module-passage-1-3-5-a-1-4-0.zip](https://github.com/avenirs-esr/karuta-deployer/blob/main/etc/model/module-passage-1-3-5-a-1-4-0.zip)
-	[karuta-configuration-tech-for-only-migration-kapc-1-3-5-a-1-4-0.zip](https://github.com/avenirs-esr/karuta-deployer/blob/main/etc/model/karuta-configuration-tech-for-only-migration-kapc-1-3-5-a-1-4-0.zip)
-	[4-europass.zip](https://github.com/avenirs-esr/karuta-deployer/blob/main/etc/model/4-europass.zip)

**Aucun autre zip n'est nécessaire**

## Mise à jour du backend

À partir du dossier du karuta-deployer gérant le déploiement des applicatifs Karuta:

```bash
# Stocker temporairement les changements apportés pour la configuration et mettre à jour les index remote du projet
git stash && git fetch --all
# Se baser sur la version du projet pour être à jour
git checkout -b v1.0.8 v1.0.8 
# réappliquer les modifications pour la configuration
git stash --apply
# vérifier les fichiers _init.js et configKaruta.properties sur les quelques rares nouveaux paramètres à reporter qui sont à laisser tel quel, leur présence est juste requise.
./gradlew tomcatInstall
./gradlew tomcatDeploy
./gradlew deployKarutaConfig

```

Puis simplement relancer le tomcat !

## Mise à jour du frontend

Aller sur votre serveur et commencer par supprimer le dossier "KARUTA" : 

![image](https://github.com/user-attachments/assets/f922dca5-79b1-4ee9-a6d8-245e2f898008)

Puis, en haut à gauche cliquer sur « Importer un modèle ou dossier .zip » et sélectionner le zip [1-karuta-2024-02-09.zip](https://github.com/avenirs-esr/karuta-deployer/blob/main/etc/model/1-karuta-2024-02-09.zip): 

![Picture](https://github.com/user-attachments/assets/1dfa779f-23c8-470f-8411-848330606f05)

De nouveau, en haut à gauche, cliquer sur « Importer un modèle ou dossier .zip » et sélectionner cette fois-ci le zip « [module-passage-1-3-5-a-1-4-0.zip](https://github.com/avenirs-esr/karuta-deployer/blob/main/etc/model/module-passage-1-3-5-a-1-4-0.zip) » : 

![Picture](https://github.com/user-attachments/assets/1dfa779f-23c8-470f-8411-848330606f05)

La marche à suivre pour effectuer la migration est présente dans le dossier « Module de migration KAPC 1.3.5 à 1.4 (Projet de vie) » puis dans le portfolio « Instructions migration de KAPC 1.3.5 à 1.4 » :

![image](https://github.com/user-attachments/assets/62181116-e9c2-492c-9fbb-25d3576b15be)

**Il suffira de suivre l’ensemble des 7 étapes inscrites dans ce portfolio pour pouvoir effectuer la migration de la 1.3.5 vers la 1.4.**

Voici l'utilisation des zips que vous avez téléchargé : 
-	Le zip « karuta-configuration-tech-for-only-migration-kapc-1-3-5-a-1-4-0.zip » et à ouvrir et ses fichiers .js et .css sont à utiliser pour l’étape « Étape 1 : Mise à jour portfolio KARUTA-CONFIG »
-	Le zip « 3-kapc-1-4-0-modeles.zip » est à utiliser pour l’étape « Étape 2 : Mise à jour modèles KAPC »
-	Le zip « 4-europass.zip » est à utiliser pour l’étape « Étape 3 : Import module Europass »


**Point d’attention** : L’exécution du script de batch (quand vous cliquez sur « exécuter ») des étapes 6 et 7 de la mise à jour des portfolios étudiants et enseignants peut être assez long (plus de 30 min si vous avez beaucoup de portfolios), il faut attendre l’apparition de ce pop-up qui indique la fin de l’exécution du batch avant de passer à l’étape suivante : 

![Picture (2)](https://github.com/user-attachments/assets/d6d1ce56-4f32-47f7-b650-6bdbef28d4c8)

Une fois la migration effectuée il faudra réaliser les paramétrages et créations de comptes liés au module projet de vie en suivant les indications disponibles ici :

![Picture (4)](https://github.com/user-attachments/assets/22971603-34fe-4f11-9679-2a500e3ec226)

## Rappel du mode de fonctionnement de KAPC+ 
Ce rappel est présent dans les pages bienvenue des portfolios « Formulaire » et « Quickstart » aussi bien APC que Projet de vie) qui concernent la création des portfolios :

![Picture (5)](https://github.com/user-attachments/assets/a837623b-dd74-45c7-b57f-482501ce90b8)

## Très important pour une mise à jour saine

Vous pouvez aussi vider la table des vecteurs pour s’assurer que l’ensemble des demandes de feedbacks et d’évaluations disparaissent des tableaux de bords des enseignants ce qui permettra d’avoir une installation la plus propre possible. Mais alors l’historique des demandes et évaluations répondues sera perdu.

Pour vider la table des vecteurs, aller dans « KARUTA - CONFIGURATION - TECH », page « Vecteurs », cliquer sur le petit crayon et choisissez la date du jour + 1 jour puis cliquer sur « Supprimer les vecteurs antérieurs à cette date » :

![Picture (3)](https://github.com/user-attachments/assets/0ea1ab0d-c003-4a97-b3cf-2e73d5574a91)

Autre alternative pour vider la table des vecteurs, cela passe par la commande serveur (à voir avec votre technicien responsable de l’installation du serveur) :
`mysql -h${sql.server.host} -u ${user} -p ${password} ${database} -e "TRUNCATE TABLE vector_table;"`