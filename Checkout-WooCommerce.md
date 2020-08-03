## Configuration de la page de checkout WooCommerce

Par défaut, la page de checkout WooCommerce affiche les champs de saisie / informations ci-après :

1. Détails de facturation
2. Détails d’expédition (peuvent être affichés si différents des détails de facturation) <br/>
   > _Pour permettre l’expédition pour WooCommerce, configurez d’abord vos zones et moyens d’expédition._ <br/> _Sélectionnez **WooCommerce/Réglages** et cliquez sur l’onglet **Expédition.**_
3. Présentation de la commande
4. [Mode de paiement](Accueil#modes-de-paiement-acceptés) sélectionné
5. Avis relatif à la politique de confidentialité

[![Page de checkout](img/thumbs/Credit_Agricole_Checkout_Page_ed_scal.png)](img/Credit_Agricole_Checkout_Page_ed.png)

### Détails de facturation

**Champs disponibles :**<br/>

- Prénom (\*)
- Nom (\*)
- Nom de l’entreprise (facultatif)
- Pays (\*)
- Numéro et nom de rue (adresse ligne 1) (\*)
- Numéro et nom de rue (adresse ligne 2)
- Code postal (\*)
- Ville (\*)
- Téléphone
- Adresse de messagerie (\*)

> _Les champs suivis d'un astérisque (\*) sont obligatoires pour un paiement 3D Secure 2. Ils sont **obligatoires** par défaut._

Vous pouvez modifier la cardinalité (à savoir obligatoire/optionnel/caché) de _Nom de l’entreprise (facultatif), Adresse ligne 2_ et _Téléphone :_

1. Sélectionnez **Apparence** dans votre interface d’administration WordPress.

2. Allez jusqu'à **Personnaliser/WooCommerce/Validation de la commande.**

3. Sélectionnez la valeur souhaitée dans la liste déroulante : <br/> 
[![Champ Personnalisation](img/thumbs/Credit_Agricole_Customize_Cardinality_Fields_ed_scal_2.png)](img/Credit_Agricole_Customize_Cardinality_Fields_ed_2.png)

4. Cliquez sur **Publier** pour enregistrer les modifications.

### Détails d’expédition

Par défaut, l’adresse de facturation est configurée comme adresse d’expédition. Si les adresses de facturation et d’expédition sont différentes, les consommateurs peuvent afficher des champs de saisie supplémentaires pour les détails d’expédition en cochant la case **Expédier à une adresse différente ?**

**Champs disponibles :**<br/>

- Prénom (\*)
- Nom (\*)
- Nom de l’entreprise (facultatif)
- Pays (\*)
- Numéro et nom de rue (adresse ligne 1) (\*)
- Numéro et nom de rue (adresse ligne 2)
- Code postal (\*)
- Ville (\*)
- Notes de commande (facultatif)

> _Les champs suivis d'un astérisque (\*) sont obligatoires pour un paiement 3D Secure 2. Ils sont **obligatoires** par défaut._

Vous ne pouvez pas modifier la cardinalité des champs des détails d’expédition. Ces réglages correspondent aux réglages du champ **Détails de facturation.**

### Paiement invité

1. Pour activer/désactiver la fonction **Paiement invité,** sélectionnez **WooCommerce/Réglages.**

2. Cliquez sur l'onglet **Comptes et confidentialité.**

3. Cochez/décochez la case **Autoriser les clients à passer commande sans compte :** <br/>
[![Paiement invité](img/thumbs/Credit_Agricole_Guest_Checkout_ed_scal.png)](img/Credit_Agricole_Guest_Checkout_ed.png)

4. Cliquez sur **Enregistrer les modifications** pour enregistrer les modifications.

### Conditions générales de vente

1. Pour ajouter des conditions générales de vente à votre boutique, sélectionnez **WooCommerce/Réglages.**

2. Cliquez sur l’onglet **Avancé.**

3. Sélectionnez la page à afficher comme page **Conditions générales de vente** dans la liste déroulante : <br/> [![Conditions générales de vente](img/thumbs/Credit_Agricole_Terms_and_Conditions_ed_scal.png)](img/Credit_Agricole_Terms_and_Conditions_ed.png)

4. Cliquez sur **Enregistrer les modifications** pour enregistrer les modifications.

### Champs supplémentaires

Par défaut, WooCommerce ne vous permet pas d’ajouter des champs personnalisés au processus de paiement. Ceci est uniquement possible avec un codage personnalisé ou à l’aide d'un plugin WordPress supplémentaire.

Plugins gratuits :

- [Checkout Manager pour WooCommerce](https://wordpress.org/plugins/woocommerce-checkout-manager/)
- [Checkout Field Editor (Checkout Manager) pour WooCommerce](https://wordpress.org/plugins/woo-checkout-field-editor-pro/)
