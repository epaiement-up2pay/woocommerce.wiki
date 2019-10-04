L’application Pay by Bank de Mastercard facilite les virements bancaires mobiles. Les consommateurs peuvent effectuer des paiements via l’application de leur banque sans avoir à saisir leurs données de paiement et mots de passe.

L’application Pay by Bank n’est actuellement *disponible qu’au Royaume-Uni.* L’application Pay by Bank peut être utilisée avec l’application Pingit de Barclays et avec les autres banques qui seront affiliées.

# Configuration application Pay by Bank
1. Sélectionnez **WooCommerce/Paramétres.**
2. Cliquez sur l’onglet **Paiements.**
3. Défilez jusqu’à **Crédit Agricole application Pay by Bank.**
4. Cliquez sur **Crédit Agricole application Pay by Bank** ou sur le bouton **Configurer** (à droite) pour ouvrir la page de configuration de l’application Pay by Bank.

## Action de paiement
L’application Pay by Bank n’autorise que l’action de paiement **Achat,** et le type de transaction **débit** est déclenché avec l’application Pay by Bank.  

Les transactions réussies (par ex. les paiements de commandes) sont capturées/facturées automatiquement et ne doivent pas être confirmées manuellement.

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa banque. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.

* Si le descripteur est **Désactivé,** l’émetteur/acquéreur génère une entrée par défaut pour chaque achat.

* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande. Pour modifier le descripteur, utilisez `` create_descriptor`` dans le fichier ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``. Longueur max.: 64 caractères.

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

## String retour du site marchand
Entrez une URL dans le champ **String retour du site marchand** pour rediriger les consommateurs vers votre boutique à partir de leurs applications de services bancaires mobiles.

## Envoyer des renseignements supplémentaires
Si ce champ est défini sur **Oui,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignement complémentaires incluent l’adresse de facturation/de livraison, le panier de commande et le descripteur.

# Opérations de traitement ultérieur prises en charge
Pour accéder aux opérations de traitement ultérieur, allez sur **Passerelle de paiement Crédit Agricole** pour ouvrir le tableau des transactions où toutes les transactions réussies sont listées.

Cliquez sur un **identifiant de la transaction** pour ouvrir la vue détaillée de la transaction. Toutes les opérations de traitement ultérieur disponibles sont affichées.

L’application Pay by Bank prend en charge l’opération de traitement ultérieur **Remboursement.**

Le type de transaction **Remboursement-débit** est déclenché si vous cliquez sur le bouton **Remboursement**. Le paiement/la facture sera remboursé et la commande correspondante dans la gestion des commandes WooCommerce sera mise à jour pour indiquer le statut **Remboursé.**

Le type de transaction **Remboursement-débit** est déclenché si vous cliquez sur le bouton **Remboursement partiel**. Cette opération de traitement ultérieur peut être déclenchée dans la gestion des commandes WooCommerce, comme décrit dans le [processus de remboursement WooCommerce](https://github.com/epaiement-up2pay/woocommerce/wiki/WooCommerce-Refund-Workflow).

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes WooCommerce.
