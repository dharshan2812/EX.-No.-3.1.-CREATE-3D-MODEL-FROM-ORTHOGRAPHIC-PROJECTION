# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:11-11-2026

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
 
1. I opened Fusion 360 and started a new design. I picked the 
Front view (XY plane) and clicked Create Sketch. 
 
2. Through the sketch centre, I drew one horizontal and one vertical 
reference line. The point where they cross marks the centre of 
the fork’s rounded eye end. 
 
3. At that point, I drew two concentric circles, an outer one of Ø32 
mm and an inner one of Ø16 mm, and applied the dimensions 
with the Sketch Dimension tool.

4. From the top and bottom of the Ø32 mm circle, I drew horizontal 
lines toward the right, each reaching 36 mm from the centre. I 
added Tangent constraints where the lines meet the circle and 
joined their right ends with a vertical line.

5. I trimmed the extra circle and line segments to get a closed 
profile with a rounded left end, a height of 32 mm, and a Ø16 
mm hole. Then I clicked Finish Sketch.
<img width="556" height="692" alt="image" src="https://github.com/user-attachments/assets/b7154e18-7517-4142-b2f0-d53ae05d1b82" />

6. I selected the outer profile, keeping the Ø16 mm hole open, and 
used Extrude. I set the distance to 40 mm with the Symmetric 
option, so the block spreads evenly on both sides of the sketch 
plane. This gives the width seen in the Right view.

7. I started a sketch on the top face of the block (or the XZ plane) 
and drew an 18 mm wide rectangle centred on the reference 
line. It starts at the rounded end and runs to the right, stopping 
short of the far end of the block, as shown in the Top view. Then I 
finished the sketch.

8. I used Extrude with the operation set to Cut and the extent set to 
Through All. This created the slot and left two arms, each 11 mm 
thick on either side of the 18 mm slot, which forms the fork.
 <img width="522" height="510" alt="image" src="https://github.com/user-attachments/assets/505e8f12-27bb-4ff3-94cd-053f192ab9bb" />

9. I checked that the Ø16 mm hole runs through both fork arms. If it 
doesn’t, I would sketch on the Front view (XY plane), draw a Ø16 
mm circle at the eye centre, and use Extrude with Cut and 
Through All in both directions.

10. I started a sketch on the Right view (YZ plane), or on the end 
face of the block. With the Center Diameter Circle tool, I drew a 
centred Ø18 mm circle, added its dimensions, and finished the 
sketch.
<img width="777" height="207" alt="image" src="https://github.com/user-attachments/assets/866a6011-59b2-4a83-aa60-32ae18493369" />

11. I extruded the circle 32 mm outward from the block, with the 
operation set to Join, to form the rod.

12. I verified the dimensions: R16 and Ø16 mm for the eye; 36 
mm from the hole centre to the block end; 52 mm overall fork 
length; 40 mm width; 32 mm height; 11 mm arm thickness; 18 
mm slot width; and a rod of Ø18 mm by 32 mm long. After that, I 
saved the model with the required file name.

13. In the Drawing workspace, I created an ISO-standard drawing 
with the Front, Top, Right, and Isometric views. In the Right view, 
I showed the Ø18 mm rod with centre lines and the Ø16 mm 
hole as hidden lines. I added the required dimensions, checked 
all the views, and saved the drawing.

## INPUT:
<img width="782" height="583" alt="image" src="https://github.com/user-attachments/assets/d117fa9f-a5b2-4de5-b018-f92b3165f292" />

## OUTPUT:
<img width="770" height="537" alt="image" src="https://github.com/user-attachments/assets/66bf4075-5690-4fb8-91c4-41aeb0e92526" />

## RESULT:
Thus, 3D model is created from orthographic projection.
