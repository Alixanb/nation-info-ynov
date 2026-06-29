# Prompt de réflexion — Réemploi RSE du FACOM SCANDIAG (DX.TSCAN-1 « Laser Examiner »)

> À coller tel quel dans une autre IA. Il contient tout le contexte nécessaire pour qu'elle réfléchisse sans accès aux fichiers.

---

## Ton rôle

Tu es un ingénieur en rétro-ingénierie matérielle et un stratège produit. Ta mission : trouver un **réemploi pertinent** d'un instrument industriel obsolète, **uniquement par logiciel** (l'objet n'est PAS démonté, on parle seulement à ses interfaces). Tu dois raisonner durement et rejeter les idées faibles.

## Le contexte du concours

Concours national Ynov × FACOM (groupe Stanley Black & Decker). Le produit **FACOM SCANDIAG®** (référence **DX.TSCANPB**, alias DX.TSCAN-1, nom commercial « Laser Examiner ») n'est plus commercialisé mais un **stock important** dort en entrepôt. Pour des raisons RSE, FACOM refuse de le mettre au rebut et demande une **seconde vie** à ces appareils. Évaluation sur : richesse de l'idéation, faisabilité, niveau d'aboutissement d'un POC, qualité professionnelle du livrable. Les meilleurs concepts peuvent être **industrialisés**.

Contrainte forte ajoutée par l'utilisateur : **on ne démonte pas l'objet, on modifie seulement le logiciel** (côté hôte / protocole). Durée d'un hackathon (~7h).

## Ce que l'on sait de l'objet (faits, pas suppositions)

L'appareil est un instrument de **métrologie optique**. D'après la doc et le média compagnon, il embarque :
- un **MCU** (microcontrôleur),
- une **caméra**,
- une **diode laser**,
- une **batterie**,
- des interfaces de communication.

Le média compagnon (clé USB / image disque livrée avec) a été inspecté. Il ne contient PAS de firmware ouvert, mais : des pages HTML d'accueil, l'installeur Windows d'origine (`Facom_ScanDiag_setup.exe`), les manuels PDF, les déclarations de conformité, et surtout **les drivers**, qui révèlent les interfaces réelles :

- **`ftdibus.sys` / `ftd2xx.dll` (FTDI)** → l'appareil se présente comme un **port série COM virtuel** en USB. C'est très probablement le canal de **commande/contrôle** du MCU (piloter le laser, déclencher, lire l'état).
- **`cyusb.sys` (Cypress USB)** → Cypress est un pont USB typiquement utilisé pour **streamer un flux image/caméra** à haut débit. Hypothèse forte : **la caméra remonte ses images au PC par ce canal**.
- **Stack Bluetooth Widcomm (`BTW_5.5.0.8200`)** → l'appareil expose aussi un **lien série sans fil (Bluetooth SPP)**.
- Le logiciel d'origine ne tourne que sous **Windows XP / Vista / 7** → il est mort sur les OS modernes. C'est un point RSE clé : l'objet est neuf mais **inutilisable par obsolescence logicielle**.
- Des utilitaires « AP Monitor », « RS Monitor » (moniteurs série) et un « Firmware Updater » existent (présents mais masqués dans l'interface) → confirme une voie d'accès série + une possibilité de reflash.

## L'insight central à challenger ou exploiter

La vraie valeur de cet objet n'est PAS « un laser » ni « une caméra » pris séparément (remplaçables pour quelques euros). C'est **l'ensemble laser + caméra + optique mécaniquement alignés à une géométrie connue et calibrés en usine** = un **capteur de triangulation optique / profilométrie laser** (mesure 3D de forme sans contact, au sous-millimètre). Cet alignement calibré est la seule partie **non commoditisée**, chère à concevoir et impossible à improviser proprement avec de la récup.

Si la caméra est bien accessible côté hôte (canal Cypress) et le laser pilotable (canal FTDI), alors **en logiciel pur**, sans ouvrir le boîtier, on peut : récupérer les images brutes + synchroniser le laser + **refaire côté PC le calcul de triangulation** que le firmware faisait en boîte noire → reconstruire des profils de surface. On redonne un cerveau moderne à l'instrument.

## Les pièges à éviter (raisonnements déjà jugés mauvais)

Ont été proposés puis **rejetés** car ils ne résolvent aucun vrai problème et rabaissent l'objet au niveau d'un gadget à 5 € :
- « data-logger / banc de mesure de distance générique »,
- « télémètre Bluetooth lu sur smartphone »,
- « capteur IoT MQTT générique »,
- « contrôleur d'entrée / pédale macro ».

Critère de rejet : si la fonction finale est reproductible avec un ESP32 + capteur de supermarché, le réemploi **détruit de la valeur**. À bannir.

## Les 3 critères d'un bon réemploi (obligatoires)

1. Il exploite ce que l'objet a de **rare et coûteux à reproduire** (ici : l'optique calibrée de triangulation).
2. Il adresse un **problème réel et chiffrable** (sécurité, conformité, argent, temps).
3. Il n'est **pas remplaçable** par un produit du commerce à bas prix.

## Ce qui reste à vérifier avant de s'engager (honnêteté)

L'idée du scanner 3D logiciel tient **si** la caméra est réellement exposée côté hôte. À confirmer sans démonter :
1. Lire `cyusb.inf` (VID/PID, classe) → confirmer un flux caméra/imageur.
2. Lire le manuel officiel → comprendre ce que l'instrument mesure et la géométrie laser/caméra.
3. Capturer le trafic USB réel → voir si des frames image sortent du canal Cypress.

Si la caméra n'est PAS accessible (tout calculé dans le MCU, seul un résultat numérique sort en série), l'idée du scanner 3D tombe → il faut un plan B qui réutilise le **résultat de mesure** dans un usage métier précis.

---

## Ta tâche

1. **Critique** l'insight central ci-dessus : est-il solide ? Quels angles morts ?
2. Propose **3 à 5 concepts de réemploi** qui respectent STRICTEMENT les 3 critères, chacun adressant un **problème réel et nommé** (qui en souffre, pourquoi ça coûte, pourquoi le commerce ne le résout pas mieux/moins cher).
3. Pour chaque concept, donne : titre, problème adressé (métier ou RSE), fonctions matérielles réutilisées + ajouts logiciels nécessaires, **valeur perçue (1-10)**, **difficulté technique (1-10)**, **% de réemploi du matériel (0-100)**.
4. Recommande **un** concept à pousser en POC pour un hackathon de 7h, et décris un POC minimal démontrable.
5. Liste les hypothèses techniques que ton concept suppose et **comment les vérifier en logiciel sans démonter**.

Raisonne longuement et sois exigeant : refuse explicitement toute idée qui rabaisse l'instrument au rang de gadget générique.
