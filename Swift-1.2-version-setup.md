JsonSwiftson is using Swift 2.0. Here is how to setup the previous version that is compatible with Swift 1.2 projects.

**Add the source file (iOS 7+)**

Simply add [JsonSwiftson.swift](https://github.com/evgenyneu/JsonSwiftson/blob/1.0.10/JsonSwiftson/JsonSwiftson.swift) file to your Xcode project.

**Setup with Carthage (iOS 8+)**

Alternatively, add `github "evgenyneu/JsonSwiftson" ~> 1.0` to your Cartfile and run `carthage update`.

**Setup with CocoaPods (iOS 8+)**

If you are using CocoaPods add this text to your Podfile and run `pod install`.

    use_frameworks!
    pod 'JsonSwiftson', '~> 1.0'