# Bindkeys

Daisy contains a lot of useful bindkeys for Cadence Virtuoso. Here they are all presented and categorized according to the tool where they work.

Be aware that not all bindkeys works out of the box. Your **PDKSPECIFIC** files has to define some thing.

To get a list of the bindkeys press **F12** in the CIW.

## CIW

| Modifier | Key(s) | Command |
| --- | --- | --- |
| | Btn3Down | Changed repeat command |
| Ctrl | W | Close the window |
| | F12 | Print bindkeys |
| | F11 | Raise the LSW |
| | F10 | Reload the bindkeys |
| | F9 | Reload the whole tjabang. |
| | F8 | Reload the layout functions. |
| Alt | End | Open the library manager |
| Alt | Home | Open the CIW |
| Ctrl | l | **NO COMMENT YET :(** |

## Schematic

| Modifier | Key(s) | Command |
| --- | --- | --- |
| | Btn3Down | Changed repeat command |
| Ctrl | W | Close the window  |
|        | F12 | Print bindkeys  |
|        | F11 | Raise the LSW  |
|        | F10 | Reload the bindkeys  |
|         | F9 | Reload the whole tjabang.  |
|         | F8 | Reload the layout functions.  |
|    Alt  | End | Open the library manager  |
|   Alt  | Home | Open the CIW  |
|     Ctrl  | l | **NO COMMENT YET :(** |
| Alt |  s | Add supply names to selected or all objects  |
| AltShift  | k | Plot schematic to file  |
| AltShift  | j | Plot schematic  |
|         | F5 | Displays the netlist of the current session in the Emacs editor. | 
|CtrlShift  | q | Add a sheet symbol  |
|CtrlShift  | d | Add a global supply symbol from analogLib  |
|CtrlShift  | g | Add a global ground symbol from analogLib  |
|CtrlShift  | e | Add a current source from analogLib  |
|CtrlShift  | u | Add a pulse source from analogLib  |
|CtrlShift  | s | Add a sinusoidal source from analogLib  |
|CtrlShift  | v | Add a voltage source from analogLib  |
|    Shift  | c | Add a capacitor from analogLib (Cadence 6)  |
|CtrlShift  | c | Add a capacitor from analogLib  |
|CtrlShift  | l | Add an inductor from analogLib  |
|CtrlShift  | r | Add a resistor from analogLib  |
|CtrlShift  | t | Add a terminator from basic lib  |
|    Shift  | y | Check schematics hiearchy prior to simulation. Also updates the CDF parameters.  |
|      |     F7 | Prints the hierarchy.  |
|      |     F2 | Return the ports of a component in a csv file and launching openoffice  |
| AltShift |  l | Go through schematic hieararchy and find all cells that are circuit probes  |
|         | f | Zoom to fit as in layout  |
|    Shift | z | Zoom out as in layout  |
|     Ctrl | 9 | Remove all probes  |
|          | 3 | Toggles the annotation layer for pretty printing - requires however the LSW to be opened :(.  |
|       |    4 | Opens a web browser with the hyperlink found in a label/text box.  |
|       |    2 | Opens the main form for plotting results.  |
|       |    1 | Runs the simulation.  |
|    Shift | r | **NO COMMENT YET :(** |
|     Ctrl | 5 | Given simulation results, net voltages are printed.  |
|     Ctrl | 4 | Given simulation results, transistor violating a 1.6-V | gate-to-drain/source limit are indicated  |
|     Ctrl | 3 | Given simulation results,  the transistor operation regions are displayed in pop-up window  |
|     Ctrl | 2 | Given simulation results, the design variables are added to the schematic  |
|     Ctrl | 1 | Given simulation results, the transistor operation regions are displayed  |
|     Ctrl | 0 | Align objects to current grid  |
|         |  F3 | Opens the schematic and layout views of selected object  |
|          | , | Prints the mult and finger of different instances of the schematic.  |
|    Shift |  > | Toggle the status of a text box to be important or not.  |
|          |  . | Updates the CDF parameters so that finger and multiplier are 1  without destroying callback functions.  |
|     Ctrl |  b | For STM065,Check if bulk of any NMOS is not connected to ground node in the selected schematic  |

## Symbol

| Modifier | Key(s) | Command |
| --- | --- | --- |
|   | Btn3Down | Changed repeat command |
|  Ctrl | W | Close the window  |
| | F12 | Print bindkeys  |
| | F11 | Raise the LSW  |
| | F10 | Reload the bindkeys  |
| | F9 | Reload the whole tjabang.  |
| | F8 | Reload the layout functions.  |
| Alt | End | Open the library manager  |
| Alt | Home | Open the CIW  |
| Ctrl | l  |  **NO COMMENT YET :(**  |
| AltShift | j  |  Plot symbol to file  |
| Shift | z |  Zoom out in symbol  |
| Alt | r |  Adds symbol text info  |
| Alt | t |  Remove all properties from a symbol  |
| Alt | a |  Add pin cdf information to symbol to be able to see sim results  |
| Ctrl | 0 |  Align objects to current grid  |

## Layout

| Modifier | Key(s) | Command |
| --- | --- | --- |
| | KP_Enter | Highlight all calibre error results  |
| | KP_Add | Delete all calibre error markers  |
| | KP_Subtract | Zoom to next calibre error result  |
| | KP_Multiply | Zoom to current calibre error result  |
| | KP_Divide | Zoom to previous calibre error result  |
|   AltShift |   e | Remove all the errors in the calibre drc error list  |
|   AltShift |   r | Display a list of all calibre drc errors  |
|   None | Btn3Down | Changed repeat command  |
|       Ctrl |   W | Close the window  |
|         |  F12 | Print bindkeys  |
|    |      F11 | Raise the LSW  |
|     |     F10 | Reload the bindkeys  |
|     |    F9 | Reload the whole tjabang.  |
|    |   F8 | Reload the layout functions.  |
|      Alt | End | Open the library manager  |
|     Alt | Home | Open the CIW  |
|       Ctrl | l | **NO COMMENT YET :(**  |
|       Ctrl | l | **NO COMMENT YET :(**  |
|        Alt | x | Zoom to fit current edit-in-place object 
|  CtrlShift | k | Remove all highlights.    |
|       Ctrl | k | Create a  20-um circle   |
|        Alt | k | Create a ruler marker for marking object and finding after zoom-out  |
|        Alt | f | Zoom to selected set of objects  |
|       Ctrl | d | Deselect everything  |
|   AltShift | x | Print the current xy-position of the mouse pointer in the CIW  |
|   AltShift | t | Return information about the object  |
|   AltShift | l | Print all labels found in the layout hierarchy  |
|   AltShift | a | Display all layers  |
|   AltShift | m | Display metal and their corresponding lables and pins, only  |
|   AltShift | b | Toggle showing the true bounding box  |
|   AltShift | n | Toggle the net display  |
|   AltShift | j | Plot the layout window  |
|   AltShift | p | Toggle showing the instance name or master name  |
|       Ctrl | m | Create a multipart path  |
|  AltShift | Right | Move object 4x grid to right  |
| AltShift | Down | Move object 4x grid to down  |
|  AltShift | Up | Move object 4x grid to up  |
| AltShift | Left | Move object 4x grid to left  |
| CtrlShift | Down | Shrink object  |
| CtrlShift | Up | Grow object  |
|    Alt | Right | Move object 1x grid to right  |
|     Alt | Down | Move object 1x grid to down  |
|       Alt | Up | Move object 1x grid to up  |
|   AltShift | A | Reports the Area of the current cellview  |
|     Alt | Left | Move object 1x grid to left  |
|       Ctrl | 0 | Align object to 1x grid  |
|       Ctrl | 9 | Align object to 400x grid  |
|       Ctrl | 8 | Align object to 200x grid  |
|       Ctrl | 7 | Align object to 100x grid  |
|       Ctrl | 6 | Align object to 20x grid  |
|       Ctrl | 5 | Align object to 32x grid  |
|       Ctrl | 4 | Align object to 16x grid  |
|       Ctrl | 3 | Align object to 8x grid  |
|       Ctrl | 2 | Align object to 4x grid  |
|       Ctrl | 1 | Align object to 2x grid  |
|        Alt | s | Select two objects and swap their rotation and location with this key.  |
|            | g | **NO COMMENT YET :(**  |
|       Ctrl | b | Creates an instance layer as a copy of existing boundary layer  |
|      Shift | 8 | Transpose the position of the cells  |
|   AltShift | 7 | Distribute the objects in the x- and y-direction to be square  |
|      Shift | 7 | Distribute the objects in the x- and y-direction to be square  |
|      Shift | 6 | Distribute the objects in the y-direction to be equidistant  |
|      Shift | 5 | Distribute the objects in the x-direction to be equidistant  |
|      Shift | 4 | Mirror objects in the y-direction  |
|      Shift | 3 | Mirror objects in the x-direction  |
|      Shift | 2 | Align objects in the y-direction to their average  |
|      Shift | 1 | Align objects in the x-direction to their average  |
|            | h | Creates a pin out of a rect and label.  |
|        Alt | l | Adds a label to a pin.  |
|      Shift | > | Fills an object with another object.  |
|            | < | Reports information on the selected objects.  |
| | F3 | Opens the schematic and layout views of selected object  |

## Text

| Modifier | Key(s) | Command |
| --- | --- | --- |
| None | Btn3Down | Changed repeat command |
|     Ctrl | W | Close the window  |
|        | F12 | Print bindkeys  |
|        | F11 | Raise the LSW  |
|        | F10 | Reload the bindkeys  |
|         | F9 | Reload the whole tjabang.  |
|         | F8 | Reload the layout functions.  |
|    Alt | End | Open the library manager  |
|   Alt | Home | Open the CIW  |
|     Ctrl | l | NO COMMENT YET :(  |
  