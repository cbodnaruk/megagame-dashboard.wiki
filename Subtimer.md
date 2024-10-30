The Subtimer module is a shorter, unsynced version of the [[Timer]] module. It has a single countdown timer started manually (independently of the main timer). It was originally developed for the two minute jump mechanic in [So Say We All](https://sydneymegagamers.com/so-say-we-all/) by Justin Delaney and James Archer.
### Unsynced
At this stage, the Subtimer is run only in the browser and does not speak to the server. This means that it is only run in the browser where it is started, and will not be synchronised across devices like the Timer.
## Customization
There are four main points of customization for the Subtimer. These settings are edited via the Admin Settings panel rather than in module's main screen. 
* The Start Button Text
* The Duration of the Subtimer
* If the Subtimer is Pass/Fail (see below)
* The Audio cue(s) to play at the end of the Subtimer

### Pass/Fail
The Subtimer can be set to have two resolutions, a pass and a fail, or just a "timeout" resolution. Checking the Pass/Fail box in the Subtimer settings will change the control below the Subtimer to a Pass and a Fail button (text customizable in future), and allow for two different audio cues. The timer will Fail on a timeout.

### Styling (to be implemented soon)
The Subtimer can be styled in the Custom CSS input in the dashboard preferences using the following selectors:
* `#subtimer_start_button` - the start button, covers the shape, color, and size of the button, and the font of any text
* `#subtimer_view` - the text of the Subtimer while running, including both the time and the heading text
* `#subtimer_time` - just the time of the Subtimer, differentiated from the heading text
