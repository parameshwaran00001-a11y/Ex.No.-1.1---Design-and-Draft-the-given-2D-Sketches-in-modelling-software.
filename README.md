# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.

## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
  
## PROCEDURE
Step 1: Start the sketch
  *Open a new design, then choose Create Sketch and pick the XY plane. 
  *Draw a vertical line through the origin (L) and make it a Construction line (select it and press X). This is the centreline and symmetry axis. 
  *Draw a Center Diameter Circle (C) at the origin with Ø66, then a concentric one with Ø40.
  *Place a circle centre on the vertical line 65 mm above the origin. Draw Ø32 and Ø20 concentric circles there. 
  *Draw a horizontal construction line 26 mm below the origin, then place the next circle centre on it at 47 mm to the left of the vertical line. Draw Ø14 and Ø20     circles here. 
  *Place a circle centre on the vertical line 24 mm below the 26 mm line (50 mm below the origin). Draw Ø10 and Ø20 concentric circles.
  *Add dimensions with D. For the Ø values, click the circle and type the value. For the 65, 26, 24 and 47 values, click the two points or lines and type the value.
  <img width="1233" height="713" alt="edm1" src="https://github.com/user-attachments/assets/a9d2b03c-6be8-4a01-8322-3c8d33ed394d" />

Step 2: Finish dimensioning the base layout
  All circles should now be fully constrained, shown by the sketch lines turning from blue to black. This is also the stage where the left boss (Ø14 / Ø20) gets its 47 mm horizontal dimension.
  <img width="1000" height="842" alt="edm" src="https://github.com/user-attachments/assets/b048f6b9-3111-46e4-8c6e-c7d5251d7066" />
  
Step 3: Add the large tangent circle and the blending circles
   *Draw a Ø128 circle on the left side.
   *Use the Tangent constraint to make it tangent to the top circle (Ø32) and to the middle circle (Ø66). Draw a small Ø20 circle between the large circle and the      left boss. 
   *Make this circle tangent to both the Ø128 circle and the left boss circle. This forms the concave blend on the left side.
    <img width="998" height="817" alt="edm1" src="https://github.com/user-attachments/assets/c88fc58d-58c2-4a0f-8f5c-96c959632989" />

Step 4: Add the bottom blending arc and trim
    *Draw a Ø40 circle at the lower left. 
    *Make it tangent to the left boss circle and to the bottom circle.
    *Use Trim (T) to remove the extra pieces of circle, so only the outer profile remains.
    *Trim also removes the overlapping part of the construction line.
   <img width="1337" height="872" alt="edm1" src="https://github.com/user-attachments/assets/007016b1-3552-4361-a0ab-b4b1d857e71e" />

Step 5: Mirror to complete the outline
    *Use Create > Mirror and select all the profile curves on the left side. 
    *For the Mirror Line, choose the vertical centreline.
    *Trim any leftover arcs. You now have a closed, symmetric outline with bosses at the top, the bottom, the left and the right. 
    *The small ring at the right boss is the mirrored Ø14 / Ø20 pair.
    <img width="930" height="831" alt="edm1" src="https://github.com/user-attachments/assets/7fb58d4d-775f-49cb-9f26-ae8641ba1a9a" />

Step 6: Start the cutout in the middle
    *Make sure the Ø40 circle at the centre is the base for the cutout.
    *Draw a small Ø12 circle centred on the Ø40 circle at the top (12 o'clock position). 
    *Dimension it as Ø12.
    <img width="1022" height="797" alt="edm1" src="https://github.com/user-attachments/assets/526a47da-f1cb-477f-9b70-4cbc5746c55f" />

Step 7: Pattern the cut shapes
    *Go to Create > Circular Pattern. Select the Ø12 circle as the object and the origin as the centre point.
    *Set the quantity to 6 and the angle to 360°. 
    *Trim the arcs so that the Ø40 circle is cut by six scallops, giving the gear-like or star-like opening.
    <img width="712" height="556" alt="edm1" src="https://github.com/user-attachments/assets/ddc83e5f-021a-4713-ad6d-7bcdd0f34762" />

Step 8: Finish
    *Check that every closed region is shaded blue, which means it is a valid profile. 
    *Click Finish Sketch. For a 3D part, use Extrude (E) and select the outer region and the profiles you want. 
    *The central scalloped region can be extruded as a cut or left as a hole, depending on your design.
    <img width="1332" height="807" alt="edm1" src="https://github.com/user-attachments/assets/a63b7677-30ce-460b-a047-ea03f474dcff" />

SKETCH

<img width="976" height="625" alt="edm1" src="https://github.com/user-attachments/assets/6016bf0a-e9a9-4ed8-90eb-a163756abec4" />

## OUTPUT
<img width="1015" height="715" alt="Screenshot 2026-11-29 222107" src="https://github.com/user-attachments/assets/85d6bf1c-062c-4fa1-9826-82c40a9c1127" />

  
## RESULT
Thus the given sketch is drawn and drafted using fusion 360 tool.
