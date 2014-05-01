The MacGap project aims to provide HTML/JS/CSS developers an Xcode project for developing Native OSX Apps that run in OSX's WebView and take advantage of WebKit technologies.

The project exposes a JavaScript API for OS X integration, such as displaying native OS 9 notifications. The MacGap project is extremely lightweight and nimble; a blank application is about 980KB.

### Features:
* tiny compiled app sizes
* Mac App Store compatible
* access to many Mac OS X-specific features

## For JavaScript developers.

[API reference and how-to's](https://github.com/maccman/macgap/wiki/API-Reference)

[Roadmap](https://github.com/maccman/macgap/wiki/Roadmap)

## [Offline Patterns](https://github.com/maccman/macgap/wiki/Offline-Patterns)

### Attributes

MacGap was forked/ported from Phonegap-mac. It's under the same license (MIT).

### Custom Build

To build, make sure you have installed the latest Mac OSX Core Library. Download at [http://developer.apple.com/](http://developer.apple.com/).

Just clone the repository and build in Xcode. The file `public/index.html` is loaded on startup.

### Switching on Developer Tools

You can switch them on by running the following on the command line. After this you should be able to right-click the window, as in Safari.

`settings write com.MacGap developer 1`

## Do you have Objective-C skills

Got some Objective-C skills? [Help us improve MacGap]()