# frontend routes

Our components are organized as follows:

* `Root`
  * `App`
      * `NavBar`
      * (main component goes here)
      * Following

The following routes, defined in App, will render components between Navbar and Following.

* `/signup`
  * `SignUp`

* `/login`
  * `SignIn`

* `/home`
  * `Home`

* `/users/:username`
  * `Profile`

* `/users/:username/edit`
  * `EditProfile`

* `/users/:username/follow`
  * `Follows`

 * `/tweets/:tweetID"`
   * `Tweet`

* `/compose/tweet`
  * `CreateTweet`