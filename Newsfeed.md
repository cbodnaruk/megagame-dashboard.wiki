The newsfeed module provides a live (once/minute) updating text feed for announcements or media teams. The customization options outside of styling are limited for the newsfeed module.
## Behaviour
The main newsfeed view automatically updates once a minute, loading any new posts. Posts can be edited or deleted from the administration panel. Edited posts are permanently changed, but deleted posts are still stored in the server database and are theoretically able to be retrieved (manually by someone with access to the server console). The newsfeed administration panel tries to automatically refresh after a new post is made, but might do so before the post is saved in the database. As such, it is possible that a post will disappear when posting, but reappear upon refreshing the page manually. Try this before posting twice.

## Styling (to be implemented soon)
The main newsfeed view can be styled in the Custom CSS input in the dashboard preferences using the following selectors:
* `.text` - the text of the posts
* `.time` - the timestamp below the post
* `#nflogo` - the logo above the newsfeed (the URL for this can be set in the Dashboard Preferences)

## Media panel
There is a media-dedicated control panel available at `megagame.space/[your_dash_id]/media`. This control panel has the same controls as the administration panel (posting, editing, deleting) but does not show the controls for any other modules, or the dashboard preferences.