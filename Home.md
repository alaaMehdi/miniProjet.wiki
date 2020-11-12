Welcome to the miniProjet wiki!

Sommaire
Remerciement	1
Introduction générale	1
1. Etude préalable	2
Introduction	2
1.1. Etude de l’existant	2
1.2. Description de l’existant	4
1.3. Critiques de l’existant	4
1.4. Solutions proposées	5
Conclusion	5
1. Spécification de besoin	6
Introduction	6
1.1. Etude des besoins	6
1.2.	Besoins fonctionnels	6
1.3.	Besoins fonctionnels	7
Conclusion	8
3. Infrastructure informatique	9
Introduction	9
3.1. Equipement matériel	9
3.2. Logiciels utilisés	10
3.3.	Environnement matériel électroniques	11
Conclusion	15
4. Etude préalable	16
4.1. Etude conceptuelle	16
4.2. Développement de la solution finale	18
Conclusion	20






 
Liste des figures

Figure 1. Schéma explicatifs d’un système sécurité	3
Figure 2. Schéma explicatifs d’un système d’alarme	4
Figure 3. Critique de l’existant	5
Figure 4. Système configurable via application mobile	7
Figure 5. Caractéristique du PC1	9
Figure 6. Caractéristique du PC2	9
Figure 7. Logiciels	10
Figure 8. Microcontrôleur « Arduino UNO »	11
Figure 9. Module « ESP8266 »	12
Figure 10. Capteur de mouvement	13
Figure 11. Capteur laser	14
Figure 12. Image d’un bipeur à fréquence fixe	15
Figure 13. Image d’un bipeur à fréquence variable	15
Figure 14. Diagramme Use Case PV-Guard	16
Figure 15. Diagramme de Classe PV-Guard	17
Figure 16. Diagramme séquance	17
Figure 17. Diagramme d’activité PV-Guard	18
Figure 18. Système Simuler	19
Figure 19. Système Réel	19
 

Remerciement

Tout d’abord, nous remercions ALLAH, notre créateur, de nous avoir donné la force, la volonté et le courage afin d’accomplir ce travail modeste.

Nous tenons à exprimer également notre sincère gratitude à notre Prof. Mlle. MAHMOUDI Rihem qui, par ses conseils éclairés et ses encouragements permanents, ont dirigé notre travail avec intérêt. Qu’il trouve ici le témoignage de notre profonde reconnaissance.

Nos remerciements vont aussi à toute la filaire « FIA02 Génie logiciel » pour les bons moments que nous avons passés.

 
Introduction générale

L’utilisation de la technologie devient une nécessité qu’on ne peut pas l’ignorer. En effet, l’évolution des téléphones qui deviennent des smartphones avec des caractéristiques énormes, les services à distance (IOT abréviation du mot anglaise « Internet of Things ») qui permet de disposer des fonctions évolués en interconnectant des objets, aussi le développement des cartes programmables associées aboutit à des systèmes offrant plusieurs services pour répondre aux besoins de l’utilisateur. 

C’est dans ce contexte, nous avons décidé de développer un système de surveillance avec émission d’alarme à distance dont le principal objectif est de concevoir et réaliser ce produit.

Le présent rapport retrace l’ensemble des démarches de notre mini projet et comporte quatre grandes parties :

	Le premier chapitre intitulé Etude préalable sera consacré à la présentation du notre mini projet, ainsi que l’étude de l’existant qui vise à la description et le critique de l’existant enfin nous avons abordé les solutions proposées. 

	Le deuxième chapitre intitulé « Spécification des besoins » sera dédié à la description du système, y compris la spécification des besoins.

	Le troisième chapitre sera consacré à la présentation des différents outils et langages de programmes utilisés, ainsi que la liste du matériel utilisé et ses caractéristiques techniques.

	Dans le dernier chapitre, intitulé Conception et Réalisation sera consacré à identifie les acteurs principaux qui interagissent avec le système à développer, ainsi on met l’accent sur l’aspect conceptuel de l’application enfin nous avons présenté les interfaces principales de l’application réalisée.    
1. Etude préalable
Introduction 
Dans ce chapitre nous allons décrire le cadre général de notre mini projet. On donne la problématique du système existant et les solutions proposées.
1.1. Etude de l’existant
L’étude de l’existant permet de déterminer les points faibles et les points forts d’un produit actuel pour pouvoir déterminer les besoins de la sécurité, en vue d’en prendre en considération lors de la conception et la réalisation d’un système.
Dans cette partie, nous allons détailler les limites de la solution actuelle. Ensuite, nous allons présenter les meilleures solutions proposées. Pour bien assimiler notre projet on définit la technologie que nous avons utilisée « Internet of Things », après cela on présente le système de sécurité, le système d’alarme et la surveillance.

•	Qu'est-ce qu'un internet des objets (Internet of Things) ? 
L’internet des objets (IOT) est une infrastructure mondiale pour la société de l'information, qui permet de disposer de services évolués en interconnectant des objets (physiques ou virtuels) grâce aux technologies de l'information et de la communication interopérables existantes ou en évolution. 

•	Qu'est-ce qu'un système de sécurité ? [1]
Un système de sécurité est un ensemble d'éléments mis en place permettant de détecter une situation de danger potentiel et d'en prévenir les conséquences. De manière générale, il se compose de pièces de détection, d'un module de contrôle et d'un avertisseur. L'efficacité du système est nettement améliorée lorsque celui-ci est relié à un centre de télésurveillance, car c'est ce qui assure une intervention rapide des autorités compétentes et, par conséquent, une sécurité accrue.


 

Figure 1. Schéma explicatifs d’un système sécurité

•	Qu'est-ce que la surveillance ? [2]
La surveillance est la fonction d’observer les activités humaines. Dans le domaine purement technique, on parle aussi de supervision ou de monitoring.

•	Qu'est-ce qu'un système d’alarme ? [3]
Un système d’alarme est un dispositif de sécurité visant à avertir (le plus souvent à l’aide d’un signal sonore) le propriétaire de la mise en danger du lieu où est installée l’alarme. Le but d’un système d’alarme est donc d’envoyer une information grâce à un signal afin de provoquer une réaction (intervention des services de secours, fuite du voleur, … etc.). 
Pour cela, une reconnaissance de la situation comme un danger doit pouvoir être effectuée par le système.

 

Figure 2. Schéma explicatifs d’un système d’alarme

1.2. Description de l’existant
La sécurité revêt une importance primordiale pour toutes les entreprises, domiciles ou bien les domaines d’agriculture. Celle-ci a toujours été présentée dans l’histoire humaine. Un système d’alarme contre intrusion peut informer les responsables d’un intrus, à distance et alors de garantir la sécurité des personnes et/ou matériels.
1.3. Critiques de l’existant
Il existe plusieurs systèmes de sécurité utilisés aujourd’hui pour assurer la surveillance, et parmi lesquels on peut citer :
•	Un système de sécurité antivol qui protège l'entreprise ou la résidence contre les tentatives de vol et les intrus. 
•	Un système de contrôle d’accès qui limite l'accès à des personnes préautorisées pour des salles d'entrainement ou laboratoires pour des raisons de confidentialité. 
Nous avons remarqué que chaque système est indépendant de l'autre. Aussi la technologie de l’internet of things n’est pas bien exploitée dans les domaines de sécurité. Cela peut causer des problèmes comme le manque de suivi, la gestion et la configuration des systèmes commandés à distance.

 
Figure 3. Critique de l’existant

1.4. Solutions proposées
Pour résoudre les problèmes des systèmes actuels, on va concevoir un système électronique autonome complet de surveillance et de détection qui assure la protection des panneaux photovoltaïques contre les intrusions. 
Ce système va être équipé de plusieurs capteurs qui vont être installées dans les terrains pour la surveillance et d’un système d’alarme aussi en utilisant des détecteurs de mouvements et des détecteurs de laser…etc. 
Pour la commande de ce système, on utilisera une application mobile hybride qui permet de contrôler le fonctionnement du système à distance


Conclusion
Après avoir présenté le projet et la problématique du système. Aussi nous avons donné une vue globale sur l’internet of things, les systèmes d’alarmes, les systèmes d’intrusion et la surveillance en générale. 
1. Spécification de besoin
Introduction 
Dans ce chapitre, nous présentons une analyse fonctionnelle pour répondre aux besoins des systèmes.
1.1. Etude des besoins
L'étude des besoins est une phase indispensable dans le cycle de vie d’un produit et aussi une étape importante pour la réalisation d’un système. En outre l’adéquation entre les besoins de l’utilisateur et les traitements envisagés au niveau de ses opérations permet d’assurer la réussite de l’application et sa future utilité. De ce fait cette étape constitue la base de départ de notre projet. 
Les besoins de l’application se divisent en des besoins fonctionnels et non fonctionnels.

1.2.	Besoins fonctionnels 

Ces besoins répondent aux points précis du cahier de charge et prennent en considération, surtout, les besoins de l'utilisateur. En effet, notre système doit fournir un ensemble de fonctionnalités aux utilisateurs, il permettra de :
	Surveiller les terrains où il est installé contre l’intrusion des panneaux photovoltaïques en se servant des capteurs et des détecteurs :
o	Le système détecte les intrusions et les mouvements par des capteurs spéciaux et atteindre les personnes concernées.
o	Le système assure la garde des panneaux par un détecteur de laser.
o	Le système détecte les états dangereux lance l’alarme.

	Assure le contrôle de la serrure en mettant des restrictions et des limitations pour les utilisateurs.
o	Limite l'accès à des personnes préautorisées.
	Contrôler le système par une application mobile, pour faciliter la mise en marche et la configuration du système et pour permettre d’afficher les différents états.
o	Application mobile peut se connecter avec le système.
 Figure 4. Système configurable via application mobile
1.3.	Besoins fonctionnels 

Les besoins non fonctionnels sont celles qui ne portent pas d’une grande importance pour les fonctionnalités du système mais qui sont relatifs à son bon fonctionnement. Ils décrivent toutes les contraintes techniques, ergonomiques et esthétiques auxquelles est soumis le système pour sa réalisation.

En ce qui concerne notre système, nous avons dégagé les besoins non fonctionnels suivants :
•	Performance : Le système doit répondre aux fonctionnalités de base d’une façon optimale et dans un temps minimal doit être assure la continuité de fonctionnement.
•	Temps de réponse : Toute instruction demandée par le système ne dépassera pas le délai de 1 milliseconde à 5 secondes de traitement.
•	Fiabilité: 
	Système avec des composants de petite taille ayant un poids léger pour une simple installation ainsi que facile à maintenir et les remplacer dans le cas d’une panne 
	Application mobile avec un risque minimal d’erreur.
•	Sécurité : Accès personnalisé et connexion sécurisé.
•	Ergonomie : L’application devrait présenter des interfaces graphiques compréhensible et conviviales en respectant la charte graphique.
•	Simplicité : L'application devrait présenter des interfaces graphiques simples à manipuler pour tous les types d'utilisateurs (pas forcément informaticiens).

Conclusion 
On a cité dans ce chapitre les spécifications des besoins de notre système qui se décomposent en deux types ; fonctionnels et non fonctionnels. Ainsi, ces besoins visent à avoir un projet fiable en admettant des spécificités par rapport aux concurrents. 
 
3. Infrastructure informatique
Introduction 
Une étape intéressante de ce projet était la mise en place de l’environnement matériel et logiciel nécessaire pour la conception, le développement et le test de l’application. Dans ce qui suit, nous présenterons l’environnement logiciel et matériel exploité dans notre projet.
3.1. Equipement matériel
Lors de la réalisation du projet, nous avons utilisé les matériels comme le montre le figure ci-dessous :

Marque	SAMSUNG
Modèle	RV520
Processeur	Intel ® Core ™ i7-2670QM CPU @ 2.20GHz
Disque dur	120 GO SSD
Mémoire vive (RAM)	16.00 GO
Système d’exploitation	Windows 10 Pro (RedStone)
Type du système	Système d’exploitation 64-bits (x64)

Figure 5. Caractéristique du PC1

Marque	HP
Modèle	Pavillon G6
Processeur	Intel ® Core ™ i3-8005U CPU @ 2.50GHz
Disque dur	500 GO 
Mémoire vive (RAM)	12.00 GO
Système d’exploitation	Windows 10 Pro (RedStone)
Type du système	Système d’exploitation 64-bits (x64)

Figure 6. Caractéristique du PC2


3.2. Logiciels utilisés
Arduino IDE	StarUML	VSCode	Proteus


 	

Figure 7. Logiciels

•	Arduino IDE : Le Logiciel Arduino open source (IDE) est une application Java, libre et multi-plateforme, servant d'éditeur de code et de compilateur, et qui peut transférer le firmware et le programme au travers de la liaison série (RS-232, Bluetooth ou USB selon le module). Le langage de programmation utilisé est le C, lié à la bibliothèque de développement Arduino, permettant l'utilisation de la carte et de ses entrées/sorties. La mise en place de ce langage standard rend aisé le développement de programmes sur les plates-formes Arduino, à toute personne maîtrisant le C ou le C++.

•	 StarUML  : est un logiciel de modélisation UML, qui a été "cédé comme open source" par son éditeur, à la fin de son exploitation commerciale (qui visiblement continue ...), sous une licence modifiée de GNU GPL. Aujourd'hui la version StarUML V3 n'existe qu'en licence propriétaire. StarUML gère la plupart des diagrammes spécifiés dans la norme UML 2.0.

•	VSCode : Visual Studio Code est un éditeur de code extensible développé par Microsoft pour Windows, Linux et macOS1.

•	Proteus 10 Professional (ISIS) : Proteus est une suite logicielle destinée à l'électronique. Développé par la société Labcenter Electronics, ainsi que logiciel ISIS de Proteus est principalement connu pour éditer des schémas électriques. Par ailleurs, le logiciel permet également de simuler ces schémas ce qui permet de déceler certaines erreurs dès l'étape de conception. 

3.3.	Environnement matériel électroniques

Nous passons en revue l'ensemble des matériels utilisées pour la réalisation de ce projet. Nous avons alors disposé de: 
•	Microcontrôleur (Arduino)
•	ESP8266
•	Capteur de movement
•	Capteur laser : 
o	LDR 
o	Laser
•	Bipeur (SONNEUR)

•	Microcontrôleur « Arduino UNO » : Arduino, et son synonyme Genuino2, est une marque qui couvre des cartes électroniques matériellement libres sur lesquelles se trouve un microcontrôleur (d'architecture Atmel AVR comme l'Atmega328p, et d'architecture ARM comme le Cortex-M3 pour l'Arduino Due).


 

Figure 8. Microcontrôleur « Arduino UNO »

Caractéristiques d’un microcontrôleur « Arduino UNO » :
	Famille / Série de contrôleur : ATmega.
	Vitesse de processeur : 16MHz.
	Taille de mémoire programme : 256Ko.
	Taille mémoire, RAM : 8Ko.
	Nombre de broches : 100Broche(s).
	Type de boîtier MCU : TQFP.
	Nombre d'E/S : 86E/S.
	Type d'interface embarquée : I2C, SPI, USART.
	EEPROM : 4Ko.
	Architecture : RISC avancée.
	Registres : 32 x 8 à usage général.

•	 Module « ESP8266 » [21] : Le module ESP8266  est un circuit intégré à microcontrôleur avec connexion Wi-Fi développé par le fabricant chinois Espressif.
 Il permet à l'origine de s'interfacer en serial avec d'autres périphériques et donc de faire de l'UART vers Wifi. Par exemple pour qu'un Arduino puisse se connecter à Internet pour récupérer la météo, ou envoyer la température d'un radiateur.
Son faible coût et ses capacités croissantes (Firmwares alternatifs, nouvelles versions hardware) ont font un candidat sérieux pour tous les « objets connectés ».

 

Figure 9. Module « ESP8266 »

Caractéristiques du module « ESP8266 » :
	Famille / Série de contrôleur : Tensilica Xtensa LX106.
	Vitesse de processeur : 80MHz.
	CPU : 32-bit RISC.
	Taille de mémoire programme : 96 KB.
	Taille mémoire, RAM : 64 KB.
	Nombre d'E/S : 4 GPIO pins.
	Type d'interface embarquée : I2C, SPI, USART.
	Wi-Fi : IEEE 802.11 b/g/n.
o	Commutateur intégré TR, amplificateur de puissance et réseau d’adaptation.
o	Authentification WEP, WPA/WPA2 ou réseaux ouverts.

•	Capteur de « Mouvement » : Les capteurs de mouvement et de présence sont équipés pour détecter des sources de chaleur en mouvement dans leur zone de détection. Chaque objet, en particulier le corps humain, émet un rayonnement thermique dont l‘intensité est fonction de sa température de surface. Le rayonnement thermique, aux températures habituelles, fait partie du domaine des rayons infrarouges, invisibles pour l‘œil humain. Le capteur de mouvement est intégré dans un système de protection contre les intrusions dans une habitation, une entreprise, une usine, etc. Il fait partie des techniques employées par la domotique.

 

Figure 10. Capteur de mouvement

Caractéristiques du capteur de mouvement :
	Type : infrarouge (IR).
	Sensibilité : réglable.
	Temps de réponse : temps réel.
	Distance de détection : environ 7m.
	Angle de détection : moins de 120°.
	Alimentation : de 4,5V à 20V.
	Consommation en veille : moins de 50µA.
	Signal de détection : Numérique 
o	3,3V HIGH, 
o	0V LOW.
	Taille : 3.3cm x 2.5cm x 2.5cm.

•	Capteur laser : Le capteur laser consiste en deux composants séparés : un émetteur et un récepteur. L'émetteur émet un faisceau laser fin, qui est reçu par le récepteur. Comme la plupart de capteurs de détection avec faisceau laser, son principe est simple : lorsque le faisceau laser est coupé par le passage d’un objet, ou d’une personne, le capteur le détecte et en informe l’utilisateur. Le capteur laser utilisé pour limiter l’accès aux chambres ou laboratoires tant que le système est activé.

 
Figure 11. Capteur laser

•	Bipeur : Un bipeur est un élément électromécanique ou piézoélectrique qui produit un son caractéristique quand on lui applique une tension : le bip. Certains nécessitent une tension continue, d’autres nécessitent une tension alternative. Concernant les types de bipeurs les plus répandus.
o	Bipeur à fréquence fixe

 

Figure 12. Image d’un bipeur à fréquence fixe

o	Bipeur à fréquence variable

 

Figure 13. Image d’un bipeur à fréquence variable

Conclusion
Le processus de développement informatique a besoin d'un environnement logiciel ainsi que les équipements matériels. Ce chapitre est donc été consacré à la présentation de l'infrastructure informatique (matériel et logiciel) nécessaire. 
4. Etude préalable
4.1. Etude conceptuelle
La conception de toute application informatique n’est autre que le fruit d’efforts pour avoir une bonne spécification. D’ailleurs, il est de plus en plus difficile de garantir la bonne qualité d’une conception sans avoir une bonne spécification puisqu’il s’agit d’une réponse au problème posé. 
Nous allons appuyer sur la langage de modélisation UML[ ] en appliquant la méthodologie en IID[ ] afin d’accélérer le cycle de développement et de s’adapter aux changements.
a.	Diagramme des cas d’utilisations 
Ce diagramme des cas d’utilisations simule le fonctionnement du système PV-Guard.
 
Figure 14. Diagramme Use Case PV-Guard

b.	Diagramme de classe 
Le diagramme de classe est une description statique du système focalisé sur le concept de classe et d’association. Une classe décrit les responsabilités, le comportement et le type d'un ensemble d'objets. Les éléments de cet ensemble sont les instances de la classe.

 
Figure 15. Diagramme de Classe PV-Guard

c.	Diagramme de séquence 
 
Figure 16. Diagramme séquance

d.	Diagramme d’activité



















Figure 17. Diagramme d’activité PV-Guard


4.2. Développement de la solution finale
a.	Système Simuler




 
Figure 18. Système Simuler

b.	Système Réel

 
Figure 19. Système Réel

Conclusion 
Au cours de ce chapitre, nous avons présenté les différentes phases de la réalisation. Nous avons exposé certains imprimes écrans témoignant les différentes facettes de l’application.
 

Conclusion générale et perspectives

Dès l’aube de l’humanité, l’homme cherche à se protéger et à protéger ses propriétés contre toute sorte de risques naturels ou humains. Nous nous sommes intéressés à travers ce projet à développer un système de sécurité permettant à protéger les propriétés contre les voleurs et l’intrusion, et contrôlable via une application mobile développé sur les plateformes Android et iOS. 
 
La méthode utilisée repose sur le fait d’installer des capteurs à multi-paramètres (mouvement, laser …), et les relier à notre système qui gère l’ensemble de ces détecteurs et déclenche, en fonction de la situation, une certaine signalisation d’alarme et agit convenablement à chaque événement détecté.  

En termes de qualité et de prix, ce système assure une bonne performance comparée à d’autres types présents sur le marché tout en gardant un coût de fabrication très abordable. Ceci nous a permis d’envisager sa commercialisation sur le marché tunisien. 
 
Finalement, en perspectives, notre système est extensible, on peut l’améliorer en lui ajoutant quelques fonctions comme la vidéosurveillance par une caméra IP, pour le rendre fiable et plus compétitif.
