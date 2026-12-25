# Lab 01: Intro to Jmol and Molecular Modeling

[Image: 2002-molecular_machiner_lowres.png]*A visual tour of biologically-important proteins in the Protein Data Bank (PDB).* 
*Jmol is a molecular modeling program used to visualize PDB structures.* 


## ****Objective:**** 

To study the active site of an identified protease using Jmol and protein structures from the Protein Data Bank


## **Pre-lab Exercise**

1. Access [JMol](https://faculty.fairfield.edu/mkubasik/jmolpages/Biochem_I_Jmol.htm)
2. Complete the [Background Reading Assignment](https://fairfield.quip.com/gVuQAwajQF4u#temp:C:DRa99747f1d0c4a453c96f74ffab)
3. Watch the first ~4 mins of [What is a Protein?](https://youtu.be/wvTv8TqWC48?si=B7u3XXIdlgQg2ZoS)



## Background Reading Assignment

Gaining an understanding of protein and nucleic acid structure is an important part of learning biochemistry. Your textbook has excellent illustrations, but they are limited by being two-dimensional representations of three-dimensional structures. A number of computer programs are available that display molecular structures you can interact with by moving, rotating, zooming in and out, and displaying in different ways. Using these programs makes it much easier to gain an appreciation of three-dimensional structure.

Biochemists determine the three-dimensional structure of proteins and nucleic acids using X-ray crystallography, NMR (nuclear magnetic resonance) spectroscopy, or cryo-electron microscopy (cryo-EM). The result is a model of the structure in which it is possible to specify the location of every atom by its x, y, and z coordinates. A list of these coordinates along with other information is deposited as a structure file in the [Protein Data Bank (PDB)](https://www.rcsb.org/), which is maintained on a server at Rutgers University in New Jersey. Using a variety of programs, both freely available software and commercial programs, anyone can easily download the coordinates of a macromolecule and display it on a personal computer. 

Biochemists use such programs to explore protein and nucleic acid structure, plan experiments, and interpret experimental findings. The use of these programs has become one of the indispensable tools of every biochemist. One of these programs is Jmol, which is used widely by biochemists. It requires the use of typed instructions in addition to menus, but most people find it easier to use than other completely menu-operated programs. It is among the easiest to learn of the programs that are available. 

Jmol is constantly being revised and updated, so many of the instructions have had to be modified to keep up with changes in the software. Also, the PDB website and others referenced in the manual are constantly making changes that may make some instructions in this manual out-of-date. On top of that, many of the older files have been recently "remediated" in such a way that the commands in the manual have had to be changed to work with them. So if you come across anything that seems to be incorrect or instructions that are difficult to understand, please let your instructor know! 

Hopefully your experience with these lessons will give you a better appreciation of protein and nucleic acid structure and will equip you with tools that you can use as you pursue a career in science or in fields related to medicine.



* * *

>Before beginning, open the assignment questions in Gradescope. You should complete these questions as you work through the lab exercise. 


* * *


## **GETTING STARTED WITH THE PDB DATABASE**



### Exploring the Protein Data Bank (PDB) Website:

1. Go to the web page of the Protein Data Bank at **[www.rcsb.org](https://www.rcsb.org/)**. In the search box at the top of the page, type **1AL1**. Click on **Go **** **or hit **Return**. You will get a page with information about the molecule; this is the **Structure Summary **** **tab. It has information about who deposited the data, the date the data was deposited, the method of structure determination (X-ray diffraction in this case), and the resolution (2.7 Å). The R-value is a measure of how well the 3-D model fits the data. The [wwPDB Validation](https://files.rcsb.org/pub/pdb/validation_reports/al/1al1/1al1_full_validation.pdf)** **** **has information of interest to crystallographers about the quality of the structure, including how well it fits the X-ray crystallography data, how well the bond lengths and angles conform to standard values, and how well it avoids steric clashes. 


Next comes the **Literature** box, which shows the citation and abstract of the journal article in which the structure was first published. There is a description of the molecule in the **Macromolecules** box; in this case the molecule is a 12-amino acid residue peptide with the sequence **ELLKKLLEELKG**. The **Modified Monomer** section tells us that there is an acetyl group at the *N*-terminus. The **Small Molecules** box tells us about non-amino acid molecules present in the structure. The **Ligands** box tells us that in addition to the peptide there is a sulfate ion. 

If you scroll back to the top left, there is an image of the molecule consisting of a rainbow helix with a red extension (the acetyl group) at one end and a sulfate ion bound at the other end.



## _Loading A Structure from PDB_

1. When you first open up the [JMol](https://faculty.fairfield.edu/mkubasik/jmolpages/Biochem_I_Jmol.htm) webpage you will see:

[Image: Screenshot 2025-08-26 at 12.37.28 PM.png]
1. To load a new structure from PDB, select **Open a console window** at the top of the screen and type “load=PDB/xxxx” where x is the PDB entry code. For this lab, we will be loading PDB entry **1AL1**, so type “load=PDB/1AL1” into the console. Omit the quotation marks. Select **Run** to display the structure. 



## **_EXERCISE 1 – Basics of Secondary and Tertiary Structure_**



### **GETTING FAMILIAR WITH THE JMOL WINDOW:**

1. Practice manipulating the molecule with your mouse:

|Molecule Action	|Mousepad Action	|Track Pad Action	|Key(s)	|
|---	|---	|---	|---	|
|Rotate in X-Y plane	|Click + drag	|Click + drag	|(none)	|
|Rotate in Z plane	|Click + drag LEFT or RIGHT	|Click + drag	|SHIFT	|
|To Zoom In/Zoom Out	|Click + drag UP or DOWN	|Scroll UP or DOWN	|SHIFT	|



1. Familiarize yourself with different representations of the peptide. 

Initially the image of the molecule will be a cartoon showing a magenta-colored helix, along with ball-and-stick representations of the two non-amino acid groups, the acetyl and sulfate groups mentioned above.

We can display the molecule in many different ways. One way to do this is by using the the pop-up menu. On a PC: right click to bring up the pop-up menu. On a Mac, control + click on the JMol window to bring up the pop-up menu.

[Image: Screenshot 2025-01-23 at 2.57.51 PM.png]


### Understanding peptide representations:

- [ ] Choosing **Style** → **Scheme** → **CPK Spacefill** displays each of the atoms as a sphere with a radius equal to the van der Waals radius of the atom and colored using the **Corey-Pauling-Koltun (CPK)** scheme:
        - [ ] Carbon = **grey**
        - [ ] Oxygen = **red**
        - [ ] Nitrogen = **blue** 
        - [ ] Hydrogen = **white (generally not detected in X-ray structures)**
        - [ ] Sulfur or Phosphorus = **yellow** 
- [ ] **Style →** **Scheme →** **Ball and Stick **** **displays the atoms as spheres with a radius that is 20% of the van der Waals radius; the bonds are displayed as lines 0.15 Å in diameter. You can control these parameters: Choose **Style →** **Bonds →** **0.25 Å **** **to make the bonds thicker or **Style →** **Atoms →** **50% van der Waals **** **to make the atoms larger. **Style →** **Atoms →** **Off **** **gives a representation with bonds only. 
- [ ] Also try **Style →** **Scheme →** **Wireframe **** **and **Style →** **Scheme →** **Trace**** **** **(which shows a trace of the N and C atoms of the polypeptide backbone) or **Style/Scheme/Cartoon **** **to restore the cartoon view of the helix.


**ANSWER GRADESCOPE QUESTION #1**


### **Understanding surfaces:**

Let’s explore a few more ways to manipulate the molecule. 

- [ ] Choose **Spin →** **On **** **to cause the molecule to rotate and **Spin →** **Off **** **to stop it. Now try **Surfaces →** **Dot Surface**. Next **Surfaces →** **Van der Waals Surface**. Both of these show the outer surface of the protein obtained when all the atoms are solid spheres with radii equal to the van der Waals radii. 
- [ ] Next try **Surfaces →** **Make Opaque**. To return to the original view, choose **Surfaces →** **Off**.


**ANSWER GRADESCOPE QUESTION #2**


### **USING THE SCRIPT CONSOLE:**

Another way to manipulate the molecule is through the Script Console. Select **Open a console window** at the top of the screen. 

[Image: Screenshot 2025-01-23 at 3.09.46 PM.png]

We can type commands into this window using a simple language that is easy to learn. Throughout this exercise we will do most of our manipulations using the Script Console. At first it may seem as if there is a lot to learn, but most users find that for most manipulations of the molecules, it is easier and faster to use Script commands than to use either the main menu or the popup menus. 

1. Begin by changing the representatinon to spacefill by typing the word **spacefill** in the console. Select **run.** 

[Image: image.png]

1. To return to the original display, press the **reload** button. 
2. Let's start over with the molecule in **Style →** **Scheme →** **Ball and Stick. **** **Now type **ribbon**. To see just the ribbon and not the balls and sticks, type **ribbon only**. For a narrower ribbon type **ribbon 200**.
3. Now type **ribbon off **** **and then **backbone **** **(or just type **backbone only**). The backbone trace shows straight lines connecting the alpha carbon atoms. Type **backbone 100**. Rotate the molecule so that you are looking down the helix axis, which is a line running lengthwise down the center of the helix. You should see that there are between three and four amino acid residues per turn of the helix.


**ANSWER GRADESCOPE QUESTION #3.1**



1. Now use the drop-down menu to return the molecule to **Style →** **Scheme →** **Ball and Stick. **** **If you are still looking down the helix axis, you can now see the side chains projecting outward from the helical backbone.
2. We can also use the Script Console to control the colors of the atoms and bonds. 
    1. Type the following and hit return after each line:
        1. **select hydrophobic**
        2. **color green**
        3. **select positive**
        4. **color yellow**
        5. **select negative**
        6. **color magenta**
    2. You will now be able to see the relative locations of the different types of amino acid residues in the molecule. 


**ANSWER GRADESCOPE QUESTION #3.2**



### Focusing on amino acid side chains

Let's focus just on the chemical nature of the sidechains. 


1. Type **show info**. The script console displays the name of the molecule, along with information about its sequence, chain nomenclature, size, and secondary structure.
2. Click on an atom. A message appears in the Jmol script console which gives the type of amino acid residue followed by the residue number. Seen an example below:

[Image: Screenshot 2025-01-23 at 3.19.02 PM.png]
Here, we see the following:
[LEU] - three letter abbreviation for the amino acid
2 - the amino acid residue number
A - the chain letter
CD2 - the atom type
#20 - the atom number
27.350 34.963 16.399 - the X, Y, Z coordinates of the atom

1. Rotate the peptide and click to identify which amino acid is at residue 8. Type **show sequence** to confirm if your answer was correct. 
    


**ANSWER GRADESCOPE QUESTION #4**


1. What do you observe about the distribution of the various types of side chains? 
2. Would you expect this peptide to self-assemble or organize into a higher order structure in an aqueous buffer? Briefly explain.
    1. To answer the above two questions...
        1. Type Select All into the console window. 
        2. Examine the molecule in the **wireframe 100** display. 
        3. Then go to the spacefill display by typing **spacefill**. 
        4. To return, either type **spacefill off **** **or click on the **Undo** button. 
        5. In both display modes, examine the molecule in both side and end views. 
        6. How would this helix be oriented if it were on the surface of a globular protein?



**ANSWER GRADESCOPE QUESTION #5**


### IMMUNOGLOBULIN BINDING PROTEIN (1PGB):

1. Load the immunoglobulin binding protein (PDB code = 1PGB). 
2. There are also small red spheres that represent the oxygen atoms of water molecules that are part of the crystal structure. To make them disappear, type **delete water**. The water molecules are removed from the working PDB file and cannot be restored without reopening the original file in a new Jmol session.
    
    Alternatively you can type **restrict not water**. (A "restrict" command causes everything not selected to disappear from the display, but the selected atoms can be restored later.)
    
    The instructions for the exercises in this manual will assume that you have removed the water molecules with a **delete **** **command.
    
    Type the command **show structure **** **and see what information is displayed.

View **Style → Scheme → Cartoon**

1. Rotate the molecule to get a sense of the relative orientations of the helix and beta sheet. Orient the molecule so that the helix axis is pointing straight at you. Notice that the beta sheet is curved so that it has a convex surface and a concave.


[Image: JMOL_Exercise_1.jpg]

**ANSWER GRADESCOPE QUESTION #6**



1. Put the molecule into backbone display, in which the polypeptide is represented as a series of lines connecting the alpha-carbon atoms. To do this type **backbone 100 **** **and then **cartoon off **** **(or **backbone only; backbone 100**). 
    
    Click on the two ends of the protein to identify the N- and C-termini. Another way to do this is by the command **color group**. In this scheme the colors change from cooler to warmer (blue to red) as we go from the N-terminus to the C-terminus. 
    
    Restore the molecule to **color structure **** **before proceeding.
    
    Now start at the N-terminus of the molecule and trace the course of the polypeptide backbone, rotating the molecule as necessary to see where you are going.



**ANSWER GRADESCOPE QUESTION #7**




1. Beta sheets can be either parallel (with strands running from their N- termini to their C-termini in the same direction) or antiparallel (with strands running in opposite directions). Examine each pair of adjacent strands in the beta sheet (there will be three pairs). For each pair of strands, indicate whether they are parallel or antiparallel.



**ANSWER GRADESCOPE QUESTION #8**




### Understanding hydrogen bonds

1. To see the hydrogen bonds (H-bonds), type **hbonds calculate**. This command directs the program to identify each pair of NH hydrogens and CO oxygens of the backbone (for the currently selected atoms) that are close enough to allow H-bond formation. 
    
    The H-bonds involving amino acid residues from the sheet will appear as dash lines. But since the H-bonds connect amide nitrogens to carbonyl oxygens but are themselves not part of the backbone, they seem to be floating in space. To fix this type **set hbonds backbone**. 
    
    You can make the H-bonds thicker by typing **hbonds 20**. If you want to make them a different color, type **color hbonds green**. They’re a little hard to see against the background, so type **background white**. (If you're in a playful mood, try **background magenta**.) Notice how the H-bonds run perpendicular to the strands of the beta sheet and lie in the plane of the sheet, while the H-bonds in the helix are parallel to the helix axis.


**ANSWER GRADESCOPE QUESTION #9**


* * *

## EXERCISE 2: LYSOZYME, A GLOBULAR PROTEIN WITH DISULFIDE BONDS


Lysozyme is an enzyme that cleaves the polysaccharides present in the peptidoglycan of bacterial cell walls. The structure of lysozyme, first published in 1965, is of great historical interest – it was the first structure of a protein containing a beta-pleated sheet and also the first structure of an enzyme, which gave biochemists their first direct glimpse of an active site. Like many other extracellular proteins, lysozyme's structure is stabilized by **disulfide bonds**.


### _LYSOZYME: ITS ACTIVE SITE CLEFT AND DISULFIDE BONDS_

1. Load structure with the PDB code 2LYZ 


**ANSWER GRADESCOPE QUESTION #10**



1. Type **delete water **** **to get rid of the water molecules. Notice the structure color scheme. The beta sheet is colored yellow and the alpha helices are magenta. There is also a short helix colored a shade of purple. This is a 310 helix, which we will learn more about below.
2. Set the **Style Scheme **** **to **CPK Spacefill**. Zoom in until the molecule fills the screen. Lysozyme is an enzyme that cleaves bacterial cell wall polysaccharides. If you rotate the molecule to the proper orientation, you can see the cleft where the polysaccharide binds -- this is the active site of the enzyme. The active site cleft of lysozyme can bind a hexasaccharide, and the inhibitor tri-NAG (a trisaccharide of N-acetylglucosamine residues) binds to the first three of the six monosaccharide binding pockets.


[Image: Cleft.jpg]

1. Now reset the **Style Scheme** to **wireframe**. Make sure that the background is black. You should be able to see the disulfide bonds -- yellow lines connecting yellow spheres (yellow is the CPK color for sulfur). To make the SS bonds thicker type **ssbonds 60**. To see things more clearly display the molecule in the backbone mode (**backbone only**). To make the backbone thicker, type **backbone 80**. Typing **backbone only** made the disulfide bonds disappear; restore them by typing **ssbonds on; ssbonds 60**.
    
    The disulfide bonds seem to be floating in space. To correct this, type **set ssbonds backbone**. (This command draws the SS bonds connecting the alpha carbons of the amino acid residues instead of the sulfur atoms, which are not visible in the Backbone display. The alternative is **set ssbonds sidechain**.) 
    
    If the disulfide bonds are gray, you can make them yellow by typing **color ssbonds yellow**.


**ANSWER GRADESCOPE QUESTION #11**





### _HYDROPHOBIC INTERACTIONS IN LYSOZYME_

1. Go back to the **CPK **** **color scheme (N blue, O red, C gray, S yellow) by typing **color cpk**. Type **select hydrophobic; color green; select polar; color yellow. **** **Notice the relative location of the polar and nonpolar amino acid residues. To make this even more obvious, type **wireframe only; wireframe 100**. 
    
    Since only the polar amino acids are selected (Jmol remembers the last item selected), they will change to wireframe display, while the other amino acids will remain in the Spacefill representation.


**ANSWER GRADESCOPE QUESTION #12.1**



1. Visualizing the INSIDE of proteins is important, especially for proteins with active sites. This is accomplished using the **slab** function which shows a cross-section.
    
    First, restore the spacefill display (**select protein; spacefill only**). Another way to visualize this is to use the **slab** command. Type **slab on; slab 50**. This allows you to see a slice through the molecule 50% of the way through it. (Note: Typing **slab 80** will change the display so that the slice is 80% of the way (from back to front) through the molecule rather than the default value of 50%. 
    
    You can also gradually change the depth of the slab -- hold down the Control and Shift keys and move the mouse vertically, as shown in the GIF below.



[Image: Large GIF (778x654).gif]


1. To exit the slab function, type **slab off**. 


**ANSWER GRADESCOPE QUESTION #12.2**


### _BETA SHEETS_

1. Type **select protein; wireframe only; color cpk; set ssbonds sidechain**. 
2. Now type **select sheet; cartoon; wireframe 50**. You will see a three-stranded b-sheet of lysozyme lining the surface of the active cleft, along with a short two-stranded beta sheet on the surface of the protein away from the cleft. Rotate the molecule so that you can clearrely see the three strands of polypeptide chain in the principal beta sheet. To make this easier, look at the beta sheet by itself by typing **restrict sheet**.
3. To see the hydrogen bonds, type **hbonds calculate **** **and **background white**. To make the bonds thicker, type **hbonds 40**. Type **cartoon off**. Then try **color hbonds orange**. Zoom in on the beta sheet and center it on your screen 
    

**ANSWER GRADESCOPE QUESTION #13**



### _ALPHA HELICES_

1. Type **select 5-14; cartoon; wireframe 100**. You will see an image of an a-helix sitting on the surface of the protein. Perform the following actions (you will need to apply the skills you have learned so far): *Hint the alpha helix is residues 5-14 which is selected typing the command “**select 5-14**”*
    1. Turn on the H-bonds as you did for the beta sheet, but choose a different color for them. 
    2. Turn the cartoon display off for the alpha helix
    3. Display the alpha helix as a wireframe. 



**ANSWER GRADESCOPE QUESTION #14**




## **Post-lab Checklist**

Each student should complete his/her/their work in **Gradescope**. 

While students may work collaboratively, students are responsible for uploading **unique** screenshots (in .jpeg format) where requested. 

**Answer all questions before Lab 2**



