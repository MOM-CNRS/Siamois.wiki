# GeoPackage pré-paramétré SIAMOIS

**Version : 0.1** · **Fichier : `geopackage_siamois_v0_1.gpkg`** · **Modèle de référence : [sms_spa_schema_data_v0_7.md](sms_spa_schema_data_v0_7.md)**

**Auteur : Quentin Verriez**

## Sommaire

1. [Objet du fichier](#1-objet-du-fichier)
2. [Relation avec le modèle](#2-relation-avec-le-modèle)
3. [Ouvrir et utiliser le fichier](#3-ouvrir-et-utiliser-le-fichier)
4. [Inventaire du contenu](#4-inventaire-du-contenu)
5. [Données du projet exemple](#5-données-du-projet-exemple)
6. [Référentiels](#6-référentiels)
7. [Formulaires et symbologie](#7-formulaires-et-symbologie)
8. [Contrôles](#8-contrôles)
9. [Exemples de fonctionnement](#9-exemples-de-fonctionnement)
10. [Limites et points à suivre](#10-limites-et-points-à-suivre)
11. [Annexes](#11-annexes)

---

## 1. Objet du fichier

Ce GeoPackage est l'**implémentation de référence** du modèle de données spatiales SIAMOIS ([sms_spa_schema_data_v0_7.md](sms_spa_schema_data_v0_7.md)), préparée pour un usage avec SIAMOIS. C'est un **conteneur autonome** : un seul fichier, qui peut être copié et ouvert sur une autre machine sans aucun autre fichier. Il contient :

- toutes les tables du modèle, avec leurs clés, contraintes et valeurs par défaut ;
- un **projet exemple** fictif, qui remplit chaque table et illustre chaque relation ;
- les deux **référentiels** (`concept` et `personne`), remplis pour le projet exemple ;
- des **vues de contrôle**, qui appliquent les règles de contrôle du modèle ;
- un **projet QGIS** intégré, avec la symbologie et des formulaires de saisie pré-paramétrés ;
- les **styles par défaut** de chaque couche (symbologie et formulaire), utilisables sans le projet.

Il sert à éprouver le modèle avant sa connexion avec SIAMOIS, et de point de départ pour le GeoPackage préformaté et le futur plugin QGIS.

---

## 2. Relation avec le modèle

Le modèle décrit les tables, les champs, les relations et les règles, indépendamment de tout logiciel. Ce GeoPackage en est une implémentation : il **reprend le modèle à l'identique** et **ajoute** ce qui relève de l'outil (cf. modèle, § 1, « Le modèle et ses implémentations »).

**Repris à l'identique** : les 13 tables et les 7 tables de liaison, leurs champs, leur ordre, leurs types et leur caractère obligatoire, la valeur par défaut de `table_siamois`, la clé `idlien` des tables de liaison et les référentiels. Une vérification automatique de la structure du fichier par rapport au modèle v0_7 ne relève aucune différence.

**Ajouté par l'implémentation** :

| Élément | Rôle |
|---|---|
| Clés étrangères déclarées en SQL | Inscrire les relations du modèle dans la base |
| Contraintes d'unicité | Appliquer la règle 7 et l'unicité des couples des tables de liaison |
| Vues de contrôle `v_…` | Appliquer les règles 1 à 6 |
| Formulaires QGIS | Listes de choix, avertissements, valeurs par défaut |
| Projet QGIS et styles | Symbologie et ouverture en un clic |
| Index spatiaux | Accélérer l'affichage (mécanisme standard du GeoPackage) |

**Adaptations propres au GeoPackage** :

| Modèle | GeoPackage | Raison |
|---|---|---|
| Géométrie « polygone » ou « ligne » | Type déclaré `MULTIPOLYGON` ou `MULTILINESTRING` | Les géométries du projet exemple sont des multi-géométries ; une géométrie simple reste valide dans ce type |
| Liens entre entités | Suppression en cascade (`ON DELETE CASCADE`) | Supprimer une entité supprime ses liens, sans laisser de lien orphelin |
| Types `integer`, `text`, `date` | Types SQLite `INTEGER`, `TEXT`, `DATE` | Correspondance directe |

---

## 3. Ouvrir et utiliser le fichier

### Avec QGIS (version 3.34 ou plus récente)

1. Menu **Projet › Ouvrir depuis › GeoPackage**, puis choisir `geopackage_siamois_v0_1.gpkg`.
2. Sélectionner le projet **`geopackage_siamois_v0_1`**.

Les couches pointent vers le fichier lui-même, par un chemin relatif : le projet fonctionne quel que soit l'emplacement du fichier.

Sans ouvrir le projet, chaque couche ajoutée depuis le GeoPackage reçoit son **style par défaut**, enregistré dans la table `layer_styles` (symbologie et formulaire). Les listes de choix renvoient toutefois aux couches `concept` et `personne` : hors du projet, il faut les ajouter aussi, et QGIS peut ne pas les retrouver automatiquement. Le projet intégré est donc la manière recommandée d'ouvrir le fichier.

### Sans QGIS

Le fichier est une base SQLite standard. Il peut être lu par tout logiciel compatible GeoPackage ou SQLite (DB Browser for SQLite, GDAL, Python…). Les vues de contrôle sont des requêtes ordinaires : `SELECT * FROM v_controle_regles;`

Les formulaires, menus et avertissements n'existent que dans QGIS. Un autre logiciel ne voit que les contraintes inscrites dans la base et les vues de contrôle (cf. [§8](#8-contrôles)).

---

## 4. Inventaire du contenu

### Tables du modèle

| Table | Rôle | Géométrie | Lignes |
|---|---|---|---|
| `projet` | Projets et leur emprise | multipolygone | 3 |
| `metadonnees` | Fiches de métadonnées (une par projet) | aucune | 3 |
| `concept` | Référentiel du vocabulaire | aucune | 166 |
| `personne` | Référentiel des personnes et organismes | aucune | 7 |
| `raster` | Emprises des rasters | multipolygone | 3 |
| `ut_poly` | Unités techniques surfaciques | multipolygone | 2 |
| `ut_ligne` | Unités techniques linéaires | multiligne | 6 |
| `ut_point` | Unités techniques ponctuelles | point | 20 |
| `uo_poly` | Unités d'observation surfaciques (US, Faits) | multipolygone | 24 |
| `uo_point` | Unités d'observation ponctuelles (isolats, prélèvements) | point | 4 |
| `ur_poly` | Unités restituées | multipolygone | 2 |
| `ud_ligne` | Unités de détail linéaires | multiligne | 48 |
| `ud_poly` | Unités de détail surfaciques | multipolygone | 4 |

### Tables de liaison

| Table | Relie | Lignes |
|---|---|---|
| `lien_doc_uopoly` | Raster ↔ UO poly | 25 |
| `lien_doc_uopt` | Raster ↔ UO point | 4 |
| `lien_uopoly_urpoly` | UO poly ↔ UR poly | 3 |
| `lien_uopoly_udpoly` | UO poly ↔ UD poly | 3 |
| `lien_urpoly_udpoly` | UR poly ↔ UD poly | 1 |
| `lien_uopoly_udlgn` | UO poly ↔ UD ligne | 48 |
| `lien_urpoly_udlgn` | UR poly ↔ UD ligne | 0 |

### Vues de contrôle

| Vue | Rôle | Lignes actuelles |
|---|---|---|
| `v_controle_regles` | Contrôle des règles 1 à 5 et de la relation 1-1 projet / métadonnées | 2 |
| `v_controle_referentiels` | Contrôle de la règle 6 (référentiels) | 2 |
| `v_uri_manquantes` | Valeurs des référentiels sans URI | 30 |

### Tables techniques

Ces tables sont créées et gérées par le format GeoPackage ou par QGIS. Elles ne doivent pas être modifiées à la main.

| Table | Rôle |
|---|---|
| `gpkg_contents`, `gpkg_geometry_columns`, `gpkg_spatial_ref_sys`, `gpkg_extensions` | Tables système du GeoPackage : inventaire des tables, colonnes de géométrie, systèmes de coordonnées (EPSG:2154), extensions utilisées |
| `gpkg_tile_matrix`, `gpkg_tile_matrix_set` | Tables système pour les tuiles raster (vides) |
| `gpkg_ogr_contents` | Table de GDAL qui mémorise le nombre d'entités par table |
| `rtree_…` (40 tables) et 72 déclencheurs | Index spatiaux des 10 tables géographiques |
| `layer_styles` | Styles par défaut des 20 couches (symbologie et formulaire), créée par QGIS |
| `qgis_projects` | Projet QGIS `geopackage_siamois_v0_1`, créée par QGIS |

---

## 5. Données du projet exemple

### Origine

Les données reprennent toutes les formes vectorielles du GeoPackage d'exemple construit lors des premières versions du schéma (`siamois_schema_exemple.gpkg`), converties au modèle v0_7, puis complétées pour illustrer chaque fonctionnement. Elles sont **fictives**. Les coordonnées sont **schématiques** : les formes tiennent dans un carré d'environ deux unités autour de l'origine du Lambert-93 (EPSG:2154) et ne correspondent à aucun lieu réel.

### Projets

Le projet `blis` regroupe les deux campagnes ; il illustre le principe hiérarchique du modèle (un projet peut appartenir à un autre).

| idprojet | Numéro | Projet parent | Type | N° d'opération | Responsable |
|---|---|---|---|---|---|
| 1 | 2026blis | blis | fouille programmée | oa2026051 | Quentin Verriez |
| 2 | 2024blis | blis | fouille programmée | OA2024081 | Quentin Verriez |
| 3 | blis | — | fouille programmée | — | Quentin Verriez |

### Entités par projet

| Table | blis (parent) | 2026blis | 2024blis | Total |
|---|---|---|---|---|
| `raster` | 0 | 1 | 2 | 3 |
| `ut_poly` | 0 | 1 | 1 | 2 |
| `ut_ligne` | 0 | 4 | 2 | 6 |
| `ut_point` | 0 | 12 | 8 | 20 |
| `uo_poly` | 0 | 12 | 12 | 24 |
| `uo_point` | 0 | 3 | 1 | 4 |
| `ur_poly` | 2 | 0 | 0 | 2 |
| `ud_poly` | 1 | 3 | 0 | 4 |
| `ud_ligne` | 0 | 48 | 0 | 48 |

### Unités d'observation surfaciques

Les US sont des actions : apport de matière (comblement) ou enlèvement de matière (creusement). Les Faits regroupent des US en une entité archéologique cohérente. Le modèle n'enregistre pas la relation entre un Fait et ses US, gérée par SIAMOIS (cf. modèle, § 1, « Périmètre du modèle ») : elle est seulement rappelée dans le commentaire.

| Numéro | Type | Interprétation | Projet | Commentaire |
|---|---|---|---|---|
| 24B_us101 | US | comblement | 2024blis | Ceci est un commentaire |
| 24B_us102 | US | creusement | 2024blis | Ceci est un commentaire |
| 24B_us103 | US | comblement | 2024blis | Ceci est un commentaire |
| 24B_us104 | US | creusement | 2024blis | Ceci est un commentaire |
| 24B_us105 | US | comblement | 2024blis | Ceci est un commentaire |
| 24B_us106 | US | creusement | 2024blis | Ceci est un commentaire |
| 24B_us107 | US | comblement | 2024blis | Ceci est un commentaire |
| 24B_us108 | US | creusement | 2024blis | Ceci est un commentaire |
| 26B_us201 | US | comblement | 2026blis | Ceci est un commentaire |
| 26B_us202 | US | creusement | 2026blis | Ceci est un commentaire |
| 26B_us203 | US | comblement | 2026blis | Ceci est un commentaire |
| 26B_us204 | US | creusement | 2026blis | Ceci est un commentaire |
| 26B_us205 | US | comblement | 2026blis | Ceci est un commentaire |
| 26B_us206 | US | creusement | 2026blis | Ceci est un commentaire |
| 26B_us207 | US | comblement | 2026blis | Ceci est un commentaire |
| 26B_us208 | US | creusement | 2026blis | Ceci est un commentaire |
| 24B_F01 | Fait | trou de poteau | 2024blis | Regroupe les US 24B_us101 et 24B_us102 |
| 24B_F02 | Fait | trou de poteau | 2024blis | Regroupe les US 24B_us103 et 24B_us104 |
| 24B_F03 | Fait | fossé | 2024blis | Regroupe les US 24B_us105 et 24B_us106 |
| 24B_F04 | Fait | fossé | 2024blis | Regroupe les US 24B_us107 et 24B_us108 |
| 26B_F01 | Fait | trou de poteau | 2026blis | Regroupe les US 26B_us201 et 26B_us202 |
| 26B_F02 | Fait | trou de poteau | 2026blis | Regroupe les US 26B_us203 et 26B_us204 |
| 26B_F03 | Fait | trou de poteau | 2026blis | Regroupe les US 26B_us205 et 26B_us206 |
| 26B_F04 | Fait | fossé | 2026blis | Regroupe les US 26B_us207 et 26B_us208. Exemple : auteurs multiples, séparés par une virgule |

### Unités d'observation ponctuelles

| Numéro | Type | Interprétation | Projet | Auteur(s) | Commentaire |
|---|---|---|---|---|---|
| 26B_iso103_1 | isolat | objet en bronze | 2024blis | Quentin Verriez | Saisie d'origine : « Frag. bronze »; numéro à préfixe 26B mais situé dans l'US 24B_us103 : rattaché au projet 2024blis |
| 26B_iso207_1 | isolat | objet en fer | 2026blis | Quentin Verriez | Saisie d'origine : « clou fer »; 8 cm de long |
| 26B_iso207_2 | isolat | fibule | 2026blis | Quentin Verriez | Saisie d'origine : « frag. fibule »; type de la fibule : xxx |
| 26B_iso207_3 | isolat | monaie | 2026blis | Quentin Verriez, P. Marie | EXEMPLE DE CONTRÔLE : « monaie » (faute de frappe) et « P. Marie » (forme absente de personne) sont signalés par la règle 6 |

### Unités restituées

Les deux restitutions sont rattachées au projet parent `blis`, qui synthétise les deux campagnes : `restit1` restitue le fossé à partir d'US des deux campagnes.

| Numéro | Type | Interprétation | Projet | UO liées |
|---|---|---|---|---|
| restit1 | fait restitué | fossé | blis | 26B_us208, 24B_us108 |
| restit2 | fait restitué | trou de poteau | blis | 24B_us107 |

### Emprises de rasters

| Numéro | Type | Projet | UO poly liées | UO point liées | Auteur |
|---|---|---|---|---|---|
| 2024blis_ort2 | orthophotographie | 2024blis | 12 | 1 | Paul Marie |
| 2024blis_plan1 | plan ancien | 2024blis | 0 | 0 | Quentin Verriez |
| 2026blis_ort1 | orthophotographie | 2026blis | 13 | 3 | Quentin Verriez |

### Unités techniques et unités de détail

| Table | Type | Nombre |
|---|---|---|
| ut_poly | rampe | 1 |
| ut_poly | sondage | 1 |
| ut_ligne | coupe archéologique | 6 |
| ut_point | cible | 8 |
| ut_point | point de coupe | 12 |
| ud_poly | détail objet | 1 |
| ud_poly | pierre à pierre | 3 |
| ud_ligne | pierre à pierre | 48 |

Les 51 détails « pierre à pierre » issus du projet d'origine sont liés à l'US `26B_us201`, qui les contient. Le détail `restit2_d1` est lié à la restitution `restit2`.

### Métadonnées

| Projet | Titre | Producteur(s) | Sujets | Diffuseur | Couverture | Licence |
|---|---|---|---|---|---|---|
| blis | Données spatiales du projet blis (exemple fictif) | Quentin Verriez, Laboratoire Chrono-environnement | fouilles, habitat | Laboratoire Chrono-environnement | La Tène finale | CC BY 4.0 |
| 2026blis | Données spatiales de l'opération 2026blis (exemple fictif) | Quentin Verriez | fouilles | Laboratoire Chrono-environnement | La Tène finale | CC BY 4.0 |
| 2024blis | Données spatiales de l'opération 2024blis (exemple fictif) | Quentin Verriez | fouilles | Laboratoire Chrono-environnement | La Tène finale | CC BY 4.0 |

Toutes les fiches indiquent : type `Dataset`, format `application/geopackage+sqlite3`, langue `français`, EPSG `2154`, altimétrie `NGF-IGN69`, grille `RAF20`.

### Liens

| Table de liaison | Liens |
|---|---|
| `lien_doc_uopoly` | 25 |
| `lien_doc_uopt` | 4 |
| `lien_uopoly_urpoly` | 3 |
| `lien_uopoly_udpoly` | 3 |
| `lien_urpoly_udpoly` | 1 |
| `lien_uopoly_udlgn` | 48 |
| `lien_urpoly_udlgn` | 0 |

### Conversion depuis le GeoPackage d'origine

| Origine | Conversion |
|---|---|
| `operation` | `projet` ; ajout du projet parent `blis` |
| `metadata` (1 fiche) | `metadonnees` : une fiche par projet (relation 1-1), avec les URI d'origine (ORCID, ARK PACTOLS, ROR) déplacées dans les référentiels |
| `ut_ouverture`, `ut_axe`, `ut_point` | `ut_poly`, `ut_ligne`, `ut_point` ; « rampe acces » → « rampe », « coupe archeo » → « coupe archéologique », « pt coupe » → « point de coupe », « cible photogram » → « cible » ; quatre points de même numéro `24B_ort1_1` renumérotés `_1` à `_4` |
| `ue_poly` (US positives et négatives) | `uo_poly`, type « US », interprétation « comblement » ou « creusement » ; 8 Faits ajoutés, formés des paires d'US de même emprise |
| `ue_point` | `uo_point` ; « clou fer » → « objet en fer », « frag. fibule » → « fibule », « Frag. bronze » → « objet en bronze » (libellé d'origine conservé dans le commentaire) ; `26B_iso103_1`, situé dans l'US `24B_us103`, rattaché au projet `2024blis` |
| `ue_poly_restit` | `ur_poly`, type « fait restitué » ; le champ `lienuepoly` devient des lignes de `lien_uopoly_urpoly` ; `restit2` liée à `24B_us107` |
| `ue_poly_detail`, `ue_ligne_detail` | `ud_poly`, `ud_ligne`, type « pierre à pierre » |
| `raster` | `raster`, type « orthophotographie » ; liens reconstitués d'après l'emprise, au sein d'un même projet |
| Méthodes d'acquisition | « vecto. minute » → « vectorisation de minute », « vecto. photogrammétrie » → « vectorisation photogrammétrique », « Resitit. d'après plan » → « vectorisation (restitution) » |
| Dates | Format `AAAA/MM/JJ` → `AAAA-MM-JJ` |

---

## 6. Référentiels

### Concept

La table `concept` contient 166 termes, dont 25 sans URI. Les URI du thésaurus de SIAMOIS sont **fictives** (domaine `thesaurus.example.org`) ; celles des vocabulaires normalisés sont réelles (DCMI, IANA, Lexvo, SPDX, Creative Commons, EPSG, ARK PACTOLS). La liste complète figure en [annexe B](#annexe-b--contenu-du-référentiel-concept).

| Table | Colonne | Termes | Avec URI |
|---|---|---|---|
| metadonnees | alti | 2 | 2 |
| metadonnees | dc_coverage | 4 | 0 |
| metadonnees | dc_format | 3 | 2 |
| metadonnees | dc_lang | 2 | 2 |
| metadonnees | dc_right | 3 | 3 |
| metadonnees | dc_subject | 7 | 1 |
| metadonnees | dc_type | 2 | 2 |
| metadonnees | geoid | 3 | 0 |
| metadonnees | table_siamois | 1 | 0 |
| personne | typpersonne | 2 | 2 |
| projet | table_siamois | 1 | 0 |
| projet | typprojet | 14 | 14 |
| raster | table_siamois | 1 | 0 |
| raster | typdoc | 5 | 5 |
| ud_ligne | table_siamois | 1 | 0 |
| ud_ligne | typudlgn | 3 | 3 |
| ud_poly | table_siamois | 1 | 0 |
| ud_poly | typudpoly | 2 | 2 |
| uo_point | interpret | 10 | 10 |
| uo_point | metacquis | 6 | 6 |
| uo_point | table_siamois | 1 | 0 |
| uo_point | typuopt | 2 | 2 |
| uo_poly | interpret | 21 | 21 |
| uo_poly | metacquis | 6 | 6 |
| uo_poly | table_siamois | 1 | 0 |
| uo_poly | typuopoly | 2 | 2 |
| ur_poly | interpret | 9 | 9 |
| ur_poly | metacquis | 7 | 7 |
| ur_poly | table_siamois | 1 | 0 |
| ur_poly | typurpoly | 4 | 4 |
| ut_ligne | metacquis | 6 | 6 |
| ut_ligne | table_siamois | 1 | 0 |
| ut_ligne | typutlgn | 2 | 2 |
| ut_point | metacquis | 6 | 6 |
| ut_point | table_siamois | 1 | 0 |
| ut_point | typutpt | 5 | 5 |
| ut_poly | metacquis | 6 | 6 |
| ut_poly | table_siamois | 1 | 0 |
| ut_poly | typutpoly | 11 | 11 |

Le vocabulaire des UO poly est volontairement réduit à deux types, **US** et **Fait**, chacun avec sa propre liste d'interprétations (colonne `type_entite`). Le modèle cite d'autres types (UE, UF, Englobante), non utilisés dans ce projet exemple.

### Personne

| Nom | Type | URI |
|---|---|---|
| Quentin Verriez | personne | https://orcid.org/0000-0002-6823-4183 |
| Paul Marie | personne | — |
| Marie Dupont | personne | — |
| Jean Martin | personne | — |
| Laboratoire Chrono-environnement | organisme | https://ror.org/028cef883 |
| Direction de l'Archéologie de Chartres Métropole | organisme | — |
| Inrap | organisme | — |

---

## 7. Formulaires et symbologie

### Symbologie

La symbologie est celle définie pour le projet exemple : un symbole simple par couche, dans l'ordre des couches du projet. Elle est enregistrée dans le projet intégré et dans les styles par défaut de chaque couche.

### Formulaires

Les formulaires sont pré-paramétrés dans le projet et dans les styles par défaut :

| Champs | Saisie | Contrôle dans le formulaire |
|---|---|---|
| Champs de vocabulaire à une valeur (`typ…`, `interpret`, `metacquis`, `table_siamois`, `dc_type`, `dc_format`, `dc_lang`, `dc_right`, `alti`, `geoid`, `typpersonne`) | Liste de choix tirée de `concept`, filtrée sur la table, la colonne et, pour `interpret`, le type de l'entité | Avertissement si la valeur est absente de `concept` |
| Champs de vocabulaire à plusieurs valeurs (`dc_subject`, `dc_coverage`) | Texte libre, valeurs séparées par des virgules | Avertissement si au moins une valeur est absente de `concept` |
| Champs de personnes (`autsaisie`, `ro`, `dc_creator`, `dc_publish`) | Texte libre, noms séparés par des virgules | Avertissement si au moins un nom est absent de `personne` |
| `idprojet`, `idprojet_parent` | Liste de choix affichant le numéro du projet | — |
| Clés des tables de liaison | Liste de choix affichant le numéro de l'entité | — |
| `datesaisie` | Calendrier, date du jour par défaut | — |
| `table_siamois` | Valeur par défaut de la table (définie dans la base) | — |
| Champs obligatoires | — | Enregistrement bloqué tant qu'ils sont vides |

Les avertissements sont des contraintes « souples » : le champ est signalé, mais l'enregistrement reste possible (saisie libre).

Exemple de filtre de la liste `interpret` dans `uo_poly` :

```
"nom_table" = 'uo_poly' AND "nom_colonne" = 'interpret'
AND ("type_entite" IS NULL OR "type_entite" = current_value('typuopoly'))
```

Exemple de contrôle d'un champ de personnes (chaque nom est cherché dans `personne`) :

```
"autsaisie" IS NULL OR array_all(
  aggregate(layer:='personne', aggregate:='array_agg', expression:="nom"),
  array_filter(array_foreach(string_to_array("autsaisie", ','), trim(@element)), @element <> ''))
```

---

## 8. Contrôles

Les règles de contrôle du modèle (§ 11 du modèle) sont appliquées à trois niveaux.

### Dans la base

| Mécanisme | Effet |
|---|---|
| Clés primaires entières | Une clé par table, y compris `idlien`, `idconcept`, `idpersonne` |
| Clés étrangères | `idprojet`, `idprojet_parent` et les clés des tables de liaison renvoient à des enregistrements existants. **Vérifiées seulement si le logiciel active ce contrôle** : QGIS l'active et refuse un projet inexistant ; GDAL et la plupart des outils SQLite ne l'activent pas par défaut (en SQL : `PRAGMA foreign_keys = ON;`) |
| `NOT NULL` | Champs obligatoires du modèle |
| `UNIQUE` | `metadonnees.idprojet` (une fiche par projet), `personne.nom`, couple de clés de chaque table de liaison |
| Index `concept_unicite` | Règle 7 : pas deux lignes de `concept` avec les mêmes `nom_table`, `type_entite`, `nom_colonne` et `label` |
| `DEFAULT` | Valeur par défaut de `table_siamois` |

### Dans les formulaires QGIS

Avertissements sur les valeurs absentes des référentiels (règle 6) et blocage des champs obligatoires vides (cf. [§7](#7-formulaires-et-symbologie)).

### Dans les vues de contrôle (lecture, à tout moment)

| Règle du modèle | Vue | Principe |
|---|---|---|
| 1. Cohérence du projet | `v_controle_regles` | Signale deux entités liées dont les projets diffèrent et ne sont pas parents l'un de l'autre |
| 2. Emprises de rasters | `v_controle_regles` | Signale une emprise liée à aucune UO |
| 3. UR | `v_controle_regles` | Signale une UR liée à aucune UO poly |
| 4. UD | `v_controle_regles` | Signale une UD liée à aucune UO poly ni UR poly |
| 5. Arborescence des projets | `v_controle_regles` | Signale un projet qui serait son propre ancêtre (requête récursive) |
| Relation 1-1 projet / métadonnées | `v_controle_regles` | Signale un projet sans fiche de métadonnées |
| 6. Référentiels | `v_controle_referentiels` | Découpe chaque champ aux virgules et cherche chaque valeur dans `concept` (même table, colonne et type) ou dans `personne` (même nom) |
| 7. Unicité des référentiels | — | Assurée par la base (index et contrainte d'unicité) |
| URI à compléter | `v_uri_manquantes` | Liste les valeurs des référentiels sans URI (30 actuellement) |

Les vues ne bloquent rien : elles signalent. Elles sont recalculées à chaque lecture. La règle 5 ne peut pas être imposée par un déclencheur, SQLite n'acceptant pas les requêtes récursives dans un déclencheur.

### Résultats actuels

`v_controle_regles` :

| Règle | Table | Enregistrement | Message |
|---|---|---|---|
| 1 | lien_doc_uopoly | 2026blis_ort1 ↔ 24B_us101 | Entités liées rattachées à des projets différents, sans lien de parenté (2026blis / 2024blis) |
| 2 | raster | 2024blis_plan1 | Emprise de raster liée à aucune UO |

`v_controle_referentiels` :

| Table | Enregistrement | Colonne | Valeur | Message |
|---|---|---|---|---|
| uo_point | 26B_iso207_3 | interpret | monaie | Valeur absente du référentiel concept |
| uo_point | 26B_iso207_3 | autsaisie | P. Marie | Valeur absente du référentiel personne |

Toutes ces lignes correspondent aux exemples volontaires du [§9](#9-exemples-de-fonctionnement).

---

## 9. Exemples de fonctionnement

Des exemples ont été ajoutés au projet pour montrer le fonctionnement de l'ensemble. Les exemples d'anomalies sont signalés par la mention **« EXEMPLE DE CONTRÔLE »** dans leur commentaire, et peuvent être supprimés sans conséquence pour le reste des données.

### Fonctionnement normal

| Exemple | Où | Ce qu'il montre |
|---|---|---|
| Auteurs multiples | `uo_poly` `26B_F04` : `Quentin Verriez, Paul Marie` | Deux noms séparés par une virgule, tous deux reconnus |
| Valeurs multiples | `metadonnees` du projet `blis` : sujets `fouilles, habitat`, producteurs `Quentin Verriez, Laboratoire Chrono-environnement` | Plusieurs valeurs de `concept` et de `personne` dans un champ |
| Homonymes selon le type | `concept` : listes d'interprétations des US et des Faits | Le menu `interpret` change selon le type choisi |
| Restitution de synthèse | `ur_poly` `restit1`, projet `blis` | Une UR du projet parent liée à des US des deux projets enfants, acceptée par la règle 1 |
| Détail d'une restitution | `ud_poly` `restit2_d1` | Seul exemple de `lien_urpoly_udpoly` |
| Projets imbriqués | `projet` `2024blis`, `2026blis` → `blis` | Principe hiérarchique |

### Anomalies volontaires

| Exemple | Où | Contrôle qui le signale |
|---|---|---|
| Terme mal orthographié | `uo_point` `26B_iso207_3`, interprétation `monaie` | Règle 6 (vue et formulaire) |
| Nom absent du référentiel | `uo_point` `26B_iso207_3`, auteurs `Quentin Verriez, P. Marie` | Règle 6 : seul `P. Marie` est signalé |
| Emprise sans lien | `raster` `2024blis_plan1` | Règle 2 |
| Lien entre projets sans parenté | `lien_doc_uopoly` `2026blis_ort1 ↔ 24B_us101` | Règle 1 |
| Valeurs sans URI | personnes, PACTOLS, GeoNames, PeriodO, tables SIAMOIS | `v_uri_manquantes` |

Les règles 3, 4 et 5 ne sont pas déclenchées dans le projet. Elles ont été testées sur une copie : une UR sans lien, une UD sans lien et une boucle entre projets sont bien signalées.

---

## 10. Limites et points à suivre

- **Coordonnées schématiques** : les formes ne sont pas situées à un endroit réel ; un test avec des fonds de carte demandera de les replacer.
- **Version de QGIS** : le projet a été enregistré avec QGIS 3.34. Il s'ouvre dans les versions plus récentes.
- **Contrôles non bloquants** : les règles 1 à 6 signalent sans empêcher. Leur blocage éventuel relève du futur plugin ou de l'API de SIAMOIS.
- **Saisie des valeurs multiples** : pas de menu à choix multiple, puisque QGIS enregistrerait un format propre à QGIS ; l'aide repose sur les avertissements.
- **URI fictives** : les URI du thésaurus de SIAMOIS sont à remplacer par les identifiants réels.
- **Vocabulaire réduit** : le projet exemple n'utilise qu'une partie du vocabulaire du modèle.

---

## 11. Annexes

### Annexe A : définition SQL des tables

```sql
CREATE TABLE concept (idconcept INTEGER PRIMARY KEY AUTOINCREMENT, nom_table TEXT NOT NULL, type_entite TEXT, nom_colonne TEXT NOT NULL, label TEXT NOT NULL, uri TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL);
CREATE TABLE lien_doc_uopoly (idlien INTEGER PRIMARY KEY AUTOINCREMENT, iddoc INTEGER NOT NULL REFERENCES raster(iddoc) ON DELETE CASCADE, iduopoly INTEGER NOT NULL REFERENCES uo_poly(iduopoly) ON DELETE CASCADE, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, UNIQUE (iddoc, iduopoly));
CREATE TABLE lien_doc_uopt (idlien INTEGER PRIMARY KEY AUTOINCREMENT, iddoc INTEGER NOT NULL REFERENCES raster(iddoc) ON DELETE CASCADE, iduopt INTEGER NOT NULL REFERENCES uo_point(iduopt) ON DELETE CASCADE, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, UNIQUE (iddoc, iduopt));
CREATE TABLE lien_uopoly_udlgn (idlien INTEGER PRIMARY KEY AUTOINCREMENT, iduopoly INTEGER NOT NULL REFERENCES uo_poly(iduopoly) ON DELETE CASCADE, idudlgn INTEGER NOT NULL REFERENCES ud_ligne(idudlgn) ON DELETE CASCADE, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, UNIQUE (iduopoly, idudlgn));
CREATE TABLE lien_uopoly_udpoly (idlien INTEGER PRIMARY KEY AUTOINCREMENT, iduopoly INTEGER NOT NULL REFERENCES uo_poly(iduopoly) ON DELETE CASCADE, idudpoly INTEGER NOT NULL REFERENCES ud_poly(idudpoly) ON DELETE CASCADE, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, UNIQUE (iduopoly, idudpoly));
CREATE TABLE lien_uopoly_urpoly (idlien INTEGER PRIMARY KEY AUTOINCREMENT, iduopoly INTEGER NOT NULL REFERENCES uo_poly(iduopoly) ON DELETE CASCADE, idurpoly INTEGER NOT NULL REFERENCES ur_poly(idurpoly) ON DELETE CASCADE, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, UNIQUE (iduopoly, idurpoly));
CREATE TABLE lien_urpoly_udlgn (idlien INTEGER PRIMARY KEY AUTOINCREMENT, idurpoly INTEGER NOT NULL REFERENCES ur_poly(idurpoly) ON DELETE CASCADE, idudlgn INTEGER NOT NULL REFERENCES ud_ligne(idudlgn) ON DELETE CASCADE, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, UNIQUE (idurpoly, idudlgn));
CREATE TABLE lien_urpoly_udpoly (idlien INTEGER PRIMARY KEY AUTOINCREMENT, idurpoly INTEGER NOT NULL REFERENCES ur_poly(idurpoly) ON DELETE CASCADE, idudpoly INTEGER NOT NULL REFERENCES ud_poly(idudpoly) ON DELETE CASCADE, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, UNIQUE (idurpoly, idudpoly));
CREATE TABLE metadonnees (idmeta INTEGER PRIMARY KEY AUTOINCREMENT, idprojet INTEGER NOT NULL UNIQUE REFERENCES projet(idprojet), table_siamois TEXT NOT NULL DEFAULT 'Document', dc_title TEXT NOT NULL, dc_creator TEXT NOT NULL, dc_subject TEXT NOT NULL, dc_descri TEXT NOT NULL, dc_publish TEXT NOT NULL, dc_date TEXT NOT NULL, dc_type TEXT NOT NULL, dc_format TEXT NOT NULL, dc_id TEXT, dc_source TEXT, dc_lang TEXT NOT NULL, dc_relation TEXT, dc_coverage TEXT NOT NULL, dc_right TEXT NOT NULL, epsg INTEGER NOT NULL, alti TEXT NOT NULL, geoid TEXT NOT NULL, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, com TEXT);
CREATE TABLE personne (idpersonne INTEGER PRIMARY KEY AUTOINCREMENT, nom TEXT NOT NULL UNIQUE, typpersonne TEXT NOT NULL, uri TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL);
CREATE TABLE projet (idprojet INTEGER PRIMARY KEY AUTOINCREMENT, idprojet_parent INTEGER REFERENCES projet(idprojet), numoa TEXT, numprojet TEXT NOT NULL, typprojet TEXT NOT NULL, table_siamois TEXT NOT NULL DEFAULT 'Projet', ro TEXT NOT NULL, com TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, geom MULTIPOLYGON);
CREATE TABLE raster (iddoc INTEGER PRIMARY KEY AUTOINCREMENT, idprojet INTEGER NOT NULL REFERENCES projet(idprojet), numdoc TEXT NOT NULL, typdoc TEXT NOT NULL, table_siamois TEXT NOT NULL DEFAULT 'Document', lien TEXT, com TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, geom MULTIPOLYGON);
CREATE TABLE ud_ligne (idudlgn INTEGER PRIMARY KEY AUTOINCREMENT, idprojet INTEGER NOT NULL REFERENCES projet(idprojet), numudlgn TEXT NOT NULL, typudlgn TEXT NOT NULL, table_siamois TEXT NOT NULL DEFAULT 'Unité d''enregistrement', com TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, geom MULTILINESTRING);
CREATE TABLE ud_poly (idudpoly INTEGER PRIMARY KEY AUTOINCREMENT, idprojet INTEGER NOT NULL REFERENCES projet(idprojet), numudpoly TEXT NOT NULL, typudpoly TEXT NOT NULL, table_siamois TEXT NOT NULL DEFAULT 'Unité d''enregistrement', com TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, geom MULTIPOLYGON);
CREATE TABLE uo_point (iduopt INTEGER PRIMARY KEY AUTOINCREMENT, idprojet INTEGER NOT NULL REFERENCES projet(idprojet), numuopt TEXT NOT NULL, typuopt TEXT NOT NULL, table_siamois TEXT NOT NULL DEFAULT 'Mobilier', interpret TEXT, datedebut INTEGER, datefin INTEGER, com TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, geom POINT, metacquis TEXT);
CREATE TABLE uo_poly (iduopoly INTEGER PRIMARY KEY AUTOINCREMENT, idprojet INTEGER NOT NULL REFERENCES projet(idprojet), numuopoly TEXT NOT NULL, typuopoly TEXT NOT NULL, table_siamois TEXT NOT NULL DEFAULT 'Unité d''enregistrement', interpret TEXT, datedebut INTEGER, datefin INTEGER, com TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, geom MULTIPOLYGON, metacquis TEXT);
CREATE TABLE ur_poly (idurpoly INTEGER PRIMARY KEY AUTOINCREMENT, idprojet INTEGER NOT NULL REFERENCES projet(idprojet), numurpoly TEXT NOT NULL, typurpoly TEXT NOT NULL, table_siamois TEXT NOT NULL DEFAULT 'Unité d''enregistrement', interpret TEXT, datedebut INTEGER, datefin INTEGER, com TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, geom MULTIPOLYGON, metacquis TEXT);
CREATE TABLE ut_ligne (idutlgn INTEGER PRIMARY KEY AUTOINCREMENT, idprojet INTEGER NOT NULL REFERENCES projet(idprojet), numutlgn TEXT NOT NULL, typutlgn TEXT NOT NULL, table_siamois TEXT NOT NULL DEFAULT 'Unité d''enregistrement', com TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, geom MULTILINESTRING, metacquis TEXT);
CREATE TABLE ut_point (idutpt INTEGER PRIMARY KEY AUTOINCREMENT, idprojet INTEGER NOT NULL REFERENCES projet(idprojet), numutpt TEXT NOT NULL, typutpt TEXT NOT NULL, table_siamois TEXT NOT NULL DEFAULT 'Unité d''enregistrement', com TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, geom POINT, metacquis TEXT);
CREATE TABLE ut_poly (idutpoly INTEGER PRIMARY KEY AUTOINCREMENT, idprojet INTEGER NOT NULL REFERENCES projet(idprojet), numutpoly TEXT NOT NULL, typutpoly TEXT NOT NULL, table_siamois TEXT NOT NULL DEFAULT 'Unité d''enregistrement', com TEXT, autsaisie TEXT NOT NULL, datesaisie DATE NOT NULL, geom MULTIPOLYGON, metacquis TEXT);
CREATE UNIQUE INDEX concept_unicite ON concept (nom_table, ifnull(type_entite, ''), nom_colonne, label);
```

### Annexe B : contenu du référentiel concept

| Table | Type d'entité | Colonne | Terme | URI |
|---|---|---|---|---|
| metadonnees |  | alti | NGF-IGN69 | http://www.opengis.net/def/crs/EPSG/0/5720 |
| metadonnees |  | alti | NGF-IGN78 | http://www.opengis.net/def/crs/EPSG/0/5721 |
| metadonnees |  | dc_coverage | Antiquité |  |
| metadonnees |  | dc_coverage | Chartres |  |
| metadonnees |  | dc_coverage | La Tène finale |  |
| metadonnees |  | dc_coverage | Moyen Âge |  |
| metadonnees |  | dc_format | application/geopackage+sqlite3 | https://www.iana.org/assignments/media-types/application/geopackage+sqlite3 |
| metadonnees |  | dc_format | application/x-shapefile |  |
| metadonnees |  | dc_format | text/csv | https://www.iana.org/assignments/media-types/text/csv |
| metadonnees |  | dc_lang | anglais | http://lexvo.org/id/iso639-3/eng |
| metadonnees |  | dc_lang | français | http://lexvo.org/id/iso639-3/fra |
| metadonnees |  | dc_right | CC BY 4.0 | https://creativecommons.org/licenses/by/4.0/ |
| metadonnees |  | dc_right | CC BY-SA 4.0 | https://creativecommons.org/licenses/by-sa/4.0/ |
| metadonnees |  | dc_right | Licence Ouverte 2.0 | https://spdx.org/licenses/etalab-2.0.html |
| metadonnees |  | dc_subject | Antiquité |  |
| metadonnees |  | dc_subject | Moyen Âge |  |
| metadonnees |  | dc_subject | archéologie préventive |  |
| metadonnees |  | dc_subject | artisanat |  |
| metadonnees |  | dc_subject | fouilles | https://ark.frantiq.fr/ark:/26678/pcrtb1E0Dz7cSX |
| metadonnees |  | dc_subject | habitat |  |
| metadonnees |  | dc_subject | nécropole |  |
| metadonnees |  | dc_type | Collection | http://purl.org/dc/dcmitype/Collection |
| metadonnees |  | dc_type | Dataset | http://purl.org/dc/dcmitype/Dataset |
| metadonnees |  | geoid | RAF18b |  |
| metadonnees |  | geoid | RAF20 |  |
| metadonnees |  | geoid | aucune |  |
| metadonnees |  | table_siamois | Document |  |
| personne |  | typpersonne | organisme | https://thesaurus.example.org/siamois/type-personne/organisme |
| personne |  | typpersonne | personne | https://thesaurus.example.org/siamois/type-personne/personne |
| projet |  | table_siamois | Projet |  |
| projet |  | typprojet | diagnostic | https://thesaurus.example.org/siamois/type-projet/diagnostic |
| projet |  | typprojet | diagnostic bâti | https://thesaurus.example.org/siamois/type-projet/diagnostic-bati |
| projet |  | typprojet | découverte fortuite | https://thesaurus.example.org/siamois/type-projet/decouverte-fortuite |
| projet |  | typprojet | fouille bâti | https://thesaurus.example.org/siamois/type-projet/fouille-bati |
| projet |  | typprojet | fouille programmée | https://thesaurus.example.org/siamois/type-projet/fouille-programmee |
| projet |  | typprojet | fouille préventive | https://thesaurus.example.org/siamois/type-projet/fouille-preventive |
| projet |  | typprojet | gisement | https://thesaurus.example.org/siamois/type-projet/gisement |
| projet |  | typprojet | prospection | https://thesaurus.example.org/siamois/type-projet/prospection |
| projet |  | typprojet | sauvetage | https://thesaurus.example.org/siamois/type-projet/sauvetage |
| projet |  | typprojet | sondage | https://thesaurus.example.org/siamois/type-projet/sondage |
| projet |  | typprojet | surveillance | https://thesaurus.example.org/siamois/type-projet/surveillance |
| projet |  | typprojet | étude documentaire | https://thesaurus.example.org/siamois/type-projet/etude-documentaire |
| projet |  | typprojet | étude géophysique | https://thesaurus.example.org/siamois/type-projet/etude-geophysique |
| projet |  | typprojet | évaluation | https://thesaurus.example.org/siamois/type-projet/evaluation |
| raster |  | table_siamois | Document |  |
| raster |  | typdoc | MNT | https://thesaurus.example.org/siamois/type-document/mnt |
| raster |  | typdoc | géophysique | https://thesaurus.example.org/siamois/type-document/geophysique |
| raster |  | typdoc | minute | https://thesaurus.example.org/siamois/type-document/minute |
| raster |  | typdoc | orthophotographie | https://thesaurus.example.org/siamois/type-document/orthophotographie |
| raster |  | typdoc | plan ancien | https://thesaurus.example.org/siamois/type-document/plan-ancien |
| ud_ligne |  | table_siamois | Unité d'enregistrement |  |
| ud_ligne |  | typudlgn | détail objet | https://thesaurus.example.org/siamois/type-ud/detail-objet |
| ud_ligne |  | typudlgn | limite de creusement | https://thesaurus.example.org/siamois/type-ud/limite-de-creusement |
| ud_ligne |  | typudlgn | pierre à pierre | https://thesaurus.example.org/siamois/type-ud/pierre-a-pierre |
| ud_poly |  | table_siamois | Unité d'enregistrement |  |
| ud_poly |  | typudpoly | détail objet | https://thesaurus.example.org/siamois/type-ud/detail-objet |
| ud_poly |  | typudpoly | pierre à pierre | https://thesaurus.example.org/siamois/type-ud/pierre-a-pierre |
| uo_point | isolat | interpret | céramique | https://thesaurus.example.org/siamois/interpretation/isolat/ceramique |
| uo_point | isolat | interpret | fibule | https://thesaurus.example.org/siamois/interpretation/isolat/fibule |
| uo_point | isolat | interpret | monnaie | https://thesaurus.example.org/siamois/interpretation/isolat/monnaie |
| uo_point | isolat | interpret | objet en bronze | https://thesaurus.example.org/siamois/interpretation/isolat/objet-en-bronze |
| uo_point | isolat | interpret | objet en fer | https://thesaurus.example.org/siamois/interpretation/isolat/objet-en-fer |
| uo_point | isolat | interpret | silex | https://thesaurus.example.org/siamois/interpretation/isolat/silex |
| uo_point | prélèvement | interpret | datation radiocarbone | https://thesaurus.example.org/siamois/interpretation/prelevement/datation-radiocarbone |
| uo_point | prélèvement | interpret | prélèvement anthracologique | https://thesaurus.example.org/siamois/interpretation/prelevement/prelevement-anthracologique |
| uo_point | prélèvement | interpret | prélèvement carpologique | https://thesaurus.example.org/siamois/interpretation/prelevement/prelevement-carpologique |
| uo_point | prélèvement | interpret | prélèvement micromorphologique | https://thesaurus.example.org/siamois/interpretation/prelevement/prelevement-micromorphologique |
| uo_point |  | metacquis | GNSS RTK | https://thesaurus.example.org/siamois/acquisition/gnss-rtk |
| uo_point |  | metacquis | GNSS post-traité | https://thesaurus.example.org/siamois/acquisition/gnss-post-traite |
| uo_point |  | metacquis | système local (carroyage) | https://thesaurus.example.org/siamois/acquisition/systeme-local-carroyage |
| uo_point |  | metacquis | tachéomètre | https://thesaurus.example.org/siamois/acquisition/tacheometre |
| uo_point |  | metacquis | vectorisation de minute | https://thesaurus.example.org/siamois/acquisition/vectorisation-de-minute |
| uo_point |  | metacquis | vectorisation photogrammétrique | https://thesaurus.example.org/siamois/acquisition/vectorisation-photogrammetrique |
| uo_point |  | table_siamois | Mobilier |  |
| uo_point |  | typuopt | isolat | https://thesaurus.example.org/siamois/type-uo/isolat |
| uo_point |  | typuopt | prélèvement | https://thesaurus.example.org/siamois/type-uo/prelevement |
| uo_poly | Fait | interpret | bâtiment | https://thesaurus.example.org/siamois/interpretation/fait/batiment |
| uo_poly | Fait | interpret | fosse | https://thesaurus.example.org/siamois/interpretation/fait/fosse |
| uo_poly | Fait | interpret | fossé | https://thesaurus.example.org/siamois/interpretation/fait/fosse |
| uo_poly | Fait | interpret | foyer | https://thesaurus.example.org/siamois/interpretation/fait/foyer |
| uo_poly | Fait | interpret | mur | https://thesaurus.example.org/siamois/interpretation/fait/mur |
| uo_poly | Fait | interpret | pièce | https://thesaurus.example.org/siamois/interpretation/fait/piece |
| uo_poly | Fait | interpret | puits | https://thesaurus.example.org/siamois/interpretation/fait/puits |
| uo_poly | Fait | interpret | silo | https://thesaurus.example.org/siamois/interpretation/fait/silo |
| uo_poly | Fait | interpret | sépulture | https://thesaurus.example.org/siamois/interpretation/fait/sepulture |
| uo_poly | Fait | interpret | trou de poteau | https://thesaurus.example.org/siamois/interpretation/fait/trou-de-poteau |
| uo_poly | Fait | interpret | voie | https://thesaurus.example.org/siamois/interpretation/fait/voie |
| uo_poly | US | interpret | comblement | https://thesaurus.example.org/siamois/interpretation/us/comblement |
| uo_poly | US | interpret | couche de combustion | https://thesaurus.example.org/siamois/interpretation/us/couche-de-combustion |
| uo_poly | US | interpret | couche de destruction | https://thesaurus.example.org/siamois/interpretation/us/couche-de-destruction |
| uo_poly | US | interpret | creusement | https://thesaurus.example.org/siamois/interpretation/us/creusement |
| uo_poly | US | interpret | maçonnerie | https://thesaurus.example.org/siamois/interpretation/us/maconnerie |
| uo_poly | US | interpret | niveau d'occupation | https://thesaurus.example.org/siamois/interpretation/us/niveau-d-occupation |
| uo_poly | US | interpret | niveau de sol | https://thesaurus.example.org/siamois/interpretation/us/niveau-de-sol |
| uo_poly | US | interpret | remblai | https://thesaurus.example.org/siamois/interpretation/us/remblai |
| uo_poly | US | interpret | tranchée de fondation | https://thesaurus.example.org/siamois/interpretation/us/tranchee-de-fondation |
| uo_poly | US | interpret | tranchée de récupération | https://thesaurus.example.org/siamois/interpretation/us/tranchee-de-recuperation |
| uo_poly |  | metacquis | GNSS RTK | https://thesaurus.example.org/siamois/acquisition/gnss-rtk |
| uo_poly |  | metacquis | GNSS post-traité | https://thesaurus.example.org/siamois/acquisition/gnss-post-traite |
| uo_poly |  | metacquis | système local (carroyage) | https://thesaurus.example.org/siamois/acquisition/systeme-local-carroyage |
| uo_poly |  | metacquis | tachéomètre | https://thesaurus.example.org/siamois/acquisition/tacheometre |
| uo_poly |  | metacquis | vectorisation de minute | https://thesaurus.example.org/siamois/acquisition/vectorisation-de-minute |
| uo_poly |  | metacquis | vectorisation photogrammétrique | https://thesaurus.example.org/siamois/acquisition/vectorisation-photogrammetrique |
| uo_poly |  | table_siamois | Unité d'enregistrement |  |
| uo_poly |  | typuopoly | Fait | https://thesaurus.example.org/siamois/type-uo/fait |
| uo_poly |  | typuopoly | US | https://thesaurus.example.org/siamois/type-uo/us |
| ur_poly | bâtiment | interpret | annexe | https://thesaurus.example.org/siamois/interpretation/batiment/annexe |
| ur_poly | bâtiment | interpret | grenier sur poteaux | https://thesaurus.example.org/siamois/interpretation/batiment/grenier-sur-poteaux |
| ur_poly | bâtiment | interpret | maison | https://thesaurus.example.org/siamois/interpretation/batiment/maison |
| ur_poly | enclos | interpret | enclos d'habitat | https://thesaurus.example.org/siamois/interpretation/enclos/enclos-d-habitat |
| ur_poly | enclos | interpret | enclos funéraire | https://thesaurus.example.org/siamois/interpretation/enclos/enclos-funeraire |
| ur_poly | fait restitué | interpret | fossé | https://thesaurus.example.org/siamois/interpretation/fait-restitue/fosse |
| ur_poly | fait restitué | interpret | trou de poteau | https://thesaurus.example.org/siamois/interpretation/fait-restitue/trou-de-poteau |
| ur_poly | tracé restitué | interpret | chemin | https://thesaurus.example.org/siamois/interpretation/trace/chemin |
| ur_poly | tracé restitué | interpret | limite parcellaire | https://thesaurus.example.org/siamois/interpretation/trace/limite-parcellaire |
| ur_poly |  | metacquis | GNSS RTK | https://thesaurus.example.org/siamois/acquisition/gnss-rtk |
| ur_poly |  | metacquis | GNSS post-traité | https://thesaurus.example.org/siamois/acquisition/gnss-post-traite |
| ur_poly |  | metacquis | système local (carroyage) | https://thesaurus.example.org/siamois/acquisition/systeme-local-carroyage |
| ur_poly |  | metacquis | tachéomètre | https://thesaurus.example.org/siamois/acquisition/tacheometre |
| ur_poly |  | metacquis | vectorisation (restitution) | https://thesaurus.example.org/siamois/acquisition/vectorisation-restitution |
| ur_poly |  | metacquis | vectorisation de minute | https://thesaurus.example.org/siamois/acquisition/vectorisation-de-minute |
| ur_poly |  | metacquis | vectorisation photogrammétrique | https://thesaurus.example.org/siamois/acquisition/vectorisation-photogrammetrique |
| ur_poly |  | table_siamois | Unité d'enregistrement |  |
| ur_poly |  | typurpoly | bâtiment | https://thesaurus.example.org/siamois/type-ur/batiment |
| ur_poly |  | typurpoly | enclos | https://thesaurus.example.org/siamois/type-ur/enclos |
| ur_poly |  | typurpoly | fait restitué | https://thesaurus.example.org/siamois/type-ur/fait-restitue |
| ur_poly |  | typurpoly | tracé restitué | https://thesaurus.example.org/siamois/type-ur/trace-restitue |
| ut_ligne |  | metacquis | GNSS RTK | https://thesaurus.example.org/siamois/acquisition/gnss-rtk |
| ut_ligne |  | metacquis | GNSS post-traité | https://thesaurus.example.org/siamois/acquisition/gnss-post-traite |
| ut_ligne |  | metacquis | système local (carroyage) | https://thesaurus.example.org/siamois/acquisition/systeme-local-carroyage |
| ut_ligne |  | metacquis | tachéomètre | https://thesaurus.example.org/siamois/acquisition/tacheometre |
| ut_ligne |  | metacquis | vectorisation de minute | https://thesaurus.example.org/siamois/acquisition/vectorisation-de-minute |
| ut_ligne |  | metacquis | vectorisation photogrammétrique | https://thesaurus.example.org/siamois/acquisition/vectorisation-photogrammetrique |
| ut_ligne |  | table_siamois | Unité d'enregistrement |  |
| ut_ligne |  | typutlgn | coupe archéologique | https://thesaurus.example.org/siamois/type-ut/coupe-archeologique |
| ut_ligne |  | typutlgn | coupe géomorphologique | https://thesaurus.example.org/siamois/type-ut/coupe-geomorphologique |
| ut_point |  | metacquis | GNSS RTK | https://thesaurus.example.org/siamois/acquisition/gnss-rtk |
| ut_point |  | metacquis | GNSS post-traité | https://thesaurus.example.org/siamois/acquisition/gnss-post-traite |
| ut_point |  | metacquis | système local (carroyage) | https://thesaurus.example.org/siamois/acquisition/systeme-local-carroyage |
| ut_point |  | metacquis | tachéomètre | https://thesaurus.example.org/siamois/acquisition/tacheometre |
| ut_point |  | metacquis | vectorisation de minute | https://thesaurus.example.org/siamois/acquisition/vectorisation-de-minute |
| ut_point |  | metacquis | vectorisation photogrammétrique | https://thesaurus.example.org/siamois/acquisition/vectorisation-photogrammetrique |
| ut_point |  | table_siamois | Unité d'enregistrement |  |
| ut_point |  | typutpt | altimétrie | https://thesaurus.example.org/siamois/type-ut/altimetrie |
| ut_point |  | typutpt | cible | https://thesaurus.example.org/siamois/type-ut/cible |
| ut_point |  | typutpt | log | https://thesaurus.example.org/siamois/type-ut/log |
| ut_point |  | typutpt | point de coupe | https://thesaurus.example.org/siamois/type-ut/point-de-coupe |
| ut_point |  | typutpt | station | https://thesaurus.example.org/siamois/type-ut/station |
| ut_poly |  | metacquis | GNSS RTK | https://thesaurus.example.org/siamois/acquisition/gnss-rtk |
| ut_poly |  | metacquis | GNSS post-traité | https://thesaurus.example.org/siamois/acquisition/gnss-post-traite |
| ut_poly |  | metacquis | système local (carroyage) | https://thesaurus.example.org/siamois/acquisition/systeme-local-carroyage |
| ut_poly |  | metacquis | tachéomètre | https://thesaurus.example.org/siamois/acquisition/tacheometre |
| ut_poly |  | metacquis | vectorisation de minute | https://thesaurus.example.org/siamois/acquisition/vectorisation-de-minute |
| ut_poly |  | metacquis | vectorisation photogrammétrique | https://thesaurus.example.org/siamois/acquisition/vectorisation-photogrammetrique |
| ut_poly |  | table_siamois | Unité d'enregistrement |  |
| ut_poly |  | typutpoly | carré | https://thesaurus.example.org/siamois/type-ut/carre |
| ut_poly |  | typutpoly | décapage | https://thesaurus.example.org/siamois/type-ut/decapage |
| ut_poly |  | typutpoly | fenêtre | https://thesaurus.example.org/siamois/type-ut/fenetre |
| ut_poly |  | typutpoly | palier | https://thesaurus.example.org/siamois/type-ut/palier |
| ut_poly |  | typutpoly | passe | https://thesaurus.example.org/siamois/type-ut/passe |
| ut_poly |  | typutpoly | prospection | https://thesaurus.example.org/siamois/type-ut/prospection |
| ut_poly |  | typutpoly | rampe | https://thesaurus.example.org/siamois/type-ut/rampe |
| ut_poly |  | typutpoly | secteur | https://thesaurus.example.org/siamois/type-ut/secteur |
| ut_poly |  | typutpoly | sondage | https://thesaurus.example.org/siamois/type-ut/sondage |
| ut_poly |  | typutpoly | sondage profond | https://thesaurus.example.org/siamois/type-ut/sondage-profond |
| ut_poly |  | typutpoly | tranchée | https://thesaurus.example.org/siamois/type-ut/tranchee |

### Annexe C : définition SQL des vues de contrôle

#### `v_controle_referentiels`

```sql
CREATE VIEW v_controle_referentiels AS
WITH RECURSIVE base AS (

SELECT 'projet' AS nom_table, CAST(numprojet AS TEXT) AS enregistrement, 'typprojet' AS colonne, NULL AS typ, 'concept' AS referentiel, typprojet AS valeur FROM projet WHERE typprojet IS NOT NULL UNION ALL SELECT 'projet' AS nom_table, CAST(numprojet AS TEXT) AS enregistrement, 'table_siamois' AS colonne, typprojet AS typ, 'concept' AS referentiel, table_siamois AS valeur FROM projet WHERE table_siamois IS NOT NULL UNION ALL SELECT 'projet' AS nom_table, CAST(numprojet AS TEXT) AS enregistrement, 'ro' AS colonne, typprojet AS typ, 'personne' AS referentiel, ro AS valeur FROM projet WHERE ro IS NOT NULL UNION ALL SELECT 'projet' AS nom_table, CAST(numprojet AS TEXT) AS enregistrement, 'autsaisie' AS colonne, typprojet AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM projet WHERE autsaisie IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'table_siamois' AS colonne, NULL AS typ, 'concept' AS referentiel, table_siamois AS valeur FROM metadonnees WHERE table_siamois IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'dc_subject' AS colonne, NULL AS typ, 'concept' AS referentiel, dc_subject AS valeur FROM metadonnees WHERE dc_subject IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'dc_type' AS colonne, NULL AS typ, 'concept' AS referentiel, dc_type AS valeur FROM metadonnees WHERE dc_type IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'dc_format' AS colonne, NULL AS typ, 'concept' AS referentiel, dc_format AS valeur FROM metadonnees WHERE dc_format IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'dc_lang' AS colonne, NULL AS typ, 'concept' AS referentiel, dc_lang AS valeur FROM metadonnees WHERE dc_lang IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'dc_coverage' AS colonne, NULL AS typ, 'concept' AS referentiel, dc_coverage AS valeur FROM metadonnees WHERE dc_coverage IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'dc_right' AS colonne, NULL AS typ, 'concept' AS referentiel, dc_right AS valeur FROM metadonnees WHERE dc_right IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'alti' AS colonne, NULL AS typ, 'concept' AS referentiel, alti AS valeur FROM metadonnees WHERE alti IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'geoid' AS colonne, NULL AS typ, 'concept' AS referentiel, geoid AS valeur FROM metadonnees WHERE geoid IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'dc_creator' AS colonne, NULL AS typ, 'personne' AS referentiel, dc_creator AS valeur FROM metadonnees WHERE dc_creator IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'dc_publish' AS colonne, NULL AS typ, 'personne' AS referentiel, dc_publish AS valeur FROM metadonnees WHERE dc_publish IS NOT NULL UNION ALL SELECT 'metadonnees' AS nom_table, CAST(dc_title AS TEXT) AS enregistrement, 'autsaisie' AS colonne, NULL AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM metadonnees WHERE autsaisie IS NOT NULL UNION ALL SELECT 'raster' AS nom_table, CAST(numdoc AS TEXT) AS enregistrement, 'typdoc' AS colonne, NULL AS typ, 'concept' AS referentiel, typdoc AS valeur FROM raster WHERE typdoc IS NOT NULL UNION ALL SELECT 'raster' AS nom_table, CAST(numdoc AS TEXT) AS enregistrement, 'table_siamois' AS colonne, typdoc AS typ, 'concept' AS referentiel, table_siamois AS valeur FROM raster WHERE table_siamois IS NOT NULL UNION ALL SELECT 'raster' AS nom_table, CAST(numdoc AS TEXT) AS enregistrement, 'autsaisie' AS colonne, typdoc AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM raster WHERE autsaisie IS NOT NULL UNION ALL SELECT 'ut_poly' AS nom_table, CAST(numutpoly AS TEXT) AS enregistrement, 'typutpoly' AS colonne, NULL AS typ, 'concept' AS referentiel, typutpoly AS valeur FROM ut_poly WHERE typutpoly IS NOT NULL UNION ALL SELECT 'ut_poly' AS nom_table, CAST(numutpoly AS TEXT) AS enregistrement, 'table_siamois' AS colonne, typutpoly AS typ, 'concept' AS referentiel, table_siamois AS valeur FROM ut_poly WHERE table_siamois IS NOT NULL UNION ALL SELECT 'ut_poly' AS nom_table, CAST(numutpoly AS TEXT) AS enregistrement, 'metacquis' AS colonne, typutpoly AS typ, 'concept' AS referentiel, metacquis AS valeur FROM ut_poly WHERE metacquis IS NOT NULL UNION ALL SELECT 'ut_poly' AS nom_table, CAST(numutpoly AS TEXT) AS enregistrement, 'autsaisie' AS colonne, typutpoly AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM ut_poly WHERE autsaisie IS NOT NULL UNION ALL SELECT 'ut_ligne' AS nom_table, CAST(numutlgn AS TEXT) AS enregistrement, 'typutlgn' AS colonne, NULL AS typ, 'concept' AS referentiel, typutlgn AS valeur FROM ut_ligne WHERE typutlgn IS NOT NULL UNION ALL SELECT 'ut_ligne' AS nom_table, CAST(numutlgn AS TEXT) AS enregistrement, 'table_siamois' AS colonne, typutlgn AS typ, 'concept' AS referentiel, table_siamois AS valeur FROM ut_ligne WHERE table_siamois IS NOT NULL UNION ALL SELECT 'ut_ligne' AS nom_table, CAST(numutlgn AS TEXT) AS enregistrement, 'metacquis' AS colonne, typutlgn AS typ, 'concept' AS referentiel, metacquis AS valeur FROM ut_ligne WHERE metacquis IS NOT NULL UNION ALL SELECT 'ut_ligne' AS nom_table, CAST(numutlgn AS TEXT) AS enregistrement, 'autsaisie' AS colonne, typutlgn AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM ut_ligne WHERE autsaisie IS NOT NULL UNION ALL SELECT 'ut_point' AS nom_table, CAST(numutpt AS TEXT) AS enregistrement, 'typutpt' AS colonne, NULL AS typ, 'concept' AS referentiel, typutpt AS valeur FROM ut_point WHERE typutpt IS NOT NULL UNION ALL SELECT 'ut_point' AS nom_table, CAST(numutpt AS TEXT) AS enregistrement, 'table_siamois' AS colonne, typutpt AS typ, 'concept' AS referentiel, table_siamois AS valeur FROM ut_point WHERE table_siamois IS NOT NULL UNION ALL SELECT 'ut_point' AS nom_table, CAST(numutpt AS TEXT) AS enregistrement, 'metacquis' AS colonne, typutpt AS typ, 'concept' AS referentiel, metacquis AS valeur FROM ut_point WHERE metacquis IS NOT NULL UNION ALL SELECT 'ut_point' AS nom_table, CAST(numutpt AS TEXT) AS enregistrement, 'autsaisie' AS colonne, typutpt AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM ut_point WHERE autsaisie IS NOT NULL UNION ALL SELECT 'uo_poly' AS nom_table, CAST(numuopoly AS TEXT) AS enregistrement, 'typuopoly' AS colonne, NULL AS typ, 'concept' AS referentiel, typuopoly AS valeur FROM uo_poly WHERE typuopoly IS NOT NULL UNION ALL SELECT 'uo_poly' AS nom_table, CAST(numuopoly AS TEXT) AS enregistrement, 'table_siamois' AS colonne, typuopoly AS typ, 'concept' AS referentiel, table_siamois AS valeur FROM uo_poly WHERE table_siamois IS NOT NULL UNION ALL SELECT 'uo_poly' AS nom_table, CAST(numuopoly AS TEXT) AS enregistrement, 'interpret' AS colonne, typuopoly AS typ, 'concept' AS referentiel, interpret AS valeur FROM uo_poly WHERE interpret IS NOT NULL UNION ALL SELECT 'uo_poly' AS nom_table, CAST(numuopoly AS TEXT) AS enregistrement, 'metacquis' AS colonne, typuopoly AS typ, 'concept' AS referentiel, metacquis AS valeur FROM uo_poly WHERE metacquis IS NOT NULL UNION ALL SELECT 'uo_poly' AS nom_table, CAST(numuopoly AS TEXT) AS enregistrement, 'autsaisie' AS colonne, typuopoly AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM uo_poly WHERE autsaisie IS NOT NULL UNION ALL SELECT 'uo_point' AS nom_table, CAST(numuopt AS TEXT) AS enregistrement, 'typuopt' AS colonne, NULL AS typ, 'concept' AS referentiel, typuopt AS valeur FROM uo_point WHERE typuopt IS NOT NULL UNION ALL SELECT 'uo_point' AS nom_table, CAST(numuopt AS TEXT) AS enregistrement, 'table_siamois' AS colonne, typuopt AS typ, 'concept' AS referentiel, table_siamois AS valeur FROM uo_point WHERE table_siamois IS NOT NULL UNION ALL SELECT 'uo_point' AS nom_table, CAST(numuopt AS TEXT) AS enregistrement, 'interpret' AS colonne, typuopt AS typ, 'concept' AS referentiel, interpret AS valeur FROM uo_point WHERE interpret IS NOT NULL UNION ALL SELECT 'uo_point' AS nom_table, CAST(numuopt AS TEXT) AS enregistrement, 'metacquis' AS colonne, typuopt AS typ, 'concept' AS referentiel, metacquis AS valeur FROM uo_point WHERE metacquis IS NOT NULL UNION ALL SELECT 'uo_point' AS nom_table, CAST(numuopt AS TEXT) AS enregistrement, 'autsaisie' AS colonne, typuopt AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM uo_point WHERE autsaisie IS NOT NULL UNION ALL SELECT 'ur_poly' AS nom_table, CAST(numurpoly AS TEXT) AS enregistrement, 'typurpoly' AS colonne, NULL AS typ, 'concept' AS referentiel, typurpoly AS valeur FROM ur_poly WHERE typurpoly IS NOT NULL UNION ALL SELECT 'ur_poly' AS nom_table, CAST(numurpoly AS TEXT) AS enregistrement, 'table_siamois' AS colonne, typurpoly AS typ, 'concept' AS referentiel, table_siamois AS valeur FROM ur_poly WHERE table_siamois IS NOT NULL UNION ALL SELECT 'ur_poly' AS nom_table, CAST(numurpoly AS TEXT) AS enregistrement, 'interpret' AS colonne, typurpoly AS typ, 'concept' AS referentiel, interpret AS valeur FROM ur_poly WHERE interpret IS NOT NULL UNION ALL SELECT 'ur_poly' AS nom_table, CAST(numurpoly AS TEXT) AS enregistrement, 'metacquis' AS colonne, typurpoly AS typ, 'concept' AS referentiel, metacquis AS valeur FROM ur_poly WHERE metacquis IS NOT NULL UNION ALL SELECT 'ur_poly' AS nom_table, CAST(numurpoly AS TEXT) AS enregistrement, 'autsaisie' AS colonne, typurpoly AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM ur_poly WHERE autsaisie IS NOT NULL UNION ALL SELECT 'ud_ligne' AS nom_table, CAST(numudlgn AS TEXT) AS enregistrement, 'typudlgn' AS colonne, NULL AS typ, 'concept' AS referentiel, typudlgn AS valeur FROM ud_ligne WHERE typudlgn IS NOT NULL UNION ALL SELECT 'ud_ligne' AS nom_table, CAST(numudlgn AS TEXT) AS enregistrement, 'table_siamois' AS colonne, typudlgn AS typ, 'concept' AS referentiel, table_siamois AS valeur FROM ud_ligne WHERE table_siamois IS NOT NULL UNION ALL SELECT 'ud_ligne' AS nom_table, CAST(numudlgn AS TEXT) AS enregistrement, 'autsaisie' AS colonne, typudlgn AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM ud_ligne WHERE autsaisie IS NOT NULL UNION ALL SELECT 'ud_poly' AS nom_table, CAST(numudpoly AS TEXT) AS enregistrement, 'typudpoly' AS colonne, NULL AS typ, 'concept' AS referentiel, typudpoly AS valeur FROM ud_poly WHERE typudpoly IS NOT NULL UNION ALL SELECT 'ud_poly' AS nom_table, CAST(numudpoly AS TEXT) AS enregistrement, 'table_siamois' AS colonne, typudpoly AS typ, 'concept' AS referentiel, table_siamois AS valeur FROM ud_poly WHERE table_siamois IS NOT NULL UNION ALL SELECT 'ud_poly' AS nom_table, CAST(numudpoly AS TEXT) AS enregistrement, 'autsaisie' AS colonne, typudpoly AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM ud_poly WHERE autsaisie IS NOT NULL UNION ALL SELECT 'concept' AS nom_table, CAST(label AS TEXT) AS enregistrement, 'autsaisie' AS colonne, NULL AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM concept WHERE autsaisie IS NOT NULL UNION ALL SELECT 'personne' AS nom_table, CAST(nom AS TEXT) AS enregistrement, 'typpersonne' AS colonne, NULL AS typ, 'concept' AS referentiel, typpersonne AS valeur FROM personne WHERE typpersonne IS NOT NULL UNION ALL SELECT 'personne' AS nom_table, CAST(nom AS TEXT) AS enregistrement, 'autsaisie' AS colonne, NULL AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM personne WHERE autsaisie IS NOT NULL UNION ALL SELECT 'lien_doc_uopoly' AS nom_table, CAST(iddoc || '-' || iduopoly AS TEXT) AS enregistrement, 'autsaisie' AS colonne, NULL AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM lien_doc_uopoly WHERE autsaisie IS NOT NULL UNION ALL SELECT 'lien_doc_uopt' AS nom_table, CAST(iddoc || '-' || iduopt AS TEXT) AS enregistrement, 'autsaisie' AS colonne, NULL AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM lien_doc_uopt WHERE autsaisie IS NOT NULL UNION ALL SELECT 'lien_uopoly_urpoly' AS nom_table, CAST(iduopoly || '-' || idurpoly AS TEXT) AS enregistrement, 'autsaisie' AS colonne, NULL AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM lien_uopoly_urpoly WHERE autsaisie IS NOT NULL UNION ALL SELECT 'lien_uopoly_udpoly' AS nom_table, CAST(iduopoly || '-' || idudpoly AS TEXT) AS enregistrement, 'autsaisie' AS colonne, NULL AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM lien_uopoly_udpoly WHERE autsaisie IS NOT NULL UNION ALL SELECT 'lien_urpoly_udpoly' AS nom_table, CAST(idurpoly || '-' || idudpoly AS TEXT) AS enregistrement, 'autsaisie' AS colonne, NULL AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM lien_urpoly_udpoly WHERE autsaisie IS NOT NULL UNION ALL SELECT 'lien_uopoly_udlgn' AS nom_table, CAST(iduopoly || '-' || idudlgn AS TEXT) AS enregistrement, 'autsaisie' AS colonne, NULL AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM lien_uopoly_udlgn WHERE autsaisie IS NOT NULL UNION ALL SELECT 'lien_urpoly_udlgn' AS nom_table, CAST(idurpoly || '-' || idudlgn AS TEXT) AS enregistrement, 'autsaisie' AS colonne, NULL AS typ, 'personne' AS referentiel, autsaisie AS valeur FROM lien_urpoly_udlgn WHERE autsaisie IS NOT NULL
), decoupage(nom_table, enregistrement, colonne, typ, referentiel, reste, terme) AS (
  SELECT nom_table, enregistrement, colonne, typ, referentiel, valeur || ',', NULL FROM base
  UNION ALL
  SELECT nom_table, enregistrement, colonne, typ, referentiel, substr(reste, instr(reste, ',') + 1), trim(substr(reste, 1, instr(reste, ',') - 1))
  FROM decoupage WHERE reste <> ''
)
SELECT row_number() OVER () AS fid, CAST('6' AS TEXT) AS regle, CAST(nom_table AS TEXT) AS nom_table, CAST(enregistrement AS TEXT) AS enregistrement,
       CAST(colonne AS TEXT) AS colonne, CAST(terme AS TEXT) AS valeur,
       CAST('Valeur absente du référentiel ' || referentiel AS TEXT) AS message
FROM decoupage d
WHERE terme IS NOT NULL AND terme <> '' AND (
  (referentiel = 'concept' AND NOT EXISTS (SELECT 1 FROM concept c WHERE c.nom_table = d.nom_table AND c.nom_colonne = d.colonne
        AND c.label = d.terme AND (c.type_entite IS NULL OR c.type_entite = d.typ)))
  OR (referentiel = 'personne' AND NOT EXISTS (SELECT 1 FROM personne p WHERE p.nom = d.terme)));
```

#### `v_controle_regles`

```sql
CREATE VIEW v_controle_regles AS
WITH RECURSIVE anc(depart, ancetre, n) AS (
  SELECT idprojet, idprojet_parent, 1 FROM projet WHERE idprojet_parent IS NOT NULL
  UNION ALL
  SELECT a.depart, p.idprojet_parent, a.n + 1 FROM anc a JOIN projet p ON p.idprojet = a.ancetre
  WHERE p.idprojet_parent IS NOT NULL AND a.n < 100 AND a.ancetre <> a.depart
), toutes AS (
SELECT '1' AS regle, 'lien_doc_uopoly' AS nom_table, a.numdoc || ' ↔ ' || b.numuopoly AS enregistrement, 'Entités liées rattachées à des projets différents, sans lien de parenté (' || pa.numprojet || ' / ' || pb.numprojet || ')' AS message FROM lien_doc_uopoly k JOIN raster a ON a.iddoc = k.iddoc JOIN uo_poly b ON b.iduopoly = k.iduopoly JOIN projet pa ON pa.idprojet = a.idprojet JOIN projet pb ON pb.idprojet = b.idprojet WHERE a.idprojet <> b.idprojet AND NOT EXISTS (SELECT 1 FROM anc WHERE (anc.depart = a.idprojet AND anc.ancetre = b.idprojet) OR (anc.depart = b.idprojet AND anc.ancetre = a.idprojet))
UNION ALL
SELECT '1' AS regle, 'lien_doc_uopt' AS nom_table, a.numdoc || ' ↔ ' || b.numuopt AS enregistrement, 'Entités liées rattachées à des projets différents, sans lien de parenté (' || pa.numprojet || ' / ' || pb.numprojet || ')' AS message FROM lien_doc_uopt k JOIN raster a ON a.iddoc = k.iddoc JOIN uo_point b ON b.iduopt = k.iduopt JOIN projet pa ON pa.idprojet = a.idprojet JOIN projet pb ON pb.idprojet = b.idprojet WHERE a.idprojet <> b.idprojet AND NOT EXISTS (SELECT 1 FROM anc WHERE (anc.depart = a.idprojet AND anc.ancetre = b.idprojet) OR (anc.depart = b.idprojet AND anc.ancetre = a.idprojet))
UNION ALL
SELECT '1' AS regle, 'lien_uopoly_urpoly' AS nom_table, a.numuopoly || ' ↔ ' || b.numurpoly AS enregistrement, 'Entités liées rattachées à des projets différents, sans lien de parenté (' || pa.numprojet || ' / ' || pb.numprojet || ')' AS message FROM lien_uopoly_urpoly k JOIN uo_poly a ON a.iduopoly = k.iduopoly JOIN ur_poly b ON b.idurpoly = k.idurpoly JOIN projet pa ON pa.idprojet = a.idprojet JOIN projet pb ON pb.idprojet = b.idprojet WHERE a.idprojet <> b.idprojet AND NOT EXISTS (SELECT 1 FROM anc WHERE (anc.depart = a.idprojet AND anc.ancetre = b.idprojet) OR (anc.depart = b.idprojet AND anc.ancetre = a.idprojet))
UNION ALL
SELECT '1' AS regle, 'lien_uopoly_udpoly' AS nom_table, a.numuopoly || ' ↔ ' || b.numudpoly AS enregistrement, 'Entités liées rattachées à des projets différents, sans lien de parenté (' || pa.numprojet || ' / ' || pb.numprojet || ')' AS message FROM lien_uopoly_udpoly k JOIN uo_poly a ON a.iduopoly = k.iduopoly JOIN ud_poly b ON b.idudpoly = k.idudpoly JOIN projet pa ON pa.idprojet = a.idprojet JOIN projet pb ON pb.idprojet = b.idprojet WHERE a.idprojet <> b.idprojet AND NOT EXISTS (SELECT 1 FROM anc WHERE (anc.depart = a.idprojet AND anc.ancetre = b.idprojet) OR (anc.depart = b.idprojet AND anc.ancetre = a.idprojet))
UNION ALL
SELECT '1' AS regle, 'lien_urpoly_udpoly' AS nom_table, a.numurpoly || ' ↔ ' || b.numudpoly AS enregistrement, 'Entités liées rattachées à des projets différents, sans lien de parenté (' || pa.numprojet || ' / ' || pb.numprojet || ')' AS message FROM lien_urpoly_udpoly k JOIN ur_poly a ON a.idurpoly = k.idurpoly JOIN ud_poly b ON b.idudpoly = k.idudpoly JOIN projet pa ON pa.idprojet = a.idprojet JOIN projet pb ON pb.idprojet = b.idprojet WHERE a.idprojet <> b.idprojet AND NOT EXISTS (SELECT 1 FROM anc WHERE (anc.depart = a.idprojet AND anc.ancetre = b.idprojet) OR (anc.depart = b.idprojet AND anc.ancetre = a.idprojet))
UNION ALL
SELECT '1' AS regle, 'lien_uopoly_udlgn' AS nom_table, a.numuopoly || ' ↔ ' || b.numudlgn AS enregistrement, 'Entités liées rattachées à des projets différents, sans lien de parenté (' || pa.numprojet || ' / ' || pb.numprojet || ')' AS message FROM lien_uopoly_udlgn k JOIN uo_poly a ON a.iduopoly = k.iduopoly JOIN ud_ligne b ON b.idudlgn = k.idudlgn JOIN projet pa ON pa.idprojet = a.idprojet JOIN projet pb ON pb.idprojet = b.idprojet WHERE a.idprojet <> b.idprojet AND NOT EXISTS (SELECT 1 FROM anc WHERE (anc.depart = a.idprojet AND anc.ancetre = b.idprojet) OR (anc.depart = b.idprojet AND anc.ancetre = a.idprojet))
UNION ALL
SELECT '1' AS regle, 'lien_urpoly_udlgn' AS nom_table, a.numurpoly || ' ↔ ' || b.numudlgn AS enregistrement, 'Entités liées rattachées à des projets différents, sans lien de parenté (' || pa.numprojet || ' / ' || pb.numprojet || ')' AS message FROM lien_urpoly_udlgn k JOIN ur_poly a ON a.idurpoly = k.idurpoly JOIN ud_ligne b ON b.idudlgn = k.idudlgn JOIN projet pa ON pa.idprojet = a.idprojet JOIN projet pb ON pb.idprojet = b.idprojet WHERE a.idprojet <> b.idprojet AND NOT EXISTS (SELECT 1 FROM anc WHERE (anc.depart = a.idprojet AND anc.ancetre = b.idprojet) OR (anc.depart = b.idprojet AND anc.ancetre = a.idprojet))
UNION ALL
SELECT '2' AS regle, 'raster' AS nom_table, numdoc AS enregistrement, 'Emprise de raster liée à aucune UO' AS message FROM raster r WHERE NOT EXISTS (SELECT 1 FROM lien_doc_uopoly k WHERE k.iddoc = r.iddoc) AND NOT EXISTS (SELECT 1 FROM lien_doc_uopt k WHERE k.iddoc = r.iddoc)
UNION ALL
SELECT '3' AS regle, 'ur_poly' AS nom_table, numurpoly AS enregistrement, 'UR liée à aucune UO poly' AS message FROM ur_poly u WHERE NOT EXISTS (SELECT 1 FROM lien_uopoly_urpoly k WHERE k.idurpoly = u.idurpoly)
UNION ALL
SELECT '4' AS regle, 'ud_poly' AS nom_table, numudpoly AS enregistrement, 'UD liée à aucune UO poly ni UR poly' AS message FROM ud_poly u WHERE NOT EXISTS (SELECT 1 FROM lien_uopoly_udpoly k WHERE k.idudpoly = u.idudpoly) AND NOT EXISTS (SELECT 1 FROM lien_urpoly_udpoly k WHERE k.idudpoly = u.idudpoly)
UNION ALL
SELECT '4' AS regle, 'ud_ligne' AS nom_table, numudlgn AS enregistrement, 'UD liée à aucune UO poly ni UR poly' AS message FROM ud_ligne u WHERE NOT EXISTS (SELECT 1 FROM lien_uopoly_udlgn k WHERE k.idudlgn = u.idudlgn) AND NOT EXISTS (SELECT 1 FROM lien_urpoly_udlgn k WHERE k.idudlgn = u.idudlgn)
UNION ALL
SELECT '5' AS regle, 'projet' AS nom_table, p.numprojet AS enregistrement, 'Boucle dans l''arborescence des projets' AS message FROM projet p WHERE p.idprojet IN (SELECT depart FROM anc WHERE ancetre = depart)
UNION ALL
SELECT '1-1' AS regle, 'projet' AS nom_table, numprojet AS enregistrement, 'Projet sans fiche de métadonnées' AS message FROM projet p WHERE NOT EXISTS (SELECT 1 FROM metadonnees m WHERE m.idprojet = p.idprojet)
)
SELECT row_number() OVER () AS fid, CAST(regle AS TEXT) AS regle, CAST(nom_table AS TEXT) AS nom_table,
       CAST(enregistrement AS TEXT) AS enregistrement, CAST(message AS TEXT) AS message FROM toutes;
```

#### `v_uri_manquantes`

```sql
CREATE VIEW v_uri_manquantes AS
SELECT row_number() OVER () AS fid, CAST(referentiel AS TEXT) AS referentiel, CAST(contexte AS TEXT) AS contexte, CAST(valeur AS TEXT) AS valeur FROM (
  SELECT 'concept' AS referentiel, nom_table || '.' || nom_colonne || coalesce(' (' || type_entite || ')', '') AS contexte, label AS valeur FROM concept WHERE uri IS NULL
  UNION ALL
  SELECT 'personne', typpersonne, nom FROM personne WHERE uri IS NULL);
```

