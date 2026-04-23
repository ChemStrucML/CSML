# Chemical Structure Markup Language (CSML)

## Version 0.2 — Language Specification

---

# Part I: Document Setup & Environment

## 1. Design Philosophy

CSML is an XML-based markup language for describing molecular structures with full topological, geometric, and repeating-unit information. It is designed to be:

- **Human-readable**: A chemist should be able to read and write it by hand.
- **Unambiguous**: Every atom, bond, and spatial relationship is explicit.
- **Composable**: Molecules are built from reusable fragments, groups, and repeat units.
- **Parser-friendly**: Clean, predictable grammar with no implicit rules.

CSML separates **topology** (what is connected to what) from **geometry** (angles, lengths, orientation) and from **presentation** (how to draw it). This spec covers the first two. Presentation hints — when they appear — are explicitly marked as non-normative.

---

## 2. Document Structure & Environment

### 2.1 Root Element `<csml>`

Every CSML file is a well-formed XML document with `<csml>` as its root element and has the file extension `.csml`; `.xml` is acceptable but not preferred. For HTTP transport, servers should use the `application/vnd.csml+xml` content type.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<csml version="0.2">
  <meta>
    <!-- optional metadata -->
  </meta>
  <molecule id="..." name="...">
    <!-- atoms, bonds, geometry, groups -->
  </molecule>
</csml>
```

A single file may contain multiple `<molecule>`, `<reaction>`, or `<mixture>` blocks.

The `<csml>` root element:

| Attribute | Required | Description                                                          |
|-----------|----------|----------------------------------------------------------------------|
| `version` | yes      | Spec version this document conforms to (e.g. `0.2`)                  |
| `profile` | no       | Compliance profile (`core`, `polymer`, `reaction`, `full`) — see §13 |

### 2.2 `<meta>` — Document Metadata

```xml
<meta>
  <author>Jane Doe</author>
  <created>2026-03-26</created>
  <modified>2026-04-10</modified>
  <description>Nylon-6,6 repeat unit</description>
  <source>Manual entry</source>
  <license>CC-BY-4.0</license>
  <doi>10.1000/xyz123</doi>
  <keywords>polymer, polyamide, nylon</keywords>
  <generator name="ChemDraw" version="22.2" />
</meta>
```

| Child           | Cardinality | Description                    |
|-----------------|-------------|--------------------------------|
| `<author>`      | 0..*        | One author per element         |
| `<created>`     | 0..1        | ISO-8601 date                  |
| `<modified>`    | 0..1        | ISO-8601 date                  |
| `<description>` | 0..1        | Free-text description          |
| `<source>`      | 0..1        | Origin of the data             |
| `<license>`     | 0..1        | SPDX identifier or license URL |
| `<doi>`         | 0..*        | DOI references                 |
| `<keywords>`    | 0..1        | Comma-separated tags           |
| `<generator>`   | 0..1        | Tool that produced the file    |

Third-party elements are permitted inside `<meta>` provided they live in a non-default XML namespace (see §2.3).

### 2.3 Namespacing and Extensibility

CSML supports XML namespaces for domain-specific extensions:

```xml
<csml version="0.2"
      xmlns:bio="urn:csml:ext:biochem"
      xmlns:cryst="urn:csml:ext:crystal">

  <molecule id="insulin_fragment">
    <bio:residue type="Ala" seq="1" />
    <bio:residue type="Gly" seq="2" />
  </molecule>

  <cryst:unit-cell a="5.4" b="5.4" c="7.6" alpha="90" beta="90" gamma="120" />
</csml>
```

This allows communities (biochemistry, crystallography, materials science) to extend CSML without polluting the core namespace. Parser behaviour on unknown namespaced content is defined in §13.2.

### 2.4 Identifier Scoping & Dot Notation

Identifiers declared on `<atom>`, `<bond>`, `<ring>`, `<group>`, `<repeat>`, `<branch>`, `<group-ref>`, `<copolymer>`, and similar elements form a **scope tree**:

- `<molecule>` is the root scope.
- `<group>`, `<repeat>`, `<branch>`, `<group-ref>`, `<copolymer>`, `<sequence>`, and `<cap>` each open a new **local scope**. Identifiers declared inside are local to that scope.
- A scoped identifier is accessed from an outer scope using **dot notation**: `{container-id}.{local-id}`, and recursively for nested scopes: `outer.inner.C1`.

```xml
<group id="oh">
  <atom id="O" element="O" />
  <atom id="H" element="H" />
</group>

<group-ref ref="oh" id="oh1">
  <attach anchor="O" to="C6" bond-order="single" />
</group-ref>

<!-- Outside, atoms are addressable as oh1.O and oh1.H -->
```

#### 2.4.1 ID Expansion Inside `<repeat>`

When a `<repeat>` is expanded to its literal instances (either to a concrete integer `n`, or for analytical purposes to a symbolic chain), atom IDs inside the repeat are disambiguated by suffixing the **instance index** (1-based):

```
Inside scope:  repeat-id.atomId_index
Example:       ru1.C1_1, ru1.C1_2, …, ru1.C1_n
```

For symbolic `n` (e.g. `n="n"`), the suffix `_n` is reserved for the terminal instance; the suffix `_1` is the initial instance; intermediate references use `_i` (a free index variable ranging over `1..n`) and related forms like `_i+1`, `_i-1`. These are **formal indices**, not conventions: a tool consuming a CSML document with variable-length repeats must treat `ru1.C5_i` as "the C5 atom of an arbitrary unspecified instance" and must accept such references in `<crosslink>` and `<hydrogen-bond>` endpoints (see §9.7).

#### 2.4.2 Cross-Scope References

`<crosslink>` and `<hydrogen-bond>` operate across scopes and must use fully-qualified dot-notation paths:

```xml
<crosslink from="chainA.ru1.C5_3" to="chainB.ru2.C8_7" order="single" />
```

### 2.5 Variables and Parametric Structures

CSML supports symbolic variables for chain lengths and repeat counts, enabling parametric descriptions.

```xml
<variables>
  <var name="n" type="integer" min="1" description="Degree of polymerisation" />
  <var name="m" type="integer" min="0" description="Branch length" />
  <var name="x" type="float" min="0" max="1" description="Copolymer mole fraction" />
</variables>
```

A `<var>` declares a symbolic placeholder. It may appear at document level (inside `<csml>`) or inside any structural scope.

| Attribute     | Required | Description                                                  |
|---------------|----------|--------------------------------------------------------------|
| `name`        | yes      | Variable identifier, used verbatim in attribute values       |
| `type`        | yes      | `integer` or `float`                                         |
| `min` / `max` | no       | Inclusive bounds on the variable's domain                    |
| `description` | no       | Free-text description                                        |

#### 2.5.1 Where Variables May Appear

Variables can be referenced wherever an integer or float is expected, e.g. `<repeat n="n">` or `<copolymer ratio="x:1-x">`.

#### 2.5.2 Restricted Expression Syntax

Attribute values that reference variables are **not** a general expression language. To keep parsing deterministic, only the following forms are normative in CSML 0.2:

1. A bare variable name: `n`, `x`.
2. A bare integer or float literal: `6`, `0.4`.
3. The offset forms `name+k` and `name-k` where `k` is a non-negative integer literal. These are used only in formal index suffixes (§2.4.1), e.g. `_i+1`.
4. The two-term complement form `1-name`, permitted **only** in the second field of a two-field ratio such as `ratio="x:1-x"` on `<copolymer>`. It is shorthand for "the remainder of a unit fraction" and is not a general subtraction operator.
5. Pre-evaluated numeric literals passed in by the host application.

Any other arithmetic (products, divisions, nested expressions, multi-variable combinations) must be evaluated by the host software and emitted into the CSML document as a static numeric value. Parsers MUST reject unrecognised expression forms rather than attempt to evaluate them.

---

# Part II: Basic Topology (Nodes & Edges)

## 3. Molecule-Level Properties

### 3.1 The `<molecule>` Container

`<molecule>` is the top-level container for a single connected molecular graph. It opens the root scope for identifier resolution (§2.4).

### 3.2 Global Properties

The `<molecule>` element accepts the following attributes:

| Attribute      | Description                                                       |
|----------------|-------------------------------------------------------------------|
| `id`           | Unique identifier within the document                             |
| `name`         | Human-readable name                                               |
| `formula`      | Molecular formula (optional, for display)                         |
| `charge`       | Net formal charge of the whole molecule (signed integer)          |
| `multiplicity` | Spin multiplicity: `1` (singlet), `2` (doublet), `3` (triplet), … |
| `stereo`       | Net stereochemical descriptor (free text, e.g. `(R,R)-…`)         |

```xml
<molecule id="superoxide" name="Superoxide radical anion"
          charge="-1" multiplicity="2">
  <atom id="O1" element="O" />
  <atom id="O2" element="O" />
  <bond from="O1" to="O2" order="single" />
</molecule>
```

If molecule-level `charge` is declared, the sum of atom-level charges must match (parsers should validate).

---

## 4. Basic Topology: Atoms

### 4.1 The `<atom>` Element

Every atom in the structure is declared explicitly.

```xml
<atom id="C1" element="C" />
<atom id="O1" element="O" />
<atom id="H1" element="H" />
```

| Attribute         | Required | Description                                                                                                   |
|-------------------|----------|---------------------------------------------------------------------------------------------------------------|
| `id`              | yes      | Unique identifier within the enclosing scope (see §2.4)                                                       |
| `element`         | yes      | Chemical symbol (`C`, `N`, `O`, `H`, `Fe`, …) — see also §4.7 for generics                                    |
| `isotope`         | no       | Mass number (e.g. `isotope="14"` for ¹⁴C)                                                                     |
| `charge`          | no       | Formal charge as signed integer (`+1`, `-1`). Independent of `oxidation-state` — see §4.5                     |
| `oxidation-state` | no       | Formal oxidation number as signed integer. Tracked separately from `charge` for redox bookkeeping (§4.5)      |
| `radical`         | no       | Unpaired electrons: `singlet` (0), `doublet` (1), `triplet` (2)                                               |
| `lone-pairs`      | no       | Integer. Explicitly declared non-bonding electron pairs on the atom (see §4.6)                                |
| `chirality`       | no       | `R`, `S`, or `none` (CIP convention) — see §4.8                                                               |
| `stereo-group`    | no       | Relative-stereochemistry group label: `abs`, `and1`, `and2`, …, `or1`, `or2`, … — see §4.8                    |
| `label`           | no       | Human-readable label for display (e.g. `"Cα"`)                                                                |
| `implicit-h`      | no       | Integer or `auto`. Number of implicit hydrogens (default: `auto`, see §4.4)                                   |
| `valence`         | no       | Integer. Override the element's standard valence (see §4.4)                                                   |
| `hybridisation`   | no       | `sp`, `sp2`, `sp3`, `sp3d`, `sp3d2`                                                                           |
| `map`             | no       | Reaction atom-map index (integer). Same value across reactants/products links corresponding atoms — see §12.5 |

### 4.2 `<atom-list>` Shorthand & Expansion

For repetitive declarations (e.g. a chain of carbons), CSML provides a bulk shorthand.

```xml
<!-- Declares C1, C2, C3, C4, C5, C6 as carbon atoms -->
<atom-list element="C" prefix="C" from="1" to="6" />
```

Any scalar attribute valid on `<atom>` may be applied in bulk to every expanded atom:

```xml
<atom-list element="F" prefix="F" from="1" to="6"
           charge="-1" label="Fx" isotope="19" />
```

This is syntactic sugar — parsers must expand it into individual `<atom>` elements internally. Per-atom overrides in the same scope (see §4.3) may refine properties for specific members after expansion.

### 4.3 Atom Merge Semantics

Redeclaring an `id` within the **same scope** is a legal operation that **merges** the new attributes into the existing atom. This is how you add properties to atoms previously emitted by `<atom-list>` or `<group-ref>`:

```xml
<atom-list element="C" prefix="C" from="1" to="6" />
<!-- Add stereochemistry to C3 specifically -->
<atom id="C3" element="C" chirality="R" />
```

Merge rules:

1. Attributes present on the later declaration **override** prior values.
2. If the later declaration and the earlier declaration disagree on `element` (or another mutually exclusive attribute), it is a **parser error**.
3. Merge applies only within the same scope. Redeclaring `C1` inside a nested `<group>` creates a new atom in the inner scope; it does not merge with the outer `C1`.
4. `<atom-list>` expansions may be merged into individually, but you cannot partially redeclare the list itself.

### 4.4 Implicit Hydrogens & Valence Rules

By default, `implicit-h="auto"` tells the parser to fill hydrogens to satisfy the atom's **standard valence**. Set `implicit-h="0"` to suppress this and declare every hydrogen explicitly, or provide a specific integer.

#### 4.4.1 Implicit-Hydrogen Formula

When `implicit-h="auto"`, the parser computes:

$$h_{\text{implicit}} = V_{\text{standard}} - \sum (\text{bond orders}) - c_{\text{adj}} - e_{\text{radical}}$$

where:

- $V_{\text{standard}}$ is the element's standard valence (§4.4.3), or the `valence` attribute if present.
- $\sum (\text{bond orders})$ sums every covalent bond order incident on the atom. Aromatic bonds contribute 1.5; dative bonds contribute 0 on the acceptor and their nominal order on the donor; `partial` bonds contribute their fractional order. Contributions from `<multi-bond>` are defined in §5.3.3.
- $c_{\text{adj}}$ is the charge adjustment: $−\text{charge}$ for main-group elements whose standard valence increases on cation formation (e.g. N⁺), or handled by an element-specific alternative valence (O⁻). See §4.4.3.
- $e_{\text{radical}}$ is the number of unpaired electrons from `radical`: `singlet` → 0, `doublet` → 1, `triplet` → 2.

If the computed value is negative, parsers MUST emit an error — the declaration is over-bonded.

#### 4.4.2 Ambiguous Valence

If a main-group element has multiple common valences (e.g. P(III)/P(V), S(II)/S(IV)/S(VI)), use the `valence` attribute to disambiguate. Without an explicit `valence` and without enough explicit bonds to determine it, parsers **must** emit a warning and fall back to the lowest valence listed in §4.4.3.

```xml
<!-- Methane: explicit -->
<atom id="C1" element="C" implicit-h="0" />
<atom id="H1" element="H" />
<atom id="H2" element="H" />
<atom id="H3" element="H" />
<atom id="H4" element="H" />

<!-- Methane: implicit (equivalent) -->
<atom id="C1" element="C" implicit-h="4" />

<!-- Phosphorus pentoxide fragment: force P(V) -->
<atom id="P1" element="P" valence="5" />
```

#### 4.4.3 Standard Valence Table

| Element                | Standard valence(s)      |
|------------------------|--------------------------|
| H                      | 1                        |
| B                      | 3                        |
| C                      | 4                        |
| N                      | 3 (5 when charge = +1)   |
| O                      | 2 (1 when charge = −1)   |
| F, Cl, Br, I           | 1                        |
| Si                     | 4                        |
| P                      | 3, 5                     |
| S                      | 2, 4, 6                  |
| Se, Te                 | 2, 4, 6                  |
| Noble gases            | — (no implicit H)        |

Elements not listed in this table — **including all d-block and f-block metals** — do not receive implicit hydrogens; authors must declare hydrogens explicitly.

#### 4.4.4 Transition and f-Block Metals

The "lowest valence fallback" rule of §4.4.2 does **not** apply to d-block or f-block elements. Coordination number, spin state, and ligand field vary too widely for a safe default to exist. Therefore:

- Parsers MUST reject any atom whose `element` is a transition metal or lanthanide/actinide unless both `valence` and `implicit-h` are declared explicitly (with `implicit-h="0"` being the overwhelmingly common case).
- A parser encountering `<atom element="Fe" />` without `valence` and without `implicit-h="0"` MUST raise an error, not a warning.

This guard exists because silent fallback on a metal centre has historically produced chemically wrong structures (missing ligands counted as implicit hydrogens).

### 4.5 Formal Charge vs. Oxidation State

`charge` and `oxidation-state` describe **different** properties and are tracked independently:

- `charge` is the *formal charge*: electrons assigned by the Lewis-structure bookkeeping rule (bonding electrons split evenly between partners).
- `oxidation-state` is the *formal oxidation number*: electrons assigned by the electronegativity rule (bonding electrons given entirely to the more electronegative partner).

For a given atom these two values are typically different. Example — the sulfur in sulfate (SO₄²⁻):

```xml
<atom id="S1" element="S" valence="6" charge="0" oxidation-state="+6" />
```

The formal charge is 0; the oxidation state is +6. Neither implies the other. `oxidation-state` is purely informational — it does not alter the implicit-H calculation (§4.4.1) — and is primarily used by reaction tooling (§12) to track redox changes across `<reaction>` boundaries.

If molecule-level `charge` is declared, only the sum of atom-level `charge` values (not `oxidation-state`) must match it.

### 4.6 Explicit Lone Pairs

For rigorous Lewis structure representation and electron-pushing mechanisms, `lone-pairs` declares the number of non-bonding electron pairs explicitly:

```xml
<!-- Water oxygen with two lone pairs -->
<atom id="O1" element="O" lone-pairs="2" />

<!-- Ammonia nitrogen with one lone pair (relevant for arrow-pushing) -->
<atom id="N1" element="N" lone-pairs="1" />
```

When `lone-pairs` is omitted, parsers may infer lone pairs from the standard valence and bond count but need not render them. Declaring `lone-pairs` is the contract that a renderer or mechanism tool must display / track them.

### 4.7 Generic and R-Group Atoms

For Markush structures, query templates, and generic scaffolds, CSML reserves a set of generic element symbols:

| Symbol    | Meaning                                 |
|-----------|-----------------------------------------|
| `R`       | Generic substituent (any group)         |
| `R1`…`Rn` | Distinct R-groups in the same structure |
| `X`       | Any halogen (`F`, `Cl`, `Br`, `I`)      |
| `Hal`     | Alias for `X`                           |
| `M`       | Any metal                               |
| `A`       | Any atom except H                       |
| `Q`       | Any atom except C and H                 |
| `*`       | Wildcard: any atom including H          |

```xml
<atom id="R1" element="R" label="R₁" />
<atom id="X1" element="X" />
```

Generic atoms do not contribute to implicit-hydrogen calculations and do not carry a standard valence.

### 4.8 Stereochemistry I: Point Chirality

`chirality="R"` / `chirality="S"` describes **absolute** stereochemistry of a tetrahedral (or trigonal bipyramidal, octahedral) stereocenter, following CIP convention.

Many real-world specifications are coarser — racemic mixtures, relative configurations ("trans-diol, absolute config unknown"), or scaffolds where one enantiomer set is certain but another is unknown. The `stereo-group` attribute on `<atom>` labels a stereocenter as belonging to a group:

| `stereo-group` value | Meaning                                                                                                                                                                |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `abs` (default)      | Absolute — the `R`/`S` descriptor is literally correct.                                                                                                                |
| `and1`, `and2`, …    | "AND" group: centers in the same group are *all* inverted together or all retained. Racemic relative stereochemistry — used for a racemate of a specific diastereomer. |
| `or1`, `or2`, …      | "OR" group: centers in the same group are inverted together *or* retained, but which is unknown. Used when one of two enantiomer sets is present but not known which.  |

Semantics match MDL V3000 `STEABS`/`STERAC`/`STEREL` groupings, enabling round-trip with common cheminformatics tooling.

```xml
<!-- Racemic trans-1,2-cyclohexanediol: two centers, known relative, unknown absolute -->
<atom id="C1" element="C" chirality="R" stereo-group="and1" />
<atom id="C2" element="C" chirality="R" stereo-group="and1" />
```

The whole-molecule `stereo` attribute (§3.2) remains available for free-text net descriptors; `stereo-group` is the structured alternative.

Axial and planar chirality are declared on bonds or rings and are covered in §5.4.

---

## 5. Basic Topology: Bonds

### 5.1 The `<bond>` Element

A bond connects exactly two atoms.

```xml
<bond from="C1" to="C2" order="single" />
<bond from="C1" to="O1" order="double" />
```

| Attribute  | Required | Description                                                                                                |
|------------|----------|------------------------------------------------------------------------------------------------------------|
| `from`     | yes      | `id` of the first atom                                                                                     |
| `to`       | yes      | `id` of the second atom                                                                                    |
| `order`    | yes      | `single`, `double`, `triple`, `quadruple`, `quintuple`, `aromatic`, `partial`, `dative`, `any`             |
| `stereo`   | no       | `E`, `Z`, `cis`, `trans`, `wedge`, `hatch`, `either`, `none` — see §5.4.3                                  |
| `topology` | no       | `ring`, `chain`, `any` — constrains whether the bond participates in a ring                                |
| `id`       | no       | Optional unique id for the bond itself                                                                     |
| `display`  | no       | **Non-normative** rendering hint: `solid`, `dashed`. Parsers MAY ignore.                                   |

#### Bond Order Notes

- `aromatic` — Used inside ring systems to denote delocalised bonding (see §6).
- `quadruple`, `quintuple` — Metal–metal multiple bonds (e.g. Re₂Cl₈²⁻, Cr–Cr quintuple bonds in certain transition-metal complexes).
- `partial` — Fractional / delocalised non-aromatic bond, used for resonance structures and transition-state representations in reaction mechanisms. Distinct from `aromatic`, which is reserved for cyclic 4n+2 π systems.
- `dative` — Coordinate/dative bond (e.g. in metal complexes). `from` is the donor.
- `any` — Wildcard for query/template structures ("any bond type here").

Hydrogen bonds have their own element, `<hydrogen-bond>` (§10.1), because they carry donor/acceptor/hydrogen triples that do not fit the two-atom `<bond>` model.

### 5.2 `<bond-chain>` Shorthand

For linear chains, a shorthand avoids writing every single bond:

```xml
<!-- Equivalent to C1–C2, C2–C3, C3–C4, C4–C5, C5–C6 all as single bonds -->
<bond-chain atoms="C1 C2 C3 C4 C5 C6" order="single" />
```

This creates bonds between each consecutive pair.

### 5.3 Multicenter and Haptic Bonds

Some bonding situations cannot be reduced to a pair of atoms — for example, η⁵-cyclopentadienyl coordination to iron in ferrocene, or a 3c-2e B–H–B bridge in diborane. CSML expresses these with `<multi-bond>`:

```xml
<!-- Ferrocene: η⁵ coordination from each Cp ring to Fe -->
<multi-bond center="Fe1" ligands="C1 C2 C3 C4 C5"
            order="dative" hapticity="5" />

<multi-bond center="Fe1" ligands="C6 C7 C8 C9 C10"
            order="dative" hapticity="5" />
```

| Attribute   | Required | Description                                                                   |
|-------------|----------|-------------------------------------------------------------------------------|
| `center`    | yes*     | The atom that participates from "one side" (usually a metal or bridging atom) |
| `ligands`   | yes      | Space-separated list of atom ids coordinated to `center`                      |
| `order`     | no       | `dative` (default), `single`, `any`                                           |
| `hapticity` | no       | Integer — the η value. Must equal the number of ligands if declared.          |
| `id`        | no       | Optional unique id                                                            |

\* `center` is required for haptic bonds; it is omitted for symmetric multicenter bonds (§5.3.2).

#### 5.3.1 Haptic Bonds

A haptic bond $\eta^k$ couples one central atom to $k$ contiguous ligand atoms. The `center` attribute names the central atom; `ligands` lists the ligand atoms in their topological order around the haptic face.

#### 5.3.2 Symmetric Multicenter Bonds

For symmetric 3-center bonds (e.g. B–H–B), omit `center` and list all participants in `ligands`:

```xml
<multi-bond ligands="B1 H1 B2" order="any" id="3c2e_1" />
```

#### 5.3.3 Valence Accounting for Multi-Bonds

`<multi-bond>` contributes to the implicit-hydrogen calculation of §4.4.1 as follows:

- **Haptic bond** (`center` + `ligands`, `order="dative"`): contributes 0 to each ligand atom's bond-order sum (the bonding electrons remain on the ligand π-system) and 0 to the centre. Coordination-number effects on the centre are handled via the explicit `valence` attribute, which is required for metals (§4.4.4).
- **Haptic bond**, `order="single"` or `order="any"`: contributes its nominal order divided by the hapticity to each ligand, and the full order to the centre. Fractional contributions are summed exactly; implicit-H is computed on the resulting real-valued bond sum and rounded **down** to the nearest integer (bias in favour of authors supplying explicit `implicit-h`).
- **Symmetric multicenter bond** (no `center`): each participant receives an equal fractional share of the order. A 3c-2e bond (`order="single"` across three atoms) contributes 2/3 to each.
- A `<multi-bond>` with `order="any"` contributes 0 to implicit-H calculations (its order is unspecified). Parsers SHOULD warn if this leaves a ligand under-bonded.

Authors who rely on implicit hydrogens around atoms participating in `<multi-bond>` should verify the result. For metal centres, always declare `valence` and `implicit-h="0"` explicitly (§4.4.4).

### 5.4 Stereochemistry II: Axial, Planar, and Rendering

Point chirality lives on atoms (§4.8). CSML also supports two additional classes of stereogenic element whose "centre" is not a single atom, plus the bond-level `stereo` descriptors.

#### 5.4.1 Axial Chirality — `<chiral-axis>`

For **axial chirality** (atropisomerism, e.g. BINAP) the chiral element is a bond:

```xml
<!-- BINAP: restricted rotation about the 1,1'-biaryl bond gives Ra/Sa enantiomers -->
<chiral-axis bond="b_biaryl" config="Ra" />
```

| Attribute | Required | Description                                                                                   |
|-----------|----------|-----------------------------------------------------------------------------------------------|
| `bond`    | yes      | `id` of the `<bond>` about which restricted rotation generates the chirality                  |
| `config`  | yes      | `Ra`, `Sa`, `M`, `P`, `either`, or `none` — axial CIP / helicity descriptor                   |
| `id`      | no       | Optional unique id                                                                            |

#### 5.4.2 Planar Chirality — `<chiral-plane>`

For **planar chirality** (e.g. substituted ferrocenes, \[2.2\]paracyclophanes) the chiral element is a reference plane:

```xml
<!-- 1,2-disubstituted ferrocene: the Cp plane plus the pilot atom define the chirality -->
<chiral-plane ring="ring_cp_top" pilot="C_subst" config="Rp" />
```

| Attribute | Required | Description                                                                                  |
|-----------|----------|----------------------------------------------------------------------------------------------|
| `ring`    | yes      | `id` of the reference ring (or planar fragment) defining the plane                           |
| `pilot`   | yes      | `id` of the highest-CIP-priority out-of-plane atom directly bonded to the plane              |
| `config`  | yes      | `Rp`, `Sp`, `either`, or `none`                                                              |
| `id`      | no       | Optional unique id                                                                           |

Both elements live at the same scope level as `<bond>` (they may appear inside any scope that contains the referenced elements).

#### 5.4.3 Bond `stereo` Values

- `E`, `Z`, `cis`, `trans` — double-bond stereochemistry (CIP and geometric conventions).
- `wedge`, `hatch` — single-bond stereochemistry (bond rises toward / away from the viewer). These are **stereochemical**, not purely presentational: a wedge in a CSML file encodes a defined 3D relationship, not just how to draw the line.
- `either` — stereochemistry is defined but unspecified.
- `none` — explicitly non-stereogenic.

**Guidance on encoding chirality.** When a stereocenter is unambiguous, the atomic `chirality` attribute (§4.8) is the preferred encoding. Bond-level `wedge`/`hatch` are normative and interoperable with MDL, SMILES `@/\`, and ChemDraw, and should be used when round-tripping with those formats or when the 2D drawing is the authoritative source. Producing both on the same stereocenter is allowed; the two must agree, and validators must warn on disagreement (similar to the topology/geometry precedence rule in §11.1).

The `display` attribute is reserved for rendering hints that carry no chemical meaning; it must never be used to encode stereochemistry.

---

# Part III: Higher-Order Structures (Chunks & Modifications)

## 6. Structural Units: Rings & Ring Systems

Rings are first-class citizens in CSML to properly handle aromaticity and fused ring systems.

### 6.1 The `<ring>` Element

```xml
<ring id="benzene" size="6" aromatic="true">
  <member atom="C1" />
  <member atom="C2" />
  <member atom="C3" />
  <member atom="C4" />
  <member atom="C5" />
  <member atom="C6" />
</ring>
```

| Attribute  | Required | Description                                                    |
|------------|----------|----------------------------------------------------------------|
| `id`       | yes      | Unique identifier for the ring                                 |
| `size`     | yes      | Number of members (must match `<member>` count)                |
| `aromatic` | no       | `true` / `false` — if true, all internal bonds become aromatic |
| `name`     | no       | Common name for display                                        |

### 6.2 Heterocyclic Rings

Rings with non-carbon members work identically:

```xml
<!-- Pyridine -->
<ring id="pyridine" size="6" aromatic="true">
  <member atom="N1" />
  <member atom="C2" />
  <member atom="C3" />
  <member atom="C4" />
  <member atom="C5" />
  <member atom="C6" />
</ring>
```

### 6.3 Fused / Polycyclic Systems

Fused rings share atoms between two or more rings.

```xml
<!-- Naphthalene -->
<ring id="ring_a" size="6" aromatic="true">
  <member atom="C1" /><member atom="C2" /><member atom="C3" />
  <member atom="C4" /><member atom="C5" /><member atom="C6" />
</ring>
<ring id="ring_b" size="6" aromatic="true">
  <member atom="C5" /><member atom="C6" /><member atom="C7" />
  <member atom="C8" /><member atom="C9" /><member atom="C10" />
</ring>

<!-- Declare the relationship -->
<fused-ring rings="ring_a ring_b" shared-atoms="C5 C6" />
```

**Necessity.** Fusion is automatically **inferred** from shared atom IDs between rings — parsers must detect this. `<fused-ring>` is therefore **optional**, but strongly recommended for documentation and for systems where the fusion pattern (ortho, peri, spiro, bridged) needs to be explicit. A `<fused-ring>` whose `shared-atoms` disagrees with what the parser inferred is a validation error.

### 6.4 Aromaticity Rules & Explicit Assignments

When `aromatic="true"` on a simple monocyclic `<ring>` (e.g. benzene, pyridine), the parser **may infer** an aromatic bond between each consecutive member and close the ring from last to first. Individual `<bond>` elements between ring members override the inferred bonds (e.g. Kekulé structures) and take precedence.

#### 6.4.1 Limits of Aromaticity Inference

`aromatic="true"` is a blunt instrument. Parsers and authors MUST NOT rely on it for:

- **Fused ring systems** where the aromatic π-count depends on the fusion pattern (e.g. azulene, acenaphthylene, pentalene).
- **Macrocyclic aromatic systems** — most notably porphyrins, phthalocyanines, corroles, and expanded porphyrins — where the aromatic pathway is a subset of the macrocycle, not the full ring.
- **Mixed aromatic/antiaromatic systems** (e.g. quinoid vs. benzenoid forms of fused polycycles).
- **Any structure where the π-electron pathway is ambiguous** — for instance, when lone-pair donation into the ring is required for aromaticity (pyrrole N) but another tautomer would break it.

For these cases, authors MUST declare each aromatic bond explicitly with `<bond order="aromatic">`, leaving `aromatic="false"` (or omitting it) on the `<ring>`. Parsers SHOULD warn whenever `aromatic="true"` is applied to a ring that participates in a `<fused-ring>` or whose size exceeds 8, as these are the common failure modes.

Example (explicit over inferred) for the inner aromatic pathway of porphine:

```xml
<ring id="macro" size="16">
  <!-- members … -->
</ring>
<!-- The 18-π aromatic pathway crosses a subset of the macrocycle bonds; declare each -->
<bond from="N1" to="C_alpha1" order="aromatic" />
<bond from="C_alpha1" to="C_meso1" order="aromatic" />
<!-- … etc. -->
```

---

## 7. Structural Units: Groups & Fragments

### 7.1 `<group>` — Named Atom Groups & Anchors

A group packages atoms and their internal bonds into a reusable unit. Think of it as a named substructure or functional group.

```xml
<group id="hydroxyl" name="Hydroxyl (-OH)">
  <atom id="O" element="O" />
  <atom id="H" element="H" />
  <bond from="O" to="H" order="single" />
  <anchor atom="O" role="attach" />
</group>
```

| Attribute on `<group>` | Required | Description                                |
|------------------------|----------|--------------------------------------------|
| `id`                   | yes      | Unique identifier within the document      |
| `name`                 | no       | Human-readable name                        |
| `formula`              | no       | Summary formula for display                |

The `<anchor>` element marks the atom(s) that serve as connection points to the rest of the molecule.

| Attribute on `<anchor>` | Required | Description                                                               |
|-------------------------|----------|---------------------------------------------------------------------------|
| `atom`                  | yes      | `id` of the atom inside the group                                         |
| `role`                  | no       | `attach` (default), `head`, `tail`, `crosslink`, or a user-defined string |
| `label`                 | no       | Free-text label for disambiguation when multiple anchors share a role     |

Roles:

- `attach` — generic attachment point, used by `<group-ref>`/`<attach>`.
- `head`, `tail` — directional anchors consumed by `<repeat>`, `<copolymer>`, and `<sequence>` to wire up polymer backbones.
- `crosslink` — attachment point for `<crosslink>` connections.

### 7.2 `<group-ref>` — Instantiating a Group

```xml
<!-- Attach a hydroxyl group: the anchor (O) bonds to C6 -->
<group-ref ref="hydroxyl" id="oh1">
  <attach anchor="O" to="C6" bond-order="single" />
</group-ref>
```

| Attribute | Description                              |
|-----------|------------------------------------------|
| `ref`     | The `id` of the `<group>` to instantiate |
| `id`      | Unique id for this particular instance   |

Each `<group-ref>` creates an independent copy — atoms inside are scoped as `{ref-id}.{atom-id}` (e.g. `oh1.O`). See §2.4 for general scoping rules.

### 7.3 `<fragment-library>` — Standardized Groups

CSML reserves a set of **standard group identifiers** under the `std:` namespace. Compliant parsers must recognise these identifiers and expand them to fully specified groups. A parser may provide the expansions natively or load them from a reference library; the identifiers and formulas below are **normative**, but their structural expansion is provided informatively in `standard_library.csml`.

```xml
<fragment-library>
  <group id="std:hydroxyl"  formula="-OH" />
  <group id="std:amino"     formula="-NH2" />
  <group id="std:carboxyl"  formula="-COOH" />
  <group id="std:carbonyl"  formula=">C=O" />
  <group id="std:methyl"    formula="-CH3" />
  <group id="std:methylene" formula="-CH2-" />
  <group id="std:amide"     formula="-CONH-" />
  <group id="std:phenyl"    formula="-C6H5" />
  <group id="std:ester"     formula="-COO-" />
  <group id="std:nitro"     formula="-NO2" />
  <group id="std:cyano"     formula="-CN" />
  <group id="std:chloro"    formula="-Cl" />
</fragment-library>
```

Using a standard group:

```xml
<group-ref ref="std:carboxyl">
  <attach anchor="C" to="C6" bond-order="single" />
</group-ref>
```

Authors may redefine a `std:` identifier locally by providing a full `<group>` with the same `id` — the local definition takes precedence within the document.

---

## 8. Structural Modification: Branches & Substituents

### 8.1 The `<branch>` Element

A branch declares a side chain originating from an atom in the main structure.

```xml
<atom id="C3" element="C" />

<branch id="sc1" from="C3">
  <atom id="B1" element="C" />
  <atom id="B2" element="C" />
  <bond from="C3" to="B1" order="single" />
  <bond from="B1" to="B2" order="single" />
</branch>
```

| Attribute | Required | Description                                                                                                  |
|-----------|----------|--------------------------------------------------------------------------------------------------------------|
| `from`    | yes      | `id` of the atom in the enclosing scope that the branch grows from                                           |
| `id`      | no       | Unique id; required if the branch is referenced from elsewhere or needs its own scope addressable externally |
| `label`   | no       | Display label                                                                                                |

Allowed child elements: `<atom>`, `<atom-list>`, `<bond>`, `<bond-chain>`, `<ring>`, `<fused-ring>`, `<group-ref>`, `<repeat>`, `<copolymer>`, `<sequence>`, `<branch>` (nested), `<anchor>`. `<branch>` opens a new local scope (see §2.4).

### 8.2 Positional Substitution (`<substituent>`)

For defining families of related compounds (e.g. all hexanol isomers at once):

```xml
<molecule id="hexanol_family" name="Hexanol (generic)">
  <atom-list element="C" prefix="C" from="1" to="6" />
  <bond-chain atoms="C1 C2 C3 C4 C5 C6" order="single" />

  <substituent ref="std:hydroxyl" targets="C1 C2 C3" mode="any-of">
    <attach anchor="O" bond-order="single" />
  </substituent>
</molecule>
```

| Attribute     | Required | Description                                                                                                    |
|---------------|----------|----------------------------------------------------------------------------------------------------------------|
| `ref`         | yes      | `id` of the `<group>` to substitute (same semantics as `<group-ref ref="…">`)                                  |
| `targets`     | yes      | Space-separated list of target atom IDs                                                                        |
| `mode`        | no       | `single` (default, exactly one target), `any-of` (regioisomer choice), `all` (polysubstitution)                |
| `occurrences` | no       | Markush multiplicity — a single integer (`2`) or a range (`1..3`). Default: `1`. See §8.3.                     |
| `id`          | no       | Unique id for this substituent declaration                                                                     |

The `targets` + `mode` pair is XML-native and validates cleanly against XSD:

- Single atom: `targets="C1"` (with `mode="single"` or omitted)
- Choice (regioisomers): `targets="C1 C2 C3"` with `mode="any-of"`
- All positions (polysubstitution): `targets="C1 C2 C3"` with `mode="all"`

### 8.3 Markush Multiplicity & Families

`occurrences` lets a single declaration cover families that vary in how *many* times the substituent is attached, not just *where*:

```xml
<!-- "1 to 3 chlorine atoms anywhere on the benzene ring" -->
<substituent ref="std:chloro" targets="C1 C2 C3 C4 C5 C6" mode="any-of"
             occurrences="1..3" />
```

`occurrences` combines with `mode`:

- `mode="single"`, `occurrences="1"` — exactly one substituent on the single target (the trivial default).
- `mode="any-of"`, `occurrences="2"` — exactly two substituents, each on a distinct listed atom; all such distinct placements are valid members of the family.
- `mode="any-of"`, `occurrences="1..3"` — one, two, or three substituents, each on a distinct listed atom.
- `mode="all"`, `occurrences="k"` — `k` is ignored; all listed positions are substituted.

---

# Part IV: Macromolecules & Bulk Systems

## 9. Macromolecular Topology: Polymers & Crosslinks

### 9.1 The `<repeat>` Element

```xml
<repeat id="ru1" n="n" end-groups="open">
  <!-- everything inside is repeated -->
  <atom id="C1" element="C" />
  <atom id="C2" element="C" />
  <bond from="C1" to="C2" order="single" />

  <!-- how the repeat unit connects to its neighbours -->
  <connector head="C1" tail="C2" bond-order="single" />
</repeat>
```

| Attribute    | Required | Description                                                                     |
|--------------|----------|---------------------------------------------------------------------------------|
| `id`         | yes      | Unique identifier                                                               |
| `n`          | yes      | Repetition count: a positive integer, or a variable like `"n"`, `"m"`           |
| `end-groups` | no       | `open` (dangling bonds), `capped` (see §9.3), `cyclic` (ring closure, see §9.3) |
| `label`      | no       | Display label (e.g. `"repeat unit A"`)                                          |

### 9.2 Connectors and Linkage

The `<connector>` defines which atoms in the repeat unit form bonds to the next copy and the previous copy.

```xml
<connector head="C1" tail="C2" bond-order="single" />
```

- **head**: The atom that bonds to the **tail** of the *previous* unit (or the head end-group).
- **tail**: The atom that bonds to the **head** of the *next* unit (or the tail end-group).

When expanded, the parser creates a bond from `unit[i].tail` → `unit[i+1].head`.

### 9.3 End Groups (`<cap>`, Open, Cyclic)

#### 9.3.1 Capped

```xml
<repeat id="ru1" n="n" end-groups="capped">
  <!-- ... repeat unit content ... -->
  <connector head="C1" tail="C2" bond-order="single" />

  <cap position="head">
    <atom id="H_cap" element="H" />
    <bond from="H_cap" to="C1" order="single" />
  </cap>
  <cap position="tail">
    <atom id="OH_cap" element="O" />
    <atom id="H_cap2" element="H" />
    <bond from="C2" to="OH_cap" order="single" />
    <bond from="OH_cap" to="H_cap2" order="single" />
  </cap>
</repeat>
```

#### 9.3.2 Cyclic

When `end-groups="cyclic"`, the `<connector>`'s `tail` of the final unit is bonded to the `head` of the first unit instead of terminating. This expresses macrocyclic repeat structures (crown ethers, cyclic peptides, cyclodextrins):

```xml
<!-- 18-crown-6 as a cyclic repeat of six (–CH2–CH2–O–) units -->
<molecule id="18-crown-6" name="18-crown-6">
  <repeat id="cw" n="6" end-groups="cyclic">
    <atom id="C1" element="C" />
    <atom id="C2" element="C" />
    <atom id="O1" element="O" />
    <bond from="C1" to="C2" order="single" />
    <bond from="C2" to="O1" order="single" />
    <connector head="C1" tail="O1" bond-order="single" />
  </repeat>
</molecule>
```

A cyclic repeat with a symbolic `n` is permitted and describes a homologous series of macrocycles.

### 9.4 Tacticity and Configuration Constraints

For vinyl polymers (polypropylene, polystyrene), `<configuration>` declares the stereochemical regularity of the repeat unit along the backbone:

```xml
<repeat id="pp_ru" n="n">
  <atom id="C1" element="C" />
  <atom id="C2" element="C" chirality="R" />
  <bond from="C1" to="C2" order="single" />
  <branch from="C2">
    <atom id="Me" element="C" />
    <bond from="C2" to="Me" order="single" />
  </branch>
  <connector head="C1" tail="C2" bond-order="single" />

  <configuration type="isotactic" target="C2" />
</repeat>
```

| Attribute on `<configuration>` | Required | Description                                                                                           |
|--------------------------------|----------|-------------------------------------------------------------------------------------------------------|
| `type`                         | yes      | `isotactic`, `syndiotactic`, `atactic`, `heterotactic`                                                |
| `target`                       | yes      | Space-separated `id`s of the backbone stereocentre atoms whose configuration the pattern governs      |
| `pattern`                      | no       | For `heterotactic`: a regex-free sequence such as `RRSRRS` describing the repeating stereo pattern    |
| `id`                           | no       | Unique id                                                                                             |

The `target` attribute is **required** so that the parser knows precisely which atoms dictate the pattern. A `<repeat>` may contain multiple `<configuration>` blocks when more than one stereocentre per unit is independently controlled; each block lists its own `target` atoms.

Semantics:

- `isotactic` — every instance of the target atom has the same `chirality` as it is authored inside the repeat unit.
- `syndiotactic` — the target atom's `chirality` alternates `R, S, R, S, …` across instances.
- `atactic` — no stereochemical constraint; any individual instance may be `R` or `S`. `chirality` on the target atom is ignored under `atactic`.
- `heterotactic` — the target atom follows `pattern` across instances.

Declaring `<configuration>` without `target` is a validation error in CSML 0.2.

### 9.5 `<sequence>` and `<segment>` — Block Composition

`<sequence>` concatenates multiple repeats in a defined order. Each `<segment>` names one component.

```xml
<!-- ABA block copolymer -->
<repeat id="block_a" n="n">
  <!-- ... monomer A ... -->
  <connector head="A1" tail="A2" bond-order="single" />
</repeat>

<repeat id="block_b" n="m">
  <!-- ... monomer B ... -->
  <connector head="B1" tail="B2" bond-order="single" />
</repeat>

<sequence id="aba">
  <segment ref="block_a" />
  <segment ref="block_b" />
  <segment ref="block_a" />
</sequence>
```

| Attribute on `<sequence>` | Required | Description                                                    |
|---------------------------|----------|----------------------------------------------------------------|
| `id`                      | yes      | Unique identifier                                              |
| `end-groups`              | no       | `open`, `capped`, `cyclic` — applies to the concatenated whole |
| `label`                   | no       | Display label                                                  |

| Attribute on `<segment>` | Required | Description                                                                   |
|--------------------------|----------|-------------------------------------------------------------------------------|
| `ref`                    | yes      | `id` of a `<repeat>`, `<group>`, or `<copolymer>`                             |
| `n`                      | no       | Repetition multiplier for this segment (integer or variable); defaults to `1` |
| `chirality`              | no       | Per-segment stereodescriptor when the referenced unit is stereogenic          |
| `id`                     | no       | Unique id for this segment instance                                           |

A `<segment>` opens its own local scope, addressable as `{sequence-id}.{segment-id}.{atom-id}` when `id` is declared.

#### 9.5.1 Cyclic Sequences

When `end-groups="cyclic"` on `<sequence>`, the tail of the **last segment**'s last expanded unit is bonded to the head of the **first segment**'s first expanded unit. The bond uses the ring-closing segment's outgoing `<connector>` on the tail side and the starting segment's incoming `<connector>` on the head side — the same mechanism `<repeat end-groups="cyclic">` uses internally (§9.3.2), just operating one level up across segment boundaries. Both adjoining connectors must agree on `bond-order`; disagreement is a validation error.

### 9.6 `<copolymer>` — Statistical and Alternating Patterns

`<copolymer>` describes a polymer whose backbone is made of two or more different monomers. In the common case, it appears at **molecule level** as a sibling of `<repeat>` (not nested inside one) — the copolymer is itself the repeating pattern and carries its own `n` and `end-groups`:

```xml
<copolymer id="ab_alt" n="n" end-groups="open" pattern="alternating">
  <unit ref="ru_a" />
  <unit ref="ru_b" />
</copolymer>

<copolymer id="ab_rand" n="n" pattern="random" ratio="0.6:0.4">
  <unit ref="ru_a" />
  <unit ref="ru_b" />
</copolymer>

<copolymer id="ab_block" n="n" pattern="block">
  <unit ref="ru_a" n="k" />
  <unit ref="ru_b" n="l" />
</copolymer>
```

| Attribute on `<copolymer>` | Required | Description                                              |
|----------------------------|----------|----------------------------------------------------------|
| `id`                       | yes      | Unique identifier                                        |
| `n`                        | no       | Overall repetition count (integer or variable)           |
| `end-groups`               | no       | `open`, `capped`, `cyclic`                               |
| `pattern`                  | yes      | `alternating`, `random`, `block`, `graft`                |
| `ratio`                    | no       | Mole ratio for `random` (e.g. `0.6:0.4`)                 |
| `label`                    | no       | Display label                                            |

| `pattern` Value | Meaning                                          |
|-----------------|--------------------------------------------------|
| `alternating`   | Strict A-B-A-B-…                                 |
| `random`        | Statistical distribution at the given `ratio`    |
| `block`         | Contiguous blocks of each monomer                |
| `graft`         | Side-chain polymer (use `<branch>` inside units) |

`<copolymer>` may also be nested inside a `<repeat>` or `<sequence>` when the copolymer is itself one component of a larger repeat pattern, but the flat form above is preferred for new files.

The `ratio` attribute is restricted to the two-field form `p:q` where `p` and `q` are either numeric literals or (in the second field only) the unit-complement shorthand `1-name` as defined in §2.5.2. More complex compositions must be pre-evaluated by the host software.

### 9.7 Polymer Crosslinking & Link Density

For crosslinked polymers (thermosets, vulcanised rubber), `<crosslink>` connects two atoms that may live in different branches, repeat instances, or chains:

```xml
<crosslink from="polymer_a.C5" to="polymer_b.C8" order="single" />
```

| Attribute     | Required | Description                                                                                   |
|---------------|----------|-----------------------------------------------------------------------------------------------|
| `from`        | yes      | Fully-qualified id of the first endpoint                                                      |
| `to`          | yes      | Fully-qualified id of the second endpoint                                                     |
| `order`       | yes      | Bond order (see §5.1)                                                                         |
| `density`     | no       | Statistical crosslink density: number of crosslinks per 100 repeat-unit instances (float)     |
| `probability` | no       | Per-site crosslink probability in the range `[0, 1]` (float)                                  |
| `frequency`   | no       | Crosslinks per chain (float)                                                                  |
| `id`          | no       | Optional unique id                                                                            |

At most one of `density`, `probability`, and `frequency` may be declared on a given `<crosslink>`; they are alternative views of the same statistical quantity. When none is declared, the crosslink is **isolated** — a single deterministic link between the two named endpoints, as in the example above.

**Statistical crosslinks.** For bulk-material descriptions such as vulcanised rubber, the endpoints typically use variable-index formal references (§2.4.1) and a statistical descriptor:

```xml
<!-- Vulcanised rubber: sulfide bridges between arbitrary units of two chains,
     on average 1.5 crosslinks per 100 isoprene units -->
<crosslink from="chainA.ru1.C5_i" to="chainB.ru2.C5_j"
           order="single" density="1.5" />
```

Distinct index variables (`_i`, `_j`) in the same crosslink denote independent, unconstrained positions along each chain. Reusing the same variable on both ends (`_i` on both) asserts that the two endpoints share the same instance index — only meaningful when both endpoints live inside the *same* `<repeat>`.

**Placement.** `<crosslink>` must be declared at the **lowest common ancestor scope** of its two endpoints — typically the root `<molecule>` when the endpoints live in different `<branch>` or `<repeat>` subtrees. Declaring a crosslink inside one of the scopes it targets (where the other endpoint is not visible) is a validation error.

---

## 10. Non-Covalent & Bulk Systems

### 10.1 Hydrogen Bonds (`<hydrogen-bond>`)

Hydrogen bonds are non-covalent interactions and are modelled separately from `<bond>`: they carry three participants (donor heavy atom, bridging hydrogen, acceptor) and typically cross molecule or scope boundaries — e.g. between strands of a polyamide sheet. In canonical order (§14.1) they are grouped with `<crosslink>` as cross-scope relations, not with the intra-scope bond family.

```xml
<hydrogen-bond donor="chain_a.N1" hydrogen="chain_a.H_N1"
               acceptor="chain_b.O1" length="2.8" length-unit="angstrom" />
```

| Attribute     | Required | Description                                                                             |
|---------------|----------|-----------------------------------------------------------------------------------------|
| `donor`       | yes      | `id` of the donor heavy atom (fully-qualified when the endpoint is in an outer scope)   |
| `hydrogen`    | yes      | `id` of the bridging hydrogen atom                                                      |
| `acceptor`    | yes      | `id` of the acceptor atom                                                               |
| `length`      | no       | Donor–acceptor distance (numeric)                                                       |
| `length-unit` | no       | Unit for `length`: `angstrom` (default), `pm`, `nm`                                     |
| `id`          | no       | Optional unique id                                                                      |

Like `<crosslink>` (§9.7), endpoint references use the fully-qualified dot-notation form (§2.4) when they reach across `<molecule>`, `<group-ref>`, `<repeat>`, or `<branch>` boundaries, and `<hydrogen-bond>` must be declared at the **lowest common ancestor scope** of its three endpoints.

### 10.2 Mixtures & Formulations (`<mixture>`)

`<mixture>` is a top-level sibling of `<molecule>` and `<reaction>` for non-covalently bound systems: solutions, blends, alloys, formulations. A mixture does **not** define a new molecular graph; it references existing molecules and assigns composition fractions.

```xml
<molecule id="water" name="Water"> … </molecule>
<molecule id="ethanol" name="Ethanol"> … </molecule>

<mixture id="ethanol_40" name="40% v/v ethanol in water">
  <component ref="ethanol" volume-fraction="0.40" />
  <component ref="water"   volume-fraction="0.60" />
</mixture>
```

| Attribute on `<mixture>` | Required | Description                                          |
|--------------------------|----------|------------------------------------------------------|
| `id`                     | yes      | Unique identifier                                    |
| `name`                   | no       | Human-readable name                                  |
| `phase`                  | no       | `solution`, `blend`, `dispersion`, `alloy`, `other`  |

| Attribute on `<component>` | Required | Description                                                                                  |
|----------------------------|----------|----------------------------------------------------------------------------------------------|
| `ref`                      | yes      | `id` of a `<molecule>` or `<mixture>` declared at document level                             |
| `mass-fraction`            | no       | Mass fraction (float in `[0, 1]`)                                                            |
| `mole-fraction`            | no       | Mole fraction (float in `[0, 1]`)                                                            |
| `volume-fraction`          | no       | Volume fraction (float in `[0, 1]`)                                                          |
| `mass-ratio`               | no       | Mass ratio component in a `p:q:…` form across sibling components                             |
| `mole-ratio`               | no       | Mole ratio component                                                                         |
| `role`                     | no       | `solvent`, `solute`, `filler`, `plasticiser`, `additive`, or user-defined                    |
| `id`                       | no       | Unique id for this component instance                                                        |

Exactly one of `mass-fraction`, `mole-fraction`, `volume-fraction`, `mass-ratio`, `mole-ratio` should be declared per `<component>`; mixing different composition bases across siblings of the same `<mixture>` is a validation error. Fractions across sibling components must sum to `1.0` within a tolerance of `1e-6`; ratio fields must all share the same basis.

Mixtures may reference other mixtures (nested formulations, e.g. a buffer added to a polymer dispersion).

---

# Part V: Spatial Layout & Transformations

## 11. Geometry & Spatial Orientation

Geometry is **optional** and layered on top of topology. A CSML file is valid without any geometry — it then describes connectivity only (a molecular graph).

### 11.1 Precedence Between Topology and Geometry

When topological stereodescriptors (e.g. `stereo="E"` on a double bond, `chirality="R"` on an atom) appear alongside explicit 3D `<coordinates>` that would imply a different configuration, CSML resolves the conflict as follows:

1. **Topology wins for semantic interpretation.** A parser computing chemical identity (InChI, SMILES export, isomer counting) must prefer the topological stereodescriptor.
2. **Geometry wins for rendering and simulation.** A renderer, molecular-mechanics engine, or visualiser must use the coordinates as given.
3. **Validators must warn** when the two disagree. A compliant writer should never produce such a file.

If only topology is given, renderers may generate conforming coordinates. If only geometry is given, parsers should infer stereodescriptors from the coordinates and populate them in-memory.

### 11.2 `<coordinates>` — Explicit Positioning

Absolute 2D or 3D positions for atoms.

```xml
<coordinates dimension="2d">
  <point atom="C1" x="0.0"   y="0.0" />
  <point atom="C2" x="1.54"  y="0.0" />
  <point atom="C3" x="2.31"  y="1.33" />
</coordinates>
```

For 3D, add `dimension="3d"` and include `z`:

```xml
<coordinates dimension="3d">
  <point atom="C1" x="0.0" y="0.0" z="0.0" />
</coordinates>
```

Units default to Ångströms. Override with `units="pm"` or `units="nm"`.

`<coordinates>` may appear directly inside `<molecule>` or — preferred for readability when combined with other constraints — nested inside `<geometry>` (§11.3).

### 11.3 `<geometry>` Constraints

Multiple geometry statements can be grouped for readability. `<geometry>` acts as a container for any combination of `<coordinates>`, `<angle>`, `<torsion>`, and `<length>`.

#### 11.3.1 `<angle>` — Bond Angles

```xml
<!-- The C1–C2–C3 angle is 112° -->
<angle atoms="C1 C2 C3" value="112.0" unit="deg" />
```

#### 11.3.2 `<torsion>` — Dihedral Angles

```xml
<!-- C1–C2–C3–C4 dihedral is 180° (anti conformation) -->
<torsion atoms="C1 C2 C3 C4" value="180.0" unit="deg" />
```

#### 11.3.3 `<length>` — Bond Lengths

```xml
<length atoms="C1 C2" value="1.54" unit="angstrom" />
```

#### 11.3.4 Combined Block

```xml
<geometry>
  <coordinates dimension="3d">
    <point atom="C1" x="0.0" y="0.0" z="0.0" />
    <point atom="C2" x="1.54" y="0.0" z="0.0" />
  </coordinates>
  <angle atoms="C1 C2 C3" value="109.5" />
  <angle atoms="C2 C3 C4" value="109.5" />
  <torsion atoms="C1 C2 C3 C4" value="180.0" />
</geometry>
```

---

## 12. Reactions & Transformations

### 12.1 The `<reaction>` Element

`<reaction>` is a top-level sibling of `<molecule>` and `<mixture>`.

```xml
<reaction id="condensation" type="condensation">
  <reactant ref="hexamethylenediamine" />
  <reactant ref="adipic_acid" />
  <product ref="nylon66" />
  <byproduct>
    <molecule id="water" name="Water"> … </molecule>
  </byproduct>
  <catalyst ref="p_toluenesulfonic_acid" />
  <conditions temperature="280" temperature-unit="C"
              pressure="1" pressure-unit="atm"
              time="4" time-unit="h"
              yield="0.92" />
</reaction>
```

| Attribute on `<reaction>` | Required | Description                                                                 |
|---------------------------|----------|-----------------------------------------------------------------------------|
| `id`                      | yes      | Unique identifier                                                           |
| `type`                    | no       | Free-text reaction class (`condensation`, `SN2`, `Diels-Alder`, …)          |
| `name`                    | no       | Human-readable name                                                         |

### 12.2 Reactants, Products, and Byproducts

Each `<reactant>`, `<product>`, and `<byproduct>` contains either a single `ref` attribute **or** a single inline `<molecule>` child — never both.

| Element       | Meaning                                                                      |
|---------------|------------------------------------------------------------------------------|
| `<reactant>`  | A starting material consumed by the reaction. Atom-mapped against products. |
| `<product>`   | A principal product. Atom-mapped against reactants.                          |
| `<byproduct>` | A secondary product (often small molecules: water, HCl, CO2). Atom-mapped.  |

Each may carry an optional `stoichiometry` attribute (positive float, default `1`) and an optional `id`.

### 12.3 Reagents, Catalysts, and Solvents

Three additional participant classes capture substances that are present but are not the primary atoms-balanced reactants:

| Element      | Meaning                                                                                  |
|--------------|------------------------------------------------------------------------------------------|
| `<reagent>`  | A stoichiometric helper substance that is consumed but is not atom-mapped into products  |
| `<catalyst>` | A species that accelerates the reaction without net consumption                          |
| `<solvent>`  | The bulk medium in which the reaction is run                                             |

Each element takes either a `ref` attribute pointing to a `<molecule>` or `<mixture>` declared at document level, or an inline `<molecule>` child. Additional attributes:

| Attribute       | Applies to                          | Description                                               |
|-----------------|-------------------------------------|-----------------------------------------------------------|
| `amount`        | `<reagent>`, `<catalyst>`           | Numeric quantity (float)                                  |
| `amount-unit`   | `<reagent>`, `<catalyst>`           | `equiv`, `mol%`, `wt%`, `g`, `mmol`                       |
| `role`          | any                                 | Free-text (e.g. `base`, `oxidant`, `ligand`)              |

Example:

```xml
<reaction id="suzuki_1" type="cross-coupling">
  <reactant ref="aryl_bromide" />
  <reactant ref="boronic_acid" />
  <product ref="biaryl" />
  <catalyst ref="pd_pph3_4" amount="5" amount-unit="mol%" role="Pd source" />
  <reagent ref="potassium_carbonate" amount="2" amount-unit="equiv" role="base" />
  <solvent ref="toluene_water" />
  <conditions temperature="80" temperature-unit="C"
              time="12" time-unit="h" yield="0.88" />
</reaction>
```

### 12.4 Reaction Conditions & Yields

`<conditions>` captures the environmental parameters of the reaction.

| Attribute          | Description                                                                            |
|--------------------|----------------------------------------------------------------------------------------|
| `temperature`      | Numeric value                                                                          |
| `temperature-unit` | `C`, `K`, `F`                                                                          |
| `pressure`         | Numeric value                                                                          |
| `pressure-unit`    | `atm`, `bar`, `Pa`, `kPa`, `torr`                                                      |
| `time`             | Numeric value                                                                          |
| `time-unit`        | `s`, `min`, `h`, `d`                                                                   |
| `yield`            | Fractional isolated yield in the range `[0, 1]` (float). `0.92` means 92 %.            |
| `atmosphere`       | `air`, `N2`, `Ar`, `vacuum`, free text                                                 |
| `pH`               | Float                                                                                  |

All attributes are optional; declare only those that are known. A `<conditions>` element with a range (e.g. a temperature ramp) may be represented by nesting two or more `<conditions>` elements with an optional `stage` attribute — this is a v0.2 provisional extension and may change in future versions.

### 12.5 Atom Mapping & Stereochemical Tracking

To track how specific atoms move from reactants to products, annotate atoms with the `map` attribute (§4.1). Atoms that share the same `map` value across reactants and products are considered the same atom before and after the reaction:

```xml
<reaction id="esterification" type="esterification">
  <reactant>
    <molecule id="acid">
      <atom id="C1" element="C" map="1" />
      <atom id="O1" element="O" map="2" />  <!-- carbonyl O -->
      <atom id="O2" element="O" map="3" />  <!-- hydroxyl O, leaves as water -->
      <atom id="H1" element="H" map="4" />
    </molecule>
  </reactant>
  <reactant>
    <molecule id="alcohol">
      <atom id="O3" element="O" map="5" />
      <atom id="H2" element="H" map="6" />  <!-- leaves as water -->
      <atom id="C2" element="C" map="7" />
    </molecule>
  </reactant>
  <product>
    <molecule id="ester">
      <atom id="C1" element="C" map="1" />
      <atom id="O1" element="O" map="2" />
      <atom id="O3" element="O" map="5" />
      <atom id="C2" element="C" map="7" />
    </molecule>
  </product>
  <byproduct>
    <molecule id="water">
      <atom id="O" element="O" map="3" />
      <atom id="H1" element="H" map="4" />
      <atom id="H2" element="H" map="6" />
    </molecule>
  </byproduct>
</reaction>
```

Map values are integers unique within the reaction; they have no meaning outside the containing `<reaction>`.

#### 12.5.1 Stereochemical Change

When a mapped reacting atom is a stereocentre whose configuration is relevant to the reaction mechanism (S_N2 inversion, S_N1 racemisation, retention in neighbouring-group participation, etc.), declare the change explicitly with `<stereo-change>`:

```xml
<reaction id="sn2_displacement" type="SN2">
  <reactant>
    <molecule id="bromide">
      <atom id="C*" element="C" map="1" chirality="R" />
      <!-- ... -->
    </molecule>
  </reactant>
  <product>
    <molecule id="azide">
      <atom id="C*" element="C" map="1" chirality="S" />
      <!-- ... -->
    </molecule>
  </product>
  <stereo-change map="1" mode="inversion" />
</reaction>
```

| Attribute on `<stereo-change>` | Required | Description                                                                                                         |
|--------------------------------|----------|---------------------------------------------------------------------------------------------------------------------|
| `map`                          | yes      | Atom-map index identifying the mapped stereocentre pair                                                             |
| `mode`                         | yes      | `retention`, `inversion`, `racemisation`, `epimerisation`, `defined` (see below)                                    |
| `from-config`                  | no       | Explicit starting descriptor (`R`, `S`, `Ra`, `Sa`, `Rp`, `Sp`, ...). Overrides the reactant-side atom's `chirality`. |
| `to-config`                    | no       | Explicit ending descriptor, similarly overriding the product side                                                   |
| `element`                      | no       | `point` (default), `axial`, `planar` - which stereogenic element the change describes                               |
| `id`                           | no       | Unique id                                                                                                           |

`mode` semantics:

- `retention` — product configuration matches reactant configuration.
- `inversion` — product configuration is the opposite of reactant (Walden inversion).
- `racemisation` — product is a 50:50 mixture; any earlier `chirality` on the product-side atom is informational only.
- `epimerisation` — only this centre inverts while other mapped stereocentres retain.
- `defined` — product configuration is specified independently by the product-side `chirality`/`<chiral-axis>`/`<chiral-plane>` declaration; this mode exists for cases where neither retention nor inversion is a clean description (e.g. ring-contraction rearrangements).

If the mapped reactant and product atoms carry explicit `chirality` attributes, they must be consistent with the declared `mode` (e.g. `mode="inversion"` with reactant `R` requires product `S`). Disagreement is a validation error.

`<stereo-change>` elements live directly inside `<reaction>` and may appear multiple times when several mapped centres change independently.

---

# Part VI: Meta-Rules

## 13. Parser Behavior

### 13.1 Compliance Profiles & Versioning

A single profile flag on the root element declares which feature groups a document uses, so parsers can reject early when they don't support a requested capability.

```xml
<csml version="0.2" profile="polymer">
  …
</csml>
```

#### 13.1.1 Profiles

| Profile    | Includes                                                                                                |
|------------|---------------------------------------------------------------------------------------------------------|
| `core`     | §§ 1–8, 10.1, 11, 13, 14. Atoms, bonds, geometry, rings, groups, branches, H-bonds, variables.          |
| `polymer`  | `core` + §§ 9, 10.2. Repeat units, copolymers, sequences, substituents, tacticity, mixtures.            |
| `reaction` | `core` + § 12. Reactions, atom mapping, stereo-change, byproducts, reagents/catalysts/solvents.         |
| `full`     | All of the above. **Default** if `profile` is omitted.                                                  |

A parser advertises which profiles it supports. When it encounters a document whose `profile` attribute lists features it does not support, it must refuse to parse and report the offending profile. A parser may claim "CSML 0.2 Core compliance" while completely ignoring `<reaction>`, `<repeat>`, and `<copolymer>` blocks — documents that rely on those features must declare a matching `profile` and will be rejected.

#### 13.1.2 Version Handling

The `version` attribute on `<csml>` is a two-component string (`major.minor`):

- **Major version mismatch** — If the document's major version is higher than the parser's, the parser **must reject** the document.
- **Minor version higher than parser's** — The parser **should** attempt to parse, emit a warning, and skip any elements or attributes it does not recognise. It must not fail on unknown content in namespaced extensions.
- **Minor version lower than parser's** — Always accept. Newer parsers MUST remain backward-compatible within a major version.

### 13.2 Unknown Content Handling

Within the default (unnamespaced) part of a document, unknown elements or attributes are an error at profiles `core`, `polymer`, and `reaction`. Within namespaced extensions (§2.3), unknown content must be skipped silently.

---

## 14. Canonicalization & Data Hashing

For deterministic hashing, diffing, and content-addressable storage, CSML defines a canonical form.

### 14.1 Strict Element Order

A **container scope** is any element that holds structural children: `<csml>`, `<molecule>`, `<mixture>`, `<group>`, `<group-ref>`, `<repeat>`, `<copolymer>`, `<sequence>`, `<segment>`, `<branch>`, `<cap>`, `<reaction>`, `<reactant>`, `<product>`, and `<byproduct>`.

#### 14.1.1 Root Scope (`<csml>`)

Children of `<csml>` appear in this order:

1. `<meta>`
2. `<variables>` (document-level, if used outside any `<molecule>`)
3. `<molecule>` (one or more, in document order as authored)
4. `<mixture>` (one or more)
5. `<reaction>` (one or more)
6. Extension-namespaced siblings (e.g. `cryst:unit-cell`), sorted lexicographically by qualified name

#### 14.1.2 Molecule and Structural Scopes

Within `<molecule>`, `<group>`, `<repeat>`, `<branch>`, `<copolymer>`, `<sequence>`, `<segment>`, and `<cap>`, children appear in this order. **Nodes are declared before edges**: every element on which an `id` can be defined appears before any element that references that `id` by a `from` / `to` / similar attribute.

1. `<meta>` (molecule scope only, if present)
2. `<variables>` (local scope)
3. Node declarations (atoms and atom-like constructs):
   1. `<atom>` and `<atom-list>`
   2. `<ring>`
   3. `<group>` (local definitions)
   4. `<group-ref>`, `<substituent>`
   5. `<branch>`
   6. `<repeat>`, `<copolymer>`, `<sequence>`
4. Edge declarations (elements whose operands are ids declared above):
   1. `<bond>`, `<bond-chain>`, `<multi-bond>`
   2. `<fused-ring>`
   3. `<connector>`
   4. `<anchor>`
5. `<geometry>` (or standalone `<coordinates>`, `<angle>`, `<torsion>`, `<length>`)
6. `<configuration>`
7. `<cap>` (inside `<repeat>`/`<copolymer>`)
8. `<chiral-axis>`, `<chiral-plane>`
9. Non-covalent / cross-scope relations: `<hydrogen-bond>`, `<crosslink>`

Rationale: a parser can resolve every `id` reference in a single forward pass, because the referenced element has already been declared. Nodes (atoms, rings, groups, repeats, branches) come before edges (bonds, fusions, connectors, crosslinks) that would otherwise forward-reference an id the parser has not yet seen.

#### 14.1.3 `<group-ref>` Scope

Children of `<group-ref>` appear in this order:

1. `<attach>` (in the order `anchor` attributes are declared in the referenced `<group>`; ties broken lexicographically by `anchor`)
2. Structural overrides or local declarations, as in §14.1.2

#### 14.1.4 Reaction Scope (`<reaction>`)

Children of `<reaction>` appear in this order:

1. `<meta>` (if present)
2. `<reactant>` (in authored order; canonical writers must preserve stoichiometric order)
3. `<product>` (in authored order)
4. `<byproduct>` (in authored order)
5. `<reagent>`, `<catalyst>`, `<solvent>` (each in authored order within its class)
6. `<conditions>`
7. `<stereo-change>` (one or more; ordered by ascending `map` value, ties broken lexicographically by `id`)

Each `<reactant>`, `<product>`, and `<byproduct>` contains either a single `ref` attribute **or** a single inline `<molecule>` child — never both. When inline, the `<molecule>` is the sole structural child and follows §14.1.2 internally.

#### 14.1.5 Mixture Scope (`<mixture>`)

Children of `<mixture>` appear in this order:

1. `<meta>` (if present)
2. `<component>` (in authored order)

#### 14.1.6 Cross-Scope Placement

`<crosslink>` (§9.7) and `<hydrogen-bond>` (§10.1) must be declared at the **lowest common ancestor scope** of their endpoints. In practice this is almost always the root `<molecule>` — nesting them inside a `<branch>` or `<repeat>` where one endpoint is not visible is a validation error.

### 14.2 Attribute Order

Attributes on any element appear in the order listed in the element's specification table. Unknown-namespace attributes appear after all core attributes, sorted lexicographically by qualified name.

### 14.3 Whitespace and ID Normalization

- One element per line at any nesting level.
- Indentation: two spaces per level. No tabs.
- No trailing whitespace.
- A single blank line between top-level children of `<molecule>` is allowed for readability and preserved by canonicalization; multiple blank lines collapse to one.
- Where a canonical writer is free to choose IDs (e.g. internally generated IDs after expansion of `<atom-list>`), it must emit them in `{prefix}{index}` form with the smallest index that does not conflict.

A canonical-form file hashes deterministically under SHA-256 and supports line-level `diff`.

---

## Appendix A: CSML vs. Existing Formats

| Feature                   | CSML | SMILES | MOL/SDF | CML | InChI |
|---------------------------|------|--------|---------|-----|-------|
| Human-readable            | ✓    | ✓      | ✗       | ✓   | ✗     |
| Polymer repeat units      | ✓    | ✗      | ~       | ✗   | ✗     |
| Copolymer patterns        | ✓    | ✗      | ✗       | ✗   | ✗     |
| Aromatic ring systems     | ✓    | ✓      | ✓       | ✓   | ✓     |
| 3D geometry               | ✓    | ✗      | ✓       | ✓   | ✗     |
| Reusable fragments/groups | ✓    | ✗      | ✗       | ~   | ✗     |
| Reaction support          | ✓    | ✓      | ✓       | ✓   | ✗     |
| Extensible (namespaces)   | ✓    | ✗      | ✗       | ✓   | ✗     |
| End-group specification   | ✓    | ✗      | ✗       | ✗   | ✗     |
| Bond-angle / torsion      | ✓    | ✗      | ~       | ✓   | ✗     |
| Haptic / multicenter      | ✓    | ✗      | ~       | ~   | ✗     |
| Atom-mapped reactions     | ✓    | ~      | ✓       | ~   | ✗     |
| Mixtures / formulations   | ✓    | ✗      | ✗       | ~   | ✗     |

---

## Appendix B: Standard Valence Reference

See §4.4.3. This appendix is reserved for future expansion with d-block and f-block coordination-number tables.

---

*CSML Specification v0.2 — Draft*
*Designed for structural chemistry, polymer science, and materials engineering.*