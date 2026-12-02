# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [3.2.0](https://github.com/shbatm/MMM-KeyBindings/compare/v3.1.1...v3.2.0) (2026-12-02)

### Added

* **config:** add module config schema ([8e453c5](https://github.com/shbatm/MMM-KeyBindings/commit/8e453c5b330a96c0c06ffb79b696a4749c25c252))

### Chores

* convert changelog config to mjs ([5bd6914](https://github.com/shbatm/MMM-KeyBindings/commit/5bd69140ed41790a1410d360aee583c12d7467ac))
* update devDependencies ([9e32d7b](https://github.com/shbatm/MMM-KeyBindings/commit/9e32d7b3d1d71ef5bd17a8161e004a310b954cb9))

### Code Refactoring

* adapt code base to new linter rules ([bf390f4](https://github.com/shbatm/MMM-KeyBindings/commit/bf390f4c796df8a95c6d07b06205beb4be3c748b))

## [3.1.1](https://github.com/shbatm/MMM-KeyBindings/compare/v3.1.0...v3.1.1) (2026-10-27)

### Fixed

* **evdev:** close stale device opens ([162f550](https://github.com/shbatm/MMM-KeyBindings/commit/162f550177d3fd9ab9fc306fea89190352bb4390))
* **evdev:** track keys and close stale opens ([8a9f803](https://github.com/shbatm/MMM-KeyBindings/commit/8a9f803472ff5c7f04b9ecfd68ff18dacb058cef))

### Chores

* update devDependencies ([b8e1ace](https://github.com/shbatm/MMM-KeyBindings/commit/b8e1ace3f6e056456003598acd11e8637c36d113))

### Code Refactoring

* **keybindings:** scope keyboard utilities ([7470bee](https://github.com/shbatm/MMM-KeyBindings/commit/7470beeb9837b135229e4da25b235d2e33775f32))

### Tests

* **evdev:** cover reader lifecycle ([7f12dfd](https://github.com/shbatm/MMM-KeyBindings/commit/7f12dfdcc86fdb9644f27df9138a62b589eaf2f4))

## [3.1.0](https://github.com/shbatm/MMM-KeyBindings/compare/v3.0.0...v3.1.0) (2026-09-23)

### Added

* **keyhandler:** add keypress callback ([2dab063](https://github.com/shbatm/MMM-KeyBindings/commit/2dab0639cdba8f40190853a7f4c3fc9f7fb52048))

### Chores

* update devDependencies ([eb8751e](https://github.com/shbatm/MMM-KeyBindings/commit/eb8751eca5a2c0276b48861eaf5624c17e3b84a2))

## [3.0.0](https://github.com/shbatm/MMM-KeyBindings/compare/v2.0.4...v3.0.0) (2026-09-17)

### ⚠ BREAKING CHANGES

* **keyhandler:** remove default hook methods
* **config:** remove legacy evdev aliases
* **keyhandler:** remove legacy registrations
* **config:** use arrays for evdev paths

### Fixed

* **keyhandler:** match takeFocus key names ([00eab05](https://github.com/shbatm/MMM-KeyBindings/commit/00eab059ff2ce914f2154518c2e9dc2a30c99b95))

### Documentation

* review README ([645395a](https://github.com/shbatm/MMM-KeyBindings/commit/645395a0c5655df6632f674e931a6e52c0ca1552))

### Chores

* remove redundant evdev comment ([0e2e988](https://github.com/shbatm/MMM-KeyBindings/commit/0e2e9889b562f80eb94cd823df80db3b7a1cc24b))
* update devDependencies ([55235e2](https://github.com/shbatm/MMM-KeyBindings/commit/55235e2e578fe73ad9ecbd29862f9014fb806a3f))
* update Node.js setup action ([02646fc](https://github.com/shbatm/MMM-KeyBindings/commit/02646fca9034628d8d38ca7b9f9557dfb35e8f87))

### Code Refactoring

* **config:** remove legacy evdev aliases ([1774933](https://github.com/shbatm/MMM-KeyBindings/commit/17749336f2534fddca7e25234b45760f5740d3ab))
* **config:** use arrays for evdev paths ([6293e6e](https://github.com/shbatm/MMM-KeyBindings/commit/6293e6ecffc421bbb814c7250ef56e30eb819c12))
* **keyhandler:** remove default hook methods ([21b1cf8](https://github.com/shbatm/MMM-KeyBindings/commit/21b1cf87e183c17f35a94b3162d5d5b108a0e77e))
* **keyhandler:** remove legacy registrations ([8610964](https://github.com/shbatm/MMM-KeyBindings/commit/8610964d6ceb33d0bb1961fd90eca946bde1ff58))
* **native:** remove unused addKeys API ([517ca8b](https://github.com/shbatm/MMM-KeyBindings/commit/517ca8b03714b2ba53c4f84cc6752d0e6fe28106))
* **native:** remove unused removeKeys API ([6fb7272](https://github.com/shbatm/MMM-KeyBindings/commit/6fb7272452513024fa8d10066ccb6a434d76af7f))

### Tests

* **node:** cover evdev path configuration ([7eff89d](https://github.com/shbatm/MMM-KeyBindings/commit/7eff89d35cde661605ae5d501344ef2aeebc1cbf))

## [2.0.4](https://github.com/shbatm/MMM-KeyBindings/compare/v2.0.3...v2.0.4) (2026-07-02)


### Fixed

* build key handlers without global cloneObject ([7abbbb5](https://github.com/shbatm/MMM-KeyBindings/commit/7abbbb50b40e2755d7a81b2804c01fefb0399df0)), closes [#67](https://github.com/shbatm/MMM-KeyBindings/issues/67)


### Documentation

* align keyboard comments with NativeKeyHandler ([a80e453](https://github.com/shbatm/MMM-KeyBindings/commit/a80e4539fd80f73b6495f986bacdf433be612cd7))


### Chores

* update checkout action to version 7 ([0fd1412](https://github.com/shbatm/MMM-KeyBindings/commit/0fd14125d501e5a6d55411579b3416d43df5ea08))
* update devDependencies ([55b2d16](https://github.com/shbatm/MMM-KeyBindings/commit/55b2d16ff6f2395320cd414af43f57e46aef37cf))


### Code Refactoring

* avoid mutating evdev keypress payload ([fd44878](https://github.com/shbatm/MMM-KeyBindings/commit/fd44878eae15f5d234e1a57d001d4f35b7a8c777))
* derive keyboard keys from keyMap config ([c2b40a2](https://github.com/shbatm/MMM-KeyBindings/commit/c2b40a2595823194e6d8634645028c7865538d4e))
* narrow NativeKeyHandler lint suppression ([283f17d](https://github.com/shbatm/MMM-KeyBindings/commit/283f17d73f6a82c287e4bf45b27c46cd931d835a))
* register native keyboard listeners once ([17d5838](https://github.com/shbatm/MMM-KeyBindings/commit/17d5838f37b2bf435cafe15ff2df5c2f01306372))
* remove redundant self alias in setupKeyboardHandler ([47da100](https://github.com/shbatm/MMM-KeyBindings/commit/47da100f6c56a441e599155b55e6ff1420af1a0e))
* simplify architecture check for event sizes ([07e70b1](https://github.com/shbatm/MMM-KeyBindings/commit/07e70b1214de7e42aa9442e6918dcf5b1cfbec6e))


### Tests

* replace mock keyHandler tests with real module tests ([dbc7a3c](https://github.com/shbatm/MMM-KeyBindings/commit/dbc7a3c7e4a09141861c990d425ec142e21cf6ab))

## [2.0.3](https://github.com/shbatm/MMM-KeyBindings/compare/v2.0.2...v2.0.3) (2026-05-11)


### Chores

* update devDependencies ([d2abf85](https://github.com/shbatm/MMM-KeyBindings/commit/d2abf8519342af2bbb5a470cd46abb3bab25c1ff))


### Code Refactoring

* convert KeyHandler from Class.extend to ES6 class syntax ([54bfaad](https://github.com/shbatm/MMM-KeyBindings/commit/54bfaadac672229d3d2aab0e5d71d8a6df169033))


### Tests

* **MMM-KeyBindings:** add unit tests for key handlers ([759b7f0](https://github.com/shbatm/MMM-KeyBindings/commit/759b7f04a6a47ec717d2294712deb54d124bc611))

## [2.0.2](https://github.com/shbatm/MMM-KeyBindings/compare/v2.0.1...v2.0.2) (2026-03-14)


### Documentation

* tighten README introduction ([870d277](https://github.com/shbatm/MMM-KeyBindings/commit/870d2771838fa6b3ac9bee6787f2d67996b0a2f5))


### Chores

* add additional words to cspell configuration ([bce44e8](https://github.com/shbatm/MMM-KeyBindings/commit/bce44e8ef957af78d1f53060d9b600df4eb48a05))
* add demo config with keyboard mode switching ([4a69cb2](https://github.com/shbatm/MMM-KeyBindings/commit/4a69cb24a5d1690f9a2b86e031dc5a6cfe374c78))
* change runner from ubuntu-latest to ubuntu-slim for automated tests ([8e88a42](https://github.com/shbatm/MMM-KeyBindings/commit/8e88a42bec45d561aab0d98a6a7a24f9c3e46d52))
* remove old preinstall call from automated tests workflow ([eabb32b](https://github.com/shbatm/MMM-KeyBindings/commit/eabb32b8d19e5ed78716e546d380a15649c72e44))
* remove superfluous prefix ([dda05af](https://github.com/shbatm/MMM-KeyBindings/commit/dda05afcb81dee9f6e590442223c3d3b269d9af2))
* reorder dependencies in package.json ([25655e4](https://github.com/shbatm/MMM-KeyBindings/commit/25655e4d2fe3ad332d57e336a01a2c8b8447f7e1))
* simplify prepare script ([dbf3282](https://github.com/shbatm/MMM-KeyBindings/commit/dbf3282cc21c2c5f7907dc7c4a7348bd681b2cfe))
* update devDependencies ([8e77fa4](https://github.com/shbatm/MMM-KeyBindings/commit/8e77fa44b73c51351cb77afaa6c84426d064a1c0))
* update eslint config ([608963c](https://github.com/shbatm/MMM-KeyBindings/commit/608963c91c01b094b010703e64f3d07689aefcdd))


### Code Refactoring

* remove redundant multiInstance default check in KeyHandler ([e4cd2b3](https://github.com/shbatm/MMM-KeyBindings/commit/e4cd2b309a54859f683f305525ca6eec80306719))
* replace manual key map inversion with invertMap helper ([6a8ddf4](https://github.com/shbatm/MMM-KeyBindings/commit/6a8ddf43ce001d55d1f8ea20220e73b413ece004))
* simplify stop() by removing redundant guard ([bf177f0](https://github.com/shbatm/MMM-KeyBindings/commit/bf177f0fab77caf5779230435fad9c8acc12a7d8))

## [2.0.1](https://github.com/shbatm/MMM-KeyBindings/compare/v2.0.0...v2.0.1) (2026-01-01)


### Chores

* add changelog configuration and release script ([70b5f40](https://github.com/shbatm/MMM-KeyBindings/commit/70b5f40dbd6be11599e9be7118b16de286c3d122))
* make prepare script cross-platform compatible ([b7fbc01](https://github.com/shbatm/MMM-KeyBindings/commit/b7fbc0165ce9210846762697d00dc7716258a5d7))
* update devDependencies ([53b3cf1](https://github.com/shbatm/MMM-KeyBindings/commit/53b3cf1941a6262a0e3769eafceda5aec4277db2))
* use bash syntax highlighting ([818df01](https://github.com/shbatm/MMM-KeyBindings/commit/818df01df74aeaa0a3a8cf1fae4b7e596ef932f5))


### Code Refactoring

* remove module prefix from log messages ([c1a67b4](https://github.com/shbatm/MMM-KeyBindings/commit/c1a67b42c1d05729e0feafa1417a20eae7901bc6))

## [2.0.0](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.13...v2.0.0) - 2025-12-12

With this major update, MMM-KeyBindings has been refactored to remove all dependencies on Mousetrap and native evdev modules. The module now uses pure JavaScript implementations for both keyboard event handling and evdev reading, simplifying installation and improving maintainability.

**BREAKING CHANGE**: handleKeys now expects KeyboardEvent.key names (e.g. 'ArrowLeft', 'Home') instead of Mousetrap format ('left', 'home')

### Changed

- refactor: replace Mousetrap with native keyboard handler
  - Remove mousetrap and mousetrap-global-bind dependencies
  - Add nativeKeyHandler.js using native KeyboardEvent API
  - Skip key handling when focus is in form fields
  - Rename preinstall.sh to setup-udev.sh (no npm install needed)
  - Update README: zero runtime deps, KeyboardEvent.key names
  - Clean up Known Issues section (remove Mousetrap references)

- refactor: replace native evdev with pure JS implementation
  - Remove node-gyp dependencies (evdev, usb, @electron/rebuild)
  - Add native JavaScript evdev reader using fs module
  - Add keycodes.js with Linux input event codes
  - Add error logging for missing config and permissions
  - Update docs: input group requirement, enableKeyboard note
  - Simplify installation (no build tools needed)

- refactor: modernize keybindings instance logic and actions
- refactor(keyHandler): modernize and make ESLint-compliant

### Chore

- chore: remove requiresVersion to reduce noise
- chore: replace husky with simple-git-hooks for pre-commit linting
- chore: update actions/checkout to version 6 in automated tests workflow
- chore: update Node.js setup action to version 6 in automated tests workflow
- chore: update dependencies

## [1.3.13](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.12...v1.3.13) Maintenance update - 2025-09-02

## Changed

- chore: update actions/checkout to version 5
- chore: update devDependencies
- style: format comments for better readability in `MMM-KeyBindings.js`

## [1.3.12](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.11...v1.3.12) Maintenance update - 2025-08-02

### Added

- feat: add more symbolic links for remotes with more than one interface

### Changed

- chore: add husky as a devDependency
- chore: add "reconnections" to cspell words
- chore: update devDependencies
- chore: update prepare script to handle missing `husky` gracefully
- refactor: add module prefix to log messages
- refactor: replace unmaintained dependency `udev` with `usb`

## [1.3.11](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.10...v1.3.11) Maintenance update - 2025-07-12

### Changed

- chore: add missing 'type' field to package.json
- chore: update devDependencies

## [1.3.10](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.9...v1.3.10) Maintenance update - 2025-07-06

### Changed

- chore: update devDependencies
- chore: update script commands to use `node --run` for linting and testing

## [1.3.9](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.8...v1.3.9) Maintenance update - 2025-06-01

### Changed

- chore: enable linting rule `markdown/no-missing-label-refs` and handle issues
- chore: remove `markdownlint` - we already lint markdown with ESLint
- chore: setup `husky` and `lint-staged` to lint staged files
- chore: update devDependencies

## [1.3.8](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.7...v1.3.8) Maintenance update - 2025-05-03

### Changed

- chore: update dependencies
- chore: refactor ESLint config to use `defineConfig` and add plugins for json and markdown
- refactor: improve variable naming

### Fixed

- chore: fix linter workflow

## [1.3.7](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.5...v1.3.6) Maintenance update - 2025-04-22

### Added

- chore: add automated tests workflow for linting and spell checking
- chore: add Dependabot configuration for GitHub Actions

### Changed

- chore: switch to monthly interval for Dependabot
- chore: update dependencies
- chore: unignore `package-lock.json` (to be able to use `npm ci`)
- docs: update README for clarity and add contributing section

## [1.3.6](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.5...v1.3.6) Maintenance update - 2025-02-22

### Added

- Add links and dates to CHANGELOG

### Changed

- Update dependencies

### Removed

- Remove `simple-setup`, because it was not working as expected.
- Remove old `.snyk` file

## [1.3.5](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.4...v1.3.5) Maintenance update - 2025-02-22

### Added

- Add linter, formatter and spellchecker

### Changed

- Update dependencies
- Move "@electron/rebuild" from devDependencies to dependencies (because it's part of the postinstall process)

### Removed

- Remove "node-gyp" because it's part of "@electron/rebuild"
- Handle linter, formatter and spelling issues

## [1.3.4](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.3...v1.3.4) - 2025-02-20

### Added

- Add simple-setup (#26)
- Add link to Code of Conduct into README
- Add Update section to README

### Changed

- Refactored node helper to allow specifying multiple evdev readers (#24)
- Update Code of Conduct to version 2.1
- Change LICENSE format to markdown
- Order `package.json` in npm standard way

### Fixed

- Fix typos

### Removed

- Remove jshint entries

## [1.3.3](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.2...v1.3.3) Maintenance update - 2024-02-28

- Switch from electron-rebuild to @electron/rebuild
- Update dependencies
- Format code and markdown files

## [1.3.2](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.1...v1.3.2) Fix installation problems and minor changes - 2022-02-01

- Fix installation problems (#10)
- Update dependencies
- Code cleanup

## [1.3.1](https://github.com/shbatm/MMM-KeyBindings/compare/v1.3.0...v1.3.1) Allow multiple actions for the same key (#7) - 2019-02-02

- Allow for multiple actions to be assigned to the same key, for example, different actions for "KEY_PRESSED" and "KEY_LONGPRESSED".

## [1.3.0](https://github.com/shbatm/MMM-KeyBindings/compare/v1.2.0...v1.3.0) _BREAKING CHANGES_ - Remove server controls in favor of external modules - 2019-01-03

- Overall goal of simplifying this module.
- Removed all server-side controls from this module (monitor toggle, external interrupts) in favor of declaring actions and sending notifications to other modules instead.
- Removed Notify Server in favor of extensible REST API being developed for [MMM-Remote-Control](https://github.com/Jopyth/MMM-Remote-Control/pull/104)
- Added [Actions](README.md#Actions) to send notifications on a keypress rather than rely on other modules to actively listen for them.

## [1.2.0](https://github.com/shbatm/MMM-KeyBindings/compare/v1.1.1...v1.2.0) Change to use native NodeJS event monitoring - 2018-12-24

- Simplified device connections by using native NodeJS modules for detecting keypresses (node-evdev and node-udev) instead of using a separate python daemon.
- Makes use of udev rules file to create a symlink to the device instead of trying to detect the event path every time the device connects.
- Removed several options under `evdev` as result of the above changes.

## [1.1.1](https://github.com/shbatm/MMM-KeyBindings/compare/v1.1.0...v1.1.1) Documentation Update & Mousetrap Improvements - 2017-06-24

- Improvements in Mousetrap bindings for standard keyboard keypresses
- Updated `handleKeys.js` document for including handling in other modules.
- Removed On Screen Display (OSD) code in favor of using [MMM-OnScreenMenu](https://github.com/shbatm/MMM-OnScreenMenu) with KeyBindings integration.

## [1.1.0](https://github.com/shbatm/MMM-KeyBindings/compare/v1.0.2...v1.1.0) Allow use of Bluetooth Device Alias instead of address - 2017-06-01

Changes:

- Instead of assigning both the Bluetooth Device's address and the event path in the `config`, you can now assign the BT device alias as `evdev.alias: "Some Common Device Name"`. The script will use this to automatically find the event path and address to use. Advantage of this method is it overcomes the issue of multiple bluetooth devices connected, which can cause the event path to change across reboots.

## [1.0.2](https://github.com/shbatm/MMM-KeyBindings/compare/v1.0.1...v1.0.2) Minor Bug Fixes - 2017-05-21

Bug Fixes:

- Daemon crashes if bluetooth parameter not provided.

## [1.0.1](https://github.com/shbatm/MMM-KeyBindings/compare/v1.0.0...v1.0.1) Updates to evdev daemon for monitoring events - 2017-05-19

Bug Fixes:

- Daemon crashes on bluetooth device disconnect & reconnects

Changes:

- D-Bus monitoring for bluetooth device connection events in evdev_daemon.py. Internal evdev daemon r
- Python logging methods for more detailed troubleshooting.
  - Logging details can be adjusted in the `'pylogging.json'` file.
- Additional error handling and automatic restarts of the daemon.

## [1.0.0](https://github.com/shbatm/MMM-KeyBindings/releases/tag/v1.0.0) First public release - 2017-05-10

First public release
