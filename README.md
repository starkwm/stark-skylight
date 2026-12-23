<p align="center">
    <img src="docs/stark-skylight-banner.png" alt="stark-skylight" width="600">
</p>

# StarkSkyLight

Swift library for read-only WindowServer Space queries on macOS.

## Requirements

- macOS 26 or later
- Swift 6.4 or later

Uses private macOS APIs that may change between releases.

## Installation

Add `stark-skylight` to your `Package.swift` dependencies and link `StarkSkyLight` to your target:

```swift
dependencies: [
  .package(url: "https://github.com/starkwm/stark-skylight.git", from: "0.0.3")
]
```

```swift
.product(name: "StarkSkyLight", package: "stark-skylight")
```

## Usage

### Read display Spaces

Create and use the client on the main actor:

```swift
import StarkSkyLight

@MainActor
func readSpaces() throws {
  let client = try SpaceClient()
  let snapshot = try client.snapshot()

  guard snapshot.isComplete else { return }

  for display in snapshot.displays {
    print(display.id.rawValue, display.currentSpaceID?.rawValue as Any)

    for space in display.spaces {
      print(space.id.rawValue, space.type)
    }
  }
}
```

Each display has an ordered list of Spaces and its current Space ID. `snapshot.activeSpaceID` identifies the focused Space. Space types are `.desktop`, `.fullscreen`, or `.unknown(Int32)`.

Queries are not atomic. A snapshot can be incomplete during a Space transition; retry later when `isComplete` is false. Space IDs are WindowServer identifiers, not Mission Control indices. Display IDs can be `Main` rather than a UUID.

### Query individual Spaces and windows

Use the same client to read the focused Space or find the Spaces containing a window:

```swift
let activeSpace = try client.activeSpace()
let spaces = try client.spaceIDs(containing: windowID)
```

`windowID` is a `CGWindowID` obtained by your application. Use `currentSpace(for:)` with a display ID from a snapshot, or `spaceType(for:)` with a Space ID. Window membership alone does not determine whether a window is visible.

Queries throw `SkyLightError` on failure. Active and current Space queries return `nil` when unavailable; window membership can be empty. Consumers own refresh timing and retry handling. Inject a `SpaceQuerying` implementation to test consumers without a desktop connection.

## Documentation

Browse the [documentation index](docs/index.md):

- [Getting started](docs/getting-started.md): requirements, installation, and a first query.
- [Query Spaces](docs/api/queries.md): read display Spaces, focused and current Spaces, and window membership.
- [Data types](docs/api/types.md): snapshots, displays, Space identifiers, and Space types.
- [Errors](docs/api/errors.md): loading failures, invalid arguments, and missing state.

## Development

```sh
make lint
make test
```

Run `make format` to format source files.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
