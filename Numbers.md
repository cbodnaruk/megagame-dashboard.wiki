The numbers module allows for the live display of numbers with headings. It was initially implemented to display the "national statistics" in _[The Generalissimo is Dead](https://oneeyedgames.itch.io/thegeneralissimoisdead)_. I assume there will be other applications. The numbers automatically update once per minute, and can be manually updated by refreshing the main view page. Numbers are not saved persistently, unlike timers and newsfeed posts. They are liable to be wiped when the server is updated with bugfixes or new features (though this is not necessarily going to happen).

# Customization
The numbers module has one global setting in the dashboard preferences, toggling whether or not the main view shows the difference between the current value of a number and the previous one. There are four other customization options (aside from the number value itself) that can be modified per number:
* Name - the heading over the number
* Colour - the colour of the text and bounding box of the number, selected through a colour picker in the bottom left of the number editor
* Wiggle - this randomly changes the number up or down by 2 on each refresh. This can add some realism to a stock ticker or some value that would in real life change slightly over time
* Separator group - the number on the bottom right represents the number's separator group. Each number in the same group will appear together, with a gap between sets of numbers.

## Styling (to be implemented)
The main numbers view can be styled in the Custom CSS input in the dashboard preferences using the following selectors:
* `.number_name` - the text of each number block's name. Colour values here will be overridden by a number's selected colour.
* `.number_value` - the number values. Colour values here will be overridden by a number's selected colour.
* `.number` - other styling for each number block. Could be used to modify borders etc. Colour values here will be overridden by a number's selected colour.