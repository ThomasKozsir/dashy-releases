# Dashy releases

Notarized, Developer-ID-signed builds of Dashy, a macOS menu bar app that watches
memory and developer disk hogs. The source code is private.

Each release carries `Dashy-<version>.dmg` and `Dashy-<version>.dmg.sha256`.
Perfect Timetracking agent hosts install and update Dashy from here; the Coop
server pins the exact version and checksum.

Check a download:

```sh
shasum -a 256 -c Dashy-<version>.dmg.sha256
spctl --assess --type open --context context:primary-signature --verbose=2 Dashy-<version>.dmg
xcrun stapler validate Dashy-<version>.dmg
```
