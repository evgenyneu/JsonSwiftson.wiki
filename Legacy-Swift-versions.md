Use the following setup instructions for the previous versions of the library if you use an older version of Swift.

## Swift 2.2

*Library version / git tag:* 2.0.3

#### Add source (iOS 7+)

Simply add [JsonSwiftson.swift](https://github.com/evgenyneu/JsonSwiftson/blob/2.0.3/JsonSwiftson/JsonSwiftson.swift) file to your project.

#### Setup with Carthage (iOS 8+)

Alternatively, add `github "evgenyneu/SigmaSwiftStatistics" ~> 2.0` to your Cartfile and run `carthage update`.

#### Setup with CocoaPods (iOS 8+)

If you are using CocoaPods add this text to your Podfile and run `pod install`.

    use_frameworks!
    target 'Your target name'
    pod 'SigmaSwiftStatistics', '~> 2.0'