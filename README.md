# @expo/ui + dynamic frameworks repro

Minimal reproduction: `@expo/ui` fails to compile when CocoaPods dynamic frameworks are
enabled via `expo-build-properties` (`ios: { useFrameworks: "dynamic" }`).

Created with `npx create-expo-app --template blank` (SDK 57), plus exactly two changes:

1. `npx expo install @expo/ui expo-build-properties`
2. `app.json`: `"plugins": [["expo-build-properties", { "ios": { "useFrameworks": "dynamic" } }]]`

## Reproduce

```bash
npm install
npx expo prebuild -p ios
cd ios
xcodebuild -project Pods/Pods.xcodeproj -target ExpoUI -sdk iphonesimulator -configuration Debug build
```

(`npx expo run:ios` fails identically; building the single pod target is just faster.)

## Expected

`ExpoUI` compiles, as it does with `useFrameworks: "static"` or with no `use_frameworks!` at all.

## Actual

```
node_modules/@expo/ui/ios/ExpoUITouchHandlerHelper.mm:5:9: fatal error:
'React/RCTSurfaceTouchHandler.h' file not found
```

## Notes

The header exists in the install at
`ios/Pods/Headers/Public/React-RCTFabric/React/RCTSurfaceTouchHandler.h`, and compiling
against it directly succeeds cleanly:

```bash
printf '#import <React/RCTSurfaceTouchHandler.h>\nint main(){return 0;}\n' | \
  clang -x objective-c++ -fsyntax-only \
    -isysroot "$(xcrun --sdk iphonesimulator --show-sdk-path)" \
    -I ios/Pods/Headers/Public/React-RCTFabric \
    -I ios/Pods/Headers/Public -
```

Under dynamic frameworks those flat `Headers/Public` search paths are not applied to the
`ExpoUI` pod target, so the `React/`-prefixed import cannot resolve (the header ships in
`React-RCTFabric`, module `RCTFabric`, not in React-Core's module). See the issue for the
full analysis.
