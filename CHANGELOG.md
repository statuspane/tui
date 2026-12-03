# Changelog

All notable user-facing changes are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project follows
[Semantic Versioning](https://semver.org/); while it is `0.x`, anything may change.

## [Unreleased]

## [0.5.1] - 2026-12-03

A security release: the TUI is now built with the latest Go, and its libraries are up to date.

### Fixed

- Built with Go 1.27.4, which fixes a security issue in how Go handles HTTP connections.

## [0.5.0] - 2026-10-27

The apps list becomes a Mission control screen: your apps in a sidebar and, beside it, what the
selected app is doing, including a strip of its last 30 days of status history. The TUI also has
its own colours now, and is built with a Go release that fixes a security issue.

### Added

- The apps screen shows the selected app's status history: a strip with a block for each of its
  last 30 days, coloured by that day's worst status, with a dot where StatusPane has no data for the
  day (which is not the same as operational) and a line saying when it began tracking. A narrow
  window shows the most recent days that fit. The strip makes room for the incident and the
  affected components first, so on a short window it is left out.
- When an app has several incidents, the incident panel says that `enter` opens the app to read
  every one in full: only the worst is shown in full on the apps screen, the others as a line each.

### Changed

- The apps list is now a Mission control screen: your apps in a sidebar and, beside it, the
  selected app's status banner (with how many components are affected and when it was checked),
  its active incident with a progress line, and its affected components, worst first. The header
  has the time in your timezone and says "live" while refreshes work and "not refreshing" when one fails.
  Moving through the apps loads the selected one once you stop on it, so scrolling a long list
  does not use up your API limit. `enter` still opens the app.
- The TUI draws in its own colours (the design's palette) instead of your terminal theme's, so it
  looks the same everywhere. The colours are made for a dark background: on a light terminal the
  panel borders are faint.

### Security

- Built with Go 1.27.3, which fixes a vulnerability in the standard library's certificate
  verification (`crypto/x509`).

## [0.4.0] - 2026-10-18

A redesigned interface: every screen is framed and fills the terminal, an app's incidents and
components sit side by side, and dialogs open over the screen. You can also rename an app.

### Added

- Rename an app with `e`, from the apps list or from the app screen: a dialog starts with the
  current name and `enter` saves it.

### Changed

- The apps list has a new look: it fills the terminal in a framed layout, with a header that
  counts your apps in each status, a column header, and a bar of key hints (including the
  refresh interval) at the bottom. A long list scrolls to keep the selected app in view.
- An app's screen shows its active incidents and its watched components side by side. Each pane
  scrolls on its own (`tab` moves between them) and says how many lines are below. The incidents
  pane takes the colour of the worst active incident, and the header shows the app's status and
  how long ago it was checked.
- The component picker has the same framed layout: the providers and the provider's components
  in two panels, each with its filter in a box that counts the matches, a footer with how many
  components you watch in total and a legend for the markers, and a header that says how many
  changes are unsaved. The question about discarding changes and a failed save show in a red box
  in place of the key bar.
- The new app, rename and delete dialogs open in the middle of the screen with the screen still
  visible around them, instead of replacing it. The name field shows how many characters it has,
  and the delete dialog has a red edge and a delete key that reads as disabled until you have
  typed the app's name.
- The TUI now runs in the terminal's alternate screen, so quitting gives you your shell back as
  it was.

### Fixed

- In the component picker, `esc` clears a filter you kept with `enter` (the key bar says so)
  instead of closing the picker; a second `esc` closes it.

## [0.3.0] - 2026-10-17

A more comfortable component picker: filter as you type, see groups, and spot what you chose.

### Added

- The picker is easier to scan in a long list: the row under the cursor is a bar across the whole
  row, and chosen components stand out across their name (watched in green, to be added in bold
  blue, to be removed in red and struck through), on top of the `[x]`, `[+]` and `[-]` markers.
- A provider's components in the picker are listed under their group, with how many of the
  group's components are chosen (`Core Services  2/5 watched`); components without a group come
  last under "Ungrouped", and a provider with no groups looks as before. `g` watches or unwatches
  the whole group under the cursor, or, with a filter on, the components of it you can see.
- Filter the providers in the component picker: with the provider list focused, `/` narrows it as
  you type to the providers whose name, slug or category contains the text (`dev` finds GitHub
  through Developer Tools). `enter` keeps the filter and `esc` clears it. Filtering makes no
  requests, so it does not count against the API's rate limit.

### Changed

- Searching a provider's components in the picker now filters as you type instead of waiting for
  `enter`, and makes no request: it filters the list the picker already holds, by name or group,
  ignoring case. The search belongs to the provider it was typed for and clears when you move to
  another.

## [0.2.0] - 2026-10-17

Manage apps from the TUI: create and delete them, and choose which components they watch.

### Added

- Choose the components an app watches: press `w` on the app screen, pick a provider, and mark
  components with `space`. Search a provider's components by name or group with `/`; the search
  covers one provider at a time. Nothing changes until you save with `s`, and `esc` asks before
  throwing changes away. To stay within the API's rate limit, the picker loads a provider's
  components only once the cursor rests on it, remembers what it loaded for five minutes (also
  when you reopen it), and asks again for a provider only when you press `r`.
- Create an app with `n`: a dialog asks for its name (up to 100 characters) and opens the new app.
- Delete an app with `d`, from the list or from the app screen. The dialog says how many
  components it stops watching, and you type the app's name to confirm.
- An empty apps list now says how to create the first app.

### Changed

- The program is now called `statuspane-tui`. Install it with
  `go install github.com/statuspane/tui/cmd/statuspane-tui@latest`; the old install path
  produced a binary named `tui`.

## [0.1.0] - 2026-10-15

The first release: a read-only prototype. Creating and deleting apps and choosing which
components an app watches are not here yet.

### Added

- The apps screen: your organization's apps with their overall status and how many components
  each watches. It refreshes every 30 seconds, `r` refreshes now, and a failed refresh keeps the
  list on screen with an error line.
- The app screen: press `enter` on an app to see its active incidents (impact, status, when it
  started, the latest update and the components affected) and the components it watches,
  grouped by provider and group. `esc` goes back to the list with the selection kept.
- Configuration through `STATUSPANE_API_KEY` or `~/.config/statuspane/config.toml`. The server
  defaults to `https://statuspane.io`; `STATUSPANE_URL` or `base_url` points it elsewhere,
  such as a local server.
- Plain explanations for the common failures: a missing API key prints an example config file,
  a rejected key names the setting to check, and a rate limit says how long to wait.

[Unreleased]: https://github.com/statuspane/tui/compare/v0.5.1...HEAD
[0.5.1]: https://github.com/statuspane/tui/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/statuspane/tui/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/statuspane/tui/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/statuspane/tui/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/statuspane/tui/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/statuspane/tui/releases/tag/v0.1.0
