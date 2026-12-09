# DS310-Project-Proposal

| Variable                      |  Description
|:----------------|:--------------------------------
|`code`                         | An identifying code for a particular protein structure
|`chain_name`                   | The name of the protein chain within the molecule  
|`nsub2`                        | Number of subunits of the protein chain
|`sym`                          | A letter and number combination describing the symmetry of the protein structure (i.e., how the protein structure is folded)
|`accession`                    | An identifying letter and number combination code for a protein structure
|`resol`                        | A measure of detail at which a protein structure was determined and identified by researchers/research methods; a smaller measurement corresponds to a finer-detailed structure
|`length_full`                  | Length of protein structure, defined as the number of amino acids in the sequence of the chain
|`Organism`                     | Organism from which protein structure was sampled 
|`foldseek_family_size`         | The number of proteins in an open-source genome database with a similar structure to that of the specified protein, using the software tool Foldseek
|`blast_hits_cov80_eval01_uni50`| Where Foldseek matched similar protein structures, BLAST matched similar *sequences* using a different open-source genome database
|`compactness`                  | A measure of how tightly "packed" a protein structure was in terms of its core residues' ratio to the total residues of the protein structure, the surface area, and the volume of the structure; however, original dataset does not clearly state a concrete formula or method used to calculate the values for this variable
|`surf_area_vol_ratio`          | The surface area of the protein structure (measured in angstrom squared) divided by the total volume of the protein structure (measured in angstrom cubed)
|`Intrasubunit_HBonds`          | The number of hydrogen bonds of the subunit in the protein structure
|`contact_density_3.5A`         | The average amount of residue-residue contacts between heavy atoms (atoms other than hydrogen) at a distance of roughly 3.5 angstrom, divided by the total number of residues in the protein structure; a ratio used to approximately measure how tightly packed a protein structure is
|`contact_density_4A`           | The average amount of residue-residue contact between heavy atoms (atoms other than hydrogen) at a distance of roughly 4.0 angstrom, divided by the total number of residues in the protein structure
|`contact_density_4.5A`         | The average amount of residue-residue contact between heavy atoms (atoms other than hydrogen) at a distance of roughly 4.5 angstrom, divided by the total number of residues in the protein structure
|`contact_density_vdw`          | The average amount of residue-residue contact between heavy atoms (atoms other than hydrogen), using a distance formula with the atoms' van der Waals radii calculated into it, +0.5 angstrom; a calculation that can be better generalized across protein structures with different types of atoms, as VDW measures the "effective size" of an atom by accounting for repulsion forces between it and another atom
|`core_hydrophobicity`          | The measure of core residues that are hydrophobic in a protein structure, where core residues are defined as residues with <25% relative accessible surface area (rASA) in a protein, and hydrophobic core residues defined as the amino acids ALA, VAL, ILE, LEU, MET, PHE, TYR, TRP and PRO
|`VDW_Volume`                   | An estimated measure of a protein structure's volume, calculated using the van der Waals radii of an atom
|`Surface_Dist_StdDev`          | From the average distance (measured in angstrom) of a protein structure's center of mass to its surface atoms, a standard deviation of that distance is calculated; the reasoning being that a standard deviation closer to zero indicates a more spherical, globe-like shape, and a higher-number standard deviation indicates an elongated, or irregular, structure shape
|`core_residues`                | The number of residues within a protein structure that have relative solvent accessibility of <25%, calculated using the computer program NACCESS
|`surface_residues`             | The number of residues of a specified protein structure that are calculated to be solvent-exposed, also through the computer program NACCESS
|`surface_area`                 | The surface area, in angstrom squared, of a protein structure
|`Function_Class`               | The specified proteins' function, such as an enzyme, transport protein, etc.

