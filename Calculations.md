<span class="text-justify">

In preparation for DFTBephy calculations, it is essential to first carry out tight geometry optimization of the system, followed by phonon calculations using [phonopy]. 
For comprehensive guidance and instructions regarding DFTB+ calculations, one can refer to the [DFTB+ recipes][DFTB+recipes] page. 
A detailed information about phonon calculations can be found either on [phonopy][phonopyDFTB+] page or on [DFTB+ recipes][DFTB+recipes-phonopy].

</span>
We consider graphene as an example material in order to demonstrate our approach and provide the inputs for the calculations in [examples/Graphene][dftbephy-examples] directory. (It's recommended to copy one of the examples and adapt it to your needs.) Inputs for geometry optimization and phonon calculations can be found in */opt* and */phonons*, respectively.
The working directory is */el-ph*, in which electron-phonon coupling calculations will be performed. It should contain a dftb_in.hsd file, which reads the geometry from geo.gen (will be written by DFTBephy) and contains the option `WriteHS = Yes` (to be used by DFTBephy). The directory may also contain charges.bin from a previous SCC run.

We also provide scripts for calculations and post-processing. The [scripts/][dftbephy-scripts] directory contains some programs and templates for computing. The scripts **dftbephy-epc.py**, **dftbephy-mobility-mpi.py** and **dftbephy-relaxationtimes-mpi.py** can be used with the DFTBephy input (dftbephy_in.hsd) which allows the certain parameters to be easily modified. 
A detailed information about **dftbephy_in.hsd** can be found [here][dftbephy-inputMD].
The [/notebooks][dftbephy-notebooks] directory contains Jupyter Notebooks for the visualization band structures, electron-phonon coupling contour plots and inverse life-times, and also for obtaining the mobilities. 

</span>

# **Graphene**


[perfectGR]

<p align="center">
<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/6f12932f-9197-40f9-a717-d92f361a5a63" height="150" >
<p>

## **Electronic and Phononic Phononic** 



<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/9edf5878-3784-4e5a-a1ec-e16238ba0601" height="350" >



<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/3afddfbc-e1ef-4c9f-87f1-fd97af408e36" height="350" >

## **Electron-Phonon Couplings** 

<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/dfbcdeaf-3ee2-401d-ab21-e8bf09c79490" height="350" >


<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/073426b8-509d-4978-86d6-58fd3e65a018" height="350" >

## **Relaxation Times** 
Relaxation times can be calculated within constant relaxation time approximation (CRTA) or self-energy relaxation time approximation (SERTA). 

<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/dbf2bbb6-81e7-45ec-b312-a6409e6249f5" height="400">





## **Transport Properties** 

### **Conductivities** 
<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/7629fac0-fd33-425c-8f26-311982209ab3" height="350">

### **Charge Carrier Mobilities** 
<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/db4b6272-e30b-4ecf-ab39-5c863dcf8019" height="350">


[//]: # (These are reference links used in the body of this note and get stripped out when the markdown processor does its job.- http://stackoverflow.com/questions/4823468/store-comments-in-markdown-syntax)

   [phonopyDFTB+]: <http://phonopy.github.io/phonopy/dftb%2B.html#dftbp-interface> 
   [DFTB+recipes]: <https://dftbplus-recipes.readthedocs.io/en/latest/index.html>
   [DFTB+recipes-phonopy]: <https://dftbplus-recipes.readthedocs.io/en/latest/properties/phonopy.html>
   [phonopy]: <https://phonopy.github.io/phonopy>
   
   
   [dftbephy-examples]: <https://github.com/CoMeT4MatSci/dftbephy/tree/master/examples/Graphene>
   [dftbephy-inputMD]: <https://github.com/CoMeT4MatSci/dftbephy/blob/master/Input_for_DFTBephy.md>
   [dftbephy-scripts]: <https://github.com/CoMeT4MatSci/dftbephy/tree/master/scripts>
   [dftbephy-notebooks]: <https://github.com/CoMeT4MatSci/dftbephy/tree/master/notebooks>
   
   [perfectGR]: <https://dftbplus-recipes.readthedocs.io/en/latest/defect/carbon2d-elec.html#perfect-graphene>
   
   [HSDgithub]: <https://github.com/dftbplus/hsd-python>
   [HSDReadthedocs]: <https://hsd-python.readthedocs.io/en/latest/>
   [mobility-mpi]:<https://github.com/CoMeT4MatSci/dftbephy/blob/master/scripts/dftbephy-mobility-mpi.py>
   [scripts]: <https://github.com/CoMeT4MatSci/dftbephy/tree/master/scripts>