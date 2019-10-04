eps-Überweisung (electronic payment standard) est l’un des modes de paiement en ligne les plus populaires en Autriche. Il repose sur le système bancaire en ligne établi de la plupart des banques autrichiennes.

# Configuration eps-Überweisung
1. Sélectionnez **WooCommerce/Paramètres.**
2. Cliquez sur l’onglet **Paiements.**
3. Défilez jusqu’à **Crédit Agricole eps-Überweisung.**
  [![Configuration eps](img/thumbs/Credit_Agricole_eps_config_700px.png)](img/Credit_Agricole_eps_config.png)
4. Cliquez sur **Crédit Agricole eps-Überweisung** ou sur le bouton **Configurer** (à droite) pour ouvrir la page de configuration eps-Überweisung:
  [![Configuration eps](img/thumbs/Credit_Agricole_eps_config_2_700px.png)](img/Credit_Agricole_eps_config_2.png)

## Action de paiement
Le paiement avec le mode de paiement eps-Überweisung n’admet que l’option **Achat** et le type de transaction **débit** est déclenché avec le mode de paiement eps-Überweisung.

Les transactions réussies (par ex. les paiements de commandes) sont capturées/facturées automatiquement et ne doivent pas être confirmées manuellement.  

## Descripteur
Le descripteur est le texte décrivant une commande sur le relevé bancaire du consommateur émis par sa banque. Il fournit des informations sur le consommateur en reliant un achat dans votre boutique à un débit spécifique sur le compte du consommateur.
* Si le descripteur est **Désactivé,** la banque du consommateur génère une entrée par défaut pour chaque achat.
* Si le descripteur est **Activé,** le texte du descripteur par défaut est composé des 9 premiers caractères du nom de la boutique et du numéro de commande. Pour modifier le descripteur, utilisez ``create_descriptor`` dans le fichier ``woocommerce-credit-agricole-ee/credit-agricole-woocommerce-extension/classes/helper/class-additional-information.php``. Longueur max.: 64 caractères

Activez cette option pour envoyer le descripteur à chaque demande/réponse.

## Envoyer des informations supplémentaires
Si cette fonctionnalité est **Activée,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignement complémentaires incluent l’adresse de facturation/de livraison, le panier de commande et le descripteur.

*Remarque: Les informations supplémentaires comprennent le descripteur même si le descripteur est* **désactivé.**

# Opérations de traitement ultérieur prises en charge

Les opérations de traitement ultérieur ne sont actuellement pas disponibles pour eps-Überweisung.
