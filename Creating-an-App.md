Creating an App for Puff OS is fairly simple, but there are some caveats. This covers the basics of creating an application, linking to other pages that go into more detail about each part of an application.

### App Directories

Create a directory in the [`/apps/`](https://github.com/electrikmilk/Puff-OS/tree/main/apps) directory at the project's root. Every app directory must end in `.ap`, spaces are allowed, but refrain from using special characters.

### The Trifecta

Create the following files in your app directory.

* [`index.html`](https://github.com/electrikmilk/Puff-OS/wiki/Apps:-index-page)
* [`index.js`](https://github.com/electrikmilk/Puff-OS/wiki/Apps:-index.js)
* `index.css`

### Describe your app

To help the system understand how your app should behave, create a [`manifest.json`](https://github.com/electrikmilk/Puff-OS/wiki/Apps:-manifest.json) file. This file must always contain **valid** JSON.

### Icons
Create an `/icon/` directory in your application directory. Create a 512x512px icon for your application and name it `512.png`, then create smaller versions of that icon, all with a similar naming convention:
* `16.png` - `16x16px`
* `32.png` - `32x32px`
* `64.png` - `64x64px`
* `128.png` - `128x128px`