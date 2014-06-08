MacGap exposes an object called `macgap` inside JavaScript. The methods exposed by this API are documented below:

Object | description
-------- | --------
[[App]] | application methods: quit, activate, hide, unhide, beep, bounce, open('url'), launch, setCustomUserAgent, systemIdleTime
[[Clipboard]] | copy, paste
[[Window]] | open, resize, getX, getY, move, toggleFullscreen, maximize, minimize, isMaximized
[[Path]] | application, resource, documents, library, home, temp
[[Dock]] | badge
[[Sound]] | play, playSystem
[[Growl]] | notify
[[Notice]] | notify
[[Fonts]] | availableFonts, availableFontFamilies, availableMembersOfFontFamily
[[Events]] | wake, sleep, appActivated
[[Menus]] | addItem, addSeparator, remove, setCallback, setKey, setTitle
[[User Defaults]] | getUserDefaultsKeys, getMyDefaults, setString, setInteger, setBool, setFloat, getString, getInteger, getBool, getFloat

## How-to's

* [[Add NSToolbar to MacGap application]]
* [[Setup a WebViewJavascriptBridge]]