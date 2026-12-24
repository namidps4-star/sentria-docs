# From delivery to RFID tag, in pictures

24 December 2026. [Version française](04-delivery-to-rfid.fr.md)

Tag every box once, when it arrives. The phone says what the box is. The tag then lets the RFID reader find it without anyone opening a carton or aiming at a code.

![Six drawings: the boxes arrive, one is shown to the phone, SentrIA checks, each box gets a tag, the reader counts them, the first to expire goes in front](images/04-delivery-to-rfid/drawing-en.png)

## The six steps

| Step | What happens | Tool | In SentrIA |
| --- | --- | --- | --- |
| 1. Delivery arrives | Put the boxes in piles: same product, same lot | Table | By hand |
| 2. Scan | One box per pile, then say how many | Phone | Built, live soon |
| 3. Check | SentrIA shows only the boxes with a problem | Computer | Built, live soon |
| 4. Tag | One RFID tag on each good box | Tag printer | To build |
| 5. Confirm | One pass with the reader counts the pile | RFID reader | To build |
| 6. Shelf and sale | Oldest date in front, tag read at the counter | RFID reader | To build |

## Step 1. The delivery arrives

Keep new boxes away from the shelves until they are scanned and tagged.

![People moving cartons of medical supplies on carts in a warehouse](images/04-delivery-to-rfid/arrive.jpg)

*Cartons of medical supplies in a medical warehouse. Photo: C.J. Lovelace.*

1. Open the cartons on a clear table.
2. Make one pile per product and lot. Two lots of the same product are two piles.
3. Keep the wholesaler’s invoice next to the piles.

![A person checks medicine boxes and bottles on a table against a paper list](images/04-delivery-to-rfid/unpack.jpg)

*Boxes out of the carton, checked against the paper. Photo: Areca Wilson.*

## Step 2. Scan one box per pile

One scan covers the whole pile. Nobody photographs every box.

1. On the computer, open **Receiving check** and choose **Connect a phone**.
2. Point the phone at the code on the screen and tap the link. There is no app to install and no password.
3. Point the phone at one box of the pile, then type how many boxes there are.

![SentrIA screen with a square code and the words Point the phone at this code](images/04-delivery-to-rfid/connect-phone-en.png)

*On the computer: the code that connects the phone. SentrIA screen, test data.*

![Three SentrIA phone screens: start the camera, type the number of boxes, see the list](images/04-delivery-to-rfid/phone-screens-en.png)

*On the phone: turn on the camera, say how many boxes, see the list grow. SentrIA screens, test data.*

What the phone reads depends on the box:

| Code on the box | Product | Lot and expiry |
| --- | --- | --- |
| Small square code | Read by the phone | Read by the phone, when the code holds them |
| Long barcode only | Read by the phone, named once the first time | Copied from the box |

## Step 3. SentrIA checks the delivery

The check starts when the phone is finished. It shows only the piles to look at: a missing lot or date, an unclear date, two dates for one lot, or a product already expired.

![SentrIA board with one syrup in the Missing column because it has no lot and no date](images/04-delivery-to-rfid/check-en.png)

*One pile needs a look: the syrup has no lot and no date. SentrIA screen, test data.*

Set the problem boxes aside before tagging. A box that goes back to the wholesaler does not need a tag.

## Step 4. Put a tag on each box

An RFID tag is a sticker with a tiny chip and a flat antenna. Each tag has its own number. SentrIA would link that number to the product, lot and expiry from step 2.

![Medicine cartons, one unfolded to show the flat RFID antenna inside](images/04-delivery-to-rfid/cartons.jpg)

*Real medicine cartons with RFID, from a German research project. The brown shape is the antenna, here built into the carton. Yours would be a sticker on the outside. Photo: IPH Hannover.*

![A product label lit from behind, showing the RFID antenna under the barcode](images/04-delivery-to-rfid/label.jpg)

*A label with a tag hidden in it, lit from behind. Photo: Pedalito.*

1. Finish one pile before starting the next, so tags never get mixed up.
2. Stick one tag on every box, always in the same place.
3. Leave the lot, the expiry and the barcode visible.

![A person at a desk with a label printer while goods are being received](images/04-delivery-to-rfid/printer.jpg)

*Labels printed at the receiving desk of a medical warehouse. These are ordinary labels. RFID tags can be printed the same way, on a printer made for them. Photo: US Army, via DVIDS.*

Where the tag goes matters. Liquid and metal weaken the signal ([MHL News](https://www.mhlnews.com/transportation-amp-distribution/rfid-optimizing-label-placement)). In tests reported in 2006, long-range tags gave no answer at all right next to water or blister foil ([Pharma Manufacturing](https://www.pharmamanufacturing.com/articles/2006/123)).

**Test before buying a big roll:** take 20 different products, tag them, stack them as on your shelf and see which ones the reader misses. Include syrups and foil blister packs.

## Step 5. Confirm the pile with the reader

Pass the reader over the tagged pile once. It should find as many tags as the number typed on the phone.

![A person points a handheld RFID reader at a crate full of wrapped items](images/04-delivery-to-rfid/reader.jpg)

*Counting a full crate with a handheld RFID reader, without taking anything out. Photo: Jessica Sanchez-Chen.*

- **Same number:** the pile can go to the shelf.
- **Fewer tags:** a tag is missing or cannot be read. Move the boxes apart and pass again.
- **More tags:** a box from another pile got in.

## Step 6. Shelf, then sale

Put the box that expires first in front. When a box is sold, its tag is read at the counter and that exact box leaves the list.

![Inside a pharmacy in Senegal, two people at the counter in front of full shelves](images/04-delivery-to-rfid/pharmacy.jpg)

*A pharmacy in Senegal. Photo: Bigfall91.*

The boxes already on your shelves have no tag. Leave them. Start with new deliveries, and the old stock sells out on its own. Until then, the reader sees only part of the shelf.

## Who does what

Your pharmacy software stays. SentrIA and RFID add to it.

| Job | Who does it |
| --- | --- |
| Receive the order, stock and prices | Your pharmacy software |
| Lot and expiry, if your software does not keep them | SentrIA, with the phone |
| Warn about missing, unclear or expired dates | SentrIA |
| Give each box its own number | RFID tag |
| Find and count tagged boxes | RFID reader, with SentrIA |

## What works today

- **Steps 2 and 3** are built and tested on a computer. They are not live yet, and no real delivery has been scanned with a real phone.
- **Steps 4 to 6** are not built in SentrIA. Connecting a reader needs its brand and model first.

## Photo credits

The warehouse photos show military medical stores, because free photos of pharmacies receiving orders are rare. The gestures are the same. Use of the US military photos does not imply their endorsement.

- [Moving medical supplies](https://www.dvidshub.net/image/8662665/moving-medical-supplies), C.J. Lovelace, public domain
- [Medical Logistics supplies the goods](https://www.dvidshub.net/image/2624982/medical-logistics-supplies-goods), Areca Wilson, public domain
- [Processing incoming materiel](https://www.dvidshub.net/image/9974008/processing-incoming-materiel), US Army, public domain
- [Innovative RFID technology](https://www.dvidshub.net/image/8877947/innovative-rfid-technology-enhances-inventory-management-52nd-lrs), Jessica Sanchez-Chen, public domain
- [Cartons with RFID tag](https://commons.wikimedia.org/wiki/File:Faltschachteln_mit_integriertem_RFID-Tag.jpg), IPH Hannover, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)
- [RFID tag in a label](https://commons.wikimedia.org/wiki/File:RFID_tag_in_a_label_2.png), Pedalito, CC0
- [Inside drugstore](https://commons.wikimedia.org/wiki/File:Inside_drugstore.jpg), Bigfall91, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)

Photos were made smaller, nothing else was changed.
