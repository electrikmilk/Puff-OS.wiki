| Property 	| Type 	| Description 	|
|---	|---	|---	|
| name 	| String 	| The preferred name of your application, this can differ from the name of your app directory and will be used as the default window title. 	|
| version 	| String 	| The version number of your application (e.g. 1.0.0) 	|
| about 	| String 	| The description of your application. This is used in the built-in about view for your application. 	|
| import 	| Array 	| This is used to import APIs into your application. 	|
| applet 	| Array 	| This is used to describe how your applet should look and behave. 	|
| include 	| Array 	| Alternative JS or CSS files in your application folder to embed in your application. 	|
| index 	| String 	| Set your app's index filename. HTML and PHP files only. 	|
| inline 	| Boolean 	| Whether or not to print out the contents of your index file or embed it. This property is in beta and will only benefit certain types of apps. 	|
| service 	| Boolean 	| Whether or not your app should behave as a service. This means your app does not have an app menu and does not show up in the applications list, or get added to the toolbar. This also removes the minimize button from your app's window, as there would be no way to bring the window back. 	|
| min 	| Boolean 	| Whether or not to include the minimize button on your app's window. 	|
| title 	| String 	| Set the default Window title. 	|