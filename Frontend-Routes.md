# Frontend Routes
Component structure:  
* **`Root`**
  * `App`
    * `NavBar`
    * `[Main Component]`
    * `Footer`

`[Main Component]` =>  
* `/`
  * `Splash`
* `/login` 
  * `LoginForm`
* `/signup` 
  * `SignupForm`
* `/following` 
  * `ShowFollowing`
* `/:username` 
  * `UserProfile`
* `/:username/:boardName` 
  * `ShowBoard`
* `/pin/:pinId` 
  * `ShowPin`
* `/pin/new` 
  * `CreatePin`
* `/board/new` 
  * `CreateBoard`