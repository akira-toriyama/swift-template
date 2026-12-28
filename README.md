# swift-template

The template for akira-toriyama's new repositories that hold a macOS app in
Swift. It is an empty app under a placeholder name, Myapp: an agent
(`LSUIElement`) with no Dock icon and no window, which writes one line to
`/tmp/myapp.log` when it starts.

This repository releases nothing. Its `release.yml` skips the job here.

## Build and run

It needs macOS 26 or later and a Swift 6 toolchain.

```sh
swift build
swift test
CODESIGN_ID=- ./package.sh    # build the release binary and assemble Myapp.app, signed ad-hoc
./run.sh                      # the same, then start it with debug logging on
./stop.sh                     # stop every running instance

Myapp.app/Contents/MacOS/myapp --help
```

[Swift toolchain](https://github.com/akira-toriyama/.github/blob/main/docs/swift-toolchain.md)
says which toolchains the package must build on, and what to do when
`swift test` finds no `XCTest`.
