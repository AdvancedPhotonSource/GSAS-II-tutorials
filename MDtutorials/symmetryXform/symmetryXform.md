---
title: "Tutorial: Examine Symmetry for a Structure"
---

<!--- Don't change the HTML version of this file; edit the .md version -->

# Tutorial: Examine Symmetry for a Structure

* Exercise files are found [here](data/index.html)

## Intro

When determining the structure of a material, crystallographers tend to assume that if a 
good fit is made to the diffraction data, then the correct structure has been located. This is not always correct. 
In fact, even the concept of a "correct structure" probably not the best way to think about this topic. A better question would be, "what is the most accurate structure that is consistent with a set of data" since with better data, one may be able to see details previously invisible. A key question here is to establish the symmetry for the structure that provides the optimal fit to the data. Crystallographers have traditionally been very concerned about missing symmetry. When a structure is refined in too low a space group, the missing symmetry will invariably degrade the quality of the refinement. Caltech crystallographer Richard (Dick) Marsh, who died in 1994, published reports on crystal structures where symmetry had been missed, so the process of finding that someone's results were published in too low a space group is often referred to as "Marshing." Dick was both very much respected and liked by crystallographers, but perhaps not so much by some inorganic and organic chemists, who were not always careful with their crystallographic analysis.

However, if the space group that is used includes symmetry that is not actually present in the sample, then the structure also will be inaccurate because the incorrectly applied symmetry elements will end up obscuring structural details, as inequivalent atoms are required to have the same locations or atoms are forced onto special positions. Perhaps vacancy ordering will be overlooked. When a lower symmetry space group is found to be preferred, this is sometimes referred to as "Anti-Marshing".

While data quality, particularly for power diffraction, limits the ability to determine structures, my personal feeling is that using too high symmetry is actually a bigger problem than missing some symmetry. Falsely reporting that a material is centrosymmetric when it is actually acentric will cause some interesting science (such as piezoelectricty) to be lost. 

### Terminology

When adding symmetry to a space group, the resulting space group is classified as a supergroup of the original space group and when removing symmetry, the generated space group is called a subgroup. The subgroups and supergroups of space groups are listed in the International Tables Volume A and with considerably more detail in IT Volume A1. The [Bilbao Crystallographic Server](https://cryst.ehu.es/cryst/) (BCS) has all the information in Volume A1, but with useful tools as well. 

While every space group has a set of defined supergroups and subgroups, very often it is possible to eliminate some of the supergroups from consideration. Each supergroup requires addition of symmetry and it is often possible to see that such an addition is incompatible for a model structure, based on the positions of atoms or the lattice constants. For example, if a supergroup requires transformation from an orthorhombic cell to a tetragonal cell, but _a_ and _b_ (or _c_) are very different in length, that supergroup will not need to be considered. However, every structural model can be transformed into every related subgroup, as it only requires removal of symmetry. 

Reduced symmetry (subgroups) should always produce at least a slightly improved fit in comparison to the parent, as the lowered symmetry introduces more parameters that can be refined. (Software limitations due to highly correlated parameters will sometimes prevent the refinement from locating this slightly improved model.) If the fit is not significantly better with reduced symmetry, the higher symmetry setting should be considered as the best choice for the data being used. Likewise, when considering a supergroup, if the fit is nearly as good as the lower symmetry structure, the higher symmetry setting is preferred for those data. This choice may not be the final word for the material. Better data may allow confirmation that the lower symmetry setting is indeed a better choice.

### GSAS-II implementation

To help with determination of the optimal symmetry for a structure, GSAS-II provides a number of tools that utilize externally created software. This tutorial shows examples of their use. These tools are used to transform a structure and create a new GSAS-II project (.gpx) file. This allows comparison of a refinement with different space groups. Alternately, a table of subgroups can also be generated to use in indexing a unit cell visually.

Note that with low symmetry cells (monoclinic and triclinic) the first step is to search for potential higher symmetry cells. At present this must be done on the BCS website, not through the GSAS-II GUI. For low symmetry structures, the [ISOCIF](https://iso.byu.edu/isocif.php) website with GSAS-II interface [described below](#ISOCIF) is probably a better choice.

In the exercises used in this tutorial, you are submitting information to web sites, that information will be retained on those web sites for subsequent steps. If you wait too long between these steps, it is possible that the information will be deleted, so you may need to start again. 

## Generating Supergroups with PSEUDO from the Bilbao web server

In this example, we will use coordinates for a structure for perovskite $\rm{BaTiO}_3$ in a relatively low symmetry and non-centrosymetric setting, $P\,4\,m\,m$. While this may be the best symmetry choice, a refinement in this lower symmetry setting should be compared with fits in higher symmetry space groups. 

By submitting the structure to the "pseudosymmetry search" (PSEUDO) in the Bilbao Crystallography Server (BCS) we can find supergroups that have compatible unit cell parameters or where the atom positions are incompatible. When potential supergroup settings are located, copies are made of the current GSAS-II project file, but with the structure replaced with a higher symmetry setting. 

To access this web server one must have internet access and have established credentials to use the BCS server. 
See the ["Setup Access to the Bilbao Crystallographic Server" tutorial](../RegisterBilbao/RegisterBilbao.html) for more details.

Note that when this BCS capability is used from GSAS-II, (in addition to the GSAS-II citation) please cite: 
<p style="margin-left: 50px; margin-right: 50px;">C. Capillas, E.S. Tasci, G. de la Flor, D. Orobengoa, J.M. Perez-Mato and M.I. Aroyo. "A new computer tool at the Bilbao Crystallographic Server to detect and characterize pseudosymmetry". Z. Krist. (2011), 226(2), 186-196. DOI:10.1524/zkri.2011.1321.</p>

### Load structure 
Most commonly, you will look for supergroups after performing a structural fit, so 
you will already have a GSAS-II project (`.gpx`) file with the phase present, but in this case, we will create one for use in this tutorial. 
The first step in this is to import coordinates for $\rm{BaTiO}_3$ in $P\,4\,m\,m$ from the supplied `BaTiO3_P4mm.cif` CIF file. (Use Import->Phase->from CIF File and select the `BaTiO3_P4mm.cif`.)

### Find supergroups of initial structure

<BR clear=all>
    <A href="./imgs/BaTiO3_fromP4mm.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/BaTiO3_fromP4mm.jpg" align="right" alt="1st search step results" width="300px">
    </A>
Once the phase is loaded, the General tab is displayed. Select the Compute->"Bilbao Supergroup search" menu command. Since this is a new project, you will be asked to supply a file name to use to save the project. I used `BaTiO3.gpx`. Then there will be a delay of at least a few seconds as the structural information is transmitted to the server in Bilbao, Spain, a computation is performed and the result is received. Generally, this is completed in 10-30 seconds. 
The window to the right is then shown.

The Bilbao PSEUDO program has been used to generate 10 possible supergroups of space group $P\, 4 m m$and then the phase coordinates and cell parameters are tested for compatibility with the each of these supergroups. Only 1 of the 10 is compatible, 
$P\, 4/m\ m\ m$, so this is the only choice that is selected by default. 

Note that a web page is generated by the  Bilbao PSEUDO program with 
more details on the search process and result. This web page can be viewed by pressing the "Show" (Web page with supergroup search results) button, which will open the output from the server in a web browser. 
<BR clear=all>

### Generate coordinates for the $P\,4/m\,m\,m$ supergroup
In the next step, we will accept the defaults in the window generated in the previous step, and thus only the $P\,4/m\, m\, m$ supergroup will be examined.

Press the "Continue" button at the bottom of the window above, which will cause the unit cell and coordinates to be generated for each of the selected supergroup(s) (here just $P\,4/m\, m\, m$), again using the BCS server. This is usually much quicker than the previous step.
<BR clear=all>
    <A href="./imgs/BaTiO3_P4mmm.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/BaTiO3_P4mmm.jpg" align="right" alt="1st search coordinate generation" width="300px">
    </A>

The window to the right is then shown. Note the top section of this window repeats information from the previous window (the top "Show" buttons displays the same web page accessible on the previous window). The subsequent indented section(s) show results for each of the previously selected supergroups, where a structure is generated for each of the supergroup(s). A new GSAS-II project file is created with the unit cell and coordinates in that space group; the name for those file(s) match name of the current project, but with "\_super\_<spacegroup\>" added to the name (here `BiTiO3_super_P4$mmm.gpx`) . Should a file with this name already exist, a unique name will be generated by also adding "_1" or "_2", etc.   and is placed in a separate .gpx file. File names are also shown in the console, as well as on this web page, as well as in a summary of all the files generated in the series of searches, which will be shown at the search completion. 

The second "Show" (web page with transform info) button will show the conversion results with the initial and transformed coordinates as well as the transformation matrix. If this is examined, it shows that the initial coordinates for the four atoms in the asymmetric unit of $\rm{BaTiO}_3$ in $P\,4\,m\,m$ has three optimizable z-coordinates (one of the four must be fixed since the $P\,4 m m$ space group is polar) but the coordinates in the $P\,4/m\,m\,m$ supergroup are for a considerably less complex structure. There remain four atoms in the asymmetric unit, but now all the z positions are fixed z coordinates of 0 or 1/2.

Note that the supergroup(s) located in this initial step are may not be the only ones that should be considered. The resulting supergroup(s) found here should also be used within a search to see if there are any supergroups of that structure that should be considered. The last line of the above window has a check mark button, labeled "Search again," where the default is to perform such a search. 

### Find supergroups of $P\,4/m\,m\,m$ structure ($P\,m\,\bar{3}\,m$) 

Pressing the "Continue" button at the bottom of the previous web page starts a search for even higher level supergroups, starting from the previously located supergroup structure(s). Here that means the $P\,4/m\,m\,m$ structure we have just obtained is used (since the  "Search again" check mark button there is selected). This is the same process as what we previously used, except for the different starting structure. 

<BR clear=all>
    <A href="./imgs/BaTiO3_fromP4mmm.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/BaTiO3_fromP4mmm.jpg" align="right" alt="2nd search step" width="300px">
    </A>
After pressing press the "Continue" button, the window to the right is then shown.  This is very similar to the window displayed before, but now from supergroup the $P\,4/m\,m\,m$ structure, a supergroup in space group $P\,m\,\bar{3}\,m$ is located.
<BR clear=all>

### Generate coordinates for the $P\,m\,\bar{3}\,m$ supergroup

<BR clear=all>
    <A href="./imgs/BaTiO3_Pm3m.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/BaTiO3_Pm3m.jpg" align="right" alt="2nd search coordinate generation" width="300px">
    </A>
Pressing the "Continue" button on the previous window causes the window to the right to be displayed.  A new GSAS-II project file is created with the unit cell and coordinates in space group  $P\,m\,\bar{3}\,m$; the name for that file is `BiTiO3_super_Pm-3m.gpx`) . Note that now the number of atoms in the asymmetric unit has dropped from 4 to 3.
<BR clear=all>

### See that there are no compatible supergroups of $P\,m\,\bar{3}\,m$ 
<BR clear=all>
    <A href="./imgs/BaTiO3_fromPm3m.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/BaTiO3_fromPm3m.jpg" align="right" alt="3rd search step" width="300px">
    </A>

The search can now be repeated with the previous results as the starting point.
Pressing "Continue" starts this and opens the window to the right. 
Note that the two possible supergroups of 
$P\,m\,\bar{3}\,m$ are considered, 
$F\,m\,\bar{3}\,m$ and $I\,m\,\bar{3}\,m$, but neither is compatible with the 
$\rm{BaTiO}_3$ structure and neither are checked. 
<BR clear=all>

### Complete search and display summary

When Continue is pressed on the window above, there are no more searches to be performed and a summary window below is opened, as is shown below. 

<BR clear=all>
    <A href="./imgs/BaTiO3_done" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/BaTiO3_done.jpg" style="display: block; margin: 0 auto;" alt="Search summary" width="500px">
    </A>
<BR clear=all>
 Pressing the Continue button on the summary window completes this supergroup search.
 Armed with the results from this search process we now have three potential structures to consider to determine the best model for the data, the original $P\,4\,m\,m$ structure, and the 
$P\,4/m\,m\,m$ and $P\,m\,\bar{3}\,m$ supergroup structures. If $P\,4/m\,m\,m$ appears to be a better choice than $P\,4\,m\,m$, then $P\,m\,\bar{3}\,m$ should be considered. 

## A More Complex Supergroup Search

This tutorial also supplies a second structure for $\rm{BaTiO}_3$, in space group $R\,3\,m$ but in a rhombohedral setting, in file `BaTiO3_R3mR.cif`.  This rhombohedral cell is not what is conventionally used,  as the more commonly used hexagonal setting is computationally preferred.
(I prefer to call this cell rhombohedric and reserve the term rhombohedral for the symmetry classification).
Note that GSAS-II uses the space group name "R 3 m r" where the final "r" indicates the rhombohedral setting as opposed to  "R 3 m" or  "R 3 m h" for the hexagonal choice.
The BCS PSEUDO program only accepts input in standard settings, so the first step in this search is 
to convert to the hexagonal setting. This is done automatically for you by GSAS-II, using the Bilbao "CIF to Standard Setting" web service.

Start using the `BaTiO3_R3mR.cif` CIF file. 
The same process is used as before, except that now in the first search, two supergroups are located, $R \,\bar{3}\,m$ and $P\,\bar{4}\,3\,m$. 
In this search,  .gpx files for both 
$R \,\bar{3}\,m$ and $P\,\bar{4}\,3\,m$ are created. Note that these are named against the 
ordering of supergroups, as "Case 7" and "Case 8".
Then each of those supergroups are used as the starting point for additional searches. Both of those searches locate the same supergroup, $P\,m\,\bar{3}\,m$ with the same cell. These each create  essentially equivalent project files, but note how the parenthood is made clear by naming one as as "Case 7-7" and the other "Case 8-3." 
THis results in several more steps than in the previous example, but all proceeds pretty much the same, but pressing "Continue" on each window until the summary from the searches is shown, as below. 

<BR clear=all>
    <A href="./imgs/BaTiO3R_summary.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/BaTiO3R_summary.jpg" style="display: block; margin: 0 auto;" alt="Rhombohedral search summary" width="500px">
    </A>
<BR clear=all>

Again, this enables us to test between four space groups: $R\,3\,m$, $R \,\bar{3}\,m$,  $P\,\bar{4}\,3\,m$ and $P\,m\,\bar{3}\,m$ and again provides GSAS-II project files for this.

## Generating Supergroups with ISOCIF on the BYU web server
<a id="ISOCIF"></a>

An alternative to the BCS symmetry search is to use the [ISOCIF utility](https://iso.byu.edu/isocif.php) that is part of the Brigham Young University's
[ISOTROPY Software Suite](https://iso.byu.edu). This is able to use all types of unit cells and is better at finding higher forms of symmetry than the BCS approach used in the previous example. However, ISOCIF it will provide only the highest symmetry supergroup it finds that is consistent with the input structure within the supplied tolerances. This is certainly a structure you want to know about, but a systematic examination of possible structures may need to consider intervening supergroups, _i. e._, subgroups of the supergroup that ISOCIF finds. 

For this example, we will use a somewhat famous crystallographic example, that was assigned the name NIXQAM by the CCDC when originally published in space group $P\,1$. As noted previously, Dick Marsh found that the original single-crystal data set could be better fit by a much simpler (and thus more accurate) structure in space group $C\,2$ ([DOI:  10.1107/S0108768199009441](https://doi.org/10.1107/S0108768199009441)). However, Ton Spek, using his software PLATON (based on MISSYM from Yvon LePage) was able to find a even higher symmetry space group for this structure, in $F\,d\,d\,2$ 
([DOI: 10.1107/S0108768100003785](https://doi.org/10.1107/S0108768100003785)). 


### Load initial NIXQAM structure

As before, you will likely look for supergroups after performing a structural fit, so you will already have a GSAS-II project (.gpx) file with the phase present, but in this case, we will create one for use in this tutorial. The first step in this is to import coordinates for "NIXQAM" on the original $P\,1$ space group from the supplied `nixqam_p1.cif` file. (Use Import->Phase->from CIF File.) 

### Perform Initial Search

<BR clear=all>
    <A href="./imgs/NIXQAM1.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/NIXQAM1.jpg" align="right" alt="Prepare ISOCIF search" width="250px">
    </A>
On the Phase's General tab, select the Compute->"ISOCIF Supergroup search" menu command. If this is a new project, you will need to save it before you continue. I used the GSAS-II project name `nixqam_p1.gpx`. Increase the tolerances for the lattice constants and coordinates to 0.1. (Due to the correlation from the lowered symmetry, the original structure is not very accurate.) The window will appear as to the right. Press "Ok" to send the coordinates to the BYU server. 

<BR clear=all>
    <A href="./imgs/NIXQAM2.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/NIXQAM2.jpg" align="right" alt="ISOCIF search result" width="300px">
    </A>
A search for higher symmetry is performed and the ISOCIF search program locates a _c_-centered monoclinic cell, as was found by Dick Marsh, but in a different space group, $C\,c$. 

Press the "Create GSAS-II project..." button to save the new cell/coordinates into a .gpx file. File `nixqam_p1_super_Cc.gpx` is created and a message is displayed in a new window. 

### Perform Second Search

<BR clear=all>
    <A href="./imgs/NIXQAM1.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/NIXQAM1.jpg" align="right" alt="Prepare 2nd ISOCIF search" width="250px">
    </A>
The press the "Repeat/Change tolerances" button to perform a search starting from the $C\,c$ structure. The window to the right is again shown; no changes are needed before pressing OK.

<BR clear=all>
<BR clear=all>
    <A href="./imgs/NIXQAM3.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/NIXQAM3.jpg" align="right" alt="2nd ISOCIF search result" width="300px">
    </A>
A search for higher symmetry is performed and the ISOCIF search program now locates a face-centered orthorhombic cell and a $F\,d\,d\,2$ structure, as was found by Ton Spek. 

Press the "Create GSAS-II project..." button to save the new cell/coordinates into a .gpx file. File `nixqam_p1_super_Fdd2.gpx` is created and a message is displayed in a new window. Note that the asymmetric unit for the structure has been reduced to 9 atoms from 42 in the original $P\,1$ setting and 21 atoms in the $C\,c$ setting. 

### Perform Third Search

<BR clear=all>
    <A href="./imgs/NIXQAM4.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/NIXQAM4.jpg" align="right" alt="3rd search fails" width="150px">
    </A>
We can see if an even higher symmetry structure can be located by again repeating the previous steps, but now the window to the right is displayed, as the is no higher symmetry possible. 

Press "No" to complete this part of the exercise. 

Note that two new GSAS-II project files have been created which would be fit to the
diffraction data to demonstrate that the new lattice/structure would be preferable. With single-crystal data, it will be necessary to reindex the diffraction data (best to reintegrate with the new cell), but for powder diffraction this will be done automatically. 

## Generating Subgroups with the Bilbao web server

As was noted in the introduction, we not only want to consider higher symmetry versions of our structure model (supergroups), but also lower symmetry versions of the structure (subgroups). This can be done with the BCS SUBGROUPS in two different places within the GSAS-II code. In this section of the tutorial, we will look at a mechanism for generating structures in reduced symmetry. In the next section we will see how to explore indexing powder patterns via subgroup transforms. 

By submitting the structure to the "SUBGROUPS search" in the Bilbao Crystallography Server (BCS) we can find subgroups of the structure we start from and then subgroups of the generated subgroups, and so on. Subgroups can also have expanded unit cells. This would be described by a indicating the direction and magnitude of the cell expansion (using something called a k-vector), but here we will only consider removal of symmetry from the original cell. 
Note that when this BCS capability is used from GSAS-II, (in addition to the GSAS-II citation) please cite: 
<p style="margin-left: 50px; margin-right: 50px;">
Symmetry-Based Computational Tools for Magnetic Crystallography, J.M. Perez-Mato, S.V. Gallego, E.S. Tasci, L. Elcoro, G. de la Flor, and M.I. Aroyo, Annu. Rev. Mater. Res. 2015. 45,217-48. doi: 10.1146/annurev-matsci-070214-021008.</p>
 
As before, for this example we will use coordinates for a structure for perovskite $\rm{BaTiO}_3$ in a relatively low symmetry and non-centrosymetric setting, $P\,4\,m\,m$, but now we will generate subgroups from this. Also as noted before, to access this web server one must have internet access and have established credentials to use the BCS server. 

### Load structure 
Most commonly, you will look for supergroups after performing a structural fit, so 
you will already have a GSAS-II project (`.gpx`) file with the phase present, but in this case, we will create one for use in this tutorial. 
The first step in this is to import coordinates for $\rm{BaTiO}_3$ in $P\,4\,m\,m$ from the supplied `BaTiO3_P4mm.cif` CIF file. (Use Import->Phase->from CIF File and select the `BaTiO3_P4mm.cif`.)

### Compute subgroups of initial structure


<BR clear=all>
    <A href="./imgs/subgroups1.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/subgroups1.jpg" align="right" alt="Prepare search" width="200px">
    </A>
Once the phase is loaded, the General tab is displayed. Select the Compute->"SUBGROUPS search" menu command. The window to the right is then shown with search options. These do not need to be changed. Press "Ok" to continue.

<BR clear=all>
    <A href="./imgs/subgroups2.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/subgroups2.jpg" align="right" alt="Prior to search" width="200px">
    </A>
Before the search is started, a window showing the appropriate citation is shows, as to the right. 

<BR clear=all>
<BR clear=all>
    <A href="./imgs/subgroups3.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/subgroups3.jpg" align="right" alt="After search is complete" width="200px">
    </A>
The search is started and a progress window is shown. When the search is completed, a window, as to the right, shows that 10 subgroups were located. 

### Create subgroup project files

The coordinates and space group in the current project, as well as, when needed the unit cell, can be converted to a selected subgroup using the Compute->"Select magnetic/subgroup phase" menu command. (Note that this menu entry was disabled until the previous search was performed.) However, in this example, we will create GSAS-II project files for multiple subgroups. 

<BR clear=all>
    <A href="./imgs/subgroups4.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/subgroups4.jpg" align="right" alt="Subgroup selection window" width="250px">
    </A>
Use the  Compute->"Make subgroup project file(s)" menu command. (Note that this menu entry was also disabled until the previous search was performed.) The window to the right will be displayed, where subgroups can be selected. Note that of the 10 generated subgroups, two were duplicates so only 8 are included. The codes listed after the space group indicate how the axes of the subgroup cell are related to the original cell. 

Select the subgroups you wish to record and press "OK". If you have not saved the project before now, you will be asked to provide a name for the .gpx file. The subgroup(s) will be saved in projects where the space group is appended to the project name. 

Note that when initially refining these subgroup structures, parameters can initially be completely correlated. For example, if a tetragonal cell is reduced to orthorhombic or monoclinic, then _a_ and _b_ will initially be identical and refinement of each has the same effect. Likewise refinement of atom coordinates can be correlated as well. It is best to either manually distort the structure slightly or to add parameters slowly to the fit.

## Indexing with Subgroups from the Bilbao web server

A fairly common problem in powder diffraction structural science is one where one has a structure that that matches much of the detail of a powder diffraction pattern, but is not a very good fit. This can be because the structure is missing some detail, such as interstitial atoms, but if there are unindexed reflections, then either there is a at least one additional phase present in the sample or the symmetry of the phase must be lowered to generate more reflections. Unless one has a good knowledge of the expected impurity phases, or there are a sufficient number of unindexed diffraction peaks that database search-match becomes possible, it will be easier to first test for lowered symmetry. That latter will be discussed here. 

For the purpose of demonstrating how this would work, we will use the neutron data from the ["Combined X-ray/neutron refinement – PbSO<sub>4</sub>"](../CWCombined/Combined%20refinement.htm) and a fictional structure for PbSO<sub>4</sub> that has too much symmetry. A quick glace at the tutorial will inform you that these data are well-fit by a structure with 1 Pb and S atom and 3 O atoms in a 8.48 x 5.40 x 6.96 Å unit cell in space group $P\,n\,m\,a$, but here we will use a higher symmetry structure, with the same unit cell but also body centering in space group $I\,m\,m\,a$.

For this tutorial, you will use the neutron data from that tutorial, file `PBSO4.CWN` (this is an old-style GSAS file) and instrument parameter file `inst_d1a.prm`. One could use the x-ray data from that tutorial as well for this purpose. 

### Import data and phase

Open GSAS-II (or use the File->"New Project" menu item to restart) and then use the Import->"Powder Data"->"from GSAS powder data" menu command to read the `PBSO4.CWN` file and when you are asked for an instrument parameter file, select  `inst_d1a.prm`. Then read in the high-symmetry structure using the Import->Phase->"from CIF file" and read file `Nonsense_Imma_PBSO4.cif`. The name you assign to the phase will not matter and it also does not matter if select the histogram to link to the phase.

### Use the "Unit Cells List" data tree item to view reflection positions

<BR clear=all>
    <A href="./imgs/index0.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/index0.jpg" align="right" alt="Initial Unit Cells List window" width="350px">
    </A>
The "PWDR PBSO4..." histogram has a data tree entry labeled "Unit Cells List". Select this and the window to the right is shown. The top part of the window is used for autoindexing, which we will not use in this tutorial. The middle part of the window is used to generate reflections for a specified unit cell and space group. The default is to start with $P\,1$ and a 1x1x1 Å unit cell. This generates reflections at only a single location, ~145${}^\circ$ $2\theta, in the range of these data. Note the dashed line in orange at this position showing the reflection position. The outer green and red dashed lines show the upper and lower data limits. 
<BR clear=all>
    <A href="./imgs/index1.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/index1.jpg" style="display: block; margin: 0 auto;"  alt="Initial plot of data" width="450px">
    </A>

### View the peaks indexed by the $I\,m\,m\,a$ phase

<BR clear=all>
    <A href="./imgs/index3.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/index3.jpg" align="right" alt="scale plot window" width="150px">
    </A>
It will be easier to view the indexed and unindexed peaks in the experimental pattern if viewed on an expanded scale. This can be done via the matplotlib zoom feature, but to demonstrate another way to adjust the scale, please select the main "PWDR PBSO4..." histogram data tree entry, then select Commands->"Set plot limits..." and the window to the right is opened. In that window, select use for x-min and x-max and set the values to 16 and 80 (degrees $2\theta$). The plot scale will change after you press either "OK" or "Apply". Press "OK" to close the window  and then return to the "Unit Cells List"  data tree item.

<BR clear=all>
    <A href="./imgs/index2.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/index2.jpg" align="right" alt="updated Unit Cells List window" width="300px">
    </A>
Select the "Cell Index/Refine"->"Load Phase" menu command (since there is only one phase, you are not asked to make a selection). Note that the cell/space group information from the phase is loaded into the window, as seen to right and the reflections for this are shown as below.
<BR clear=all>
    <A href="./imgs/index4.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/index4.jpg" style="display: block; margin: 0 auto;"  alt="Plot with Imma reflections" width="450px">
    </A>
It is clear from the above that some but far from all peaks are indexed.

### View the peaks indexed by the lattice with no extinctions
 
 If the space group is updated to one with no extinctions, we will see that the all the diffraction peaks are indexed, which make it unlikley that any of the unindexed peaks 
are due to an impurity. This is demonstrated by changing the Bravais lattice from "Immm" to "Pmmm". The  space group is changed to "P222", which has no extinctions and the plot appears as below, where all peaks are indexed. 
<BR clear=all>
    <A href="./imgs/index5.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/index5.jpg" style="display: block; margin: 0 auto;"  alt="Plot with Pmmm reflections" width="450px">
    </A>

We can determine that the body-center is not consistent with the diffraction peaks, by returning to the body centered cell and then select space group "I222" and see that the extinction pattern is very similar to the "Imma" pattern, which leaves many diffraction peaks unindexed. 

### Generate subgroups of the $I\,m\,\,m\,a$ structure

<BR clear=all>
    <A href="./imgs/index6.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/index6.jpg" align="right" alt="create subgroups input window" width="150px">
    </A>
As was just noted, the desired subgroups will expand beyond the body-centered cell, which means we need to supply a non-zero k-vector. 
Again, select the "Cell Index/Refine"->"Load Phase" menu command to reset the cell/space group information. Then use the "Cell Index/Refine"->"Run SUBGROUPS" menu command and change the k-vector to (1,0,0) as seen to the right [any permutation of that will work, as will (1,1,1)]. Then press OK. You will be asked to save the project. 

<BR clear=all>
    <A href="./imgs/index7.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/index7.jpg" align="right" alt="Unit Cells List window with subgroups" width="375px">
    </A>
After the search completes, the bottom section of the window will have a list of 51 subgroups generated from the staring cell and coordinates, with symmetry starting at $P\,m\,n\,b$ down to $P\,\bar{1}$ and finally $P\,1$. Note that all have the same unit cell as the $I\,m\,\,m\,a$ structure, but lack the body-center. 

Pressing the "Try" check button for any entry will generate the allowed reflections for the space group and cell. Of the first 10 entries, it can quickly be seen that "Pnma", 
"Pmma" and "Pn21a" all index the entire pattern to 80$^\circ$. Of these "Pnma" is the highest symmetry and would be the first to try. The plot with the reflections generated for space group $P\,n\,m\,a$ is shown below. 

<BR clear=all>
    <A href="./imgs/index8.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/index8.jpg" style="display: block; margin: 0 auto;"  alt="Plot with Pnma reflections" width="450px">
    </A>

### To determine possible compatible space groups
 
While this is not strictly relevant to subgroups and supergroups, this section of the GSAS-II GUI is also helpful when a unit cell has been identified for a material, but no structure is known, and one wants to identify space groups where extinctions are compatible with the observed intensities. 

<BR clear=all>
    <A href="./imgs/index9.jpg" target="_blank" rel="noopener
    noreferrer">
    <img src="./imgs/index9.jpg" align="right" alt="Unit Cells List window with entries from Try all?" width="325px">
    </A>
If a Bravais lattice is selected and the "Try all?" button is pressed, a list of all compatible space groups is generated (this includes permuting axes so there will be a very long list for the primitive orthorhombic cells). Pressing the "show" checkmark will again display the allowed reflections superimposed on the data. If peak positions have been placed in the "Index Peak List" table, the M20 and X20 indicies will measure how well the generated and observed peak lists agree. As would be expected,  space group $P\,n\,m\,a$ is the first entry that indexes all the peaks. 

## Conclusion

In conclusion, GSAS-II provides convenient ways to generate subgroups and supergroups from a given structure. It also provides a method to compare the generated 
reflections for a subgroup or an arbitrary space group with a powder diffraction pattern.
