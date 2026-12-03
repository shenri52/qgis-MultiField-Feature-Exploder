# MultiField Feature Exploder

[![QGIS](https://img.shields.io/badge/QGIS-3.28%2B-green)](https://qgis.org/) [![Version](https://img.shields.io/badge/version-0.1.1-blue)](https://github.com/shenri52/qgis-MultiField-Feature-Exploder/releases) [![License](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)](multifield_feature_exploder/LICENSE)

## Français

**MultiField Feature Exploder** transforme plusieurs champs d'appartenance en plusieurs entités géographiques. Pour chaque entité source, chaque valeur renseignée dans les champs sélectionnés génère une entité de sortie qui reprend **la géométrie complète de l'entité source**.

> Il s'agit d'une duplication de géométrie, et non d'un découpage spatial. Un polygone communal est reproduit pour chaque organisme auquel la commune appartient.

### Exemple avec des données fictives

**Source**

| COMMUNE | SYNDICAT_AEP1 | SYNDICAT_AEP2 | SYNDICAT_AEP3 |
|---|---|---|---|
| Commune Alpha | Syndicat Bleu | Syndicat Vert | Syndicat Orange |
| Commune Bêta | Syndicat Bleu | *(vide)* | *(vide)* |
| Commune Gamma | *(vide)* | Syndicat Vert | Syndicat Orange |

**Résultat**

| COMMUNE | SYNDICAT |
|---|---|
| Commune Alpha | Syndicat Bleu |
| Commune Alpha | Syndicat Vert |
| Commune Alpha | Syndicat Orange |
| Commune Bêta | Syndicat Bleu |
| Commune Gamma | Syndicat Vert |
| Commune Gamma | Syndicat Orange |

Chaque ligne de résultat conserve la géométrie de la commune d'origine. Les champs sélectionnés sont retirés et remplacés par un champ de sortie unique ; tous les autres attributs sont conservés.

### Fonctionnement et règles de traitement

1. Choisir une couche vectorielle de points, de lignes ou de polygones.
2. Sélectionner un ou plusieurs champs contenant les valeurs à décomposer.
3. Saisir le nom du champ texte qui recevra les valeurs extraites.
4. Exécuter l'algorithme vers la destination de sortie souhaitée.

Règles appliquées :

- Chaque valeur non vide d'un champ sélectionné produit une entité de sortie.
- Les valeurs sont converties en texte et les espaces en début et fin de valeur sont supprimés.
- Une valeur répétée dans plusieurs champs produit plusieurs entités : aucune déduplication n'est effectuée.
- Les valeurs NULL de QGIS, les valeurs Python None, les chaînes vides et les chaînes composées uniquement d'espaces sont considérées comme vides.
- Si **tous** les champs sélectionnés sont vides pour une entité source, une seule entité est tout de même produite avec le texte littéral `NULL` dans le champ de sortie.
- Les champs sélectionnés sont supprimés de la structure attributaire de sortie et remplacés par le champ texte demandé. Les autres champs et leurs valeurs sont conservés.
- Le nom du champ de sortie ne peut pas déjà être celui d'un champ qui sera conservé. Il peut reprendre le nom d'un champ sélectionné, puisque celui-ci est retiré.
- Le type de géométrie, la géométrie et le SCR de la couche source sont transmis à la sortie.

### Utilisation dans QGIS

L'outil est accessible depuis **Extensions → MultiField Feature Exploder**, depuis son icône dans la barre d'outils et depuis la boîte à outils **Traitements**.

L'action du menu et de la barre d'outils ouvre la boîte de dialogue native de l'algorithme. Comme il s'agit d'un algorithme QGIS Processing, il peut également être utilisé dans le modeleur graphique et dans les traitements par lots.

**Identifiant de l'algorithme :** `multifield_feature_exploder:explode_features_by_multiple_fields`.

### Installation

1. Téléchargez `multifield_feature_exploder.zip` depuis la page [Releases](https://github.com/shenri52/qgis-MultiField-Feature-Exploder/releases).
2. Dans QGIS, ouvrez **Extensions → Installer/Gérer les extensions → Installer depuis un ZIP**.
3. Sélectionnez l'archive téléchargée.

Le workflow GitHub Actions construit et joint cette archive à chaque Release publiée. Il ne publie pas directement le plugin sur le dépôt officiel des extensions QGIS : cette publication reste une étape distincte.

### Compatibilité et langue

- Version du plugin : **0.1.1**.
- Version minimale déclarée : **QGIS 3.28**.
- Version maximale déclarée : **QGIS 3.99**.
- L'interface est affichée en français lorsque la langue du système est le français ; l'anglais est utilisé pour les autres langues.

### Historique des versions

- **0.1.1** – Adaptation de l'interface à la langue du système : les libellés du menu, de la barre d'outils et de l'algorithme de traitement sont affichés en français lorsque le système est en français. L'anglais reste utilisé pour les autres langues. Aucune modification du traitement des données.
- **0.1.0** – Première version. Création de l'algorithme qui génère une entité par valeur renseignée dans les champs sélectionnés, en conservant la géométrie complète de l'entité source. Ajout de l'accès depuis le menu Extensions, la barre d'outils et la boîte à outils Traitements. Prise en charge du modeleur graphique et des traitements par lots.

### Développement et vérification

Le dépôt contient un workflow de validation qui compile les sources Python, lance la découverte de tests avec `unittest` et exécute Bandit.

**Point à corriger dans le dépôt :** aucun dossier `tests/` ni test automatisé n'est présent dans l'arborescence actuelle, alors que le workflow exécute `python -m unittest discover -s tests -v`. Cette étape de CI échouera tant que les tests ne seront pas ajoutés ou que le workflow ne sera pas adapté. Le README ne présente donc pas cette suite comme une suite de tests existante.

Le contrôle de compilation peut être lancé localement avec :

```bash
python -m compileall -q multifield_feature_exploder
```

La compilation vérifie la syntaxe Python, mais ne remplace pas un test fonctionnel dans QGIS.

## English

**MultiField Feature Exploder** converts several membership fields into separate geographic features. For each input feature, every populated value in the selected fields creates an output feature with **the complete geometry of the source feature**.

> This is whole-geometry duplication, not a spatial split. A municipality polygon is copied once for every organization the municipality belongs to.

### Example with fictional data

**Input**

| MUNICIPALITY | WATER_SYNDICATE_1 | WATER_SYNDICATE_2 | WATER_SYNDICATE_3 |
|---|---|---|---|
| Municipality Alpha | Blue Syndicate | Green Syndicate | Orange Syndicate |
| Municipality Beta | Blue Syndicate | *(empty)* | *(empty)* |
| Municipality Gamma | *(empty)* | Green Syndicate | Orange Syndicate |

**Output**

| MUNICIPALITY | SYNDICATE |
|---|---|
| Municipality Alpha | Blue Syndicate |
| Municipality Alpha | Green Syndicate |
| Municipality Alpha | Orange Syndicate |
| Municipality Beta | Blue Syndicate |
| Municipality Gamma | Green Syndicate |
| Municipality Gamma | Orange Syndicate |

Every output row keeps the original municipality geometry. Selected fields are removed and replaced with one output field; all other attributes are retained.

### Processing rules

1. Choose a vector layer containing points, lines or polygons.
2. Select one or more fields containing the values to explode.
3. Enter the name of the text field that will receive the extracted values.
4. Run the algorithm and choose the desired output destination.

The algorithm applies these rules:

- Each non-empty value in a selected field creates one output feature.
- Values are converted to text, with leading and trailing whitespace removed.
- Repeated values in different selected fields create repeated output features; values are not deduplicated.
- QGIS NULL, Python None, empty strings and whitespace-only strings are treated as empty.
- If **all** selected fields are empty for an input feature, one output feature is still created. Its output field contains the literal text `NULL`.
- Selected fields are removed from the output attribute structure and replaced by the requested text field. All other fields and their values are retained.
- The output field name must not conflict with a field that will be retained. It may reuse the name of a selected field because that field is removed.
- The source geometry type, geometry and CRS are passed through to the output.

### Using the plugin in QGIS

The tool is available from the **Plugins → MultiField Feature Exploder** menu, its toolbar icon and the **Processing** toolbox.

The menu and toolbar actions open the native Processing algorithm dialog. Because this is a QGIS Processing algorithm, it can also be used in the graphical modeler and in batch processing.

**Algorithm ID:** `multifield_feature_exploder:explode_features_by_multiple_fields`.

### Installation

1. Download `multifield_feature_exploder.zip` from the [Releases page](https://github.com/shenri52/qgis-MultiField-Feature-Exploder/releases).
2. In QGIS, open **Plugins → Manage and Install Plugins → Install from ZIP**.
3. Select the downloaded archive.

The GitHub Actions workflow builds and attaches this archive to every published Release. It does not publish the plugin directly to the official QGIS plugin repository; that upload remains a separate step.

### Compatibility and language

- Plugin version: **0.1.1**.
- Declared minimum version: **QGIS 3.28**.
- Declared maximum version: **QGIS 3.99**.
- The interface is displayed in French when the system locale is French; English is used for other locales.

### Version history

- **0.1.1** – Localized the interface according to the system language: menu, toolbar and Processing algorithm labels are displayed in French on French systems. English remains the default for other languages. No change to data processing behavior.
- **0.1.0** – Initial release. Added the algorithm that creates one feature for each populated value in the selected fields while preserving the complete source geometry. Added access from the Plugins menu, toolbar and Processing toolbox. Supports the graphical modeler and batch processing.

### Development and validation

The repository includes a validation workflow that compiles Python sources, runs test discovery with `unittest` and executes Bandit.

**Repository issue to address:** the current repository tree contains no `tests/` directory or automated tests, although the workflow runs `python -m unittest discover -s tests -v`. This CI step will fail until tests are added or the workflow is updated. This README therefore does not describe an automated test suite as currently available.

Run the Python syntax check locally with:

```bash
python -m compileall -q multifield_feature_exploder
```

Compilation checks Python syntax but does not replace functional testing in QGIS.

## License

GPL-2.0-or-later. See [LICENSE](multifield_feature_exploder/LICENSE).
