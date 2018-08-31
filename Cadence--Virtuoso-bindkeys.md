# Bindkeys

Daisy contains a lot of useful bindkeys for Cadence Virtuoso. Here they are all presented and categorized according to the tool where they work.

Be aware that not all bindkeys works out of the box. Your **PDKSPECIFIC** files has to define some thing.

To get a list of the bindkeys press **F12** in the CIW.

## CIW

| Modifier | Key(s) | Command |
| --- | --- | --- |
None<Btn3Down> Changed repeat command 
Ctrl<Key>W Close the window 
<Key>F12 Print bindkeys 
<Key>F11 Raise the LSW 
<Key>F10 Reload the bindkeys 
<Key>F9 Reload the whole tjabang. 
<Key>F8 Reload the layout functions. 
Alt<Key>End Open the library manager 
Alt<Key>Home Open the CIW 
Ctrl<Key>l | **NO COMMENT YET :( **

## Schematic

| Modifier | Key(s) | Command |
| --- | --- | --- |
Schematics      None<Btn3Down> Changed repeat command 
  Schematics          Ctrl<Key>W Close the window 
  Schematics            <Key>F12 Print bindkeys 
  Schematics            <Key>F11 Raise the LSW 
  Schematics            <Key>F10 Reload the bindkeys 
  Schematics             <Key>F9 Reload the whole tjabang. 
  Schematics             <Key>F8 Reload the layout functions. 
  Schematics         Alt<Key>End Open the library manager 
  Schematics        Alt<Key>Home Open the CIW 
  Schematics          Ctrl<Key>l NO COMMENT YET :( 
 Schematics           Alt<Key>s Add supply names to selected or all objects 
  Schematics      AltShift<Key>k Plot schematic to file 
  Schematics      AltShift<Key>j Plot schematic 
  Schematics             <Key>F5 Displays the netlist of the current session in the Emacs editor. 
  Schematics     CtrlShift<Key>q Add a sheet symbol 
  Schematics     CtrlShift<Key>d Add a global supply symbol from analogLib 
  Schematics     CtrlShift<Key>g Add a global ground symbol from analogLib 
  Schematics     CtrlShift<Key>e Add a current source from analogLib 
  Schematics     CtrlShift<Key>u Add a pulse source from analogLib 
  Schematics     CtrlShift<Key>s Add a sinusoidal source from analogLib 
  Schematics     CtrlShift<Key>v Add a voltage source from analogLib 
  Schematics         Shift<Key>c Add a capacitor from analogLib (Cadence 6) 
  Schematics     CtrlShift<Key>c Add a capacitor from analogLib 
  Schematics     CtrlShift<Key>l Add an inductor from analogLib 
  Schematics     CtrlShift<Key>r Add a resistor from analogLib 
  Schematics     CtrlShift<Key>t Add a terminator from basic lib 
  Schematics         Shift<Key>y Check schematics hiearchy prior to simulation. Also updates the CDF parameters. 
  Schematics             <Key>F7 Prints the hierarchy. 
  Schematics             <Key>F2 Return the ports of a component in a csv file and launching openoffice 
  Schematics      AltShift<Key>l Go through schematic hieararchy and find all cells that are circuit probes 
  Schematics              <Key>f Zoom to fit as in layout 
  Schematics         Shift<Key>z Zoom out as in layout 
  Schematics          Ctrl<Key>9 Remove all probes 
  Schematics              <Key>3 Toggles the annotation layer for pretty printing - requires however the LSW to be opened :(. 
  Schematics              <Key>4 Opens a web browser with the hyperlink found in a label/text box. 
  Schematics              <Key>2 Opens the main form for plotting results. 
  Schematics              <Key>1 Runs the simulation. 
  Schematics         Shift<Key>r NO COMMENT YET :( 
  Schematics          Ctrl<Key>5 Given simulation results, net voltages are printed. 
  Schematics          Ctrl<Key>4 Given simulation results, transistor violating a 1.6-V gate-to-drain/source limit are indicated 
  Schematics          Ctrl<Key>3 Given simulation results, the transistor operation regions are displayed in pop-up window 
  Schematics          Ctrl<Key>2 Given simulation results, the design variables are added to the schematic 
  Schematics          Ctrl<Key>1 Given simulation results, the transistor operation regions are displayed 
  Schematics          Ctrl<Key>0 Align objects to current grid 
  Schematics             <Key>F3 Opens the schematic and layout views of selected object 
  Schematics              <Key>, Prints the mult and finger of different instances of the schematic. 
  Schematics         Shift<Key>> Toggle the status of a text box to be important or not. 
  Schematics              <Key>. Updates the CDF parameters so that finger and multiplier are 1 without destroying callback functions. 
  Schematics          Ctrl<Key>b For STM065,Check if bulk of any NMOS is not connected to ground node in the selected schematic 

## Symbol

| Modifier | Key(s) | Command |
| --- | --- | --- |
|   | Btn3Down | Changed repeat command |
|                Ctrl | W | Close the window  |
|                  |F12 | Print bindkeys  |
|                 |F11 | Raise the LSW  |
|                |F10 | Reload the bindkeys  |
|                |F9 | Reload the whole tjabang.  |
|               |F8 | Reload the layout functions.  |
|      Alt | End | Open the library manager  |
|    Alt | Home | Open the CIW  |

Ctrl<Key>l NO COMMENT YET :(  |
Ctrl<Key>l NO COMMENT YET :(
AltShift<Key>j Plot symbol to file 
Shift<Key>z Zoom out in symbol 
Alt<Key>r Adds symbol text info 
Alt<Key>t Remove all properties from a symbol 
Alt<Key>a Add pin cdf information to symbol to be able to see sim results 
Ctrl<Key>0 Align objects to current grid 

## Layout

| Modifier | Key(s) | Command |
| --- | --- | --- |
      Layout       <Key>KP_Enter Highlight all calibre error results 
      Layout         <Key>KP_Add Delete all calibre error markers 
      Layout    <Key>KP_Subtract Zoom to next calibre error result 
      Layout    <Key>KP_Multiply Zoom to current calibre error result 
      Layout      <Key>KP_Divide Zoom to previous calibre error result 
      Layout      AltShift<Key>e Remove all the errors in the calibre drc error list 
      Layout      AltShift<Key>r Display a list of all calibre drc errors 
      Layout      None<Btn3Down> Changed repeat command 
      Layout          Ctrl<Key>W Close the window 
      Layout            <Key>F12 Print bindkeys 
      Layout            <Key>F11 Raise the LSW 
      Layout            <Key>F10 Reload the bindkeys 
      Layout             <Key>F9 Reload the whole tjabang.  |
      Layout             <Key>F8 Reload the layout functions.  |
      Layout         Alt<Key>End Open the library manager  |
      Layout        Alt<Key>Home Open the CIW  |
      Layout          Ctrl<Key>l NO COMMENT YET :(  |
   Layout          Ctrl<Key>l NO COMMENT YET :(  |
      Layout           Alt<Key>x Zoom to fit current edit-in-place object 
      Layout     CtrlShift<Key>k Remove all highlights.    |
      Layout          Ctrl<Key>k Create a  20-um circle  
      Layout           Alt<Key>k Create a ruler marker for marking object and finding after zoom-out 
      Layout           Alt<Key>f Zoom to selected set of objects 
      Layout          Ctrl<Key>d Deselect everything 
      Layout      AltShift<Key>x Print the current xy-position of the mouse pointer in the CIW 
      Layout      AltShift<Key>t Return information about the object 
      Layout      AltShift<Key>l Print all labels found in the layout hierarchy 
      Layout      AltShift<Key>a Display all layers 
      Layout      AltShift<Key>m Display metal and their corresponding lables and pins, only 
      Layout      AltShift<Key>b Toggle showing the true bounding box 
      Layout      AltShift<Key>n Toggle the net display 
      Layout      AltShift<Key>j Plot the layout window 
      Layout      AltShift<Key>p Toggle showing the instance name or master name 
      Layout          Ctrl<Key>m Create a multipart path 
      Layout  AltShift<Key>Right Move object 4x grid to right 
      Layout   AltShift<Key>Down Move object 4x grid to down 
      Layout     AltShift<Key>Up Move object 4x grid to up 
      Layout   AltShift<Key>Left Move object 4x grid to left 
      Layout  CtrlShift<Key>Down Shrink object 
      Layout    CtrlShift<Key>Up Grow object 
      Layout       Alt<Key>Right Move object 1x grid to right 
      Layout        Alt<Key>Down Move object 1x grid to down 
      Layout          Alt<Key>Up Move object 1x grid to up 
      Layout      AltShift<Key>A Reports the Area of the current cellview 
      Layout        Alt<Key>Left Move object 1x grid to left 
      Layout          Ctrl<Key>0 Align object to 1x grid 
      Layout          Ctrl<Key>9 Align object to 400x grid 
      Layout          Ctrl<Key>8 Align object to 200x grid 
      Layout          Ctrl<Key>7 Align object to 100x grid 
      Layout          Ctrl<Key>6 Align object to 20x grid 
      Layout          Ctrl<Key>5 Align object to 32x grid 
      Layout          Ctrl<Key>4 Align object to 16x grid 
      Layout          Ctrl<Key>3 Align object to 8x grid 
      Layout          Ctrl<Key>2 Align object to 4x grid 
      Layout          Ctrl<Key>1 Align object to 2x grid 
      Layout           Alt<Key>s Select two objects and swap their rotation and location with this key. 
      Layout                   g NO COMMENT YET :( 
      Layout          Ctrl<Key>b Creates an instance layer as a copy of existing boundary layer 
      Layout         Shift<Key>8 Transpose the position of the cells 
      Layout      AltShift<Key>7 Distribute the objects in the x- and y-direction to be square 
      Layout         Shift<Key>7 Distribute the objects in the x- and y-direction to be square 
      Layout         Shift<Key>6 Distribute the objects in the y-direction to be equidistant 
      Layout         Shift<Key>5 Distribute the objects in the x-direction to be equidistant 
      Layout         Shift<Key>4 Mirror objects in the y-direction 
      Layout         Shift<Key>3 Mirror objects in the x-direction 
      Layout         Shift<Key>2 Align objects in the y-direction to their average 
      Layout         Shift<Key>1 Align objects in the x-direction to their average 
      Layout              <Key>h Creates a pin out of a rect and label. 
      Layout           Alt<Key>l Adds a label to a pin 
      Layout         Shift<Key>> Fills an object with another object. 
      Layout              <Key>< Reports information on the selected objects. 
Layout             <Key>F3 Opens the schematic and layout views of selected object 

## Text

| Modifier | Key(s) | Command |
| --- | --- | --- |
        Text      None<Btn3Down> Changed repeat command |
        Text          Ctrl<Key>W Close the window 
        Text            <Key>F12 Print bindkeys 
        Text            <Key>F11 Raise the LSW 
        Text            <Key>F10 Reload the bindkeys 
        Text             <Key>F9 Reload the whole tjabang. 
        Text             <Key>F8 Reload the layout functions. 
        Text         Alt<Key>End Open the library manager 
        Text        Alt<Key>Home Open the CIW 
        Text          Ctrl<Key>l NO COMMENT YET :( 
  