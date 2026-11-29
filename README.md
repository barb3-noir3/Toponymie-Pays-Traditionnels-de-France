# Toponymie des communes de France et pays traditionnels

Base de données ouverte qui associe chaque commune de France métropolitaine à son **pays traditionnel**, et qui recense pour chacune :

- la plus ancienne **forme attestée** de son nom, avec sa date, l'ouvrage qui la donne et, quand il est connu, le **document** qui l'atteste (charte, cartulaire, pouillé…) ;
- la **strate linguistique** de son nom (15 strates : pré-celtique, ligure, gauloise, latine, germanique, scandinave, flamande…) ;
- une proposition d'**étymologie**, avec son degré de certitude ;
- le **type de nom** : nom de personne, saint, mais aussi relief, cours d'eau, végétation, habitat… Une grande part des noms de lieux vient de mots communs, et pas seulement de noms de propriétaires.

L'objectif est double : permettre la **cartographie des pays traditionnels** à partir des territoires communaux, et mettre à la disposition des passionnés de toponymie, d'onomastique et d'histoire locale une base qu'ils peuvent vérifier, corriger et compléter. **Toute contribution sourcée est la bienvenue.**

---

## Organisation du dépôt

```
├── README.md              Présentation du projet (ce fichier)
├── METHODOLOGIE.md        Règles de recherche, de classement et de saisie
├── LICENSE                Licence CC BY-NC-SA 4.0
├── pays/
│   ├── Multien.csv        Un fichier par pays traditionnel, sous-pays compris
│   ├── …
│   └── avancement.csv     Pays par pays : communes, formes anciennes, étymologies, fiches vérifiées
└── referentiels/
    ├── pays.csv               Liste des pays et sous-pays autorisés, par province
    ├── anthroponymes_edh.csv  Noms de personnes attestés dans les inscriptions (EDH, CC BY-SA 4.0)
    └── LICENCE-EDH.md         Licence et attribution de ce fichier
```

- Chaque fichier de `pays/` couvre **un pays traditionnel**, ses sous-pays compris (colonne `Sous-pays retenu`). Il contient toutes les communes qui s'y rattachent, quel que soit leur département actuel.
- Tous les fichiers de `pays/` (sauf `avancement.csv`) ont **exactement les mêmes colonnes**, dans le même ordre, ce qui permet de les concaténer en une base nationale unique. Chaque commune n'apparaît que dans un seul fichier.
- Les fichiers sont en **UTF-8 avec BOM**, séparateur virgule, pour s'ouvrir directement dans Excel ou LibreOffice. Les lignes sont triées par nom de commune puis par code INSEE : d'une version à l'autre, un commit ne montre que les communes réellement modifiées.
- `referentiels/pays.csv` donne, pour chaque province, ses pays et leurs sous-pays (colonnes `Province`, `Pays`, `Sous-pays`).
- Les fichiers sont produits par une base de travail locale, puis exportés ici. Une correction proposée sur GitHub est reportée dans cette base, puis apparaît au prochain export.

## Avancement

Toutes les communes du périmètre sont rattachées à un pays traditionnel (34 868 communes, 387 pays). Le détail pays par pays est dans [`pays/avancement.csv`](pays/avancement.csv). Pays les plus avancés :

| Pays | Communes | Formes anciennes | Étymologies | Fiches vérifiées |
|---|---|---|---|---|
| Bocage Bourbonnais | 133 | 119 | 130 | 10 |
| Sologne Bourbonnaise | 123 | 81 | 123 | 8 |
| Limagne Bourbonnaise | 63 | 60 | 63 | 11 |
| Multien | 48 | 26 | 48 | 25 |
| Montagne Bourbonnaise | 46 | 42 | 46 | 7 |
| Biterrois | 84 | 43 | 11 | 8 |
| Nivernais | 213 | 1 | 11 | 0 |
| Boischaut Sud | 144 | 9 | 9 | 0 |
| Goele | 28 | 4 | 9 | 4 |
| **Total (387 pays)** | **34 868** | **2 177** | **581** | **79** |

Une **fiche vérifiée** est une commune dont toutes les données (formes, étymologie, strate, type) ont été contrôlées une à une sur les sources.

**Formes anciennes publiées** : seules les formes **vérifiées** sont publiées, c'est-à-dire relevées directement dans un dictionnaire topographique départemental du domaine public, une édition de cartulaire ou de pouillé, un autre document, ou contrôlées sur une fiche vérifiée. Les formes simplement reprises de DicoTopo ne sont pas versées dans ce dépôt (voir [`METHODOLOGIE.md`](METHODOLOGIE.md), « Utilisation de DicoTopo ») : la colonne `Forme ancienne` reste alors vide, mais l'étymologie, la strate et le type de nom sont publiés.

**Périmètre** : France métropolitaine, **hors Corse**, dont la toponymie relève d'autres strates et méthodes que celles décrites ici. L'outre-mer n'est pas couvert.

## Description des colonnes

| Colonne | Contenu | Exemple |
|---|---|---|
| `Code INSEE` | Code officiel de la commune, sur 5 caractères, **toujours traité comme du texte**. C'est la clé unique de chaque ligne, dans toute la base. | `03001` |
| `Commune` | Nom officiel actuel | `Abrest` |
| `Dép.` | Numéro du département (texte, 2 caractères : `03`, `58`…) | `03` |
| `Département` | Nom du département | `Allier` |
| `Pays retenu` | Pays traditionnel de rattachement, choisi dans `referentiels/pays.csv` | `Montagne Bourbonnaise` |
| `Sous-pays retenu` | Subdivision du pays, si elle existe (sinon : vide) | `Forterre bourbonnaise` |
| `Forme ancienne` | Plus ancienne forme attestée publiée, transcrite telle quelle | `Parrochia de Abret` |
| `Date / siècle` | Année de l'attestation (nombre entier) | `1301` |
| `Source` | Ouvrage où la forme a été relevée, avec sa page, suivi du document qu'il cite | `Mannier 1861, p. 191 : petit cartulaire de Cambrai` |
| `Strate linguistique` | Racine linguistique la plus ancienne du nom (liste fermée) | `Latine / romane` |
| `Étymon et explication` | Étymon reconstitué et raisonnement | `lat. arboretum « lieu planté d'arbres »` |
| `Certitude` | Degré de confiance dans l'étymologie (liste fermée) | `Probable` |
| `Type de nom` | Catégorie sémantique du nom (liste fermée) | `Végétation` |
| `Notes` | Autres formes anciennes, débats, hypothèses écartées | `Autres formes : Anonges (XIIIe s.)` |
| `Témoin` | Document où la forme est attestée (charte, acte d'un cartulaire, pouillé…), tel que cité par l'ouvrage de la colonne `Source`. Vide tant que le document n'est pas identifié. | `Cart. Landévenec, acte 35` |
| `Nature du témoin` | Type de ce document (liste fermée) | `cartulaire` |
| `Page` | Page de l'ouvrage de la colonne `Source` où la forme est relevée | `161` |
| `Acte` | Numéro de l'acte dans cet ouvrage, s'il est numéroté | `35` |

Les quatre dernières colonnes distinguent trois choses : le **document** ancien qui porte la forme (le témoin), l'**ouvrage** moderne qui le publie ou le cite (la source), et l'**endroit** de cet ouvrage où on la lit (page, acte). Elles sont encore souvent vides : elles se remplissent à mesure que les citations sont reprises.

### Valeurs autorisées

**Strate linguistique** (15 valeurs, regroupées en 9 familles pour les cartes)

| Famille | Strates |
|---|---|
| Pré-celtique | `Pré-celtique` · `Ligure` · `Aquitaine (proto-basque)` · `Ibère` |
| Grecque | `Grecque` |
| Gauloise | `Gauloise` |
| Latine / romane | `Latine / romane` |
| Germanique | `Germanique` · `Saxonne` · `Scandinave` · `Flamande` |
| Arabe | `Arabe` |
| Bretonne | `Bretonne` |
| Basque | `Basque` |
| Indéterminée | `Indéterminée` |

**Certitude**
`Sûre` · `Probable` · `Discutée`

**Type de nom**
`Anthroponyme` · `Hagionyme` · `Végétation` · `Habitat` · `Relief` · `Eau (hydronyme, source, gué, marais)` · `Lieu de culte / monastère` · `Fortification / château` · `Terroir / défrichement` · `Sacré / théonyme` · `Limite / frontière` · `Activité (moulin, forge, mine)` · `Voie / passage` · `Faune`

**Nature du témoin** (8 valeurs)

| Valeur | Document |
|---|---|
| `original` | Le document lui-même, de la date qu'il porte (charte originale, diplôme) |
| `copie` | Copie isolée d'un acte, plus tardive que lui (vidimus, copie moderne) |
| `cartulaire` | Acte recopié dans un cartulaire : date de l'acte et date de la copie diffèrent |
| `pouillé` | Liste des bénéfices ecclésiastiques d'un diocèse (pouillé, compte de décimes) |
| `monnaie` | Légende monétaire (monnaies mérovingiennes : borne haute de la datation) |
| `chronique` | Chronique, vie de saint, récit historique |
| `censier` | Censier, terrier, compte, rôle, registre, enquête, polyptyque |
| `autre` | Autre document (inscription, carte, document fiscal…) |

Les définitions, les critères de choix et les cas limites sont détaillés dans [`METHODOLOGIE.md`](METHODOLOGIE.md).

## Utiliser les données

- **Cartographie** : le `Code INSEE` permet de joindre la base aux contours communaux (Admin Express de l'IGN, découpage OpenStreetMap…), puis de regrouper les communes par pays ou de les colorer par strate, par date d'attestation ou par type de nom.
- **Base nationale** : concaténez tous les fichiers de `pays/` sauf `avancement.csv` (mêmes colonnes) ; chaque commune n'y figure qu'une fois.
- **Tableur** : à l'import, déclarez les colonnes `Code INSEE` et `Dép.` en **texte**, sinon le zéro initial disparaît (`03001` → `3001`).

## Principales sources

**Documents et dictionnaires topographiques** (sources des formes anciennes)
- Les **dictionnaires topographiques départementaux** du XIXe et du début du XXe siècle, dans le domaine public (Matton pour l'Aisne, Boutiot et Socard pour l'Aube, Raymond pour les Basses-Pyrénées, Thomas pour l'Hérault, Philipon pour l'Ain, Rosenzweig pour le Morbihan, Sabarthès pour l'Aude…), et des ouvrages de même nature (Mannier pour le Nord, Chazaud pour l'Allier), cités avec leur page.
- Les **éditions de cartulaires** (Landévenec…) et les **pouillés** du *Recueil des historiens de la France* (Longnon pour la province de Lyon, Font-Réaulx pour celle de Bourges).
- *Dictionnaire topographique de la France* (DicoTopo), CTHS : https://dicotopo.cths.fr, utilisé comme **index** pour trouver les attestations (voir [`METHODOLOGIE.md`](METHODOLOGIE.md), « Utilisation de DicoTopo »).
- *Epigraphic Database Heidelberg* (EDH), Académie des sciences de Heidelberg : https://edh.ub.uni-heidelberg.de — noms de personnes attestés dans les inscriptions latines (`referentiels/anthroponymes_edh.csv`).

**Toponymie et étymologie**
- **Lacroix, Jacques**, *Les Noms d'origine gauloise*, Paris, Errance, 3 vol. (2003-2007), qui fait référence pour la strate gauloise et pour les noms tirés du relief, des eaux et de la végétation
- **Nègre, Ernest**, *Toponymie générale de la France* (TGF), Genève, Droz, 1990-1998, 3 vol.
- **Dauzat, Albert et Rostaing, Charles**, *Dictionnaire étymologique des noms de lieux en France*, Paris, Larousse, 1963
- **Delamarre, Xavier**, *Dictionnaire de la langue gauloise*, Paris, Errance, 2001 (2e éd. 2003)

**Sources régionales** : voir la liste par région dans [`METHODOLOGIE.md`](METHODOLOGIE.md#9-sources-de-référence-et-abréviations).

## Contribuer

1. Lisez [`METHODOLOGIE.md`](METHODOLOGIE.md).
2. **Signaler une erreur ou proposer une hypothèse** sans modifier les fichiers : ouvrez une *Issue* en indiquant le code INSEE, la commune et votre source (ouvrage et page).
3. **Corriger ou compléter** : modifiez le fichier CSV du pays concerné (`pays/`) et proposez une *Pull Request*. Une Pull Request = une commune ou un thème, avec la source dans la description.
4. **Proposer un pays ou un sous-pays**, ou le rattachement d'une commune à un autre pays : ouvrez une *Issue* avec la justification historique (paroisse, châtellenie, diocèse, coutume, appellation attestée). Une fois la proposition retenue, le pays est ajouté à `referentiels/pays.csv`, puis utilisé dans les données.

**Aucune modification sans source.** Une étymologie non référencée est placée en `Notes` comme hypothèse, et jamais dans `Étymon et explication`.

## Licence et citation

Les données et la documentation sont publiées sous licence **[Creative Commons Attribution - Pas d'Utilisation Commerciale - Partage dans les Mêmes Conditions 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr)**.

Vous pouvez copier, redistribuer, modifier et réutiliser ces données, à condition de :
- **citer la source** (auteur et lien vers ce dépôt) ;
- **indiquer la licence** et signaler si des modifications ont été apportées ;
- **ne pas en faire un usage commercial** ;
- **diffuser vos versions modifiées sous la même licence** (CC BY-NC-SA 4.0).

*Les versions de ce dépôt publiées avant le 2 novembre 2026 l'ont été sous licence CC BY 4.0. Cette licence reste valable pour les copies déjà obtenues sous ses termes.*

**Exception : `referentiels/anthroponymes_edh.csv`** dérive des données de l'*Epigraphic Database Heidelberg* (EDH), publiées sous licence **[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr)**. Ce fichier reste donc sous CC BY-SA 4.0 : toute réutilisation doit citer l'EDH, et tout dérivé doit être diffusé sous la même licence (voir `referentiels/LICENCE-EDH.md`).

Citation suggérée :

> Barbe_Noir3, *Toponymie des communes de France et pays traditionnels*, 2026, https://github.com/barb3-noir3/Toponymie-Pays-Traditionnels-de-France, licence CC BY-NC-SA 4.0.

Les formes anciennes et les étymologies proviennent de travaux publiés, que cette base cite et résume. Pour un usage scientifique, reportez-vous toujours aux ouvrages originaux.
