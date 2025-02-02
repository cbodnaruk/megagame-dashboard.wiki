Welcome to the megagame dashboard wiki! This wiki has user guides and documentation for both [megagame.space](https://megagame.space) and self-hosted copies of the app. The website has been used for running games in now in Melbourne, Sydney, and Canberra. Some screenshots from the site and photos of it in action can be found in the [[Gallery]].


## General Setup
### Dashboards
Megagame dashboards are identified by dashboard IDs, which start with `d` (for dashboard, of course). Each dashboard has two main pages, the main view and the administration panel. The main view can be put up on a projector or main screen, or accessed directly by players. The administration panel, accessed either by the button on the main view or by navigating directly to `megagame.space/[your_dash_id]/admin` allows for the live control of modules as well as the initial setup for your game.

### Setting up a dashboard
The organisation admin panel at [megagame.space/org](https://megagame.space/org) allows you to manage your organisations dashboards and uploaded files (for logos and audio cues etc). Creating a new dashboard is straightforward, and then setup can be completed in that new dashboard's admin panel. To register a new organisation contact Carl on Discord or at [hello@megagame.space](mailto:hello@megagame.space).

## Dashboard Preferences
Dashboard preferences affect the overall look and customization of the dashboard, such as the tab title, heading, subheading and logo. 

The option to turn off the administration panel button in the main view is useful to ensure that players do not accidentally open the administration panel and cause problems. There is (at this stage) no password protection on the administration panel, and players are trusted to cooperate.

The option to turn off the header in the main view is useful for embedding the dashboard as an iframe in another webpage if necessary.

### Slots
There are two slots available for visible modules (i.e. modules such as Audio do not take up a slot). This is largely due to space limitations - any more information looks cluttered, especially on a screen across a room. This might change in future (e.g. having multiple views on different screens).

### Styling 
[[Custom Styling]] can be applied using the `css` input box in the [Dashboard Preferences](#dashboard-preferences). Details on specific selectors can be found on the pages for each module in this wiki.

## Modules
There are currently five modules available:
* [[Timer]] - a customizable turn timer
* [[Newsfeed]] - a live newsfeed for announcements or media teams
* [[Numbers]] - live updating number or statistic displays
* [[Audio]] - audio cues for phase/turn changes
* [[Subtimer]] - short, unsynced countdown timer

