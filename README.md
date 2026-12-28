# RNFA-SSTV rev A

**Interface USB isolée pour la SSTV et les modes numériques audio**, entre un PC et une radio.
Un seul câble USB-C côté PC, une prise mini-DIN 6 côté radio.

![Carte RNFA-SSTV, vue 3D](4_Images_et_logo/RNFA-SSTV_3D_cote_USB.png)

> [!WARNING]
> **Prototype.** Lire « Mise en service » dans la documentation technique avant le premier branchement.

## Caractéristiques

| | |
|---|---|
| Liaison PC | USB-C : carte son CM108B, port COM CH340C et alimentation 5 V |
| Liaison radio | Mini-DIN 6, brochage DATA courant |
| PTT | RTS du port COM, ou GPIO3 du CM108B |
| Isolation | 2 transformateurs audio et 1 relais optique (pas une isolation secteur) |
| Réglages | Niveaux TX et RX, cavaliers 1200 / 9600 |
| Voyants | PWR bleu, TX rouge, RX vert |
| Circuit imprimé | 70 × 40 mm, 4 couches, 78 composants sur une face |
| Logiciels prévus | MMSSTV, SvxLink, Direwolf |

La position 9600 sert à passer l'audio par le port 9600 de la radio. Elle ne permet pas le packet 9600 bauds.

## Contenu

| Dossier | Contenu |
|---|---|
| [1_Documentation](1_Documentation) | Guide d'utilisation (avec plans CB et Yaesu FT-710), documentation technique, schéma |
| [2_Projet_KiCad](2_Projet_KiCad) | Projet à ouvrir avec KiCad 7 ou plus récent |
| [3_Fabrication](3_Fabrication) | Gerber, liste des composants, placement, modèle 3D |
| [4_Images_et_logo](4_Images_et_logo) | Vues de la carte et logo |
| [5_Boitier](5_Boitier) | 3 boîtiers à imprimer en 3D (3MF, STL, STEP) et leur notice |

## Boîtiers

![Les trois boîtiers](5_Boitier/RNFA-SSTV_boitiers_3_modeles.png)

## Licence

© 2026 Romuald (FRS077), RNFA.

- **Usage non commercial : gratuit**, sous licence [CC BY-NC-SA 4.0](LICENSE). Citer « RNFA-SSTV, Romuald (FRS077), rnfa.fr », indiquer les modifications et garder la même licence.
- **Usage commercial : accord écrit obligatoire.** Voir [LICENCE-COMMERCIALE.md](LICENCE-COMMERCIALE.md).
- Quelques fichiers viennent d'autres auteurs et gardent leur propre licence. Voir [CREDITS.md](CREDITS.md).

Projet fourni sans garantie. Émettre demande de respecter la réglementation de son pays.

## Contact

Romuald, FRS077 · RNFA · [rnfa.fr](https://rnfa.fr) · [contact.amc62@orange.fr](mailto:contact.amc62@orange.fr)

---

**English:** isolated USB interface for SSTV and audio digital modes (CM108B sound card, CH340C COM port, mini-DIN 6 radio connector). Untested prototype. Free for non-commercial use under CC BY-NC-SA 4.0; commercial use requires written permission: contact.amc62@orange.fr.
