# iOS Designer

A macOS app for visually designing iPhone interfaces (targeting iOS 26) and exporting SwiftUI code. The workspace is a modular Swift package set: a zoomable canvas with a phone frame, a component library, a property inspector, a layer tree, a simple animation timeline, and a code exporter that can generate an Xcode-ready project.

## Requirements

- macOS 14 or later
- Xcode (the full app is a document-based macOS project)
- Swift 5.9 or later for the packages

## Run

Open `iOS_designer/iOS_designer.xcodeproj` in Xcode, select the app scheme, and run it on **My Mac**.

Build and test an individual package from the command line:

```bash
cd Packages/DesignModel
swift build
swift test
```

## License

MIT. See [LICENSE](LICENSE).
