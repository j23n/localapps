# Rules across the apps

What j23n's apps share, in one place. A rule that has a home in another repository is linked here and not copied, so each rule has one source. The rest is written out below. These are the rules the apps are held to: an app that doesn't follow one yet is behind, not an exception.

| App | Repository | Sync |
| --- | --- | --- |
| LocalMusic | [localmusic](https://github.com/j23n/localmusic) | SyncKit |
| LocalGallery | [localgallery](https://github.com/j23n/localgallery) | SyncKit |
| People | [people](https://github.com/j23n/people) | SyncKit |
| Last Monday | [caniretireyet](https://github.com/j23n/caniretireyet) | SyncKit |
| Maestro | [maestro](https://github.com/j23n/maestro) | SwiftData with CloudKit |
| Deletemeplease | [dmp](https://github.com/j23n/dmp) | None |

To change a rule, change its source. Change this file too when the rule has no other home, or when a summary here no longer fits.

## Where each rule lives

| Rules | Source |
| --- | --- |
| Language, commits, branches, issues, pull requests, secrets | apple-ci, [`claude/j23n.md`](https://github.com/j23n/apple-ci/blob/main/claude/j23n.md) |
| `make` and CI, the generated project, Swift, signing, FeedbackKit, Claude on GitHub | apple-ci, [`claude/apps.md`](https://github.com/j23n/apple-ci/blob/main/claude/apps.md) |
| Using SyncKit: the pin, how data is laid out, syncing, keys and stores | apple-ci, [`claude/synckit.md`](https://github.com/j23n/apple-ci/blob/main/claude/synckit.md) |
| What an app shows for each field of a sync's report and each error | SyncKit's README, ["What an app shows"](https://github.com/j23n/synckit#what-an-app-shows) |
| What goes into the store, and how devices agree | SyncKit, [`docs/FORMAT.md`](https://github.com/j23n/synckit/blob/main/docs/FORMAT.md) |
| The build contract, when CI runs, signing, TestFlight | apple-ci's [README](https://github.com/j23n/apple-ci#readme) |
| The base stack, promises, the interface, sync setup, getting an app | This file |

Every app keeps copies of the three `claude/` files in `.apple-ci/claude/` and imports them in its CLAUDE.md before its own rules. apple-ci's README, "Claude", says how the copies are refreshed. Where an app's own CLAUDE.md disagrees with a shared file, the app's file wins, and says why.

## Base stack

| Layer | Standard |
| --- | --- |
| Platforms | iOS, iPadOS and macOS 26, with a native Mac target. SyncKit's cryptography needs 26. |
| Language | Swift 6 language mode with complete strict concurrency, Swift tools 6.2 |
| Interface | SwiftUI, one codebase for the three platforms |
| State | `@Observable` stores on the main actor, which views get through `@Environment` |
| Project | XcodeGen from `project.yml` at the root. The Xcode project is never committed. |
| Code layout | A Swift package for everything that isn't the interface, and `App/` for the app. The package builds and tests on Linux. |
| Sync | SyncKit, pinned to one commit, the same in every app |
| Sync store | iCloud: CloudKit's private database (`CloudKitObjectStore`). A folder that the person picks is the other choice (`SyncPlaceStore`). |
| Local data | SyncKit's encrypted copy. SQLCipher for an app's own database. Bundled SQLite, read only, for content that ships with the app. |
| Secrets | The Keychain, through SyncKit's `KeychainSecretStore`: readable after the first unlock, on this device only, not synchronized |
| On-device intelligence | Apple's on-device model, and nothing when it's missing |
| Tests | Swift Testing. XCTest only for UI tests. |
| CI | apple-ci's workflows: Linux on every push, the Mac on `main` and on pull requests labeled `ci:mac` |
| Release | TestFlight from a `v*` tag that only the owner pushes. The build number is the number of commits. |
| Website | Plain HTML in `site/`, published by GitHub Pages from `main` |
| License | MPL 2.0 for the apps, with Last Monday's open ("Not decided yet"). Maestro's texts, name and artwork are reserved. SyncKit is MIT. |

## Dependencies

- **None by default.** Library modules use Foundation only.
- **Allowed everywhere:** SyncKit with what it brings (automerge-swift at exactly the version SyncKit pins, swift-crypto, SQLCipher), FeedbackKit, and Swift Argument Parser in a command line tool.
- **Anything else** is named in the app's own CLAUDE.md with its reason.
- **j23n's own packages are pinned to a commit,** the same commit in every app, and moved in all of them together.
- **The app's acknowledgments show the licenses** of what it ships: for an app on SyncKit, those of SQLCipher, Automerge and Swift Crypto.

## Architecture

1. **A module table with one-way dependencies.** `Model` depends on nothing. Each app's CLAUDE.md has the table, and a new edge needs a reason.
2. **Only `App/` and one named module may use Apple-only frameworks.** Everything else builds and tests on Linux. Apple-only code elsewhere goes inside `#if canImport(Darwin)`.
3. **One module reads and edits SyncKit's documents.** Screens get that module's own types, never a document.
4. **Folders, clocks and `UserDefaults` are passed in,** with no default for a folder, so a test can't write to the real place.
5. **An edit shows at once and is saved right after, in order.** The app can stop anywhere without losing anything.
6. **A widget or an extension reads a snapshot** that the app wrote into the App Group. It never opens the library.
7. **The app logs through `os.Logger`** by category, and never logs a person's data in the clear.

## Promises to people

- **Offline first.** Every feature works without a connection, except the ones the app's README names.
- **No backend.** No accounts, analytics or servers of our own.
- **Whatever leaves the device is named** in the README and on the privacy page, and a change to it updates both.
- **Nothing personal is readable on the disk,** unless the app's format is plain files on purpose, which its README then says.
- **A way out.** Every app exports everything as ordinary files that other apps read.
- **Nothing is sent, changed or deleted in someone's name without their approval.**
- **Storage formats are contracts.** Unknown keys survive, values written by a newer app still decode, and a change that isn't additive needs a version and a migration.
- **Made-up data only** in tests, fixtures, previews, screenshots and issues.

## Interface

- Tabs on an iPhone. A window with a sidebar on a Mac and an iPad.
- Colors, type and spacing come from one place in each app, never from literals in a screen.
- Touch targets of at least 44 points, a label on every icon-only button, and a text contrast of at least 4.5 to 1.
- Texts state the fact in few words. The source language is English.
- A `-demo` launch argument shows made-up data, in Debug builds only.
- Screen tests draw every screen on the three platforms, and CI keeps the pictures. Look at them after changing a view.

## Sync setup

LocalMusic, LocalGallery, People and Last Monday have the same first launch, the same Sync screen and the same words. The screens are one library in SyncKit, `SyncKitUI`, which is being built: the apps drop their own when they move to it. An app passes in its name, icon and accent color, its word for its content, what is on this device, and its own options for the Sync screen.

1. **The app holds the library.** It never asks where to keep it. Where it syncs is another question.
2. **The first launch has two buttons:** Get Started and Join Another Device. If iCloud already has a library, Join Another Device comes first.
3. **Import copies files in, once.** It's offered where the library is empty and in Settings, never on the first launch or the Sync screen. A device that joins doesn't need to import.
4. **Sync is off until the person turns it on.** After the first content is in, one card offers it. Not Now hides the card for good, and Settings keeps saying that sync is off.
5. **Turning sync on is one screen:** save the recovery code, tick that it's saved, turn on. That goes through iCloud. Use Another Place, below it, lets the person choose a folder first.
6. **Adding a device:** scan or type a code, choose what happens to the content already there, and compare a number on both devices.
7. **Whatever needs the person is a card at the top of Sync.** The cards cover SyncKit's "What an app shows".
8. **iCloud comes first, and only the person chooses another place.** Without iCloud, the app works and says that it can't sync, and still offers a folder. It never goes to one by itself. Test builds choose a folder with a launch argument.

One name for each action:

| Name | What it does | Where |
| --- | --- | --- |
| Turn On Sync | Starts sync on the first device | Card in the library, Sync |
| Use Another Place | Starts sync through a folder instead of iCloud | Sync |
| Join Another Device | Adds this device to a library that already syncs | First launch, Sync |
| Add a Device | Shows the code for a new device | Sync |
| Use Recovery Code | Opens the library when no device is left | Join Another Device, Sync |
| Import | Copies files into the app | Empty library, Settings |
| Export | Writes ordinary files to a folder | Settings |

Maestro keeps its own sync through SwiftData and CloudKit, and Deletemeplease has none. If Deletemeplease gets SyncKit, it follows these rules.

## Getting an app

Every app is built the same way, after a fresh clone and after every pull:

```sh
git pull
xcodegen
open *.xcodeproj
```

Then build in Xcode. That gives the whole app, with everything it needs to be used, such as Maestro's content packs. No `make` target or script comes first.

- **`make` is for tests, checks and development,** and CI runs the same targets. An app may add its own.
- **What the app bundles is in git,** or a build phase in `project.yml` makes it and brings it up to date on every build.
- **The defaults in git are the real app's:** its bundle ID, its iCloud container and its entitlements. Only the team comes from outside, and it's never committed.
- **The app's README shows these three commands** as the way to build it.

apple-ci's README and `claude/apps.md` get this rule, and what makes it work in a new clone, with [apple-ci's pull request 12](https://github.com/j23n/apple-ci/pull/12). Until it's merged, they still name `make` as the way in.

## Repository and process

- **Every repository has** a README (what it does, its status, what isn't built), a CLAUDE.md that imports the shared rules before its own, a license, `docs/` for formats and decisions, and apple-ci's pull request template.
- **An app on SyncKit documents what it puts into it** in `docs/`: the entities, how conflicts are settled, and what the app asks the person.
- **Signing belongs to the owner.** No agent signs with a team, archives, uploads or pushes a release tag.
- **A pull request says what couldn't be built or tested** without a Mac, and what CI will check.

## Not decided yet

- **What an app does when something deleted comes back,** because another device edited it. SyncKit keeps it and the app says so. Today People and LocalGallery ask, Last Monday lists it with a button to remove it, and LocalMusic keeps it and says so. One behavior for all four is open.
- **Last Monday's license.** It is MIT. The other apps are MPL 2.0.
- **In-app feedback in every app.** Today only Last Monday and Deletemeplease have FeedbackKit.
