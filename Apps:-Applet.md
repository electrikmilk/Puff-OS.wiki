* Create an `/applet/` directory in your app directory.
* Create an `index.html` and `index.js` file to that directory.

## [`manifest.json`](https://github.com/electrikmilk/Puff-OS/wiki/Apps:-manifest.json)
* Add `"applet"` to the `"import"` property
* Add `"applet"` property with a dictionary as a value

```json
{
  "name": "Your App",
  "version": "1.0.0",
  "about": "Description",
  "import": [
    "applet"
  ],
  "applet": {}
}
```

You can create two types of applets. By default, your applet is inline. This means the contents of your applet are displayed directly in the menu bar. A good example of an inline applet is the applet of the Process Manager app.

The second type is popup. This means you add an icon to be added to the menubar and your applet is embedded in a popup. A good example of a popup applet is the Sound or Network applet.

Both have width and height properties you set under the `"applet"` property:

```json
{
  "name": "Your App",
  "version": "1.0.0",
  "about": "Description",
  "import": [
    "applet"
  ],
  "applet": {
    "width": "400px",
    "height": "150px"
  }
}
```

## Popup Applet

Place your PNG icon in the `/applet/` folder. To specify the icon, add it your apps [`manifest.json`](https://github.com/electrikmilk/Puff-OS/wiki/Apps:-manifest.json), under the `"applet"` property. Add a `"icon"` property and specify the name of the icon file.

```json
{
  "name": "Your App",
  "version": "1.0.0",
  "about": "Description",
  "import": [
    "applet"
  ],
  "applet": {
    "icon": "applet_icon.png",
    "type": "popup",
    "width": "400px",
    "height": "150px"
  }
}
```