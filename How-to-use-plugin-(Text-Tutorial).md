Open the stack/movie to be analyzed in ImageJ. 
Draw a line along the area where you want to make a kymograph. You can use ImageJ's _native_ **embedded** characteristics of the line/curve, like:
## Line type
The plugin automatically picks up your choice of line selection from ImageJ and corrects for its length.   
Just use the one you need.  

![select line type](http://katpyxa.info/software/KymoResliceWide/line_selection2.png)

## Line width

Define the width of the line using a double click on the line selection tool in ImageJ  
![select line width](http://katpyxa.info/software/KymoResliceWide/line_width2.png)

## Parameters

After that, the dialog with the kymograph parameters will pop up:  
<img width="371" height="317" alt="parameters dialog" src="https://github.com/user-attachments/assets/0e47f5aa-8421-473d-9486-b79daf62f739" />


Parameters are:
* **Intensity across width** whether to take the average or the maximum intensity transverse to the line;
* **Subtract** whether to subtract nothing/minimum/average/median of intensity transverse to the line;
* **Rotate 90 degrees** in the output kymo: (unchecked) time as y-axis, distance as x-axis, (checked) time as x-axis, distance as y-axis;
* **Add ROI to Overlay** (checked) curve will be added and displayed in the overlay of the original movie/stack (to mark already analyzed region, for example);
* **Ignore (original) image calibration**, i.e. don't add its calibration to the final kymograph image (width, height, vortex size and frame rate);
* **Ignore NaN values?** (checked) if image has NaN values, they will be skipped.