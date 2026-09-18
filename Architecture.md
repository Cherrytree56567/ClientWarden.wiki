# Architecture
Architecture is a very important part of designing an app as it determines how easy and future proof your app will be as you keep developing it. Clientwarden is currently on its second re-architecturing as the old architecture promoted a god class which owned everything. This doc will outline how Clientwarden is structured.

## Codebase Architecture
Clientwarden has a multi-platform Vault library and a platform-specific UI application. Most UI frameworks aren't built in C++, like Kotlin Compose or Swift UI or Flutter. Due to this, the UI needs a simple way to access the Vault library without having to intertwine both parts. The easiest way to do this, is to have a callback on the UI application and a bunch of simple functions in a separate `UI Bridge` that can be used to set the callback. On MacOS, the UI Bridge creates a bunch of functions which sets a specific callback func. All these callback func setters are then called in a simple `setupCallbacks` func which is then called from the UI.

The UIBridge also allows the Vault to communicate with the UI without having to hardcode some platform-specific code. This is useful when the Vault needs the UI to lock to prevent polling a locked Vault.

Furthermore, the Storage and Clipboard classes are also platform-specific since application configs are usually stored in different places on different platforms. For example, Windows stores application data in `AppData` while MacOS Stores it in `Application Support` while linux stores it in `~/.config`. Clipboard API's are also different on different platforms. For Example, Windows uses a WinRT clipboard system while MacOS uses an `NSPasteBoard` system. While the Keychain is an integral part of the Vault, it is not included with Clientwarden, but instead as a separate dependency library because it was originally a separate library which isnt being supported right now. Keychain also has platform-specific implementations.

## Vault Architecture
Currently the Vault is somewhat a God Class due to the increasing number of features that need to be added. This will be fixed in the next update. The Vault utilises an Instance model and is currently intended to be used *once*. The Vault holds some core funcs like `Login` and `Unlock` and their 2FA counterparts as well as a `Lock` and `LogOut`. Currently, the Vault has a huge func that is used to Sync the Vault from Online to Offline and vice-versa. However this is a function that has an increasing amount of complexity and should be split up. Splitting the Vault up not only makes it easier to implement and future proof it, but also makes it easier to test. The Vault also contains a bunch of settings related funcs which are used in the UI Settings app via a UI Bridge. The Vault Class also contains some factory methods to get a GenericItem or a specific Item Type Builder as well as some AutoFill func helpers, The Vault also contains a bunch of funcs that are used to modify or create a cipher item. To prevent the Vault from being even more of a God Class, it contains a Profile class which manages the Bitwarden Profile and a Crypto and Network class as well as a Session and Features class which store the vault session and decide which features are available to allow backwards compatibility.

## Item Builder Architecture
Since all items share more or less the same core functions, there is a GenericItem to be able to easily access these core funcs and to have a base class for the individual Item Types to build off. Since the Generic Class needs to be accessed normally and be used as a base class while being able to return the class that derived the Generic Item, it is split up into 2 classes, a Generic Item and a Generic Item Impl which is based off the normal Generic Item so that it can override the default core funcs and return a derived class.

The Generic Item and all other Item Builders follow a Builder style where each func returns the Builder class, like so:
```
genericItem.SetName("test")
           .SetPassword("fdsf)
           .Commit();
```

## UI Architecture
The UI consists of 3 main parts, a NavPanel, an Items Panel and a Side Panel. These 3 Panels are used to display the VaultUI where the user can interact with the Vault. The UI also contains a Login Screen and an Unlock Screen as well as an about and settings screen. 

### SidePanel
The SidePanel contains a Top Info Area and the Details Area. The Top Info Area contains the Item Icon and the Item Name and Type as well as a Fav Button on the Right. The details area contains the actual Item Contents like the Username, Password, Fields, Attachments, etc. To display these item contents, we can use a Generic Item which can support a ton of various types which can be used in different items, like a normal text item, a date item or a re-arrangable item list. This is the same with a Field Item which can display a Text, Hidden, Checkbox and Linked Field.