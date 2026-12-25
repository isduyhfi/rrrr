# Build status — ReplayKit extension Info.plist source-of-truth fix

The latest Codemagic log proves the main app builds, but the embedded ReplayKit extension plist is synthesized without `NSExtension`.

Root cause found in the project specification: XcodeGen's `info.path` is not merely a reference to an existing plist. XcodeGen generates/writes a plist at that path. Keeping `info.path: BroadcastExtension/Info.plist` alongside a checked-in custom plist can overwrite the checked-in contents with generated defaults, which explains why the build product contains standard bundle keys but no `NSExtension` dictionary.

This revision removes the extension target's `info.path` block entirely and uses only:
- `GENERATE_INFOPLIST_FILE: NO`
- `INFOPLIST_FILE: $(SRCROOT)/BroadcastExtension/Info.plist`

The source plist remains excluded from source/resource copying to prevent duplicate output. The preflight now explicitly rejects an extension `info.path` block and validates the source plist's `NSExtension` dictionary. Codemagic also prints and asserts the effective generated Xcode build settings before building.

Local checks: YAML syntax, Ruby preflight, Python project validation, plist parsing, and ZIP integrity. This environment has no macOS/Xcode/iOS Simulator, so the actual Xcode build and installation are not claimed as verified; Codemagic must confirm the effective settings and final `.appex/Info.plist`.


## 2026-12-25 — CFBundleExecutable install failure fix

The latest simulator run successfully built the main app but failed to install the embedded ReplayKit extension because its processed Info.plist lacked `CFBundleExecutable`. The checked-in BroadcastExtension/Info.plist had `NSExtension` but did not explicitly declare the extension executable. Added `CFBundleExecutable = $(EXECUTABLE_NAME)` and strengthened `scripts/validate_built_extension.sh` to verify both the key and the corresponding executable file exists in the built .appex. This source-level change has been plist/ZIP validated; an actual macOS/Xcode build and simulator install are still required to confirm.
