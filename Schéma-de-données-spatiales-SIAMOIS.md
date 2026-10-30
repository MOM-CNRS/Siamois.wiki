# Schéma de données spatiales SIAMOIS

**Auteur : Quentin Verriez (UMR 6249 Chrono-environnement, Tempus)**

## Sommaire

1. [Objectif et cahier des charges](#1-objectif-et-cahier-des-charges)
2. [Principe hiérarchique : projets et entités](#2-principe-hiérarchique--projets-et-entités)
3. [Vue d'ensemble](#3-vue-densemble)
4. [Conventions communes](#4-conventions-communes)
5. [Documentation](#5-documentation) : Projet, Métadonnées, Concept, Personne, Raster
6. [Unités techniques (UT)](#6-unités-techniques-ut) : UT poly, UT ligne, UT point
7. [Unités d'observation (UO)](#7-unités-dobservation-uo) : UO poly, UO point
8. [Unités restituées (UR)](#8-unités-restituées-ur) : UR poly
9. [Unités de détail (UD)](#9-unités-de-détail-ud) : UD ligne, UD poly
10. [Tables de liaison](#10-tables-de-liaison)
11. [Règles de contrôle](#11-règles-de-contrôle)

---

## 1. Objectif et cahier des charges

**Objectif** : construire un schéma de données interopérable pour la gestion des données spatiales dans SIAMOIS.

**Cahier des charges**

1. Interopérabilité entre les formats SQL (SpatiaLite, PostgreSQL/PostGIS), avec le GeoPackage comme format de fichier d'échange.
2. Enregistrer l'ensemble de la chaîne opératoire : implantation des projets, levé des vestiges et interprétations.

**Principes**

- **Un format d'échange, pas un SIG** : les attributs listés sont essentiels, mais pas exclusifs. L'utilisateur peut ajouter ses propres champs.
- **Synthèse des pratiques** des participants du projet (Caviar/Inrap, Chartres Métropole, Archéologie Alsace…).
- **Compatibilité Shapefile** : une table par type de géométrie (polygones, lignes et points séparés).

### Périmètre du modèle

Ce modèle est un **modèle de saisie des entités spatiales**, pas un système de gestion. Il enregistre les entités géoréférencées, leur rattachement aux projets, leur description et les liens nécessaires à leur saisie spatiale (restitutions, détails, illustration par les rasters).

Il n'a pas vocation à enregistrer les relations entre unités d'enregistrement, par exemple entre un Fait et les US qui le composent, ou entre un isolat et l'US qui le contient. Ces relations, comme l'ensemble du système d'information, sont gérées par SIAMOIS.

### Simplicité

Le modèle doit rester complet, mais exploitable par un utilisateur humain non expert. Ce principe guide plusieurs choix :

- des noms de champs explicites, même longs, plutôt que des abréviations ;
- des valeurs lisibles (termes, noms) plutôt que des identifiants numériques, avec des référentiels liés par la valeur (cf. [§4.1](#41-vocabulaire-contrôlé-et-référentiels)) ;
- des valeurs multiples dans un seul champ, séparées par des virgules, plutôt que des tables supplémentaires ;
- un nombre de tables limité, pour que le modèle puisse être lu, et en partie rempli, dans un tableur.

Quand une solution plus rigoureuse rendrait le modèle plus complexe, la simplicité est privilégiée. Les implémentations peuvent compenser ce choix par des aides à la saisie et des contrôles.

### Le modèle et ses implémentations

Le modèle de données est distinct des outils qui l'exploitent (GeoPackage, projet QGIS, plugin, tableur, base de données…).

- **Le modèle** décrit les tables, les champs, les relations et les règles. Il doit rester le plus simple et le plus intelligible possible pour un utilisateur humain, et le plus interopérable possible avec les machines. Il ne dépend d'aucun logiciel.
- **Les implémentations** (front-ends) exploitent le modèle en fonction d'un objectif défini : synchronisation avec SIAMOIS ou un programme équivalent, exploitation spécifique et poussée des données spatiales, ou toute autre finalité. Elles peuvent ajouter des fonctionnalités (formulaires, listes de valeurs, contrôles, automatisations) sans modifier le modèle.

Ce modèle est développé pour la synchronisation avec SIAMOIS. Il sera accompagné d'un GeoPackage préformaté et, à terme, d'un plugin QGIS. Ce plugin permettra d'opérer simplement la synchronisation avec SIAMOIS et d'assurer le bon enregistrement et la bonne gestion des données. Les utilisateurs restent libres de développer d'autres solutions.

### Contraintes du format GeoPackage

L'implémentation de référence du modèle est un GeoPackage, c'est-à-dire une base SQLite normalisée par l'OGC. Ce format impose plusieurs règles, dont le modèle tient compte :

- **une clé primaire entière par table** : chaque table a une clé primaire formée d'un seul champ entier, que QGIS utilise aussi pour modifier les données. C'est le cas de toutes les tables du modèle, y compris les référentiels (`idconcept`, `idpersonne`) et les tables de liaison (`idlien`), dont le couple de clés étrangères est par ailleurs unique ;
- **une seule colonne de géométrie par table**, d'un type déclaré (polygone, ligne ou point) : d'où une table par type de géométrie ;
- **un système de coordonnées déclaré pour chaque table géographique**, dans les tables internes du GeoPackage. Le champ `epsg` des métadonnées le rappelle pour l'utilisateur et pour les échanges ;
- **des types de champs limités** : entier (`integer`), réel, texte (`text`), date, booléen et géométrie. Le modèle n'utilise donc pas de types plus élaborés (listes, tableaux…), ce qui explique notamment les valeurs multiples séparées par des virgules ;
- **des contraintes appliquées par le logiciel** : les clés étrangères, l'unicité et les valeurs obligatoires sont inscrites dans la base, mais les clés étrangères ne sont vérifiées que si le logiciel qui écrit les données active ce contrôle. Les règles plus complexes (cf. [§11](#11-règles-de-contrôle)) sont assurées par des vues de contrôle ou par le plugin QGIS.

---

## 2. Principe hiérarchique : projets et entités

Le modèle sert à gérer des données spatiales destinées à être synchronisées avec SIAMOIS via son API. Il suit un principe hiérarchique, appliqué systématiquement :

1. Un projet peut appartenir à un autre projet.
2. Une entité n'est liée qu'à un seul projet.
3. Le projet parent peut éventuellement contenir les entités de tous ses projets enfants.

Un **projet** correspond au sens entendu dans Siamois, soit une activité archéologique portant sur un objectif scientifique défini, menée sur une période donnée. L'objectif de ce schéma étant la production et la gestion de données géoréférencées, il ajoute au projet la notion d'emprise spatiale.
Une **entité** correspond à toutes les autres éléments géoréférencés pouvant être rattachés à une forme vectorielle : les Unités Techniques (UT), les Unités d'Observation (UO), les Unités Restituées (UR), les Unités de Détail (UD) et les emprises de rasters. La correspondance avec le modèle de Siamois est présenté dans la vue d'ensemble (cf. [§3](#3-vue-densemble)) 

Un jeu de données (par exemple un GeoPackage) peut donc contenir plusieurs projets, mais chaque entité n'y est rattachée qu'à un seul d'entre eux.

### Traduction dans le modèle

| Principe                                              | Traduction                                                                                                                                                                                 |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1. Un projet peut appartenir à un autre               | Champ `idprojet_parent` dans `projet`, qui pointe vers le projet parent. Il est vide pour un projet racine.                                                                                |
| 2. Une entité n'est liée qu'à un projet               | Champ `idprojet` obligatoire dans toutes les tables d'entités : `raster`, `ut_poly`, `ut_ligne`, `ut_point`, `uo_poly`, `uo_point`, `ur_poly`, `ud_ligne`, `ud_poly`. |
| 3. Le parent peut contenir les entités de ses enfants | Pas de champ supplémentaire : les entités d'un projet parent s'obtiennent en parcourant l'arborescence des projets (requête récursive sur `idprojet_parent`).                              |

### Justification : un lien direct au projet pour toutes les entités

Les UR, les UD et les emprises de rasters dépendent d'autres entités (les UO, et les UR pour les UD). Leur projet aurait pu être déduit de ces entités. Le choix retenu est de rattacher **directement** chaque entité à un projet :

- le rattachement au projet ne dépend pas des autres entités : on peut rattacher une entité à un projet sans passer par les entités dont elle dépend, mais on ne peut pas déclarer d'entité sans la rattacher à un projet ;
- on filtre ainsi facilement par projet, dans QGIS comme en SQL : un filtre sur `idprojet` suffit, quelle que soit la table ;
- en contrepartie, le projet est saisi à deux endroits (sur l'entité et sur les entités dont elle dépend) : une règle de contrôle vérifie qu'il est le même (cf. [§11](#11-règles-de-contrôle)).

---

## 3. Vue d'ensemble

| Famille                   | Table         | Géométrie | Correspondance SIAMOIS | Rôle                                                                                           |
| ------------------------- | ------------- | --------- | ---------------------- | ---------------------------------------------------------------------------------------------- |
| Documentation             | `projet`      | polygone  | Projet                 | Projet SIAMOIS et son emprise spatiale                                                         |
| Documentation             | `metadonnees` | aucune    | Document               | Métadonnées documentaires et spatiales du jeu de données                                       |
| Documentation             | `concept`     | aucune    | —                      | Vocabulaire : correspondance entre les termes saisis et leurs URI                              |
| Documentation             | `personne`    | aucune    | —                      | Référentiel des personnes et organismes cités dans les autres tables                           |
| Documentation             | `raster`      | polygone  | Document               | Emprises des images matricielles géoréférencées                                                |
| Unités techniques (UT)    | `ut_poly`     | polygone  | Unité d'enregistrement | Emprise, apport ou un enlèvement de matière déterminé par un choix technique ou méthodologique |
| Unités techniques (UT)    | `ut_ligne`    | ligne     | Unité d'enregistrement | Axes de coupe                                                                                  |
| Unités techniques (UT)    | `ut_point`    | point     | Unité d'enregistrement | Points techniques (cibles, altimétrie, logs…)                                                  |
| Unités d'observation (UO) | `uo_poly`     | polygone  | Unité d'enregistrement | Vestiges observés (US, Faits…)                                                                 |
| Unités d'observation (UO) | `uo_point`    | point     | Mobilier               | Isolats, prélèvements                                                                          |
| Unités restituées (UR)    | `ur_poly`     | polygone  | Unité d'enregistrement | Restitutions / interprétations de plan                                                         |
| Unités de détail (UD)     | `ud_poly`     | polygone  | Unité d'enregistrement | Détails surfaciques (emprise de pierres, de mobilier…)                                         |
| Unités de détail (UD)     | `ud_ligne`    | ligne     | Unité d'enregistrement | Détails linéaires (détails internes d'éléments mobiliers…)                                     |

Abréviations de géométrie utilisées dans le schéma : **plg** = polygone, **pll** = polyligne, **pt** = point.

La colonne « Correspondance SIAMOIS » donne la valeur par défaut du champ `table_siamois`, modifiable enregistrement par enregistrement (cf. [§4.8](#48-correspondance-avec-le-modèle-siamois)).

Les tables de liaison (préfixe `lien_`) sont décrites au [§10](#10-tables-de-liaison).

### Diagramme (Mermaid)

#### Modèle relationnel simplifié

```mermaid
---
config:
    layout: elk
---
erDiagram
    direction lr
    CONCEPT
    PERSONNE
    PROJET |o--o{ PROJET : "contient"
    PROJET ||--|| METADONNEES : "documente"
    PROJET ||--o{ UT_POLY : "comprend"
    PROJET ||--o{ UT_LIGNE : "comprend"
    PROJET ||--o{ UT_POINT : "comprend"
    PROJET ||--o{ UO_POLY : "comprend"
    PROJET ||--o{ UO_POINT : "comprend"
    PROJET ||--o{ RASTER : "comprend"
    PROJET ||--o{ UR_POLY : "comprend"
    PROJET ||--o{ UD_POLY : "comprend"
    PROJET ||--o{ UD_LIGNE : "comprend"
    RASTER }o--o{ UO_POLY : "illustre"
    RASTER }o--o{ UO_POINT : "illustre"
    UO_POLY }|--o{ UR_POLY : "restitue"
    UO_POLY }o--o{ UD_POLY : "détaille"
    UR_POLY }o--o{ UD_POLY : "détaille"
    UO_POLY }o--o{ UD_LIGNE : "détaille"
    UR_POLY }o--o{ UD_LIGNE : "détaille"
```

#### Modèle relationnel complet

```mermaid
---
config:
    layout: elk
---
erDiagram
    METADONNEES {
        integer idmeta PK
        integer idprojet FK "UNIQUE (relation 1-1)"
        text table_siamois
        text dc_title
        text dc_creator
        text dc_subject
        text dc_descri
        text dc_publish
        text dc_date
        text dc_type
        text dc_format
        text dc_id
        text dc_source
        text dc_lang
        text dc_relation
        text dc_coverage
        text dc_right
        integer epsg
        text alti
        text geoid
        text autsaisie
        date datesaisie
        text com
    }
    PROJET {
        integer idprojet PK
        integer idprojet_parent FK "NULL si projet racine"
        text numoa
        text numprojet
        text typprojet
        text table_siamois
        text ro
        text com
        text autsaisie
        date datesaisie
        geometry geom "polygone"
    }
    RASTER {
        integer iddoc PK
        integer idprojet FK "NOT NULL"
        text numdoc
        text typdoc
        text table_siamois
        text lien
        text com
        text autsaisie
        date datesaisie
        geometry geom "polygone"
    }
    UT_POLY {
        integer idutpoly PK
        integer idprojet FK "NOT NULL"
        text numutpoly
        text typutpoly
        text table_siamois
        text com
        text autsaisie
        date datesaisie
        geometry geom "polygone"
        text metacquis
    }
    UT_LIGNE {
        integer idutlgn PK
        integer idprojet FK "NOT NULL"
        text numutlgn
        text typutlgn
        text table_siamois
        text com
        text autsaisie
        date datesaisie
        geometry geom "ligne"
        text metacquis
    }
    UT_POINT {
        integer idutpt PK
        integer idprojet FK "NOT NULL"
        text numutpt
        text typutpt
        text table_siamois
        text com
        text autsaisie
        date datesaisie
        geometry geom "point"
        text metacquis
    }
    UO_POLY {
        integer iduopoly PK
        integer idprojet FK "NOT NULL"
        text numuopoly
        text typuopoly
        text table_siamois
        text interpret
        integer datedebut
        integer datefin
        text com
        text autsaisie
        date datesaisie
        geometry geom "polygone"
        text metacquis
    }
    UO_POINT {
        integer iduopt PK
        integer idprojet FK "NOT NULL"
        text numuopt
        text typuopt
        text table_siamois
        text interpret
        integer datedebut
        integer datefin
        text com
        text autsaisie
        date datesaisie
        geometry geom "point"
        text metacquis
    }
    UR_POLY {
        integer idurpoly PK
        integer idprojet FK "NOT NULL"
        text numurpoly
        text typurpoly
        text table_siamois
        text interpret
        integer datedebut
        integer datefin
        text com
        text autsaisie
        date datesaisie
        geometry geom "polygone"
        text metacquis
    }
    UD_LIGNE {
        integer idudlgn PK
        integer idprojet FK "NOT NULL"
        text numudlgn
        text typudlgn
        text table_siamois
        text com
        text autsaisie
        date datesaisie
        geometry geom "ligne"
    }
    UD_POLY {
        integer idudpoly PK
        integer idprojet FK "NOT NULL"
        text numudpoly
        text typudpoly
        text table_siamois
        text com
        text autsaisie
        date datesaisie
        geometry geom "polygone"
    }
    LIEN_DOC_UOPOLY {
        integer idlien PK
        integer iddoc FK "UNIQUE (iddoc, iduopoly)"
        integer iduopoly FK
        text autsaisie
        date datesaisie
    }
    LIEN_DOC_UOPT {
        integer idlien PK
        integer iddoc FK "UNIQUE (iddoc, iduopt)"
        integer iduopt FK
        text autsaisie
        date datesaisie
    }
    LIEN_UOPOLY_URPOLY {
        integer idlien PK
        integer iduopoly FK "UNIQUE (iduopoly, idurpoly)"
        integer idurpoly FK
        text autsaisie
        date datesaisie
    }
    LIEN_UOPOLY_UDPOLY {
        integer idlien PK
        integer iduopoly FK "UNIQUE (iduopoly, idudpoly)"
        integer idudpoly FK
        text autsaisie
        date datesaisie
    }
    LIEN_URPOLY_UDPOLY {
        integer idlien PK
        integer idurpoly FK "UNIQUE (idurpoly, idudpoly)"
        integer idudpoly FK
        text autsaisie
        date datesaisie
    }
    LIEN_UOPOLY_UDLGN {
        integer idlien PK
        integer iduopoly FK "UNIQUE (iduopoly, idudlgn)"
        integer idudlgn FK
        text autsaisie
        date datesaisie
    }
    LIEN_URPOLY_UDLGN {
        integer idlien PK
        integer idurpoly FK "UNIQUE (idurpoly, idudlgn)"
        integer idudlgn FK
        text autsaisie
        date datesaisie
    }
    CONCEPT {
        integer idconcept PK
        text nom_table
        text type_entite
        text nom_colonne
        text label
        text uri
        text autsaisie
        date datesaisie
    }
    PERSONNE {
        integer idpersonne PK
        text nom "UNIQUE"
        text typpersonne
        text uri
        text autsaisie
        date datesaisie
    }
    PROJET |o--o{ PROJET : "contient (idprojet_parent)"
    PROJET ||--|| METADONNEES : "documente (idprojet)"
    PROJET ||--o{ RASTER : "idprojet"
    PROJET ||--o{ UT_POLY : "idprojet"
    PROJET ||--o{ UT_LIGNE : "idprojet"
    PROJET ||--o{ UT_POINT : "idprojet"
    PROJET ||--o{ UO_POLY : "idprojet"
    PROJET ||--o{ UO_POINT : "idprojet"
    PROJET ||--o{ UR_POLY : "idprojet"
    PROJET ||--o{ UD_POLY : "idprojet"
    PROJET ||--o{ UD_LIGNE : "idprojet"
    RASTER ||--o{ LIEN_DOC_UOPOLY : "iddoc"
    UO_POLY ||--o{ LIEN_DOC_UOPOLY : "iduopoly"
    RASTER ||--o{ LIEN_DOC_UOPT : "iddoc"
    UO_POINT ||--o{ LIEN_DOC_UOPT : "iduopt"
    UO_POLY ||--o{ LIEN_UOPOLY_URPOLY : "iduopoly"
    UR_POLY ||--|{ LIEN_UOPOLY_URPOLY : "idurpoly"
    UO_POLY ||--o{ LIEN_UOPOLY_UDPOLY : "iduopoly"
    UD_POLY ||--o{ LIEN_UOPOLY_UDPOLY : "idudpoly"
    UR_POLY ||--o{ LIEN_URPOLY_UDPOLY : "idurpoly"
    UD_POLY ||--o{ LIEN_URPOLY_UDPOLY : "idudpoly"
    UO_POLY ||--o{ LIEN_UOPOLY_UDLGN : "iduopoly"
    UD_LIGNE ||--o{ LIEN_UOPOLY_UDLGN : "idudlgn"
    UR_POLY ||--o{ LIEN_URPOLY_UDLGN : "idurpoly"
    UD_LIGNE ||--o{ LIEN_URPOLY_UDLGN : "idudlgn"
```

---

## 4. Conventions communes

En plus des champs spécifiques à chaque table, le schéma repose sur des familles de champs qui se répètent d'une table à l'autre.

### 4.1 Vocabulaire contrôlé et référentiels

Conformément au principe de SIAMOIS, le vocabulaire est géré dans des thésaurus et des référentiels dédiés (par exemple une instance Opentheso). Dans ce modèle, les champs de vocabulaire contiennent **uniquement le terme ou le nom**, en texte. Le lien entre chaque valeur et son URI pérenne est porté par deux tables :

- la table `concept` pour le vocabulaire (cf. [§5.3](#53-concept)) ;
- la table `personne` pour les personnes et les organismes (cf. [§5.4](#54-personne)).

Ces deux tables fonctionnent comme des **référentiels** : on y choisit les valeurs à saisir, et on les complète quand une valeur manque. Le lien se fait par la valeur elle-même, sans clé étrangère. Ce choix répond à deux besoins :

- **données vivantes** : une valeur n'est saisie qu'à un seul endroit, dans l'enregistrement. Son URI se modifie une seule fois, dans le référentiel, sans risque de désaccord entre deux colonnes ;
- **lisibilité et souplesse** : un enregistrement reste compréhensible sans le référentiel, dans un SIG, un tableur ou un export. La saisie libre reste possible, et aucune jointure n'est nécessaire pour lire les données.

En contrepartie, le lien n'est pas garanti par la base : une valeur absente du référentiel est acceptée, mais signalée. Une valeur modifiée dans le référentiel (par exemple un changement de nom) doit aussi être modifiée dans les enregistrements qui la citent.

Les référentiels peuvent être utilisés de deux manières :

- on saisit d'abord les valeurs dans les enregistrements, puis on complète les URI dans le référentiel ;
- ou on remplit d'abord le référentiel, et il sert de liste de valeurs (par exemple des menus déroulants) pour chaque champ.

Règles :

- un champ à plusieurs valeurs les sépare par des virgules. Chaque valeur correspond alors à une ligne du référentiel, et une valeur ne doit pas contenir de virgule ;
- une valeur absente du référentiel n'est pas bloquée (saisie libre), mais elle est signalée (cf. [§11](#11-règles-de-contrôle)).

**Champs à plusieurs valeurs** : `dc_subject`, `dc_coverage` et tous les champs désignant des personnes ou des organismes (`autsaisie`, `ro`, `dc_creator`, `dc_publish`). La même convention s'applique à `dc_source` et `dc_relation`, qui peuvent citer plusieurs ressources (URI séparées par des virgules), sans passer par un référentiel.

Le choix d'un champ unique, aux valeurs séparées par des virgules, plutôt que d'une table complémentaire (une ligne par valeur) découle du principe de simplicité du modèle (cf. [§1](#1-objectif-et-cahier-des-charges)) : un champ reste une seule cellule, lisible et modifiable par un humain, y compris dans un tableur, et le nombre de tables reste limité. Ce n'est pas la solution la plus rigoureuse : les valeurs ne peuvent être contrôlées qu'une à une, après la saisie. Les implémentations peuvent compenser cette limite (aide à la saisie, contrôles).

Champs concernés :

| Référentiel | Source | Champs |
|---|---|---|
| `concept` | Thésaurus de SIAMOIS (Opentheso) | `typ…` (toutes les tables), `interpret`, `metacquis` |
| `concept` | Modèle de SIAMOIS | `table_siamois` (toutes les tables, sauf les tables de liaison et les référentiels) |
| `concept` | Vocabulaires externes normalisés | `dc_subject` (PACTOLS), `dc_type` (DCMI Type), `dc_format` (types MIME, IANA), `dc_lang` (ISO 639-3), `dc_right` (licences), `dc_coverage` (GeoNames, PeriodO), `alti` et `geoid` (registres EPSG, IGN) |
| `personne` | Référentiels de personnes et d'organismes (SIAMOIS, ORCID, IdRef, ROR…) | `autsaisie` (toutes les tables, y compris les tables de liaison), `ro`, `dc_creator`, `dc_publish` |

Le champ `epsg` reste un code numérique (`integer`) : le système de coordonnées est déjà déclaré par les formats spatiaux (GeoPackage, PostGIS…).

### 4.2 Triplet d'identification

Chaque table possède trois champs construits sur le même modèle, suffixés par l'abréviation de la table. Le type est issu d'un vocabulaire contrôlé (cf. [§4.1](#41-vocabulaire-contrôlé-et-référentiels)) :

| Préfixe | Type | Rôle | Exemple (table `ut_poly`) |
|---|---|---|---|
| `id…` | integer | Clé primaire technique, générée automatiquement, sans signification métier | `idutpoly` = `12` |
| `num…` | text | Numéro d'enregistrement « métier », tel qu'utilisé par l'équipe | `numutpoly` = `TR03` |
| `typ…` | text | Type de l'entité, issu d'un vocabulaire contrôlé | `typutpoly` = `tranchée` |

### 4.3 Rattachement au projet

Présent dans toutes les tables d'entités (UT, UO, UR, UD, emprises de rasters), conformément au principe hiérarchique (cf. [§2](#2-principe-hiérarchique--projets-et-entités)) :

| Champ | Type | Obligatoire | Description | Exemples |
|---|---|---|---|---|
| `idprojet` | integer | oui | Clé étrangère vers le projet de rattachement (`projet.idprojet`). Une entité n'appartient qu'à un seul projet. | `1` |

### 4.4 Champs de traçabilité

Présents dans toutes les tables, y compris les tables de liaison :

| Champ | Type | Obligatoire | Description | Exemples |
|---|---|---|---|---|
| `com` | text | non | Commentaire libre | `Limite sud incertaine, perturbée par un réseau moderne` |
| `autsaisie` | text | oui | Auteur(s) de la saisie (personnes qui ont créé l'enregistrement) | `Quentin Verriez` ; `Quentin Verriez, Marie Dupont` |
| `datesaisie` | date | oui | Date de la saisie, au format ISO 8601 (AAAA-MM-JJ) | `2026-10-07` |

### 4.5 Géométrie

| Champ  | Type     | Obligatoire | Description                                                                                                                                     | Exemples          |
| ------ | -------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| `geom` | geometry | non         | Géométrie de l'entité. Le type (polygone, ligne, point) est fixé par la table. Le système de coordonnées est renseigné dans `metadonnees.epsg`. | Voir chaque table |

Le champ `geom` est facultatif : une entité peut être enregistrée avant d'être levée ou vectorisée.

### 4.6 Méthode d'acquisition

Présent dans les UT, les UO et les UR :

| Champ | Type | Obligatoire | Description | Exemples |
|---|---|---|---|---|
| `metacquis` | text | non | Méthode d'acquisition de la donnée spatiale | `GNSS RTK` ; `GNSS post-traité` ; `tachéomètre` ; `vectorisation photogrammétrique` ; `système local (carroyage)` |

### 4.7 Chronologie

Présents dans les UO et les UR :

| Champ | Type | Obligatoire | Description | Exemples |
|---|---|---|---|---|
| `datedebut` | integer | non | Borne chronologique absolue inférieure (année ; négative avant notre ère) | `-50` ; `1150` |
| `datefin` | integer | non | Borne chronologique absolue supérieure (année ; négative avant notre ère) | `150` ; `1300` |

### 4.8 Correspondance avec le modèle SIAMOIS

Présent dans toutes les tables, sauf les tables de liaison et les référentiels (`concept`, `personne`). Ce champ indique, pour chaque enregistrement, la table du modèle SIAMOIS à laquelle il correspond. La correspondance n'est pas figée par table : elle peut varier d'un enregistrement à l'autre (par exemple, une UO point peut correspondre à du mobilier ou à un autre type d'objet de SIAMOIS), ce qui garde le modèle flexible.

| Champ | Type | Obligatoire | Description | Exemples |
|---|---|---|---|---|
| `table_siamois` | text | oui | Table du modèle SIAMOIS correspondant à l'enregistrement | `Unité d'enregistrement` ; `Mobilier` ; `Document` |

La valeur par défaut de chaque table est la correspondance donnée dans la vue d'ensemble (cf. [§3](#3-vue-densemble)) :

| Table | Valeur par défaut |
|---|---|
| `projet` | `Projet` |
| `metadonnees`, `raster` | `Document` |
| `ut_poly`, `ut_ligne`, `ut_point` | `Unité d'enregistrement` |
| `uo_poly` | `Unité d'enregistrement` |
| `uo_point` | `Mobilier` |
| `ur_poly` | `Unité d'enregistrement` |
| `ud_poly`, `ud_ligne` | `Unité d'enregistrement` |

Les tables de liaison et les référentiels (`concept`, `personne`) n'ont pas ce champ : ils ne correspondent à aucun objet de SIAMOIS. Les premières portent les relations entre deux entités, les seconds le vocabulaire et les personnes.

---

## 5. Documentation

### 5.1 Projet

Projet au sens entendu dans SIAMOIS : une activité archéologique portant sur un objectif scientifique défini, menée sur une période donnée. Le schéma ajoute au projet la notion d'emprise spatiale (par exemple l'emprise prescrite ou autorisée d'une opération). Un projet peut appartenir à un projet parent.

**Géométrie attendue** : polygone (plg)

| Champ             | Type                | Oblig. | Description                                                                             | Exemples                                                                                                                                                                                                                                                    |
| ----------------- | ------------------- | ------ | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `idprojet`        | integer             | oui    | Clé primaire                                                                            | `1`                                                                                                                                                                                                                                                         |
| `idprojet_parent` | integer             | non    | Clé étrangère vers le projet parent ; vide pour un projet racine                        | `NULL` ; `1`                                                                                                                                                                                                                                                |
| `numoa`           | text                | non    | Numéro d'opération attribué par une autorité administrative (SRA)                       | n° d'opération Patriarche ; n° d'arrêté de prescription                                                                                                                                                                                                     |
| `numprojet`       | text                | oui    | Numéro « métier » du projet ou de l'institution                                         | `CH-2026-014` ; `F12345`                                                                                                                                                                                                                                    |
| `typprojet`       | text                | oui    | Type du projet                                                                          | `diagnostic` ; `fouille préventive` ; `évaluation` ; `prospection` ; `fouille bâti` ; `diagnostic bâti` ; `découverte fortuite` ; `fouille programmée` ; `sauvetage` ; `sondage` ; `gisement` ; `surveillance` ; `étude documentaire` ; `étude géophysique` |
| `table_siamois`   | text                | oui    | Table du modèle SIAMOIS correspondant à l'enregistrement (valeur par défaut : `Projet`) | `Projet`                                                                                                                                                                                                                                                    |
| `ro`              | text                | oui    | Responsable(s) scientifique(s) du projet                                                | `Marie Dupont` ; `Marie Dupont, Jean Martin`                                                                                                                                                                                                                |
| `com`             | text                | non    | Commentaire libre                                                                       | `Emprise réduite après modification du projet d'aménagement`                                                                                                                                                                                                |
| `autsaisie`       | text                | oui    | Auteur(s) de la saisie                                                                  | `Marie Dupont`                                                                                                                                                                                                                                              |
| `datesaisie`      | date                | oui    | Date de la saisie                                                                       | `2026-10-07`                                                                                                                                                                                                                                                |
| `geom`            | geometry (polygone) | non    | Géométrie du projet                                                                     | `POLYGON((587000 6814100, 587250 6814100, 587250 6814300, 587000 6814300, 587000 6814100))`                                                                                                                                                                 |

### 5.2 Métadonnées

Métadonnées documentaires et spatiales des données d'un projet. Chaque projet a une seule fiche de métadonnées. Les 15 éléments du **Dublin Core** (préfixe `dc_`) sont complétés par les informations de référence spatiale (`epsg`, `alti`, `geoid`).

**Géométrie attendue** : aucune (table attributaire)

| Champ           | Type    | Oblig. | Description                                                                                                                                              | Exemples                                                                                                                         |
| --------------- | ------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `idmeta`        | integer | oui    | Clé primaire                                                                                                                                             | `1`                                                                                                                              |
| `idprojet`      | integer | oui    | Clé étrangère vers le projet documenté (unique : une fiche par projet)                                                                                   | `1`                                                                                                                              |
| `table_siamois` | text    | oui    | Table du modèle SIAMOIS correspondant à l'enregistrement (valeur par défaut : `Document`)                                                                | `Document`                                                                                                                       |
| `dc_title`      | text    | oui    | Nom du jeu de données spatiales                                                                                                                          | `Données spatiales de la fouille de la rue des Écuyers, Chartres (2026)`                                                         |
| `dc_creator`    | text    | oui    | Nom de la personne, de l'organisation ou du service responsable de la création du contenu du jeu de données (une ou plusieurs valeurs)                   | `Direction de l'Archéologie de Chartres Métropole` ; `Marie Dupont`                                                              |
| `dc_subject`    | text    | oui    | Thème du contenu du jeu de données (mots-clés, expressions, codes de classification) (une ou plusieurs valeurs)                                          | `archéologie préventive, habitat, Antiquité`                                                                                     |
| `dc_descri`     | text    | oui    | Présentation du contenu du jeu de données (contexte et objectifs du projet)                                                                              | `Levés topographiques et vectorisation des vestiges de la fouille préventive menée en 2026 avant la construction d'un immeuble…` |
| `dc_publish`    | text    | oui    | Nom de la personne, de l'organisation ou du service responsable de la mise à disposition ou de la diffusion du jeu de données (une ou plusieurs valeurs) | `Inrap` ; `Archéologie Alsace`                                                                                                   |
| `dc_date`       | text    | oui    | Date de création ou de mise à disposition du jeu de données (ISO 8601 conseillé)                                                                         | `2026-10-07` ; `2026`                                                                                                            |
| `dc_type`       | text    | oui    | Type DCMI                                                                                                                                                | `Dataset` ; `Collection`                                                                                                         |
| `dc_format`     | text    | oui    | Type MIME du jeu de données                                                                                                                              | `application/geopackage+sqlite3` ; `application/x-shapefile`                                                                     |
| `dc_id`         | text    | non    | Référence univoque au jeu de données (URI)                                                                                                               | `https://doi.org/10.34847/nkl.xxxxxxxx`                                                                                          |
| `dc_source`     | text    | non    | Référence à une ou plusieurs ressources dont le jeu de données est dérivé (URI ; une ou plusieurs valeurs)                                               | URI du jeu de données brut d'une opération précédente, d'un levé topographique plus ancien, etc.                                 |
| `dc_lang`       | text    | oui    | Langue du contenu intellectuel du jeu de données                                                                                                         | `français`                                                                                                                       |
| `dc_relation`   | text    | non    | Référence à une ou plusieurs ressources apparentées (URI ; une ou plusieurs valeurs)                                                                     | URI du rapport d'opération ; URI du rapport d'opération, URI de l'archive des données brutes                                     |
| `dc_coverage`   | text    | oui    | Couverture spatio-temporelle du jeu de données (lieux et périodes) (une ou plusieurs valeurs)                                                            | `Chartres, Antiquité`                                                                                                            |
| `dc_right`      | text    | oui    | Informations sur les droits associés au jeu de données                                                                                                   | `Licence Ouverte 2.0` ; `CC BY 4.0`                                                                                              |
| `epsg`          | integer | oui    | Code EPSG du système de coordonnées de référence (ou grille de conversion) du jeu de données                                                             | `2154` (RGF93 / Lambert-93) ; `3948` (RGF93 / CC48) ; `4326` (WGS 84)                                                            |
| `alti`          | text    | oui    | Nom du système de référence altimétrique de référence utilisé par le jeu de données                                                                      | `NGF-IGN69` ; `NGF-IGN78`                                                                                                        |
| `geoid`         | text    | oui    | Nom de la surface de conversion altimétrique utilisée par le jeu de données                                                                              | `RAF20` ; `RAF18b` ; `aucune`                                                                                                    |
| `autsaisie`     | text    | oui    | Auteur(s) de la saisie                                                                                                                                   | `Quentin Verriez`                                                                                                                |
| `datesaisie`    | date    | oui    | Date de la saisie                                                                                                                                        | `2026-10-07`                                                                                                                     |
| `com`           | text    | non    | Commentaire libre                                                                                                                                        |                                                                                                                                  |

### 5.3 Concept

Table de vocabulaire. Elle fait le lien entre les termes saisis dans les champs de vocabulaire des autres tables et leurs URI pérennes dans les thésaurus (cf. [§4.1](#41-vocabulaire-contrôlé-et-référentiels)). Les personnes et les organismes sont gérés à part, dans la table `personne` (cf. [§5.4](#54-personne)).

La table `concept` n'est pas une entité : elle n'est rattachée à aucun projet (pas de champ `idprojet`), et son vocabulaire est commun à tout le jeu de données. Aucune autre table ne pointe vers elle par une clé étrangère : un terme est retrouvé par sa valeur, à partir de la table, de la colonne et du type d'entité.

La colonne `type_entite` permet de gérer les homonymes : dans SIAMOIS, un même champ peut être relié à des listes de vocabulaire différentes selon le type de l'entité. Une même valeur peut donc avoir des sens, et des URI, différents selon le type.

**Géométrie attendue** : aucune (table attributaire)

| Champ         | Type    | Oblig. | Description                                                                                                                 | Exemples                           |
| ------------- | ------- | ------ | --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| `idconcept`   | integer | oui    | Clé primaire technique ; elle n'est référencée par aucune autre table                                                       | `1`                                |
| `nom_table`   | text    | oui    | Table concernée                                                                                                             | `uo_poly`                          |
| `type_entite` | text    | non    | Type de l'entité (valeur du champ `typ…` de la table) pour lequel le terme est valable ; vide = valable pour tous les types | `Fait` ; vide                      |
| `nom_colonne` | text    | oui    | Colonne concernée                                                                                                           | `interpret`                        |
| `label`       | text    | oui    | Terme, tel qu'il est saisi dans la colonne concernée                                                                        | `fosse`                            |
| `uri`         | text    | non    | URI pérenne du concept dans le thésaurus ou le référentiel ; peut être complétée après la saisie                            | URI Opentheso du concept « fosse » |
| `autsaisie`   | text    | oui    | Auteur(s) de la saisie                                                                                                      | `Quentin Verriez`                  |
| `datesaisie`  | date    | oui    | Date de la saisie                                                                                                           | `2026-10-29`                       |

Le quadruplet `nom_table`, `type_entite`, `nom_colonne`, `label` est unique (cf. [§11](#11-règles-de-contrôle)).

Exemples de lignes :

| `nom_table` | `type_entite` | `nom_colonne` | `label` | `uri` |
|---|---|---|---|---|
| `uo_poly` | | `typuopoly` | `Fait` | URI du concept « Fait » |
| `uo_poly` | `Fait` | `interpret` | `fosse` | URI du concept « fosse » |
| `ut_poly` | | `metacquis` | `GNSS RTK` | URI du concept « GNSS RTK » |
| `uo_point` | `isolat` | `interpret` | `monnaie` | URI du concept « monnaie » |

### 5.4 Personne

Référentiel des personnes et des organismes cités dans les autres tables : auteurs de la saisie, responsables scientifiques, producteurs et diffuseurs des données (cf. [§4.1](#41-vocabulaire-contrôlé-et-référentiels)).

Contrairement à un terme de vocabulaire, une personne ou un organisme ne dépend d'aucun contexte : il est le même quelle que soit la table ou la colonne qui le cite. Chacun ne figure donc qu'une seule fois dans la table, sans précision de table ni de colonne.

Comme la table `concept`, la table `personne` n'est pas une entité : elle n'est rattachée à aucun projet, et elle est commune à tout le jeu de données. Aucune autre table ne pointe vers elle par une clé étrangère : une personne ou un organisme est retrouvé par son nom.

**Géométrie attendue** : aucune (table attributaire)

| Champ         | Type    | Oblig. | Description                                                                                  | Exemples                                   |
| ------------- | ------- | ------ | -------------------------------------------------------------------------------------------- | ------------------------------------------ |
| `idpersonne`  | integer | oui    | Clé primaire technique ; elle n'est référencée par aucune autre table                        | `1`                                        |
| `nom`         | text    | oui    | Nom, sous une forme unique : « Prénom Nom » pour une personne, nom complet pour un organisme | `Quentin Verriez` ; `Chrono-environnement` |
| `typpersonne` | text    | oui    | Personne ou organisme                                                                        | `personne` ; `organisme`                   |
| `uri`         | text    | non    | Identifiant pérenne (ORCID, IdRef, ROR…) ; peut être complété après la saisie                | `https://orcid.org/0000-…`                 |
| `autsaisie`   | text    | oui    | Auteur(s) de la saisie                                                                       | `Quentin Verriez`                          |
| `datesaisie`  | date    | oui    | Date de la saisie                                                                            | `2026-10-30`                               |

Le champ `nom` est unique (cf. [§11](#11-règles-de-contrôle)). Deux homonymes se distinguent dans le nom lui-même, par exemple `Marie Dupont (Inrap)`. Un nom ne doit pas contenir de virgule, puisque la virgule sépare les valeurs multiples.

### 5.5 Raster

Emprise des images matricielles (rasters) géoréférencées, produites et exploitées dans le cadre d'un projet. La table stocke l'emprise et le lien vers l'image, pas l'image elle-même.

L'emprise d'un raster est une entité : elle est rattachée à un projet et illustre au moins une UO (poly ou point), via les tables de liaison `lien_doc_uopoly` et `lien_doc_uopt`.

**Géométrie attendue** : polygone (plg)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `iddoc` | integer | oui | Clé primaire | `5` |
| `idprojet` | integer | oui | Clé étrangère vers le projet de rattachement | `1` |
| `numdoc` | text | oui | Numéro d'enregistrement « métier » du projet ou de l'institution | `DOC-0012` ; `MIN-25` |
| `typdoc` | text | oui | Type de document géoréférencé | `minute` ; `orthophotographie` ; `MNT` ; `géophysique` |
| `table_siamois` | text | oui | Table du modèle SIAMOIS correspondant à l'enregistrement (valeur par défaut : `Document`) | `Document` |
| `lien` | text | non | Lien hypertexte vers le document | `https://nakala.fr/…` ; `\\serveur\sig\raster\ortho_2026.tif` |
| `com` | text | non | Commentaire libre | `Orthophoto drone, résolution 2 cm` |
| `autsaisie` | text | oui | Auteur(s) de la saisie | `Quentin Verriez` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (polygone) | non | Géométrie de l'emprise couverte par le raster | `POLYGON((587100 6814200, 587180 6814200, 587180 6814260, 587100 6814260, 587100 6814200))` |

---

## 6. Unités techniques (UT)

Les unités techniques (UT) décrivent les interventions réalisées par l'équipe sur le terrain, indépendamment des vestiges archéologiques.

### 6.1 UT poly

Unité technique de surface réalisée dans le cadre d’un projet, définissant une emprise, un apport ou un enlèvement de matière déterminé par un choix technique ou méthodologique.

**Géométrie attendue** : polygone (plg)

| Champ           | Type                | Oblig. | Description                                                                                             | Exemples                                                                                                                                 |
| --------------- | ------------------- | ------ | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `idutpoly`      | integer             | oui    | Clé primaire                                                                                            | `12`                                                                                                                                     |
| `idprojet`      | integer             | oui    | Clé étrangère vers le projet de rattachement                                                            | `1`                                                                                                                                      |
| `numutpoly`     | text                | oui    | Numéro d'enregistrement « métier » du projet ou de l'institution                                        | `TR03` ; `SD12` ; `SECT-B`                                                                                                               |
| `typutpoly`     | text                | oui    | Type d'unité technique de surface                                                                       | `tranchée` ; `sondage` ; `sondage profond` ; `fenêtre` ; `décapage` ; `palier` ; `secteur` ; `carré` ; `passe` ; `rampe` ; `prospection` |
| `table_siamois` | text                | oui    | Table du modèle SIAMOIS correspondant à l'enregistrement (valeur par défaut : `Unité d'enregistrement`) | `Unité d'enregistrement`                                                                                                                 |
| `com`           | text                | non    | Commentaire libre                                                                                       | `Tranchée élargie au niveau du fait F12`                                                                                                 |
| `autsaisie`     | text                | oui    | Auteur(s) de la saisie                                                                                  | `Quentin Verriez`                                                                                                                        |
| `datesaisie`    | date                | oui    | Date de la saisie                                                                                       | `2026-10-07`                                                                                                                             |
| `geom`          | geometry (polygone) | non    | Géométrie de l'unité technique                                                                          | `POLYGON((587010 6814120, 587060 6814120, 587060 6814122.5, 587010 6814122.5, 587010 6814120))`                                          |
| `metacquis`     | text                | non    | Méthode d'acquisition de la donnée                                                                      | `GNSS RTK` ; `tachéomètre`                                                                                                               |

### 6.2 UT ligne

Unité technique linéaire réalisée dans le cadre d'un projet (axe de coupe…).

**Géométrie attendue** : ligne (pll)

| Champ           | Type             | Oblig. | Description                                                                                             | Exemples                                         |
| --------------- | ---------------- | ------ | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| `idutlgn`       | integer          | oui    | Clé primaire                                                                                            | `3`                                              |
| `idprojet`      | integer          | oui    | Clé étrangère vers le projet de rattachement                                                            | `1`                                              |
| `numutlgn`      | text             | oui    | Numéro d'enregistrement « métier » du projet ou de l'institution                                        | `C1` ; `AX-05`                                   |
| `typutlgn`      | text             | oui    | Type d'unité technique linéaire                                                                         | `coupe archéologique` ; `coupe géomorphologique` |
| `table_siamois` | text             | oui    | Table du modèle SIAMOIS correspondant à l'enregistrement (valeur par défaut : `Unité d'enregistrement`) | `Unité d'enregistrement`                         |
| `com`           | text             | non    | Commentaire libre                                                                                       | `Coupe longitudinale du fossé F4`                |
| `autsaisie`     | text             | oui    | Auteur(s) de la saisie                                                                                  | `Quentin Verriez`                                |
| `datesaisie`    | date             | oui    | Date de la saisie                                                                                       | `2026-10-07`                                     |
| `geom`          | geometry (ligne) | non    | Géométrie de l'unité technique                                                                          | `LINESTRING(587020 6814130, 587024 6814133)`     |
| `metacquis`     | text             | non    | Méthode d'acquisition de la donnée                                                                      | `tachéomètre`                                    |

### 6.3 UT point

Unité technique ponctuelle réalisée dans le cadre d'un projet.

**Géométrie attendue** : point (pt)

| Champ           | Type             | Oblig. | Description                                                                                             | Exemples                                   |
| --------------- | ---------------- | ------ | ------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| `idutpt`        | integer          | oui    | Clé primaire                                                                                            | `57`                                       |
| `idprojet`      | integer          | oui    | Clé étrangère vers le projet de rattachement                                                            | `1`                                        |
| `numutpt`       | text             | oui    | Numéro d'enregistrement « métier » du projet ou de l'institution                                        | `ST1` ; `ALT-102` ; `LOG4`                 |
| `typutpt`       | text             | oui    | Type de point                                                                                           | `cible` ; `altimétrie` ; `log` ; `station` |
| `table_siamois` | text             | oui    | Table du modèle SIAMOIS correspondant à l'enregistrement (valeur par défaut : `Unité d'enregistrement`) | `Unité d'enregistrement`                   |
| `com`           | text             | non    | Commentaire libre                                                                                       | `Cible photogrammétrique n° 4`             |
| `autsaisie`     | text             | oui    | Auteur(s) de la saisie                                                                                  | `Quentin Verriez`                          |
| `datesaisie`    | date             | oui    | Date de la saisie                                                                                       | `2026-10-07`                               |
| `geom`          | geometry (point) | non    | Géométrie du point                                                                                      | `POINT(587031.25 6814140.80)`              |
| `metacquis`     | text             | non    | Méthode d'acquisition de la donnée                                                                      | `GNSS RTK`                                 |

---

## 7. Unités d'observation (UO)

Les unités d'observation (UO) décrivent les vestiges archéologiques observés sur le terrain.

### 7.1 UO poly

Unités d'observation archéologiques de surface. Correspond aux entités archéologiques, ou regroupements d'entités archéologiques, observées sur le terrain et pouvant être associées à une surface.

Correspondance SIAMOIS : Unités d'enregistrement.

**Géométrie attendue** : polygone (plg)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `iduopoly` | integer | oui | Clé primaire | `210` |
| `idprojet` | integer | oui | Clé étrangère vers le projet de rattachement | `1` |
| `numuopoly` | text | oui | Numéro d'enregistrement « métier » du projet ou de l'institution | `US1024` ; `F12` |
| `typuopoly` | text | oui | Type de l'unité | `US` ; `UE` ; `UF` ; `Fait` ; `Englobante` |
| `table_siamois` | text | oui | Table du modèle SIAMOIS correspondant à l'enregistrement (valeur par défaut : `Unité d'enregistrement`) | `Unité d'enregistrement` |
| `interpret` | text | non | Interprétation fonctionnelle de l'unité | `fosse` ; `trou de poteau` ; `fossé` ; `mur` |
| `datedebut` | integer | non | Borne chronologique absolue inférieure | `-50` |
| `datefin` | integer | non | Borne chronologique absolue supérieure | `150` |
| `com` | text | non | Commentaire libre | `Comblement charbonneux` |
| `autsaisie` | text | oui | Auteur(s) de la saisie | `Quentin Verriez` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (polygone) | non | Géométrie de l'unité | `POLYGON((587040 6814150, 587041.2 6814150, 587041.2 6814151.1, 587040 6814151.1, 587040 6814150))` |
| `metacquis` | text | non | Méthode d'acquisition de la donnée | `vectorisation photogrammétrique` |

### 7.2 UO point

Unités d'observation archéologiques ponctuelles. Correspond aux entités archéologiques observées sur le terrain et pouvant être associées à un point.

Correspondance SIAMOIS : Mobilier.

**Géométrie attendue** : point (pt)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `iduopt` | integer | oui | Clé primaire | `845` |
| `idprojet` | integer | oui | Clé étrangère vers le projet de rattachement | `1` |
| `numuopt` | text | oui | Numéro d'enregistrement « métier » du projet ou de l'institution | `ISO-0154` ; `PRL-012` |
| `typuopt` | text | oui | Type de l'unité | `isolat` ; `prélèvement` |
| `table_siamois` | text | oui | Table du modèle SIAMOIS correspondant à l'enregistrement (valeur par défaut : `Mobilier`) | `Mobilier` |
| `interpret` | text | non | Interprétation fonctionnelle de l'unité | `monnaie` ; `fibule` ; `prélèvement carpologique` |
| `datedebut` | integer | non | Borne chronologique absolue inférieure | `270` |
| `datefin` | integer | non | Borne chronologique absolue supérieure | `275` |
| `com` | text | non | Commentaire libre | `Découvert au fond du fossé F4` |
| `autsaisie` | text | oui | Auteur(s) de la saisie | `Quentin Verriez` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (point) | non | Géométrie de l'unité | `POINT(587045.12 6814152.47)` |
| `metacquis` | text | non | Méthode d'acquisition de la donnée | `tachéomètre` |

---

## 8. Unités restituées (UR)

Les unités restituées (UR) décrivent les interprétations et hypothèses de restitution construites à partir des UO.

### 8.1 UR poly

Unités archéologiques de surface restituées : interprétation ou hypothèse de restitution, à partir d'une ou plusieurs UO observées (par exemple : restitution du tracé d'un bâtiment à partir de ses trous de poteau).

Une UR découle toujours d'au moins une UO poly ; une UO poly peut être associée à plusieurs UR. Le lien est porté par la table de liaison `lien_uopoly_urpoly`.

**Géométrie attendue** : polygone (plg)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `idurpoly` | integer | oui | Clé primaire | `7` |
| `idprojet` | integer | oui | Clé étrangère vers le projet de rattachement | `1` |
| `numurpoly` | text | oui | Numéro d'enregistrement « métier » du projet ou de l'institution | `BAT2` ; `ENS-03` |
| `typurpoly` | text | oui | Type de l'UR | `bâtiment` ; `enclos` ; `tracé restitué` |
| `table_siamois` | text | oui | Table du modèle SIAMOIS correspondant à l'enregistrement (valeur par défaut : `Unité d'enregistrement`) | `Unité d'enregistrement` |
| `interpret` | text | non | Interprétation fonctionnelle de l'unité | `grenier sur poteaux` ; `enclos funéraire` |
| `datedebut` | integer | non | Borne chronologique absolue inférieure | `-450` |
| `datefin` | integer | non | Borne chronologique absolue supérieure | `-250` |
| `com` | text | non | Commentaire libre | `Restitution hypothétique, angle nord-est non observé` |
| `autsaisie` | text | oui | Auteur(s) de la saisie | `Quentin Verriez` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (polygone) | non | Géométrie de l'unité | `POLYGON((587060 6814170, 587066 6814170, 587066 6814175, 587060 6814175, 587060 6814170))` |
| `metacquis` | text | non | Méthode d'acquisition de la donnée | `vectorisation (restitution)` |

---

## 9. Unités de détail (UD)

Les unités de détail (UD) décrivent finement une UO ou une UR (pierre à pierre, détail d'objet…).

### 9.1 UD ligne

Détails linéaires d'unités d'observation ou d'unités restituées. Une UD est rattachée à au moins une UO poly ou une UR poly, via les tables `lien_uopoly_udlgn` et `lien_urpoly_udlgn`.

**Géométrie attendue** : ligne (pll)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `idudlgn` | integer | oui | Clé primaire | `1530` |
| `idprojet` | integer | oui | Clé étrangère vers le projet de rattachement | `1` |
| `numudlgn` | text | oui | Numéro d'enregistrement de terrain | `D-F12-01` |
| `typudlgn` | text | oui | Type d'UD | `pierre à pierre` ; `détail objet` ; `limite de creusement` |
| `table_siamois` | text | oui | Table du modèle SIAMOIS correspondant à l'enregistrement (valeur par défaut : `Unité d'enregistrement`) | `Unité d'enregistrement` |
| `com` | text | non | Commentaire libre | `Limite de rubéfaction` |
| `autsaisie` | text | oui | Auteur(s) de la saisie | `Quentin Verriez` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (ligne) | non | Géométrie de l'UD | `LINESTRING(587040.2 6814150.3, 587040.9 6814150.8, 587041.0 6814151.0)` |

### 9.2 UD poly

Détails polygonaux d'unités d'observation ou d'unités restituées. Une UD est rattachée à au moins une UO poly ou une UR poly, via les tables `lien_uopoly_udpoly` et `lien_urpoly_udpoly`.

**Géométrie attendue** : polygone (plg)

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `idudpoly` | integer | oui | Clé primaire | `2210` |
| `idprojet` | integer | oui | Clé étrangère vers le projet de rattachement | `1` |
| `numudpoly` | text | oui | Numéro d'enregistrement de terrain | `D-M3-118` |
| `typudpoly` | text | oui | Type d'UD | `pierre à pierre` ; `détail objet` |
| `table_siamois` | text | oui | Table du modèle SIAMOIS correspondant à l'enregistrement (valeur par défaut : `Unité d'enregistrement`) | `Unité d'enregistrement` |
| `com` | text | non | Commentaire libre | `Bloc calcaire équarri` |
| `autsaisie` | text | oui | Auteur(s) de la saisie | `Quentin Verriez` |
| `datesaisie` | date | oui | Date de la saisie | `2026-10-07` |
| `geom` | geometry (polygone) | non | Géométrie de l'UD | `POLYGON((587050 6814160, 587050.4 6814160, 587050.4 6814160.3, 587050 6814160.3, 587050 6814160))` |

---

## 10. Tables de liaison

Les relations plusieurs à plusieurs passent par des tables de liaison. Chacune a sa propre clé primaire technique, `idlien`, deux clés étrangères dont le couple est unique (un même lien ne peut pas être enregistré deux fois), et les champs de traçabilité `autsaisie` et `datesaisie`.

**Géométrie attendue** : aucune (tables attributaires)

| Table | Relie | Clés | Règle |
|---|---|---|---|
| `lien_doc_uopoly` | Raster ↔ UO poly | `iddoc`, `iduopoly` | L'emprise d'un raster illustre au moins une UO (poly ou point) |
| `lien_doc_uopt` | Raster ↔ UO point | `iddoc`, `iduopt` | Idem |
| `lien_uopoly_urpoly` | UO poly ↔ UR poly | `iduopoly`, `idurpoly` | Une UR découle d'au moins une UO poly |
| `lien_uopoly_udpoly` | UO poly ↔ UD poly | `iduopoly`, `idudpoly` | Une UD a au moins un parent, UO poly ou UR poly |
| `lien_urpoly_udpoly` | UR poly ↔ UD poly | `idurpoly`, `idudpoly` | Idem |
| `lien_uopoly_udlgn` | UO poly ↔ UD ligne | `iduopoly`, `idudlgn` | Idem |
| `lien_urpoly_udlgn` | UR poly ↔ UD ligne | `idurpoly`, `idudlgn` | Idem |

Exemple de ligne de `lien_uopoly_urpoly` :

| Champ | Type | Oblig. | Description | Exemples |
|---|---|---|---|---|
| `idlien` | integer | oui | Clé primaire technique | `3` |
| `iduopoly` | integer | oui | Clé étrangère vers l'UO poly | `210` |
| `idurpoly` | integer | oui | Clé étrangère vers l'UR | `7` |
| `autsaisie` | text | oui | Auteur(s) de la saisie du lien | `Quentin Verriez` |
| `datesaisie` | date | oui | Date de la saisie du lien | `2026-10-27` |

---

## 11. Règles de contrôle

Ces règles ne peuvent pas être exprimées par le seul schéma. Elles relèvent des implémentations : contraintes, triggers ou vues de contrôle dans le GeoPackage préformaté, ou vérifications dans le plugin QGIS, selon leur nature :

1. **Cohérence du projet** : une entité liée à une autre par une table de liaison appartient au même projet qu'elle, ou à l'un de ses projets parents. Par exemple, une UR et les UO poly dont elle découle ont le même `idprojet` ; une UR de synthèse, construite à partir d'UO de plusieurs projets, est rattachée au projet parent qui les regroupe.
2. **Emprises de rasters** : l'emprise d'un raster illustre au moins une UO poly ou une UO point.
3. **UR** : une UR est liée à au moins une UO poly.
4. **UD** : une UD (poly ou ligne) est liée à au moins une UO poly ou une UR poly.
5. **Arborescence des projets** : un projet ne peut pas être son propre ancêtre (pas de boucle dans `idprojet_parent`). Cette règle demande de parcourir toute l'arborescence ; SQLite n'acceptant pas, a priori, les requêtes récursives dans un trigger, elle devra sans doute être vérifiée par le plugin QGIS ou par l'API de SIAMOIS (à confirmer avec le développeur).
6. **Référentiels** : chaque valeur saisie dans un champ de vocabulaire ou de personne (chaque valeur, pour un champ à plusieurs valeurs) est recherchée dans le référentiel correspondant : dans `concept`, pour la même table, la même colonne et le même type d'entité (ou une ligne valable pour tous les types) ; dans `personne`, par son nom. Une valeur absente n'est pas bloquée, mais signalée, pour compléter le référentiel.
7. **Unicité des référentiels** : la table `concept` ne contient pas deux lignes avec le même `nom_table`, `type_entite`, `nom_colonne` et `label` ; la table `personne` ne contient pas deux fois le même `nom`.
