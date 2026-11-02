# Importer des donn√©es dans un projet

SIAMOIS importe un fichier Excel (`.xlsx`) de plusieurs feuilles dans un projet existant : lieux, unit√©s d'enregistrement (UE), mobilier, phases et leurs relations. Un mod√®le pr√™t √† remplir est t√©l√©chargeable depuis l'√©cran d'import.

Le principe est simple : **chaque feuille et chaque colonne porte le nom de la table ou du champ correspondant dans SIAMOIS**. Si vous gardez ces noms, il n'y a rien √† configurer. Si votre fichier utilise d'autres noms, la feuille facultative `_meta` explique √† SIAMOIS comment les relier.

---

## Ce que l'import fait (et ne fait pas) dans un projet

- Les feuilles **Institution**, **Personne**, **Code** et **Unit√© d'action** ne sont pas lues dans un import de projet, m√™me si elles sont dans le fichier.
- Les colonnes **Institution** et **Projet** des autres feuilles sont ignor√©es : SIAMOIS y met toujours le projet dans lequel vous importez.
- Les **valeurs de liste** (types, natures, mati√®res, p√©riodes‚Ä¶) s'√©crivent **avec leur libell√©**, tel qu'on le voit dans SIAMOIS. Il n'y a plus de colonnes d'adresse (URI) √† remplir. Le libell√© est cherch√© dans le th√©saurus configur√© pour ce champ dans le projet. La casse n'a pas d'importance, mais les accents oui. Un libell√© alternatif du th√©saurus est accept√© comme le libell√© principal.
- Si un libell√© n'est pas trouv√©, l'import l'indique avec deux liens : un vers la configuration du champ dans le projet, un vers le th√©saurus.
- Au plus 200 erreurs sont d√©taill√©es pour un m√™me fichier.

---

## Les feuilles

Les noms ci-dessous sont ceux que SIAMOIS reconna√Æt tout seul. Les majuscules et les accents n'ont pas d'importance dans les noms de colonnes.

| Feuille | Contenu | Obligatoire pour importer cette table |
|---|---|---|
| **Lieu** | Les lieux (communes, parcelles, lieux-dits‚Ä¶) | Intitul√© |
| **Relations entre lieux** | Quel lieu contient quel lieu | Parent et Enfant |
| **Unit√© d'enregistrement** | Les UE | Identifiant ou Description |
| **Relations entre UE** | Quelle UE contient quelle UE | Parent et Enfant |
| **Stratigraphie** | Les relations stratigraphiques entre UE | Unit√© 1 et Unit√© 2 |
| **Mobilier** | Le mobilier (objets, lots, pr√©l√®vements) | Identifiant |
| **Phase** | Les phases | Identifiant |

Une feuille absente est simplement ignor√©e. Les anciens noms (`Unit√© spatiale`, `UE`, `Prelev`, `UE_rel`, `Strati_Rel`, `Lieu_rel`) fonctionnent toujours.

### Lieu

| Colonne | Ce qu'on y met | Obligatoire |
|---|---|---|
| Intitul√© | Le nom du lieu | Oui |
| Type | Le type de lieu, par son libell√© (Commune, Parcelle, Lieu-dit‚Ä¶) | Oui |
| Enfants | Les noms des lieux contenus, s√©par√©s par `&&` | Non |
| Institution | Ignor√©e dans un projet | Non |

Tous les lieux de cette feuille sont rattach√©s au projet, dans sa **Localisation pr√©cise**.

### Relations entre lieux et Relations entre UE

| Colonne | Ce qu'on y met | Obligatoire |
|---|---|---|
| Parent | Le lieu (ou l'UE) qui contient | Oui |
| Enfant | Le lieu (ou l'UE) contenu | Oui |

Si l'une des deux colonnes manque, la feuille enti√®re est ignor√©e. Une ligne dont l'une des cases est vide est ignor√©e.

### Unit√© d'enregistrement

Une ligne est import√©e si **Identifiant** ou **Description** est renseign√©.

| Colonne | Ce qu'on y met |
|---|---|
| Identifiant | Num√©ro ou code de l'UE |
| Type | Type d'UE (libell√©) ‚Äî obligatoire |
| Description | Description libre |
| Nature | Nature de l'UE (libell√©) |
| Cycle g√©omorphologique | Libell√© |
| Agent g√©omorphologique | Libell√© |
| Interpr√©tation normalis√©e | Libell√© |
| Forme de l'√©rosion, Orientation de l'√©rosion, Profil de l'√©rosion | Libell√©s |
| Attribution chronologique | Libell√© |
| Auteur scientifique/technique | Adresse email de l'auteur |
| Contributeur(s) scientifique(s)/technique(s) | Adresses email, s√©par√©es par `;` ou `,` |
| Date d'ouverture, Date de fermeture | Dates (`AAAA-MM-JJ` ou date Excel) |
| Lieu(x) | Intitul√© du lieu de rattachement |
| Phases | Identifiants des phases, s√©par√©s par `;` ou `,` |
| Couleur de la matrice, Texture de la matrice, Composition de la matrice | Texte libre |
| Informations compl√©mentaires | Commentaire libre |
| TAQ, TPQ | Terminus ante quem, terminus post quem |
| Institution, Projet | Ignor√©es dans un projet |

### Stratigraphie

| Colonne | Ce qu'on y met | Obligatoire |
|---|---|---|
| Unit√© 1 | Identifiant de la premi√®re UE | Oui |
| Unit√© 2 | Identifiant de la seconde UE | Oui |
| Type de relation | Libell√© du type de relation, si on veut en donner un | Non |
| Asynchrone | `True` si la relation est asynchrone | Oui |
| Incertain | `True` si la relation est incertaine | Non |

Pour une relation asynchrone, **l'unit√© 1 est la plus ancienne** : l'unit√© 2 lui est post√©rieure. Sans type de relation, SIAMOIS range la relation selon cet ordre.

### Mobilier

Une ligne est import√©e si **Identifiant** est renseign√©.

| Colonne | Ce qu'on y met |
|---|---|
| Identifiant | Identifiant unique du mobilier ‚Äî obligatoire |
| Type | Type de mobilier (libell√©) ‚Äî obligatoire |
| Mati√®re | Libell√© |
| Classe | Libell√© de la classe de mati√®re |
| D√©termination | Libell√© |
| Attribution chronologique | Libell√© |
| √âtat sanitaire | Libell√© |
| Nature du pr√©l√®vement | Libell√©. Cette colonne est reconnue mais **n'est pas encore import√©e** |
| Auteurs | Adresse email de l'auteur de la fiche |
| Collecteurs | Adresses email, s√©par√©es par `;` ou `,` |
| Unit√© d'enregistrement | Identifiant de l'UE de rattachement |
| Description, Informations compl√©mentaires | Texte libre |
| Identifiant d'isolation | Num√©ro d'isolat |
| Autre identifiant | Identifiant secondaire |
| Nombre d'√©l√©ments | Nombre d'√©l√©ments du lot |
| Date de collecte | Date (`AAAA-MM-JJ` ou date Excel) |
| TAQ, TPQ | Terminus ante quem, terminus post quem |
| Institution | Ignor√©e dans un projet |

### Phase

Une ligne est import√©e si **Identifiant** est renseign√©.

| Colonne | Ce qu'on y met |
|---|---|
| Identifiant | Identifiant de la phase, unique dans le projet ‚Äî obligatoire |
| Type | Type de phase (libell√©) ‚Äî obligatoire |
| Titre | Nom de la phase |
| Description | Texte libre (5000 caract√®res au plus) |
| Num√©ro d'ordre | Ordre d'affichage |
| Borne inf√©rieure, Borne sup√©rieure | Bornes chronologiques |
| Auteur | Adresse email de l'auteur |
| P√©riodes | Libell√©s, s√©par√©s par `;` ou `,` |
| Mots-cl√©s | Libell√©s, s√©par√©s par `;` ou `,` |
| Projet, Institution | Ignor√©es dans un projet |

---

## La feuille `_meta` (facultative)

Elle sert √† **dire √† SIAMOIS comment lire un fichier dont les noms sont diff√©rents**. Le mod√®le t√©l√©chargeable en contient une, **d√©j√† remplie avec toutes les correspondances, y compris celles qui sont exactes** : copiez-la et adaptez-la.

| Colonne | Ce qu'on y met |
|---|---|
| **Table dans SIAMOIS** | La table concern√©e : Lieu, Unit√© d'enregistrement, Mobilier, Phase, Relations entre lieux, Relations entre UE ou Stratigraphie |
| **Nom de la feuille dans votre fichier** | Le nom de la feuille telle qu'elle s'appelle dans votre classeur |
| **Colonne dans votre fichier** | L'en-t√™te de colonne tel que vous l'avez √©crit. Laisser vide pour d√©clarer seulement la feuille |
| **Champ dans SIAMOIS** | Le champ de SIAMOIS que cette colonne alimente (un nom de la liste ci-dessus) |

Quelques r√®gles :

- Une table peut √™tre aliment√©e par **plusieurs feuilles** : √©crivez une ligne par feuille.
- Une correspondance de colonne n'est prise en compte que si la table **et** le nom de la feuille sont remplis sur la m√™me ligne.
- Les colonnes dont le nom est d√©j√† celui de SIAMOIS sont reconnues toutes seules : inutile de les lister.
- Vous pouvez m√©langer : une feuille d√©clar√©e dans `_meta` et d'autres reconnues par leur nom habituel.
- Les anciens titres de colonnes (`sheet_id`, `sheet_name`, `column_alias`, `column_canonical`) sont toujours lus.

**Exemple** : votre fichier a une feuille ¬´ Contextes ¬ª avec une colonne ¬´ Couche ¬ª qui contient l'identifiant des UE.

| Table dans SIAMOIS | Nom de la feuille dans votre fichier | Colonne dans votre fichier | Champ dans SIAMOIS |
|---|---|---|---|
| Unit√© d'enregistrement | Contextes | | |
| Unit√© d'enregistrement | Contextes | Couche | Identifiant |

---

## Bon √† savoir

- **S√©parateurs.** Les listes de personnes, de phases, de p√©riodes et de mots-cl√©s se s√©parent par `;` ou `,`. Les listes de lieux (colonne Enfants) se s√©parent par `&&`.
- **Dates.** `AAAA-MM-JJ` ou une vraie date Excel.
- **Anciens fichiers.** Un fichier qui utilise encore les colonnes d'adresse (`type uri`, `nature uri`‚Ä¶) est lu comme avant. Ces colonnes ne sont plus dans le mod√®le, et la r√©solution par libell√© est la voie √† privil√©gier.
