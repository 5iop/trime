# LineageOS 23.2 input method profile

`pm-lineageos-23.2` starts from `main` at e09ac71 (3.3.12). Kotlin defaults select app storage, simplified Pinyin first, hidden key hints and symbols, and the Tongwenfeng theme following system appearance. Existing preferences are not reset.

The six customized Rime YAML files in `app/src/main/assets/shared` are tracked snapshots instead of symlinks. Their originals are in `app/data/rime/{prelude,luna-pinyin,stroke}` at the pinned submodule revisions. Review those upstream changes when rebasing. Initialize remaining submodules before building.

This is not an APK upgrade for the 3.3.13 ROM build. This baseline does not declare a direct-boot-aware IME; the later APK's process-exit workaround is not carried over. Verify first unlock, storage migration, theme loading, version code and signing continuity before replacing any preinstalled APK.
