# PROBLEM DEFINITION
**"Design a Paper Cutting Machine which cuts paper into linear pieces. The Machine should be Safe (i.e. shock proof and sharp edges not exposed) and portable, affordable and easy to operate.The Machine should not consume area more than 4 sq.fts and should not cost more than Rs.5,000. The Machine should cut the paper into number of pieces as per the user's input, senses whether the paper is kept on the base or not and gives an indication if the paper fed for the task is not enough.It should punch holes in the paper, before cutting it."**

<caption>Table 3.1. List of Inputs and Outputs of the System</caption>
<table>
<tr><td><b>Inputs</b></td><td><b>Outputs</b></td></tr>
<tr><td>Paper</td><td>Paper pieces of desired size</td></tr>
<tr><td>Electrical Energy</td><td>Light Energy</td></tr>
<tr><td>Number of Pieces and Size</td><td> - </td></tr>
</table>

# BLACK BOX REPRESENTATION
![](https://user-images.githubusercontent.com/46915215/52517015-3aff4f00-2c5a-11e9-9ac8-40e420926971.png)

# LIST OF FUNCTIONS OF THE SYSTEM
1. Accept the number of paper pieces to be cut and their size.
2. Punch holes along the edge of the paper.
3. Cut the paper into desired number of pieces and size.

# FUNCTIONAL TREE
![](https://user-images.githubusercontent.com/46984660/52520856-7fa7dc00-2c94-11e9-9ca3-fe450484fa82.png)

# USER INTERACTION - SYSTEM BEHAVIOUR TABLE
<table>
<tr><td>Step No.</td><td align="center" colspan="2">Accepting the Input</td></tr>
<tr><td></td><td>User Action</td><td>System Behaviour</td></tr>
<tr><td>01</td><td>Turns on the Machine</td><td>--</td></tr>
<tr><td>02</td><td>Keeps the Paper on the Base</td><td>--</td></tr>
<tr><td>03</td><td>--</td><td>Senses the Paper kept</td></tr>
<tr><td>04</td><td>Gives the Input</td><td>--</td></tr>
<tr><td>05</td><td>--</td><td>Checks the validity of the Input</td></tr>
<tr><td>06</td><td>--</td><td>Starts Rolling the Paper</td></tr>
<tr><td>07</td><td>--</td><td>Punches holes in the paper</td></tr>
<tr><td>08</td><td>--</td><td>Cuts the paper</td></tr>
<tr><td>09</td><td>--</td><td>Gives an Indication to the User at the end</td></tr>
<tr><td>10</td><td>Collects the paper pieces</td><td>--</td></tr>
<tr><td>11</td><td>Turns off the machine</td><td>--</td></tr>
</table>

# GLASS BOX REPRESENTATION
![](https://user-images.githubusercontent.com/46915215/52788808-11925900-3088-11e9-82ad-ecb1147a0bd0.png)

# MORPHOLOGICAL CHART
<table>
<tr><td>Function</td><td>Means 1</td><td>Means 2</td><td>Means 3</td><td>Means 4</td></tr>
<tr><td>Accepting the Input</td><td>Voice Mechanism</td><td>Touchscreen Mechanism</td><td>Switch Mechanism</td><td>Signal Sensing mechanism</td></tr>
<tr><td>Sensing the Paper</td><td>IR Sensors</td></tr>
<tr><td>Rolling the Paper</td><td>Roller Mechanism</td><td>Geneva Mechanism</td><td>Chain Mechanism</td><td>Pulley
mechanism</td></tr>
<tr><td>Punching the Paper</td><td>Linkage Mechanism</td><td>Punching Mechanism</td><td>Drilling Mechanism</td><td>Lever mechanism</td></tr>
<tr><td>Cutting the Paper</td><td>Scissor Mechanism</td><td>Blade Mechanism</td><td>Guillotine Mechanism</td><td>Sliding mechanism</td></tr>
<tr><td>Indication</td><td> LED Mechanism</td><td>Buzzer Mechanism</td><td>Display Mechanism</td></tr>
</table>

# CONCEPTS GENERATED
## Design Idea 1 
![](https://user-images.githubusercontent.com/46984660/52895520-c68c5900-31e1-11e9-997e-db391dbe87d5.png)

## Design Idea 2
![](https://user-images.githubusercontent.com/46984660/52895553-4d413600-31e2-11e9-9724-f52b48a5c7d3.png)

## Design Idea 3
![](https://user-images.githubusercontent.com/46984660/52895571-92fdfe80-31e2-11e9-8719-7d02157eb7c5.png)

## Design Idea 4
![](https://user-images.githubusercontent.com/46984660/52895623-2e8f6f00-31e3-11e9-8d1f-dfe4364940b2.png)

# OBJECTIVES IDENTIFIED
1. Safety and Portability
2. Affordable
3. Ease of Operation

<caption>Table 3.2 Assigned Weightage to the Objectives</caption>
<table>
<tr><td><b>Objectives</b></td><td><b>Weightage</b></td></tr>
<tr><td>Safety and Portability</td><td>9</td></tr>
<tr><td>Affordable</td><td>7</td></tr>
<tr><td>Ease of Operation</td><td>6</td></tr>
</table>

# PUGH CHART
<table>
<tr><td><b>Objectives</b></td><td><b>Weightage</b></td><td><b>Design Idea 1</b></td><td><b>Design Idea 2</b></td><td><b>Design Idea 3</b></td><td><b>Design Idea 4</b></td></tr>
<tr><td><b>Safety and Portabilty</b></td><td>9</td><td>++</td><td>-</td><td>-</td><td>Datum</td></tr>
<tr><td><b>Affordable</b></td><td>7</td><td>++</td><td>+</td><td>--</td><td>Datum</td></tr>
<tr><td><b>Ease of Operation</b></td><td>6</td><td>0</td><td>0</td><td>0</td><td>Datum</td></tr>
<tr><td><b>+Score</b></td><td></td><td>32</td><td>+7</td><td>0</td><td>0</td></tr>
<tr><td><b>-Score</b></td><td></td><td>0</td><td>-9</td><td>-23</td><td>0</td></tr>
<tr><td><b>Total</b></td><td></td><td>32</td><td>-2</td><td>-23</td><td>0</td></tr>
</table>

The Best Concept selected is **Design 1**.

# JUSTIFICATIONS
<table>
<tr><td>Design Idea</td><td>Objective</td><td>Score Given</td><td>Justifications</td></tr>
<tr><td rowspan="3">1</td><td>Safety and Portability</td><td>++</td><td>In this proposed design, there are no sharp edges exposed. Also, the machine is compact in size and easily portable</td></tr>
<tr><td>Affordable</td><td>++</td><td>The design comprises of materials like Iron nails, Rollers and Razor blades which are available at comparatively low cost, than the components that the datum design uses. </td></tr>
<tr><td>Ease of Operation</td><td>0</td><td>Like in the datum design, the user has to give the number of pieces to be cut and the length of the paper. No more human interference is needed</td></tr>
<tr><td rowspan="3">2</td><td>Safety and Portability</td><td>-</td><td>When compared to the Datum design, this design is more wide and thus is not easily portable.</td></tr>
<tr><td>Affordable</td><td>+</td><td>This design uses a razor blade and a punching machine, which are easily available at low cost. But this design needs more number of rollers than the Datum design, which results in increase of manufacturing cost. </td></tr>
<tr><td>Ease of Operation</td><td>0</td><td>Like in the datum design, the user has to give the number of pieces to be cut and the length of the paper. No more human interference is needed</td></tr>
<tr><td rowspan="3">3</td><td>Safety and Portability</td><td>-</td><td>The structure of the design is heavy and wide. Parts like Geneva wheel and the scissor may get detached from the body easily, if it isn't handled with care. Also, the sharp edges of the scissor are exposed, which may harm the user, while operation.</td></tr>
<tr><td>Affordable</td><td>--</td><td>The parts used here, viz. Geneva wheel, Chain rollers, etc. are comparatively very expensive than those of the Datum design.</td></tr>
<tr><td>Ease of Operation</td><td>0</td><td>Like in the datum design, the user has to give the number of pieces to be cut and the length of the paper. No more human interference is needed</td></tr>
<tr><td rowspan="3">4</td><td>Safety and Portability</td><td>0</td><td>Datum design is taken as the reference</td></tr>
<tr><td>Affordable</td><td>0</td><td>Datum design is taken as the reference</td></tr>
<tr><td>Ease of Operation</td><td>0</td><td>Datum design is taken as the reference</td></tr>
</table>