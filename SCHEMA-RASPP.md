This page explains by means of example how to use the SCHEMA-RASPP feature. SCHEMA is an algorithm to select shuffling points to construct an enzyme library. For more information, consult the book [Protein Engineering by Structure-Guided SCHEMA Recombination]( https://doi.org/10.1002/9783527634026.ch20).

The main user interface contains the "Selector" tab and the "Runner" tab they look like:

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/33487983-ad34-450a-862b-7fad12291b2d)

The "Selector" tab allows viewing results and the "Runner" tab allows to configure and run the SCHEMA algorithm. This is done as follows:

1. Load into PyMol the structure that will be used by SCHEMA. One of the parents will be aligned to the sequence of this structure and the position of atoms in this structure will be used to determine where the interactions reside. As an example, you can use: `fetch 5olq`
2. Go to the "Runner" tab and click the "Refresh" button ![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/52ad1bb0-052c-4e70-8ca8-249112cd2432) this should refresh the combo-box and the option "5olq/A" should be on the list. We will use that option in this example. 

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/36b86c4c-d8d9-4085-a21e-15c61fbdc4ce)

3. Now the parents for the library must be selected. This are entered into the "Select Parents" text field using the "fasta" format. It is required that one of the sequences is called "Main" as that is the parent that will be aligned with the structure. You can try the following sequences:

```
>Main
MGKTYYMDPEGSDSNPGTSDKPFATLVKVQEVVVAGDVVYINPGTYVVPANQVPMTTTNSGLYHCVFHMN
KSGEAGKPISYLANPNKQGRPIFDLSQVKPKDQRITVFYVTGSNLYLKGFDVIGTQVTITGHTQSECFRI
VKGANNNKFEDLRTHDGMAIGFYLLGGSNNHILNCDAYNNYDSVSEGGKGGNVDGFGGHINSSSVGEGKG
TGNVFEGCRAWYNSDDGFDLINCFEAVKIINCWSFLNGYKPGTKEVAGDGTGFKAGGYGMAADKLPAIPS
VIPQHEVRNSLAYYNRLRGFYANHHLGGIIFESNTAVNSGENYNMTNRESPLALPPTDVNGYDHMVKNNL
SLVTRSGSKHIVMVNRAKSEVSNNSFDGSEEVIETDFISLEEAELMRDRKPNGDLPDVNFGKLTTDAELR
FWGMGCFATGEPTDLDFGWLKKPTIVVVGSKASVVGPEAASFTKMYVIVDGEETTEFDKNSIDLSDFSGV
LEVKAVIEDANGNITKSIALKFKRLEHHHHHH

>AAO79288.1 pectate lyase L precursor [Bacteroides thetaiotaomicron VPI-5482]
MKKHIGISLFFMGCFLSLSATNYFVATNGDDSNAGTLDKPFATLQKAQSKVVPGDTVYIRGGEYRIREEQ
MMGGDHLRAYVFEMNKSGTQAKRICYTGYQDERPIFNLAEVKPEGKRVSVFYVSGSYLHFRNFEIIKTQV
TIREHTQSECIYNQGGNHNIYENLAMHDGMAIGFYLVRGSNNLVLNCDAYNNYDPVSENGTGGNVDGFGG
HPASASYTGNVFKGCRAWYNSDDGFDLIKAQAAYTIEDCWAFYNGYKPGGFVGAGDGTGFKAGGYGMRSK
VKMPNEIPHHVVKNCLAYKNKNKGFYANHHLGGISWFNNTGYQNPSNFCMLNRKSPGEIVDVDGYDHIIR
NNLSYKPRAAGKHIVDVNREECTIINNSFLPVDMTVGEDDFVSLDPAQLTLPRKADGSLPDIDFLKLKRN
SKLYDAGTGFQFSAQNL
```
 
4. Finally select the number of corssovers and type it into the textbox. We will use 4 for this example. The whole configuration should look as the screenshot below:

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/5d30f573-863e-4ab6-8580-e1485d6af6d7)

5. Hit the "Run SCHEMA" button and SCHEMA will run in the background. The button will be disabled until the task has completed.

6. After the run has completed, you can view the results in the "Selector" tab. Simply select a run from the left and you can see the list of proposed shuffling points as well as the Energy (first column) and Distance (second column). Refer to the SCHEMA literature for more information on the meaning of those items.

7. Clicking on any of the rows will color the structure in PyMol in such a way that each color corresponds to one of the fragments that will be shuffled.

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/9074f5b5-e44e-42ff-89ea-4f149cc1faaa)


