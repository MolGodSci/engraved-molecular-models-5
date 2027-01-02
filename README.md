# Engraved molecular models (part 5)

The collection is split across repositories because of the GitHub size limit. Other parts: [part 1](https://github.com/MolGodSci/engraved-molecular-models), [part 2](https://github.com/MolGodSci/engraved-molecular-models-2), [part 3](https://github.com/MolGodSci/engraved-molecular-models-3), [part 4](https://github.com/MolGodSci/engraved-molecular-models-4).
Each molecule is in exactly one part.

Free, 3D-printable ball-and-stick models of real molecules, with the **element symbol engraved on every atom**.
A student holding the model can read which atom is which and how the atoms are connected, without a colour key and even
from a single-colour print. The models are made for chemistry teachers, students and makers.

Project page: https://molgod.org/engraved-molecular-models/

## What is in this repository

```
models/<CAS>/<name>.stl          the printable mesh (binary STL, coordinates in angstrom)
models/<CAS>/<name>-render.png   a preview render of the same mesh
models/<CAS>/metadata.json       CAS number, name, formula, PubChem CID, SHA-256 of the STL, citation DOI, Commons URL
```

- Geometry comes from PubChem computed 3D conformers; atomic coordinates and connectivity are not changed.
- Each STL is byte-for-byte the same file as the one on Wikimedia Commons (the SHA-256 in `metadata.json` lets you check it).
- **Scale before printing:** STL has no unit and these files are in angstrom, so scale them (for example 10x) in your slicer.
- New molecules are added over time; this list is regenerated on every update.

## Licence

All models, renders and metadata are licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**,
see [LICENSE](LICENSE). Credit "MolGod.org", link to the original and to the licence, say what you changed, and share
adaptations under the same licence. Suggested attribution:

> "<Molecule> 3D model by MolGod.org, https://molgod.org/engraved-molecular-models/, CC BY-SA 4.0"

## How to cite

Please cite the **Zenodo concept DOI** of each molecule (column "Cite" below). It always resolves to the latest version of the
record. This repository has no DOI of its own; it is a mirror for convenient download, not a separate dataset.
`CITATION.cff` describes the collection.

Themed collections of the same models are also deposited in research repositories (B2SHARE, OSF); they are linked from the
project page above.

## Models (27)

| Molecule | CAS | Formula | Cite (Zenodo concept DOI) | Wikimedia Commons | MolGod page | PubChem CID |
|---|---|---|---|---|---|---|
| [(1,1'-Bicyclohexyl)-4,4'-diol](models/20601-38-1/metadata.json) | 20601-38-1 | C12H22O2 | [10.5281/zenodo.25740269](https://doi.org/10.5281/zenodo.25740269) | [Commons](https://commons.wikimedia.org/wiki/File%3A%281%2C1%27-Bicyclohexyl%29-4%2C4%27-diol-3D-molecular-model-engraved-CAS-20601-38-1.stl) | [molgod.org](https://molgod.org/molecule/20601-38-1/) | [88608](https://pubchem.ncbi.nlm.nih.gov/compound/88608) |
| [1,1,1,5,5,5-Hexamethyl-3-phenyl-3-(trimethylsilyloxy)trisiloxane](models/2116-84-9/metadata.json) | 2116-84-9 | C15H32O3Si4 | [10.5281/zenodo.25783709](https://doi.org/10.5281/zenodo.25783709) | [Commons](https://commons.wikimedia.org/wiki/File%3A1%2C1%2C1%2C5%2C5%2C5-Hexamethyl-3-phenyl-3-%28trimethylsilyloxy%29trisiloxane-3D-molecular-model-engraved-CAS-2116-84-9.stl) | [molgod.org](https://molgod.org/molecule/2116-84-9/) | [62427](https://pubchem.ncbi.nlm.nih.gov/compound/62427) |
| [1,1,1-Trimethoxypropane](models/24823-81-2/metadata.json) | 24823-81-2 | C6H14O3 | [10.5281/zenodo.25868013](https://doi.org/10.5281/zenodo.25868013) | [Commons](https://commons.wikimedia.org/wiki/File%3A1%2C1%2C1-Trimethoxypropane-3D-molecular-model-engraved-CAS-24823-81-2.stl) | [molgod.org](https://molgod.org/molecule/24823-81-2/) | [141145](https://pubchem.ncbi.nlm.nih.gov/compound/141145) |
| [2,4,5-Trifluorophenylacetic acid](models/209995-38-0/metadata.json) | 209995-38-0 | C8H5F3O2 | [10.5281/zenodo.25783553](https://doi.org/10.5281/zenodo.25783553) | [Commons](https://commons.wikimedia.org/wiki/File%3A2%2C4%2C5-Trifluorophenylacetic_acid-3D-molecular-model-engraved-CAS-209995-38-0.stl) | [molgod.org](https://molgod.org/molecule/209995-38-0/) | [2777950](https://pubchem.ncbi.nlm.nih.gov/compound/2777950) |
| [2-Methyl-2-adamantanol](models/702-98-7/metadata.json) | 702-98-7 | C11H18O | [10.5281/zenodo.25712108](https://doi.org/10.5281/zenodo.25712108) | [Commons](https://commons.wikimedia.org/wiki/File%3A2-Methyl-2-adamantanol-3D-molecular-model-engraved-CAS-702-98-7.stl) | [molgod.org](https://molgod.org/molecule/702-98-7/) | [136545](https://pubchem.ncbi.nlm.nih.gov/compound/136545) |
| [3-Amino-6-bromopyrazine-2-carbonitrile](models/17231-51-5/metadata.json) | 17231-51-5 | C5H3BrN4 | [10.5281/zenodo.25701994](https://doi.org/10.5281/zenodo.25701994) | [Commons](https://commons.wikimedia.org/wiki/File%3A3-Amino-6-bromopyrazine-2-carbonitrile-3D-molecular-model-engraved-CAS-17231-51-5.stl) | [molgod.org](https://molgod.org/molecule/17231-51-5/) | [11052611](https://pubchem.ncbi.nlm.nih.gov/compound/11052611) |
| [4,7-Dichloroisatin](models/18711-13-2/metadata.json) | 18711-13-2 | C8H3Cl2NO2 | [10.5281/zenodo.25737695](https://doi.org/10.5281/zenodo.25737695) | [Commons](https://commons.wikimedia.org/wiki/File%3A4%2C7-Dichloroisatin-3D-molecular-model-engraved-CAS-18711-13-2.stl) | [molgod.org](https://molgod.org/molecule/18711-13-2/) | [2734793](https://pubchem.ncbi.nlm.nih.gov/compound/2734793) |
| [5,6-Dichloro-1H-benzimidazole-2-thiol](models/19462-98-7/metadata.json) | 19462-98-7 | C7H4Cl2N2S | [10.5281/zenodo.25737857](https://doi.org/10.5281/zenodo.25737857) | [Commons](https://commons.wikimedia.org/wiki/File%3A5%2C6-Dichloro-1H-benzimidazole-2-thiol-3D-molecular-model-engraved-CAS-19462-98-7.stl) | [molgod.org](https://molgod.org/molecule/19462-98-7/) | [2774259](https://pubchem.ncbi.nlm.nih.gov/compound/2774259) |
| [5-Amino-1-(tetrahydro-pyran-4-yl)-1H-pyrazole-4-carbonitrile](models/1082745-49-0/metadata.json) | 1082745-49-0 | C9H12N4O | [10.5281/zenodo.24679554](https://doi.org/10.5281/zenodo.24679554) | [Commons](https://commons.wikimedia.org/wiki/File%3A5-Amino-1-%28tetrahydro-pyran-4-yl%29-1H-pyrazole-4-carbonitrile-3D-molecular-model-engraved-CAS-1082745-49-0.stl) | [molgod.org](https://molgod.org/molecule/1082745-49-0/) | [42609130](https://pubchem.ncbi.nlm.nih.gov/compound/42609130) |
| [5-Chloro-2-methyl-4-isothiazolin-3-one](models/26172-55-4/metadata.json) | 26172-55-4 | C4H4ClNOS | [10.5281/zenodo.25890360](https://doi.org/10.5281/zenodo.25890360) | [Commons](https://commons.wikimedia.org/wiki/File%3A5-Chloro-2-methyl-4-isothiazolin-3-one-3D-molecular-model-engraved-CAS-26172-55-4.stl) | [molgod.org](https://molgod.org/molecule/26172-55-4/) | [33344](https://pubchem.ncbi.nlm.nih.gov/compound/33344) |
| [5-Hydroxy-1-tetralone](models/28315-93-7/metadata.json) | 28315-93-7 | C10H10O2 | [10.5281/zenodo.25890413](https://doi.org/10.5281/zenodo.25890413) | [Commons](https://commons.wikimedia.org/wiki/File%3A5-Hydroxy-1-tetralone-3D-molecular-model-engraved-CAS-28315-93-7.stl) | [molgod.org](https://molgod.org/molecule/28315-93-7/) | [119921](https://pubchem.ncbi.nlm.nih.gov/compound/119921) |
| [Allyl Phenyl Carbonate](models/16308-68-2/metadata.json) | 16308-68-2 | C10H10O3 | [10.5281/zenodo.25587199](https://doi.org/10.5281/zenodo.25587199) | [Commons](https://commons.wikimedia.org/wiki/File%3AAllyl_Phenyl_Carbonate-3D-molecular-model-engraved-CAS-16308-68-2.stl) | [molgod.org](https://molgod.org/molecule/16308-68-2/) | [11412694](https://pubchem.ncbi.nlm.nih.gov/compound/11412694) |
| [Chloro(dimethyl)vinylsilane](models/1719-58-0/metadata.json) | 1719-58-0 | C4H9ClSi | [10.5281/zenodo.25701930](https://doi.org/10.5281/zenodo.25701930) | [Commons](https://commons.wikimedia.org/wiki/File%3AChloro%28dimethyl%29vinylsilane-3D-molecular-model-engraved-CAS-1719-58-0.stl) | [molgod.org](https://molgod.org/molecule/1719-58-0/) | [519368](https://pubchem.ncbi.nlm.nih.gov/compound/519368) |
| [Chlorobutanol](models/57-15-8/metadata.json) | 57-15-8 | C4H7Cl3O | [10.5281/zenodo.25637788](https://doi.org/10.5281/zenodo.25637788) | [Commons](https://commons.wikimedia.org/wiki/File%3AChlorobutanol-3D-molecular-model-engraved-CAS-57-15-8.stl) | [molgod.org](https://molgod.org/molecule/57-15-8/) | [5977](https://pubchem.ncbi.nlm.nih.gov/compound/5977) |
| [Cyclohexane, (ethenyloxy)](models/2182-55-0/metadata.json) | 2182-55-0 | C8H14O | [10.5281/zenodo.25783893](https://doi.org/10.5281/zenodo.25783893) | [Commons](https://commons.wikimedia.org/wiki/File%3ACyclohexane%2C_%28ethenyloxy%29-3D-molecular-model-engraved-CAS-2182-55-0.stl) | [molgod.org](https://molgod.org/molecule/2182-55-0/) | [75129](https://pubchem.ncbi.nlm.nih.gov/compound/75129) |
| [Decane, 1,1,1,2,2,3,3,4,4,5,5,6,6,7,7,8,8-heptadecafluoro-10-iodo](models/2043-53-0/metadata.json) | 2043-53-0 | C10H4F17I | [10.5281/zenodo.25740208](https://doi.org/10.5281/zenodo.25740208) | [Commons](https://commons.wikimedia.org/wiki/File%3ADecane%2C_1%2C1%2C1%2C2%2C2%2C3%2C3%2C4%2C4%2C5%2C5%2C6%2C6%2C7%2C7%2C8%2C8-heptadecafluoro-10-iodo-3D-molecular-model-engraved-CAS-2043-53-0.stl) | [molgod.org](https://molgod.org/molecule/2043-53-0/) | [74885](https://pubchem.ncbi.nlm.nih.gov/compound/74885) |
| [Diallylidene pentaerythritol](models/78-19-3/metadata.json) | 78-19-3 | C11H16O4 | [10.5281/zenodo.25711907](https://doi.org/10.5281/zenodo.25711907) | [Commons](https://commons.wikimedia.org/wiki/File%3ADiallylidene_pentaerythritol-3D-molecular-model-engraved-CAS-78-19-3.stl) | [molgod.org](https://molgod.org/molecule/78-19-3/) | [66218](https://pubchem.ncbi.nlm.nih.gov/compound/66218) |
| [Ethyl 5-bromopyridine-3-carboxylate](models/20986-40-7/metadata.json) | 20986-40-7 | C8H8BrNO2 | [10.5281/zenodo.25786095](https://doi.org/10.5281/zenodo.25786095) | [Commons](https://commons.wikimedia.org/wiki/File%3AEthyl_5-bromopyridine-3-carboxylate-3D-molecular-model-engraved-CAS-20986-40-7.stl) | [molgod.org](https://molgod.org/molecule/20986-40-7/) | [140785](https://pubchem.ncbi.nlm.nih.gov/compound/140785) |
| [Ezetimibe](models/163222-33-1/metadata.json) | 163222-33-1 | C24H21F2NO3 | [10.5281/zenodo.25587222](https://doi.org/10.5281/zenodo.25587222) | [Commons](https://commons.wikimedia.org/wiki/File%3AEzetimibe-3D-molecular-model-engraved-CAS-163222-33-1.stl) | [molgod.org](https://molgod.org/molecule/163222-33-1/) | [150311](https://pubchem.ncbi.nlm.nih.gov/compound/150311) |
| [Geniposide](models/24512-63-8/metadata.json) | 24512-63-8 | C17H24O10 | [10.5281/zenodo.25862308](https://doi.org/10.5281/zenodo.25862308) | [Commons](https://commons.wikimedia.org/wiki/File%3AGeniposide-3D-molecular-model-engraved-CAS-24512-63-8.stl) | [molgod.org](https://molgod.org/molecule/24512-63-8/) | [107848](https://pubchem.ncbi.nlm.nih.gov/compound/107848) |
| [Hexanediaminetetra(methylenephosphonic acid)](models/23605-74-5/metadata.json) | 23605-74-5 | C10H28N2O12P4 | [10.5281/zenodo.25862072](https://doi.org/10.5281/zenodo.25862072) | [Commons](https://commons.wikimedia.org/wiki/File%3AHexanediaminetetra%28methylenephosphonic_acid%29-3D-molecular-model-engraved-CAS-23605-74-5.stl) | [molgod.org](https://molgod.org/molecule/23605-74-5/) | [90209](https://pubchem.ncbi.nlm.nih.gov/compound/90209) |
| [Methomyl](models/16752-77-5/metadata.json) | 16752-77-5 | C5H10N2O2S | [10.5281/zenodo.25701884](https://doi.org/10.5281/zenodo.25701884) | [Commons](https://commons.wikimedia.org/wiki/File%3AMethomyl-3D-molecular-model-engraved-CAS-16752-77-5.stl) | [molgod.org](https://molgod.org/molecule/16752-77-5/) | [4109](https://pubchem.ncbi.nlm.nih.gov/compound/4109) |
| [Propanal, 3-methoxy](models/2806-84-0/metadata.json) | 2806-84-0 | C4H8O2 | [10.5281/zenodo.25890385](https://doi.org/10.5281/zenodo.25890385) | [Commons](https://commons.wikimedia.org/wiki/File%3APropanal%2C_3-methoxy-3D-molecular-model-engraved-CAS-2806-84-0.stl) | [molgod.org](https://molgod.org/molecule/2806-84-0/) | [137720](https://pubchem.ncbi.nlm.nih.gov/compound/137720) |
| [Silane, (chloromethyl)diethoxymethyl](models/2212-10-4/metadata.json) | 2212-10-4 | C6H15ClO2Si | [10.5281/zenodo.25783934](https://doi.org/10.5281/zenodo.25783934) | [Commons](https://commons.wikimedia.org/wiki/File%3ASilane%2C_%28chloromethyl%29diethoxymethyl-3D-molecular-model-engraved-CAS-2212-10-4.stl) | [molgod.org](https://molgod.org/molecule/2212-10-4/) | [16650](https://pubchem.ncbi.nlm.nih.gov/compound/16650) |
| [Silane, methoxydimethylphenyl](models/17881-88-8/metadata.json) | 17881-88-8 | C9H14OSi | [10.5281/zenodo.25703973](https://doi.org/10.5281/zenodo.25703973) | [Commons](https://commons.wikimedia.org/wiki/File%3ASilane%2C_methoxydimethylphenyl-3D-molecular-model-engraved-CAS-17881-88-8.stl) | [molgod.org](https://molgod.org/molecule/17881-88-8/) | [140300](https://pubchem.ncbi.nlm.nih.gov/compound/140300) |
| [Tetraisopropyl methylenediphosphonate](models/1660-95-3/metadata.json) | 1660-95-3 | C13H30O6P2 | [10.5281/zenodo.25591648](https://doi.org/10.5281/zenodo.25591648) | [Commons](https://commons.wikimedia.org/wiki/File%3ATetraisopropyl_methylenediphosphonate-3D-molecular-model-engraved-CAS-1660-95-3.stl) | [molgod.org](https://molgod.org/molecule/1660-95-3/) | [74266](https://pubchem.ncbi.nlm.nih.gov/compound/74266) |
| [Thiourea dioxide](models/1758-73-2/metadata.json) | 1758-73-2 | CH4N2O2S | [10.5281/zenodo.25703350](https://doi.org/10.5281/zenodo.25703350) | [Commons](https://commons.wikimedia.org/wiki/File%3AThiourea_dioxide-3D-molecular-model-engraved-CAS-1758-73-2.stl) | [molgod.org](https://molgod.org/molecule/1758-73-2/) | [61274](https://pubchem.ncbi.nlm.nih.gov/compound/61274) |

## Source structures

Kim, S., Chen, J., Cheng, T., et al. (2025). PubChem 2025 update. *Nucleic Acids Research*, 53(D1), D1516-D1525.
https://doi.org/10.1093/nar/gkae1059

## Contact

Questions, classroom feedback and requests for a molecule by its CAS number: https://molgod.org/contact/
