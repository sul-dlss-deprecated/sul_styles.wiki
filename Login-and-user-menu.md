## Placement

Login/Logout is the left-most link in the right side of the top nav.
* Login
* app-specific links
* Feedback

## Wording

* For webauthed sites, use Login and Logout (to match WebLogin)
* Sites with independent auth can use Sign in / Sign up / Sign out
* Sentence case

## Logged-in state

* Replace the Login link with "Login ID: Logout" 
* Show the actual login ID
  * if it's a SUNet login, show SUNet ID (not email)
  * if it's a custom login, show complete login ID (which might include @gmail.com, etc.)

## User menu
* If there are no sublinks related to being logged in, show the ID + Logout as a single link
* If there are sublinks, add a dropdown menu to the ID
* Complete ID + caret is clickable
* Logout (or Sign out) is the last item in the dropdown.