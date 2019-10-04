## Configurer un mode de paiement
Pour accéder à la page de configuration d’un mode de paiement spécifique, sélectionnez  
**WooCommerce/Paramètres/Paiements** et sélectionnez le mode de paiement Crédit Agricole que vous souhaitez configurer (par ex. iDEAL Crédit Agricole):

![Configurer un mode de paiement](img/Credit_Agricole_Configuration_V2.png)

### Options de configuration minimale
* **Activer/Désactiver:**  
Cochez cette case pour activer ce mode de paiement pour vos consommateurs.
Si le statut est défini par la suite sur désactivé, vous pouvez toujours effectuer des traitements ultérieurs pour toutes les transactions effectuées sous le statut activé.
* **Désignation:**  
Désignation du mode de paiement affiché durant la finalisation de la commande.
* **Identifiant de compte marchand (MAID):**  
Entrez le **MAID** indiqué dans votre contrat Crédit Agricole. Vous recevez un **MAID** unique pour chaque mode de paiement.
* **Secret Key:**  
Entrez la **Secret Key** indiquée dans votre contrat Crédit Agricole. Vous recevez une **Secret Key** unique pour chaque mode de paiement.
* **Informations d’identification (nom d’utilisateur, mot de passe)** pour la connexion au serveur Crédit Agricole (passerelle de paiement Crédit Agricole):  
  * Vous recevrez vos identifiants après avoir conclu un contrat avec Crédit Agricole pour l’[activation](Activation).  
  * Cliquez [ici](Test) pour tester les informations d’identification.

### Autorisation et Achat
Deux actions de paiement sont généralement disponibles:

* **Autorisation:** Uniquement le montant sera autorisé. Vous devez le capturer manuellement par la suite.
* **Achat:** Le montant sera déposé immédiatement et automatiquement.

Selon le mode de paiement, vous pouvez exécuter soit:

* **Autorisation** et **Achat** ou
uniquement
* **Autorisation** ou
uniquement
* **Achat.**

Allez sur la page de configuration du mode de paiement en question pour une configuration supplémentaire du mode de paiement.
