# Chemical Structure Markup Language (CSML)

CSML is an open, XML-based markup language for describing molecular structures with full topological, geometric, and repeating-unit information. It is designed to be human-readable, unambiguous, and easy to parse — a chemist should be able to read and write a CSML file by hand.

## Why CSML?

Existing formats each carry trade-offs:

| Format   | Readable | Polymers | Topology/Geometry Split | Open spec |
|----------|----------|----------|-------------------------|-----------|
| SMILES   | Partial  | Limited  | No                      | Yes       |
| MOL/SDF  | No       | No       | No                      | Partial   |
| CML      | Yes      | Partial  | No                      | Yes       |
| InChI    | No       | No       | No                      | Yes       |
| **CSML** | **Yes**  | **Yes**  | **Yes**                 | **Yes**   |

CSML explicitly separates **topology** (what is connected to what) from **geometry** (angles, lengths, orientation) and from **presentation** (how to render it). This makes it suitable for both programmatic processing and direct human authorship.

## Key Features

- **Human-readable XML** — clean, predictable grammar with no implicit rules
- **Explicit atoms and bonds** — every element, charge, isotope, and stereocenter is declared
- **Polymer support** — first-class repeat units for macromolecules and copolymers
- **Ring systems** — aromatic and non-aromatic rings with inscribed circle support
- **Stereochemistry** — chirality (R/S), wedge/hatch bonds, E/Z double bonds
- **Composable fragments** — molecules built from reusable groups and sub-structures
- **Multiple molecules per file** — reactions, mixtures, and fragment libraries

## Quick Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<csml version="0.1">
  <molecule id="ethanol" name="Ethanol">
    <atom id="C1" element="C" />
    <atom id="C2" element="C" />
    <atom id="O1" element="O" />
    <bond from="C1" to="C2" order="single" />
    <bond from="C2" to="O1" order="single" />
  </molecule>
</csml>
```

See [SPECIFICATION.MD](SPECIFICATION.MD) for the full language reference.

## Projects

### [CSML-PHP](https://github.com/ChemStrucML/CSML-PHP)

A PHP 8.4+ parser and SVG renderer for CSML documents.

```bash
composer require chemstrucml/csml-parser
```

Supports all core CSML features including atoms, bonds, ring systems, polymer repeat units, and stereochemistry. Rendering is configurable via `RenderConfig` (bond length, font size, padding, hydrogen display, and more).

### CSML-Python *(planned)*

A Python renderer and parser for CSML. Intended to bring the same capabilities to the Python/cheminformatics ecosystem.

### Further Projects *(planned)*

Additional language bindings, converters, and tooling are planned. Contributions and proposals are welcome.

## Specification

The language specification lives in [SPECIFICATION.MD](SPECIFICATION.MD). The current version is **0.1**.

## License

MIT