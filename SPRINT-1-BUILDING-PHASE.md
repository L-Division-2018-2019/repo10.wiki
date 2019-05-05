# SUB - SYSTEM NAME 1 
## SENSING THE PAPER
# SUB - SYSTEM NAME 2
## ACCEPTING THE INPUT
# SUB - SYSTEM NAME 3 
## ROLLING THE PAPER
# FABRICATION PLAN
The base is built with foam sheet.
<table>
<tr><td>Part</td><td>Material used</td><td>Dimensions</td></tr>
<tr><td>Lower Base</td><td>10 mm thick foam sheet</td><td>27.5 x 30 sq.cms</td></tr>
<tr><td>Outer Side Walls</td><td>5 mm thick foam sheet</td><td>7 x 30 sq.cms</td></tr>
<tr><td>Inner and Upper Walls</td><td>5 mm thick foam sheet</td><td>3 x 30 sq.cms</td></tr>
<tr><td>Paper Base</td><td>5 mm thick foam sheet</td><td>21.5 x 30 sq.cms</td></tr>
<tr><td>Gear for Rolling</td><td>5 mm thick acrylic</td><td>15 mm diameter hole and 20 teeths</td></tr>
</table>

# INTERACTION ASPECT DETAILS
<table>
<tr><td align="center" colspan="3">Sub-System 1</td></tr>
<tr><td></td><td>Sub-System 2</td><td>Sub-System 3</td></tr>
<tr><td>Energy Interaction</td><td>---</td><td>---</td></tr>
<tr><td>Data Interaction</td><td>Sensing of paper</td><td>---</td></tr>
<tr><td>Material Interaction</td><td>----</td><td>Paper to be cut</td></tr>
<tr><td>Spatial Interaction</td><td>---</td><td>---</td></tr>
</table>
<table>
<tr><td align="center" colspan="3">Sub-System 2</td></tr>
<tr><td></td><td>Sub-System 1</td><td>Sub-System 3</td></tr>
<tr><td>Energy Interaction</td><td>---</td><td>---</td></tr>
<tr><td>Data Interaction</td><td>Sensing of paper</td><td>---</td></tr>
<tr><td>Material Interaction</td><td>----</td><td>---</td></tr>
<tr><td>Spatial Interaction</td><td>---</td><td>---</td></tr>
</table>
<table>
<tr><td align="center" colspan="3">Sub-System 3</td></tr>
<tr><td></td><td>Sub-System 1</td><td>Sub-System 2</td></tr>
<tr><td>Energy Interaction</td><td>---</td><td>---</td></tr>
<tr><td>Data Interaction</td><td>Sensing of paper</td><td>---</td></tr>
<tr><td>Material Interaction</td><td>----</td><td>---</td></tr>
<tr><td>Spatial Interaction</td><td>---</td><td>---</td></tr>
</table>

# PROGRAM
#include<LiquidCrystal.h>

LiquidCrystal lcd(2,3,4,5,6,7);

void setup() 

{

  pinMode(8,INPUT);

  pinMode(9,INPUT);

  pinMode(10,OUTPUT);

  pinMode(11,OUTPUT);

  pinMode(12,OUTPUT);

  pinMode(13,OUTPUT);

  int Size=0,pieces=0,Size1,piece1;

  lcd.begin(16,2);

  lcd.print("Hello World!");

  lcd.setCursor(0,1);

  lcd.print("Insert the Paper");

  if(digitalRead(9)==1)

  {

    lcd.setCursor(0,1);

    lcd.print("Paper detected  ");

    delay(2000);

    lcd.setCursor(0,0);

    lcd.print("Length    cm");

    lcd.setCursor(0,1);

    lcd.print("Cut    Pieces ");

    for(Size=0;Size>=0;Size++)

    {

      lcd.setCursor(7,0);

      lcd.print(Size);

      if(digitalRead(8)==HIGH)

      {

        Size1=Size;

        break; 

      }

      delay(1500);

    }

    for(pieces=0;pieces>=0;pieces++)

    {

      lcd.setCursor(4,1);

      lcd.print(pieces);

      if(digitalRead(8)==LOW)

      {

        piece1=piece;

        break; 

      }

      delay(1500);

    }

  }

}

void loop()
{
  
}

# BUILT SUB - SYSTEM PHOTO
![](https://user-images.githubusercontent.com/46915215/56852765-c83e6f80-693c-11e9-9bf6-7b2243b2e92f.png)
<caption>Fig. 1. Built Sub - system Photo</caption>