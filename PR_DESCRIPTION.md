### Change: Copy shared text to clipboard instead of creating a .txt file

This PR updates NearDrop so that when an Android device shares plain text, the text is copied directly to the macOS clipboard instead of creating a `.txt` file in the Downloads folder. URL shares are unchanged (still open in the default browser), and file shares are unchanged (saved to Downloads).

#### Implementation summary
- Add a small state flag to distinguish URL vs text payloads.
- For text payloads, write to `NSPasteboard.general` and do not create any file.
- For URL payloads, preserve existing behavior (open via `NSWorkspace.shared.open`).

Modified code:
- `NearbyShare/InboundNearbyConnection.swift`

### Build instructions
Prereqs:
- macOS 10.15+ (deployment target is 10.15)
- Xcode 14+ (Swift 5)

Steps (Xcode UI):
1. Open `NearDrop.xcodeproj` in Xcode.
2. Select the `NearDrop` scheme.
3. If needed, set your development team for code signing in target settings.
4. Product → Build (⌘B) or Product → Run (⌘R).

Steps (command line):
```bash
xcodebuild -project NearDrop.xcodeproj -scheme NearDrop -configuration Release build
```

### Test instructions
Functional checks to verify this change:
- Text share to clipboard:
  - From an Android device, use Nearby Share to send plain text to the Mac.
  - Accept the transfer on macOS.
  - Expected: No new `.txt` file appears in `~/Downloads`. The text is available on the macOS clipboard (paste into any text field to verify).

- URL share still opens in browser:
  - From Android, share a URL via Nearby Share.
  - Expected: Default browser opens the URL, as before.

- File share still saves to Downloads:
  - From Android, share a file.
  - Expected: File is saved in `~/Downloads` with existing naming behavior.

### Notes
- This change only affects `.text` metadata shares; file and URL behaviors remain intact.
