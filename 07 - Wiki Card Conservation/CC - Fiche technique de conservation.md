---
aliases: ["Conservation Tech Sheet", "tech sheet", "fiche d'intervention", "codes défauts"]
tags: ["wiki-cardconservation", "documentation", "clients"]
source: "https://cardconservation.com/wiki/Conservation_Tech_Sheet"
acces: gratuit (licence CC BY-SA 4.0)
consulte: 2026-11-27
---
# CC — Fiche technique de conservation (Tech Sheet)

**Ce que c'est :** une fiche de **6 panneaux pliée au format d'une carte**, rangée **dans le toploader avec la carte**. Elle documente l'état à la réception, chaque procédé appliqué, le niveau de déclaration et une estimation de note.
- Pour le restaurateur : une trace de réception structurée.
- Pour le client : la preuve de ce qui a été fait ou non.
- Pour les futurs propriétaires : un historique traçable.

**Principe :** **cartographier la carte avant tout traitement**. C'est la seule preuve de l'état d'origine.

Formats : HTML (recommandé, un seul fichier modifiable), PDF de 5 pages, source HTML à forker. Licence **CC BY-SA 4.0** (usage commercial permis ; une version modifiée doit garder la même licence et créditer cardconservation.com).

## Impression
1. Échelle **100 %** (pas « ajuster à la page »), marges nulles ou minimales. À 97 %, la bande ne rentre pas dans un toploader.
2. Pages 1-2 en recto-verso, retournement sur le bord long.
3. Vérifier que la règle de la page 1 mesure **62 mm**.
4. Couper les traits pleins, plier les pointillés en **accordéon (Z)**.
5. Papier **24 lb (~90 g)** pour le toploader ; 32 lb ou plus pour classeur, boîte ou envoi.

Chaque panneau mesure **62 × 88 mm**. Calage recto-verso réglable via `--duplex-y` dans le HTML.

## Marquer les défauts
**Défauts en ligne** (tracer le chemin, noter longueur et direction) :
| Trait | Défaut |
|---|---|
| plein | **pli** (fibres cassées, permanent) |
| tirets | **courbure** (pas de fibre cassée, c'est ce qu'une presse froide corrige) |
| pointillés | rayure (surface seulement) |
| ondulé | ride (exposition passée à l'humidité) |
| double | ligne d'impression (défaut d'usine) |

La différence **plein / tirets** est la clé : elle sépare ce qui se presse de ce qui ne se presse pas.

**Défauts ponctuels** (entourer et noter la lettre) :
I creux · D choc (ding) · N entaille/éclat · W blanchiment · S tache · G perte de brillance · F foil/silvering · L délamination/levée · A adhésif · M marque/encre · P perte de papier · R défaut d'impression.

**Modificateurs :**
- **1 / 2 / 3** = gravité légère / moyenne / forte, obligatoire sur chaque marque et chaque procédé.
- **\*** = visible au verso.
- **Hachures** = zone plutôt que point.
- **▲** = procédé toujours de niveau III.

**Grille :** colonnes A-C × lignes 1-3. Par exemple « G2 en B2 » = perte de brillance moyenne au centre. Pratique pour les notes, les annonces eBay et les messages clients.

## Cases « travail effectué »
- **Peuvent être niveau I (1/2/3) :** presse froide, humidor, nettoyage à sec, nettoyage à l'eau.
- **Niveau II minimum (2/3) :** presse chauffante, pile d'humidité, vapeur, outil, solvant, polish brillant, réduction de rayures.
- **▲ toujours III :** délamination, rosin press, re-backing, comblement de rayures, vernis UV, reconstruction de coin, recoloration, recoupe.

Voir [[CC - Glossaire et niveaux (tiers)]].

**Conseil (épisode 73) :** l'animateur remplit une fiche sur chaque travail de plus de ~2 000 $, pour se constituer des données foil par foil.
