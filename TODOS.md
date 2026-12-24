# TODOS

## Now
Idle — last finished: archive name field on the compress screen (0.5.0).

## Open
- [ ] Finder Sync / Share extension for a top-level right-click item (needs full Xcode + signing; Services covers it today).
- [ ] Browse archive contents and extract selected files.
- [ ] Multi-volume archives (`.part1.rar`, `.7z.001`) — open the first part works via 7-Zip, untested.
- [ ] Universal (x86_64) build; the bundled official `7zz` is already universal, only the app binary is arm64.
- [ ] Notarized Developer ID build for sharing with others.
- [ ] A wrong password can occasionally show "Something went wrong" instead of the retry prompt: 7-Zip's progress text gets glued to its error line in the shared log, so the marker check misses it. Seen in the self-test with Homebrew 7zz.

## Done
- [x] Name field for new archives (0.5.0)
