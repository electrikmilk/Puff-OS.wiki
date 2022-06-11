This is where the magic happens. Access the APIs available to your app: Window and App. Plus optional APIs: Menu and Applet.

The `app` variable provides access to the [Process](https://github.com/electrikmilk/Puff-OS/wiki/Process-class) created for your app by the system. Attributes only available to your app are `name` and `path`.

## `Window` object
* `show()`
* `hide()`
* `close()`
* `minimize()`
* `title(string: title)` - Set window title. This will be shown as: "App – `{title}`"
* `get(string: key)` - Access parameters passed to your app. Not available until your app is ready. Use `App.onReady` below to access this method properly.
   * `Window.dialog`
      * `hide()`
      * `status(string: title, string: message)`
      * `message(string: title, string: message, callback)`
      * `ask(string: title, string: message, callback)`
      * `input(string: title, string: message, callback(input) )`

## `App` object
* `onReady(callback)` - Set a callback function to call when your app has fully loaded.

## `Applet` object

`"applet"` must be included in the value of the `"import"` property in your apps [`manifest.json`](https://github.com/electrikmilk/Puff-OS/wiki/Apps:-manifest.json) file.

The `applet` variable provides access to the [Process](https://github.com/electrikmilk/Puff-OS/wiki/Process-class) created for your applet by the system.

* `reload()` - Reload your applet.
* `kill()` - Remove your applet from the menubar.

## `Menu` class
`"menu"` must be included in the value of the `"import"` property in your apps [`manifest.json`](https://github.com/electrikmilk/Puff-OS/wiki/Apps:-manifest.json) file.
Create a new Menu instance using `new Menu()` and assign it to a variable. Assign it a label and an index among your other menus. For example:
```javascript
let myMenu = new Menu('Example', 3);
```

There are default menus added to your application by default: File, Edit, Window, and Help. Add to these existing menus using the convention _name_**Menu**. These menus are already defined and your application is given access to them. For example:
```javascript
fileMenu.add('Custom File Menu Item', function () {
    // do something!
});
```

Add a divider using the `divider()` method. For example:
```javascript
myMenu.add('My Menu Item', function () {
    // do something!
});
myMenu.divider();
myMenu.add('My Menu Item: Electric Boogaloo', function () {
    // do something!
});
```

If you would like to clear a menu of all of its items, for instance, if you wanted to add your own custom items to a default menu, use the `clear()` method.

Finally, remove a menu entirely using the `remove()` method.