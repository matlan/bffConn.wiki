### Version 0.60
03/01/2017<br>
* Mise à jour de la version du SQL connector et ajustement des paramètres de façon à supporter l'encodage UTF-8 à 4 bytes, ce qui permet l'utilisation des emojis unicode.

### Version 0.59
24/11/2015<br>
**Attention**: ce release a été effectué prématurément suite à des pressions extérieures, la qualité n'est pas garantie.
* Retrait du décodage des URL rendu désuet lors de l'édition des messages existants, qui empêchait le fonctionnement lorsque le message édité contenait le symbole %.
* Ajout d'une vérification suite à l'édition d'un message existant pour vérifier si le texte a changé. Si tel n'est pas le cas, le texte de la boîte de message correspondante ne sera pas rafraîchi, ce qui évitera des réinitialisations inutiles des vidéos youtube embedded et des OG tags déjà résolus.

### Version 0.58
02/11/2015<br>
* Retrait du menu des avatars sur mobile: les icones de l'en-tête élargies permettent maintenant le clic direct à l'instar de la version desktop.
* Retrait de l'item "Fermer" du menu d'options sur mobile. Comme le bouton d'ouverture du menu en permet aussi la fermeture, cet item était devenu redondant.
* Ajout du numéro de version dans le menu mobile.
* Ajout de la localisation en sous-titre dans le menu mobile et correction d'un bug empêchant la sauvegarde de la localisation dans la structure locale.
* Ajout du mode d'affichage courant en sous-titre dans le menu mobile pour uniformiser. Retrait de la fermeture automatique du menu pour cette fonction.
* Retouches cosmétiques mineures.

### Version 0.57
01/11/2015<br>
* Refonte de l'en-tête sur version mobile pour éliminer les boutons de la version desktop et les remplacer par un menu spécifique. La taille des avatars a également été augmentée. 
* Introduction du mode d'affichage _Enhanced Mobile Platform Stylesheet_, qui augmente la taille des polices de caractères de la vue principale pour en faciliter la lecture aux personnes atteintes d'une diminution des capacités visuelles. Le mode d'affichage sélectionné est sauvegardé dans un cookie et sera préservé. Le mode est sélectionné à l'aide de l'option ![](http://srv.lanouette.ca/images/fs.png) du menu. L'étiquette juxtaposée à l'icone ci-mentionnée indique le mode en cours d'utilisation.

### Version 0.56
24/03/2015<br>
* Ajout d'une fonction de conversion des URL en aperçu avec titre et vignette. Lors de l'inclusion d'un lien vers un site externe dans un message, les tags Open Graph seront téléchargés et le message reformaté pour présenter ces données de façon plus esthétique. Points à noter:
  * Bien que l'usage en soit assez généralisé, tous les sites ne fournissent pas les tags Open Graph. Si ceux-ci s'avèrent indisponibles, le lien sera présenté tel qu'antérieurement (URL cliquable).
  * Certains sites ne présenteront que le titre de l'article, sans fournir de vignette. Dans ce cas, le titre sera tout de même reformaté mais aucune image n'y sera attachée.
  * Il est possible d'inclure un ou plusieurs liens dans un même message, ils seront tous reformatés successivement.
  * Il n'est pas nécessaire d'insérer manuellement des sauts de page avant et après les liens, ceux-ci seront insérés automatiquement. 
  * Comme le téléchargement des données Open Graph et celui de la vignette peuvent prendre un certain temps, il est possible que des sauts de position surviennent après quelques secondes, surtout avec une grande quantité de liens.
  * Seul le contenu visuel du message est altéré, les liens originaux sont préservés et visibles lors de l'édition du message. En conséquence, les tags OG devront être traités à nouveau lors de l'édition d'un message. 
  * Les liens déjà postés dans des messages seront aussi traités.
 
* Modification de la détection des liens-saut. Un regex sera maintenant utilisé pour détecter les liens dans le texte, en ignorant les caractères non numériques juxtaposés aux chiffres. Un lien tel que #1234. ou #1234abc sera donc adéquatement détecté, et les caractères n'en faisant pas partie en seront exclus (mais tout de même conservés dans le texte). À noter que le symbole # doit toujours être précédé d'un espace ou encore situé en début de message.

<br>**Modifications spécifiques aux mobiles:**<br>
* Correction d'un problème avec le menu de gestion des messages. Dans certains cas, il était possible que les fonctions éditer et effacer soient inactives même pour l'auteur du message.

### Version 0.55
15/03/2015<br>
* Les URL des avatars des usagers seront maintenant construits en utilisant l'adresse courante de l'application comme préfixe, de façon à aligner le protocole des images (http / https) avec celui de l'application et éviter les warnings de contenu mixte des browsers. À noter cependant que si un lien vers une image non-secure est posté par un usager, les warnings seront tout de même produits. 
* Ajout d'une fonctionnalité de saut vers un message spécifique, fonctionnant comme suit:
  * Cliquez l'octo ou CTRL-O et une boîte de saisie apparaîtra. Saisissez le numéro du message désiré, et l'octo utilisera un de ses tentacules pour tirer la vue des messages vers le numéro de séquence demandé (ESC pour annuler).
  * Si le message requis est déjà en mémoire, le saut sera immédiat. S'il est inférieur au plus vieux numéro de séquence disponible en mémoire, il sera chargé (ainsi que les 10 messages le précédant pour fournir un contexte) et sera ensuite mis en vue.
  * Le saut maximal vers le passé est de 2000 messages sur desktop, 500 sur mobile.
  * Si le message requis est plus récent que le dernier message disponible, la vue retournera au plus récent message.
  * Si le message requis n'est plus disponible car effacé, le premier message subséquent disponible sera sélectionné. 
  * Le message demandé sera mis en surbrillance (encadré rouge) pour en faciliter le repérage. Normalement, il sera placé au haut de la vue, mais il est possible que des éléments affichés en différé (tels des images) dans les messages précédents poussent le message requis vers le bas. Cliquez dans la boîte de saisie pour désélectionner le message.
  * Il est possible d'inclure un lien-saut dans un message, qui provoquera un renvoi automatique au message spécifié. Précédez simplement le numéro de séquence d'un # tel que #12345.
* Ajout d'une fonctionnalité de notification audio d'arrivée de nouveaux messages. Cette fonction est désactivée par défaut. Lorsque mise en service, 3 modes d'opération sont disponibles. Cliquez à répétition sur l'icone de notification pour passer d'un mode à l'autre:<br>
![](http://srv.lanouette.ca/images/speaker_gray32.png) 
Aucune notification sonore (défaut).<br>
![](http://srv.lanouette.ca/images/speaker_blue32.png)
Notification sonore unique hors visibilité. Un timbre sera produit lors de l'arrivée du premier nouveau message après le passage de l'application au mode invisible (tab non sélectionné). Les messages subséquents ne produiront pas de notification.<br>
![](http://srv.lanouette.ca/images/speaker_green32.png)
Notifications sonores multiples hors visibilité. Un timbre sera produit lors de l'arrivée de chaque nouveau message après le passage de l'application au mode invisible. L'arrivée de messages en mode visible ne produira pas de notification.<br>
![](http://srv.lanouette.ca/images/speaker_red32.png)
Notifications sonores multiples. Un timbre sera produit lors de l'arrivée de chaque nouveau message (sauf les vôtres) peu importe la visibilité.

### Version 0.54
08/03/2015<br>
* Migration du projet à GWT2.7
* Refonte complète de certaines vues de façon à en éliminer toute composante smartgwt, ce qui permet d'éliminer définitivement cette librairie du yabe, diminuant de ce fait drastiquement la taille de l'application et donc le temps de chargement et de démarrage. Ceci est notable particulièrement sur mobile. Tant qu'à faire, les vues en question ont été migrées à UiBinder, ce qui facilite grandement la maintenance. Les différences cosmétiques devraient être mineures. Ceci concerne les vues suivantes:
  * Fenêtre des usagers en ligne
  * Fenêtre des messages système (tels que chargement des messages)
  * Dialogue des statistiques
  * Barre d'icones
  * Vue principale (Root DockLayoutPanel)
* Retouches cosmétiques, notamment réduction de la taille de la barre de status des messages par l'élimination de tous les paddings non indispensables, ainsi que quelques ajustement d'alignement. 
* Ajout d'une machine à états au démarrage pour régler les problèmes de synchronisation lors du chargement de l'info des usagers, de status et des messages initiaux. Ceci devrait augmenter la fiabilité du démarrage, en plus d'en accélérer l'exécution.
* Amélioration du processus de chargement des nouveaux messages pour minimiser les délais.
* Ajout d'un chargement forcé des nouveaux messages lorsque la fenêtre retrouve la visibilité, de façon à présenter instantanément tout message non lu à l'usager. Ceci est particulièrement utile sur mobile à cause du polling lent (voir ci-bas). 

Développé sur Chrome et Firefox Linux X86_64. Testé (parfois minimalement) sur Chrome, Firefox et IE11 pour Windows, Chrome, Firefox et Safari pour OSX, Chrome pour Android et Chrome pour IOS.

<br>**Modifications spécifiques aux mobiles:**<br>
* Mise hors-focus forcée lors de la perte de visibilité de la fenêtre, dans le but de cacher le clavier virtuel et de ne l'afficher que si l'usager sélectionne explicitement la boîte de saisie.
* Introduction d'un mode de polling lent: lorsque la fenêtre est à l'avant-plan, la présence de nouveaux messages sera vérifiée aux 2 secondes. Lorsque la visibilité est perdue, ce délai est augmenté à 10 secondes de façon à ménager l'utilisation de bande passante. 

### Version 0.53<br>
* Corrigé les problèmes de layout de la vue des statistiques.
* Ajouté un compteur de caractères à la boîte d'édition de messages.

<br>**Modifications spécifiques aux mobiles:**<br>
* Ajusté les tailles des fontes, la largeur des colonnes, et la taille des icones de la vue des statistiques.
* Ajouté un bouton "Fermer" au bas du dialogue des statistiques, car le X de l'en-tête est vraiment difficile à pogner sur mobile. Le event.cancel() ne marche pas bien, il est possible que le clickEvent soit propagé au DIV sous-jacent. Si ça ne vous dit rien, soyez heureux, des fois c'est mieux de ne pas être conscient...
* Ajouté un nouveau menu facilitant l'accès aux fonctionnalités du message du jour. 
* Remplacé l'icone d'effacement par une efface, ce qui permet de récupérer l'icone "fermer" pour cette fonction, et de faire disparaître le bouton temporaire des menus.

### Version 0.52<br>
* Retrait complet des sélections de style en fonction de la plateforme dans le code. Les styles sont maintenant dans des stylesheets distincts et chargés selon la plateforme détectée (desktop, mobile, iphone). Ceci a pour but de faciliter la maintenance mais ne devrait avoir aucune incidence sur le visuel pour les usagers. Cependant, comme il s'agit d'un changement à haut risque d'erreurs, il y en aura probablement: veuillez signaler toute anomalie spécifique à une plateforme.
* Refonte complète du dialogue d'ouverture de session. Maintenant complètement GWT natif et CSS (exit smartgwt), ce qui facilite les ajustements de taille et permet un aspect plus compact. La taille sur mobile a donc été ajustée de façon à en rendre les éléments lisibles. La fonctionalité demeure la même.

<br>**Modifications spécifiques aux mobiles:**<br>
Les boutons destinés à la version desktop étant difficiles à manipuler sur mobile, de nouveaux menus ont été conçus. Changer la taille des boutons n'était pas viable car trop de changements de layout auraient été impliqués.
* Ajout d'un menu pour sélectionner l'usager destinataire d'un message: appuyez sur n'importe laquelle des images correspondant aux usagers dans le haut de la page et le menu apparaîtra.
* Ajout d'un menu de sélection de fonction générale: appuyez sur n'importe laquelle des images correspondant aux fonctions (localisation, stats, etc.) dans le haut de la page et le menu apparaîtra.
* Ajout d'un dialogue de configuration de localisation: lors de la sélection de la fonction localisation dans le menu mentionné ci-haut, un dialogue en permettant la saisie apparaîtra. Il est possible d'annuler le changement, ou de le valider avec le bouton correspondant ou [ENTER].
* Ajout d'un menu de fonctions spécifique aux messages. Appuyez sur un message (sauf sur l'avatar, qui conserve son ancienne fonction) et le menu apparaîtra, permettant d'étoiler, éditer et supprimer un message. Il est aussi possible d'y consulter le nombre d'étoiles attribuées, ainsi que les noms des donnateurs. Le message sera encâdré en rouge pour en confirmer la sélection, et son numéro de séquence sera affiché dans l'en-tête du menu. Il est possible de sélectionner un autre message sans fermer le menu: ce dernier sera supprimé automatiquement et un nouveau menu sera créé.
* Ajusté la taille de la boîte de saisie et de sa fonte de façon à afficher deux lignes de texte complètes (portrait et landscape).
* Ajouté la possibilité d'annuler une édition de message en appuyant sur l'avatar de la boîte de saisie (ESC n'étant pas rapidement disponible).

### Version 0.51<br>
* Refonte des styles avec CSS-reset pour plus d'uniformité inter-plateformes.
* Localisation en mode clipped pour empêcher le saut de ligne. La partie excédentaire sera cachée (taille de l'excédent dépendant de la largeur d'écran disponible).
* Le curseur sera mis après le @Nick lors de l'insertion
* Le focus de la boîte d'édition sera conservé lors d'un click sur avatar dans la boîte "En ligne". Il y avait condition de course entre le click et le setFocus.
* Fixé la taille des éléments de la barre d'icones nord pour éviter le débordement à droite dépendant du nombre d'usagers présents en mode compact sur desktop.
* Éliminé le resizer de la boîte d'édition et ajusté le layout.
* Retouches cosmétiques
<br><br>**Modifications spécifiques aux mobiles:**
* Retrait du nom dans l'info des messages pour économiser un peu plus d'espace horizontal.
* Ajouts de styles spécifiques au iPhone, qui pour une raison obscure refuse d'honorer certaines tailles de polices/icones:
  * Taille spécifique pour boîte d'édition
  * Taille spécifique pour icones des boîtes de messages (différents portrait / landscape)
  * Taille spécifique pour texte des boutons des boîtes de messages (différents portrait / landscape)

### Version 0.50<br>
* Refonte de la boîte de saisie pour éliminer certains widgets indésirables.
* Grâce au point ci-haut: l'insertion des destinataires @Nick se fait maintenant à la position courante du curseur et non en fin de message. Des espaces seront automatiquement insérés avant et après le destinataire.
* Messages de download affichés dans l'en-tête en mode compact
* Quelques corrections mineures au CSS et retouches esthétiques.
* Vue des usagers en ligne dans la barre d'icones en mode compact.
<br><br>**Modifications spécifique aux mobiles:**
* Augmentation de la taille de la fonte de la boîte de saisie. 
* Augmentation générale de la taille des fontes.
* Mode compact sélectionné par défaut.
* Refonte de la vue des messages pour permettre le flow horizontal, ce qui permet une occupation plus optimale de l'espace sur mobile et prévient le clipping à droite. 
* Désactivé le zoom usager pour empêcher les variations intempestives de taille lors de l'édition.
* Affichage abrégé du status des messages
<br><br>**Modifications environnement de développement:**
* Port du projet entier vers Maven et amélioration du système de déploiement. Les dépendances commençaient à être gossantes à maintenir manuellement. 
* Intégration RestyGWT et Spring-MVC pour communication client-servlet. Fonctionnel mais encore au state prototype.

### Version 0.42<br>
* Refonte complète de la fonction message du jour (l'implantation originale était plus un essai qu'une version définitive). L'information sera dorénavant mise dans une table spécifique et un API réservé à sa transmission au serveur a été créé. Les messages destinés au mdj ne seront plus transmis comme des messages réguliers. De ce fait, ils n'apparaîtront plus parmi les messages usager mais seront directement affichés dans l'en-tête. Puisque la plupart des utilisateurs effaçaient de toute façon leur message du jour après l'avoir transmis, ce nouveau comportement semblait désirable. Aussi à noter, le message du jour apparaîtra instantanément dans l'en-tête lorsque modifié et non au prochain polling. La façon de modifier le mdj ne change pas pour les usagers (@mdj blabla).
* Grâce à la flexibilité apportée par le point précédent, le _starring_ est maintenant supporté sur le message du jour (utiliser la barre d'icones sous la date du mdj) . Les étoiles octroyées au message du jour seront comptabilisées dans les statistiques. Cependant, en raison de son caractère éphemère, le message lui-même ne sera pas comptabilisé dans les statistiques de messages transmis. 
* La fonction d'effacement a aussi été étendue au message du jour. Il est toujours possible d'effacer le mdj en lui transmettant un message vide, mais un bouton d'effacement est aussi disponible dans sa barre d'icones. À noter que l'effacement du mdj est accessible à tous les usagers, et non seulement à l'auteur comme les messages réguliers.
* Ajout d'une fonctionnalité de _timeout_ pour les messages du jour: ils seront automatiquement retirés après 24h d'affichage. Il a d'abord été considéré de les retirer à minuit, mais ceci donnerait un temps de vie trop court aux mdj envoyés en fin de soirée.
* Correction potentielle pour le problème des messages perdus sur unités n'ayant pas de connexion permanente. Le problème a pu être reproduit en utilisant un laptop auquel le wifi était coupé par intermittence, et semble réglé. Moins pire en tout cas.
* Ajout d'un retour au bas de la boîte de messages forcé pour quelques secondes lors de la réception de nouveaux messages. Ceci permettra de garder la position au message le plus récent lors du chargement de contenu dont la taille n'est pas connue d'avance (images). Ce retour forcé n'est activé que si la vue était déjà au message le plus récent.

### Version 0.41<br>
* Ajout de l'auteur et de la date et l'heure au message du jour.
* Changement d'encodage dans la DB pour permettre les messages avec caractères internationaux (autres que les accents LATIN-1).

### Version 0.40<br>
* Refonte presque complète de l'en-tête de l'application, en API natif, pour permettre le point suivant.
* Introduction du message du jour. Il est maintenant possible d'afficher un message du jour qui apparaîtra dans l'en-tête de façon statique, lorsque vous avez un message important ou d'intérêt général à passer. Pour définir le message du jour, envoyez simplement un message à @mdj, ou encore un message vide pour le supprimer. Seul un @mdj en début de message sera pris en compte. Les tags sont permis avec les mêmes restrictions que pour les messages réguliers, veuillez donc faire preuve de sobriété :). Les URLs mis dans le mdj seront affichés comme des liens, mais les images ne seront pas téléchargées.
* Les liens vers les sites externes seront maintenant représentés par le nom du site référé, plutôt que seulement "lien". Ceci permettra à l'utilisateur de voir vers quel site il est dirigé, sans générer l'encombrement d'inclure l'URL complet.
* Correction au _youtube embedding_ pour n'afficher que le nom du site dans le cas où le lien pointe vers youtube, mais pas vers un vidéo (bug rapporté par Isa). Un regex est maintenant utilisé pour tenter de détecter la majorité des formats, incluant les short URLs youtu.be.
* La taille des vidéos youtube a été réduite de 20% pour économiser de l'espace et améliorer l'esthétique.
* Les vidéos youtube seront précédés et suivis d'un saut de ligne automatique (à l'instar des images statiques). Vous n'avez pas à vous préoccuper d'en insérer un manuellement dans votre texte.
* Ajout d'un filtre à la localisation, pour éviter les accidents avec des tags mal construits. Les restrictions sont les mêmes que pour les messages réguliers.
* La grille des statistiques sera maintenant triée par ordre décroissant par défaut, basé sur la colonne du nombre de messages envoyés. L'ancien tri, par défaut sur le user ID, n'était pas des plus pertinents.

### Version 0.39<br>
* L'analyse du contenu des messages, qui détecte les **@user**, les URL et les images sera désormais faite à l'affichage plutôt qu'à la saisie. Ceci permet plus de flexibilité tout en simplifiant le filtrage du contenu, car le texte original des messages n'aura plus à être altéré.
* Conséquence du point précédent, le chat supporte maintenant le _Youtube embedding_.
* Les images seront désormais affichées à leur taille réelle, avec une limite à 600 x 200 pixels. Auparavant, la taille verticale était fixe à 200 pixels et la largeur ajustée proportionnellement. À partir de cette version, le plus long des deux côtés sera le facteur limitatif, ce qui préviendra le débordement en cas d'image très large. Ceci permet aussi aux images de taille réduite d'être affichées sans _rescaling_.
* Correction de quelques problèmes d'affichage mineurs, notamment lors du retrait d'une étoile à un message.
* Amélioration permettant de faire passer l'affichage des anciens messages de _fast_ à _fucking fast_. Bugfix en fait, c'est fou ce que des parenthèses peuvent changer des fois. Le nombre de messages downloadés passe par conséquent de 100 à 200 par itération.

### Version 0.38<br>
* Introduction du mode compact, qui permet de temporairement cacher la barre d'info de gauche et le logo. Utiliser les boutons <- et -> pour passer d'un mode d'affichage à l'autre, ou encore CTRL-1 et CTRL-2 pour un accès rapide. Ce mode sera probablement apprécié de ceux qui utilisent l'application en cachette :-)
* Retouches cosmétiques dans la vue des messages pour éliminer des marges inconsistantes lorsque les messages n'ont qu'une ligne de texte. Ceci permet d'afficher un message de plus dans une fenêtre de taille verticale moyenne en économisant quelques pixels par boîte.
* Ajout d'un retour automatique au bas de la vue des messages lors du redimensionnement vertical. Ceci ne sera exécuté que si le curseur était déjà au bas de la fenêtre lors du changement de dimension. Sinon, il demeurera à sa position courante.

### Version 0.37<br>
* Refonte complète de la disposition principale de l'application, qui supporte maintenant un vrai _flowing layout_ vertical. Lorsque la dimension verticale du browser sera changée, la hauteur de la vue des messages s'ajustera en conséquence. Ceci permettra d'utiliser l'espace de façon plus optimale sur écrans de grande taille, tout en permettant une vue sans barre de défilement verticale globale sur petits écrans.
**Note importante:** Comme le type de document a changé (doctype, de quirks à standards mode), il sera probablement nécessaire d'effacer la cache dans IE, qui est trop stupide pour vérifier la date du document principal. Les autres browsers se comportent de façon adéquate.

### Version 0.36<br>
* Réécriture complète de la vue des messages, en API natif uniquement. Tout l'aspect cosmétique a été retiré du code et intégré au CSS. Ceci règle finalement les problèmes de performance à l'affichage initial des boîtes de message (vous crérez pas à ça!), ainsi qu'au chargement des messages anciens. Le nombre de messages chargés initialement passe de 100 à 200, et le nombre de messages anciens de 50 à 100. Cette refonte amène les limitations suivantes:
  * Le tooltip affiché sur les étoiles n'a plus de formattage. Ceci est dû au fait que le tooltip de base de GWT n'est pas HTML mais texte seulement. L'implantation d'un tooltip plus esthétique est prévue.
  * La fenêtre des messages est temporairement de taille fixe, en attendant que certains problèmes liés au changement de la taille du browser soient résolus. 
  * Lors du chargement de messages anciens, le curseur n'est plus placé au message le plus vieux affiché avant le chargement: il demeure au haut de la vue des messages. Ceci est dû à des considérations techniques, mais peut-être serait-ce le comportement à adopter de toute façon? Quand on charge les vieux messages, on les lit du plus ancien au plus récent...

### Version 0.35<br>
* Changement du mode de polling pour la présence et les statistiques des usagers. Le status ne sera dorénavant demandé au serveur que s'il y a changement, basé sur un numéro de séquence de base de données. Ceci réduira significativement le traffic réseau (environ 90%). Ces changements devraient être transparents à l'usager.
* Autre petite surprise inédite.

### Version 0.34<br>
* Ajout de la visibilité de l'onglet comme critère de changement du favicon.  L'octo ne changera de couleur que si l'onglet n'est pas à l'avant-plan. Sélectionner cet onglet réinitialisera automatiquement l'indication de nouveaux messages, ramenant l'octo à sa couleur normale.
* Coloration distincte des messages ayant été reçus alors que l'onglet n'était pas à l'avant-plan. La coloration distincte demeurera jusqu'à ce que la boîte de saisie soit sélectionnée, ou que du texte y soit entré. Les messages reçus une fois l'onglet remis à l'avant-plan ne recevront pas de coloration distincte.

**À noter**: ces fonctionnalités ne seront disponibles que dans Chrome.

### Version 0.33<br>
* Changement du mode de communication GET par POST, ce qui permet d'insérer les commandes dans le POST data plutôt que dans l'URL.
* Augmenté la limite de taille des messages à 4000 caractères (rendu possible par point précédent).
* Ajouté un icone info qui mène à cette page, pour remplacer le moins esthétique "version x.xx". La version courante sera affichée dans le tooltip.
* Ajouté clic-sur-image pour ouvrir une image dans un nouvel onglet, en version pleine taille. À noter que ceci ne s'appliquera pas aux images déjà envoyés.
* Ajout d'un retour à la fin du message lors du Enter. Ceci permet de faire Enter n'importe où dans un message qu'on saisit/édite au lieu de devoir retourner à la fin avant de le soumettre.

### Version 0.32<br>
* Relâche purement cosmétique.

### Version 0.31<br>
* Introduction d'une fonction d'édition des messages. Il ne sera plus nécessaire d'effacer et re-saisir un message pour corriger une erreur! Cliquez sur Éditer dans la barre d'info du message à éditer et le texte en sera copié dans la boîte de saisie. Celle-ci affichera également le numéro du message en cours d'édition. Si vous changez d'idée, ESC annulera l'édition et le message ne sera aucunement altéré. À noter que vous ne pouvez éditer que les messages dont vous êtes l'auteur.
* Ajouté le nombre de messages édités par usager au dialogue de statistiques. Les messages édités et subséquemment effacés ne sont pas comptabilisés.
* Introduction d'un favicon pour l'application (l'icone visible dans le tab de votre browser). L'icone changera de couleur lorsque de nouveaux messages dont vous n'êtes pas l'auteur seront reçus. Tout clic ou entrée de texte dans la boîte de saisie réinitialisera l'avis de nouveaux messages.
* Inversion des icones étoiles envoyées/reçus dans la table des statistiques.

### Version 0.30<br>
* Introduction du système de _starring_! Cliquez sur l'étoile pour ajouter votre vote à un message, cliquez à nouveau pour le retirer. Le nombre d'étoiles octroyé à un message spécifique apparaîtra à côté de l'icone dans la barre de status du message. L'identité des votants sera indiquée dans le tooltip correspondant à l'icone d'étoile.
* Ajouté le nombre d'étoiles envoyées et reçues par usager au dialogue de statistiques. Les étoiles octroyées à des messages subséquemment supprimés ne sont pas comptabilisées.
* Ajouté les messages effacés par usager au dialogue de statistiques.
* Correction pour les images et URLs qui n'étaient pas bien détectés dans certains cas, dont messages multi-lignes.
* Ajouté re-focus automatique de la boîte de saisie de message après la sélection d'un destinataire par clic sur avatar.

### Version 0.29<br>
* Implantation de la gestion de versions de DB, ce qui permettra de détecter et localiser les changements à des messages existants plutôt que seulement la présence de nouveaux messages. Ce changement de mode de fonctionnement permettra l'implantation de fonctionnalités telles que la suppressions et l'édition des messages, l'ajout d'attributs (stars), et un meilleur mécanisme de polling.
* Introduction d'une barre d'icones dans la zone de status des messages. La fonctionnalité "Étoiler" n'est pas encore implantée: utilisez l'icone à vos risques. 
* Introduction de la fonction de suppression des messages. Tout message supprimé sera marqué comme tel dans la base de données et disparaîtra de la vue des messages de tous les usagers. À noter que vous ne pouvez effacer que les messages dont vous êtes l'auteur. (validé côté client seulement pour le moment).
* Correction de la fonction de saut de ligne à la saisie du texte (shift-enter) qui avait été brisée.

### Version 0.28<br>
* Introduction d'une nouvelle vue des messages (ticket #7). Ceci permet d'insérer des messages dans la vue ailleurs qu'en fin de liste, et éventuellement d'éditer des messages déjà existants. Il s'agit d'un changement majeur dans la gestion des messages affichés, nécessaire à l'introduction de plusieurs autres fonctionnalités. Bien qu'en théorie invisibles à l'usager, ces changements pourraient apporter certaines anomalies d'affichage.
* Introduction d'un mode de téléchargement des messages plus anciens que ceux affichés (rendu possible par changements pour #7). Lorsque la barre de défilement est placée complètement au haut de la vue des messages, les 50 messages précédant le premier affiché sont téléchargés du serveur et ajoutés à la vue. Pour plus de convivialité, la position de la vue sera automatiquement déplacée vers le dernier message affiché avant le téléchargement.  
* Réduit le nombre de messages téléchargés lors du démarrage de l'application de 200 à 100 messages, réduisant la latence initiale.
* Ajouté une boîte d'information des opérations en cours, pour les opérations longues. Pour le moment, seul un message de téléchargement sera affiché, indiquant la plage de messages traîtés.
* Augmenté l'espace de remplissage autour du graphe de la vue des statistiques pour éviter le _clipping_ du graphe lors du survol (Ticket #29)
* Ajouté des petites lumières de 1W derrière les icones d'en-tête pour égayer le survol.

### Version 0.27<br>
* Introduction de la page de statistiques (Ctrl-S).  Vous pouvez trier les entrées en cliquant sur l'en-tête de la table, et mouvoir le curseur au-dessus du graphe pour afficher les pourcentages de chaque usager.
* Introduction du mode Octo (Ctrl-O)
* Ajout du thème Graphite et quelques retouches cosmétiques mineures.

### Version 0.26<br>
* Ajouté un bouton pour changer la localisation. Si vous changez d'idée, Escape pour refermer sans modifier. Pour le moment, la localisation est appliquée mais pas sauvegardée.  Ceci sera fait quand le gestionnaire de cookies sera implanté. 
* Ajouté raccourcis globaux pour localisation (CTRL-L) et déconnexion (CTRL-D)

### Version 0.25<br>
* Implantation de la déconnexion: le bouton mettra fin à la session localement et informera également le serveur que cette session n'est plus valide. L'application retournera à la boîte d'ouverture de session.
* Implantation d'un indicateur de localisation: il est maintenant possible (mais optionel) d'indiquer l'endroit d'où on se connecte lors de l'ouverture de la session.  Si fournie, cette information sera présentée dans la barre de status des messages envoyés subséquemment. Il n'y a pour le moment pas de moyen de changer la localisation autrement qu'en se déconnectant/reconnectant mais c'est prévu.
* Implantation de la sauvegarde optionnelle du nom d'usager et localisation dans la boîte d'ouverture de session. 
* Support pour multiples @Nick en début de message.  Ils seront tous mis en gras et séparés par des virgules.  La fin du bloc de destinataires sera marquée par un >.
* Ajout d'un paramètre dans les URLs des liens auto-générés pour les ouvrir dans une nouvelle fenêtre plutôt que la courante, ou nouvel onglet lorsque supporté. Le lien vers l'historique des changements bénéficiera aussi de ce changement (ticket #26, suggestion de François).

### Version 0.24<br>
* Timeout des sessions à 7 jours.
* Click sur avatars dans la fenêtre des usagers actifs et dans les messages insère automatiquement @Nick dans la boîte de saisie de texte. Ceci remplace le "reply".
* Élargi légèrement les tiles dans la fenêtre des usagers actifs pour que "Francois" puisse être affiché. Utiliser une fonte plus petite a été essayé mais ce n'était pas très élégant. 
* Changé le mode d'opération du @Nick: si placé au début du message, il sera automatiquement mis en gras et suivi d'un > et le message sera affiché d'une couleur différente pour le destinataire.  Si placé au milieu du message, le @Nick apparaîtra tel quel mais la couleur sera quand même différente pour le destinataire.

### Version 0.23<br>
* Détection du destinataire d'un message particulier identifié par @Nick en début de message.  Le nick du destinataire sera affiché en gras et la boîte de message sera d'une couleur distinctive (pour le destinataire seulement).
* Éliminé certains champs désuets de la barre d'info des messages.

### Version 0.22<br>
* Implantation d'une classe de gestion des usagers. Ceci permet une gestion plus efficace de la présence des usagers en offrant un comparatif avec l'intération précédente. La boîte des usagers présents n'est donc rafraîchie qu'au besoin plutôt qu'inconditionnellement, évitant des flickers désagréables.
* Utilisation de la librairie jSoup pour filter le HTML entrant.  Seuls les tags de formattage seront acceptés, ce qui devrait être plus sécuritaire.
* Ajout du numéro de version dans l'en-tête, qui est également un lien vers cette page d'historique
* Ajout d'un parser de liens. Si un lien est inséré dans un message, il sera automatiquement remplacé vers un "lien" cliquable.
* Ajout d'un parser de liens vers images. Si un lien vers un jpg, png ou gif est inséré dans un message, l'image correspondante sera automatiquement affichée. La taille verticale de l'image est présentement fixée à 200 pixels.

### Version 0.21<br>
* Ajout du shift-enter pour sauter une ligne dans la boîte de saisie de texte sans envoyer le message.  <br>
* Ajout d'une détection de défilement manuel dans la boîte de messages, pour faciliter la lecture des messages plus anciens.  Si vous positionnez le curseur (scrollbar) ailleurs que complètement au bas, le défilement automatique est mis hors service même si de nouveaux messages arrivent: votre position demeurera inchangée. Pour remettre le défilement automatique en service, repositionnez le curseur complètement au bas de la fenêtre, sur le plus récent message.