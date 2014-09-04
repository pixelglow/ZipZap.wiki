**zipzap** is a zip file I/O library for Mac OS X and iOS.

The zip file is an ideal container for compound Objective-C documents. Zip files are widely used and well understood. You can randomly access their parts. The format compresses decently and has extensive operating system and tool support. So we want to make this format an even easier choice for you. Thus, the library features:

* **Easy-to-use interface**: The public API offers just two classes! Yet you can look through zip files using familiar *NSArray* collections and properties. And you can zip, unzip and rezip zip files through familiar *NSData*, *NSStream* and Image I/O classes.
* **Efficient implementation**: We've optimized zip file reading and writing to reduce virtual memory pressure and disk file thrashing. Depending on how your compound document is organized, updating a single entry can be faster than writing the same data to a separate file.
* **File format compatibility**: Since *zipzap* closely follows the [zip file format specification](http://www.pkware.com/documents/casestudies/APPNOTE.TXT), it is works with most Mac, Linux and Windows zip tools.

###Resources

* API documentation: (currently pending [appledoc](http://gentlebytes.com/appledoc/) fix) 
* [[Design rationale|Design]]
* [[Recipes]]
* [CocoaPod](http://cocoapods.org/?q=zipzap) dependency manager.
* Client applications:
  * [Instaviz](http://instaviz.com), the diagram sketching app for iOS. Version 2.0 is currently in beta testing.
  * [CocoaDeveloper Quicklook Plugin](http://ipaql.kf-interactive.com), for previewing application and provision information.
  * [FastCommander](http://osx-fastcommander.appspot.com), a fast lightweight and elegant file manager.
  * [LRTVDBAPIClient](https://github.com/luisrecuenco/LRTVDBAPIClient), a simple and efficient Objective-C wrapper for TheTVDB.