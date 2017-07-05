# Tester MedShakeEHR

## Que tester ?

MedShakeEHR n'existe pas en tant que tel. Il n'est utilisable que s'il est accompagné d'un module spécifique à une activité / profession installé à ses côtés. 

Plutôt que de vous proposer une version minimale, avec un module qui serait passe-partout, nous préférons vous faire tester une version avec un vrai module utilisable en production. Ainsi vous verrez en action toutes les subtilités offertes par le logiciel. 

## Comment tester ?

Le code de MedSHakeEHR s'exécute sur un serveur web. Comme vous n'en avez pas un forcément de suite sous la main ;-), nous avons essayé de remédier à ce problème le plus simplement possible. Pour cela nous vous proposons un disque dur virtuel pour le logiciel [VirtualBox](https://www.virtualbox.org/) (programme open source, gratuit).

Si vous ne connaissez pas [VirtualBox](https://www.virtualbox.org/), disons grossièrement que c'est un programme qui permet de faire tourner sur votre ordinateur un autre ordinateur, virtuel lui, à l'intérieur d'une fenêtre. On parle de machine virtuelle. 
Si vous êtes sous Windows, vous pouvez par exemple avoir une machine virtuelle sous Linux, ou pourquoi pas sous Windows également, d'une même version ou d'une version antérieure. Pour plus de détails, nous vous laissons faire une petite recherche sur internet à ce sujet ! 

Concrètement : 
1. téléchargez et installez [VirtualBox](https://www.virtualbox.org/)
2. téléchargez le disque virtuel correspondant à la version MedShakeEHR + module spécifique que vous souhaitez tester (cf. plus bas) et décompactez-le. 
3. configurez une nouvelle machine virtuelle dans VirtualBox avec les paramètres suivants :
    - type : Linux
    - version : Ubuntu (64-bit) ou Ubuntu (32-bit) suivant la version téléchargée et ce que votre ordinateur autorise
    - taille de la mémoire : laissez par défaut
    - disque dur : choisissez le disque dur que vous avez téléchargé et décompacté à l'étape 2 (l'extension du nom du fichier doit être .vdi)
4. avant de démarrer la machine que vous venez de créer, éditez sa configuration. À l'onglet "Réseau", réglez pour la carte 1 le mode d'accès réseau sur "Accès par pont". 
5. démarrez la machine virtuelle et laissez là booter comme n'importe quel ordinateur. Si un premier menu de choix apparait, validez le choix Ubuntu de la première ligne (il s'auto valide après quelques secondes si vous ne faites rien)
6. après quelques secondes et le défilement de pas mal d'informations qui ne nous intéressent pas vraiment ici, l'écran se fige avec une série de mises en garde et d'instructions qui ne devraient vous poser aucun problème à suivre !
 
## Versions MedShakeEHR + module à tester 

### Téléchargements 

Les différents fichiers sont stockés sur le serveur medshake.net  
**Ces disques virtuels ne doivent pas être utilisés en production** et sont là uniquement pour démonstration.  
**Certaines fonctions sont limitées** car elles ne peuvent être fonctionnelles que sur une installation pleinement configurée pour l'utilisateur (envois par mail par exemple).

### Version conseillée (la plus à jour)   
- Ubuntu (64-bit) : [MedShakeEHR + module Gynécologie Obstétrique](http://www.medshake.net/MedShakeEHRmodGynObs.vdi.7z) - 1.1 Go - sha1 : 31ab6b2dc80a1a3ca2c5b69a7b2e51335a95601c (05/07/17)

### Autres versions
- Ubuntu (32-bit) : [MedShakeEHR + module Gynécologie Obstétrique](http://www.medshake.net/MedShakeEHRmodGynObs-i386.vdi.7z) - 1 Go - sha1 : dc09d13823a10f87ff706baaf0847ca76a2cfda1 (26/05/17) 

### Remarques importantes 

Les machines virtuelles ne sont pas mises à jour régulièrement. Elles peuvent présenter des bugs. Ci-dessous une liste de ceux connus et corrigés. 

#### Version Ubuntu 32 bit 
Un bug est présent sur les VM "MedShakeEHR + module Gynécologie Obstétrique". Il empêche le formulaire Echo gynéco de fonctionner. Il peut être résolu de la façon suivante :  
Configuration > Données médicales > Données formulaire Echo gynéco > 407 	Indication - Annexes > Éditer.  
Il suffit à "Valeur par défaut" de remplacer 'Z ' : '' par 'Z' : '', c'est à dire de supprimer l'espace après le Z et son '.  

Un second bug empêche une prévisualisation dans l'historique de certaines lignes non encore imprimées. Déclencher la génération du PDF lié résout le problème pour la ligne concernée (recharger la page).

### Tester la signature sur tablette 
Rechercher une patiente particulière sur l'écran de recherche. Cliquer au regard de son identité sur l'icône représentant un stylo sur une tablette. La ligne flashe en vert pour spécifier que l'opération est réussie.
Ouvrir ensuite un navigateur, celui de votre ordinateur ou celui d'une tablette bien réelle, sur http://ADRESSEIP/public/signer/ 
Suivre la procédure et ouvrir enfin le dossier patient concerné pour y retrouver le consentement enregistré. 

