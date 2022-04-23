Pdf Generation Tool (PGENTO)
============================

Brief description
-----------------

This tool is intended to give a halfway alternative to the complexity of the Latex language and the high simplicity of Markdown.  
The syntax created to match this software have been highly influenced by Markdown itself.  


Detailed description
--------------------

The PGENTO Language and tool, are intended to give a tool to easily write all sort of documents. The objective is to make any kind of complexity trivial, and the ability to highly customize the document to write.  
The pseudo-language is written to make its learning as easy as possible, and its tags are selected to be the most intuitive.

Pseudo-language syntax
----------------------

Notes (visible dans le pdf)             : `!>Contenu de la note<!`                              Multiligne  
Description :  

Commentaire (invisible dans le pdf)     : `!/* */!`                                             Multiligne  
Description :  

bloc code                               : `!{char* var =  ma variable de code}!`                Multiligne  
Description :  

gras                                    : `!&texte en gras&!`                                   Multiligne  
Description :  

italique                                : `!/texte en italique/!`                               Multiligne  
Description :  

sousligné                               : `!_texte souligné_!`                                  Multiligne  
Description :  

barré                                   : `!--texte barré--!`                                   Multiligne  
Description :  

paragraphe                              : `!"texte dans un paragraphe"!`                        Multiligne  
Description :  

titre de document                       : `% Titre du Document de syntaxe %`                    Ligne entiere  
                                          `~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~`  
Description :  

titre de partie                         : `!<NIVEAU>[NUMEROTATION]- Texte du titre`             Ligne entiere  
                                          `=======================================` Niveau 1  
                                          `---------------------------------------` Niveau 2  
                                          `_______________________________________` Niveau 3  
Description :  
NIVEAU correspond au niveau du titre, sa valeur peu aller de 0 à 99  
NUMERO correspond au numéro du titre, sa valeur est au format "XX.[XX.]" le nombre de "[XX.]" correspond au niveau du titre  
Le soulignement est optionnel et se limite aux 3 premiers niveaux  

liste à points                          : `!(*)`                                                Ligne entiere  
Description :  

liste numérotée                         : `!NUMERO`                                             Ligne entiere  
Description :  
NUMERO correspond à l'indice de la ligne. il prend uniquement des caractères numériques  

ligne horizontale                       : `!---!`                                               Ligne entiere  
Description :  
Le nombre de "-" doit être de 3 minimum et n'a pas de limite maximale  

saut de page                            : `!+++!`                                               Ligne entiere  
Description :  
Le nombre de "+" doit être de 3 minimum et n'a pas de limite maximale  

tableau                                 :                                                       Autre  
~~~
![==================================================  
%=========#============#===============#===========%  
|         |            |               |           |  
|         |            |               |           |
%=========#============#===============#===========%
|         |            |               |           |
|         |            |               |           |
+---------+------------+---------------+-----------+
|         |            |               |           |
|         |            |               |           |
|         |            |               |           |
####################################################
!]==================================================
~~~
Description :  
Les balises `![` et `!]` servent à identifier le début d'un bloc contenant un ou plusieurs tableaux. La présence de caractères *=* est   optionnelle.  
la balise `%` indique le début et la fin de la premiere ligne, permettant de délimités les points d'arret pour determiner le nombre de   colonnes.  
la balise `#` permet de determiner le nombre de colonnes. Ainsi que la présence d'une ligne d'entête. mise en répetition, elle définie la fin   du tableau  
la balise `+` permet de connaitre la position d'une case.  

insertion d'url (image, site, etc...)   : `!@`                                                    Multiligne  
Description :  

lien dans le fichier                    :                                                       Multiligne  
Description :  

Input file example
------------------

This File is intended to give an example for future users as much as to give a testing input for the developers.

~~~~~~~~~~
% Fichier exemple %
\~~~~~~~~~~~~~~~~~
!<1>[1]- Premiere partie : Description du projet. Ce nom de partie est volontairement trop long
===============================================================================================

!"
Voici la premiere partie de mon fichier. Ici j'explique comment je vais fonctionner.
Ce paragraphe est identifie grace aux caracteres '!' et '"' dans cet ordre.
Ce paragraphe se termineras quand le programme d'analyse rencontreras les caracteres
'"' et '!' dans cet ordre.
"!

!" Ici le paragraphe commence sur la meme ligne que le mot cle de debut de paragraphe.
Les paragraphes commencent avec un ecart sur la premiere ligne.
"!

!<2>[1.1]- Premiere sous partie de la premiere partie
-----------------------------------------------------

!"
Dans cette premiere sous partie, on va introduire les traitements speciaux tels que
le soulignement ou les caracteres italiques.
Les portions de phrases !/en italiques/! sont precedees des caracteres '!' et '/' et suivis des caracteres '/' et '!'. Voila, la ca depasse
Les portions !_soulignees_! sont precedees des !_caracteres_! '!' et '_' et suivis des caracteres '_' et '!'.
Les portions !&en gras&! sont precedees des !&caracteres&! '!' et '&' et suivis des caracteres '&' et '!'.
Il est possible de mettre en !&!/gras et italique/!&! une meme portion.
tout comme il est possible de mettre en !&!_gras souligne_!&!.

ààààààèèèèèèè
ééééééééééééééééççççççççççççç
"!

!<2>[1.2]- deuxieme sous partie de la premiere partie
-----------------------------------------------------

!<3>[1.2.1]- Partie de niveau 3
_______________________________

!<4>[1.2.1.1]- Partie de Niveau 4
!<4>[1.2.1.2]- Partie Deux de Niveau 4

!<3>[1.1.2]- Partie 2 de niveau 3
_______________________________

!<4>[1.1.2.1]- Partie de Niveau 4
!<4>[1.1.2.2]- Partie Deux de Niveau 4
!<2>[1.3]- troisieme sous partie de la premiere partie
-----------------------------------------------------


!<1>[1]- Deuxieme partie : Quelques autres exemples
===================================================