# Philosophie de conception de MedShakeEHR

## Stockage des données

### Un stockage sans limites grâce à un modèle de données

La plupart du temps, quand on regarde comment sont construites les applications qui gèrent des données sur les personnes, qu'il s'agisse d'EHR ou pas, on se trouve devant des tables de base de données bien structurées (une colonne pour le nom, une colonne pour le prénom, une colonne pour la date de naissance) et surtout parfaitement rigides !
Ainsi s'il s'agit du jour au lendemain de stocker une nouvelle donnée, par exemple le prénom de la belle-mère, il faut agir profondément dans le système en modifiant la base de données. 

MedShakeEHR est construit dès le départ pour aller totalement à l'encontre de ce principe pour obtenir une flexibilité absolue, et donc une certaine universalité dans les possibilités offertes. Il stocke toutes ses données dans une unique table qui, de façon caricaturale, lie le type de la donnée (identifié par une valeur numérique) à une valeur.  

Imaginons la patiente Karen PAGE née le 01/04/1964.  
MedShake stockera ces informations dans la table des données de la façon suivante :  
2 => PAGE  
3 => Karen  
8 => 01/04/1964  

Bien sûr le type 2 qui correspond au nom de famille ne tombe pas du ciel. Ce chiffre est là parce que vous avez construit (ou nous l'avons fait pour vous dans un module que vous utilisez) votre modèle de données et que le champ Nom de famille s'est vu attribuer l'index n°2 par le système. 

Cela veut dire que si un jour, vous avez besoin de connaitre et de recueillir une nouvelle information sur votre patient, par exemple le nom de son employeur, vous la créerez en un clic dans la configuration du logiciel. Le système lui attribuera un index chiffré (par exemple 250) et quand vous entrerez cette donnée sur sa fiche, il sera stocké en base dans une nouvelle ligne :    
250 => Nelson & Murdock    

### Un stockage tout en finesse

Vous l'aurez donc compris, dans MedShakeEHR, on peut stocker tout est n'importe quoi tant qu'on a défini un modèle de données pour cela. S'il vous plait de définir un modèle de données pour chaque mandibule avec la présence de chaque dent, alors faites-le (nous reviendrons plus bas sur comment on exploite le modèle créé) ! 

Mais stocker des données est une chose, gérer leur péremption en est une autre. Dans un modèle rigide de stockage comme il a été évoqué en contre-exemple de ce que fait MedShake, on remplace souvent la donnée sans autre forme de procès. Si demain votre patiente Karen PAGE se marie, on supprime PAGE de la table et on le remplace par son nouveau nom. Au mieux un système souvent compliqué stocke la valeur précédente au fin fond d'une table de sauvegarde. 

Dans MedShakeEHR, rien de tout cela. Quand vous créez dans votre modèle de données un champ, par exemple la tension artérielle, vous définissez aussi pour ce champ une durée de vie. Dans le cas présent de la tension, vous pourriez indiquer 60 secondes. 
Ainsi si vous notez la tension de votre patiente dans son dossier, pendant 60 secondes la valeur indiquée est modifiable. Toute saisie remplace la précédente. Mais au-delà de 60 secondes, une nouvelle ligne est créée et la valeur précédente est marquée en base comme "périmée".  
Vous l'avez saisi : voilà un bel historique qui se constitue sans même que vous ayez à y penser.  

Un mot sur un cas particulier : MedShakeEHR étant multiutilisateur, il faut préciser ici que la donnée entrée par un utilisateur X ne peut être supprimée par Y : une nouvelle ligne est toujours créée dans ce cas.  

## Exploiter le modèle de données

### Récolter des données : tout est formulaire !

Quand on crée un modèle de données, c'est pour pouvoir l'exploiter ! Et pour fournir des données, disons-le autrement dans le contexte qui nous intéresse ici, pour remplir un dossier patient, il faut un formulaire qui permet la saisie ! 

C'est là qu'intervient le second gros atout de MedShakeEHR : son outil de génération automatique de questionnaire à partir du modèle de données.  
J'ai décidé de faire relativement simple : je suis nutritionniste et pour mes consultations, je ne souhaite recueillir qu'un motif de consultation, un poids, une taille, puis quelques remarques écrites librement. Pour cela dans mon modèle de données j'ai créé les champs motif, poids, taille, observation libre. Comme je suis malin, j'ai aussi ajouté IMC ... mais nous y reviendrons.  
J'ai par la suite basculé dans l'éditeur de formulaire, j'en ai créé un nouveau intitulé "consultation simple" et j'ai rentré en respectant la syntaxe l'index numérique de chaque champ à la position où je souhaitais qu'il apparaisse à l'écran : en première ligne le motif sur toute la largeur. En deuxième le poids, la taille et l'IMC. En dernière ligne, les observations libres sur toute la largeur également.  
J'ai validé, ma création et je suis retourné dans un dossier patient. J'ai regardé mon formulaire prêt à l'emploi. 

Mais comme je suis feignant, vous ne pensiez tout de même pas que j'allais calculer à chaque fois l'IMC ?!
MedShake EHR m'a attribué un identifiant chiffré pour mon formulaire de consultation simple, le 5. J'ai créé un fichier JavaScript 5.js qui est automatiquement activé à chaque fois que j'utilise ce questionnaire : dès que poids et taille sont présents, l'IMC s'affiche puis se sauvegarde quand je valide ma consultation. 

Voilà comment sur MedShakeEHR on passe d'un modèle de données à des formulaires interactifs. 

Cela est tellement pratique que tout dans le logiciel se base sur ce modèle : paiement, modèle de courrier, indexation des documents reçus ... même le formulaire de login des utilisateurs ...

## Transformer et exporter les données 

Recueillir des données est une chose, mais en général quand elles sont saisies il faut bien les transformer pour les exporter de la base de données vers une autre forme. La plupart du temps, cela se traduit par en générer des versions imprimables.

Sur ce point MedShakeEHR est assez simple : quand on souhaite transformer le résultat d'un formulaire, que cela soit une ordonnance, les données d'une consultation ou d'un examen, on extrait l'ensemble des données enregistrées pour le patient concerné et on incruste le tout dans un modèle pré déterminé (template).  
Pour ce faire, MedShakeEHR ne réinvente pas la roue, il utilise du solide. L'ensemble des modèles sont des templates au format Twig, c'est à dire du HTML dans lequel on a ajouté des tags pour placer nos données au bon endroit. 
Le HTML généré au final quand Twig a fait son job, a un double avantage : il peut être affiché à l'écran, mais il peut aussi être transformé en PDF facilement (Dompdf). 

On peut résumer les choses ainsi :  
extraction des données => action de Twig => HTML final pour affichache ou génération d'un PDF.

Pour les plus amateurs de technique, on signalera qu'une étape supplémentaire existe juste avant de demander à Twig d'agir. Ainsi il est possible, formulaire par formulaire ou type de donnée par type de donnée, de faire calculer par MedShake tout un tas de données complémentaires qui serviront dans la version finale du document. Souvenez-vous par exemple de l'IMC dans l'exemple cité plus haut. Nous aurions pu le faire calculer uniquement à ce stade (voir la class msModuleDataCourrier propre à chaque module, qui agit le plus souvent de concert avec la class msModuleCalcMed).  
C'est ce processus qui sert à convoquer des données récoltées lors d'examens antérieurs ou des antécédents pour s'en servir au moment présent. 


A suivre !