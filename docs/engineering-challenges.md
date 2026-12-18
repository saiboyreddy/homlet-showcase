# Engineering challenges

Three problems from Homlet, with the options I considered, what I decided and how the result was checked.

## 1. Reaching the home computer without a VPN app or a server of mine

**Problem.** The first version needed Tailscale on every phone and on the Mac. Asking a non-technical family member to install and sign in to a VPN app was the biggest setup hurdle.

**Options.** Keep Tailscale; run my own relay on my web host; pay for a relay service; or use a peer-to-peer library with free public relays.

**Decision.** Iroh, a Rust peer-to-peer library over QUIC, using its free public relays, with Tailscale kept as an optional fallback. I ruled out my own relay because it would have seen every family's home IP address.

**Implementation.** A Rust crate (`homlet_connect`) called from Dart through FFI and compiled by a Dart build hook. Iroh only carries bytes: every request is still signed with the phone's pairing key and checked by the Mac's gateway, so security doesn't depend on the tunnel.

**Validation.** Tests run the real gateway over real Iroh. On real devices, an iPhone with Tailscale switched off joined the Mac and chatted over home Wi-Fi and cellular.

## 2. A Rust library that built fine but iOS refused to load

**Problem.** The connection library built and passed its tests on the Mac, but on the iPhone the app couldn't load it ("mis-aligned LINKEDIT string pool").

**Options.** Pin an older Rust compiler, change the linker, or find what the release profile did to the binary.

**Decision.** Traced it to `strip = true` in the Cargo release profile, which left the symbol string table misaligned for iOS. I turned stripping off in Cargo and let Flutter's own build step strip the binary, which keeps the alignment.

**Validation.** Inspected the built framework with `llvm-objdump`, then repeated the device test. I also noted that the build-hook cache ignores `Cargo.toml` changes and has to be cleared by hand.

## 3. Emergency help: a missed emergency is worse than a false alarm

**Problem.** When a message describes someone in danger, Homlet shows a help card with the local emergency number. The decision comes from a small structured check run by the home model, and Homlet can't control which model a family installs.

**Options.** Keywords (brittle); one model call with strict rules (precise, but it missed real emergencies); or a looser rule that accepts some false alarms.

**Decision.** A guard that hides real emergencies goes, and an occasional false card is acceptable. Short follow-ups are read both on their own and together with the previous message, and a card shows if either reading finds an emergency.

**Validation.** Lab run of 150 emergency and 88 ordinary messages on two models (18 Dec 2026). With the looser rule, Qwen 3.5 9B caught 148 of 150 with 1 false alarm, and Qwen3 8B caught 143 with 4. For 30 short follow-up emergencies, reading them together with the previous message caught 29 and 28, against 19 and 18 when read alone, with no false cards on 15 ordinary follow-ups. This change is in testing for the next beta build.
