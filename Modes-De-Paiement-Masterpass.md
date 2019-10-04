Masterpass est un service de portefeuille numérique gratuit. Les données de paiement et d’expédition sont stockées. Ainsi, le consommateur peut effectuer des achats sans avoir à saisir de nouveau l’adresse de livraison/facturation ou les données de la carte de crédit.

Le portefeuille Masterpass fonctionne avec les principales cartes de crédit, de débit et cartes prépayées, comme Mastercard, Maestro, Diners Club International, Discover, Visa et American Express.

# Configuration Masterpass
1. Sélectionnez **WooCommerce/Paramètres.**
2. Cliquez sur l’onglet **Paiements.**
3. Défilez jusqu’à **Crédit Agricole Masterpass.**</br>
  [![Configuration Masterpass](img/thumbs/Credit_Agricole_Masterpass_option_700px.png)](img/Credit_Agricole_Masterpass_option.png)
4. Cliquez sur **Crédit Agricole Masterpass** ou sur le bouton **Configurer** (à droite) pour ouvrir la page de configuration Masterpass:</br>
  [![Configuration Masterpass](img/thumbs/Credit_Agricole_Masterpass_Configuration_700px.png)](img/Credit_Agricole_Masterpass_Configuration_new.png)

## Action de paiement
Deux actions de paiement différentes sont possibles avec le mode de paiement Masterpass:

**1. Autorisation:** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc réservés uniquement. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.

  * Cette action de paiement du mode de paiement Masterpass déclenche le type de transaction **autorisation.**
  * La commande créée dans la gestion des commandes WooCommerce aura le statut **Autorisé.**

**2. Achat:** Définissez l’action de paiement sur **Achat** pour capturer/facturer automatiquement les paiements des commandes.

  * Cette action de paiement du mode de paiement Masterpass déclenche le type de transaction **achat.**
  * La commande créée dans la gestion des commandes WooCommerce aura le statut **En cours de traitement.**

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa compagnie de cartes de crédit. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.  

* Si le descripteur est **Désactivé,** l’émetteur/acquéreur génère une entrée par défaut pour chaque achat.

* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande.</br>
Pour modifier le descripteur, utilisez ``create_descriptor`` dans le fichier ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``.

  **Données et structure:**
  * Le nom du commerçant ainsi que son emplacement s’affichent généralement sur le relevé bancaire du titulaire de la carte (données statiques). Ces champs, ou du moins une partie, sont utilisés pour afficher les données dynamiques sur le relevé du titulaire de la carte.  
  Outre ces données statiques, vous pouvez ajouter des renseignements sur les transactions pour une référence plus précise de vos ventes. Vous pouvez utiliser par exemple un numéro de facture, un numéro de réservation ou un identifiant de transaction. Ces données vous (marchand) sont généralement transmises. Étant donné que le champ a une longueur fixe, plus le nom du marchand est long, plus le nombre de caractères prévu pour les données dynamiques est plus petit, p. ex.:

    * VISA: Désignation: 25 caractères, emplacement: 13 caractères  
    * Mastercard: Désignation: 22 caractères, emplacement: 13 caractères   

  * Il faut prendre en compte tous ces paramètres avant de définir un descripteur dynamique car le texte dépassant la longueur autorisée est coupé et supprimé.

  * Veuillez noter que des restrictions spécifiques s’appliquent en fonction des systèmes de cartes.

  * La Crédit Agricole Bank reçoit les données de la transaction via la plateforme de traitement Crédit Agricole, cherche l’adresse du marchand, consolide les données d’adresse statiques et les données de vente dynamiques (qui incluent le nom et l’emplacement du marchand) et transmet à l’émetteur les données et la demande de paiement. La quantité de données qui apparaîtra plus tard sur le relevé du client peut varier d’un émetteur à un autre.

  *Remarque: L’émetteur est libre de décider lesquelles des données fournies dans le descripteur dynamique sont imprimées sur le relevé du titulaire de la carte. Par conséquent, Crédit Agricole ne peut pas garantir que les données du descripteur dynamique sont entièrement imprimées sur le relevé du titulaire de la carte.*

Activez cette option pour envoyer le descripteur à chaque demande/réponse.


## Envoyer les renseignements complémentaires
Si cette option est **Activée,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

*Remarque: Les informations supplémentaires comprennent le descripteur même si ce dernier est* **Désactivé.**

# Opérations de traitement ultérieur prises en charge

Pour accéder aux opérations de traitement ultérieur, allez sur **Passerelle de paiement Crédit Agricole** pour ouvrir le tableau des transactions où toutes les transactions réussies sont listées:
[![Passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Cliquez sur un **Identifiant de transaction** pour ouvrir la vue détaillée de la transaction. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.:
![Transaction via la passerelle de paiement Crédit Agricole](img/Credit_Agricole_PPO_Masterpass.png)

En fonction de vos paramètres **Action de paiement,** il existe différentes options pour les opérations de traitement ultérieur Masterpass:

## Action de paiement: autorisation
**1. Annuler:** Déclenche le type de transaction **annulation-autorisation.** Le paiement sera annulé et la commande correspondante mise à jour au statut **Annulé** dans la gestion des commandes WooCommerce.

**2. Capture de données:** Déclenche le type de transaction **capture de données-autorisation.** Le paiement sera capturé/facturé et la commande correspondante mise à jour au statut **En cours de traitement** dans la gestion des commandes WooCommerce.

**3. Remboursement:** Déclenche le type de transaction **annulation-capture de données.** Le paiement/la facture sera remboursé et la commande correspondante mise à jour au statut **Remboursé** dans la gestion des commandes WooCommerce.

**4. Remboursement partiel:** Déclenche le type de transaction **annulation-capture de données.** Cette opération de traitement ultérieur peut être déclenchée dans la gestion des commandes WooCommerce, comme décrit dans le [processus de remboursement WooCommerce](Processus-de-remboursement-WooCommerce).

## Action de paiement: achat
  **1. Remboursement:** Déclenche le type de transaction **remboursement-achat.** Le paiement/la facture sera remboursé et la commande correspondante mise à jour au statut **Remboursé** dans la gestion des commandes WooCommerce.

  **2. Remboursement partiel:** Déclenche le type de transaction **remboursement-achat.** Cette opération de traitement ultérieur peut être déclenchée dans la gestion des commandes WooCommerce, comme décrit dans le [processus de remboursement WooCommerce](Processus-de-remboursement-WooCommerce).

***
Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes WooCommerce.
