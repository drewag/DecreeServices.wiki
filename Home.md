Services
========

Learn how to use the various service declarations.

- [Amazon AWS S3](Amazon-AWS-S3)
- [FreshDesk](FreshDesk)
- [Google Analytics](Google-Analytics)
- [Apple App Store](Apple-App-Store)

Installation
==========

iOS, macOS, and tvOS
------------

### Cocoa Pods

[CocoaPods](https://cocoapods.org) is a dependency manager for Swift and Objective-C Cocoa projects. You can install it with the following command:

```bash
$ gem install cocoapods
```

Navigate to the project directory and create `Podfile` with the following command:

```bash
$ pod install
```

Inside of your `Podfile`, specify the `XMLCoder` pod:

```ruby
# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

target 'YourApp' do
  # Comment the next line if you're not using Swift and don't want to use dynamic frameworks
  use_frameworks!

  # Pods for Test
  pod 'DecreeServices', '~> 2.0.0'
end
```

Then, run the following command:

```bash
$ pod install
```

Open the the `YourApp.xcworkspace` file that was created. This should be the
file you use everyday to create your app, instead of the `YourApp.xcodeproj`
file.

As git submodule
--------------

1. First, run the following terminal commands

```bash
    git submodule add https://github.com/drewag/DecreeServices.git external/DecreeServices
    cd external/DecreeServices
    swift package update
```

2. Drag 'external/DecreeServices.xcodeproj' into your project
3. Select your apps project and the “General” tab
4. Scroll down to Embedded Binaries and click the plus button
5. Select “DecreeServices.framework” and repeat for “Decree.framework”, “CryptoSwift.framework”, and “XMLCoder.framework”
6. Add `import DecreeService` to the top of any file you would like to use this library in

Linux and macOS
============

Using Swift Package Manager
----------------

```swift
import PackageDescription

let package = Package(
    name: "MyPackage",
    dependencies: [
        .package(url: "https://github.com/drewag/DecreeServices.git", from: "2.1.0"),
    ]
)
```
