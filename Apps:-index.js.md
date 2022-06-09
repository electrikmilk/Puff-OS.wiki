This is where the magic happens. Access app APIs here like Window, Menu, App, and Import.

`Window` object
* `show()`
* `hide()`
* `close()`
* `minimize()`
* `title(string: title)` - Set window title. Format: "App – {title}"
* `get(string: key)` - Access parameters passed to your app. Not available until app is ready. Use App.onReady to access this method properly.
   * `Window.dialog`
      * `message(string: message)`
      * `message(string: message)`
      * `message(string: message)`
      * `message(string: message)`
      * `message(string: message)`
      * `message(string: message)`
      * `message(string: message)`
      * `message(string: message)`

`App` object
* `onReady(callback)` - Set a callback function to call when your app has fully loaded.
