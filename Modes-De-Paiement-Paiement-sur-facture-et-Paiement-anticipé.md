## Paiement sur facture
Avec le mode de paiement Paiement sur facture, le paiement est effectué à la réception des marchandises ou services. Les articles commandés sont expédiés avec la facture ou la facture est envoyée par courriel au consommateur immédiatement après la passation de commande ou les deux en même temps. Les conditions de paiement (par ex. IBAN/BIC du marchand, date d’échéance) sont généralement indiquées sur la facture.

## Paiement à l’avance
Avec le mode de paiement Paiement à l’avance, le consommateur passe une commande et règle le paiement après avoir reçu les données de paiement du marchand (IBAN/BIC, date d’échéance). Lorsque la transaction est terminée, le marchand livre les marchandises ou services. L’achat est déjà soldé à la livraison.

***
Qu’un marchand décide d’attendre le paiement ou livre immédiatement les marchandises/services dépend de la logique du mode de paiement du marchand. Cela ne joue aucun rôle dans le système Crédit Agricole; la logique de traitement des paiements est identique dans les deux cas.
***

# Configuration Paiement sur facture / Paiement à l’avance
1. Sélectionnez **WooCommerce/Paramètres.**
2. Cliquez sur l’onglet **Paiements.**
3. Défilez jusqu’à **Crédit Agricole Paiement sur facture / Paiement à l’avance.**
  [![Configuration Paiement sur facture / Paiement à l'avance](img/thumbs/Credit_Agricole_Payment_OI_IA_option_700px.png)](img/Credit_Agricole_Payment_OI_IA_option.png)
4. Cliquez sur **Crédit Agricole Paiement sur facture / Paiement à l'avance** ou sur le bouton **Configurer** (à droite) pour ouvrir la page de configuration Paiement sur facture / Paiement à l’avance:</br>
  [![Configuration Paiement sur facture / Paiement à l’avance](img/thumbs/Credit_Agricole_Payment_OI_IA_Configuration_700px.png)](img/Credit_Agricole_Payment_OI_IA_Configuration.png)</br>

Définissez le **Type de paiement** soit sur
 * Paiement sur facture ou sur
 * Paiement à l’avance.

## Action de paiement
Les transactions avec le mode de paiement Paiement sur facture / Paiement à l’avance ne permettent que l’action de paiement **Autorisation** qui déclenche le type de transaction **autorisation** du mode de paiement Paiement sur facture / Paiement à l’avance.  

Les transactions réussies (p. ex. les paiements de commandes) ne sont pas encore confirmées, mais le consommateur reçoit une facture contenant la référence de transaction et les coordonnées bancaires du marchand. Dès que le consommateur a transféré avec succès le montant dû, la transaction sera capturée.

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa banque. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.  

* Si le descripteur est **Désactivé,** la banque du consommateur génère une entrée par défaut pour chaque achat.

* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande.</br>
  Pour modifier le descripteur, utilisez ``create_descriptor`` dans le fichier ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``.</br>
  * Longueur max.: 100 caractères.

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

## Envoyer les renseignements complémentaires
Si cette option est **Activée,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

*Remarque: Les informations supplémentaires comprennent le descripteur même si ce dernier est* **Désactivé.**

# Opérations de traitement ultérieur prises en charge

Pour accéder aux opérations de traitement ultérieur, allez sur **Passerelle de paiement Crédit Agricole** pour ouvrir le tableau des transactions où toutes les transactions réussies sont listées:
[![Passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Cliquez sur un **Identifiant de transaction** pour ouvrir la vue détaillée de la transaction. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.:
![Transaction passerelle de paiement Crédit Agricole](img/Credit_Agricole_PPO_Payment_OI_IA.png)

Les modes de paiement Paiement sur facture / Paiement à l’avance prennent en charge l’opération de traitement ultérieur **Annuler.**  

**Annuler:** Déclenche le type de transaction **annulation-autorisation.** Le paiement sera annulé et la commande correspondante mise à jour au statut **Annulé** dans la gestion des commandes WooCommerce.

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes WooCommerce.
