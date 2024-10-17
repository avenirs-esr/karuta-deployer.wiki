# Informations pour la migration de KAPC+ 1.3.5 vers 1.4.0

**ATTENTION: Notes importantes** toutes les actions dans les portfolios étudiants seront soumises/figées et ne
pourront plus être utilisées mais aussi les demandes de feedbacks et d’évaluations en attente
dans les tableaux de bord enseignants disparaîtront. (mais pas celles qui sont dans l’historique)
Il est conseillé d’attendre la fin d’une session d’évaluation (fin de trimestre/fin d’année par
exemple) pour effectuer la migration.

Durant le processus de migration toutes les personnalisations effectuées dans votre dossier KAPC+
1.3.5 (personnalisation des modèles de portfolios par exemple) ne seront pas automatiquement re-
prises. Il faudra les reporter dans les nouveaux modèles du dossier KAPC+ 1.4, rattacher de nouveau
les proxys dans les modèles étudiants (comment rattacher les proxys est décrit dans le portfolio «
Formulaires APC ») et redéposer votre fichier de CGU personnalisé dans le modèle de portfolio étu-
diant.

Nous rappelons qu'il est important de sauvegarder la base de données + le répertoire des datas + la configuration actuelle avant de procéder à la mise à jour. Un retour arrière peut être nécessaire en cas d'un problème rencontré durant la procédure !

## Pré-requis

Rendez-vous sur https://github.com/avenirs-esr/karuta-deployer/tree/main/etc/model puis télécharger les zips :
- 3-kapc-1-4-0-modeles.zip
- module-passage-1-3-5-a-1-4-0.zip
- karuta-configuration-tech-for-only-migration-kapc-1-3-5-a-1-4-0.zip
- 4-europass.zip

**Aucun autre zip n'est nécessaire !**

## Déroulé

La marche à suivre pour effectuer la migration est présente dans le dossier « Module de migration
KAPC 1.3.5 à 1.4 (Projet de vie) » puis dans le portfolio « Instructions migration de KAPC 1.3.5
à 1.4 » :

Il suffira de suivre l’ensemble des 7 étapes inscrites dans ce portfolio pour pouvoir effec-
tuer la migration de la 1.3.5 vers la 1.4.
1. Le zip « karuta-configuration-tech-for-only-migration-kapc-1-3-5-a-1-4-0.zip » et à ouvrir et
ses fichiers .js et .css sont à utiliser pour l’étape « Étape 1 : Mise à jour portfolio KARUTA-
CONFIG »
2. Le zip « 3-kapc-1-4-0-modeles.zip » est à utiliser pour l’étape « Étape 2 : Mise à jour modèles
KAPC »
3. Le zip « 4-europass.zip » est à utiliser pour l’étape « Étape 3 : Import module Europass »
4. Point d’attention : L’exécution du script de batch (quand vous cliquez sur « exécuter ») des
étapes 6 et 7 de la mise à jour des portfolios étudiants et enseignants peut être assez long (plus
de 30 min si vous avez beaucoup de portfolios), il faut attendre l’apparition de ce pop-up qui
indique la fin de l’exécution du batch avant de passer à l’étape suivante :


Facultatif mais important
En complément vous pouvez aussi vider la table des vecteurs pour s’assurer que l’ensemble
des demandes de feedbacks et d’évaluations disparaissent des tableaux de bords des ensei-
gnants ce qui permettra d’avoir une installation la plus propre possible. Mais alors l’historique
des demandes et évaluations répondues sera perdu.
Pour vider la table des vecteurs, aller dans « KARUTA - CONFIGURATION - TECH », page
« Vecteurs », cliquer sur le petit crayon et choisissez la date du jour + 1 jour puis cliquer sur
« Supprimer les vecteurs antérieurs à cette date »


Autre alternative pour vider la table des vecteurs, cela passe par la commande serveur (à
voir avec votre technicien responsable de l’installation du serveur) :
mysql -h${sql.server.host} -u ${user} -p ${password} ${database} -e "TRUNCATE TABLE
vector_table;"


Une fois la migration effectuée il faudra réaliser les paramétrages et créations de
comptes liés au module projet de vie en suivant les indications disponibles ici :


Rappel du mode de fonctionnement de KAPC+ (présent dans les pages bienvenue
des portfolios « Formulaire » et « Quickstart » aussi bien APC que Projet de vie) qui
concernent la création des portfolios :