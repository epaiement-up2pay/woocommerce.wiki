Vous pouvez tester gratuitement tous les modes de paiement. Vous trouvez dans cette page les informations d’identification requises pour le test.

## Informations d’identification de test
L’extension WooCommerce Crédit Agricole est préconfigurée avec les données de test suivantes:

* L’URL du serveur Crédit Agricole
  * En test: `https://api-test.secure.epaiement-up2pay.fr/`
  * _Pour l’activation, vous devrez saisir l’URL de production, ex.: </br> `https://api.secure.epaiement-up2pay.fr/`_
* Pour les cartes de crédit: l’URL de la Crédit Agricole Payment Page v2 (URL WPP v2)
  * En test: `https://page-test.secure.epaiement-up2pay.fr/`
  * _Pour l’activation, vous devrez saisir l’URL de production, ex.: </br> `https://page.secure.epaiement-up2pay.fr/`_
* Le nom d’utilisateur
* Le mot de passe
* L’identifiant de compte marchand (MAID)
* La clé de cryptage

Une fois le processus d’installation terminé, ces informations d’identification de test sont automatiquement affichées dans les champs correspondants sur la [page de configuration spécifique au mode de paiement](La-Configuration).

## Autres informations d’identification de test

Elles concernent les identifications de test de l’environnement de chaque mode de paiement:

### Test du mode de paiement carte de crédit (3D Secure)

| Marque | Numéro de carte  | Date d’expiration | Code CVC | Mot de passe ACS |
| ------ | ---------------- | ----------------- | -------- | ---------------- |
| Visa   | 4012000300001003 | 01/2023           | 003      | wirecard         |

> Des informations supplémentaires et d’identification de test:
- [Informations d’identification de test](https://doc.wirecard.com/CC_Main.html#CreditCard_TestCredentials)
- [Cartes de crédit de test sans 3D Secure](https://doc.wirecard.com/CC_Main.html#API_CC_TestCards_Non3D_Process)
- [Cartes de crédit de test avec 3D Secure](https://doc.wirecard.com/CC_Main.html#API_CC_TestCards_3D)
- [Cartes de crédit de test avec 3D Secure 2](https://doc.wirecard.com/CC_Main.html#CreditCard_3DS2_TestCards)

### Test du mode de paiement Alipay Cross-border

| Nom de compte             | Mot de passe | Mot de passe de paiement |
| ------------------------- | ------------ | ------------------------ |
| alipaytest20091<span></span>@gmail.com | 111111       | 111111                   |

> Des informations supplémentaires et d’identification de test sont disponibles [ici](https://doc.wirecard.com/AlipayCrossBorder_Main.html#AlipayCrossBorder_TestCredentials).

### Test du mode de paiement Facture avec garantie de paiement par Crédit Agricole

Saisissez votre date de naissance (âge minimum: 18).

> Des informations supplémentaires et d’identification de test sont disponibles [ici](https://doc.wirecard.com/GuaranteedInvoice_Main.html#GuaranteedInvoice_TestCredentials).

### Test du mode de paiement iDEAL

Sélectionnez une banque et confirmez la transaction. Aucune autre entrée n’est requise.

> Des informations supplémentaires et d’identification de test sont disponibles [ici](https://doc.wirecard.com/iDEAL_Main.html#iDEAL_TestCredentials).

### Test des modes de paiement Paiement sur facture/Paiement à l’avance

Aucune autre entrée n’est requise.

> Des informations supplémentaires et d’identification de test sont disponibles [ici](https://doc.wirecard.com/POIPIA_Main.html#POIPIA_TestCredentials).

### Test du mode de paiement PayPal

| Nom de compte  | Nom d’utilisateur                       | Mot de passe  |
| -------------- | --------------------------------------- | ------------- |
| WD PayPal TEST | paypal.buyer2<span></span>@wirecard.com | Wirecardbuyer |

> Des informations supplémentaires et d’identification de test sont disponibles [ici](https://doc.wirecard.com/PayPal_Main.html#PayPal_TestCredentials).

### Test du mode de paiement prélèvement SEPA

| Nom      | IBAN               |
| -------- | ------------------ |
| Jane Doe | DE42512308000000060004 |

> Des informations supplémentaires et d’identification de test sont disponibles [ici](https://doc.wirecard.com/SEPADirectDebit_Rest.html#SEPADirectDebit_TestCredentials).

### Test du mode de paiement Sofort.

| Pays                              | Nom de la banque        | Identifiant utilisateur                      | Mot de passe                                 | Numéro de compte                   | TAN                                          |
| ---------------------------------- | ----------------------- | -------------------------------------------- | -------------------------------------------- | ---------------------------------- | -------------------------------------------- |
| Sélectionnez une option disponible | Banque de démonstration | N’importe quel texte (4 caractères au moins) | N’importe quel texte (4 caractères au moins) | Sélectionnez une option disponible | N’importe quel texte (4 caractères au moins) |

> Des informations supplémentaires et d’identification de test sont disponibles [ici](https://doc.wirecard.com/Sofort_Main.html#Sofort_TestCredentials).
