# Synthèse : Notions avancées TCP

### <u>TRANSP-1 </u>: Expliquer comment il est possible de réaliser un transport fiable au niveau de la couche transport et montrer comment TCP met cela en pratique concrètement.

On dit que TCP est un protocole fiable parce qu’il garantit que le flux de données sera transmis sans perte ou erreur d’octets ainsi qu’être remis dans le même ordre comme avant leur envoie.

Pour permettre cela, l’en-tête TCP est composée d’un numéro de séquence, d’un numéro d’accusé de réception, d’un checksum et du champ Window.
Le numéro de séquence permet d’identifier le numéro du premier octet de données dans l’ensemble du flux transmis et a pour but de savoir remettre les segments dans le bon ordre au niveau du récepteur même si ils arrivent dans un ordre différents et détecter des pertes de données. On retransmettra alors les données si celles-ci sont en erreur.

Le numéro d’accusé de réception donne le nombre d’octets reçu par le récepteur, celui-ci annonce à l’émetteur le prochain octet attendu ce qui permet de savoir si les données sont arrivées correctement. Si l’émetteur n’a pas reçu le flag ACK avant la fin du timer ou si il y a eu des des ACK dupliqué, cela signifie qu’il y a eu une perte des données et elles doivent être retransmises au récepteur.

Le checksum permet de s’assurer que les données ne sont pas corrompues et qu’il n’y ait pas présence d’erreurs dans la transmission. Les deux machines effectuent une somme de contrôle à partir des données et si elle est différente, l’émetteur devra retransmettre les données qui sont en défaut.

Le champ Window indique la quantité maximum d’octets qui peut être accepter sans accusé de réception. On prendra la taille de fenêtre la plus petite parmi les deux valeurs échangées des machines ce qui permettra de s’adapter avec celui qui a le moins de ressources et empêchera l’émetteur d’envoyer trop de données au récepteur. Le champ étant dynamique, il peut varier pendant la transmission en fonction des capacités de réception et de la mémoire tampon du récepteur.

### <u>TRANSP-2 </u>: Expliquer la problématique de la congestion et comment TCP propose un mécanisme de contrôle de congestion.

La congestion c’est lorsqu’il y a trop de paquets présents sur le réseau et l’encombrent ce qui provoque une diminution des performances du réseau.
Pour éviter ce problème, TCP utilise le champ Window et modifie sa valeur en fonction de la capacité réception et de la mémoire tampon du récepteur. Si le récepteur ne sait qu’assimiler une certaine quantité d’octets, l’émetteur devra s’y limiter afin de ne pas l’inonder de données.

TCP utilise aussi le Slow Start qui permet d’augmenter progressivement la taille de fenêtre (double à chaque round-trip time) à partir du début de la connexion et d’arriver à un seuil afin d’utiliser le maximum de ressources, dès qu’on l’a trouvé on reste à ce seuil.

TCP passe en évitement de congestion lorsque la valeur de la congestion Window atteint une limite et n’augmente plus qu’en linéaire. Lors d’une perte de données, on redescend totalement la taille de la fenêtre et après la retransmission, on repart en Slow Start et la limite de la congestion Window arrivera plus vite pour passer en mode linéaire plus tôt.

Dans la plupart des cas, on utilise le Fast Retransmit, qui envoie un ACK avec le numéro segment qu’on attendait et qui a été perdu. Si l’émetteur reçoit 3 ACK dupliqués, il retransmettra le segment sans attendre la fin de son timer. 

### <u>TRANSP-3</u> : analyser une trace réseau présentant une communication TCP et mettre en avant les éléments indiquant une gestion des pertes où la mise en œuvre du contrôle de congestion.

### <u>Bibliographie</u> :
* 	https://openclassrooms.com/fr/courses/2340511-maitrisez-vos-applications-et-reseaux-tcp-ip/5678115-approfondissez-votre-connaissance-sur-len-tete-tcp
* 	https://www.ninjaone.com/fr/it-hub/remote-access/qu-est-ce-que-le-protocole-tcp-protocole-de-controle-de-transmission/
* 	https://fr.wikipedia.org/wiki/Algorithme_TCP

