Clone with the drongo and lark submodules:

```
git clone --recursive https://github.com/scryptofoundation/sparrow-scrypt.git
cd sparrow-scrypt
```

Building needs Java 25 or higher; the release builds use Eclipse Temurin 25.

- Build the app: `./gradlew jpackageImage`. It lands in `build/jpackage/Sparrow-Scrypt` (`Sparrow-Scrypt.app` on macOS).
- Run from source instead: `./sparrow`.
- Portable archives like the releases: `./gradlew packageZipDistribution` (Windows, macOS) or `./gradlew packageTarDistribution` (Linux).
- A single-coin app: add `-Pcoin=ltc`, `doge`, `pep`, `lky`, `bells` or `dingo` (for example Sparrow-DOGE).

## Releases

The release builds come from the "Sparrow-Scrypt release builds" workflow in this repository (`.github/workflows/release-scrypt.yaml`). Pushing a tag named `scrypt-v<version>` builds Windows, Linux and both Mac architectures, with SHA256 checksums.
