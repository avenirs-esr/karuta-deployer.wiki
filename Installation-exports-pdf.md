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