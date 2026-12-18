---
authors:
  - name: Joel Lüthi
    github: jluethi
    affiliation: BioVisionCenter Zurich
    role: Co-author
    date: "2026-11-30"
  - name: Lorenzo Cerrone
    github: lorenzocerrone
    affiliation: BioVisionCenter Zurich
    role: Co-author
    date: "2026-11-30"
  - name: Melissa Linkert
    github: melissalinkert
    affiliation: Glencoe
    role: Co-author
    date: "2026-11-30"
  - name: Sébastien Besson
    github: sbesson
    affiliation: Glencoe
    role: Co-author
    date: "2026-11-30"
  - name: Sebastian Rhode
    github: sebi06
    affiliation: Zeiss
    role: Co-author
    date: "2026-11-30"
  - name: Wouter-Michiel Vierdag
    github: melonora
    affiliation: Cellonautica Inc
    role: Co-author
    date: "2026-11-30"
  - name: Max Hess
    github: MaksHess
    affiliation: Friedrich Mischer Institute for Biomedical Research
    role: Co-author
    date: "2026-11-30"
  - name: Frank Hugenroth
    github: frankenburgh1024
    affiliation: Evident
    role: Co-author
    date: "2026-11-30"
manual_status: draft
description: HCS traits for RFC-8 collections
date: "2026-11-30"
---

# RFC-8 sub-RFC: High Content Screening (HCS)

Expressing plates, wells, acquisitions and grid layouts with RFC-8 collections and traits

## Status

```{rfc-status}
```

Draft. This sub-RFC targets **RFC-8 v3**, which is still in progress.
It builds on the RFC-8 features listed under [Dependencies on RFC-8 v3](#dependencies-on-rfc-8-v3), some of which are open pull requests.

## Overview

This sub-RFC defines how high content screening (HCS) data is expressed with the collections and traits of [RFC-8](https://ngff.openmicroscopy.org/rfc/8/versions/v2-2026-11/index.html).
It defines four trait types (`plate`, `well`, `grid` and `acquisition`).
It also proposes one addition to RFC-8: [trait references](#trait-references-proposed-rfc-8-addition), which let a node carry a trait that is declared on another node.
Together they provide a new home for all HCS metadata of OME-Zarr 0.6, with the same fields optional as before.

The traits are deliberately minimal.
They give each part of a plate (the plate, its wells, the nodes in its wells and its acquisitions) a stable identity that other traits, e.g. from extensions, can reference to attach further metadata.

## Background

OME-Zarr 0.6 stores HCS metadata in two places (see [RFC-8 user story 5](https://ngff.openmicroscopy.org/rfc/8/versions/v2-2026-11/index.html#high-content-screening-hcs-plates)):

- [`ome.plate`](https://ngff.openmicroscopy.org/specifications/0.6/index.html#plate-metadata) on the plate group: rows, columns, the list of wells with their paths and indices, the acquisitions, and plate-level counts.
- [`ome.well`](https://ngff.openmicroscopy.org/specifications/0.6/index.html#well-metadata) on each well group: the list of images in the well, each with its path and an optional acquisition ID.

The fixed `plate/row/column/image` directory hierarchy and the fixed key lists make it hard to:

- group several related images within a well, e.g. raw images, labels and processing intermediates of the same region,
- attach further metadata to a plate, a well, an image or an acquisition, e.g. instrument settings or compound annotations,
- express the layout of images within a well, or
- reuse the grid layout of a plate for other gallery-like collections ([RFC-8 user story 10](https://ngff.openmicroscopy.org/rfc/8/versions/v2-2026-11/index.html#gallery-grid-views)).

RFC-8 provides collections, node references, locators and traits.
This sub-RFC maps the 0.6 HCS metadata onto these building blocks.

## Proposal

### Dependencies on RFC-8 v3

This sub-RFC uses the following RFC-8 v3 features:

| Feature | Used for | RFC-8 status |
| - | - | - |
| OME-Zarr envelope (`ome.content`) | All examples | Merged ([#70](https://github.com/ome/ngff-rfc8-revisions/pull/70)) |
| `Locator` interface (`ref` with `zarr`, `relative`, `json` and `id` steps) | Node references, grid elements, acquisition references | Open ([#71](https://github.com/ome/ngff-rfc8-revisions/pull/71)) |
| Inline nodes and node references | Wells in a plate, nodes in a well, inline sub-collections in a well, acquisition trait references on node references | Open ([#72](https://github.com/ome/ngff-rfc8-revisions/pull/72)), adapted to use `ref` from #71 |
| Terminology: interface, type, extension point | Section structure and wording | Open ([#73](https://github.com/ome/ngff-rfc8-revisions/pull/73)) |
| Trait references | Images referencing the acquisitions of their plate | Proposed by this sub-RFC, see [Trait references](#trait-references-proposed-rfc-8-addition) |

The terms *interface*, *type* and *extension point* are used as defined in the RFC-8 Terminology section (proposed in [#73](https://github.com/ome/ngff-rfc8-revisions/pull/73)).
All types defined here are types of the RFC-8 `Trait` interface.
The `grid` and `acquisition` traits also conform to the `Declaration` interface, so that they can be referenced by their `id`.

Keys use snake_case, as RFC-8 is expected to switch to snake_case (see the snake_case sub-RFC).
Keys defined by RFC-8 itself (e.g. `coordinateSystems`) appear in the examples with their current spelling.

> **Note on type identifiers.** The four trait types use single-word built-in type values (`plate`, `well`, `grid`, `acquisition`) for now.
> They could equally be defined as URI-identified types of an HCS extension (e.g. `https://ngff.openmicroscopy.org/hcs/plate`), following the RFC-8 [extension mechanism](https://ngff.openmicroscopy.org/rfc/8/versions/v2-2026-11/index.html#extension-and-custom-type-identifiers).
> See [Open questions](#open-questions).

### Structure

A plate is a `collection` node with a `plate` trait and a `grid` trait.
Its `nodes` are node references to the wells.
Each well is a `collection` node with a `well` trait, whose `nodes` hold the content of the well.
Typically these are images (`multiscale` nodes), or collections that group related nodes (e.g. an image and its labels).
The well does not restrict the node types it holds, so that other data associated with the images can be added in the future.
Following [ome/ngff#137](https://github.com/ome/ngff/pull/137), this sub-RFC does not call the images in a well fields of view: one image may contain a single field of view of the microscope, several stitched fields, or a whole well.
Optionally, the plate collection carries one `acquisition` trait per acquisition.
Multiscales that hold acquired data then carry a trait reference to one of them, on their own root node or on their node reference in the well.
This is only required if the plate declares more than one acquisition.

```
plate.zarr/                      collection: plate, grid and acquisition traits
├── zarr.json                    nodes: node references to wells
├── A/                           plain Zarr group, no OME-Zarr metadata
│   └── 01/                      collection: well trait (+ optional grid trait)
│       ├── zarr.json            nodes: content of the well, e.g. images
│       ├── 0/                   multiscale: trait reference → acquisition trait of the plate
│       │   └── zarr.json
│       └── 1/
└── B/
    └── ...
```

Only the `zarr.json` of the plate, its wells and its leaf nodes carry OME-Zarr metadata.
The trait types are summarized below.

| Type | Interface | Allowed on | Has `id` | Purpose |
| - | - | - | - | - |
| [`grid`](#grid-trait-type) | Trait (and Declaration) | collection | yes | Places child nodes in a 2D grid of rows and columns |
| [`plate`](#plate-trait-type) | Trait | collection | no | Marks a collection as a plate |
| [`well`](#well-trait-type) | Trait | collection | no | Marks a collection as a well |
| [`acquisition`](#acquisition-trait-type) | Trait (and Declaration) | plate collection; leaf nodes and their node references via trait references | yes, where declared | Describes one acquisition; images reference the acquisition they were acquired in |

(grid-trait-type)=
### `grid` Trait type

A `grid` trait places nodes of a collection in a two-dimensional grid of rows and columns.
It is used by the `plate` trait for the well layout and by the `well` trait for the layout of the nodes within a well.
A `grid` trait on its own, i.e. without a `plate` or `well` trait referencing it, describes a gallery layout of the collection.

The grid is a separate trait, rather than part of the `plate` trait as in 0.6, so that grid layouts can be used for more than HCS plates.
This came up as a relevant use case in the RFC-8 HCS discussions: the same trait describes the layout of wells in a plate, of images within a well, and of images in a gallery view ([RFC-8 user story 10](https://ngff.openmicroscopy.org/rfc/8/versions/v2-2026-11/index.html#gallery-grid-views)).

A `grid` trait conforms to the `Declaration` interface, so that `plate` and `well` traits can reference it by its `id`.

```jsonc
{
  "type": "grid",
  "id": "000002",
  "rows": [{"name": "A"}, {"name": "B"}],
  "columns": [{"name": "01"}, {"name": "02"}],
  "elements": [
    {"row": 0, "column": 0, "node": [{"type": "id", "id": "000010"}]},
    {"row": 1, "column": 1, "node": [{"type": "id", "id": "000011"}]}
  ]
}
```

#### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"grid"`. |
| `"id"` | string | yes | Value MUST follow the RFC-8 ID rules. |
| `"rows"` | array | yes | Value MUST be an array of grid line objects. The position in the array is the row index. |
| `"columns"` | array | yes | Value MUST be an array of grid line objects. The position in the array is the column index. |
| `"elements"` | array | yes | Value MUST be an array of grid element objects. |

A **grid line** object (an entry of `rows` or `columns`) has the following field:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"name"` | string | no | Value MUST be a non-empty string. Names MUST be unique within `rows` and within `columns`. |

A **grid element** object has the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"row"` | integer | yes | Value MUST be a 0-based index into `rows`. |
| `"column"` | integer | yes | Value MUST be a 0-based index into `columns`. |
| `"node"` | array | yes | Value MUST be a locator consisting of a single `id` step that locates a node in the `nodes` field of the collection carrying the grid. |

#### Rules

- A `grid` trait MUST only be carried by a `collection` node.
- `rows` and `columns` MUST list every row and column of the layout, including rows and columns without elements.
- Each node MUST appear at most once in the `elements` of a grid.
- A grid cell MAY hold more than one element, unless the trait referencing the grid forbids it.
  E.g. the images of two multiplexing cycles of the same area occupy the same cell of a well's grid.
- Nodes of the collection that are not in `elements` are not placed in the grid.
- A grid only defines the topology of the layout. Physical positions, spacing and sizes are out of scope (see [Future possibilities](#future-possibilities)).

(plate-trait-type)=
### `plate` Trait type

A `plate` trait marks a collection as an HCS plate.
It references the `grid` trait that places the wells.
The acquisitions of the plate are separate [`acquisition`](#acquisition-trait-type) traits of the plate collection.

```jsonc
{
  "type": "plate",
  "name": "Plate 1",
  "grid": [{"type": "id", "id": "000002"}],
  "field_count": 2
}
```

#### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"plate"`. |
| `"grid"` | array | yes | Value MUST be a locator consisting of a single `id` step that locates a `grid` trait of the same collection node. |
| `"name"` | string | no (SHOULD) | Name of the plate. |
| `"field_count"` | integer | no | Value MUST be a positive integer. Carried over from 0.6: the maximum number of images in any well of the plate. |

#### Rules

- A `plate` trait MUST only be carried by a `collection` node, which MUST also carry the referenced `grid` trait.
- Every element of the plate grid MUST locate a node reference to a `collection` whose root node carries a [`well`](#well-trait-type) trait.
- Every cell of the plate grid MUST hold at most one element.
- Every row and column of the plate grid MUST have a `name`, e.g. `A` for a row and `01` for a column.
  Names are optional for grids in general, but wells of a plate are identified by their row and column names, and 0.6 requires them.
  Names MUST only contain the characters `a-z`, `A-Z` and `0-9`, and are case-sensitive.
  Row names SHOULD NOT differ from each other only by case, and neither should column names, to support case-insensitive file systems.
- The plate collection MAY contain further nodes that are not wells and not placed in the grid, e.g. plate-level overview images or tables.
- The plate collection MAY carry `acquisition` traits, one per acquisition of the plate.
  If it carries more than one, the images in its wells MUST reference them as described in the [`acquisition` Trait type](#acquisition-trait-type) section.

#### Storage layout

Locators allow wells and their nodes to be stored anywhere.
Writers MAY use the 0.6 layout, e.g. for compatibility with tools that expect it:
each well is a Zarr group at `<row name>/<column name>` below the plate group, and the nodes of the well are stored below the well group.
The intermediate row groups are plain Zarr groups without OME-Zarr metadata.
In this layout, a row group SHOULD NOT exist if the row contains no wells, and a well group SHOULD NOT exist if the well has no nodes.

(well-trait-type)=
### `well` Trait type

A `well` trait marks a collection as a well of a plate.
The `nodes` of the well collection hold the content of the well, typically images.
If they are arranged in a grid, the well collection carries its own `grid` trait for the layout within the well, next to the `well` trait, and the `well` trait references it.
The plate grid is never referenced from a well: the position of the well in the plate is only defined by the plate grid.

```jsonc
{"type": "well", "name": "A01", "grid": [{"type": "id", "id": "000004"}]}
```

#### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"well"`. |
| `"name"` | string | no | Name of the well, e.g. `"A01"`. |
| `"grid"` | array | no | Value MUST be a locator consisting of a single `id` step that locates a `grid` trait of the same well collection node (not the plate grid). If present, that grid defines the layout of the nodes within the well. |

#### Rules

- A `well` trait MUST only be carried by a `collection` node.
- The `nodes` of a well MAY be of any node type.
  Typically they are `multiscale` nodes, or collections that group related nodes, e.g. an image and its labels.
- The position of a well in the plate is defined by the plate grid only.


(trait-references)=
### Trait references (proposed RFC-8 addition)

RFC-8 stores each trait inline in the `traits` of the node it describes.
This sub-RFC proposes that a node can also carry a **trait reference**: an entry in its `traits` that includes a trait declared on another node.
This mirrors the node references of RFC-8, where an entry in `nodes` includes a node stored in another document.

```jsonc
"traits": [
  {"type": "acquisition", "ref": [{"type": "zarr", "path": "../../.."}, {"type": "id", "id": "000003"}]}
]
```

#### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be the `type` of the referenced trait. |
| `"ref"` | array | yes | Value MUST be a locator that locates a trait with an `id`. |

A trait reference MUST NOT contain any other fields.

#### Rules

- Readers tell an inline trait and a trait reference apart by the `ref` field. Trait types therefore MUST NOT define a field named `ref`.
- The located trait MUST be an inline trait with the same `type` and an `id`, i.e. a trait that conforms to the `Declaration` interface.
  Implementations MUST report an error if it is not.
- A trait reference applies the referenced trait to the node that carries the reference, as if the trait were stored inline on that node.
  The referenced trait also still applies to the node that declares it.
- Readers that do not understand the `type` of a trait reference MAY ignore it without resolving it.
- Trait references only appear in `traits` lists. A field of a trait that references another trait holds a plain locator, e.g. the `grid` field of `plate` and `well` traits, as for other references held in fields in RFC-8.
- The locator of a trait reference is not a node locator, so it MAY point back to an enclosing document, e.g. from an image to its plate.
- A trait type MAY restrict whether, and from which nodes, its traits can be referenced.

(acquisition-trait-type)=
### `acquisition` Trait type

An `acquisition` trait describes one acquisition, e.g. one imaging run or one cycle of a multiplexing experiment.
The plate collection declares each acquisition of the plate with one inline `acquisition` trait.
Images that were acquired in an acquisition MAY carry a [trait reference](#trait-references-proposed-rfc-8-addition) to it, and MUST do so if the plate declares more than one acquisition.

```jsonc
// on the plate collection
{"type": "acquisition", "id": "000003", "name": "Cycle 1", "maximum_field_count": 2, "start_time": 1732960800}

// on an image of the plate, e.g. plate.zarr/A/01/0
{"type": "acquisition", "ref": [{"type": "zarr", "path": "../../.."}, {"type": "id", "id": "000003"}]}

// or on the node reference to that image, in the well plate.zarr/A/01
{"type": "acquisition", "ref": [{"type": "zarr", "path": "../.."}, {"type": "id", "id": "000003"}]}
```

#### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"acquisition"`. |
| `"id"` | string | yes | Value MUST follow the RFC-8 ID rules. Replaces the integer `id` of 0.6. Required wherever the acquisition is declared, i.e. on every inline `acquisition` trait; trait references have no `id`. |
| `"name"` | string | no (SHOULD) | Name of the acquisition. |
| `"description"` | string | no | Description of the acquisition. |
| `"maximum_field_count"` | integer | no | Value MUST be a positive integer. The maximum number of images of this acquisition in any collection, e.g. in any well of a plate. Generalizes `maximumfieldcount` of 0.6. |
| `"start_time"` | integer | no | Value MUST be an epoch timestamp of the start of the acquisition. |
| `"end_time"` | integer | no | Value MUST be an epoch timestamp of the end of the acquisition. |

<!-- TODO: timestamp unit and format, see Open questions -->

#### Rules

- On a collection, an `acquisition` trait declares an acquisition of the data in the collection.
  On a leaf node, inline or through a trait reference, it states that the node was acquired in that acquisition.
- The `acquisition` traits of a plate MUST be carried inline by the plate collection.
  A plate collection carries one `acquisition` trait per acquisition, so it MAY carry several traits of this type.
- An image of a plate refers to its acquisition with a trait reference to an `acquisition` trait of the plate.
  The trait reference MAY be stored in either or both of two places:
  - on the image itself, i.e. on the root node of the multiscale's metadata document.
    The image then knows its acquisition when it is opened on its own, or through another collection than the plate.
  - on the node reference to the image in the well, including node references in inline sub-collections of the well.
    This allows building a plate from existing images without modifying them, e.g. read-only or shared data.
- If both places carry an acquisition trait reference, the one on the node reference applies when the image is read through the well, following the RFC-8 rules for traits of node references ([#72](https://github.com/ome/ngff-rfc8-revisions/pull/72)).
  The two SHOULD reference the same acquisition.
- A leaf node, as read through its well, MUST have at most one `acquisition` trait, inline or as a trait reference.
- If the plate carries more than one `acquisition` trait, every multiscale in its wells that holds acquired image data MUST have a trait reference to one of them, on the image or on its node reference.
  If the plate carries a single `acquisition` trait, or none, acquisition trait references are optional: all images belong to the single acquisition, if one is declared.
  Leaf nodes holding derived data, e.g. labels, MAY carry one.
  This follows 0.6, where the `acquisition` of a well image MUST be present if the plate has several acquisitions.
  In 0.6, labels were stored inside their image and shared its acquisition implicitly. Here they can be separate nodes of the well, whose acquisition follows from the image they were derived from.
- Different leaf nodes of the same well, and of the same sub-collection, MAY reference different acquisitions.
- Outside a plate, a leaf node MAY carry an inline `acquisition` trait, e.g. a standalone image that records its acquisition.

The locator of the trait reference resolves relative to the document that contains it, and usually points up to the plate:
`../../..` from the image `plate.zarr/A/01/0`, or `../..` from its node reference in the well `plate.zarr/A/01`.

### IDs and references

This sub-RFC adds IDs only where an object is the target of a reference.
Nodes already have IDs (required by RFC-8), so plates, wells and the nodes in wells are referenced through their nodes.
A trait has an `id` only if it has to be referenced as a trait, not through the node that carries it. This is the case when:

- a node can carry more than one trait of its type, so the node ID cannot tell them apart, e.g. the `acquisition` traits of a plate or several `grid` traits of one collection, or
- the trait is the target of a locator, e.g. in the `grid` field of `plate` and `well` traits, or of a [trait reference](#trait-references-proposed-rfc-8-addition).

A node carries at most one `plate` or `well` trait, so these traits have no `id`: the ID of the node identifies the plate or well.

A well, and a node in a well, have an ID in two documents: the ID of its node reference in the referencing document, and the ID of its root node in its own document.
This sub-RFC follows RFC-8 on whether the two IDs may differ (see [#72](https://github.com/ome/ngff-rfc8-revisions/pull/72)).
The examples use the same ID in both documents.

| Object | Has `id`? | Referenced from |
| - | - | - |
| Plate collection, well collections, nodes in wells (nodes and node references) | yes, required by RFC-8 | Grid elements, extension traits |
| `grid` trait | yes | `grid` field of `plate` and `well` traits |
| `acquisition` traits | yes | Trait references on images, extension traits |
| `plate` and `well` traits, trait references | no | Referenced through the node that carries them |
| Grid rows and columns | no | Addressed by index within a grid |
| Grid elements | no | Addressed through the node they place |

The parts of a plate are minimal on purpose: further metadata about them is added by other traits, e.g. from extensions, that reference them with locators.
For example, an extension may describe the instrument settings of each acquisition, or the compound and concentration in each well, in a single trait on the plate collection that references the acquisitions and wells it describes.

The table shows the locator for each part.
The columns depend on where the referencing trait is stored: in the plate document (`plate.zarr/zarr.json`), or in any other document.
Locators resolve relative to the document that contains them, and `<plate>`, `<well>` and `<node>` stand for the relative path to the plate, well or node group.

| Target | Locator, from the plate document | Locator, from elsewhere |
| - | - | - |
| An acquisition | `[{"type": "id", "id": "<acquisition id>"}]` | `[{"type": "zarr", "path": "<plate>"}, {"type": "id", "id": "<acquisition id>"}]` |
| A well | `[{"type": "id", "id": "<id of the well's node reference>"}]` | `[{"type": "zarr", "path": "<well>"}]` |
| A node in a well, e.g. an image | `[{"type": "zarr", "path": "./A/01"}, {"type": "id", "id": "<id of the node's node reference>"}]` | `[{"type": "zarr", "path": "<node>"}]` |

Acquisitions and the node references of wells are declared in the plate document, so an `id` step is enough to locate them from there.
A node in a well is not declared in the plate document but in the well document, so its locator first opens the well (here `./A/01`) and then selects the node by its `id`.
A locator without a final `id` step locates the root node of the opened document, e.g. the well collection or the image itself.

Instead of referencing it, a trait that attaches metadata to a single well or to a single node in a well MAY also be carried by that node directly, or by its node reference.
The node reference of a well is in the `nodes` of the plate, and the node reference of a node in a well is in the `nodes` of the well.
A trait on a node reference applies only when the node is read through that collection (see RFC-8, context of a node reference, [#72](https://github.com/ome/ngff-rfc8-revisions/pull/72)).
See [Extension traits referencing a plate](#extension-traits-referencing-a-plate) for an example.

### Type tiers

| Type name | Type of… | Tier | Origin |
| - | - | - | - |
| `plate` | Trait | Recommended type | This sub-RFC |
| `well` | Trait | Recommended type | This sub-RFC |
| `grid` | Trait | Recommended type | This sub-RFC |
| `acquisition` | Trait | Recommended type | This sub-RFC |

## Examples

All examples belong to one plate, `plate.zarr`, with two rows (`A`, `B`), three columns (`01`–`03`) and four wells.
This plate mixes very different kinds of wells for illustrative purposes.
We expect real plates to have more consistent wells in most cases, but readers should not assume that all wells of a plate are structured the same way.
The examples could equally be written as separate plates, each showcasing one kind of well.
IDs are unique per metadata document, so different documents may reuse short IDs such as `"000002"`.
In these examples, the root node of each well and image document has the same `id` as its node reference in the plate or well, e.g. the well `A/01` is `000010` in both the plate and the well document. RFC-8 does not require this.

| Well | Example |
| - | - |
| A/01 | [Well containing multiscales, without grid layout](#well-containing-multiscales-without-grid-layout) |
| A/02 | [Well with grid layout](#well-with-grid-layout) |
| B/01 | [Multiplexing: one area acquired in two cycles](#multiplexing-one-area-acquired-in-two-cycles) |
| B/02 | [Well containing sub-collections](#well-containing-sub-collections) |

### Plate

`plate.zarr/zarr.json`:

```jsonc
{
  "zarr_format": 3,
  "node_type": "group",
  "attributes": {
    "ome": {
      "version": "0.x",
      "content": {
        "type": "collection",
        "id": "000001",
        "name": "Plate 1",
        "traits": [
          {
            "type": "plate",
            "name": "Plate 1",
            "grid": [{"type": "id", "id": "000002"}],
            "field_count": 2
          },
          {
            "type": "acquisition",
            "id": "000003",
            "name": "Cycle 1",
            "maximum_field_count": 2,
            "start_time": 1732960800
          },
          {
            "type": "acquisition",
            "id": "000004",
            "name": "Cycle 2",
            "maximum_field_count": 1,
            "start_time": 1733047200
          },
          {
            "type": "grid",
            "id": "000002",
            "rows": [{"name": "A"}, {"name": "B"}],
            "columns": [{"name": "01"}, {"name": "02"}, {"name": "03"}],
            "elements": [
              {"row": 0, "column": 0, "node": [{"type": "id", "id": "000010"}]},
              {"row": 0, "column": 1, "node": [{"type": "id", "id": "000011"}]},
              {"row": 1, "column": 0, "node": [{"type": "id", "id": "000012"}]},
              {"row": 1, "column": 1, "node": [{"type": "id", "id": "000013"}]}
            ]
          }
        ],
        "nodes": [
          {"type": "collection", "id": "000010", "name": "A01", "ref": [{"type": "zarr", "path": "./A/01"}]},
          {"type": "collection", "id": "000011", "name": "A02", "ref": [{"type": "zarr", "path": "./A/02"}]},
          {"type": "collection", "id": "000012", "name": "B01", "ref": [{"type": "zarr", "path": "./B/01"}]},
          {"type": "collection", "id": "000013", "name": "B02", "ref": [{"type": "zarr", "path": "./B/02"}]}
        ]
      }
    }
  }
}
```

Column `03` has no wells, but is listed so that the grid has the physical dimensions of the plate.

### Well containing multiscales, without grid layout

`plate.zarr/A/01/zarr.json`, a well with two images and no image layout:

```jsonc
{
  "zarr_format": 3,
  "node_type": "group",
  "attributes": {
    "ome": {
      "version": "0.x",
      "content": {
        "type": "collection",
        "id": "000010",
        "name": "A01",
        "traits": [{"type": "well", "name": "A01"}],
        "nodes": [
          {"type": "multiscale", "id": "000002", "name": "Image 0", "ref": [{"type": "zarr", "path": "./0"}]},
          {"type": "multiscale", "id": "000003", "name": "Image 1", "ref": [{"type": "zarr", "path": "./1"}]}
        ]
      }
    }
  }
}
```

`plate.zarr/A/01/0/zarr.json`, the first image, acquired in cycle 1. It carries a trait reference to the `acquisition` trait `000003` of the plate:

```jsonc
{
  "zarr_format": 3,
  "node_type": "group",
  "attributes": {
    "ome": {
      "version": "0.x",
      "content": {
        "type": "multiscale",
        "id": "000002",
        "name": "A01 image 0",
        "traits": [
          // trait reference to the acquisition trait of the plate
          {"type": "acquisition", "ref": [{"type": "zarr", "path": "../../.."}, {"type": "id", "id": "000003"}]}
        ],
        "coordinateSystems": [...],
        "coordinateTransformations": [...],
        "data": [...]
      }
    }
  }
}
```

Alternatively, the well can carry the trait reference on its node reference to the image, leaving `plate.zarr/A/01/0/zarr.json` unchanged:

```jsonc
// plate.zarr/A/01/zarr.json, nodes[]
{
  "type": "multiscale",
  "id": "000002",
  "name": "Image 0",
  "ref": [{"type": "zarr", "path": "./0"}],
  "traits": [
    {"type": "acquisition", "ref": [{"type": "zarr", "path": "../.."}, {"type": "id", "id": "000003"}]}
  ]
}
```

### Well with grid layout

`plate.zarr/A/02/zarr.json`, a well with two images side by side.
The well collection carries a second `grid` trait (`000004`, declared in the well document), separate from the plate grid, that places its images.
The images carry acquisition trait references as in the previous example.

```jsonc
{
  "zarr_format": 3,
  "node_type": "group",
  "attributes": {
    "ome": {
      "version": "0.x",
      "content": {
        "type": "collection",
        "id": "000011",
        "name": "A02",
        "traits": [
          {"type": "well", "name": "A02", "grid": [{"type": "id", "id": "000004"}]},
          {
            "type": "grid",
            "id": "000004",
            "rows": [{"name": "0"}],
            "columns": [{"name": "0"}, {"name": "1"}],
            "elements": [
              {"row": 0, "column": 0, "node": [{"type": "id", "id": "000002"}]},
              {"row": 0, "column": 1, "node": [{"type": "id", "id": "000003"}]}
            ]
          }
        ],
        "nodes": [
          {"type": "multiscale", "id": "000002", "name": "Image 0", "ref": [{"type": "zarr", "path": "./0"}]},
          {"type": "multiscale", "id": "000003", "name": "Image 1", "ref": [{"type": "zarr", "path": "./1"}]}
        ]
      }
    }
  }
}
```

### Multiplexing: one area acquired in two cycles

`plate.zarr/B/01/zarr.json`, a well where the same area was imaged in two cycles of a multiplexing experiment:

```jsonc
{
  "zarr_format": 3,
  "node_type": "group",
  "attributes": {
    "ome": {
      "version": "0.x",
      "content": {
        "type": "collection",
        "id": "000012",
        "name": "B01",
        "traits": [{"type": "well", "name": "B01"}],
        "nodes": [
          {"type": "multiscale", "id": "000002", "name": "Cycle 1", "ref": [{"type": "zarr", "path": "./0"}]},
          {"type": "multiscale", "id": "000003", "name": "Cycle 2", "ref": [{"type": "zarr", "path": "./1"}]}
        ]
      }
    }
  }
}
```

The two images reference different acquisitions of the plate.
In `plate.zarr/B/01/0/zarr.json`:

```jsonc
"traits": [
  {"type": "acquisition", "ref": [{"type": "zarr", "path": "../../.."}, {"type": "id", "id": "000003"}]}
]
```

In `plate.zarr/B/01/1/zarr.json`:

```jsonc
"traits": [
  {"type": "acquisition", "ref": [{"type": "zarr", "path": "../../.."}, {"type": "id", "id": "000004"}]}
]
```

If the well had a grid, both images would be elements of the same grid cell.
A `scene` trait on the well could register cycle 2 to cycle 1.

### Well containing sub-collections

`plate.zarr/B/02/zarr.json`, a well with two sub-collections.
Each sub-collection is an inline `collection` that groups an image and its label image.
A `scene` trait on the well places the second sub-collection 1000 µm to the right (in x) of the first one.

The sub-collections are inline, so they are part of the well document and have no Zarr group of their own.
All locators in the well document resolve relative to the well group `plate.zarr/B/02`.
The multiscales of the first sub-collection are stored at `./0/image` and `./0/nuclei`, where `0` is a plain Zarr group without OME-Zarr metadata.

Each multiscale declares its own coordinate system, named `physical`, with the ID `000020` in its own document:

```jsonc
// plate.zarr/B/02/0/image/zarr.json, and likewise for the other three multiscales
"coordinateSystems": [
  {
    "type": "coordinate_system",
    "id": "000020",
    "name": "physical",
    "axes": [
      {"name": "y", "type": "space", "unit": "micrometer"},
      {"name": "x", "type": "space", "unit": "micrometer"}
    ]
  }
]
```

```jsonc
{
  "zarr_format": 3,
  "node_type": "group",
  "attributes": {
    "ome": {
      "version": "0.x",
      "content": {
        "type": "collection",
        "id": "000013",
        "name": "B02",
        "traits": [
          {"type": "well", "name": "B02"},
          {
            "type": "scene",
            "coordinateSystems": [
              {
                "type": "coordinate_system",
                "id": "000010",
                "name": "well",
                "axes": [
                  {"name": "y", "type": "space", "unit": "micrometer"},
                  {"name": "x", "type": "space", "unit": "micrometer"}
                ]
              }
            ],
            "coordinateTransformations": [
              {
                "type": "identity",
                "input": [{"type": "zarr", "path": "./0/image"}, {"type": "id", "id": "000020"}],
                "output": [{"type": "id", "id": "000010"}]
              },
              {
                "type": "identity",
                "input": [{"type": "zarr", "path": "./0/nuclei"}, {"type": "id", "id": "000020"}],
                "output": [{"type": "id", "id": "000010"}]
              },
              {
                "type": "translation",
                "translation": [0, 1000],
                "input": [{"type": "zarr", "path": "./1/image"}, {"type": "id", "id": "000020"}],
                "output": [{"type": "id", "id": "000010"}]
              },
              {
                "type": "translation",
                "translation": [0, 1000],
                "input": [{"type": "zarr", "path": "./1/nuclei"}, {"type": "id", "id": "000020"}],
                "output": [{"type": "id", "id": "000010"}]
              }
            ]
          }
        ],
        "nodes": [
          {
            "type": "collection",
            "id": "000002",
            "name": "Image 0",
            "nodes": [
              {"type": "multiscale", "id": "000003", "name": "image", "ref": [{"type": "zarr", "path": "./0/image"}]},
              {"type": "multiscale", "id": "000004", "name": "nuclei", "ref": [{"type": "zarr", "path": "./0/nuclei"}]}
            ]
          },
          {
            "type": "collection",
            "id": "000005",
            "name": "Image 1",
            "nodes": [
              {"type": "multiscale", "id": "000006", "name": "image", "ref": [{"type": "zarr", "path": "./1/image"}]},
              {"type": "multiscale", "id": "000007", "name": "nuclei", "ref": [{"type": "zarr", "path": "./1/nuclei"}]}
            ]
          }
        ]
      }
    }
  }
}
```

The `input` of each transformation locates the coordinate system of a multiscale, not the multiscale itself:
in a `scene`, RFC-8 requires `input` and `output` to reference coordinate systems.

The image `plate.zarr/B/02/0/image` carries an acquisition trait reference with the locator `[{"type": "zarr", "path": "../../../.."}, {"type": "id", "id": "000003"}]`.
The label image `nuclei` carries a label trait (defined by the Labels sub-RFC) and MAY carry an acquisition trait reference.
A grid of this well would place the sub-collections `000002` and `000005`.

### Extension traits referencing a plate

This example shows how extensions attach metadata to acquisitions and wells by referencing them.
The extensions and their fields are placeholders.

```jsonc
{
  "ome": {
    "version": "0.x",
    "extensionManifest": [
      {
        "id": "https://example.org/ngff/instrument/",
        "version": "0.1",
        "schemas": [{"type": "jsonschema", "url": "https://example.org/ngff/instrument/0.1/schema.json"}]
      },
      {
        "id": "https://example.org/ngff/compounds/",
        "version": "0.1",
        "schemas": [{"type": "jsonschema", "url": "https://example.org/ngff/compounds/0.1/schema.json"}]
      }
    ],
    "content": {
      "type": "collection",
      "id": "000001",
      "name": "Plate 1",
      "traits": [
        {"type": "plate", ...},
        {"type": "grid", ...},
        {"type": "acquisition", "id": "000003", ...},
        {"type": "acquisition", "id": "000004", ...},
        {
          // metadata per acquisition
          "type": "https://example.org/ngff/instrument/AcquisitionSettings",
          "acquisitions": [
            {"acquisition": [{"type": "id", "id": "000003"}], "objective": "20x", ...},
            {"acquisition": [{"type": "id", "id": "000004"}], "objective": "20x", ...}
          ]
        },
        {
          // metadata per well, referencing the node references of the wells
          "type": "https://example.org/ngff/compounds/WellTreatments",
          "wells": [
            {"well": [{"type": "id", "id": "000010"}], "compound": "DMSO", ...},
            {"well": [{"type": "id", "id": "000011"}], "compound": "Compound X", ...}
          ]
        }
      ],
      "nodes": [...]
    }
  }
}
```

Alternatively, a trait for a single well can be carried directly by the well's node reference in the plate:

```jsonc
{
  "type": "collection",
  "id": "000010",
  "name": "A01",
  "ref": [{"type": "zarr", "path": "./A/01"}],
  "traits": [{"type": "https://example.org/ngff/compounds/WellTreatment", "compound": "DMSO", ...}]
}
```

## Requirements

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [IETF RFC 2119](https://tools.ietf.org/html/rfc2119).

- Every piece of HCS metadata of OME-Zarr 0.6 has a home (see [Compatibility](#compatibility)).
- Fields that were optional in 0.6 stay optional.
- Parts of a plate (plate, wells, nodes in wells, acquisitions) can be referenced by other traits.
- IDs are only added where an object is the target of a reference.

<!-- TODO: further constraints, e.g. from archives (BIA, IDR) and viewers -->

## Stakeholders

<!-- TODO: facilitator, reviewers, consulted -->

- HCS viewer developers (e.g. napari, ViZarr, MoBIE)
- Workflow developers (e.g. Fractal)
- Image archives (e.g. IDR, BioImage Archive)
- Converters (e.g. bioformats2raw)
- Vendors of microscopes generating HCS data (e.g. Zeiss and Evident, who have participated in the discussion since the Zurich hackathon)

### Socialization

* [RFC-8 HCS subgroup at the 2026 OME-Zarr hackathon in Zurich](https://forum.image.sc/t/2026-ome-zarr-hackathon-zurich-rfc-8-hcs-plate-well-traits/123092)
* [Biweekly calls on the RFC-8 HCS spec](https://github.com/ome/ngff-rfc8-revisions/issues/45)

## Implementation

This sub-RFC has not been implemented yet.

<!-- TODO: reference implementation, conversion tool from 0.6 -->

## Drawbacks, risks, alternatives, and unknowns

### Alternatives considered

**Where acquisitions are declared and referenced.**
Acquisitions are declared once on the plate, as `acquisition` traits of the plate collection, and each multiscale carries a trait reference that points up to the plate.
Alternatives were:

- Declaring the acquisitions in an `acquisitions` list of the `plate` trait, as in 0.6, and giving each multiscale a separate leaf trait whose only field is a locator to one entry of that list.
  This needs no RFC-8 addition, but defines two different types named `acquisition`, and acquisitions cannot be used outside a plate.

- Allowing the acquisition trait reference only on the image, or only on its node reference in the well.
  On the image, the acquisition is known when the image is opened on its own; on the node reference, the image is not modified.
  This draft allows both, so that plates can be built from existing images.
- Declaring the full acquisition on every multiscale.
  This avoids upward references, but repeats the same acquisition in every well, and the plate-level list needs rules to stay consistent with it.
- Storing only the acquisition ID on the multiscale and resolving it against "the enclosing plate", as in 0.6.
  This is not resolvable without knowing the plate, and does not use the RFC-8 locator mechanism.

**Grid as a separate trait.**
The rows, columns and well positions are a separate `grid` trait, not fields of the `plate` trait as in 0.6.
Grid layouts came up as a relevant use case beyond HCS plates in the RFC-8 HCS discussions, e.g. for the layout of images within a well and for gallery views.
Keeping the grid in the `plate` trait would be closer to 0.6, but every other grid layout would need its own trait type.

**How the plate finds its grid.**
The `grid` trait has an `id` and the `plate` trait references it.
The alternative was an implicit rule that a `plate` trait uses the single `grid` trait of the same node.
That avoids an ID on a trait, but rules out several grids on one collection.

**How grid elements locate nodes.**
Grid elements locate nodes of the collection by `id`, so that the path of a well, or of a node in a well, is only stored once, in `nodes`.
Alternatives were locating the Zarr group by path (the path is then repeated and can disagree with `nodes`),
or a position trait on each node entry (no references, but the layout is spread across the node list).

**Plate and well as marker traits.**
Most content of a plate is in its `grid` and `acquisition` traits, so the `plate` and `well` traits are small.
They are kept because they state what a collection represents, which a grid cannot:
a collection with a `grid` trait may be a plate, a tissue microarray or an image gallery,
and readers such as plate viewers, archive ingest and per-well analysis depend on knowing that it is a plate.
The `plate` trait also adds the constraints of a plate to its grid (one well per cell, named rows and columns, elements that are wells), scopes the acquisitions of the plate, and is the place for future plate-level fields such as the plate format or barcode.
The `well` trait states that the nodes of a collection come from the same physical well, which plate grid elements require and readers aggregate by.

An alternative was to express a plate as a subtype of the `grid` trait that adds the plate constraints.
RFC-8 rejected subtyping for node types in favour of composing traits (see Abandoned Ideas, "Subtyped node types" in [RFC-8](https://ngff.openmicroscopy.org/rfc/8/versions/v2-2026-11/index.html)), and the same reasons apply to traits.
Subtyping would also need a trait inheritance mechanism that RFC-8 does not define.
A well cannot be a subtype of the grid at all, as most wells have no grid layout.

### Open questions

1. **Several traits of the same type on one node.** A plate collection carries one `acquisition` trait per acquisition. RFC-8 does not yet say whether a node may carry several traits of the same type.
   This also affects the RFC-8 rule for node references in a collection's `nodes`: a trait on the node reference replaces the trait of the same `type` on the referenced node. If the referenced node carries several traits of that type, does the node reference replace all of them, or only the one with the same `id`?
2. **Acquisitions as separate traits or as a list in the plate trait.** Should a plate declare its acquisitions as separate `acquisition` traits in its `traits` (this draft), or in a single `acquisitions` field of the `plate` trait, with an explicit list of acquisitions as in 0.6?
   A list keeps all plate metadata in one trait and avoids several traits of the same type on one node. Separate traits make acquisitions usable outside plates and let the images reference them with trait references.
3. **Trait references.** Should RFC-8 adopt [trait references](#trait-references-proposed-rfc-8-addition) as proposed here? Open points:
   reserving `ref` as a field name for all trait types,
   repeating the `type` on the reference so that readers can skip it without resolving it,
   whether any trait with an `id` can be referenced or only trait types that allow it,
   and how trait references combine with the traits of node references.
4. **Traits with IDs.** The `grid` and `acquisition` traits conform to the `Declaration` interface. RFC-8 does not yet say that a trait may be a declaration.
5. **Built-in or URI types.** Should the four trait types be built-in types, or URI-identified types of an official HCS extension?
6. **Several acquisitions per image.** Can a multiscale combine data from several acquisitions, e.g. after merging registered cycles? This would require several acquisition trait references on one node (see question 1).
7. **Image counts.** `field_count` and `maximum_field_count` keep their 0.6 names and meaning. Should they be renamed to image counts (e.g. `image_count`), and how are sub-collections counted?
8. **Timestamps.** 0.6 does not define the unit of `starttime`/`endtime`. Should this sub-RFC require milliseconds, or switch to ISO 8601 strings?
9. **Names.** Plates and wells have both the RFC-8 node `name` and the trait `name`. Are both needed, and how do they relate?
10. **Rows and columns as reference targets.** Extensions may want to attach metadata to a row or column, e.g. a dilution series per column. Is a grid `id` plus an index enough, or do rows and columns need IDs?
11. **Index- or ID-based rows and columns.** Grid elements address rows and columns by their index in `rows` and `columns`, as 0.6 does with `rowIndex` and `columnIndex`. Should rows and columns instead have IDs, with grid elements referencing them by ID? A row or column would then be identified by its ID, so its `name` could become optional, and rows and columns could be referenced by other traits (see question 10). Indices keep grid elements short and need no extra IDs.
12. **Dangling upward references.** Copying a well or image out of its plate breaks the upward locator of its acquisition trait reference. Do readers treat this as an error or as missing information?
13. **Grid and scene placement.** A well, or a plate, can place its nodes both with a `grid` trait and with a `scene` trait. The grid is topological (cell indices, no distances) and suits gallery-like overviews; the scene is physical (coordinate transformations into a common space) and suits spatially correct display. Both can be combined, e.g. two multiplexing cycles in the same grid cell, registered by the scene. Should this sub-RFC state this division, and that readers use the `scene` for spatial rendering when both are present? Should the grid order be required not to contradict the scene positions? And should future physical geometry, e.g. well positions and sizes for wells of different sizes, be expressed with a plate-level `scene` instead of being added to the grid (see [Future possibilities](#future-possibilities))?

## Abandoned Ideas

<!-- TODO -->

## Prior art and references

- OME-Zarr 0.6 HCS specification: [layout](https://ngff.openmicroscopy.org/specifications/0.6/index.html#high-content-screening), [plate metadata](https://ngff.openmicroscopy.org/specifications/0.6/index.html#plate-metadata), [well metadata](https://ngff.openmicroscopy.org/specifications/0.6/index.html#well-metadata)
- [RFC-8: Collections and Extensibility](https://ngff.openmicroscopy.org/rfc/8/versions/v2-2026-11/index.html), user stories 5 and 10
- [ome/ngff#137](https://github.com/ome/ngff/pull/137): wells contain images, not fields of view
- [image.sc: multiple image types per field of view](https://forum.image.sc/t/how-to-build-hcs-zarrs-with-multiple-image-types-per-fov/119329)
- [ome-zarr-py#240](https://github.com/ome/ome-zarr-py/issues/240): wells of different sizes

<!-- TODO: OME-XML Plate/Well/WellSample/PlateAcquisition model -->

## Future possibilities

- Physical geometry of plates and wells: well positions, sizes and spacing, e.g. for wells of different sizes, and image positions within a well.
- Standardized traits for plate-level annotations such as compounds, concentrations and controls.
- Mapping to and from the OME-XML `Plate`, `Well`, `WellSample` and `PlateAcquisition` objects (with the bioformats2raw and OME-XML sub-RFC).

## Performance

<!-- TODO -->

Opening a plate requires one metadata request per well, and one per image to read its acquisition.
Writers MAY use Zarr consolidated metadata on the plate group to reduce this to one request (see [RFC-8, Consolidated metadata](https://ngff.openmicroscopy.org/rfc/8/versions/v2-2026-11/index.html#rfcs-rfc8-v2-metadata-storage-consolidated)).

## Compatibility

### Mapping from OME-Zarr 0.6

| OME-Zarr 0.6 | This sub-RFC |
| - | - |
| `ome.plate` on the plate group | `plate` and `grid` traits on the plate `collection` |
| `plate.name` | `plate` trait `name` |
| `plate.field_count` | `plate` trait `field_count` |
| `plate.rows[].name`, `plate.columns[].name` | `grid` trait `rows[].name`, `columns[].name` |
| `plate.wells[].path` | `ref` of the well's node reference in the plate `nodes` |
| `plate.wells[].rowIndex`, `columnIndex` | `grid` trait `elements[].row`, `column` |
| `plate.acquisitions[]` | `acquisition` traits of the plate `collection` |
| `acquisitions[].id` (integer) | `acquisition` trait `id` (string) |
| `acquisitions[].name`, `description` | `acquisition` trait `name`, `description` |
| `acquisitions[].maximumfieldcount` | `acquisition` trait `maximum_field_count` |
| `acquisitions[].starttime`, `endtime` | `acquisition` trait `start_time`, `end_time` |
| `ome.well` on the well group | `well` trait on the well `collection` |
| `well.images[].path` | `ref` of the image's node reference in the well `nodes` |
| `well.images[].acquisition` | Acquisition trait reference on the image's multiscale |
| `version` | `version` of the OME-Zarr envelope |

### Backwards compatible

<!-- TODO: conversion from 0.6; layout stays compatible if writers follow the recommended storage layout -->

### Forward compatible

<!-- TODO -->

## Testing

<!-- TODO: JSON schemas for the trait types; validation of grid indices and locators -->

## Tutorials and Examples

<!-- TODO: converted example plates -->

## Additional considerations

### Security

Acquisition trait references point up from images to the plate.
The RFC-8 guidance on relative paths that leave the intended storage scope applies.

<!--
### Privacy
### UI/UX
-->

## Changelog

| Date | Description | Link |
| - | - | - |
| 2026-11-30 | First draft | |
