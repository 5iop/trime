# LineageOS 23.2 input method profile

`pm-lineageos-23.2` starts from `main` at e09ac71 (3.3.12). Kotlin defaults select app storage, simplified Pinyin first, hidden key hints and symbols, and the Tongwenfeng theme following system appearance. Existing preferences are not reset.

The six customized Rime YAML files in `app/src/main/assets/shared` are tracked snapshots instead of symlinks. Their originals are in `app/data/rime/{prelude,luna-pinyin,stroke}` at the pinned submodule revisions. Review those upstream changes when rebasing. Initialize remaining submodules before building.

Merged upstream 3.3.13 (b5cad1a). If no theme loads before unlock, the process exits like the unlock receiver; after unlock a missing theme remains an error. For the ARM64 ROM build place the matching 3.3.13 librime_jni.so in app/prebuilt/arm64-v8a/ and run `BUILD_ABI=arm64-v8a BUILD_VERSION_NAME=v3.3.13-pm-lineageos-23.2 ./gradlew :app:assembleRelease`. Sign externally with the existing Trime key. Test first unlock and existing profiles on device.
