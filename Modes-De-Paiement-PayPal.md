PayPal est un service mondial de paiement en ligne qui traite les paiements en ligne et permet de transférer des fonds. C’est un portefeuille électronique qui permet aux consommateurs d’effectuer et de recevoir des paiements sans avoir à communiquer leurs coordonnées bancaires.

# Configuration PayPal
1. Sélectionnez **WooCommerce/Paramètres.**
2. Cliquez sur l’onglet **Paiements.**
3. Défilez jusqu’à **Crédit Agricole PayPal.**</br>
  [![Liste de paiements](img/thumbs/Credit_Agricole_PayPal_option_700px.png)](img/Credit_Agricole_PayPal_option.png)
4. Cliquez sur **Crédit Agricole PayPal** ou sur le bouton **Configurer** (à droite) pour ouvrir la page de configuration PayPal:  
  [![Configuration PayPal](img/thumbs/Credit_Agricole_PayPal_700px.png)](img/Credit_Agricole_PayPal.png)

## Action de paiement
Deux actions de paiement différentes sont possibles avec le mode de paiement PayPal:  

**1. Autorisation:** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc réservés uniquement. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.
  * Cette action de paiement du mode de paiement PayPal déclenche le type de transaction **autorisation**.
  * La commande créée dans la gestion des commandes WooCommerce aura le statut **Autorisé.**

**2. Achat:** Les paiements des commandes sont capturés/facturés automatiquement.
  * Cette action de paiement du mode de paiement PayPal déclenche le type de transaction **achat.**
  * La commande créée dans la gestion des commandes WooCommerce aura le statut **En cours de traitement.**

## Panier de commande
Avec Paypal, le consommateur peut visualiser le contenu du panier de commande durant la finalisation de la commande. Pour activer cette option, cochez la case **Panier de commande.**

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par PayPal. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.  

* Si le descripteur est **Désactivé,** PayPal génère une entrée par défaut pour chaque achat.

* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande.  
Pour modifier le descripteur, utilisez ``create_descriptor`` dans le fichier  ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``.   
    * Caractères autorisés: ``voyelles infléchies``, ``0-9``,``a-z``,``A-Z``, `` ``, ``+``, ``,``, ``-``, ``.``
    * Longueur max.: 27 caractères.

Cochez la case pour envoyer le descripteur à chaque demande/réponse.

## Envoyer des informations supplémentaires
Si cette fonctionnalité est **Activée,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/de livraison, le panier de commande et le descripteur.

*Remarque: Les informations supplémentaires comprennent le descripteur même si ce dernier est* **Désactivé.**

# Opérations de traitement ultérieur prises en charge

Pour accéder aux opérations de traitement ultérieur, allez sur **Passerelle de paiement Crédit Agricole** pour ouvrir le tableau des transactions où toutes les transactions réussies sont listées:
[![Passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Cliquez sur un **Identifiant de transaction** pour ouvrir la vue détaillée de la transaction. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.:
![Détails de la transaction de la passerelle de paiement Crédit Agricole](img/Credit_Agricole_PayPal_transdet.png)

En fonction de vos paramètres **Action de paiement,** il existe différentes options pour les opérations de traitement ultérieur PayPal:

## Action de paiement: autorisation
 **1. Annuler:** Déclenche le type de transaction **annulation-autorisation.** Le paiement sera annulé et la commande correspondante mise à jour au statut **Annulé** dans la gestion des commandes WooCommerce.

 **2. Capture de données:** Déclenche le type de transaction **capture de données-autorisation.** Le paiement sera capturé/facturé et la commande correspondante mise à jour au statut **En cours de traitement** dans la gestion des commandes WooCommerce.

 **3. Remboursement:** Déclenche le type de transaction **remboursement-capture de données.** Le paiement/la facture sera remboursé et la commande correspondante mise à jour au statut **Remboursé** dans la gestion des commandes WooCommerce.

 **4. Remboursement partiel:** Déclenche le type de transaction **remboursement-capture de données.** Cette opération de traitement ultérieur peut être déclenchée dans la gestion des commandes WooCommerce, comme décrit dans le [processus de remboursement WooCommerce](Processus-de-remboursement-WooCommerce).

## Action de paiement: achat
 **1. Remboursement:** Déclenche le type de transaction **remboursement-débit.** Le paiement/la facture sera remboursé et la commande correspondante mise à jour au statut **Remboursé** dans la gestion des commandes WooCommerce.

 **2. Remboursement partiel:** Déclenche le type de transaction **remboursement-débit.** Cette opération de traitement ultérieur peut être déclenchée dans la gestion des commandes WooCommerce, comme décrit dans le [processus de remboursement WooCommerce](Processus-de-remboursement-WooCommerce).

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes WooCommerce.
