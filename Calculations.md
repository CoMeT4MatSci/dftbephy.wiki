In preparation for DFTBephy calculations, it is essential first to carry out tight geometry optimization of the system, followed by phonon calculations using [phonopy][phonopy]. 

We consider graphene as an example material to demonstrate our approach and provide the inputs for the calculations in [examples/Graphene][dftbephy-examples] directory. It's recommended that you copy and adapt one of the examples to suit your requirements. 
Inputs for geometry optimization and phonon calculations can be found in */opt* and */phonons*, respectively.
The working directory is */el-ph*, in which electron-phonon coupling calculations will be performed. It should contain a dftb_in.hsd and  geo.gen (relaxed unit cell).  dftb_in.hsd contains the option `WriteHS = Yes` (to be used by DFTBephy). Hamiltonian and overlap matrices can also be built with previously converged charge distribution. In this case, the directory should also contain charges.bin, and the option `ReadInitialCharges = Yes` should be added in dftb_in.hsd file.

We provide scripts for the calculations in [scripts][dftbephy-scripts] directory. The scripts **dftbephy-epc.py**, **dftbephy-mobility-mpi.py**, and **dftbephy-relaxationtimes-mpi.py** can be used with the DFTBephy input (dftbephy_in.hsd) which allows the certain parameters to be easily modified. In these scripts, the path to the base directory of the DFTBephy package should be adjusted.  
A piece of detailed information about **dftbephy_in.hsd** can be found [here][dftbephy-inputMD].

We also provide Jupyter Notebooks in [notebooks][dftbephy-notebooks] directory. These notebooks can be used for post-processing, like plotting band structures, electron-phonon coupling contour plots, inverse lifetimes, and calculating charge carrier mobilities. 


## **Graphene**

The structure must be relaxed before starting DFTBephy calculations. For comprehensive guidance and instructions regarding DFTB+ calculations for graphene, one can refer to the [DFTB+ recipes][perfectGR] page.

### **Band Calculation**

The first step is to generate a super-cell. The second step is to run a reference calculation to build Hamiltonian and overlap matrices for the super-cell. Then, the unperturbed system's electronic and phononic band structures are calculated. We provide [graphene-bands.py][graphene-bands] for these calculations. The path to the base directory of the DFTBephy package should be adjusted in the 2nd line:

```
import sys, os
sys.path.insert(0, '../') # adjust path to the base directory of the package
```
The path to the base directory, containing phonon and working (/el-ph) directories, should also be updated:

```
###############################################################################
# 0 Set base directory in put parameters
basedir = '../examples/Graphene'

###############################################################################
# 1 Load phonopy
os.chdir(basedir + '/phonons/')
ph = phonopy.load('phonopy_disp.yaml')

###############################################################################
```
The k-path can be given in line 58. This path will be used for phononic band calculations later. 

```
# path for electron k-points
path=[[[0, 0, 0], [0, 1/2, 0]], [[0, 1/2, 0], [1/3, 2/3, 0]], [[1/3, 2/3, 0], [0, 0, 0]]]
path_labels = [['G', 'M'], ['M', 'K'], ['K', 'G']]
```

The number of bands is calculated by scaling the number of orbitals in the system according to the super-cell size (line 65). Here, we used a 7x7 super-cell in graphene example.

```
nbands = int(dftb.H0.shape[0]/(7*7))
```

After updating the script, it can be run with the following command.

```
python graphene-bands.py
```

The calculated electronic and phononic band structures are saved in path_el_bandstructure.json and path_ph_bandstructure.json, respectively. 
The bans structure can be plotted by using [Graphene-Bands.ipynb][NB:graphene-bands].
 
<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/66abe624-513c-43d7-bd8a-2e172079ef34" alt="geo" height="300">
<caption>
<p> Figure 1: The electronic band structure calculated with matsci-0-3 parameter set. $E_F$ represents the Fermi energy.
<caption>

<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/29be67b3-335b-4624-9c24-2b27d0349fa6" alt="geo" height="300">
<caption>
<p>Figure 2: The phonon dispersion along Γ-M-K-Γ.
<caption>

Detailed information about phonon calculations can be found on [phonopy][phonopyDFTB+] page and on [DFTB+ recipes][DFTB+recipes-phonopy].

### **EPC Calculation**

DFTBephy uses DFTB+ to obtain the Hamiltonian and the overlap matrices in real space and DFTBephy then takes the Fourier transform of them.
In the next step, each atom in the central cell is displaced and the real-space gradients of the Hamiltonian and the overlap matrices are found from a finite-difference scheme. Then, the gradients are also Fourier transformed. Now, together with the output of phonopy, i.e. phonon frequencies and polarizations, the EPC constants $g^\lambda_{nm}(\vec{k},\vec{q})$ can be computed. The detailed information about the formulation can be found in the [paper][DFTBephy-paper].

All parameters for EPC calculations can be specified under `EPCs = {}` block in dftbephy_in.hsd. According to the position of the band edge, k-vector shift `kvec0` should be defined. We chose a k-vector corresponding to 0.1 eV above the Fermi energy for graphene.

```
DFTBephy = {
    base_dir = ../examples/Graphene/
    phonopy_dir = phonons/
    working_dir = el-ph/
    
    name = graphene
    
    angularmomenta = {
        C = {s p}
    }

    EPCs = {
        qpoints = Mesh {
            npoints = 200 200 1
            refinement = 10
        }
        kvec0 = 0.32283333 0.64566667 0.0
#        bands = 3 4
#        velocities = yes
    }  
}
```

Additionally, one can select the bands to be included in the calculation by the `bands` tag. Moreover, the velocities $\vec{v}_n(\vec{k})$ can be calculated by setting `velocities=yes` in `EPCs = {}` block. 

For EPC calculations, we need [dftbephy-epc.py][dftbephy-epc] script, which can be executed as follows.
```
python dftbephy-epc.py > out-epc &disown
```
Once the calculation is done, the EPC elements will be saved in el-ph-Nq200-K-bandsel.hdf5 file in `working_dir`. [Graphene-EPC.ipynb][NB:graphene-EPC] can be used for plotting EPC contour plots.

<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/d99111db-befb-41b9-90e5-d85134dd9a6b" alt="geo" height="300">
<caption>
<p>Figure 3: Contour plots of electron–phonon couplings. k-vector corresponding to 0.1 eV above the Fermi energy is chosen for electrons.
<caption>

### Relaxation-Time Calculations

DFTBephy uses the self-energy relaxation-time approximation (SERTA) for calculating the scattering rates. 
One can add the following block to dftbephy_in.hsd for calculating relaxation times.  

```
   RelaxationTimes = SERTA {
        qpoints = Mesh {
            npoints = 200 200 1                   # size of q-point mesh (nq x nq x 1)
            refinement = 10                       # factor by which the q-points are scaled
        }
        kpoints = Mesh {
            npoints = 16 16 1
            refinement = 20                       # k-point scaling value is always larger than q-point scaling value
            shift = 0.32283333 0.64566667 0.0
        }
      Efermi [eV] = -4.6585
      mu [eV] = { 0.1 }                           # chemical potential relative to Efermi                   
      sigma [eV] = 0.003  
      temperature [eV] = 0.0259
   }

```

For relaxation-time calculations, we need [dftbephy-relaxationtimes-mpi.py][dftbephy-rt] script, which can be executed as follows.
```
python dftbephy-relaxationtimes-mpi.py > out-rt &disown
```

The inverse lifetimes will be saved in relaxation-times-fine-mpi-bandsel.hdf5 file in `working_dir`. One can use 
[Graphene-RelaxationTimes.ipynb][NB:graphene-RT] for relaxation-time plots. 

<img src="https://github.com/CoMeT4MatSci/dftbephy/assets/83028058/fc2edd7f-25e2-48c2-95a8-c18737aaf064" alt="geo" height="300">
<caption>
<p>Figure 4: Inverse lifetimes at 300 K as a function of energy relative to the conduction-band minimum E_C. The chemical potential is 0.1 eV above the Fermi energy. 
<caption>

***


[//]: # (These are reference links used in the body of this note and get stripped out when the markdown processor does its job.- http://stackoverflow.com/questions/4823468/store-comments-in-markdown-syntax)
   [DFTBephy-paper]: <https://link.springer.com/epdf/10.1007/s10825-023-02033-9?sharing_token=MAhE5FxwxFOSaW3YUuksg_e4RwlQNchNByi7wbcMAY7CM4xFjU2RiWJDIUZVC9VX-_wdij7nBrTSDdjDjZIW01zrpLhjM9qyN4uEQITVPPW18rdQuoFpHhKtqh1pkQNwlNIa5ASCtT1zcAzwBOijFMsO-_jzFa3HTHFOrUFEUtk%3D>
   [phonopyDFTB+]: <http://phonopy.github.io/phonopy/dftb%2B.html#dftbp-interface> 
   [DFTB+recipes]: <https://dftbplus-recipes.readthedocs.io/en/latest/index.html>
   [DFTB+recipes-phonopy]: <https://dftbplus-recipes.readthedocs.io/en/latest/properties/phonopy.html>
   [phonopy]: <https://phonopy.github.io/phonopy>
   
   
   [dftbephy-examples]: <https://github.com/CoMeT4MatSci/dftbephy/tree/master/examples/Graphene>
   [dftbephy-inputMD]: <https://github.com/CoMeT4MatSci/dftbephy/blob/master/Input_for_DFTBephy.md>
   [dftbephy-scripts]: <https://github.com/CoMeT4MatSci/dftbephy/tree/master/scripts>
   [dftbephy-notebooks]: <https://github.com/CoMeT4MatSci/dftbephy/tree/master/notebooks>

   [graphene-bands]: <https://github.com/CoMeT4MatSci/dftbephy/blob/master/scripts/graphene-bands.py>   
   [NB:graphene-bands]: <https://github.com/CoMeT4MatSci/dftbephy/blob/master/notebooks/Graphene-Bands.ipynb>
   [dftbephy-epc]: <https://github.com/CoMeT4MatSci/dftbephy/blob/master/scripts/dftbephy-epc.py>
   [NB:graphene-EPC]: <https://github.com/CoMeT4MatSci/dftbephy/blob/master/notebooks/Graphene-EPC.ipynb>
   [dftbephy-rt]: <https://github.com/CoMeT4MatSci/dftbephy/blob/master/scripts/dftbephy-relaxationtimes-mpi.py> 
   [NB:graphene-RT]:<https://github.com/CoMeT4MatSci/dftbephy/blob/master/notebooks/Graphene-RelaxationTimes.ipynb>
   [perfectGR]: <https://dftbplus-recipes.readthedocs.io/en/latest/defect/carbon2d-elec.html#perfect-graphene>
   
   [HSDgithub]: <https://github.com/dftbplus/hsd-python>
   [HSDReadthedocs]: <https://hsd-python.readthedocs.io/en/latest/>
   [mobility-mpi]:<https://github.com/CoMeT4MatSci/dftbephy/blob/master/scripts/dftbephy-mobility-mpi.py>
   [scripts]: <https://github.com/CoMeT4MatSci/dftbephy/tree/master/scripts>