La facture avec garantie de paiement permet aux consommateurs de payer sur facture après réception de la marchandise et garantit que les marchands reçoivent le montant dû (frais moins élevés) de la part du fournisseur de services financiers, même si le consommateur ne règle pas le paiement.

# Configuration Facture avec garantie de paiement par Crédit Agricole
1. Sélectionnez **WooCommerce/Paramètres.**
2. Cliquez sur l’onglet **Paiements.**
3. Défilez jusqu’à **Crédit Agricole Facture avec garantie de paiement par Crédit Agricole.**</br>
  [![Configuration Facture avec garantie de paiement par wirecard](img/thumbs/Credit_Agricole_Guaranteed_Invoice_option_700px.png)](img/Credit_Agricole_Guaranteed_Invoice_option.png)
4. Cliquez sur **Crédit Agricole Facture avec garantie de paiement par Crédit Agricole** ou sur le bouton **Configurer** (à droite) pour ouvrir la page de configuration Facture avec garantie de paiement par Crédit Agricole:</br>
  [![Configuration Facture avec garantie de paiement par Crédit Agricole](img/thumbs/Credit_Agricole_Guaranteed_Invoice_Configuration_700px.png)](img/Credit_Agricole_Guaranteed_Invoice_Configuration.png)

## Action de paiement
Les transactions avec le mode de paiement Facture avec garantie de paiement par Crédit Agricole ne permettent que l’action de paiement **Autorisation** qui déclenche le type de transaction **autorisation** du mode de paiement Facture avec garantie de paiement par Crédit Agricole.

Après autorisation du consommateur, la commande peut être préparée pour l’expédition. Vous trouverez la référence de paiement de votre facture sous **Descripteur** dans la vue détaillée de la transaction.

Dès que la commande est prête, la transaction peut être **capturée,** la demande de paiement étant confirmée, la commande peut être expédiée au consommateur.

## Spécifications supplémentaires

### L’adresse de facturation et l’adresse de livraison doivent être identiques
Si cette option est **Activée,** la facture avec garantie de paiement par Crédit Agricole ne sera affichée que si l’adresse de facturation et l’adresse de livraison sont identiques.

### Pays de facturation acceptés
Durant la finalisation de la commande, le consommateur ne peut sélectionner le mode de paiement Facture avec garantie de paiement par Crédit Agricole que si le pays de facturation fait partie des pays déterminés dans ce menu. Appuyez sur Ctrl et cliquez sur un pays pour le sélectionner/désélectionner. **Allemagne (DE) et Autriche (AT)** sont définis par défaut comme pays de facturation acceptés, mais il est possible de modifier ce paramètre dans la liste des pays disponibles dans la solution e-commerce.  
Sélectionnez les pays de facturation acceptés selon votre contrat Crédit Agricole.

### Pays d’expédition autorisés
Durant la finalisation de la commande, le consommateur ne peut sélectionner le mode de paiement Facture avec garantie de paiement par Crédit Agricole que si le pays d’expédition fait partie des pays déterminés dans ce menu. Appuyez sur Ctrl et cliquez sur un pays pour le sélectionner/désélectionner. **Allemagne (DE) et Autriche (AT)** sont définis par défaut comme pays d’expédition autorisés, mais il est possible de modifier ce paramètre dans la liste des pays disponibles dans la solution e-commerce.  
Sélectionnez les pays d’expédition autorisés selon votre contrat Crédit Agricole.

### Devises acceptées
Durant la finalisation de la commande, le consommateur ne peut sélectionner le mode de paiement Facture avec garantie de paiement par Crédit Agricole que si sa devise fait partie des devises déterminées dans ce menu. Appuyez sur Ctrl et cliquez sur une devise pour la sélectionner/désélectionner.
Sélectionnez les devises acceptées selon votre contrat Crédit Agricole.

### Montant plancher
Durant la finalisation de la commande, le consommateur ne peut sélectionner le mode de paiement Facture avec garantie de paiement par Crédit Agricole que le montant total de la commande est supérieur à la valeur minimale fixée ici.   
Sélectionnez le montant plancher selon votre contrat Crédit Agricole.

### Montant plafond
Durant la finalisation de la commande, le consommateur ne peut sélectionner le mode de paiement Facture avec garantie de paiement par Crédit Agricole que le montant total de la commande est inférieur à la valeur maximale fixée ici.   
Sélectionnez le montant plafond selon votre contrat Crédit Agricole.

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa banque. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.  

La réponse à chaque demande d’autorisation renvoie une chaîne spécifique (un code alphanumérique commençant par DG) dans le champ **Descripteur.** Le descripteur doit être imprimé sur tous les documents de facturation et sauvegardé par la boutique (le consommateur doit l’indiquer lorsqu’il effectue des virements bancaires; «Référence de paiement»).

Ceci s’applique même si le descripteur est **Activé** ou **Désactivé.**

## Envoyer des informations supplémentaires
Si cette option est **Activée,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

*Remarque: Les informations supplémentaires comprennent le descripteur même si ce dernier est* **Désactivé.**

# Opérations de traitement ultérieur prises en charge

Pour accéder aux opérations de traitement ultérieur, allez sur **Passerelle de paiement Crédit Agricole** pour ouvrir le tableau des transactions où toutes les transactions réussies sont listées:
[![Passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Cliquez sur un **Identifiant de transaction** pour ouvrir la vue détaillée de la transaction. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.:
![Transaction via la passerelle de paiement Crédit Agricole](img/Credit_Agricole_PPO_Guaranteed_Invoice.png)

Si le statut est défini sur autorisé, les opérations de traitement ultérieur suivantes sont possibles:

**1. Annuler:** Déclenche le type de transaction **annulation-autorisation.** Le paiement sera annulé et la commande correspondante mise à jour au statut **Annulé** dans la gestion des commandes WooCommerce.

**2. Capture de données:** Déclenche le type de transaction **capture de données-autorisation.** Le paiement sera capturé/facturé et la commande correspondante mise à jour au statut **En cours de traitement** dans la gestion des commandes WooCommerce.

**3. Remboursement:** Déclenche le type de transaction **remboursement-capture de données.** Le paiement/la facture sera remboursé et la commande correspondante mise à jour au statut **Remboursé** dans la gestion des commandes WooCommerce.

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes WooCommerce.
