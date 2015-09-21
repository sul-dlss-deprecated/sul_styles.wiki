## Placement

Login/Logout is the left-most link in the right side of the top nav.
* Login
* app-specific links
* Feedback

![](https://cloud.githubusercontent.com/assets/6945691/10000704/b944e014-6052-11e5-8d9e-f5eb3bd9a8ef.jpg)

![](https://cloud.githubusercontent.com/assets/6945691/10000705/b9479570-6052-11e5-9277-2551d7790c63.jpg)

## Wording

* For webauthed sites, use Login and Logout (to match WebLogin)
* Sites with independent auth can use Sign in / Sign up / Sign out
* Sentence case

![](https://cloud.githubusercontent.com/assets/6945691/10000710/b95bbdb6-6052-11e5-8782-90b5dfcf4221.jpg)

## Logged-in state

* Replace the Login link with "Login ID: Logout" 
* Show the actual login ID
  * if it's a SUNet login, show SUNet ID (not email)
  * if it's a custom login, show complete login ID (which might include @gmail.com, etc.)

![](https://cloud.githubusercontent.com/assets/6945691/10000708/b9502f6e-6052-11e5-987a-3e236160c8df.jpg)

![](https://cloud.githubusercontent.com/assets/6945691/10000709/b9512ac2-6052-11e5-8c45-27fcb2855d1f.jpg)

![](https://cloud.githubusercontent.com/assets/6945691/10000707/b94aca56-6052-11e5-8dba-00c82871fa1b.jpg)

## User menu
* If there are no sublinks related to being logged in, show the ID + Logout as a single link
* If there are sublinks, add a dropdown menu to the ID
* Complete ID + caret is clickable
* Logout (or Sign out) is the last item in the dropdown.

![](https://cloud.githubusercontent.com/assets/6945691/10000706/b94a781c-6052-11e5-9003-60e9c3378997.jpg)