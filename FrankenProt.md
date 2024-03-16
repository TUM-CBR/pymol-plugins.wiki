![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/6c667abc-2378-415d-879f-76ed9202899e)
# FrankenProt

FrankenProt is a small tool designed to modify protein backbones. The objective of the tool is to provide a simple utility that can combine structural properties from different structures in order to used them with other tools. Two potential use cases are:
* Add strcutural properties to a backbone from another structure and then use [ProteinMPNN](https://github.com/dauparas/ProteinMPNN) to generate a sequence that folds into the new shape.
* Combine structural information from different structures and use the resulting structure to search for structures using [AlphaFind](https://github.com/genostack/AlphaFind/tree/main)

## Usage

Below we describe how to use the tool by means of a hypothetical example.

### Input Structures

For this hypothetical example, we will start with the PDB structure _2wsd_. This structure has a disulfide bond which is formed by the cystines at positions 229 and 322. Our objective is to remove that disulfide bond. To do this, we search in the PDB database for a bacterial protein which has significant identity with _2wsd_. One possibility is the "Blue copper oxidase cueO" which has the crystal structure _3nsy_. We proceed to fetch these two structures with PyMOL using `fetch 2wsd` and `fetch 3nsy`.

### Program Setup

We now open the FrankenProt application form the main launcher and we are greeted with the following interface:

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/d5e32548-2157-42cf-8b59-6ffe34a5214a)

Click the "refresh" button so the "base structure" and "fragments structure" comboboxes become populated. The idea of the program is using a structure as our template (base structure) and replace parts of this structure with parts of another structure (fragments structure). Specifically, our template will be _2wsd_ which we will be replacing with fragments from _3nsy_. Proceed by selecting _2wsd/A/A_ and _3nsy/A/A_ from the comboboxes:

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/74b5e5af-6828-4733-8a64-dc6bf1669e2b)

Proceed by clicking the "select button" and the interface will update to the following:

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/2f070ec3-f1c6-4776-bc6d-bcd13b9574c0)

### Selecting the Fragments

The program now shows the alignment of the sequences of the two structures as well as the distance that exists between the matching residues in the alignment. This will help select the best positions to make the substitution. The first step is to locate the cystines in the aligment, which can be found at positions 238 and 334 of the alignment.

We then proceed by selecting a fragment which contains the first position. One possible range is 201-243 as the RMDS at these positions is 0.41 and 0.29 respectively. To do so, click any cell at position 201, hold the *shift* key and use the *right arrow* to navigate to position 243. As you do that, you can see in the PyMOL interface how the new structure looks like:

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/c670b588-11a2-4e7f-8df5-17cc430d8b0e)

Now we need to remove the 2nd cystine at position 334. One possibility is using the fragment from positoins 315-335, as the rmsd on those positions is 0.67 and 0.55 respectively. To do this, we must use the "multi-selection" capabilities of the tool. This proceeds as follows:

1. Hold the *ctrl* key and click a cell at position 315.
2. Without releasing *ctrl* now press and hold the *shift* key and click position 335.

The two fragments should now be selected and the structure in the PyMOL interface should show the current state:

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/95130ef8-1e67-4eb3-a7c6-d084a4e067c7)

Finalize the process by giving a name to your new structure, such as "2wsd_1", by typing it in the text box in the bottom right corner. Then hit the save button and a new structure will be added to PyMOL with the modifications you specified:

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/80402131-663e-48f7-809d-0e2cf7456b5d)




