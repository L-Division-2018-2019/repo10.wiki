# PROBLEM DEFINITION
**"Design a Paper Cutting Machine which cuts paper into linear pieces. The Machine should be Safe (i.e. shock proof and sharp edges not exposed) and portable, affordable and easy to operate.The Machine should not consume area more than 4 sq.fts and should not cost more than Rs.5,000. The Machine should cut the paper into number of pieces as per the user's input, senses whether the paper is kept on the base or not and gives an indication if the paper fed for the task is not enough."**

<caption>Table 3.1. List of Inputs and Outputs of the System</caption>
<table>
<tr><td><b>Inputs</b></td><td><b>Outputs</b></td></tr>
<tr><td>Paper</td><td>Paper pieces of desired size</td></tr>
<tr><td>Electrical Energy</td><td>Light Energy</td></tr>
<tr><td>Number of Pieces and Size</td><td> - </td></tr>
</table>

# BLACK BOX REPRESENTATION
![](https://user-images.githubusercontent.com/46915215/52517015-3aff4f00-2c5a-11e9-9ac8-40e420926971.png)
<caption>Fig. 1. Black Box Representation</caption>

# LIST OF FUNCTIONS OF THE SYSTEM
1. Accept the number of paper pieces to be cut and their size.
2. Cut the paper into desired number of pieces and size.

# FUNCTIONAL TREE
![](https://user-images.githubusercontent.com/46915215/56863562-75fd5d00-69d5-11e9-9b43-02d9d3fa2ef4.png)
<caption>Fig. 2. Functional Tree</caption>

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
<tr><td>07</td><td>--</td><td>Cuts the paper</td></tr>
<tr><td>08</td><td>--</td><td>Gives an Indication to the User at the end</td></tr>
<tr><td>19</td><td>Collects the paper pieces</td><td>--</td></tr>
<tr><td>10</td><td>Turns off the machine</td><td>--</td></tr>
</table>

# GLASS BOX REPRESENTATION
![](https://user-images.githubusercontent.com/46915215/56863594-f3c16880-69d5-11e9-9d6e-b4675f5a30d9.png)
<caption>Fig. 3. Glass Box Representation</caption>

# MORPHOLOGICAL CHART
![](https://user-images.githubusercontent.com/46915215/56863628-7518fb00-69d6-11e9-9761-ac3c632503c4.png)
<caption>Fig. 4. Morphological Chart</caption>

# CONCEPTS GENERATED
## Design Idea 1 
![](https://user-images.githubusercontent.com/46915215/57192948-c9caf180-6f53-11e9-976e-87d108046c4b.png)
<caption>Fig. 5. Design Idea 1</caption>

## Design Idea 2
![](https://user-images.githubusercontent.com/46915215/57193055-eddb0280-6f54-11e9-9948-00f049572268.png)
<caption>Fig. 6. Design Idea 2</caption>

## Design Idea 3
![](https://user-images.githubusercontent.com/46915215/57193189-4eb70a80-6f56-11e9-8c2b-b4519336a217.png)
<caption>Fig. 7. Design Idea 3</caption>

## Design Idea 4
![](https://user-images.githubusercontent.com/46915215/57192895-3ee9f700-6f53-11e9-9544-f8bcf2d25517.png)
<caption>Fig. 8. Design Idea 4</caption>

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
<tr><td>Affordable</td><td>+</td><td>This design uses a razor blade and a punching mechanism, which are easily available at low cost. But this design needs more number of rollers than the Datum design, which results in increase of manufacturing cost.</td></tr>
<tr><td>Ease of Operation</td><td>0</td><td>Like in the datum design, the user has to give the number of pieces to be cut and the length of the paper. No more human interference is needed</td></tr>
<tr><td rowspan="3">3</td><td>Safety and Portability</td><td>-</td><td>The structure of the design is heavy and wide. Parts like Geneva wheel and the scissor may get detached from the body easily, if it isn't handled with care. Also, the sharp edges of the scissor are exposed, which may harm the user, while operation.</td></tr>
<tr><td>Affordable</td><td>--</td><td>The parts used here, viz. Geneva wheel, Chain rollers, etc. are comparatively very expensive than those of the Datum design.</td></tr>
<tr><td>Ease of Operation</td><td>0</td><td>Like in the datum design, the user has to give the number of pieces to be cut and the length of the paper. No more human interference is needed</td></tr>
<tr><td rowspan="3">4</td><td>Safety and Portability</td><td>0</td><td>Datum design is taken as the reference</td></tr>
<tr><td>Affordable</td><td>0</td><td>Datum design is taken as the reference</td></tr>
<tr><td>Ease of Operation</td><td>0</td><td>Datum design is taken as the reference</td></tr>
</table>

# LINKS AND REFERNECES
1.https://cdn.instructables.com/FGI/ACH3/ILV84Q0N/FGIACH3ILV84Q0N.LARGE.jpg

2.https://www.buydisplay.com/media/catalog/product/cache/1/image/c577d1203d4a53d9f98182eb6081b1d6/7/_/7_inch_arduino_mega_touch_screen_shield_ssd1963_library_1.jpg

3.http://playground.arduino.cc/uploads/Main/FGFS_basics_pushbutton.jpg

4.https://static.episensor.com/wp-content/uploads/episensor_product.jpg

5.https://5.imimg.com/data5/LX/JQ/MY-6870535/obstacle-avoidance-sensor-500x500.jpg

6.https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSW-_HAJAMIA13zGyDHW0r2L97M3_l47vnATmFBxEChr5VtFx1R

7.https://upload.wikimedia.org/wikipedia/commons/thumb/9/9b/Geneva_mechanism_6spoke_animation.gif/240px-Geneva_mechanism_6spoke_animation.gif

8.https://i.ytimg.com/vi/glSHDgjy3e8/maxresdefault.jpg

9.https://www.bbc.co.uk/staticarchive/97fe6399a4d793223ee9826adee2b5017e17d385.gif

14.https://m.media-amazon.com/images/S/aplus-media/vc/63859897-44f1-4235-b7ad-9b98e8fc7a7e.jpg

15.http://4.imimg.com/data4/VG/HL/MY-24624518/thermocol-cutter-250x250.jpg

16.http://www.who-invented-the.technology/images/guillotine.jpg

17.https://images-na.ssl-images-amazon.com/images/I/51FJ3wn76gL._SX425_.jpg

18.https://www.waytekwire.com/images/items/47654FL.gif

19.https://ae01.alicdn.com/kf/HTB1QhSJRpXXXXcnapXXq6xXFXXXo/Free-Shipping-plastic-educational-toy-buzzers-lights-and-sounds-button-for-family-game-competition-quiz-buzzer.jpg_640x640.jpg

20.https://ae01.alicdn.com/kf/HTB14x3eKpXXXXaSXpXXq6xXFXXXn/Leeman-Mini-LED-name-badge-indoor-advertising-small-led-display-screen-small-led-display-screen-very.jpg

