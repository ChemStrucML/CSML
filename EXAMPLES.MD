## 15. Full Examples

### 15.1 1-Hexanol (linear)

```
CH₃–CH₂–CH₂–CH₂–CH₂–CH₂–OH
```

```xml

<csml version="0.2">
    <molecule id="1-hexanol" name="1-Hexanol">

        <atom-list element="C" prefix="C" from="1" to="6"/>
        <atom id="O1" element="O"/>

        <bond-chain atoms="C1 C2 C3 C4 C5 C6" order="single"/>
        <bond from="C6" to="O1" order="single"/>

        <!-- Implicit hydrogens fill the rest automatically -->

        <geometry>
            <angle atoms="C1 C2 C3" value="112.0"/>
            <angle atoms="C2 C3 C4" value="112.0"/>
            <angle atoms="C3 C4 C5" value="112.0"/>
            <angle atoms="C4 C5 C6" value="112.0"/>
            <angle atoms="C5 C6 O1" value="109.5"/>
            <torsion atoms="C1 C2 C3 C4" value="180.0"/>
            <torsion atoms="C2 C3 C4 C5" value="180.0"/>
            <torsion atoms="C3 C4 C5 C6" value="180.0"/>
        </geometry>

    </molecule>
</csml>
```

### 15.2 3-Hexanol (branched isomer)

```
CH₃–CH₂–CH(OH)–CH₂–CH₂–CH₃
```

```xml

<csml version="0.2">
    <molecule id="3-hexanol" name="3-Hexanol">

        <atom-list element="C" prefix="C" from="1" to="6"/>
        <atom id="O1" element="O"/>

        <!-- Merge: adds stereochemistry to the existing C3 (see §4.3) -->
        <atom id="C3" element="C" chirality="R"/>

        <bond-chain atoms="C1 C2 C3 C4 C5 C6" order="single"/>

        <!-- Hydroxyl on C3 instead of C6 -->
        <bond from="C3" to="O1" order="single"/>

    </molecule>
</csml>
```

### 15.3 Cyclohexanol

```xml

<csml version="0.2">
    <molecule id="cyclohexanol" name="Cyclohexanol">

        <atom-list element="C" prefix="C" from="1" to="6"/>
        <atom id="O1" element="O"/>

        <ring id="hexane_ring" size="6" aromatic="false">
            <member atom="C1"/>
            <member atom="C2"/>
            <member atom="C3"/>
            <member atom="C4"/>
            <member atom="C5"/>
            <member atom="C6"/>
        </ring>

        <bond from="C1" to="O1" order="single"/>

    </molecule>
</csml>
```

### 15.4 Benzene (aromatic)

```xml

<csml version="0.2">
    <molecule id="benzene" name="Benzene">

        <atom-list element="C" prefix="C" from="1" to="6"/>

        <ring id="benz" size="6" aromatic="true">
            <member atom="C1"/>
            <member atom="C2"/>
            <member atom="C3"/>
            <member atom="C4"/>
            <member atom="C5"/>
            <member atom="C6"/>
        </ring>

        <!-- All hydrogens implicit. All bonds inferred as aromatic by the ring. -->

    </molecule>
</csml>
```

### 15.5 Phenol

```xml

<csml version="0.2">
    <molecule id="phenol" name="Phenol">

        <atom-list element="C" prefix="C" from="1" to="6"/>
        <atom id="O1" element="O"/>

        <ring id="benz" size="6" aromatic="true">
            <member atom="C1"/>
            <member atom="C2"/>
            <member atom="C3"/>
            <member atom="C4"/>
            <member atom="C5"/>
            <member atom="C6"/>
        </ring>

        <bond from="C1" to="O1" order="single"/>

    </molecule>
</csml>
```

### 15.6 Naphthalene (fused aromatic)

```xml

<csml version="0.2">
    <molecule id="naphthalene" name="Naphthalene">

        <atom-list element="C" prefix="C" from="1" to="10"/>

        <ring id="ring_a" size="6" aromatic="true">
            <member atom="C1"/>
            <member atom="C2"/>
            <member atom="C3"/>
            <member atom="C4"/>
            <member atom="C5"/>
            <member atom="C6"/>
        </ring>

        <ring id="ring_b" size="6" aromatic="true">
            <member atom="C5"/>
            <member atom="C6"/>
            <member atom="C7"/>
            <member atom="C8"/>
            <member atom="C9"/>
            <member atom="C10"/>
        </ring>

        <fused-ring rings="ring_a ring_b" shared-atoms="C5 C6"/>

    </molecule>
</csml>
```

### 15.7 Nylon-6 (Polycaprolactam)

```
–[NH–(CH₂)₅–CO]ₙ–
```

```xml

<csml version="0.2">
    <molecule id="nylon6" name="Nylon-6 (Polycaprolactam)">

        <repeat id="caprolactam" n="n" end-groups="capped">

            <!-- The amide nitrogen -->
            <atom id="N1" element="N"/>

            <!-- Five methylene groups -->
            <atom-list element="C" prefix="C" from="1" to="5"/>

            <!-- The carbonyl carbon -->
            <atom id="C6" element="C"/>
            <atom id="O1" element="O"/>

            <!-- Backbone bonds -->
            <bond from="N1" to="C1" order="single"/>
            <bond-chain atoms="C1 C2 C3 C4 C5 C6" order="single"/>
            <bond from="C6" to="O1" order="double"/>

            <!-- Connection logic:
                 tail (C6) bonds to head (N1) of the next unit via amide bond -->
            <connector head="N1" tail="C6" bond-order="single"/>

            <!-- Chain ends -->
            <cap position="head">
                <atom id="H_end" element="H"/>
                <bond from="H_end" to="N1" order="single"/>
            </cap>
            <cap position="tail">
                <group-ref ref="std:hydroxyl">
                    <attach anchor="O" to="C6" bond-order="single"/>
                </group-ref>
            </cap>

        </repeat>

    </molecule>
</csml>
```

### 15.8 Nylon-6,6 (Polyhexamethylene Adipamide)

```
–[NH–(CH₂)₆–NH–CO–(CH₂)₄–CO]ₙ–
```

This is a **condensation copolymer** with two distinct monomers: hexamethylenediamine and adipic acid. Expressed using
`<copolymer>` directly at molecule level:

```xml

<csml version="0.2">
    <molecule id="nylon66" name="Nylon-6,6">

        <!-- ═══════════════════════════════════════════════
             MONOMER A: Hexamethylenediamine residue
             ═══════════════════════════════════════════════ -->
        <group id="diamine_unit">
            <atom id="N1" element="N"/>
            <atom-list element="C" prefix="C" from="1" to="6"/>
            <atom id="N2" element="N"/>

            <bond from="N1" to="C1" order="single"/>
            <bond-chain atoms="C1 C2 C3 C4 C5 C6" order="single"/>
            <bond from="C6" to="N2" order="single"/>

            <anchor atom="N1" role="head"/>
            <anchor atom="N2" role="tail"/>
        </group>

        <!-- ═══════════════════════════════════════════════
             MONOMER B: Adipic acid residue
             ═══════════════════════════════════════════════ -->
        <group id="diacid_unit">
            <atom id="C1" element="C"/>
            <atom id="O1" element="O"/>
            <atom-list element="C" prefix="M" from="1" to="4"/>
            <atom id="C2" element="C"/>
            <atom id="O2" element="O"/>

            <bond from="C1" to="O1" order="double"/>
            <bond from="C1" to="M1" order="single"/>
            <bond-chain atoms="M1 M2 M3 M4" order="single"/>
            <bond from="M4" to="C2" order="single"/>
            <bond from="C2" to="O2" order="double"/>

            <anchor atom="C1" role="head"/>
            <anchor atom="C2" role="tail"/>
        </group>

        <!-- ═══════════════════════════════════════════════
             POLYMER: alternating copolymer at molecule level
             ═══════════════════════════════════════════════ -->
        <copolymer id="nylon66_cp" n="n" end-groups="capped" pattern="alternating">
            <unit ref="diamine_unit"/>
            <unit ref="diacid_unit"/>

            <cap position="head">
                <atom id="H_cap" element="H"/>
                <bond from="H_cap" to="diamine_unit.N1" order="single"/>
            </cap>
            <cap position="tail">
                <group-ref ref="std:hydroxyl">
                    <attach anchor="O" to="diacid_unit.C2" bond-order="single"/>
                </group-ref>
            </cap>
        </copolymer>

    </molecule>
</csml>
```

### 15.9 Kevlar (Poly-paraphenylene Terephthalamide)

An aromatic polyamide combining aromatic rings with amide linkages.

```xml

<csml version="0.2">
    <molecule id="kevlar" name="Kevlar (PPTA)">

        <!-- ═══════════════════════════════════════════
             MONOMER A: p-Phenylenediamine residue
             ═══════════════════════════════════════════ -->
        <group id="ppd_unit">
            <atom id="N1" element="N"/>
            <atom-list element="C" prefix="R" from="1" to="6"/>
            <atom id="N2" element="N"/>

            <ring id="ppd_ring" size="6" aromatic="true">
                <member atom="R1"/>
                <member atom="R2"/>
                <member atom="R3"/>
                <member atom="R4"/>
                <member atom="R5"/>
                <member atom="R6"/>
            </ring>

            <!-- para substitution: N on R1 and R4 -->
            <bond from="N1" to="R1" order="single"/>
            <bond from="R4" to="N2" order="single"/>

            <anchor atom="N1" role="head"/>
            <anchor atom="N2" role="tail"/>
        </group>

        <!-- ═══════════════════════════════════════════
             MONOMER B: Terephthaloyl residue
             ═══════════════════════════════════════════ -->
        <group id="tpc_unit">
            <atom id="C1" element="C"/>
            <atom id="O1" element="O"/>
            <atom-list element="C" prefix="R" from="1" to="6"/>
            <atom id="C2" element="C"/>
            <atom id="O2" element="O"/>

            <ring id="tpc_ring" size="6" aromatic="true">
                <member atom="R1"/>
                <member atom="R2"/>
                <member atom="R3"/>
                <member atom="R4"/>
                <member atom="R5"/>
                <member atom="R6"/>
            </ring>

            <!-- para substitution: carbonyl on R1 and R4 -->
            <bond from="C1" to="R1" order="single"/>
            <bond from="C1" to="O1" order="double"/>
            <bond from="R4" to="C2" order="single"/>
            <bond from="C2" to="O2" order="double"/>

            <anchor atom="C1" role="head"/>
            <anchor atom="C2" role="tail"/>
        </group>

        <!-- ═══════════════════════════════════════════
             POLYMER
             ═══════════════════════════════════════════ -->
        <copolymer id="kevlar_cp" n="n" end-groups="open" pattern="alternating">
            <unit ref="ppd_unit"/>
            <unit ref="tpc_unit"/>
        </copolymer>

    </molecule>
</csml>
```

### 15.10 Polyethylene Terephthalate (PET)

A polyester — demonstrating the `<repeat>` system with ester linkages instead of amide.

```xml

<csml version="0.2">
    <molecule id="pet" name="PET (Polyethylene Terephthalate)">

        <repeat id="pet_ru" n="n" end-groups="open">

            <!-- Ethylene glycol residue -->
            <atom id="O1" element="O"/>
            <atom id="C1" element="C"/>
            <atom id="C2" element="C"/>
            <atom id="O2" element="O"/>

            <!-- Terephthalic acid residue -->
            <atom id="C3" element="C"/>
            <atom id="O3" element="O"/>
            <atom-list element="C" prefix="R" from="1" to="6"/>
            <atom id="C4" element="C"/>
            <atom id="O4" element="O"/>
            <atom id="O5" element="O"/>

            <ring id="pet_ring" size="6" aromatic="true">
                <member atom="R1"/>
                <member atom="R2"/>
                <member atom="R3"/>
                <member atom="R4"/>
                <member atom="R5"/>
                <member atom="R6"/>
            </ring>

            <bond from="O1" to="C1" order="single"/>
            <bond from="C1" to="C2" order="single"/>
            <bond from="C2" to="O2" order="single"/>
            <bond from="O2" to="C3" order="single"/>
            <bond from="C3" to="O3" order="double"/>
            <bond from="C3" to="R1" order="single"/>
            <bond from="R4" to="C4" order="single"/>
            <bond from="C4" to="O4" order="double"/>
            <bond from="C4" to="O5" order="single"/>

            <connector head="O1" tail="O5" bond-order="single"/>

        </repeat>

    </molecule>
</csml>
```

### 15.11 Ferrocene (haptic bonding)

```xml

<csml version="0.2">
    <molecule id="ferrocene" name="Ferrocene">

        <atom id="Fe1" element="Fe" valence="0" implicit-h="0"/>

        <!-- Top Cp ring atoms C1–C5; bottom Cp ring atoms C6–C10 -->
        <atom-list element="C" prefix="C" from="1" to="5"/>
        <atom-list element="C" prefix="C" from="6" to="10"/>

        <ring id="cp_top" size="5" aromatic="true">
            <member atom="C1"/>
            <member atom="C2"/>
            <member atom="C3"/>
            <member atom="C4"/>
            <member atom="C5"/>
        </ring>
        <ring id="cp_bot" size="5" aromatic="true">
            <member atom="C6"/>
            <member atom="C7"/>
            <member atom="C8"/>
            <member atom="C9"/>
            <member atom="C10"/>
        </ring>

        <!-- η⁵ coordination -->
        <multi-bond center="Fe1" ligands="C1 C2 C3 C4 C5"
                    order="dative" hapticity="5"/>
        <multi-bond center="Fe1" ligands="C6 C7 C8 C9 C10"
                    order="dative" hapticity="5"/>

    </molecule>
</csml>
```

### 15.12 Markush example — chlorinated benzene family

One declaration covering chlorobenzene, all dichlorobenzenes, and all trichlorobenzenes.

```xml

<csml version="0.2">
    <molecule id="chlorobenzenes" name="Mono- to tri-chlorobenzene family">

        <atom-list element="C" prefix="C" from="1" to="6"/>
        <ring id="benz" size="6" aromatic="true">
            <member atom="C1"/>
            <member atom="C2"/>
            <member atom="C3"/>
            <member atom="C4"/>
            <member atom="C5"/>
            <member atom="C6"/>
        </ring>

        <substituent ref="std:chloro"
                     targets="C1 C2 C3 C4 C5 C6"
                     mode="any-of"
                     occurrences="1..3">
            <attach anchor="Cl" bond-order="single"/>
        </substituent>

    </molecule>
</csml>
```
