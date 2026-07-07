Analyse et Conception UML (Système de Réservation de VTC)

 **Description des Exigences du Système**

 L'application à concevoir est une plateforme de mise en relation entre des chauffeurs privés (VTC) et des passagers. Le système interagit principalement avec deux types d'utilisateurs : le Passager et le Chauffeur.

 Du côté du **Passager**, l'application doit lui permettre de commander une course en indiquant son point de départ et son point d'arrivée. Le système se charge alors d'estimer le prix et de trouver le chauffeur disponible le plus proche. À la fin du trajet, le passager doit pouvoir payer sa course via l'application (par carte bancaire). Enfin, le passager peut attribuer une note (évaluation) au chauffeur et consulter l'historique détaillé de tous ses trajets précédents.

 Du côté du **Chauffeur**, le système lui fournit une interface pour recevoir des propositions de courses. Lorsqu'une course lui est proposée, il a la possibilité de l'accepter (ou de l'ignorer). Une fois sur le lieu de prise en charge, il utilise l'application pour signaler le démarrage de la course, puis pour déclarer la fin de la course une fois arrivé à destination. Le chauffeur possède également un espace pour consulter le récapitulatif de ses gains journaliers.

 *Livrables Attendus (UML)*
   **1- Diagramme des Cas d'Utilisation (Use Case)** 
        * À partir du texte ci-dessus, identifier et représenter les acteurs (Passager, Chauffeur, Système Bancaire, Système GPS/Cartographie).
        * Modéliser les cas d'utilisation extraits de la description avec les relations appropriées (include, extend, généralisation).
   
   **2- Diagramme de Classes d'Analyse**     
        * Identifier les entités métiers du domaine 
        * Définir les associations sémantiques entre ces entités, les multiplicités  et les rôles, sans se préoccuper des méthodes ou de la typologie technique détaillée.
        
   **3++++++++++++++++++++++++++++- Diagrammes de Séquence**
        Modéliser le flux temporel des messages pour les 4 scénarios suivants :b                             ! 
        
        *Scénario 1 : "Commander une course"*
            *RG1 : Le passager saisit ses adresses de départ et de destination.*
            *RG2 : Le système (via le Système GPS) calcule la distance et estime le prix.*
            *RG3 : Le passager valide la commande de la course.*
            *RG4 : Le système enregistre la course avec le statut "En recherche" et notifie les chauffeurs à proximité.*
            
        *Scénario 2 : "Accepter une course"*
            *RG1 : Le chauffeur reçoit une notification de course et décide de l'accepter.*
            *RG2 : Le système vérifie que la course est toujours disponible (statut "En recherche").*
            *RG3 : Le système associe le chauffeur à la course (statut "Chauffeur en route").*
            *RG4 : Le système envoie automatiquement une notification au passager avec les coordonnées du chauffeur et du véhicule.*
            
        *Scénario 3 : "Démarrer et Terminer une course"*
            *RG1 : Le chauffeur signale au système qu'il a récupéré le passager (le statut passe à "En cours").*
            *RG2 : Une fois à destination, le chauffeur signale la fin de la course.*
            *RG3 : Le système met à jour la course au statut "Terminée" et calcule le montant définitif.*
            *RG4 : Le système déclenche automatiquement le processus de facturation pour le passager.*
            
        *Scénario 4 : "Payer une course"*
            *RG1 : Le système transmet la demande de prélèvement du montant définitif au Système Bancaire.*
            *RG2 : Le Système Bancaire valide la transaction et renvoie une confirmation.*
            *RG3 : Le système génère un reçu numérique et l'envoie au passager.*
            *RG4 : Le système invite le passager à laisser une évaluation sur le chauffeur.*




