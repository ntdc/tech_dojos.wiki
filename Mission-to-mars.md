* Famille: Pattern SOLID (sans le D)
* Language: Java
* Package: com.ntatc.katas.mars

Ce kata très apprécié se base sur la mission vers mars de 2020 avec le rover et l'hélicoptère

2 modules sont posés sur Mars :
* par rapport à une position 3D (origine en bas, à gauche) ;
* possédant une direction (nord, sud, est, ouest).

Ils peuvent avancer et reculer d'une case, suivant la position qu'il possède :
* le rover est un module qui roule ;
* l'hélicoptère est un module qui vole, et peut donc également monter et descendre d'une case, peu importe sa direction ;

Une sonde, tournant autour de Mars, peut demander à chaque module de se mettre en position de récupération :
* dans le cas de l'hélicoptère, celui-ci se pose alors au sol ;
* activation d'un booléen "pretPourRecuperation" pour les deux modules.

### Le programme 
* écrit en TDD et possède donc une couverture à 100%
* cependant, 4 principes SOLID ne sont pas respectés.

### L'exercice
* détecter les 4 violations
* rendre le programme SOLID ;
* ajouter la direction "nord ouest", et faire avancer/reculer les deux modules suivant cette direction.

### La solution