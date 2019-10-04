Le virement SEPA n’est pas un mode de paiement au sens traditionnel du terme. Il sert à exécuter l’action de paiement **Remboursement** pour les autres modes de paiement pris en charge: [iDEAL](Modes-De-Paiement-iDEAL), [Prélèvement SEPA](Modes-De-Paiement-Prélèvement-SEPA) et [Sofort.](Modes-De-Paiement-Sofort.)

Une configuration correcte du virement SEPA est requise pour pouvoir effectuer les remboursements avec les modes de paiement [iDEAL](Modes-De-Paiement-iDEAL), [Prélèvement SEPA](Modes-De-Paiement-Prélèvement-SEPA) et [Sofort.](Modes-De-Paiement-Sofort.)

# Configuration virement SEPA

1. Sélectionnez **WooCommerce/Paramètres.**
2. Cliquez sur l’onglet **Paiements.**
3. Défilez jusqu’à **Crédit Agricole Virement SEPA.**</br>
  [![Liste des paiements](img/thumbs/Credit_Agricole_SEPA_Credit_Transfer_1_700px.png)](img/Credit_Agricole_SEPA_Credit_Transfer_1.png)
4. Cliquez sur **Crédit Agricole Virement SEPA** ou sur le bouton **Configurer** (à droite) pour ouvrir la page de configuration Virement SEPA: </br>
  [![Configuration virement SEPA](img/thumbs/Credit_Agricole_SEPA_Credit_Transfer_config_700px.png)](img/Credit_Agricole_SEPA_Credit_Transfer_config_2.png)

Le virement SEPA est utilisé pour effectuer un remboursement avec les modes de paiement [iDEAL](Modes-De-Paiement-iDEAL), [Prélèvement SEPA](Modes-De-Paiement-Prélèvement-SEPA) et [Sofort](Modes-De-Paiement-Sofort.), par ex. pour rembourser le client si les articles livrés sont défectueux ou ne répondent pas aux attentes du client.

Les champs suivants sont *obligatoires:*

* **Identifiant de compte marchand (MAID)**
* **Secret Key**
* **Adresse du serveur Crédit Agricole (URL)**
* **Nom d’utilisateur**
* **Mot de passe**

*Remarque: Vous pouvez commander également l’option* **cross-MAID** *(croisement-des-modes-de-paiement) et l’activer par le [support technique Crédit Agricole](Données-de-contact).*

# Opérations de traitement ultérieur prises en charge

Le type de transaction **Virement SEPA** est déclenché si vous cliquez sur le bouton **Remboursement.** Le paiement/la facture sera remboursé et la commande correspondante dans la gestion des commandes WooCommerce sera mise à jour pour indiquer le statut **Remboursé.**

L’action de paiement **Remboursement** est valable également pour un montant partiel du paiement jusqu’à épuisement du montant total.

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes WooCommerce.
