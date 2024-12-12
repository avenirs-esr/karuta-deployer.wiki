## Installation optionnelle pour l'export PDF

Cette fonctionnalité permet l'export de certaines pages en PDF ainsi que, sous forme de zip, de l'ensemble des traces.

Pour cela vous devez importer deux fichiers (JS et CSS) à partir du dossier `etc/model/optional-export/`. Ces fichiers permettent d'activer la fonctionnalité d'impression de certaines pages et l'export des traces dans un fichier ZIP.
Cela vous permet d'imprimer (ou d'exporter au format PDF) :

Icône de validation par la communauté

- Chaque page dans `Mes formations actuelles et leurs référentiels`
- Chaque page dans `Mes formations passées`
- Chaque page dans `Mon référentiel de compétences personnalisées`
- La page `Mes traces`
- Chaque page dans `Mes SAé`
- Chaque page dans `Mes stages et alternances`
- Chaque page dans `Mes autres actions`
- La page `Tableau de bord de mes compétences par formation`
- La page `Tableau de bord compétences personnalisées`
- Chaque page dans `Compétences personnalisées (partie Bilan)`
- Chaque page dans `Bilans par compétences de la formation`

Cela permet d'exporter toutes les traces de l'utilisateur de la page `Mes traces` dans un fichier ZIP. Le nom de l'archive ZIP peut être configurée dans la propriété `exportTraceZipPrefix`.

Pour injecter les fichiers vous devez importer `print.js` dans `KARUTA-Configuration > KARUTA - CONFIGURATION - TECH > Fichiers Javascript > Ajouter un fichier JS`, et en suivant le même principe pour le fichier `print.scss` en allant dans la section `Instructions CSS et fichiers CSS`.

**Pour plus d'informations vous pouvez suivre ce tuto d'installation concernant l'import des fichiers .js.**

1-	Dans le dossier "optional-export" du karuta-deployer, télécharger le fichier .js en cliquant sur cette icône : 
![image](https://github.com/user-attachments/assets/4b65e513-6b91-4d25-9c27-e28b8ce3e580)

2-	Puis télécharger le fichier CSS de la même manière : 
![image](https://github.com/user-attachments/assets/a0af118e-0f36-4b71-b519-c4bb81f4a230)

3-	En tant qu’admin, sur votre serveur, aller dans le dossier « KARUTA-Configuration » puis cliquer sur « KARUTA - CONFIGURATION – TECH » :
![image](https://github.com/user-attachments/assets/abbf61b8-9b04-4fc2-a170-e6860c8a8527)

4-	Aller dans « Instructions CSS et fichiers CSS » et cliquer sur « Ajouter un fichier CSS » en haut à droite :
![image](https://github.com/user-attachments/assets/9c2d5c8d-85fc-40ed-b820-2dd3e7bc29fd)

5-	Pour rajouter le fichier CSS précédemment téléchargé dans l’étape 2, cliquer sur l’icône crayon pour ajouter une ligne : 
![image](https://github.com/user-attachments/assets/f761664c-d596-4d16-b090-262cacce9ee1)

6-	Cliquer sur le fichier CSS pour le sélectionner puis sur ouvrir : 
![image](https://github.com/user-attachments/assets/3bb4170b-ee26-47bb-86c5-2e0ec5a892cc)

7-	Enfin cliquer sur fermer : 
![image](https://github.com/user-attachments/assets/7e98e7b0-4e40-496b-8bf0-9f7fdaacf785)

8-	Votre fichier CSS est bien ajouté : 
![image](https://github.com/user-attachments/assets/c0cb8440-70ed-4c7e-a701-3b4a6d4701e1)

9-	Si vous le souhaitez vous pouvez renommer la ligne du fichier CSS en cliquant sur l’icône crayon et en modifiant le « Libellé ». Vous pouvez lui donner un nom permettant d’identifier facilement la ligne : 
![image](https://github.com/user-attachments/assets/cd95c029-34c1-4f77-9fb6-1bf4888c6c32)

10-	Aller dans la partie « Fichiers Javascript » et répéter les étapes précédentes pour intégrer cette fois-ci le fichier JS. Voici ce que vous devez obtenir (le nom de la ligne a aussi été modifié) : 
![image](https://github.com/user-attachments/assets/d3a1e04c-5aca-4441-b8b0-b3425fa5747c)

L'export PDF est maintenant disponible dans les portfolios APC étudiant. Exemple ici de l'export en PDF de la section "Mes traces" :  
![image](https://github.com/user-attachments/assets/81c79430-273a-43f8-8a96-98c279280dfb)

