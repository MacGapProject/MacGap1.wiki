Adding an NSToolbar to your MacGap application often makes it look more like a native application. Here’s how.

In your Xcode project, click on the `Window.xib` file to open Interface Builder. From the object library, find the _Toolbar_ item and drag it onto the main window.

![Adding toolbar to window](https://s3.amazonaws.com/s3.roaringapps.com/macgap/wiki-image/nstoolbar-screenshot1.png)

Your window should now show the default toolbar above where the WebView will render.

![Toolbar on window](https://s3.amazonaws.com/s3.roaringapps.com/macgap/wiki-image/nstoolbar-screenshot2.png)

Double click on the window’s toolbar to open the edit view, from which you can choose the items available in the toolbar, and which items are shown by default. You can drag & drop interface items from the object library in the same way as you did to install the toolbar itself.

![Toolbar edit view](https://s3.amazonaws.com/s3.roaringapps.com/macgap/wiki-image/nstoolbar-screenshot3.png)

Now to connect the elements in the toolbar to our application. There are a couple of ways this can be achieved; you can take advantage of the UserDefaults feature in MacGap, or if you’ve got more complex data to send, [setting up a WebViewJavascriptBridge is pretty easy](https://github.com/maccman/macgap/wiki/Setup-a-WebViewJavascriptBridge).

## Send toolbar actions using UserDefaults

todo.

## Send toolbar actions via WebViewJavascriptBridge

Once you’ve got the bridge [setup](https://github.com/maccman/macgap/wiki/Setup-a-WebViewJavascriptBridge), you can begin to send actions from the toolbar (such as button clicks, or the contents of a search field) to your application. The following examples assume the bridge is setup within the `ContentView` class.

#### Buttons

For a button, start off in the `ContentView.h` file, and add the following within the `@interface` definition:

```objective-c
- (IBAction) theButtonWasClicked:(id)sender;
```

Then, within the `ContentView.m` file, we can define the method that will handle the button click.

```objective-c
- (IBAction) theButtonWasClicked:(id)sender {    
    NSDictionary *sendData = @{
        @"messageType": @“theButtonWasClicked",
        @"messageData": @true
    };
    
    [self.bridge send:sendData];
}
```

Now, in Interface Builder for the `Window.xib` file, with the toolbar open, control-click on the button you’d like to bind an action to, and drag the connection over to the `ContentView` item as shown below.

![Binding toolbar element to action](https://s3.amazonaws.com/s3.roaringapps.com/macgap/wiki-image/nstoolbar-screenshot4.png)

From the actions menu, select the appropriate action. 

![Choosing an action](https://s3.amazonaws.com/s3.roaringapps.com/macgap/wiki-image/nstoolbar-screenshot5.png)

That’s it - your application’s javascript should now receive a message via the bridge every time that toolbar button is clicked.

#### Search fields

In addition to buttons, the toolbar is also a great place for a search field. We can use the same technique as above to send search text to the application. 

First off, declare the method in `ContentView.h`:

```objective-c
- (IBAction) searchTextDidChange:(id)sender;
```

And then define the method in `ContentView.m`:

```objective-c
- (IBAction) searchTextDidChange:(id)sender {
    NSString *searchQuery = [sender stringValue];
    
    NSDictionary *sendData = @{
        @"messageType": @"search",
        @"messageData": searchQuery
    };
    
    [self.bridge send:sendData];
}
```

The only real difference to the buttons above is that we need to get the current value of the search field and send that via the bridge.

In Interface Builder, when binding the search field to the method, make sure you click twice on the search field so that you are binding the search field itself, and not the toolbar item. Alternatively, you can create the binding from the `selector` sent action in the Utilities pane as shown below:

![Binding from the utilities pane](https://s3.amazonaws.com/s3.roaringapps.com/macgap/wiki-image/nstoolbar-screenshot6.png)

## That's it

The final result is an application with a working toolbar that can barely be distinguished from a native app.

![MacGap application with toolbar](https://s3.amazonaws.com/s3.roaringapps.com/macgap/wiki-image/nstoolbar-screenshot7.png)