The timer module is a customizable turn timer. 
## Customization
A timer for a game is built out of a series of turns. Each turn, of which there can be multiple types (e.g., Normal and Lunch), is built up of phases, each with a specific name and length in minutes. Phases can also be designated as minor, which hides them from the phase list in the main view of the timer (saving space). Turns are then stacked together to build the timer for the whole game.

The timer is run simultaneously on the server and in the client browser. This allows for timers to remain synchronised across devices (through periodic synchronisation checks), but also allows for internet connectivity to stutter without affecting the timer. 

### Styling (to be implemented soon)
The main timer view can be styled in the Custom CSS input in the dashboard preferences using the following selectors:
* `.cturn` - the text showing the current turn
* `.cphase` - the text showing the current phase
* `#timer_phases` - the list of fonts

## Controls
There are five controls for the timer at the top of the administration panel:
* Start/Stop - hard start or stop the timer at the start or end of the day. Stopping will reset the timer
* Pause/Unpause - temporarily pause the timer, restarting from the same time
* Skip to Next Phase - skip ahead to the beginning of the next phase
* Reset to Start - reset the timer to the very beginning of the day, largely equivalent to stopping and starting
* Reset to Current Phase - reset the timer to the start of the current phase

## Known issues
* If the list of phases is empty (i.e. the last one is deleted), the timer editor may break or show odd behaviours.