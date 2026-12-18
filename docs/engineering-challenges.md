# Engineering challenges

Three problems from Homlet: the options I considered, what I decided and how I checked the result. Implementation details are deliberately left out.

## 1. Reaching the home computer without a VPN app or a server of mine

**Problem.** The first version needed a VPN app on every phone. Asking a non-technical family member to install and sign in to one was the biggest setup hurdle.

**Options.** Keep the VPN; run my own relay server; pay for a relay service; or a peer-to-peer approach.

**Decision.** Peer-to-peer, with the VPN kept as an optional fallback. I ruled out my own relay because it would have seen every family's home IP address. Security doesn't depend on the connection: the Mac still checks every request, whichever way it arrives.

**Validation.** Automated tests over the real connection, then real devices: an iPhone with the VPN switched off joined the Mac and chatted on home Wi-Fi and on cellular.

## 2. When "it builds" isn't "it runs"

**Problem.** The networking library built and passed its tests on the Mac, but the iPhone refused to load it.

**Options.** Pin an older compiler, change the toolchain, or find out exactly what the release build did to the binary.

**Decision.** Investigate rather than work around it. The cause was a release-build setting that left part of the binary misaligned for iOS. The fix was one line.

**Validation.** Inspected the built binary to confirm, then repeated the device test.

## 3. Emergency help: a missed emergency is worse than a false alarm

**Problem.** When a message describes someone in danger, Homlet shows a help card with the local emergency number. The check runs on whatever model the family installed, which Homlet can't control.

**Options.** Keywords (brittle); a strict check (precise, but it missed real emergencies); or a looser one that accepts some false alarms.

**Decision.** A guard that hides real emergencies goes, and an occasional false card is acceptable.

**Validation.** Measured on a set of 150 emergency and 88 ordinary messages across two models. The best setting caught 148 of 150 with 1 false alarm. Measuring also overturned a reviewer's proposed fix that would have missed about a third of short follow-up emergencies.
