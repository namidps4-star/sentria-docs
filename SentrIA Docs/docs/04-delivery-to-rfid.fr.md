# De la livraison à l’étiquette RFID, en images

24 décembre 2026. [English version](04-delivery-to-rfid.md)

Étiquetez chaque boîte une seule fois, à son arrivée. Le téléphone dit ce qu’est la boîte. L’étiquette permet ensuite au lecteur RFID de la retrouver, sans ouvrir de carton ni viser un code.

![Six dessins : les boîtes arrivent, on en montre une au téléphone, SentrIA vérifie, chaque boîte reçoit une étiquette, le lecteur les compte, la première à périmer se met devant](images/04-delivery-to-rfid/drawing-fr.png)

## Les six étapes

| Étape | Ce qui se passe | Outil | Dans SentrIA |
| --- | --- | --- | --- |
| 1. La livraison arrive | Faire des piles : même produit, même lot | Table | À la main |
| 2. Scanner | Une boîte par pile, puis dire combien | Téléphone | Construit, bientôt en ligne |
| 3. Vérifier | SentrIA montre seulement les boîtes à problème | Ordinateur | Construit, bientôt en ligne |
| 4. Étiqueter | Une étiquette RFID sur chaque bonne boîte | Imprimante d’étiquettes | À construire |
| 5. Confirmer | Un passage du lecteur compte la pile | Lecteur RFID | À construire |
| 6. Rayon et vente | La date la plus proche devant, étiquette lue au comptoir | Lecteur RFID | À construire |

## Étape 1. La livraison arrive

Gardez les nouvelles boîtes loin des rayons tant qu’elles ne sont pas scannées et étiquetées.

![Des personnes déplacent des cartons de fournitures médicales sur des chariots dans un entrepôt](images/04-delivery-to-rfid/arrive.jpg)

*Des cartons de fournitures médicales dans un entrepôt médical. Photo : C.J. Lovelace.*

1. Ouvrez les cartons sur une table dégagée.
2. Faites une pile par produit et par lot. Deux lots du même produit font deux piles.
3. Gardez la facture du grossiste à côté des piles.

![Une personne compare des boîtes et des flacons de médicaments avec une liste papier](images/04-delivery-to-rfid/unpack.jpg)

*Les boîtes sorties du carton, comparées au papier. Photo : Areca Wilson.*

## Étape 2. Scanner une boîte par pile

Un seul scan suffit pour toute la pile. Personne ne photographie chaque boîte.

1. Sur l’ordinateur, ouvrez **Réception** et choisissez **Connecter un téléphone**.
2. Visez le code à l’écran avec le téléphone et touchez le lien. Rien à installer, pas de mot de passe.
3. Visez une boîte de la pile, puis tapez le nombre de boîtes.

![Écran SentrIA avec un code carré et les mots Visez ce code avec le téléphone](images/04-delivery-to-rfid/connect-phone-fr.png)

*Sur l’ordinateur : le code qui connecte le téléphone. Écran SentrIA, données de test.*

![Trois écrans SentrIA sur téléphone : ouvrir la caméra, taper le nombre de boîtes, voir la liste](images/04-delivery-to-rfid/phone-screens-fr.png)

*Sur le téléphone : ouvrir la caméra, dire combien de boîtes, voir la liste grandir. Écrans SentrIA, données de test.*

Ce que le téléphone lit dépend de la boîte :

| Code sur la boîte | Produit | Lot et péremption |
| --- | --- | --- |
| Petit code carré | Lu par le téléphone | Lus par le téléphone, si le code les contient |
| Long code-barres seul | Lu par le téléphone, nommé une fois la première fois | Recopiés depuis la boîte |

## Étape 3. SentrIA vérifie la livraison

La vérification commence quand le téléphone a fini. Elle montre seulement les piles à regarder : lot ou date manquant, date peu claire, deux dates pour un même lot, ou produit déjà périmé.

![Tableau SentrIA avec un sirop dans la colonne Manquant, sans lot ni date](images/04-delivery-to-rfid/check-fr.png)

*Une pile à regarder : le sirop n’a ni lot ni date. Écran SentrIA, données de test.*

Mettez les boîtes à problème de côté avant d’étiqueter. Une boîte qui repart chez le grossiste n’a pas besoin d’étiquette.

## Étape 4. Coller une étiquette sur chaque boîte

Une étiquette RFID est un autocollant avec une puce minuscule et une antenne plate. Chaque étiquette a son propre numéro. SentrIA relierait ce numéro au produit, au lot et à la péremption de l’étape 2.

![Boîtes de médicaments, dont une dépliée qui montre l’antenne RFID plate à l’intérieur](images/04-delivery-to-rfid/cartons.jpg)

*De vraies boîtes de médicaments avec RFID, d’un projet de recherche allemand. La forme brune est l’antenne, ici intégrée au carton. La vôtre serait un autocollant à l’extérieur. Photo : IPH Hannover.*

![Une étiquette de produit éclairée par l’arrière, qui laisse voir l’antenne RFID sous le code-barres](images/04-delivery-to-rfid/label.jpg)

*Une étiquette avec une puce RFID cachée dedans, éclairée par l’arrière. Photo : Pedalito.*

1. Finissez une pile avant de commencer la suivante, pour ne jamais mélanger les étiquettes.
2. Collez une étiquette sur chaque boîte, toujours au même endroit.
3. Laissez visibles le lot, la péremption et le code-barres.

![Une personne à un bureau avec une imprimante d’étiquettes pendant une réception de marchandises](images/04-delivery-to-rfid/printer.jpg)

*Des étiquettes imprimées au bureau de réception d’un entrepôt médical. Ce sont des étiquettes ordinaires. Les étiquettes RFID s’impriment de la même façon, sur une imprimante faite pour cela. Photo : US Army, via DVIDS.*

L’endroit où l’on colle compte. Le liquide et le métal affaiblissent le signal ([MHL News](https://www.mhlnews.com/transportation-amp-distribution/rfid-optimizing-label-placement), en anglais). Dans des essais publiés en 2006, les étiquettes longue portée ne répondaient plus du tout juste à côté de l’eau ou de l’aluminium des plaquettes ([Pharma Manufacturing](https://www.pharmamanufacturing.com/articles/2006/123), en anglais).

**Testez avant d’acheter un gros rouleau :** prenez 20 produits différents, étiquetez-les, empilez-les comme en rayon et regardez lesquels le lecteur manque. Prenez aussi des sirops et des plaquettes en aluminium.

## Étape 5. Confirmer la pile avec le lecteur

Passez le lecteur une fois au-dessus de la pile étiquetée. Il doit trouver autant d’étiquettes que le nombre tapé sur le téléphone.

![Une personne pointe un lecteur RFID portable vers un bac plein d’articles emballés](images/04-delivery-to-rfid/reader.jpg)

*Compter un bac plein avec un lecteur RFID portable, sans rien sortir. Photo : Jessica Sanchez-Chen.*

- **Même nombre :** la pile peut aller en rayon.
- **Moins d’étiquettes :** une étiquette manque ou ne se lit pas. Écartez les boîtes et repassez.
- **Plus d’étiquettes :** une boîte d’une autre pile s’est glissée dedans.

## Étape 6. Le rayon, puis la vente

Mettez devant la boîte qui périme en premier. Quand une boîte est vendue, son étiquette est lue au comptoir et cette boîte précise sort de la liste.

![Intérieur d’une pharmacie au Sénégal, deux personnes au comptoir devant des rayons pleins](images/04-delivery-to-rfid/pharmacy.jpg)

*Une pharmacie au Sénégal. Photo : Bigfall91.*

Les boîtes déjà en rayon n’ont pas d’étiquette. Laissez-les. Commencez par les nouvelles livraisons, l’ancien stock se vendra tout seul. D’ici là, le lecteur ne voit qu’une partie du rayon.

## Qui fait quoi

Votre logiciel de pharmacie reste. SentrIA et la RFID s’y ajoutent.

| Tâche | Qui la fait |
| --- | --- |
| Réception de commande, stock et prix | Votre logiciel de pharmacie |
| Lot et péremption, si votre logiciel ne les garde pas | SentrIA, avec le téléphone |
| Prévenir : date manquante, peu claire ou dépassée | SentrIA |
| Donner à chaque boîte son propre numéro | Étiquette RFID |
| Retrouver et compter les boîtes étiquetées | Lecteur RFID, avec SentrIA |

## Ce qui marche aujourd’hui

- **Les étapes 2 et 3** sont construites et testées sur ordinateur. Elles ne sont pas encore en ligne, et aucune vraie livraison n’a été scannée avec un vrai téléphone.
- **Les étapes 4 à 6** ne sont pas construites dans SentrIA. Pour connecter un lecteur, il faut d’abord sa marque et son modèle.

## Crédits photo

Les photos d’entrepôt montrent des réserves médicales militaires, car les photos libres de pharmacies qui reçoivent une commande sont rares. Les gestes sont les mêmes. L’usage des photos de l’armée américaine ne signifie pas qu’elle approuve ce document.

- [Moving medical supplies](https://www.dvidshub.net/image/8662665/moving-medical-supplies), C.J. Lovelace, domaine public
- [Medical Logistics supplies the goods](https://www.dvidshub.net/image/2624982/medical-logistics-supplies-goods), Areca Wilson, domaine public
- [Processing incoming materiel](https://www.dvidshub.net/image/9974008/processing-incoming-materiel), US Army, domaine public
- [Innovative RFID technology](https://www.dvidshub.net/image/8877947/innovative-rfid-technology-enhances-inventory-management-52nd-lrs), Jessica Sanchez-Chen, domaine public
- [Boîtes avec étiquette RFID](https://commons.wikimedia.org/wiki/File:Faltschachteln_mit_integriertem_RFID-Tag.jpg), IPH Hannover, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
- [Étiquette RFID dans un autocollant](https://commons.wikimedia.org/wiki/File:RFID_tag_in_a_label_2.png), Pedalito, CC0
- [Intérieur d’une pharmacie](https://commons.wikimedia.org/wiki/File:Inside_drugstore.jpg), Bigfall91, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)

Les photos ont été réduites, rien d’autre n’a changé.
