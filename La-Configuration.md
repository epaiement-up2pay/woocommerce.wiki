## Configurer un mode de paiement
Pour accéder à la page de configuration d’un mode de paiement spécifique, sélectionnez  
**WooCommerce/Paramètres/Paiements** et sélectionnez le mode de paiement Crédit Agricole que vous souhaitez configurer (par ex. iDEAL) :<br/>
![Configurer un mode de paiement](img/Credit_Agricole_Configuration_V2.png)

### Options de configuration minimale
* **Activer/Désactiver :**  
Cochez cette case pour activer ce mode de paiement pour vos consommateurs.
Si le statut est défini par la suite sur désactivé, vous pouvez toujours effectuer des traitements ultérieurs pour toutes les transactions effectuées sous le statut activé.
* **Désignation :**  
Désignation du mode de paiement affiché durant la finalisation de la commande.
* **Identifiant de compte marchand (MAID) :**  
Entrez le **MAID** indiqué dans votre contrat Crédit Agricole. Vous recevez un **MAID** unique pour chaque mode de paiement.
* **Clé de cryptage (Secret Key) :**  
Entrez la **clé de cryptage** indiquée dans votre contrat Crédit Agricole. Vous recevez une **clé de cryptage** unique pour chaque mode de paiement.
* **Informations d’identification (nom d’utilisateur, mot de passe)** pour la connexion au serveur Crédit Agricole (passerelle de paiement Crédit Agricole) :  
  * Vous recevrez vos identifiants après avoir conclu un contrat avec Crédit Agricole pour l’[activation](Activation).  
  * Cliquez [ici](Test) pour tester les informations d’identification.

### Autorisation et Achat
Deux actions de paiement sont généralement disponibles :

* **Autorisation :** Uniquement le montant sera autorisé. Vous devez le capturer manuellement par la suite.
* **Achat :** Le montant sera déposé immédiatement et automatiquement.

Selon le mode de paiement, vous pouvez exécuter soit :

* **Autorisation** et **Achat** ou
uniquement
* **Autorisation** ou
uniquement
* **Achat.**

Allez sur la page de configuration du mode de paiement en question pour une configuration supplémentaire du mode de paiement.

### Logos du mode de paiement

L’extension WooCommerce Crédit Agricole est équipée d'images par défaut des logos/icônes du mode de paiement. Vous pouvez les remplacer par vos propres images de mode de paiement :

1. **Exigence :** L’extension WooCommerce Crédit Agricole doit être [installée](Instructions-d'installation) sur votre serveur.
2. Sur votre serveur, allez à ``credit-agricole-woocommerce-extension``/``assets``/``images``.
3. Remplacez les logos/icônes qui s'y trouvent par les vôtres.
   - Utilisez les mêmes noms que pour les images par défaut.
   - Le format des images doit être ``.png``.
   - Vous trouverez les images par défaut dans le [répertoire de l’extension WooCommerce Crédit Agricole](https://github.com/epaiement-up2pay/woocommerce/tree/master/credit-agricole-woocommerce-extension/assets/images).

> _Une mise à jour de l’extension WooCommerce Crédit Agricole écrase toutes les images personnalisées avec la dernière version standard._  
> _Après une mise à jour, vous devez modifier de nouveau vos logos/icônes du mode de paiement._
