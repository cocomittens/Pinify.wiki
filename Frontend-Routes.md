# Frontend Routes
Component structure:  
* **`Root`**
  * App
    * NavBar
    * [Main Component]
    * Footer

[Main Component] =>  
* `/`
  * home page with discover feed
* `/login` 
  * log in page
* `/signup` 
  * sign up page
* `/following` 
  * feed of followed users
* `/users/:username` 
  * user show page
* `/users/:username/:boardName` 
  * board show page
* `/pin/:pinId` 
  * pin show page
* `/pin/new` 
  * create pin page on homepage
* `/users/:username/pin/new` 
  * create pin page on own profile
* `/users/:username/board/new` 
  * create board page on own profile