# UI manager service

## Controls:
* drag and drop
  * prevent scroll on drag
  * provide closer targets that are not obscured by fingers
    * maybe use side targets
    * or move targets closer to letter tray
* tap to place
  * tap/touch/click element to highlight
  * tap/touch/click destination to place
  * tap/touch/click on letter to return to starting pos

* shift function
  * put buttons for specific targets on left or right side
  * holding down target buttons modify click behavior when clicking on a letter
  * could put targets for every good letter pos, one for bad, and none for exclude
  * tap/touch/click with modifer active places letter in appropriate square

* keyboard
  * take keyboard inputs, including mobile keyboards
  * letter press toggles letter
  * place letter with one or more of the following options:
    * use tab to rotate between trays 
    * or modifier keys direct position (1,2,3,4,5,shift)
  * pressing placed letter key toggles back to starting pos
  
* joystick/touchpad (ios spacebar)
  * when touching letter, project letter tile as cursor that is controlled by distance and direction from starting point
  * when touch starts, position invisible element to capture touch position to calculate distance and angle from origin
  * moving element over tray highlights tray same as drag and drop
  * releasing on target places letter in tray
  * releasing outside either 
    * excludes letter 
    * or maybe have it do nothing and keep tap/click/touch for exclusion

* gestures
  * look into https://github.com/zingchart/zingtouch
  * multi finger interactions to do certain actions
    * one finger to exclude
    * two to place
      * rotate to "turn a dial" rotating through tray targets
  * swiping for interactions
    * tap/touch letter to select/highlight
    * perform gesture to place
      * swipe right or left to rotate through tray targets
      * swipe up to put in tray
      * swipe down to exclude letter
    * second tap/touch anywhere toggles highlight if no swipe occurs

* character recognition?
  * using Touch or Mouse events, track when touch/mouse begins and ends
  * make multiple matrixes of touch squares, of varying fidelity (determine needed fidelities later)
  * cover specific space intended to capture writing (a square with a border for instance)
  * translate touch square interactions captured to matrix data and find possible matches by score
  * use lowest fidelity first to reduce search set, then move finer
  * determine timeout needed to allow for multiple connected strokes
  * identify any other special characters or shapes to recognize

## Info:
 * word
 * letter
 * favorited words

 # Design

 * UI components will share a base interface for providing I/O to affect letters
  * Use either derived state or events to drive changes
  * Will be primarily focused around letter data and changes
  * All properties and methods will be for purpose of communicating with the control service
  * Control service will then be a proxy for data that will be used to drive letter data
 * use adapters in cases where the interface doesn't translate 1:1 to the data manipulation
 * Component types will have a base model that can be built upon but won't change interface
 * Behavior components will directly communicate with Control service, providing actions to recieve state
 * Component list:
  * keyboard - houses letter tiles in starting position, arranges letters with CSS grid and data sets
    tiles are duplicated when placed and do not leave keyboard as to mirror and represent the letter states
  * tile - houses letter, provides interaction behaviors through child components
  * tile/behavior - wrapper component that yields interaction api and data to interface with control service
  * tray - receives letter tiles and provides data for letter data manipulation when changing state
  * tray/behavior - wrapper component that yields interaction api and data to interface with control service