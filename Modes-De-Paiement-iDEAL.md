iDEAL est le mode de paiement de ventes en ligne le plus répandu aux Pays-Bas. Les consommateurs peuvent effectuer des achats en ligne par virement direct à partir de leurs comptes bancaires. iDEAL est accepté par les plus grandes banques néerlandaises et les transactions de paiement sont exécutées en ligne via le système bancaire.

# Configuration iDEAL
1. Sélectionnez **WooCommerce/Paramètres.**
2. Cliquez sur l’onglet **Paiements.**
3. Défilez jusqu’à **Crédit Agricole iDEAL.**</br>
  [![Configuration iDEAL](img/thumbs/Credit_Agricole_iDEAL_option_700px.png)](img/Credit_Agricole_iDEAL_option.png)
4. Cliquez sur **Crédit Agricole iDEAL** ou sur le bouton **Configurer** (à droite) pour ouvrir la page de configuration iDEAL:</br>
  [![Configuration iDEAL](img/thumbs/Credit_Agricole_iDEAL_Configuration_700px.png)](img/Credit_Agricole_iDEAL_Configuration_new.png)

## Action de paiement
Le paiement avec le mode de paiement iDEAL n’admet que l’option **Achat** et la transaction **débit** est déclenchée avec le mode de paiement iDEAL.

Les transactions réussies (par ex. les paiements de commandes) sont capturées/facturées automatiquement et ne doivent pas être confirmées manuellement.  

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa banque. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.  

* Si le descripteur est **Désactivé,** la banque du consommateur génère une entrée par défaut pour chaque achat.

* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande.  
    * Caractères autorisés: ``voyelles infléchies``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``
    * Longueur max. : 35 caractères

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

## Envoyer les renseignements complémentaires
Si cette option est **Activée,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

*Remarque: Les informations supplémentaires comprennent le descripteur même si ce dernier est* **Désactivé.**

# Opérations de traitement ultérieur prises en charge

Pour accéder aux opérations de traitement ultérieur, allez sur **Passerelle de paiement Crédit Agricole** pour ouvrir le tableau des transactions où toutes les transactions réussies sont listées:
[![Passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Cliquez sur un **Identifiant de transaction** pour ouvrir la vue détaillée de la transaction. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.:
![Passerelle de paiement Crédit Agricole](img/Credit_Agricole_PPO_iDEAL.png)

iDEAL prend en charge l’opération de traitement ultérieur **Remboursement** par virement SEPA. Pour en savoir davantage sur l’activation et la configuration des remboursements via iDEAL, reportez-vous à la page [Virement SEPA](Modes-De-Paiement-Virement-SEPA).

Le type de transaction **Virement SEPA** est déclenché si vous cliquez sur le bouton **Remboursement.** Le paiement/la facture sera remboursé et la commande correspondante dans la gestion des commandes WooCommerce sera mise à jour pour indiquer le statut **Remboursé.**
***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes WooCommerce.
