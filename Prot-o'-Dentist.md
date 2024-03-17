![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/150e31b8-9452-4c37-9a0b-117aa555ed5a)

# Prot o' Dentist

Prot o' Dentist is a tool that identifies the cavities that exists in a protein. It will show a list of cavities sorted by volume and allow the user to interact with the atoms that surround the cavities. As all cavities become regular PyMol objects, the user can also use PyMol's selection and iterate api to interact in an advanced fashion.

## Selecting the Structure

For this example the _3nsy_ input structure will be used. You can load the structure into PyMol by running `fetch 3nsy`. After this is done, proceed to open the "Prot o' Dentist" application. You should be greeted with the following screen:

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/4608c83b-9080-484f-93c0-552bc997f051)

The application allows selecting one chain of the structure to perform the analysis. In this case we will select the chain "A" as follows:

1. Click the "Refresh" button to populate the combobox with the available structures and chains.
2. From the combobox select "3nsy/A/A"

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/1a230644-dca2-4f21-ae6d-a7807270f22b)

The application also provides boxes to select the "minimum" and "maximum" volume of the cavities that will be displayed. The current defaults work for this example.

Finish the process by pressing the "Find" button. The application will then search for the cavities and might freeze for some time while PyMol renders all the cavities for the first time.

## Interaction with Cavities

After the process is done, the interface will update as follows:

![image](https://github.com/TUM-CBR/pymol-plugins/assets/926903/bf4431ce-8794-488f-be64-78ac8bf62cf0)

The controls highlighted in the image are described below:

1. **The Cavity List**: This table shows all the cavities sorted by volume. In addition to displaying information, each row can be clicked which will result in the residues near that cavity being selected in the PyMol user interface. The check box of the display column can be toggled to show/hide a particular cavity.
2. **Display All/Display None** buttons: Convenience buttons that will cause all of the cavities to be shown or hidden in the user interface.
3. **Selection Distance**: This controls the distance threshold for the residues that will be selected when selecting a cavity from the table.
4. **"Show As" Combobox**: Allows selecting how cavities are rendered. Spheres provide the most accurate representation. Mesh allows one to easily look through the cavities.
5. **Structure Opacity Slider**: A slider that allows the user to easily change the opacity of the structure for which the cavities are being identified.
