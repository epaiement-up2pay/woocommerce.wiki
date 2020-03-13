La carte de crédit est l’un des modes de paiement les plus fréquemment utilisés dans le monde. Elle permet au consommateur (détenteur de la carte) d’acheter des marchandises et services en utilisant une carte de crédit (virtuelle).

# Configuration Carte de crédit
1. Sélectionnez **WooCommerce/Paramètres.**
2. Cliquez sur l’onglet **Paiements.**
3. Défilez jusqu’à **Crédit Agricole Carte de crédit.**</br>
  [![Configuration Carte de crédit](img/thumbs/Credit_Agricole_Credit_Card_option_700px.png)](img/Credit_Agricole_Credit_Card_option.png)
4. Cliquez sur **Crédit Agricole Carte de crédit** ou sur le bouton **Configurer** (à droite) pour ouvrir la page de configuration Carte de crédit :</br>
  [![Configuration Carte de crédit](img/thumbs/Credit_Agricole_Credit_Card_Configuration_scal.png)](img/Credit_Agricole_Credit_Card_Configuration.png)

## Plafonds avec et sans 3-D Secure
En fonction de la valeur de la commande, vous devrez envisager de réduire les risques de non-paiement et simplifier le processus de paiement. Par conséquent, l’extension permet de configurer des plafonds avec et sans 3-D Secure.

Les paramètres des valeurs plafond définies ici doivent correspondre aux valeurs plafond définies dans votre contrat acquéreur. Les paramètres du contrat d’acquisition ne peuvent pas être annulés par les paramètres de l’extension.   

Les six exemples ci-après vous aident à définir les plafonds en fonction de la valeur de la <br/> commande : <br/>
[![Plafonds 3D](img/thumbs/Credit_Agricole_Creditcard_3D_Secure_new_700px.png)](img/Credit_Agricole_Creditcard_3D_Secure_new.png)

### 3-D Secure uniquement via MAID 3-D Secure

Vous pouvez également exiger que tous vos paiements soient effectués avec 3-D Secure en saisissant uniquement votre **MAID 3-D Secure** et votre **Secret Key 3-D Secure.** Les champs **MAID** et **Secret Key** sont vides :
[![Configuration de 3-D Secure](img/thumbs/Credit_Agricole_Credit_Card_Configuration_2_700px.png)](img/Credit_Agricole_Credit_Card_Configuration_2.png)

Dans ce cas de figure, les valeurs plafonds 3-D Secure définies ne sont pas prises en compte et tous les paiements sont traités avec 3-D Secure.

## Action de paiement
Deux actions de paiement différentes sont possibles avec le mode de paiement Carte de crédit :  

**1. Autorisation :** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc réservés uniquement. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.
  * Cette action de paiement du mode de paiement Carte de crédit déclenche le type de transaction **autorisation.**
  * La commande créée dans la gestion des commandes WooCommerce aura le statut **Autorisé.**

**2. Achat :** Définit l’action de paiement sur **Achat** pour facturer automatiquement les paiements des commandes.
  * Cette action de paiement du mode de paiement Carte de crédit déclenche le type de transaction **Achat.**
  * La commande créée dans la gestion des commandes WooCommerce aura le statut **En cours de traitement.**

## Indicateur de défi
Utilisez cette fonction pour définir votre préférence concernant la soumission ou non de chaque transaction par carte de crédit à une [authentification forte du client (SCA)](https://doc.wirecard.com/CreditCard_3DS2.html#CreditCard_PSD2_SCA).

> _La [**D**irective sur les **S**ervices de **P**aiement 2 (DSP2)](https://doc.wirecard.com/CreditCard_3DS2.html#CreditCard_PSD2) a pour but de réduire la fraude dans le secteur européen de l’e-commerce. Elle rend la SCA obligatoire pour les paiements en ligne initiés par le consommateur._

Options disponibles :

* **Pas de préférence** (par défaut).
* **Aucun défi demandé :** Sélectionnez cette option si vous ne voulez pas demander une SCA pour chaque transaction par carte de crédit. Si cette option est sélectionnée, il peut y avoir un taux de change plus élevé mais également une augmentation du risque de fraude.

  > _Aucun transfert de responsabilité n’a lieu._

* **Défi demandé :** Sélectionnez cette option pour demander une SCA pour chaque transaction par carte de crédit. Si cette option est sélectionnée, cela peut réduire la fraude mais également entraîner un taux de change plus faible.

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa compagnie de cartes de crédit. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.  

* Si le descripteur est **Désactivé,** l’émetteur/acquéreur génère une entrée par défaut pour chaque achat.

* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande.</br>
Pour modifier le descripteur, utilisez ``create_descriptor`` dans le fichier ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``.

  **Données et structure :**  
  * Le nom du marchand ainsi que son emplacement s’affichent généralement sur le relevé bancaire du titulaire de la carte (données statiques). Ces champs, ou du moins une partie, sont utilisés pour afficher les données dynamiques sur le relevé du titulaire de la carte.  
  Outre ces données statiques, vous pouvez ajouter des renseignements sur les transactions pour une référence plus précise de vos ventes. Vous pouvez utiliser par exemple un numéro de facture, un numéro de réservation ou un identifiant de transaction. Ces données vous (marchand) sont généralement transmises. Étant donné que le champ a une longueur fixe, plus le nom du marchand est long, plus le nombre de caractères prévu pour les données dynamiques est plus petit, p. ex. :

      * VISA : Désignation : 25 caractères, emplacement : 13 caractères  
      * Mastercard : Désignation : 22 caractères, emplacement : 13 caractères
      * JBC : Désignation : 25 caractères, emplacement : 13 caractères   

  * Il faut prendre en compte tous ces paramètres avant de définir un descripteur dynamique car le texte dépassant la longueur autorisée est coupé et supprimé.

  * Veuillez noter que des restrictions spécifiques s’appliquent en fonction des systèmes de cartes.

  * *Remarque : L’émetteur est libre de décider lesquelles des données fournies dans le descripteur dynamique sont imprimées sur le relevé du titulaire de la carte. Par conséquent, Crédit Agricole ne peut pas garantir que les données du descripteur dynamique sont entièrement imprimées sur le relevé du titulaire de la carte.*

  * La Crédit Agricole Bank reçoit les données de la transaction via la plateforme de traitement Crédit Agricole, cherche l’adresse du marchand, consolide les données d’adresse statiques et les données de vente dynamiques (qui incluent le nom et l’emplacement du marchand) et transmet à l’émetteur les données et la demande de paiement. La quantité de données qui apparaîtra plus tard sur le relevé du client peut varier d’un émetteur à un autre.

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

## Envoyer les renseignements complémentaires
Si cette option est **Activée,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

*Remarque : Les informations supplémentaires comprennent le descripteur même si ce dernier est* **Désactivé.**

## Paiement en un clic

[![Paiement en un clic](img/thumbs/Credit_Agricole_Credit_Card_Configuration_3_700px.png)](img/Credit_Agricole_Credit_Card_Configuration_3.png)

Les paiements par carte de crédit avec l’extension Crédit Agricole prennent en charge les *paiements récurrents,* permettant au consommateur de procéder au règlement sans avoir à saisir de nouveau les données de sa carte de crédit.

### Activer le paiement en un clic

Si cette option est **Activée,** les consommateurs seront invités à enregistrer les données de leur carte de crédit pour une utilisation ultérieure (paiements récurrents, paiement en un clic).

La carte de crédit figurera dans la liste des modes de paiement disponibles lorsque le consommateur procédera au règlement la prochaine fois. Les données de la carte de crédit ne doivent pas être modifiées et peuvent être supprimées à tout moment.

# Opérations de traitement ultérieur prises en charge

Pour accéder aux opérations de traitement ultérieur, allez sur **Passerelle de paiement Crédit Agricole** pour ouvrir le tableau des transactions où toutes les transactions réussies sont listées :

[![Passerelle de paiement Crédit Agricole](img/thumbs/Credit_Agricole_Payment_Gateway_page_1_700px.png)](img/Credit_Agricole_Payment_Gateway_page_1.png)

Cliquez sur un **Identifiant de transaction** pour ouvrir la vue détaillée de la transaction. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex. :

![Transaction via la passerelle de paiement Crédit Agricole](img/Credit_Agricole_PPO_Credit_Card.png)

En fonction de vos paramètres **Action de paiement,** il existe différentes options pour les traitements ultérieurs Carte de crédit :

## Action de paiement : autorisation
 **1. Annuler :** Déclenche le type de transaction **annulation-autorisation.** Le paiement sera annulé et la commande correspondante mise à jour au statut **Annulé** dans la gestion des commandes WooCommerce.

 **2. Capture de données :** Déclenche le type de transaction **capture de données-autorisation.** Le paiement sera capturé/facturé et la commande correspondante mise à jour au statut **En cours de traitement** dans la gestion des commandes WooCommerce.

 **3. Remboursement :** Déclenche le type de transaction **remboursement-capture de données.** Le paiement/la facture sera remboursé et la commande correspondante mise à jour au statut **Remboursé** dans la gestion des commandes WooCommerce.

 **4. Remboursement partiel :** Déclenche le type de transaction **remboursement-capture de données.** Cette opération de traitement ultérieur peut être déclenchée dans la gestion des commandes WooCommerce, comme décrit dans le [processus de remboursement WooCommerce](Processus-de-remboursement-WooCommerce).

## Action de paiement : achat
 **1. Remboursement :** Déclenche le type de transaction **remboursement-achat.** Le paiement/la facture sera remboursé et la commande correspondante mise à jour au statut **Remboursé** dans la gestion des commandes WooCommerce.

 **2. Remboursement partiel :** Déclenche le type de transaction **remboursement-achat.** Cette opération de traitement ultérieur peut être déclenchée dans la gestion des commandes WooCommerce, comme décrit dans le [processus de remboursement WooCommerce](Processus-de-remboursement-WooCommerce).

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes WooCommerce.
