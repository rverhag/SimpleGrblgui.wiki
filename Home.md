### **Welcome to SimpleGrblgui**

![](https://github.com/rverhag/SimpleGrblgui/blob/master/WikiImages/Main_small.jpg)

As you can see there's not much going on on the screen. Most things are running in the background.

Only 3 area's of interest.
1. Main menu with 3 menu-items (only 2, if there's no camera on your machine)
2. Main control window.
3. Status bar with a minimal number of buttons.

![](https://github.com/rverhag/SimpleGrblgui/blob/master/WikiImages/Main_areas_small.jpg)

Via the menu-items you can open a NC-file, configure the Grbl-settings and switch drawing-view to cameraview (if camera exists). See visual zeroing .

Via the main controlwindow you can move your machine around (Jog-buttons and speed-slider) and "zero" the workposition in a given workcoordinate (G54-G59). Finally you can send your machine home or direct to work-zero. With the spindle-button you can start and stop the spindle. 

Grbl-messages and states appear on the statusbar. button for the commands "Kill Alarm", "hold feed", "start cycle" and "start Gcode-processing" appears depending on the Grbl-state. Reset is always visible. 

It's also possible to send commands direct to Grbl.
