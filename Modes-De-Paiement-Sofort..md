Sofort (appelé également Pay Now., Transfert bancaire en ligne., précédemment connu sous le nom de SOFORT, VIREMENT BANCAIRE AVEC SOFORT) est un mode de paiement direct en ligne proposé par Klarna. Sofort fonctionne avec les systèmes bancaires en ligne établis par les banques et sert d’intermédiaire entre une boutique en ligne et le compte bancaire en ligne d’un consommateur.

# Configuration Sofort.
1. Sélectionnez **WooCommerce/Paramètres.**
2. Cliquez sur l’onglet **Paiements.**
3. Défilez jusqu’à **Crédit Agricole Sofort.**</br>
  [![Liste de paiements](img/thumbs/Credit_Agricole_Sofort_1_700px.png)](img/Credit_Agricole_Sofort_1.png)
4. Cliquez sur **Crédit Agricole Sofort.** ou sur le bouton **Configurer** (à droite) pour ouvrir la page de configuration Sofort:</br>
  [![Configuration Sofort.](img/thumbs/Credit_Agricole_Sofort_config_2_700px.png)](img/Credit_Agricole_Sofort_config_2.png)

## Action de paiement
Les transactions par Sofort n’admettent que l’option **Achat** et la transaction **Débit** est déclenchée avec le mode de paiement Sofort.

Les transactions réussies (par ex. les paiements de commandes) sont capturées/facturées automatiquement et ne doivent pas être confirmées manuellement.  

## Envoyer des informations supplémentaires
Si cette option est **Activée,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison et le panier de commande.

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa banque. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.

* Avec le mode de paiement Sofort, le descripteur est *requis* à chaque demande/réponse. L’extension assure que le descripteur est envoyé à chaque demande/réponse.
Le texte du descripteur est composé par défaut des 9 premiers caractères du nom de la boutique et du numéro de commande.
</br> Pour modifier le descripteur, utilisez ``create_descriptor`` dans le fichier ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``.  
    * Caractères autorisés: ``voyelles infléchies``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``  
    * Longueur max.: 27 caractères.

# Opérations de traitement ultérieur prises en charge

Pour accéder aux opérations de traitement ultérieur, allez sur **Passerelle de paiement Crédit Agricole** pour ouvrir le tableau des transactions où toutes les transactions réussies sont listées:
[![Passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Cliquez sur un **Identifiant de transaction** pour ouvrir la vue détaillée de la transaction. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.:
![Détails de la transaction via la passerelle de paiement Crédit Agricole](img/Credit_Agricole_Sofort_trans_det.png)

Sofort prend en charge l’opération de traitement ultérieur **Remboursement** par virement SEPA. Pour en savoir davantage sur l’activation et la configuration des remboursements via Sofort, reportez-vous à la page [Virement SEPA](Modes-De-Paiement-Virement-SEPA).

Le type de transaction **Virement SEPA** est déclenché si vous cliquez sur le bouton **Remboursement.** Le paiement/la facture sera remboursé et la commande correspondante dans la gestion des commandes WooCommerce sera mise à jour pour indiquer le statut **Remboursé.**
***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes WooCommerce.
